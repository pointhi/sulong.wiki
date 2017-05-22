The experimental compilation of flang was done on Arch-Linux (date 19.05.2017)


```bash
mkdir flang-dev && cd flang-dev
git clone https://github.com/flang-compiler/clang.git -b flang_release_40
cd clang
mkdir build && cd build
cmake ..
make -j 4
sudo make install
cd ../..
```

```bash
git clone https://github.com/flang-compiler/flang.git
cd flang
mkdir build && cd build
cmake -DCMAKE_CXX_COMPILER=/home/thomas/JKU/flang/clang/build/bin/clang++  -DCMAKE_C_COMPILER=/home/thomas/JKU/flang/clang/build/bin/clang -DCMAKE_Fortran_COMPILER=flang -DTARGET_ARCHITECTURE=x86_64 -DTARGET_OS=Linux ..
make -j 4
sudo make install
```

```bash
# echo "/usr/local/lib" >> /etc/ld.so.conf.d/locallib.conf
sudo ldconfig
```