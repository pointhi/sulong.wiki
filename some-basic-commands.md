#### compile .c file into .ll

```
mx su-clang -S -emit-llvm -o ../test/test.ll ../test/test.c
```

#### convert .ll to .bc

```
projects/com.oracle.truffle.llvm.tools/tools/llvm/bin/llvm-as ../test/test.ll
```
```
cache/tools/llvm/bin/llvm-as ../test/test.ll
```

#### execute LLVM-IR or bitcode file

```
mx su-run ../test/test.ll
```

```
mx su-run ../test/test.bc
```


#### simple compile test

```
COMPILE_FILE="../test/test"
clang -S -emit-llvm -o "$COMPILE_FILE.ll" "$COMPILE_FILE.c"
llvm-as "$COMPILE_FILE.ll"
mx lli "$COMPILE_FILE.bc" -Dsulong.Debug=true -Dsulong.Verbose=true; echo $?
mx irbuilder-out "$COMPILE_FILE.bc"
llvm-as "$COMPILE_FILE.out.ll"
```

#### simple metadata compile test

```
COMPILE_FILE="../test/test"
clang -S -emit-llvm -g -o "$COMPILE_FILE.ll" "$COMPILE_FILE.c"
llvm-as "$COMPILE_FILE.ll"
mx lli "$COMPILE_FILE.bc" -Dsulong.Debug=true -Dsulong.Verbose=true; echo $?
mx irbuilder-out "$COMPILE_FILE.bc"
llvm-as "$COMPILE_FILE.out.ll"
```

#### metadata compile test

```
export CFLAGS="-g"
export CPPFLAGS="-g"
export CXXFLAGS="-g"
mx irbuilder-test38
```

#### analyse bitcode file

http://www.llvm.org/releases/3.8.0/docs/BitCodeFormat.html

```
projects/com.oracle.truffle.llvm.tools/tools/llvm/bin/llvm-bcanalyzer ../test/test.bc -dump
```

#### run tests

```
LC_ALL=C mx su-test
```

## Compile and execute a script with lli as well as mx

```
TESTFILE=test/vararg/struct_float
# C code
mx build && mx su-clang -S -emit-llvm -o "$TESTFILE.ll" "$TESTFILE.c" && llvm-as "$TESTFILE.ll" && (lli "$TESTFILE.bc" ; echo $?) && echo "###########################################################################" && (mx su-run "$TESTFILE.bc"; echo $?)
# C++11 code
mx build && clang++ -std=c++11 -S -emit-llvm -o "$TESTFILE.ll" "$TESTFILE.cpp" && llvm-as "$TESTFILE.ll" && (lli "$TESTFILE.bc" ; echo $?) && echo "###########################################################################" && (mx su-run "$TESTFILE.bc"; echo $?)
```