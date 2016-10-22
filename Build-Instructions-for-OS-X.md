**Notice:** Be aware that there is [no official support](https://github.com/zealdocs/zeal/issues/24#issue-17915169) for OS X. You can still try to build Zeal manually, but that is not guaranteed to work.

Please avoid reporting issues you encounter on OS X, unless they are also reproducible on Linux or Windows.

## Installing dependencies

### Homebrew

[Homebrew](http://brew.sh/) provides a simple way to obtain required dependencies:

```bash
brew install qt5 libarchive
```

### MacPorts

```bash
port install qt5 qt5-qtwebengine qt5-sqlite-plugin libarchive
```

## Building Zeal

### Homebrew

```bash
git clone https://github.com/zealdocs/zeal.git
cd zeal
/usr/local/opt/qt5/bin/qmake INCLUDEPATH+=/usr/local/opt/libarchive/include "LIBS+=-L/usr/local/opt/libarchive/lib -larchive"
make
cd bin
/usr/local/opt/qt5/bin/macdeployqt Zeal.app
```

### MacPorts
```bash
git clone https://github.com/zealdocs/zeal.git
cd zeal
/opt/local/libexec/qt5/bin/qmake INCLUDEPATH+=/opt/local/include
make SUBLIBS="-L/opt/local/lib -larchive -lsqlite3"
cd bin
/opt/local/libexec/qt5/bin/macdeployqt Zeal.app
```
## Installation
Grab `Zeal.app` from `bin` subdirectory, and move it to `Applications`.