# Matrix class

This class is responsible for the creation and operations on matrices.

## Attributes

- **height** (int) - number of rows in the matrix
- **width** (int) - number of columns in the matrix
- **elements** (float**) - array of matrix elements


## Initialization

To create objects of the matrix class, we need to connect the appropriate header file: Matrix.h


```C++
Matrix mat({
 {1, 2, 3},
 {4, 5, 6} });
```

If we only set the dimensions of the matrix, then all elements of the matrix will be zero.

```C++
int height = 2, width = 3;
Matrix mat(height, width);
```

If the dimensions of the matrix are already set, then we can read its elements from the stream in the following form:

```C++
input >> mat;
```

```С++
[input]:
1 2 3
4 5 6
```

We can display matrix in the following form:

```C++
output << mat;
```

```cpp
[output]:
1 2 3
4 5 6
```


## Arithmetic operations

To perform operations with objects of the Matrix class, we need to connect the appropriate header file: Matrix.h


Note: _for each method matrix/matrixes should be initialized._

The following arithmetic operations are defined:


- addition

```C++
Matrix mat1({ 
 {3, 5},
 {2, 6} });
Matrix mat2({
 {2, 1}, 
 {0, 4} });

output << mat1 + mat2;
```

```cpp
[output]:
5 6
2 10
```

This method is only for matrixes, which have same dimensions.

If we try to use this method for matrixes, which have different dimensions, then we will get the corresponding Engine Exception.


- subtraction

```C++
Matrix mat1({ 
 {3, 5},
 {2, 6} });
Matrix mat2({
 {2, 1}, 
 {0, 4} });

output << mat1 - mat2;
```

```cpp
[output]:
1 4
2 2
```

This method is only for matrixes, which have same dimensions.

If we try to use this method for matrixes, which have different dimensions, then we will get the corresponding Engine Exception.


- multiplying a matrix by a number

```C++
Matrix mat({
 {1, 2},
 {3, 4} });
float num = 2;

output << mat * num;
```

```cpp
[output]:
2 4
6 8
```


- division a matrix by a number

```C++
Matrix mat({
 {2, 4},
 {6, 8} });
float num = 2;

output << mat / num;
```

```cpp
[output]:
1 2
3 4
```

If we try to use this method with number equal to zero, then we will get the corresponding Engine Exception.


- matrix multiplication

```C++
Matrix mat1({
 {1, 2},
 {3, 4} });
Matrix mat2({
 {5, 6},
 {7, 8} });

output << mat1 * mat2;
```

```cpp
[output]:
19 22
43 50
```

This method is defined for two matrices such that the number of columns in the first matrix is equal to the number of rows in the second matrix.

If we try to use this method for matrices that don't satisfy this condition, we will get the corresponding Engine Exception.


## Methods

To use the methods of the matrix class, we need to connect the corresponding header file:

```c++
#include "Matrix.h"
```

Note: _for all methods matrix/matrices should be initialized._


- Identity()

```c++
int size = 2;

output << Matrix::Identity(size);
```

```cpp
[output]:
1 0
0 1
```

This method return identity matrix of given size.

Size should be positive, else we will get the corresponding Engine Exception.


- Minor()

```c++
Matrix mat({
 { 1, 2, 3 }, 
 { 4, 5, 6 }, 
 { 7, 8, 9 } });

 int rowIndex = 0, colIndex = 0;

 output << mat.Minor(rowIndex, colIndex);
```

```cpp
[output]:
5 6
7 8
```

This method return minor for given element indexes of given square matrix.

If matrix is not square / indexes are invalid / matrix sizes are equal to 1, then we will get the corresponding Engine Exceptions.


- Determinant()

```c++
Matrix mat({
 {3, 5, 1},
 {2, 7, 4},
 {1, 3, 2} });

 output << mat.Determinant();
 ```

 ```cpp
 [output]:
 5
 ```

 This method return the determinant of given matrix.

 Given matrix should be square, else we will get the corresponding Engine Exception.


- Transpose()

```c++
Matrix mat({
 {1, 2, 3},
 {4, 5, 6} });

 output << mat.Transpose();
 ```

 ```cpp
 [output]:
 1 4
 2 5
 3 6
 ```

 This method returns the transposed matrix for the given matrix.


- Norm()

```c++
Matrix mat({
  { 1, 2, 3 },
  { 4, -5, -6 },
  { -7, 8, 9 } });

float norm = mat.Norm();

output << norm;
```

```cpp
[output]:
24
```

This method returns the norm (number) of the matrix.

Norm of the matrix - maximum sum of modules of elements in a single row.


- Inverse()

```c++
Matrix mat({
 { 2, 5, 7 },
 { 6, 3, 4 },
 { 5, -2, -3} });

 output << mat.Inverse();
```

```cpp
[output]:
1 -1 1
-38 41 -34
27 -29 24
```

This method return inverse matrix for the given.

If given matrix is not square / is singular, then we will get the corresponding Engine Exceptions.


- RotationMatrix()

```c++
int size = 3, axisIndex1 = 0, axisIndex2 = 1;
float angle = 90;

Matrix rotation = Matrix::RotationMatrix(size, axisIndex1, axisIndex2, angle);

output << rotation;
```

```cpp
[output]:
0 -1 0
1 0 0
0 0 1
```

This method returns rotation matrix of given size for two given axis indexes and angle.

Given size should be positive, else we will get the corresponding Engine Exception.

Given axis indeces should be not equal, positive (or equal to zero), else we will get the corresponding Engine Exception.


- TaitBryanMatrix()

```c++
float angle1 = 30, angle2 = 45, angle3 = 60;

Matrix TaitBryanMatrix = Matrix::TaitBryanMatrix(angle1, angle2, angle3);
```

```cpp
[output]:
0.612378 -0.353555 0.70711
0.780338 0.126826 -0.612378
0.126826 0.926785 0.353555
```

This method returns Tait Bryan matrix (3x3) for three given angles.

