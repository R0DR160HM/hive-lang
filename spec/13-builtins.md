# 13 — Builtins

These are always in scope — no import needed. Several are overloaded by argument
type, which is why a builtin is only ever **called**: neither a bare reference
nor a `_` hole makes one a value. Wrap it in a `func` of your own to pass it
around. Its arguments may be named like any call's, by the names in the first
column below; a position overloaded by type answers to each of its names, so
`indexOf(str: s, sub: "e")` and `indexOf(vector: v, value: 3)` are both `indexOf`.

| function | signature | what it does |
| --- | --- | --- |
| `len(vector)` | `len(T[]): Int` | number of elements |
| `len(str)` | `len(Str): Int` | number of **characters** (UTF-8 runes) |
| `len(map)` | `len(hive.map.Map<K, T>): Int` | number of pairs |
| `bytes(vector)` | `bytes(T[]): Int` | byte footprint of the contiguous storage — for a [packed](03-types.md#sized-numbers) vector, the 64-bit words its bits fill |
| `bytes(str)` | `bytes(Str): Int` | number of **bytes** in the UTF-8 encoding |
| `append(vector, value)` | `append(T[dyn], T): void` | grows a **mutable dynamic** vector in place |
| `prepend(vector, value)` | `prepend(T[dyn], T): void` | the same, at the **front** |
| `drop(vector, low, high)` | `drop(T[dyn], Int, Int): T[dyn]` | removes `low`–`high` **inclusive** and hands them back |
| `join(vector, sep)` | `join(Str[], Str): Str` | concatenates, `sep` between elements |
| `split(str, sep)` | `split(Str, Str): Str[dyn]` | splits on `sep` (the inverse of `join`) |
| `replaceFirst(str, from, to)` | `replaceFirst(Str, Str, Str): Str` | the first occurrence of `from`, rewritten |
| `replaceAll(str, from, to)` | `replaceAll(Str, Str, Str): Str` | every occurrence of `from`, rewritten |
| `trim(str)` | `trim(Str): Str` | without the white space at either end |
| `uppercase(str)` | `uppercase(Str): Str` | every letter in upper case |
| `lowercase(str)` | `lowercase(Str): Str` | every letter in lower case |
| `capitalise(str)` | `capitalise(Str): Str` | the first character in upper case, the rest as it was |
| `indexOf(vector, value)` | `indexOf(T[], T): Result<Int, Bool>` | position of the first equal element |
| `indexOf(str, sub)` | `indexOf(Str, Str): Result<Int, Bool>` | position, in characters, of the first occurrence |
| `row(table, key)` | `row(Table, Str): Str[dyn]` | the row whose first cell equals `key`, else `[]` |
| `column(table, key)` | `column(Table, Str): Str[dyn]` | the column whose top cell equals `key`, else `[]` |
| `toTable(cells, wide)` | `toTable(Str[], Int): Table` | the cells cut into rows of `wide`, the last row short |
| `map(values, transform)` | `map(T[], func(T): K): K[dyn]` | every element, transformed |
| `filter(values, keep)` | `filter(T[], func(T): Bool): T[dyn]` | the elements `keep` says yes to |
| `filterMap(values, transform)` | `filterMap(T[], func(T): Result<K, E>): K[dyn]` | transform and select in one pass |
| `sort(values)` | `sort(T[]): T[dyn]` | in the element type's own order |
| `sort(values, first)` | `sort(T[], func(T, T): Bool): T[dyn]` | in the order `first` gives |
| `encode(value, codec)` | `encode(T, hive.codec.Codec<E>): Str` | `value` written in the format `codec` names |
| `spawn(handler, state)` | `spawn(proc(mut S, M): M, S): Result<Address<M>, hive.syslink.SyslinkError>` | starts a service |
| `spawn(handler, state, name)` | `spawn(proc(mut S, M): M, S, Atom): Result<Address<M>, hive.syslink.SyslinkError>` | starts one registered under `name` |
| `at(name)` | `at(Atom): Address<M>` | the service registered under `name` on this node, `M` read off where it lands |
| `at(endpoint, name)` | `at(Str, Atom): Address<M>` | the same service on the node at `endpoint` |
| `kill(address)` | `kill(Address<M>): void` | stops a service |
| `hide(value)` | `hide(T): Result<Secret<T>, SecretError>` | `value` as a [`Secret`](03-types.md#311-secret), in memory never swapped to disk |
| `bypass(value)` | `bypass(T): Secret<T>` | `value` as a `Secret` in ordinary memory, which cannot fail |
| `reveal(secret)` | `reveal(Secret<T>): T` | what a `Secret` holds |
| `UInt4(value)` and every number type | `UInt4(integer): UInt4` | `value` kept to the type's bits — never fails |
| `UInt4.checked(value)` | `UInt4.checked(T): Result<UInt4, T>` | `value`, or `Error(value)` where it does not fit |

`len` and `bytes` differ only for strings: for `"café"`, `len` is `4` (runes)
while `bytes` is `5`.

`split(s, "")` splits a string into its characters, and a `Str` is also indexed
and sliced by character directly ([03](03-types.md#str)).

`replaceFirst` and `replaceAll` **answer with a new string** and never write
through the one they were given: a `Str` is a value. `from` is plain text rather
than a pattern — to rewrite by shape, match with a
[string pattern](07-patterns.md#74-string-patterns) and build the answer from
what its holes bound. Neither is an error when `from` is not there; the string
comes back as it was.

`trim` answers with the string less the white space at both ends, and every
character Unicode counts as white space is taken: a space, a tab, a line end, a
carriage return, a vertical tab, a form feed, a no-break space and the rest. The
middle is left as it is, so `trim(" a  b\n")` is `"a  b"`. A string of nothing
but white space trims to `""`.

`uppercase` and `lowercase` change every letter by Unicode's case mappings, so
`uppercase("ação")` is `"AÇÃO"` and a character with no other case stays as it
is. `capitalise` puts the first character in title case and leaves the rest
alone: `capitalise("são paulo")` is `"São paulo"`, and `""` stays `""`. A byte
that is not part of valid UTF-8 comes back from `uppercase` and `lowercase` as
U+FFFD, and a string that starts with one comes back from `capitalise` as it was.

`toTable` fills its rows left to right and takes what is left for the last one,
so `toTable(["1", "2", "3", "4", "5", "6", "7"], 3)` is
`[["1", "2", "3"], ["4", "5", "6"], ["7"]]`. A row holds at least one cell, so a
**width written as a literal** below one is a compile error — it could only hand
back an empty `Table`, which is dead code wearing the shape of the form that
works. A width **computed** at run time is total instead: below one it hands back
an empty `Table`, the way dividing by zero is a value rather than a crash
([05.7](05-expressions.md#57-arithmetic-at-the-edges)).

`encode` is here for the reason the rest are: a builtin is what operates on the
types the language hands out without an import, and a document is a `Str`. It is
also the **only builtin with no runtime function behind it** — the encoder is
written out of the argument's static type at the call site, which is what makes
it total and what keeps it free of reflection.

**The codec's type says the format.** `hive.codec.Codec<E>` names the error
decoding fails with, and that error is one format's own, so `encode(user, codec)`
is the encoder for `User` in that format wherever `codec` came from — written at
the call, held in a variable, passed as a parameter or kept in a field. A codec
is therefore an ordinary value. This is what lets a second format be a second
codec rather than a change to the language: `hive.crypto.jwtCodec(secret)`
([14.8](14-stdlib.md#148-hivecrypto)) signs the same derived encoding into a
token, and the secret travels in the codec value.

Its other half is `T.decode(text, codec)`, named on the type because a `Str`
arriving from outside cannot say what it should become
([14.7](14-stdlib.md#147-hivejson)). What a format cannot carry — a
`hive.map.Map`, whose keys are whatever was put in it, or a `Table`, which has
no names for its cells — is refused where the encoder is derived.

## Services: `spawn`, `at`, `kill`

A [service](14-stdlib.md#1410-hivesyslink) is started, named and stopped by
these three, and reached by calling its `Address`.

* **`spawn` takes either shape of handler**: `proc(mut S, M): M`, or
  `proc(mut S, M, Address<M>): M` for one handed its own address every turn. It
  is the same call either way, and so is a window from
  [`hive.ui.window`](14-stdlib.md#1415-hiveui). The address it answers with is
  an `Address<M>`, read off the handler.
* **A name is optional, and registers the service as it starts.** The name is
  an atom, and a name is one service's at a time on a node: a second `spawn`
  under a name still held answers `Error(SyslinkError.Taken(...))`. A service
  with no name has nothing to be refused, so its `spawn` is always `Ok`. A named
  service answers with a **named address**, the only kind that survives the
  service being restarted under the same name.
* **`at` performs no I/O and cannot fail.** It is address construction rather
  than a lookup, so a program may name a service that is not running yet — and a
  request to one that is not there is what reports it. A name says nothing about
  what the service takes, so `M` comes from where the address lands, or from
  its first later use ([3.10](03-types.md#310-address)): `x := at(#Cache)` then
  `x(Op.Get("k"))` makes `x` an `Address<Op>` for good.
* **`kill` works on any address**, whatever it takes, on this node or another.
  The service's mailbox closes, its monitors are told, and its name is free again
  before any of them hears about it. Killing one twice is harmless.

## Secrets: `hide`, `bypass`, `reveal`

A [`Secret`](03-types.md#311-secret) is a language type rather than a library's,
since `hive.term`, `hive.env`, `hive.file`, `hive.crypto` and `hive.syslink` all
take or hand one back — so making one and reading one are builtins. `reveal` is
the only way from a `Secret<T>` back to its `T`, which is what makes printing one
a compile error rather than a habit to keep.

`hide` takes any plain value — text, numbers, vectors, maps, results and
declared types made of them — and locks the memory it keeps that value's bytes
in. Locked memory runs out, so it answers a `Result` whose error is a
`SecretError`. `bypass` makes the same `Secret<T>` without locking anything, so
it cannot fail — and is free to be swapped to disk. The library's own secrets
are `Secret<Str>`, and `hive.term.readSecretBypass` and
`hive.crypto.decryptBypass` are its calls of the same kind as `bypass`
([14](14-stdlib.md)).

## Number conversions

No number changes type on its own ([3.9](03-types.md#39-assignability)). Every
conversion is written, with the target type's name:

* **`UInt4(x)` keeps `x`'s low bits** and never fails: `UInt4(20)` is `4`,
  `UInt4(-1)` is `15`, `Int4(9)` is `-7`. Every integer type has one, `Int`
  included, and each takes any integer. It is the wrap arithmetic already does,
  and it is also how a wrong value quietly becomes a believable one.
* **`UInt4.checked(x)` answers a `Result`**: `Ok` of the value where it fits, and
  `Error(x)` — what was handed in — where it does not. It is the form for anything
  from outside the program, and every integer type has one.
* **`Float32(x)`** rounds a `Float` to the nearest `Float32`, and one past its range
  is `±Inf`; **`Float(x)`** widens a `Float32` exactly. A float type has no
  `checked`.

A conversion into a wider type, `Int(b)` for a `UInt8`, keeps every value, so it
never changes one.

An integer and a float never convert into each other through these:
`hive.conv.itf` and `itf32` take an integer to a float, and `hive.conv.round`,
`floor` and `ceil` take a float to an `Int`. `hive.UInt4(x)` reaches the builtin
from a program that declares its own `UInt4`.

## A declaration of your own wins

If your program declares a `func`, `proc`, `query` or type named `len`, `map`,
`join` — any of the names above — **that** is what your bare calls mean, with its
own parameters and its own arity. A name you declared quietly reading as somebody
else's function is not a surprise a compiler should spring on you, and it would
make adding a builtin a breaking change for every program that had already used
the word.

The builtin is still there as `hive.<name>`:

```hive
func len(label: Str, extra: Int): Str {   // ours
	return "{label}{extra}"
}

proc main(): void {
	Str[dyn] v = ["a", "b"]
	echo len("x", 2)          // ours: "x2"
	echo hive.len(v)          // the builtin: 2
	echo hive.join(v, "-")    // the long name works whether or not you shadowed
}
```

A **local binding** shadows a builtin the same way, and so does a parameter.
Shadowing is **per module**: another module's declarations are only ever reached
through its alias, so a `map` declared in one file leaves every other file's bare
`map` alone.

The standard library's module names — `conv`, `task`, `ui` and the rest — are held
the same way, and also give way to an import of the same name
([12](12-modules.md#126-the-standard-library)).

Two things follow from the builtin being a distinct thing rather than a fallback.
Only the builtin `append` requires a `mut` target — a declared `append` is an
ordinary callable whose first argument is nothing special. And only the builtin
`indexOf` hands back an index the [bounds pass](10-bounds.md) will accept
unguarded.

Compiler-generated code uses the long name for this reason: `v bounds i`
desugars to `hive.len(v)`.

## Walking a vector: `map`, `filter`, `filterMap`

Each takes a vector and a [function value](05-expressions.md#54-function-values)
over its elements, and hands back a new vector.

The function is a `func` or a `proc`, but **never one that takes its element
`mut`**: a walk hands each element over as a value, so there is no storage for it
to write. To change a vector's elements in place, write a `for each` loop.

Each is specific about what its function answers with, and a mismatch is a
compile error: `filter` wants a `Bool`, `filterMap` a `Result`, and `map` wants
*something* — a `void` function collects nothing, and that too is a `for each`
loop.

**A walk is sequential.** It calls its function once per element, in order, on
the calling thread. It is never quietly concurrent: nothing in `map(urls, fetch)`
says how `fetch` runs, and a builtin is the last place a program should hide a
decision like that. To run a batch of calls together, write the
[await-all](09-concurrency.md).

`map` is **length-preserving** and the bounds pass knows it; `filter` and
`filterMap` are not ([10](10-bounds.md#102-a-known-length-survives-what-cannot-lose-it)).

## Growing and shrinking: `append`, `prepend`, `drop`

All three write *through* a vector rather than handing back a new one, and all
three ask for a **mutable dynamic** vector (`mut T[dyn]`). Dynamic has to be
declared, because a `mut v := [...]` binding reads its length off the value and a
length read off a value is a static one.

* `prepend` is `append`'s other end and costs what that implies: every element
  moves up one, where `append` costs nothing. It hands nothing back, so it may
  only stand as a statement of its own.
* `drop` removes a **range**, both ends inclusive, and hands back what it
  removed — so it is both a value and a write. It is the one builtin that makes a
  vector **shorter**, so it costs that vector whatever the bounds pass had proved
  about it ([10](10-bounds.md#107-drops-own-bounds)).

## Putting a vector in order: `sort`

`sort` hands back a new vector holding the same elements in order. The original
is never touched — sorting in place would be visible through every other name for
the same storage.

**One argument** orders elements by their own type's order:

| element | order |
| --- | --- |
| `Int`, `Float` | numeric, ascending |
| `Str` | by UTF-8 byte order, which for text is code point order |
| `Bool` | `false` before `true` |
| `Atom` | by its **compiled value** — the small integer the compiler assigned it, which is its identity |
| a vector, a `Table` | lexicographic by element; on a shared prefix the shorter one first |
| `Result<T, E>` | every `Error` before every `Ok`; two of a kind by their payloads |
| a struct | field by field, in declaration order |
| a tagged union | by **variant** first, in declaration order, then by that variant's fields |
| a map, a function value, a service address, or a type holding one | none — a compile error |

The ordering is chosen by the element's static type and emitted inline, the same
way a deep copy is: no runtime reflection, no boxing, no dispatch.

**Two arguments** order by a `func` of your own, which answers whether its first
element comes before its second. That is also the answer for an element type with
no default order.

The sort is **stable** — elements neither of which comes first keep the order
they arrived in. That is what makes `sort` a function of its input alone even
when the ordering is partial or inconsistent.

Both forms are **length-preserving**.

### Sorting in place

A `sort` written as a **statement** throws away the vector it answers with. When
the vector it was given is `mut`, that is taken at its word: the storage is
reordered where it lies, with no copy at either end.

```hive
mut Str[dyn] names = ["pear", "apple"]

sort(names)                  // in place — `names` is now sorted
sorted := sort(names)        // NOT in place — a new vector, `names` untouched
```

Both conditions do work. **Discarded**, because a `sort` whose value is kept has
to keep answering with a new vector, or `b := sort(a)` would quietly reorder `a`
as well. **`mut`**, because that storage an immutable binding can see is never
rewritten underneath it is the invariant all of
[value semantics](08-mutability-and-values.md) rests on.

A discarded `sort` that *cannot* sort in place is a **compile error**, not a
statement that quietly does nothing:

```hive
Int[dyn] v = [3, 1, 2]
sort(v)                  // compile error: `v` is not `mut`
sort(split(line, ","))   // compile error: nothing to sort in place
```

Both would sort a copy and drop it the instant it was made — dead code wearing
the exact shape of the form that works.

The subject can be any `mut` storage, not only a bare variable: `sort(b.items)`
and `sort(rows[i])` reorder the field and the row.

## `indexOf` returns an index you can use

See [10](10-bounds.md#105-indexof-returns-an-index-you-can-use). On a `Str` the
position counts **characters**, so it lines up with what `len` reports there.
Searching an empty `Str` never succeeds, not even for an empty needle: that keeps
the same promise the vector form makes — an `Ok` index always points at something
that is really there.
