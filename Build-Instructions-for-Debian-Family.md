## Installing dependencies
```shell
sudo apt-get install qtbase5-private-dev, libqt5webkit5-dev, libqt5x11extras5-dev, libarchive-dev, libxcb-keysyms1-dev
```

Unity users also need `libappindicator-dev` package for appindicator support.

## Building Zeal
```shell
qmake
make
```

## Installation
```shell
sudo make install
```