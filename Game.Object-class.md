# Game.Object class

This class is declared in the namespace Engine inside the Game class.

## Attributes

This class inherits from GameEntity class and has no special attributes.

## Initialization

To create objects of the Game.Object class, we need to connect the following header file: Game.h

```cpp
Engine::Game::Object object;
```

```cpp
// Initialization of GameEntity gameEntity

Engine::Game::Object object(gameEntity);

// properties : all gameEntity properties
```

```cpp
// Initialization of GameEntity gameEntity, Point position, Vector direction
Engine::Game::Object(gameEntity, position, direction);

// properties (key : value)
// all gameEntity properties
// "position" : position
// "direciton" : direction 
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

This method rotates the object's direction vector in the plane defined by the two axes by the specified angle (in radians).

```cpp
Engine::Game::Object obj;

object.SetDirection(Vector({1, 0, 0}));

object.PlanarRotate(0, 1, M_PI / 2); 

output << get<Vector>(object.GetProperty("direction"));
```

```cpp
[output]:
0 -1 0
```

If we try to use this method for axes with negative or coinciding indices, and also if the direction vector is undefined, then we will get the corresponding Engine Exceptions.

- Rotate3D()

This method rotates the object's direction vector by the given three angles (only works for the case when the object is in 3D space).

```cpp
Engine::Game::Object obj;

object.SetDirection(Vector({1, 1, 1}));

object.Rotate3D(M_PI / 2, M_PI / 2, M_PI / 2);

output << get<Vector>(object.GetProperty("direction"));
```

```cpp
[output]:
1 -1 1
```

If we try to use this method on an object that doesn't have direction property, then we will get the corresponding Engine Exception.

- SetPosition()

This method sets the position property to the value of the given point.

```cpp
Engine::Game::Object object;

object.SetPosition(Point({0, 0, 0}));

output << get<Point>(object.GetProperty("position"));
```

```cpp
[output]:
0 0 0
```

- SetDirection()

This method sets the direction property to the value of the given vector.

```cpp
Engine::Game::Object object;

object.SetDirection(Vector({1, 1, 1}));

output << get<Vector>(object.GetProperty("direction"));
```

```cpp
[output]:
1 1 1
```


