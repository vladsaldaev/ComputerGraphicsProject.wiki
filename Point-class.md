# Point class

The Point class inherits from the Vector class.

This class is responsible for creation and operations on points, as on geometric objects.


## Attributes

All point class attributes are same as vector class attributes.


## Initialization

To create objects of the point class, we need to connect the appropriate header file: Point.h


```C++
Point p({ 1, 2, 3 });
```

If we set the dimension of the point, then all elements of the point will be zero.

```C++
int dim = 3;

Point p(dim);
// p = { 0, 0, 0 }
```

If the dimension of the point is already set, then we can read its elements (coordinates) from the stream in the following form:

```C++
input >> p;
```

```C++
[input]:
1 2 3
```

We can display point in the following form:

```c++
output << p;
```

```cpp
[output]:
1 2 3
```

## Arithmetic operations

To perform operations with objects of the point class, we need to connect the appropriate header file: Point.h


Note: _for each method point/points and vector/vectors should be initialized._

The following arithmetic operations are defined:

- adding vector

```c++
Point p({ 1, 2, 3 });

Vector vec({ 4, 5, 6 });

Point sum = p + vec;

output << sum;
```

```cpp
[output]:
5 7 9
```

This method returns the point obtained by adding a given vector to the given point.

This operation is not commutative.

Given point and vector should have same dimension, else we will get the corresponding Engine Exception.


- vector subtraction

```c++
Point p({ 1, 2, 3 });

Vector vec({ 4, 5, 6 });

Point sub = p - vec;

output << sub;
```

```cpp
[output]:
-3 -3 -3
```
This method returns the point obtained by subtracting the given vector from the given point.

This operation is not commutative.

Given point and vector should have same dimension, else we will get the corresponding Engine Exception.
