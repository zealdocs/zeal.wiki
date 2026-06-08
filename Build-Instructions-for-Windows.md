These instructions apply to both x64 and ARM64 Windows hosts.

## Build Dependencies

### Compiler

Any C++20 compatible compiler should work. Microsoft Visual C++ (Visual
Studio 2022 or later) is recommended. The free [Build Tools for Visual
Studio](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022)
are sufficient; select the *Desktop development with C++* workload.

Either edition can be installed with Windows Package Manager. The workload
has to be specified explicitly:

```shell
winget install -e --id Microsoft.VisualStudio.BuildTools --override "--passive --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

Or, for the full Visual Studio IDE:

```shell
winget install -e --id Microsoft.VisualStudio.Community --override "--passive --wait --add Microsoft.VisualStudio.Workload.NativeDesktop --includeRecommended"
```

### Build Tools

Git, CMake (3.25.1 or later at the time of writing; the
[README](https://github.com/zealdocs/zeal#build-dependencies) lists the
current minimum), and Ninja are required. Install with
[Scoop](https://scoop.sh/):

```shell
scoop install cmake git ninja
```

Or with Windows Package Manager:

```shell
winget install -e --id Git.Git
winget install -e --id Kitware.CMake
winget install -e --id Ninja-build.Ninja
```

### Vcpkg

Non-Qt dependencies are managed with [vcpkg](https://vcpkg.io/) in manifest
mode. They are downloaded and built automatically during CMake
configuration, as declared in `vcpkg.json`.

Visual Studio 2022 (17.6 or later) and the Build Tools already include
vcpkg with the *Desktop development with C++* workload, so no separate
installation is needed. The bundled copy is on `PATH` inside a developer
command prompt.

Alternatively, install vcpkg manually by cloning the repository and running
the bootstrap script:

```shell
git clone https://github.com/microsoft/vcpkg.git c:\dev\vcpkg
c:\dev\vcpkg\bootstrap-vcpkg.bat
```

Then set the `VCPKG_ROOT` environment variable to the checkout location
(e.g. `c:\dev\vcpkg`).

In either case the build system detects vcpkg automatically, via
`VCPKG_ROOT` or by finding `vcpkg.exe` on `PATH`; no manual toolchain file
or triplet configuration is necessary. The correct triplet is selected for
the host architecture, including ARM64.

### Qt

Qt 6.4.2 or later is required at the time of writing; the
[README](https://github.com/zealdocs/zeal#build-dependencies) lists the
current minimum. The following modules are needed in addition to the
defaults:

- Qt Positioning
- Qt WebChannel
- Qt WebEngine

The recommended way to install Qt is
[qvm](https://github.com/trollixx/qvm), which selects the correct packages
for the host architecture, including ARM64:

```shell
qvm install 6.10.2 --modules qtpositioning,qtwebchannel,qtwebengine
```

Alternatively, use the [official Qt online
installer](https://www.qt.io/download-qt-installer) or
[aqtinstall](https://github.com/miurahr/aqtinstall):

```shell
aqt install-qt windows desktop 6.10.2 win64_msvc2022_64 -m qtpositioning qtwebchannel qtwebengine
```

On ARM64 hosts use the `windows_arm64` packages instead (available since
Qt 6.8):

```shell
aqt install-qt windows_arm64 desktop 6.10.2 win64_msvc2022_arm64 -m qtpositioning qtwebchannel qtwebengine
```

Make Qt discoverable by activating it with `qvm env`, which prepends the
installation prefix to `CMAKE_PREFIX_PATH` and the Qt `bin` directory to
`PATH` (so `qmake`, `windeployqt`, and friends resolve too). It emits
shell-specific commands; in PowerShell:

```powershell
qvm env 6.10.2 | Out-String | Invoke-Expression
```

Pass `--shell bash`, `--shell fish`, or `--shell nu` to target the other
shells `vsenv` supports. To run a single command in the Qt environment
without changing the current shell, use `qvm exec`:

```shell
qvm exec 6.10.2 -- cmake --preset release
```

With the official installer there is no such helper; set
`CMAKE_PREFIX_PATH` to the installation prefix yourself, which looks like
`c:\Qt\6.10.2\msvc2022_64` (or `c:\Qt\6.10.2\msvc2022_arm64`).

## Building Zeal

Get the source code:

```shell
git clone https://github.com/zealdocs/zeal.git
cd zeal
```

Building requires an active MSVC environment. Either open a *Native Tools
Command Prompt* matching the host architecture, or use
[vsenv](https://github.com/trollixx/vsenv) to activate the environment in
any shell, including PowerShell, bash, fish, and nushell (download the
binary from its releases page and place it on `PATH`):

```shell
vsenv shell
```

Then configure and build with CMake presets:

```shell
cmake --preset release
cmake --build --preset release
```

Each preset builds into `build\<preset>`, so the output lands in
`build\release` here.

Available presets:

| Preset | Purpose |
| --- | --- |
| `release` | RelWithDebInfo build |
| `debug` | Debug build |
| `dev` | Development build: deploys Qt next to the binary on each build, exports compile commands, enables sccache/ccache if available |
| `release-portable` / `debug-portable` / `dev-portable` | Portable build (settings stored next to the executable) |
| `testing` | Debug build with the test suite enabled (`ctest --preset testing`) |

For day-to-day development the `dev` preset is recommended, as the
resulting `zeal.exe` is runnable directly from the build directory.

### Using just (optional)

Common build commands are also available as
[just](https://github.com/casey/just) recipes, which is the recommended
way to drive the build during development. Install it with Scoop
(`scoop install just`) or Windows Package Manager
(`winget install -e --id Casey.Just`). On Windows the recipes run under
`sh`, which is included with [Git for Windows](https://gitforwindows.org/).

```shell
just configure          # configure with the default (dev) preset
just build              # build
just run                # build and launch Zeal
just test               # configure, build, and run the test suite
just preset=release build
```

Run `just` without arguments to see the full recipe list.

The two tools compose well: `vsenv exec` runs a single command inside the
MSVC environment, with no interactive shell required. This form is also
well suited to non-interactive use, for example by AI coding agents:

```shell
vsenv exec -- just build
```

## IDE Support

Any IDE with CMake presets support (Visual Studio, VS Code with the CMake
Tools extension, CLion, Qt Creator) picks up the project configuration
automatically; simply select one of the presets listed above.

The bundled `.clangd` configuration expects the compilation database
produced by the `dev` preset, so run `just configure` (or
`cmake --preset dev`) once to enable clangd-based code completion and
diagnostics.

## Packaging

Creating the MSI package requires WiX Toolset 4 or 5 (WiX 6+ is not
supported). Install WiX 5 as a .NET global tool (this requires the
[.NET SDK](https://dotnet.microsoft.com/download)), along with the
required extensions:

```shell
dotnet tool install --global wix --version 5.0.2
wix extension add --global WixToolset.UI.wixext/5.0.2
wix extension add --global WixToolset.Util.wixext/5.0.2
```

Then build the `package` target:

```shell
cmake --build --preset release --target package
```

This produces both ZIP and MSI packages in `build\release`. The
`release-portable` preset produces a ZIP package only.
