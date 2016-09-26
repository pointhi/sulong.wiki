Until I add test cases for metadatata parser, I collect those test cases at this page:

## multiple occourences of the same ForwardReference were not resolved

### Error

When a structure contained multiple forward references on the same symbol, only the last one was resolved.

Note: This Bug only triggered when compiled with enabled debugging symbols (```-g```)

### HowTo Reproduce

```c
struct _point {
    double x;
    double y;
};

typedef struct _point point;

// this line creates two forward references on the same symbol (20.0)
point p1 = { 20.0, 20.0 };

int main () {
    return 0;
}
```

### References

https://github.com/graalvm/sulong/pull/470/commits/c18a56e2e1b6cd7c22eede91c61140066fd6f2f2


## Multiple Typedef on the same Struct are not handled correctly

### Error

```
AssertionError: contradictory type informations given
```

### HowTo Reproduce

```c
struct _point {
    int x, y;
};

typedef struct _point myPoint;
typedef struct _point yourPoint;

void foo() {
    yourPoint p;
}

int main () {
    myPoint p;
    return 0;
}
```

### References

https://github.com/graalvm/sulong/commit/8cb35f46367d7ca114cd41e3b668fa81361d489b


## cannot handle metadata node when doing some optimisation (including tail call)

### Error

```
Caused by: java.lang.ArrayIndexOutOfBoundsException: 2
	at uk.ac.man.cs.llvm.ir.module.MetadataArgumentParser.get(MetadataArgumentParser.java:104)
	at uk.ac.man.cs.llvm.ir.module.MetadataArgumentParser.next(MetadataArgumentParser.java:75)
	at uk.ac.man.cs.llvm.ir.module.MetadataV32.createDwDerivedType(MetadataV32.java:438)
```

### HowTo Reproduce

```c
#include <stdio.h>

int factorial (int x, int y){
  if (x==0)
    return y;
  else
    return factorial(x-1,y*x);
}

int main(void)
{
    printf("a=%d\n", factorial(5, 10));
    return 0;
}
```

```
mx su-clang -S -emit-llvm -g -o ../test/tail_call.ll ../test/tail_call.c 
projects/com.oracle.truffle.llvm.tools/tools/llvm/bin/opt -O3 ../test/tail_call.ll -S -o ../test/tail_call.opt.ll
projects/com.oracle.truffle.llvm.tools/tools/llvm/bin/llvm-as ../test/tail_call.opt.ll
mx su-run ../test/tail_call.opt.bc
```