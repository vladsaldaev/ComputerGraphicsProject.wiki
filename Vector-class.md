# Vector class 

Vector class inherits from the Matrix class.

This class is responsible for the creation and operations on vectors.


## Attributes

This class inherits all attributes of the matrix class.

But this class has an extra field:

- **isTransposed** (bool) - a variable that contains information about whether the vector is transposed

By default, all vectors are created as columns (width = 1).

The **isTransposed** (bool) field has the value **false** if the vector is a column and **true** if the vector is a row.


## Initialization

To create objects of the vector class, we need to connect the appropriate header file: Vector.h


```C++
Vector vec({ 1, 2, 3 });
```

If we set the dimension of the vector, then all elements of the vector will be zero.

```C++
int dim = 3;
Vector vec(dim);
// vec = { 0, 0, 0 }
```

If the dimension of the vector is already set, then we can read its elements from the stream in the following form:

```C++
input >> vec;
```

```C++
[input]:
1 2 3
```

We can display vector in the following form:

```c++
output << vec;
```

```cpp
[output]:
1 2 3
```

## Arithmetic operations

To perform operations with objects of the vector class, we need to connect the appropriate header file: Vector.h


Note: _for each method vector/vectors should be initialized._

The following arithmetic operations are defined:


- addition

```c++
Vector vec1({ 1, 2, 3 });
Vector vec2({ 2, 3, 4 });

output << vec1 + vec2;
```

```cpp
[output]:
3 5 7
```

This method is only for two vectors which have same dimension.

If we try to use this method for two vectors which have different dimension, then we will get the corresponding Engine Exception.


- subtraction

```c++
Vector vec1({ 1, 2, 3 });
Vector vec2({ 1, 1, 1 });

output << vec1 - vec2;
```

```cpp
[output]:
0 1 2
```

This method is only for two vectors which have same dimension.

If we try to use this method for two vectors which have different dimension, then we will get the corresponding Engine Exception.


- multiplying a vector by a number

```c++
Vector vec({ 1, 2, 3 });
float num = 3.0;

output << vec * num;
```

```cpp
[output]:
3 6 9
```


- division a vector by a number

```c++
Vector vec({ 3, 6, 9 });
float num = 3.0;

output << vec / num;
```

```cpp
[output]:
1 2 3
```

If we try to use this method for number equal to zero, then we will get the corresponding Engine Exception.

- matrix multiplication of vectors

This is a matrix class method, but it also works for vectors.

```c++
Vector vec1({ 1, 2 });
Vector vec2({ 3, 4 });

output << vec1 * vec2.Transpose();
```
```cpp
[output]:
3 4
6 8
```

## Methods

To use the methods of the vector class, we need to connect the appropriate header file: Vector.h

Note: _for all methods vector/vectors should be initialized._

- Dim()

```c++
Vector vec({ 1, 2, 3 });

output << vec.Dim();
```

```cpp
[output]:
3
```

This method return dimension of given vector.

- IsTransposed()

```c++
Vector vec({ 1, 2, 3 });

output << vec.IsTransposed() << " " << vec.Transpose().IsTransposed();
```

```cpp
[output]:
0 1
```

If given vector is a row, then method return _True_, else this method return _False_.

- Transpose()

```c++ 
Vector vec({ 1, 2 });

output << vec.Transpose();
```

```cpp
[output]:
1
2
```

This method returns the transposed vector for the given vector.

- Rotate()

```c++
int axisIndex1 = 0, axisIndex2 = 1;
float angle = 90;

Vector vec({ 1, 2, 3 });

output << vec.Rotate(axisIndex1, axisIndex2, angle);
```

```cpp
[output]:
2 -1 3
```

This method returns the vector obtained as a result of the rotation of given vector by a given angle for given axis indices.

Axis indeces should be not equal, positive (or equal to zero), else we will get the corresponding Engine Exception.

Axis indeces should be less than given vector dimension, else we will get the corresponding Engine Exception.

- ScalarProduct()

```c++
Vector vec1({ 1, 2, 3 });
Vector vec2({ 4, 5, 6 });

output << vec1 % vec2;
```

```cpp
[output]:
32
```

This method returns the scalar product of two given vectors in an orthogonal basis.

If we try to use this method for two vectors, which have different dimension, then we will get the corresponding Engine Exception.

- VectorProduct()

```c++
Vector vec1({ 1.0, 2.0, 3.0 });
Vector vec2({ 4.0, 5.0, 6.0 });

output << vec1 ^ vec2;
```

```cpp
[output]:
-3 6 -3
```

This method returns the vector product (number) of two given vectors in an orthogonal basis.

If we try to use this method for two vectors, which dimension are not equal to 3, then we will get the corresponding Engine Exception.

- Length()

```c++
Vector vec({ 1, 2, 2 });

output << vec.Length();
```

```cpp
[output]:
3
```

This method returns the square root of the scalar product of a vector on itself in an orthogonal basis.

- Normalize()

```c++
Vector vec({ 0, 0, 9 });

output << vec.Normalize();
```

```cpp
[output]:
0 0 1
```

This method returns normalized vector of given vector.

If length of the given vector is equal to zero, then method will return a given vector.

- Gram()

```c++
int size = 2;

  Vector* vectorList = new Vector[size];
  vectorList[0] = Vector({ 1, 0 });
  vectorList[1] = Vector({ 0, 1 });

  Matrix GramMatrix = Vector::Gram(vectorList, size);

  output << GramMatrix;
```

```cpp
[output]:
1 0
0 1
```

This method is static and return Gram matrix for given vectors.

Vectors number should be equal to their dimension, else we will get the corresponding Engine Exception.

