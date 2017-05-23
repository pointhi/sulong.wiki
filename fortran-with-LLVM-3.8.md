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

To cleanup the ```/usr/local/bin/``` directory a bit, we could remove some of them.
```bash
sudo rm /usr/local/bin/clang /usr/local/bin/clang++ /usr/local/bin/flang
sudo rm /usr/local/bin/clang-cl sudo rm /usr/local/bin/clang-cpp
sudo ln -s /usr/local/bin/clang-4.0 /usr/local/bin/flang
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

## Example code

```fortran
program hello
  print *, 'hello world'
  end
```

#### compile fortran code to bitcode

```bash
flang -S -emit-llvm -o fortran/hello_world.ll fortran/hello_world.f90
sed -i "s/@MAIN_/@main/g" fortran/hello_world.ll # TODO: call target is named different?
llvm-as fortran/hello_world.ll
```

#### Run compiled code

```bash
mx su-run -Dsulong.DynamicNativeLibraryPath=/usr/local/lib/libflang.so fortran/hello_world.bc
```
```
 hello world
```
#### Resulting LLVM-IR

```llvm
; ModuleID = '/tmp/hello_world-2f94b2.ll'
source_filename = "/tmp/hello_world-2f94b2.ll"
target datalayout = "e-m:e-i64:64-f80:128-n8:16:32:64-S128"
target triple = "x86_64-unknown-linux-gnu"

@.C304_MAIN_ = internal constant [11 x i8] c"hello world"
@.C301_MAIN_ = internal constant i32 6
@.C298_MAIN_ = internal constant [23 x i8] c"fortran/hello_world.f90"
@.C300_MAIN_ = internal constant i32 2
@.C283_MAIN_ = internal constant i32 0

define void @MAIN_() local_unnamed_addr !dbg !5 {
L.entry:
  tail call void (i8*, ...) bitcast (void (...)* @fort_init to void (i8*, ...)*)(i8* bitcast (i32* @.C283_MAIN_ to i8*)), !dbg !8
  tail call void (i8*, i8*, i64, ...) bitcast (void (...)* @f90io_src_info03 to void (i8*, i8*, i64, ...)*)(i8* bitcast (i32* @.C300_MAIN_ to i8*), i8* getelementptr inbounds ([23 x i8], [23 x i8]* @.C298_MAIN_, i64 0, i64 0), i64 23), !dbg !10
  %0 = tail call i32 (i8*, i8*, i8*, i8*, ...) bitcast (i32 (...)* @f90io_print_init to i32 (i8*, i8*, i8*, i8*, ...)*)(i8* bitcast (i32* @.C301_MAIN_ to i8*), i8* null, i8* bitcast (i32* @.C283_MAIN_ to i8*), i8* bitcast (i32* @.C283_MAIN_ to i8*)), !dbg !11
  %1 = tail call i32 (i8*, i32, i64, ...) bitcast (i32 (...)* @f90io_sc_ch_ldw to i32 (i8*, i32, i64, ...)*)(i8* getelementptr inbounds ([11 x i8], [11 x i8]* @.C304_MAIN_, i64 0, i64 0), i32 14, i64 11), !dbg !13
  %2 = tail call i32 (...) @f90io_ldw_end(), !dbg !15
  ret void, !dbg !17
}

declare signext i32 @f90io_ldw_end(...) local_unnamed_addr

declare signext i32 @f90io_sc_ch_ldw(...) local_unnamed_addr

declare signext i32 @f90io_print_init(...) local_unnamed_addr

declare void @f90io_src_info03(...) local_unnamed_addr

declare void @fort_init(...) local_unnamed_addr

!llvm.module.flags = !{!0, !1}
!llvm.dbg.cu = !{!2}

!0 = !{i32 2, !"Dwarf Version", i32 4}
!1 = !{i32 1, !"Debug Info Version", i32 3}
!2 = distinct !DICompileUnit(language: DW_LANG_Fortran90, file: !3, producer: " F90 Flang - 1.5 2017-05-01", isOptimized: false, runtimeVersion: 0, emissionKind: FullDebug, enums: !4, retainedTypes: !4, globals: !4, imports: !4)
!3 = !DIFile(filename: "fortran/hello_world.f90", directory: "/home/thomas/JKU/java-llvm-ir-builder-dev/sulong")
!4 = !{}
!5 = distinct !DISubprogram(name: "hello", scope: !2, file: !3, line: 1, type: !6, isLocal: false, isDefinition: true, scopeLine: 1, isOptimized: false, unit: !2, variables: !4)
!6 = !DISubroutineType(types: !7)
!7 = !{null}
!8 = !DILocation(line: 1, column: 1, scope: !9)
!9 = !DILexicalBlock(scope: !5, file: !3, line: 1, column: 1)
!10 = !DILocation(line: 2, column: 1, scope: !9)
!11 = !DILocation(line: 2, column: 1, scope: !12)
!12 = !DILexicalBlockFile(scope: !9, file: !3, discriminator: 1)
!13 = !DILocation(line: 2, column: 1, scope: !14)
!14 = !DILexicalBlockFile(scope: !9, file: !3, discriminator: 2)
!15 = !DILocation(line: 2, column: 1, scope: !16)
!16 = !DILexicalBlockFile(scope: !9, file: !3, discriminator: 3)
!17 = !DILocation(line: 3, column: 1, scope: !9)
```