# VectorSpace class 

This class is responsible for the basis vectors and for performing operations in this basis.

## Attributes

- `basis: Vector*` &mdash; list of vectors included in the basis

- `dim: int` &mdash; dimension of basis (number of vectors in basis)

Note: _number of vectors in the basis is equal to their dimension_

## Initialization

To create objects of the vectorspace class, we need to connect the appropriate header file: VectorSpace.h

```c++
int dim = 2;

Vector* basis = new Vector[dim];
basis[0] = Vector({ 1, 0 }), basis[1] = Vector({ 0, 1 });

VectorSpace vs(basis, dim);
```

## Methods

To use the methods of the vector space class, we need to connect the corresponding header file:

```c++
#include "VectorSpace.h"
```

Note: _for all methods vector/vectors and point/points should be initialized._

- ScalarProduct()

```c++
int size = 3;

Vector* basis = new Vector[size];
basis[0] = Vector({ 1, 2, 0 });
basis[1] = Vector({ 2, 1, 0 });
basis[2] = Vector({ 1, 0, 1 });

VectorSpace vs(basis, size);

Vector vec1({ 1, 2, 3 });
Vector vec2({ 4, 5, 6 });

output << vs.ScalarProduct(vec1, vec2);
```

```cpp
[output]:
230
```

This method returns the vector obtained as the result of the scalar product of two given vectors in a given basis.

Given vectors should have same dimension with vector space, else we will get the corresponding Engine Exception.


- VectorProduct()

```c++
int size = 3;

Vector* basis = new Vector[size];
basis[0] = Vector({ 1, 2, 0 });
basis[1] = Vector({ 2, 1, 0 });
basis[2] = Vector({ 1, 0, 1 });

VectorSpace vs(basis, size);

Vector vec1({ 1, 2, 3 });
Vector vec2({ 4, 5, 6 });

output << vs.VectorProduct(vec1, vec2);
```

```cpp
[output]:
6 0 -3
```

This method returns the vector obtained as the result of the vector product of two given vectors in a given basis.

Given vectors should have same dimension with vector space, else we will get the corresponding Engine Exception.

- Length()

This method returns the length for the given vector in the specified vector space

```cpp
Vector* basis = new Vector;
basis[0] = Vector({2, 0});
basis[1] = Vector({0, 2});

VectorSpace vs(2, basis);
Vector vec({2, 0});

output << vs.Length(vec);
```

```cpp
[output]:
4
```

Given vector and specified vector space should be initialized and have same dimensions, else we will get the corresponding Engine Exceptions.

- Normalize()

This method returns the normalized vector for the given one in the specified vector space

```cpp
Vector* basis = new Vector;
basis[0] = Vector({2, 0});
basis[1] = Vector({0, 2});

VectorSpace vs(2, basis);
Vector vec({2, 0});

output << vs.Normalize(vec);
```

```cpp
[output]:
0.5 0 
```

Given vector and specified vector space should be initialized and have same dimensions, else we will get the corresponding Engine Exceptions.

- AsVector()

```c++
int size = 3;

Vector* basis = new Vector[size];
basis[0] = Vector({ 1, 2, 0 });
basis[1] = Vector({ 2, 1, 0 });
basis[2] = Vector({ 1, 0, 1 });

VectorSpace vs(basis, size);
```

```cpp
[output]:
8 4 3
```

This method returns a vector obtained by adding the given basis vectors multiplied by the corresponding coordinates of the point.

Given point should have dimension equal to the vector space dimension, else we will get the corresponding Engine Exception.
