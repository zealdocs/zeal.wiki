> [!NOTE]
> macOS is [not officially supported](https://github.com/zealdocs/zeal/issues/24#issue-17915169).

## Build Dependencies

Install the Xcode Command Line Tools (`xcode-select --install`) or full
Xcode, and [Homebrew](https://brew.sh/). Then install the build tools and
libraries:

```shell
brew install cmake ninja cpp-httplib libarchive tomlplusplus
```

Homebrew-installed dependencies are discovered by the build system
automatically; no environment variables are needed for them.

### Qt

Qt 6.4.2 or later is required at the time of writing; the
[README](https://github.com/zealdocs/zeal#build-dependencies) lists the
current minimum. The recommended way to install Qt is
[qvm](https://github.com/trollixx/qvm):

```shell
qvm install 6.10.2 --modules qtpositioning,qtwebchannel,qtwebengine
```

Make Qt discoverable by activating it with `qvm env`, which prepends the
installation prefix to `CMAKE_PREFIX_PATH` and the Qt `bin` directory to
`PATH` (so `qmake`, `macdeployqt`, and friends resolve too):

```shell
eval "$(qvm env 6.10.2)"
```

Pass `--shell fish` or `--shell nu` for the other shells. To run a single
command in the Qt environment without changing the current shell, use
`qvm exec`:

```shell
qvm exec 6.10.2 -- cmake --preset release
```

Alternatively, use the [official Qt online
installer](https://www.qt.io/download-qt-installer) or
[aqtinstall](https://github.com/miurahr/aqtinstall), then point
`CMAKE_PREFIX_PATH` at the installation prefix yourself:

```shell
aqt install-qt mac desktop 6.10.2 clang_64 -m qtpositioning qtwebchannel qtwebengine
export CMAKE_PREFIX_PATH=/path/to/Qt/6.10.2/macos
```

## Building Zeal

Get the source code, then configure and build with CMake presets:

```shell
git clone https://github.com/zealdocs/zeal.git
cd zeal
cmake --preset release
cmake --build --preset release
```

The resulting application bundle is placed in `build/release`; copy it to
the Applications folder if desired:

```shell
cp -Rp build/release/Zeal.app /Applications/
```
