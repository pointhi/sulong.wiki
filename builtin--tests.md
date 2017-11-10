ignore:
* __builtin_return_address
* __builtin_types_compatible_p (dragonegg and llvm return different results!!)
 ```c
int main() {
  if(!__builtin_types_compatible_p(int, const int))  {
    return 1;
  }
  if(!__builtin_types_compatible_p(int[], int[8]))  {
    return 1;
  }
  if(__builtin_types_compatible_p(int[], const int[8]))  {
    return 1;
  }
  if(__builtin_types_compatible_p(long, int[2]))  {
    return 1;
  }
  if(__builtin_types_compatible_p(int, long))  {
    return 1;
  }
  if(__builtin_types_compatible_p(int, int*))  {
    return 1;
  }
  if(__builtin_types_compatible_p(int*, const int *))  {
    return 1;
  }
  if(!__builtin_types_compatible_p(int*, int * const))  {
    return 1;
  }
  if(__builtin_types_compatible_p(int*, const int * const))  {
    return 1;
  }
  return 0;
}
```
* __builtin_frame_address
* __builtin_offsetof (testcase added for now)
* __builtin_choose_expr
* __builtin_trap
* __builtin_extract_return_addr
* __builtin_inf
* __builtin_inff
* __builtin_huge_val
* __builtin_huge_valf
* __builtin_nan
* __builtin_nanf
* __builtin_object_size
* __builtin_abort
* __builtin_dwarf_cfa
* __builtin_cpu_supports
* __builtin_bfin_norm_fr1x32 (no idea what the instruction does)
* __builtin_tlbw (no idea what the instruction does)
* __builtin_stdarg_start (https://gcc.gnu.org/bugzilla/show_bug.cgi?id=48201)
* __builtin_classify_type

* __builtin_va_start
* __builtin_va_end
* __builtin_va_arg
* __builtin_va_copy