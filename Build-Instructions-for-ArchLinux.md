Zeal is not included in Arch pacman, but we have 2 version in the AUR:

- [Stable zeal](https://aur.archlinux.org/packages/zeal/)
- [Latest zeal from git](https://aur.archlinux.org/packages/zeal-git/)

Requirements 

```sh
sudo pacman -S libarchive xcb-util-keysyms extra-cmake-modules
```

In addition, you can always compile zeal by your hands from the source code repository.

```sh
git clone git@github.com:zealdocs/zeal.git
cd zeal
mkdir build && cd build
cmake ..
make
sudo make install
```