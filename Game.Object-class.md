# Game.Object class

This class is declared in the namespace Engine inside the Game class.

## Attributes

This class inherits from GameEntity class and has no special attributes.

## Initialization

To create objects of the Game.Object class, we need to connect the following header file: Game.h

```cpp
Engine::Game::Object object();
```

```cpp
// Initialization of GameEntity gameEntity
Engine::Game::Object object(gameEntity);

// properties (key : value)
// "position" : initial point of the coordinate system
// "direciton" : first basis vector of the coordinate system
```

```cpp
// Initialization of GameEntity gameEntity, Point position, Vector direction
Engine::Game::Object(gameEntity, position, direction);

// properties (key : value)
// "position" : position
// "direciton" : direction (normalized)
```

## Methods

To use the methods of the Game.Object class, we need to connect the following header file: Game.h

- Move()

This method moves moves the object's position point along the direction vector of the object by the specified distance.

```cpp
Engine::Game::Object object();
object.SetProperty("position", Point({0, 0}));
object.SetProperty("direction", Vector({1, 0}));

object.Move(10);

Point objectPosition = get<Point>(object.GetProperty("position");
// objectPosition : {10, 0}
```

If the position and direction properties are not specified for the object, then we will get the corresponding Engine Exceptions.

- PlanarRotate()

This method rotates an object in a plane defined by two axes.

- Rotate3D()

...

- SetPosition()

...

- SetDirection()

...




