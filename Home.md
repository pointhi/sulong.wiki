## Arch installation tips

which are not included in the installation manual

#### some dependencies

```
sudo pacman -S mercurial pcre ruby
```

```
mx su-pulldeps
```

#### Install gcc 4.7

gcc46 had some installation problems. Please check comments on archlinux.org about it.

```
# when running yaourt, edit PKGBUILD and do the following:
# * add "fortran" to "--enable-languages"
# * add the option"--disable-libquadmath-support" (see: https://gcc.gnu.org/bugzilla/show_bug.cgi?id=47648)
yaourt -S gcc47  
```

#### add symlink for pcre

```
cd /usr/lib
sudo ln -s libpcre.so.1.2.7 libpcre.so.3
sudo ldconfig
```

## When Tests are failing

it seems like some tests use the string representation of numbers, which are requrired in the english format:

```
LC_ALL=C mx su-tests
```