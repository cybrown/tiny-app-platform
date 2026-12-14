# Tiny App Platform (TAP): guide for AI agents writing mini apps

You are writing **mini apps for the Tiny App Platform**, in its own language
(TAL), with its standard library and widget kit. This file is your complete
reference. **Your job is to use the platform, not to change it.** Do not
modify the TypeScript or JavaScript packages of this repository. When a request
needs something the platform cannot do, tell the user plainly; section 11 lists
the known limits.

The deliverable is one source file with the `.tas` extension (for example
`my-app.tas`), plus short instructions for running it (section 2).

---

## 1. Mental model

- A TAP app is **one script** that declares state, functions and widgets. Its
  last expression (or an exported `App` function) is the UI tree.
- The UI is **re-evaluated after every state change**: there is no virtual DOM
  to manage and no explicit `render()` call. Any `set x = ...` re-renders the
  app.
- Widgets are written as **kinded records**: `Button { text: "OK", onClick: () => ... }`.
- **Custom widgets** are plain functions called with the widget syntax:
  `MyCard { title: "Hi" }`. A function called this way gets its own persistent
  state.
- Rendering is **synchronous**. Asynchronous functions (HTTP, storage, DB,
  `sleep`...) may run only in event handlers, `on_create`, `watch`, `spawn` or
  top-level initialization, **never directly in the UI tree**.
- Network, DB, process, SSH and filesystem calls are **proxied by the TAP
  backend** (a Node server). They run on the machine that hosts the backend,
  not in the browser, so CORS does not apply.

---

## 2. Running an app (what to tell the user)

