## Installing dependencies
```sh
sudo apt-get install cmake extra-cmake-modules libqt5webkit5-dev libqt5x11extras5-dev libarchive-dev libsqlite3-dev libxcb-keysyms1-dev qtwebengine5-dev
```

## Building Zeal
```sh
mkdir build && cd build
cmake ..
make
```

## Installation
```sh
sudo make install
```

## Post installation
Reload desktop files for `dash://` and `dash-plugin://` URL handler support.
```sh
sudo update-desktop-database
```
