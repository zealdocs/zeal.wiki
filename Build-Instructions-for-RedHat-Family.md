## Installing dependencies
```sh
sudo yum install qt5-qtbase-devel qt5-qtwebkit-devel qt5-qtx11extras-devel libarchive-devel sqlite-devel xcb-util-keysyms-devel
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