| Runtime | How the source is loaded | Notes |
|---|---|---|
| **Web client** (`npm start`, then http://localhost:3000) | Open with `?dev`, press **Ctrl+Shift+D** to open the editor, paste the code, click 💾 to run and save. | Saved in the browser's `localStorage`. The editor reformats the code on save. |
| **Web + MongoDB** (`MONGODB_URI` set on the backend) | `http://host/<appName>`: the app is loaded from and saved to MongoDB under that name. | Required for `import "otherApp"` on the web. |
| **Electron client** | Opens a `.tas` file (CLI argument or file dialog). Saving writes the file. | `import "lib"` loads `lib.tas` next to the main file. A first line `//no-native-frame` removes the OS window frame. |
| **CLI** `bin/tas` (after `npm run build`) | `tas < script.tas`, or an interactive REPL. | **No widgets** (logic and scripting only). Imports are not supported. Prints type-checker noise. |

Useful URL parameters for the web client: `?dev` (shows an Edit button),
`?devtools` (opens devtools at startup), `?theme=<id>` (forces a theme).

The devtools include a **Documentation tab** that lists every widget and
function with its parameters, a **Console** that shows logs, HTTP and DB calls
and errors, and a **Debug** switch for the `Debug` widget.

---

## 3. App structure

Two equivalent forms:

```tal
// Form A: implicit. The LAST non-declaration expression is the UI.
var count = 0

Column {
  Text { text: "Count: " + number_to_string(count) }
  Button { text: "+1", onClick: () => set count = count + 1 }
}
```

```tal
// Form B: explicit. An exported App function (must be `export fun App`).
var count = 0

export fun App() {
  Column {
    Button { text: "+1", onClick: () => set count = count + 1 }
  }
}
```

- Top-level `var` declarations are **global app state**.
- Top-level statements other than the last one (for example
  `set_system_property("title", "My app")`) run once at startup. Top-level code
  **can** call async functions such as
  `var history = default(storage_read("history"), [])`.
- Prefer Form B as soon as you need `watch` or `on_create` at app level,
  because those only work inside a widget (the `App` function is rendered as a
  widget).

---

## 4. Language reference (TAL)

### 4.1 Lexical rules: read carefully, they differ from JS

- **Statements are separated by newlines.** There is **no `;`**. Inside
  `{ ... }`, `[...]`, records, widget bodies and call arguments you may also
  use **commas** to put several items on one line.
- ⚠️ **Two expressions on the same line without a comma are parsed as a
  shell-style call**: `a b c` means `a(b, c)`. So `{a: 1 b: 2}`,
  `Row { Text {...} Text {...} }` on one line, or a `switch` with several
  branches on one line are **wrong**. Use one item per line, or commas
  (except for `switch` branches: each one must be on its own line).
- Comments: `// ...` on **their own line only**, and only **before a
  statement or expression** (top level, function bodies, blocks, widget
  children, array items). ⚠️ **Never put a trailing comment after code on the
  same line** (`let a = 1 // x` breaks parsing in a silent way). ⚠️ **Never put
  a comment before a `key: value` line** (widget prop or record field) **or
  before a `switch` branch**: it is a parse error. There are no block comments.
- Strings: `"..."` or `'...'`, escapes `\n \t \" \' \\ \0`. Type emojis
  and accented characters directly. Strings may span several lines. **There is
  no interpolation syntax**: use `string_format` (section 4.6).
- Numbers: `42`, `3.14`, `.5`, `1e3`, `1_000_000`, `0xFF`, `0b1010`.
- Literals: `true`, `false`, `null`.
- Identifiers: `[A-Za-z$][A-Za-z0-9_$]*` (or `_x...`). An arbitrary name is
  written `@"my name"`.

### 4.2 Declarations and assignment

```tal
// immutable binding
let a = 1
// mutable binding (state when at top level or in a widget)
var b = 2
// initialized to null
var c
// optional type annotation
var d: number = 3
// reassign (only `var`); triggers a re-render
set b = b + 1
// assign a record field (works even if `user` is a `let`)
set user.name = "Bob"
// assign an array index
set list[0] = "x"
// nested addresses are OK
set rows[i].done = true
```

Every `set` triggers a re-render. Stdlib functions that **mutate**
(`array_set`, `record_delete`) do **not** trigger one. Prefer the immutable
style: `set list = array_append(list, x)`.

### 4.3 Functions

```tal
// last expression = return value
fun add(a, b) { a + b }
// braces optional for a single expression
fun double(x: number): number x * 2
// generics (for the type checker only)
fun pair<T>(a: T, b: T): array<T> [a, b]
// lambda
let inc = (x) => x + 1
// single param without parentheses
let inc2 = x => x + 1
// multi-statement lambda
let handler = () => {
  log("clicked")
  set count = count + 1
}
// sugar for (x) => x.name
let getName = .name
```

- **No `return`, `break` or `continue`.** The value of a block is its last
  expression.
- Arguments can be positional, named, or both: `add(1, 2)`,
  `add(b: 2, a: 1)`. **Missing arguments are `null`.** Extra positional
  arguments are ignored (except by `log`).
- Boolean flag shorthand: `f(--verbose)` passes `verbose: true`,
  `f(-!verbose)` passes `verbose: false`.
- Shell-style calls: `log "a" "b"`, `add 1 2`. Avoid them in generated code;
  they mostly exist for the REPL.
- **Pipes**: `x | f(y)` means `f(x, y)` (the piped value becomes the **first**
  positional argument), and `x | f` means `f(x)`.

  ```tal
  items | array_filter(.done) | array_map(.title) | array_join(", ")
  ```

- Closures capture variables. Functions may call functions declared later in
  the file, and recursion works.

### 4.4 Control flow (everything is an expression)

```tal
if (x > 0) "pos" else if (x == 0) "zero" else "neg"
// without else, the value is null (renders nothing)
if (cond) Text { text: "shown" }

// one branch PER LINE, no commas; `_` is the default branch
switch (status) {
  "ok"    => Text { text: "fine" }
  "error" => Text { text: "bad", color: "red" }
  _       => Text { text: "unknown" }
}
// without a value: equivalent to switch (true)
switch {
  n < 0 => "neg"
  _     => "non-neg"
}

while (i < 10) {
  set i = i + 1
}

// the error is bound to `err`
try { risky() } catch { log(err.message) }
// postfix catch
let v = risky() catch "fallback"
// try without catch: null on error
let w = try risky()
```

There is no `for` loop: use `array_map`, `array_range(0, n)` or `while`.

### 4.5 Operators and data semantics

- Arithmetic `+ - * / %`, comparison `< <= > >=`, equality `== !=`, logic
  `&& || !`, unary `-`.
- ⚠️ `+` **does not coerce types**: `"a" + 1` and `1 + "a"` throw. Use
  `"a" + number_to_string(1)` or `string_format`.
- ⚠️ `< <= > >=` work **only on numbers**. For strings use
  `string_locale_compare(a, b) < 0`.
- `==` is strict equality, and **records and arrays are compared by
  reference** (`[1] == [1]` is `false`). `null == undefined` is true, so
  `x == null` is the right way to test for "missing".
- `&&` and `||` return operands, as in JS: `name || "Anonymous"`. Falsy values
  are `null`, `false`, `0`, `""`.
- Values: `number`, `string`, `boolean`, `null`, arrays `[1, 2]`, records
  `{a: 1, "b-c": 2}`, functions, bytes, Date objects (stdlib).
- Access: `r.a`, `r["a"]`, `arr[0]`. A missing key or index gives
  `undefined`, which behaves like `null` (`typeof` returns `"undefined"`).

### 4.6 Strings

```tal
string_format("Hello $name, you have $n messages", {name: user.name, n: number_to_string(n)})
"Total: $total" | string_format({total: number_to_string(total, precision: 2)})
// without values: $name is read from the LOCAL variables in scope
string_format("Hello $name")
```

### 4.7 Types (optional, advisory only)

```tal
type Todo = {id: string, title: string, done: boolean}
var todos: array<Todo> = []
var byId: dict<Todo> = {}
var maybe: string | null = null
fun f(cb: (x: number) => string): string { cb(1) }
```

Built-in types: `any null number string boolean bytes kinded-record`,
`array<T>`, `dict<T>`, records `{k: T}`, unions `A | B`, function types
`(a: T) => U`. Type errors are shown only on demand in the editor. They are
**never enforced at runtime**, so annotations are optional.

### 4.8 Modules

```tal
// lib.tas: only `let` and `fun` can be exported (not `var`)
export fun BigText(text) { Text { text: text, size: 2 } }
export let VERSION = "1.0"
```

```tal
// main.tas
let lib = import "lib"
lib.BigText { text: "Hello" }
```

On the web, `import "name"` loads the app saved under `name` (MongoDB backend
required). In Electron it loads `name.tas` next to the main file. The CLI does
not support imports. **Prefer single-file apps** unless the user asks for a
shared library.

---

## 5. UI model

### 5.1 Widget syntax

```tal
// props are `key: value` lines (no comment allowed right before a prop)
Button {
  text: "Save"
  disabled: !isValid
  onClick: () => save()
}
Column {
  gap: 1
  // children: any expression that is not `key: value`
  Text { text: "child 1" }
  "a plain string is rendered as Text"
  42
  // null children are ignored
  if (cond) Loader {}
  // arrays of widgets are flattened
  items | array_map(it => Text { text: it.name })
}
// commas when on one line
Button { text: "Yes", onClick: confirmIt }
```

Prop names `kind` and `children` are reserved. Flag shorthand: `--outline`
means `outline: true`.

**Layout modifiers** are applied with a pipe on a child of a
`View`/`Row`/`Column`:

- `widget | flex(1)` sets its flex-grow, to fill the remaining space.
- `widget | scroller` makes it grow and scroll when content overflows. Put it on
  the root `Column` for long pages.

### 5.2 Two-way binding: `bindTo`

Input widgets (`InputText`, `CheckBox`, `Switch`, `Radio`, `Select`, `Pager`,
`Tabs`, `InputFile`) accept `bindTo: <address>`, where the address is a `var`,
`record.field` or `array[i]`. It expands to `value: <address>` plus an
`onChange` that does `set <address> = newValue`.

```tal
InputText { bindTo: form.email, placeholder: "Email", type: "email" }
// works on list items too
CheckBox { bindTo: todo.done, label: todo.title }
// manual form
InputText { value: n, onChange: v => set n = string_to_number(v) }
```

### 5.3 Custom widgets (components) and local state

```tal
// `children` receives the child nodes
fun Card(title, children) {
  // LOCAL state, persists across renders
  var expanded = true
  View {
    padding: 0.5
    backgroundColor: "#f4f4f8"
    Column {
      Row {
        Text { text: title, weight: "bold" } | flex(1)
        Button { text: if (expanded) "−" else "+", link: true, onClick: () => set expanded = !expanded }
      }
      if (expanded) children
    }
  }
}

Card {
  title: "Details"
  Text { text: "Inside the card" }
}
```

- Call components with the **widget syntax** (`Card { ... }`). Calling
  `Card(...)` as a plain function gives it no persistent local state.
- Every top-level expression in a widget function body becomes a rendered
  child (declarations and `null` are ignored). Return **one root layout**
  (`Column`/`Row`/`View`) to keep control of the layout.
- ⚠️ **Every `let`/`var` declared directly in a widget function body is
  evaluated only once, when the widget is created**, and keeps that value on
  later renders. This is what makes `var` local state persist, but it also
  freezes derived values: `let total = price * qty` will **not** update. For
  derived values, use a local function (`fun total() { price * qty }`, called
  as `total()`), an inline expression, or a `let` inside a nested block
  `{ ... }`. The same applies to top-level `let`/`var`: they are computed once
  at startup. Props (the function parameters) are always up to date.
- Lifecycle hooks, only inside widget functions (including `export fun App`):
  - `on_create(() => ...)` runs once when the widget is created. It may be
    async, which makes it **the place to load data**.
  - `on_destroy(() => ...)` runs when the widget is removed.
  - `watch(() => expr, (old, new, first) => ...)` runs when `expr` changes
    (compared by reference, with a shallow comparison for arrays).

### 5.4 Async data loading pattern

```tal
fun UserList() {
  var users = null
  var error = null

  fun load() {
    set error = null
    try {
      let res = http_request("GET", "https://api.example.com/users")
      set users = json_parse(res.body)
    } catch {
      set error = err.message
    }
  }

  on_create(load)

  Column {
    Button { text: "Reload", onClick: load }
    if (error != null) Text { text: error, color: "red" }
    else if (users == null) Loader {}
    else users | array_map(u => Text { text: u.name })
  }
}
```

⚠️ Calling `http_request(...)`, `storage_read(...)` or another async function
**directly in the widget tree** fails with *"Unexpected async result"*. Load
the data into a `var` from `on_create`, `watch` or a handler, and render the
`var`.

Long-running work: `spawn(() => ...)` runs a function in the background and
returns a task; `wait([t1, t2])` waits for tasks. A polling loop is
`spawn(() => while (true) { ...; sleep(5000) })`. Write it on several lines,
because `;` does not exist; note that the loop keeps running after the widget is
destroyed unless you stop it with a flag in `on_destroy`.

### 5.5 Errors in the UI

Runtime errors during render show an inline red box with a *Retry* button.
Errors in handlers show a notification, with details in the devtools console.
Use `try`/`catch` around I/O and display a friendly message.

---

## 6. Widget reference

Common input props (`InputProps`): `value`, `onChange: newValue => ...`,
`disabled: boolean`, plus `bindTo`. "label" means an optional
`label: string`. Options are `string | {value: string, label: string}`.

| Widget | Props | Notes |
|---|---|---|
| `View` | `layout` (`"flex-row"`/`"flex-column"`), `gap`, `padding`, `wrap`, `scroll`, `width`, `height` (number or CSS string such as `"360px"`, `"100dvh"`), `backgroundColor`, children | Generic container. |
| `Column` | same as `View` without `layout` | Vertical stack. |
| `Row` | same as `View` without `layout` | Horizontal. Scrolls horizontally unless `wrap: true`. |
| `Text` | `text` (string or number), `size` (relative, 1 = base), `weight` (`light`/`normal`/`bold`), `color`, `align` (`left`/`center`/`right`), `wrap`, `ellipsis`, `preformatted` (monospace), `copy` (copy button), `line` (`under`/`over`/`through`) | Long text needs `wrap: true`. |
| `Md` | `doc` (markdown string) | Rendered markdown. |
| `Html` | `html`, `root` (tag, default `div`), `onCreated: domNode => ...` | Raw HTML, an escape hatch (inline SVG, custom styling). |
| `Image` | `url`, `size` (`fit`/`original`/`standard`) | |
| `Link` | `text`, `url` **or** `onClick` (exclusive), `disabled`, `secondary` + Text props | |
| `Button` | `text`, `onClick`, `confirm` (message, asks for confirmation first), `disabled`, `secondary`, `outline`, `link`, `shortcut` (single key) | |
| `InputText` | input props (string), `placeholder`, `multiline`, `type` (`text`/`email`/`url`/`password`), `onSubmit` (Enter) | `multiline` and `type` are exclusive. |
| `CheckBox` / `Switch` | input props (boolean), `label`, `secondary` | |
| `Radio` | input props (string), `option` (the value this radio sets), `label`, `secondary` | One `Radio` per option, all bound to the same variable. |
| `Select` | input props (string), `options`, `placeholder` | |
| `Tabs` | `options: [{value, label}]`, `value`/`onChange` or `bindTo`, `after` (widget after the tabs) | Renders only the tab bar: render the content yourself with `switch`. |
| `Pager` | input props (number = current page, starting at 1), `max`, `perPage`, `showPrevNext`, `size` | |
| `Table` | `values` (array), `columns`, `_key: row => id`, `striped` (default true), `bordered`, `noHeader`, `noHighlight` | `columns` items are a field name string, or `{description, display: row => Widget, sort: row => value, width, useRemaining: true}`. Without `columns`, all fields are shown. |
| `Loader` | `size` (`sm`/`md`/`lg`), `primary`, `secondary`, `value` + `max` (progress bar) | |
| `Overlay` | `title`, `onClose`, `position` (`center`/`left`/`right`/`top`/`bottom`), `modal` (default true), `size` (`m`/`l`/`xl`), `noFrame`, children | Show with `if (open) Overlay {...}`. Close by setting the flag to false in `onClose`. |
| `WindowFrame` | `onClose`, `drag` (Electron), children | Custom window chrome, mostly for Electron. |
| `Snippet` | `text`, `language` (`html`/`javascript`/`json`/`xml`/`css`/`text`), `format`, `noMaxHeight` | Code display. |
| `Debug` | `value`, `force`, `extend` (levels expanded), `widget` | Inspector, hidden unless devtools Debug is on (or `force: true`). |
| `Terminal` | `process` (from `process_pty_create`) **or** `ssh` (from `ssh_exec`) **or** `stream` + `onData` + `onResize`, `rows` | Interactive terminal. |
| `InputFile` | input props (string path), `placeholder` | **Electron only.** |

**Themes** (they change the look, not the API): `html`, `toy-box` (default),
`twbs`, `twbs-dark`, `nes-css`, `98`, `dark-orange`, `mozaic-lm`, `dkt`. To
select one: `set_system_property("theme", "twbs")`. Styling is mostly limited
to widget props: there is no custom CSS except through `Html`.

---

## 7. Standard library (compact reference)

Notation: `[A]` = **async only** (handlers, `on_create`, `watch`, `spawn` and
top level only, never in render). Everything else is sync and usable anywhere.
Parameters in `(named)` must be passed by name. A missing argument is `null`.

### Core
- `log(value, ...more)` logs to the devtools console and returns `value`.
- `default(value, orElse)` returns `value ?? orElse`.
- `typeof(v)` returns `"number" | "string" | "boolean" | "array" | "record" | "null" | "undefined"` (functions report `"record"`).
- `throw(errorOrMessage)`.
- `copy(text)` copies to the clipboard (browser).
- `set_system_property(key, value)`, where the key is `"title"` (window title), `"theme"` or `"useSystemBrowser"` (Electron).
- `exit(code)` (Electron/CLI only).
- `notify(title, body, modal)` `[A]` shows a desktop notification (asks for permission).
- `eval_js(code, contextRecord)` evaluates a **JS expression** with variables. It is an escape hatch, so use it sparingly.
- Widget hooks: `on_create(fn)`, `on_destroy(fn)`, `watch(exprFn, actionFn)`.
- Layout: `flex(widget, n)`, `scroller(widget)`.
- Concurrency: `spawn(fn)` returns a task; `sleep(ms)` `[A]`; `wait(tasks)` `[A]` returns their results.

### Arrays (they return new arrays unless noted)
`array_append(a, v)`, `array_concat(a, b)`, `array_contains(a, v)`,
`array_filter(a, (item, i) => bool)`, `array_find(a, pred)` (null if not
found), `array_find_index(a, pred)` (null if not found),
`array_map(a, (item, i) => v)`, `array_flat_map(a, fn)`,
`array_map_parallel(a, fn)` `[A]`, `array_reduce(a, (acc, x) => acc)` (no
initial value: starts with the first element), `array_sort(a, (x, y) => number)`,
`array_reverse(a)`, `array_unique(a)`, `array_skip(a, n)`, `array_take(a, n)`,
`array_get(a, i)`, `array_remove(a, index)`, `array_set(a, i, v)` (**mutates**),
`array_length(a)` (0 if null), `array_join(a, sep)`,
`array_range(from, to, step)` (`to` excluded),
`array_group(a, keyFn, valueFn?)` returns a dict of arrays,
`array_group_unique(a, keyFn, valueFn, accumulator)`.

Generic variants (arrays; `map` also works on streams and single values):
`map`, `map_parallel` `[A]`, `flat_map`, `filter`, `find`, `find_index`,
`sort`, `reverse`, `reduce`, `contains`, `length` (array or string), `unique`,
`skip`, `take`.

⚠️ `array_map` and `array_flat_map` accept async mappers, but `array_filter`,
`array_sort`, `array_reduce` and `array_find` need **sync** callbacks.

### Strings
`string_length`, `string_lower`, `string_upper`, `string_trim`,
`string_trim_start`, `string_trim_end`, `string_split(s, sep)`,
`string_slice(s, start, end?)`, `string_contains(s, search, ignoreCase?)`,
`string_starts_with`, `string_ends_with`,
`string_replace(s, search, replace)` (**first occurrence only**),
`string_repeat(s, n)`, `string_pad_start(s, len, fill?)`, `string_pad_end`,
`string_locale_compare(a, b)`, `string_format(template, values?)`,
`string_to_number(s)` (NaN on failure), `string_to_bytes(s, encoding)`
(`utf-8`/`base64`/`base64url`), `string_percent_encode(s, safe?)`,
`string_percent_decode(s)`.

### Numbers
`number_to_string(n, precision: 2 (named), base: 16 (named), code: true (named))`,
`number_round(n, precision?)`, `number_floor`, `number_ceil`, `number_trunc`,
`number_abs`, `number_sign`, `number_is_nan`, `number_random()` (in [0,1)),
`number_randint(min, max)` (inclusive).

### Records / dicts
`record_keys`, `record_values`, `record_entries` (`[[k, v], ...]`),
`record_from_entries`, `record_get(r, k)`, `record_has(r, k)`,
`record_set(r, k, v)` (new record), `record_merge(r, other)` (new record, shallow),
`record_exclude(r, k)` (new record), `record_delete(r, k)` (**mutates**).

### JSON, regexp, misc
- `json_parse(stringOrBytes)`, `json_stringify(v, pretty?)`, `jmespath_search(json, query)`.
- `regexp_test(str, re, multiline?, ignoreCase?)`, `regexp_find(str, re, ignoreCase?, multiline?)` (first match or null), `regexp_find_global` (all matches), `regexp_find_groups` (`[full, g1, ...]` or null), `regexp_find_groups_global`. Regexps are strings, so escape the backslashes: `"id=(\\d+)"`.
- `uuid_v4()`.
- `bytes_to_string(bytes, encoding?)`, `bytes_from(b1, b2, ...)`.
- `cheerio_load(html)` and `cheerio_find(doc, selector)` parse and scrape HTML.

### Dates (Date objects; getters are **UTC**)
`date_now()`, `date_from_iso_string(s)`, `date_to_iso_string_utc(d)`,
`date_year`, `date_month` (**0-11**), `date_day_of_month`, `date_day_of_week`
(0 = Sunday), `date_hours`, `date_minutes`, `date_seconds`,
`date_milli_seconds`, `date_to_timezone(d, "Europe/Paris")`,
`date_current_timezone()`, `human_date(dateOrIso)` (for example "Yesterday" or
"14:05").

### Persistence: browser storage `[A]`
`storage_read(key)` (null if absent), `storage_write(key, value)`
(JSON-serializable), `storage_remove(key)`, `storage_list()`. It is backed by
the **browser's localStorage**: per browser and per origin, not shared between
users or devices.

```tal
var notes = default(storage_read("notes"), [])
fun persist() { storage_write("notes", notes) }
```

### HTTP `[A]` (proxied by the backend)
- `http_request(method, url, headers?, body?, allowErrorStatusCode?, insecure?)`
  returns `{status, headers, body}`. `headers` is `[["name", "value"], ...]` and
  `body` is a **bytes** value: use `json_parse(res.body)` or
  `bytes_to_string(res.body)`. Status codes other than 2xx **throw** unless
  `allowErrorStatusCode: true`.
- `http(url, body?, headers: ..., get/post/put/delete/patch/head: true, method: "...")`
  is the short form, for example `http("https://x/api", --post, body: json_stringify(data))`.
- `http_request_form(method, url, headers, elements, ...)` sends multipart
  data, with `elements: {field: {sourceKind: "string" | "file", value}}`.

### Databases `[A]` (through the backend; credentials live in the source, see `secret`)
- `pg_query(uri, query, params?, ssl?, insecure?)` uses placeholders `$1, $2...` and returns the rows.
- `sqlite_query(uri, query, params?, forceResult?)`, where `uri` is a file path **on the backend host**. It returns rows for SELECT, otherwise `{changes, lastInsertRowid}`.
- `mongodb_find(uri, collection, query?, options?)`, `mongodb_insert_one(uri, collection, data, options?)`, `mongodb_update_one(uri, collection, query, data, options?)`, `mongodb_delete_one(uri, collection, query, options?)`, `mongodb_delete_many(uri, collection, query, options?, confirm?)` (asks for confirmation by default).
- `redis(url, command, args?, insecure?)` returns bytes.

### System `[A]` (runs **on the backend host**; may be disabled with `DISABLE_PROCESS_OPS`)
- `process_exec(name, args, cwd: .., env: .., timeout: ..)` returns `{exitStatus, pid, stdout}` (stdout is bytes).
- `process_pty_create(...)` (use with the `Terminal` widget), `process_pty_write`, `process_pty_resize`, `process_pty_wait`, `process_kill(pid, signal)`.
- `ssh_exec(command, env, timeout, host, port, username, password, pty)`, `ssh_write`, `ssh_resize`, `ssh_wait`.
- `fs_read(path)` returns the bytes of a file on the backend host.
- Streams: `stream_create()`, `stream_write(s, data)`, `stream_read(s)` `[A]`, `stream_merge(a, b)`.
- `rpc(command, body, headers)` is a raw backend call. Avoid it.

### Secrets `[A]`
`secret_create("plain")` returns an encrypted string (it asks for a
password). Store the encrypted string in the source and decrypt it at runtime
with `secret("...encrypted...")`, which asks for the password once. Use this
instead of hard-coding tokens or passwords. The editor can also convert a
selection to a secret.

---

## 8. Conventions for well-formed apps

1. Start with `set_system_property("title", "<App name>")`.
2. Declare a `type` for the main records, then the global `var` state, then the
   helper functions, the components and finally the UI (or `export fun App`).
3. Keep **one root `Column { padding: 0.5 ... } | scroller`** for pages that can
   grow.
4. Update state **immutably** with `set` (`array_append`, `array_filter`,
   `record_merge`...) so that re-renders happen.
5. Give every list rendered in a `Table` a `_key`. Use `uuid_v4()` for ids.
6. Put I/O in handlers and `on_create`, show a `Loader` while loading, and wrap
   it in `try`/`catch` to display errors.
7. Persist with `storage_write` after each change that must survive a reload
   (or use a DB function if the data must be shared).
8. Use `Button { confirm: "Delete?" ... }` for destructive actions.
9. Format the code like the platform formatter: two-space indent, one prop per
   line when there is more than one, aligned `key: value`.

---

## 9. Complete example

```tal
set_system_property("title", "Todos")

type Todo = {id: string, title: string, done: boolean}

var todos: array<Todo> = []
var draft = ""

fun persist() { storage_write("todos", todos) }

fun addTodo() {
  if (string_trim(draft) != "") {
    set todos = array_append(todos, {id: uuid_v4(), title: string_trim(draft), done: false})
    set draft = ""
    persist()
  }
}

fun removeTodo(id) {
  set todos = array_filter(todos, t => t.id != id)
  persist()
}

export fun App() {
  var filter = "all"

  on_create(() => set todos = default(storage_read("todos"), []))

  // A function, not a `let`: a `let` here would be computed only once (see 5.3)
  fun visible() {
    todos | array_filter(t => switch (filter) {
      "done" => t.done
      "todo" => !t.done
      _      => true
    })
  }

  Column {
    padding: 0.5

    Text { text: "My todos", size: 2, weight: "light" }

    Row {
      InputText {
        bindTo:      draft
        placeholder: "What needs to be done?"
        onSubmit:    addTodo
      } | flex(1)

      Button { text: "Add", onClick: addTodo, disabled: string_trim(draft) == "" }
    }

    Tabs {
      bindTo:  filter
      options: [
        {value: "all", label: "All"}
        {value: "todo", label: "To do"}
        {value: "done", label: "Done"}
      ]
    }

    if (array_length(visible()) == 0) Text { text: "Nothing here", color: "gray" }
    else Table {
      _key:     .id
      noHeader: true
      values:   visible()
      columns:  [
        {
          description: "Done"
          display:     t => CheckBox {
            value:    t.done
            onChange: v => {
              set t.done = v
              persist()
            }
          }
        }
        {description: "Title", display: t => Text { text: t.title }, useRemaining: true}
        {
          description: ""
          display:     t => Button {
            text:    "Delete"
            outline: true
            confirm: "Delete this todo?"
            onClick: () => removeTodo(t.id)
          }
        }
      ]
    }

    Text {
      text: string_format("$n item(s) left", {
        n: number_to_string(array_length(array_filter(todos, t => !t.done)))
      })
      size: 0.8
    }
  } | scroller
}
```

---

## 10. Validating your code

If you have access to this repository (`npm ci && npm run build` done), check
the **syntax** with:

```bash
node --input-type=module -e "import {parse} from './packages/tal-parser/dist/index.mjs'; import fs from 'fs'; parse(fs.readFileSync(process.argv[1],'utf8'), process.argv[1]); console.log('OK')" my-app.tas
```

You can run **non-UI logic** with `bin/tas < script.tas`; it ignores the type
noise it prints. Widgets are not available in the CLI. The final check of UI
behavior is done in the web or Electron client (section 2). Before handing
over, review the code against the checklist:

- [ ] no `;`, no trailing `//` comments, no comment before a `key: value` line or a `switch` branch, one statement per line;
- [ ] commas between items on the same line (props, record fields, children);
- [ ] `switch` branches on separate lines;
- [ ] no `+` between a string and a number;
- [ ] no async call (`[A]`) directly in the UI tree;
- [ ] derived values in widgets are functions or inline expressions, not `let` (5.3);
- [ ] components are called as `Comp { }`, and `watch`/`on_create` are used only inside widget functions;
- [ ] state updates go through `set`.

---

## 11. Limitations: tell the user when they matter

The language and runtime:
- No `return`/`break`/`continue`, no `for` loop, no classes, no
  string interpolation syntax, no `;`, no block or trailing comments.
- No implicit type conversion (`"a" + 1` fails); ordering operators only work
  on numbers.
- Type annotations are advisory and are not enforced at runtime.
- Rendering is synchronous: async data must go through state (section 5.4).
- A `let` in a widget body is computed only once (section 5.3): derived values
  need functions.

UI:
- The widget set is fixed (section 6). There are **no charts, date pickers,
  drag and drop, rich text editor, file upload on the web or custom CSS**.
  Workarounds: the `Html` widget (inline SVG/HTML, for example simple charts)
  or `eval_js`. Say when a workaround is a hack.
- There is no router and no access to the URL or query parameters. Build
  multi-screen apps with a state variable plus `switch`/`Tabs`.
- There are no timers other than `spawn` plus `while` plus `sleep` (polling).
- The look depends on the selected theme and only a few style props exist.

Data and environment:
- `storage_*` is browser localStorage: data is local to one browser and not
  shared. Shared data needs MongoDB, PostgreSQL, Redis or SQLite through the
  backend, which the user must provide (URI and credentials; use `secret`).
- All HTTP, DB, process, SSH and FS calls go through the TAP backend. They need
  it to be running, and they run **on the backend host** (process ops may be
  disabled with `DISABLE_PROCESS_OPS`).
- Some features only work in some runtimes: `InputFile`, `exit`,
  `useSystemBrowser` and `WindowFrame drag` need Electron; `copy` and `notify`
  need a browser; the CLI has no widgets and no imports.
- `import` needs the MongoDB backend on the web, or sibling files in Electron.
- There is no authentication or multi-user model: an app runs with the
  privileges of the backend.

If a request clearly exceeds these limits (for example a public multi-user
service with logins, heavy real-time graphics, or native mobile features),
explain it before writing code and propose the closest feasible version.
