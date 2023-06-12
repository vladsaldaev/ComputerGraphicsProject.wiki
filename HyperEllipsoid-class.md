# HyperEllipsoid class

This class is declared in the namespace Engine.

# Attributes

This class inherits from Object class and has no special attributes.

# Initialization

To create objects of the HyperEllipsoid class, we need to connect the following header file: HyperEllipsoid.h

```cpp
// Initialization of Game::Object obj, Point position, Vector direction, Vector semiAxes

Engine::HyperPlane plane(obj, position, direction, semiAxes);
```

If object of Entity class has property type equal to `HyperEllipsoid` and properties 'direction', 'position', 'semiAxes'

```cpp
// Initialization of Entity entity with properties:
// "type": `"HyperPlane": string`
// "normal": `direction: Vector`
// "position": 'position: Point`
// "semiAxes": 'semiAxes: Vector`

Engine::HyperEllipsoid plane(entity);

# Methods

To use the methods of the HyperEllipsoid class, we need to connect the following header file: HyperEllisoid.h

- PlanarRotate()

This method uses method Game::Object::PlanarRotate(axis1, axis2, angle).

- Rotate3D()

This method uses method Game::Object::Rotate3D(angle1, angle2, angle3).

- IntersectionDistance()

This method returns the distance to the point of intersection with the hyperellipsoid from the beginning of the given ray.

