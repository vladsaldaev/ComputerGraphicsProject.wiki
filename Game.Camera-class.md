# Game.Camera class

This class is declared in the namespace Engine inside the Game class.

## Attributes

This class inherits from Game.Object class and has no special attributes.

## Initialization

To create objects of the Game.Camera class, we need to connect the following header file: Game.h

```cpp
// Initialization of Game::Object object; float hfov, drawDistance

Engine::Game::Camera camera(object, hfov, drawDistance);

// properties (key : value)
// all object properties
// "hfov" : hfov
// "drawDistance" : drawDistance
```

```cpp
// Initialization of Game::Object object; float hfov, vfov, drawDistance

Engine::Game::Camera camera(object, hfov, vfov, drawDistance);

// properties (key : value)
// all object properties
// "hfov" : hfov
// "vfov" : vfov
// "drawDistance" : drawDistance
```

```cpp
// Initialization of Game::Object object, float hfov, Point lookAt, float drawDistance

Engine::Game::Camera camera(object, hfov, lookAt, drawDistance);

// properties (key : value)
// all object properties
// "hfov" : hfov
// "lookAt" : lookAt
// "drawDistance" : drawDistance
```

```cpp
// Initialization of Game::Object object; float hfov, vfov; Point lookAt; float drawDistance

Engine::Game::Camera(object, hfov, vfov, lookAt, drawDistance

// properties (key : value)
// all object properties
// "hfov" : hfov
// "vfov" : vfov
// "lookAt" : lookAt
// "drawDistance" : drawDistance
```

## Methods

This class has no methods.



