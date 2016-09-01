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
yaourt -S gcc47
```

#### add symlink for pcre

```
cd /usr/lib
sudo ln -s libpcre.so.1.2.7 libpcre.so.3
sudo ldconfig
```