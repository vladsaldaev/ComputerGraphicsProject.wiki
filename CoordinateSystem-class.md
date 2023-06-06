# CoordinateSystem class

This class contains the initial point and the basis of the system.


## Attributes

- `initialPoint: Point` &mdash; the initial point of the coordinate system
- `space: VectorSpace` &mdash; the basis vectors of the coordinate system


## Initialization

To create objects of the coordinate system class, we need to connect the appropriate header file: CoordinateSystem.h


```C++
int size = 2;

Point initial({ 0, 0 });

Vector* basis = new Vector[size];
basis[0] = Vector({ 1, 0 }), basis[1] = Vector({ 0, 1 });

VectorSpace vs(basis, size);

CoordinateSystem Oxy(initial, vs);
```

