# Installing Hive

The compiler is one executable, published as `hivec-<os>-<arch>` and installed as
`hive`. It carries the Go it compiles against as source text, so there is nothing
to install beside it: put it on your `PATH`. Every release has one for each
platform Go targets, on the [releases page](../../releases).

| also needed | for |
| --- | --- |
| **Go 1.26+**, on the `PATH` | `build`, `run` and `test`. `check` and `emit` need nothing |
| `git` | an import that names a repository |
| a network | the first build of a program that opens a database or draws a scene; both cache under `~/.hive` |

Each release needs the oldest Go still given security fixes when it came out, and
refuses an older `go`, naming both versions.

## Linux and macOS

```sh
chmod +x hivec-linux-amd64
mkdir -p ~/.local/bin && mv hivec-linux-amd64 ~/.local/bin/hive
```

If `~/.local/bin` is not on your `PATH`, add `export PATH="$HOME/.local/bin:$PATH"`
to your shell's startup file.

On macOS, pick `arm64` for Apple silicon and `amd64` for Intel, and clear the
download's quarantine or Gatekeeper refuses it:
`xattr -d com.apple.quarantine ~/.local/bin/hive`.

## Windows

Run [`hive-windows.msi`](../../releases/latest/download/hive-windows.msi). It needs
no administrator: it downloads `hive.exe` for this machine (x64 or Arm64) into
`%LOCALAPPDATA%\Programs\Hive`, or a folder you pick, and adds that folder to your
`PATH` unless it is there already.
When Go 1.26 or newer is missing, it offers to install it as it finishes. If
SmartScreen asks, choose *More info → Run anyway*.

Unattended, with no questions asked: `msiexec /i hive-windows.msi /qn`, adding
`INSTALLFOLDER=D:\Tools\Hive` to choose the folder.

By hand instead, in PowerShell:

```powershell
$dir = "$env:LOCALAPPDATA\Programs\Hive"
New-Item -ItemType Directory -Force -Path $dir | Out-Null
Move-Item .\hivec-windows-amd64.exe "$dir\hive.exe"
Unblock-File "$dir\hive.exe"
$user = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$user;$dir", "User")
```

Open a new terminal afterwards.

## Checking that it worked

```sh
$ hive version
v0.3.3
$ printf 'proc main(): void {\n\techo "it works"\n}\n' > hello.hive
$ hive run hello.hive
it works
```

## Switching versions

`hive use v0.3.4` replaces the compiler with that release's, once it matches the
release's `SHA256SUMS`. It reaches back to v0.3.3, the first release with
`hive use`.

## Checking a download

From v0.5.0 on, every release's `SHA256SUMS` is signed with Hive's release key,
and the signature is published beside it as `SHA256SUMS.sig`. `hive use` and the
Windows installer check it before they trust a line of `SHA256SUMS`, and refuse
a release whose signature is missing or wrong; releases before v0.5.0 were never
signed, and `hive use` takes them on their checksums alone.

GitHub also attests to every file a release carries: which workflow, at which
commit, built it. To check one by hand:

```sh
gh attestation verify hivec-linux-amd64 --repo hive-land/hive
```

Releases made before the repository moved, up to v0.5.3, are checked with
`--owner R0DR160HM` in place of `--repo`.

