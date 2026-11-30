# 15 — Lowering to Go

Hive lowers to Go, and the Go toolchain turns that into the executable. You never
have to read the result, but a handful of Hive's rules are easier to trust once
you know what they become.

The whole program becomes **one Go package**, plus one package per imported Go
file, plus a generated `hive` runtime package.

## 15.1 The mapping

| Hive | Go |
| --- | --- |
| `proc` / `func` | an ordinary `func`; `proc main(): void` → `func main()`, its body a closure followed by `hive.MainReturned()`, which waits for any window still open |
| `query q(p: Str): Row[dyn]` | a function returning SQL text with `?` plus the bound args |
| `type T { }` / `type T { A {..} B }` | a `struct` / an `interface` + one struct per variant, and an `init` that registers the variants' order for `sort` |
| fields declared outside any variant | appended to **every** variant struct, each read through a getter on the interface: `e.at` → `e.sharedAt()` |
| `Str` `Int` `Float` `Bool` `Atom` | `string` `int` `float64` `bool` `hive.Atom` |
| `Str[3]`, `Str[dyn]`, `Str[]` | `[]string` — all three, which is why value semantics exist |
| `UInt4`, `Int12`, `Float32` | the smallest Go type that holds one: `uint8`, `int16`, `float32`, every result trimmed back to its width by `hive.TrimU` / `hive.TrimS` |
| `UInt8[dyn]`, a width Go has | `[]uint8` |
| `UInt4[dyn]`, any other width | `hive.Packed[uint8]`, its values back to back in `uint64` words: `v[i]` is `v.At(i)` and `v[i] = x` is `v.Set(i, x)` |
| `p(v[i])`, `v` packed, into a `mut` parameter | `v[i]` copied out, `p(&copy)`, and the copy written back by `hive.PutBack` |
| `test "..." { }` | a `t.Run(...)` in a generated `main_test.go`, run by `go test` |
| `assert c` (ordinary code) | `hive.Assert(c, "c")` — a panic quoting `c`; a comparison goes through `hive.AssertCmp` with both sides |
| `assert c` (inside a `test`) | a recorded failure quoting `c` and, for a comparison, both sides |
| `mut` (on a declaration) | nothing at all: it is compile-time only |
| `mut b = a` (both `mut`, owns storage) | no variable — `b` compiles to `a`, so one slice header is shared |
| `ys := xs` (needs a copy) | a generated deep clone, chosen by the static type |
| `f(mutVec)` (argument names `mut` storage) | `f(hive.CloneVec(mutVec))` |
| `p(v: mut T)` (a `mut` parameter) | `p(v *T)`, read and written through `(*v)` |
| `p(mutVec)` (waited for) | `p(&mutVec)` — the callee writes the caller's own storage |
| `async p(mutVec)` (fired off) | `{ _a0 := hive.CloneVec(mutVec); go p(&_a0) }` |
| `proc(mut T, U): R` (a function type) | `func(*T, U) R` — a call through one hands over the address exactly as `p(mutVec)` does |
| `spawn(h, s)` / `spawn(h, s, #N)` | `hive.SyslinkSpawn(h, name, s, ..)`: each turn calls `h(&state, msg)` and replies with what it returns — a deep copy for a caller on this node |
| `hive.ui.window(t, v, u)` | `hive.UiWindow(t, v, u)`: a handler that is `u`, remembered as a window so that `spawn` opens one |
| `f(x)` / `async f(x)` | a plain call / `go f(x)` |
| `x := async f(a)` | `_task_x := hive.Spawn(..)`, and every read of `x` becomes `_task_x.Await()` |
| `f(x) with timeout ms` | `hive.AwaitTimeout(hive.Spawn(..), ms)` → a `Result` |
| `f(x) with compiler` | a read of `_baked_<decl>_<line>_<col>`, copied: `baked.go` declares it as the Go literal of the answer, which `bake.go` — built with the `hivebake` tag, and run by the build — wrote down |
| `await [f(a), f(b)]` | `hive.AwaitAll(..)` over one `hive.Spawn` each → a statically-sized vector |
| `addr(m)` / `async addr(m)` | a send that waits for its answer / `hive.SyslinkSend(..)`, which cannot fail |
| `append(v, x)` (a statement) | `v = append(v, x)` — Go's own, with the new header written back |
| `prepend(v, x)` / `drop(v, a, b)` | `hive.Prepend(&v, x)` / `hive.Drop(&v, a, b)` — the address, since both rewrite the header |
| `for each x in v { }` | `for _, x := range v { }` |
| `a & b`, `a \| b`, `a ^ b`, `~a` | Go's own `&`, `\|`, `^`, `^a`; a sized result of `~` trimmed back to its width |
| `a << n`, `a >> n` | `hive.Shl(a, n)` / `hive.Shr(a, n)`, so two literals shifted past the width wrap rather than being refused by Go; `<<` on a sized integer trimmed |
| `<<<a, b, payload>>>` | a function literal filling a `hive.BitWriter` part by part, answering its `[]uint8` |
| `x is <<<v: UInt4, ...rest>>>` | a function literal reading a `hive.BitReader` field by field, answering each binding and whether all of it matched, in the `if`'s own header |
| `x is Result.Ok(v)` / `x is T.Variant(a, _)` | `IsOk()` + accessor / a type assertion, which takes the union — a variant built on the spot is converted to it first; `_` binds nothing |
| `x is T.Variant(a) && a > 0` outside an `if` | the guards that `if` would write, inside a `func() bool { … }()` answering whether they all held |
| `if <call> is Result.Ok(v)` | one `if` with an init slot, so the call is evaluated once |
| `switch a, f() { P, Q { } _, _ { } }` | `f()` bound once to a hidden name, then the `if` chain the arms spell over `a` and that name; a last arm of only `_` is its `else` |
| `P := f() else { Q { } }` then the rest of the block | the `switch f() { P { the rest of the block } Q { } }` it is |
| `"{a} and {b}"` | concatenation, non-`Str` pieces via `hive.ToStr` |
| `[x, y] + [z]` / `v1 == v2` | `hive.Concat(..)` / `hive.VecEq(..)` (structural) |
| `t[1:3]` | `t[1:4]` — Hive's high bound is **inclusive** |
| `#Atom` | a small integer constant + a generated atom table |
| `a / b`, `a ** b`, `a % b` | `hive.DivInt`, `hive.PowInt`, `hive.ModInt` ([05](05-expressions.md#57-arithmetic-at-the-edges)) |
| `echo v` / `panic v` | `fmt.Println(v)` / `panic(hive.Show(v))` |
| `f` (bare reference) / `f(a, _, c)` | the function value / a closure whose parameter is the hole, inside a function literal called on the spot with `a` and `c`, so they are captured as they were |
| `f(b: g(), a: h())` (named, out of order) | a function literal called on the spot with `g()` and `h()` in written order, which calls `f` in parameter order |
| `_ := e` / `_ := async f()` | `_ = e` / a `hive.Spawn` nobody waits for |
| `func f(v: T[]): T` at `T = Str` | `func f_Str(v []string) string` — one copy per instantiation |
| `hive.file.csv(p, s)` / `hive.sql.run(conn, q(..))` / `hive.sql.unsafe(conn, t)` | `hive.ReadCsv(..)` / `hive.SqlRows(..)` — `hive.SqlTable(..)` for a query declared as a `Table` — / `hive.SqlQuery(..)`, each → a `Result` |
| a `hive.*` library call | a call of the same name on the generated `hive` runtime package (`hive.time.now` → `hive.TimeNow`) |
| `T.decode(t, c)` / `T.Variant.decode(t, c)` | `hive.JsonParse(t, jsonDecode_T)` / `hive.JsonParse(t, jsonDecode_T_Variant)` — `c` names the format and is not itself evaluated |
| `encode(v, c)` | `jsonEncode_T(v)` for a declared `T`, else the encoder for the scalar or vector it is — written at the call site from the format `c` names, never a runtime call |
| `x is P(Q)` / `x is P(3)` | `x is P(t) && t is Q` / `x is P(t) && t == 3`, desugared by the parser with `t` a name no program can write — so the Go is the hand-written chain's, names aside |
| `ui.row(..)`, or `web.httpServe(..)` after `import hive.net as web` | nothing — the short name is resolved during flattening, so the emitter only ever sees `hive.ui.row` and `hive.net.httpServe` |
| `hive.map.Map<Str, Int>` | `hive.Dict[string, int]` — a key order beside a Go map |
| `import ./util.go`, then `util.slugify(s)` | the file compiled as its own package, plus a wrapper `func util_0_slugify(s string) string { return ffi_util_1.Slugify(s) }`, with a copy around every value that owns storage |
| `Msg.Changed(_)` (a constructor hole) | `func(_h0 string) Msg { return Msg(MsgChanged{Text: _h0}) }` |
| `ui.row(attrs, kids)` / `ui.Tone.Danger()` | `hive.UiRow(..)` / `hive.Tone("Danger")` |
| `Result<T, E>`, `Table`, `hive.file.TableError` | provided by the runtime package |
| `hive.file.FileError` and the library's other error unions | a union declared in the program like any other, plus `lift_hive_file_FileError`, which turns the runtime's struct — its `Reason` naming the variant — into one; a call answering with one is wrapped in `hive.LiftBad(.., lift_..)` |
| `Address<M>` | `hive.SyslinkAddress`, whatever `M` is: the mailbox type is the checker's, and the digest on the wire guards it at run time |

## 15.2 Two rules worth stating outside the table

**Returning on every path.** For an accepted callable that doesn't syntactically
end in `return`, the emitter appends a `panic("hive: unreachable")` to satisfy
the Go compiler. It is genuinely unreachable, because
[04](04-declarations.md#44-returning-on-every-path) already proved it.

**Go keywords.** A Hive identifier that happens to be a Go keyword but not a Hive
one (a variable or function named `map`, `range`, `select`, …) is suffixed with
`_` in the generated Go — consistently at its definition and every use — so it
never collides with Go's own grammar.

## 15.3 Local type inference in the emitter

The emitter runs a lightweight type-inference pass over locals so overloaded
syntax picks the right lowering: `+` on vectors versus strings versus numbers,
atom → `Str` coercions, zero-safe division, vector literal element types.

It refuses nothing. A construct with **no honest lowering** is the checker's to
reject, before any Go is written ([18.2](18-conformance.md#182-this-implementation)),
and the one thing a value cannot say for itself — what an empty
`hive.map.new()` holds — the checker settles from where it lands and hands over.

## 15.4 Source positions

The generated Go carries `//line` directives pointing back at the `.hive` file,
so a panic's stack trace and a test failure both name the author's file and line
rather than the compiler's. A `//line` directive has to start at column 1, which
is why the generated code is laid out the way it is.

## 15.5 The generated project

```
<entry>.hive-build/
	go.mod
	main.go              the whole program, one package
	main_test.go         only for a test run
	hive/
		runtime.go       always
		conv.go          only if the program references hive.conv
		json.go          only if ...
		...
	ffi_<name>_<n>/      one package per imported Go file
```

`go.mod` names no dependency unless the program reached for one of the two
modules that have any ([14](14-stdlib.md)). A build that sees a third-party
import in an FFI file runs `go mod tidy` first.

Its `go` line is the oldest Go line still given security fixes when the
compiler was released, and the oldest toolchain the compiler builds with: `build`,
`run`, `test`, `export` and `install` refuse an older `go` before compiling
anything, naming both versions.

## 15.6 Building for another platform

Because the last step is the Go toolchain, a Hive program is built for another
platform the way any Go program is — by telling the toolchain which one.
`hive build` takes a **target**, and nothing else does:

```
hive build main.hive --target linux/arm64
hive build main.hive --target=windows/amd64
```

A target is a `goos/goarch` pair, and **the pair is checked before anything is
compiled** — `go tool dist list` names every one the toolchain knows, and one it
does not name is refused there and then rather than ten seconds later, by a
build failing in a language you did not write. The list is asked for rather than
kept anywhere, so a platform Go learns tomorrow needs no change here. A platform
that does not exist is a mistake in what was typed, so it is reported as one:
`hive: ...`, where the other command-line mistakes are, rather than against a
line of a program that has nothing wrong with it.

**What comes out says what it is for.** A host build of `main.hive` is `main`,
and a cross build is `main-linux-arm64` — two files that cannot run in the same
places must not answer to one name, and a cross build that quietly replaced the
local one would only be found out by running it. The `.exe` follows the
*target*: `--target windows/amd64` writes `main-windows-amd64.exe` from any
machine.

**`CGO_ENABLED=0` goes with a cross build and only with one.** Everything the
runtime is made of is Go, so no Hive program needs a C compiler — and a C
*cross*-compiler is the one thing a machine with the Go toolchain on it cannot
be assumed to have. A build for the machine it is running on is given no
environment at all, and is therefore byte for byte the build it always was.

**A windowed program is linked without a console.** Windows gives every
executable one, so a program that opens a `hive.ui.window` would arrive
beside a terminal nobody asked for. `hive build` passes `-H=windowsgui` for a
Windows target when the program opens a window, and for no other program: a
program that serves a page prints, and a print with no console goes nowhere.
`hive run` never passes it either — the shell it was typed in is where a
program's own output belongs.

**A program's icon is linked as a resource.** Any program may ship
`assets/icon.png` beside its entrypoint, windowed or not. A PE carries its icon
in a resource section and nowhere else, so a build for Windows that found one
writes a small Go program into the build directory, runs it once to produce
`rsrc_windows_<arch>.syso`, and removes it — the Go linker takes any `.syso`
beside the package it links, and the name keeps it out of a build for anywhere
else. The generator runs for **this** machine while the object it writes is for
the target, since a cross build's generator would be a program this machine
cannot run. An architecture it has no machine type for gives the file none.
Windows is the only platform whose executables carry an icon at all; a build for
anywhere else writes no object, and a windowed program's window links the same
image whatever the platform ([14.15](14-stdlib.md#1415-hiveui)).

`--target` is a flag of `build` and of `export`, the two commands that write
something for a platform. `check` and `emit` compile nothing, `test` and
`container` are about this machine, and each of them **refuses** the flag rather
than accepting and ignoring it. `run` is the exception that proves it: everything
after the entrypoint there belongs to the program being run, so `--target` is
passed straight through to it, unread.

## 15.7 Packaging an app

`hive build` writes a program. **`hive export` writes an app** — the same program
with the one thing a handset needs to start it:

```
hive export chat.hive --target android/arm64
```

writes `chat-android-arm64.apk`, installable as it stands.

**The window needs nothing new.** A `hive.ui.window` already serves its own page
over loopback with every asset embedded ([14.15](14-stdlib.md#1415-hiveui)), so
what shows it on a handset is the WebView the platform already has. The program
is not told it is on a phone; it serves the tree it would serve a browser.

**`android/arm64` and no other Android target.** It is the only one Go links
without a C cross-compiler — the one thing a machine with the Go toolchain on it
cannot be assumed to have — so `android/386`, `android/amd64` and `android/arm`
are **refused by name** rather than failing ten seconds later in a language
nobody here wrote. It is also what a handset is.

**A program with no window is refused.** An app whose activity shows nothing has
no way to be started and nothing to see, so `export` says so and stops; `hive
build` is what compiles a program that serves or prints.

**What the file holds.** The program as `lib/arm64-v8a/libhiveapp.so` — named
that because only a `lib*.so` is extracted into the one directory an app may
execute from — beside a fixed WebView host, a binary `AndroidManifest.xml`, and
`assets/icon.png` as the launcher icon where the program ships one. The
application id is derived from the entrypoint, so `chat.hive` is `hive.chat`.

**What the program is started in.** Its working directory and `$HOME` are the
app's own files directory and `$TMPDIR` its cache, so `.env` and the syslink
cluster key live there. The manifest asks for `INTERNET` and
`ACCESS_NETWORK_STATE`: the second is what lets the host write the network's DNS
servers to `$HOME/.hive/resolvers` at start and whenever the network changes,
since a handset has no `/etc/resolv.conf` for a lookup to read. What the program
prints goes to logcat. The collector is set to `GOGC=off` with
`GOMEMLIMIT=256MiB`: a window builds its whole world every frame over a live heap
of a megabyte or two, which Go's default would collect nearly every frame. An
intent extra named `HIVE_FOLDS`, `GOGC` or `GOMEMLIMIT` is passed into the
program's environment — those three and nothing else, since any app can send an
intent — and `HIVE_INSPECT` lets `chrome://inspect` attach to the WebView:

```
adb shell am start -n hive.chat/dev.hive.app.MainActivity --es HIVE_FOLDS 1
```

**Nothing but Go is needed.** The manifest, the resource table, the archive and
its signature are written by the build itself, the way the Windows resource
object is ([15.6](#156-building-for-another-platform)): no Android SDK, and no
network. The signature is APK Signature Scheme v2 under a key kept beside the
syslink cluster secret at `~/.hive/android.key`, generated on first use — one
stable key a machine over, so a later build installs over an earlier one instead
of being refused as a different app.
