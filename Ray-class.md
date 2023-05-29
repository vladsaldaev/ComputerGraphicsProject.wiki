# Ray class

This class is responsible for creating rays.

This class is in the namespace Engine.

## Attributes

- cs (CoordinateSystem) - ray coordinate system
- initialPoint(Point) - ray start point
- direction(Vector) - ray direction

## Initialization

To create objects of the ray class, we need to connect the appropriate header file: Ray.h

To create object of Ray class, we can specify only coordinate system as argument:

```cpp
Point pt({0, 0});
Vector* basis = new Vector[2];
VectorSpace vs(basis, 2);

CoordinateSystem cs(pt, space);

Engine::Ray(cs);

// in this case, 
// the starting point of the ray will be assigned the value of the starting point of the coordinate system, 
// and its direction - the first vector of the basis of the coordinate system.
```

We can also specify as arguments additionally the starting point and direction of the ray:

```cpp
Point pt({0, 0});
Vector* basis = new Vector[2];
VectorSpace vs(basis, 2);

CoordinateSystem cs(pt, space);
Point initial({1, 2});
Vector direction({1, 1});

Engine::Ray(cs, initial, direction);
```

## Methods 

To use the methods of the ray class, we need to connect the appropriate header file: Ray.h

- Normalize()

This method normalize direction of the specified ray in the basis of the coordinate system.

