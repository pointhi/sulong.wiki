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
    return 6;
  }
  if(!__builtin_types_compatible_p(int*, int * const))  {
    return 7;
  }
  if(__builtin_types_compatible_p(int*, const int * const))  {
    return 8;
  }
  return 0;
}
```