# Bilinear Form function

To use the bilinear form function, we need to connect the appropriate header file: Functions.h 

This function returns bilinear form for two given vectors and matrix.

```c++
Matrix mat({
  { 1, 2, 3 },
  { 4, 5, 6 },
  { 7, 8, 9 } });

Vector vec1({ 1, 2, 3 });
Vector vec2({ 4, 5, 6 });

float bilinearForm = BilinearForm(mat, vec1, vec2);

output << bilinearForm;
```

```cpp
[output]:
552
```

Given matrix dimension shoud be equal to vectors dimension, else we will get the corresponding Engine Exception.
