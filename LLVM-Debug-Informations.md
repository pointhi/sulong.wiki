http://llvm.org/releases/3.2/docs/SourceLevelDebugging.html

http://llvm.org/releases/3.4/docs/SourceLevelDebugging.html#c-c-struct-union-types

http://llvm.org/releases/3.8.0/docs/SourceLevelDebugging.html

http://llvm.org/releases/3.2/docs/LangRef.html#metadata

http://llvm.org/docs/LangRef.html#metadata

https://github.com/llvm-mirror/llvm/blob/release_32/include/llvm/Support/Dwarf.h

It seems like the metadata content/structure is defined by it's tag, which could change when the llvm verions changes. Sadly, I didn't found a documentation for 3.8, but it look like, for example the struct type is already described correctly in the doc of llvm 3.4

## Example

```c
struct p {
    int x[2];
    int y;
};

int main() {
    struct p p1 = {.x={1, 2}}, p2, p3;
    p1.x[1]=3;
}
```

```llvm
; ModuleID = '../test/basic.c'
target datalayout = "e-p:64:64:64-i1:8:8-i8:8:8-i16:16:16-i32:32:32-i64:64:64-f32:32:32-f64:64:64-v64:64:64-v128:128:128-a0:0:64-s0:64:64-f80:128:128-n8:16:32:64-S128"
target triple = "x86_64-unknown-linux-gnu"

%struct.p = type { [2 x i32], i32 }

@main.p1 = private unnamed_addr constant %struct.p { [2 x i32] [i32 1, i32 2], i32 0 }, align 4

define i32 @main() nounwind uwtable {
  %p1 = alloca %struct.p, align 4
  %p2 = alloca %struct.p, align 4
  %p3 = alloca %struct.p, align 4
  call void @llvm.dbg.declare(metadata !{%struct.p* %p1}, metadata !10), !dbg !19
  %1 = bitcast %struct.p* %p1 to i8*, !dbg !19
  call void @llvm.memcpy.p0i8.p0i8.i64(i8* %1, i8* bitcast (%struct.p* @main.p1 to i8*), i64 12, i32 4, i1 false), !dbg !19
  call void @llvm.dbg.declare(metadata !{%struct.p* %p2}, metadata !20), !dbg !19
  call void @llvm.dbg.declare(metadata !{%struct.p* %p3}, metadata !21), !dbg !19
  %2 = getelementptr inbounds %struct.p* %p1, i32 0, i32 0, !dbg !22
  %3 = getelementptr inbounds [2 x i32]* %2, i32 0, i64 1, !dbg !22
  store i32 3, i32* %3, align 4, !dbg !22
  ret i32 0, !dbg !23
}

declare void @llvm.dbg.declare(metadata, metadata) nounwind readnone

declare void @llvm.memcpy.p0i8.p0i8.i64(i8* nocapture, i8* nocapture, i64, i32, i1) nounwind

!llvm.dbg.cu = !{!0}

!0 = metadata !{i32 786449, i32 0, i32 12, metadata !"../test/basic.c", metadata !"/home/thomas/Dokumente/JKU/sulong-dev/sulong", metadata !"clang version 3.2 (tags/RELEASE_32/final)", i1 true, i1 false, metadata !"", i32 0, metadata !1, metadata !1, metadata !3, metadata !1} ; [ DW_TAG_compile_unit ] [/home/thomas/Dokumente/JKU/sulong-dev/sulong/../test/basic.c] [DW_LANG_C99]
!1 = metadata !{metadata !2}
!2 = metadata !{i32 0}
!3 = metadata !{metadata !4}
!4 = metadata !{metadata !5}
!5 = metadata !{i32 786478, i32 0, metadata !6, metadata !"main", metadata !"main", metadata !"", metadata !6, i32 6, metadata !7, i1 false, i1 true, i32 0, i32 0, null, i32 0, i1 false, i32 ()* @main, null, null, metadata !1, i32 6} ; [ DW_TAG_subprogram ] [line 6] [def] [main]
!6 = metadata !{i32 786473, metadata !"../test/basic.c", metadata !"/home/thomas/Dokumente/JKU/sulong-dev/sulong", null} ; [ DW_TAG_file_type ]
!7 = metadata !{i32 786453, i32 0, metadata !"", i32 0, i32 0, i64 0, i64 0, i64 0, i32 0, null, metadata !8, i32 0, i32 0} ; [ DW_TAG_subroutine_type ] [line 0, size 0, align 0, offset 0] [from ]
!8 = metadata !{metadata !9}
!9 = metadata !{i32 786468, null, metadata !"int", null, i32 0, i64 32, i64 32, i64 0, i32 0, i32 5} ; [ DW_TAG_base_type ] [int] [line 0, size 32, align 32, offset 0, enc DW_ATE_signed]
!10 = metadata !{i32 786688, metadata !11, metadata !"p1", metadata !6, i32 7, metadata !12, i32 0, i32 0} ; [ DW_TAG_auto_variable ] [p1] [line 7]
!11 = metadata !{i32 786443, metadata !5, i32 6, i32 0, metadata !6, i32 0} ; [ DW_TAG_lexical_block ] [/home/thomas/Dokumente/JKU/sulong-dev/sulong/../test/basic.c]
!12 = metadata !{i32 786451, null, metadata !"p", metadata !6, i32 1, i64 96, i64 32, i32 0, i32 0, null, metadata !13, i32 0, i32 0, i32 0} ; [ DW_TAG_structure_type ] [p] [line 1, size 96, align 32, offset 0] [from ]
!13 = metadata !{metadata !14, metadata !18}
!14 = metadata !{i32 786445, metadata !12, metadata !"x", metadata !6, i32 2, i64 64, i64 32, i64 0, i32 0, metadata !15} ; [ DW_TAG_member ] [x] [line 2, size 64, align 32, offset 0] [from ]
!15 = metadata !{i32 786433, null, metadata !"", null, i32 0, i64 64, i64 32, i32 0, i32 0, metadata !9, metadata !16, i32 0, i32 0} ; [ DW_TAG_array_type ] [line 0, size 64, align 32, offset 0] [from int]
!16 = metadata !{metadata !17}
!17 = metadata !{i32 786465, i64 0, i64 1}        ; [ DW_TAG_subrange_type ] [0, 1]
!18 = metadata !{i32 786445, metadata !12, metadata !"y", metadata !6, i32 3, i64 32, i64 32, i64 64, i32 0, metadata !9} ; [ DW_TAG_member ] [y] [line 3, size 32, align 32, offset 64] [from int]
!19 = metadata !{i32 7, i32 0, metadata !11, null}
!20 = metadata !{i32 786688, metadata !11, metadata !"p2", metadata !6, i32 7, metadata !12, i32 0, i32 0} ; [ DW_TAG_auto_variable ] [p2] [line 7]
!21 = metadata !{i32 786688, metadata !11, metadata !"p3", metadata !6, i32 7, metadata !12, i32 0, i32 0} ; [ DW_TAG_auto_variable ] [p3] [line 7]
!22 = metadata !{i32 8, i32 0, metadata !11, null}
!23 = metadata !{i32 9, i32 0, metadata !11, null}
```