If `run` says `go` is not on the `PATH`, the compiler is installed and Go is not:
[go.dev/dl](https://go.dev/dl/) has it.

## Installing a program of your own

`hive install tool.hive` builds it and moves it where a shell finds commands, so
it runs by name: `~/.local/bin` on Linux and macOS, and on Windows
`%LOCALAPPDATA%\Programs\Hive\bin`, which it puts on your `PATH` the first time.
`--name notes` installs it as `notes` instead.

`--desktop` also puts a program that opens a window in your app launcher, with
`assets/icon.png` as its icon: a `.desktop` entry on Linux, an app in
`~/Applications` on macOS, a Start Menu shortcut on Windows.

`--target android/arm64` packages it as `hive export` would and installs it on a
phone connected over USB, through `adb` from Android's
[platform tools](https://developer.android.com/tools/releases/platform-tools).
The phone needs USB debugging on in its developer options.

## In an editor

`hive lsp` is a language server: errors as you type, what a name is, where it was
declared, and what could come next. [LSP.md](LSP.md) sets it up in Neovim and
VS Code, and says what any other editor needs to be told.

## What it reads and writes

| variable | effect |
| --- | --- |
| `PATH` | where `go` and `git` are found |
| `HOME` (`USERPROFILE` on Windows) | where the cache goes: `~/.hive` |
| `HIVE_PROGRESS` | `1` always reports progress, `0` never; unset, only when standard error is a terminal |
| `HIVE_SCENE_DIST` | a directory of scene engines to build with, rather than the ones this compiler fetches |
| `GOTOOLCHAIN`, `GOFLAGS`, `GOPROXY`, … | Go's own, since a build runs Go |

```
~/.hive/pkg/<repo>@<commit>/   remote imports, cloned once
~/.hive/vendor/scene@<version>/ the engine a scene is drawn by
~/.hive/tool/godecl/           the reader for imported Go files
~/.hive/syslink.key            the cluster key hive.syslink nodes share
~/.hive/android.key            the key hive export signs apps with
```

The first three are fetched again if deleted. The keys are not: two nodes must
share one `syslink.key` (or the same `HIVE_SYSLINK_KEY`), and an app signed with a
new `android.key` will not install over one signed with the old.

## Building from source

Hive builds Hive, so `./bootstrap` needs a compiler to start from: `src/hivec` from
an earlier build, or one named with `HIVEC=/path/to/hivec`. A clean checkout
starts from the release [`seed/pinned.txt`](seed/pinned.txt) names, checked
against its digest:

```sh
tag=$(awk '$1=="tag:"{print $2}' seed/pinned.txt)
gh release download "$tag" --pattern hivec-linux-amd64 --dir /tmp
sha256sum -c <(printf '%s  /tmp/hivec-linux-amd64\n' \
  "$(awk '$1=="sha256:"{print $2}' seed/pinned.txt)")

chmod +x /tmp/hivec-linux-amd64
HIVEC=/tmp/hivec-linux-amd64 ./bootstrap    # the release builds src/hivec
./bootstrap                                 # which then builds itself
```

After that, `./hive` (`hive.cmd` on Windows) runs the compiler in `src/`. The
compiler imports a Go file, so even `./hive check src/hivec.hive` needs Go.
[`seed/README.md`](seed/README.md) says how a release becomes the next seed.

The Go a Hive program is compiled against is under [`runtime/`](runtime), as Go,
and beside each module's Go is its stub: `term.hive` declares what `hive.term` has,
`term.go` is what it does. `./bootstrap` writes both into `src/embedded.hive`
first, which is what the compiler's source imports and nothing tracks — so a
change to the runtime is a `./bootstrap`, and a clean checkout needs one before
`./hive check src/hivec.hive` has anything to read.

A new call is a line in the stub and a function in the Go, and the compiler's own
source may use it in the same change: `./bootstrap` sets `HIVE_RUNTIME` to the
checkout's `runtime/`, which a compiler reads in place of the runtime it carries.

### The scene engine

A release's compiler fetches the engine a `hive.ui.scene` is drawn by from its own
release, against digests written into it. One built from source has none written
in and takes what is in `~/.hive/vendor/scene@dev/`, so a scene compiles once
that holds an engine — a release's:

```sh
gh release download "$tag" --pattern 'hive-scene*' --dir ~/.hive/vendor/scene@dev
```

or the one in [`scene/`](scene/README.md), built here:

```sh
scene/build        # the engine a window starts beside itself, for this machine
scene/build web    # the engine a page runs
```

Where the latest release was built from the `scene/` in the checkout, `scene/build`
downloads its engine rather than compiling one; `scene/build --force` compiles
regardless.

On Linux both the engine and the building of it need glibc 2.38 or newer, which is
Ubuntu 24.04 or Debian 13. Where the engine cannot start, a window is a page.

### For another platform

A build leaves the Go module it compiled in `src/hivec.hive-build`, so Go can
cross-compile the compiler for anywhere it targets:

```sh
cd src/hivec.hive-build
GOOS=windows GOARCH=amd64 go build -o hivec.exe .
GOOS=darwin  GOARCH=arm64 go build -o hivec-macos-arm64 .
```
