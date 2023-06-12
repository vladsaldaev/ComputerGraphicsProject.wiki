# Game class

This class is in the namespace Engine

## Attributes

- `gameEntities: EntitiesList` &mdash; game entities list
- `cs: CoordinateSystem` &mdash; game coordinate system
- `es: EventSystem` &mdash; game events

## Initialization

To create objects of the game class, we need to connect the appropriate header file: Game.h

```cpp
// Initialization of CoordinateSystem cs, EntitiesList gameEntities, EventSystem es;
Engine::Game(cs, gameEntities, es);
```

## Methods

To use the methods of the game class, we need to connect the corresponding header file: Game.h

- GetEventSystem()

This methods returns game EventSystem.

- Run()

This method runs the specified game.

- Update()

This method updates game parameters.

- Exit()

This method ends the specified game.

- GetEntityClass()

This method returns an object of class entity with the coordinate system from the specified game class object.

```cpp
// Initialization of CoordinateSystem cs, EntitiesList gameEntities
Engine::Game game(cs, gameEntities);

Engine::Entity entity = game.GetEntityClass();
```

- GetRayClass()

This method returns an object of class ray with the coordinate system from the specified object of class game.

```cpp
// Initialization of CoordinateSystem cs, EntitiesList gameEntities
Engine::Game game(cs, gameEntities);

Engine::Ray entity = game.GetRayClass();
```

