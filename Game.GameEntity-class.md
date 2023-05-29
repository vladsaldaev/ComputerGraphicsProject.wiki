# Game.GameEntity class



This class is declared in the namespace Engine inside the Game class.

# Attributes

This class inherits from entity class and has no special attributes.

# Initialization

To create objects of the GameEntity class, we need to connect the following header file: Game.h

```cpp
Engine::Game::GameEntity gameEntity();
```

```cpp
// Initialization of Game game
Engine::Game::GameEntity gameEntity(Game& game);

// in this variant, the coordinate system of the gameEntity object 
// becomes the coordinate system of the game object
```