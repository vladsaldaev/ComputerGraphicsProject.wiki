# HyperPlane class

This class is declared in the namespace Engine.

# Attributes

This class inherits from Object class and has no special attributes.

# Initialization

To create objects of the HyperPlane class, we need to connect the following header file: HyperPlane.h

```cpp
// Initialization of Game::Object obj, Point position, Vector normal

Engine::HyperPlane plane(obj, position, normal);
```

If object of Entity class has property type equal to `HyperPlane` and properties 'normal', 'position'.

```cpp
// Initialization of Entity entity with properties:
// "type": `"HyperPlane": string`
// "normal": `normal: Vector`
// "position": 'position: Point`

Engine::HyperPlane plane(entity);

# Methods

To use the methods of the HyperPlane class, we need to connect the following header file: HyperPlane.h

- PlanarRotate()

This method uses method Game::Object::PlanarRotate(axis1, axis2, angle).

- Rotate3D()

This method uses method Game::Object::Rotate3D(angle1, angle2, angle3).

- IntersectionDistance()

This method returns the distance to the point of intersection with the plane from the beginning of the given ray.

