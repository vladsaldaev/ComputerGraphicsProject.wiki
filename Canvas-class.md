# Canvas class

This class is defined in the namespace Engine.

This class is responsible for creating, storing and updating the distance matrix for a specific camera.

# Attributes

- `height: int` &mdash; height of the canvas
- `width: int` &mdash; width of the canvas
- `distances: Matrix` &mdash; intersection distances for selected camera and game
- `camera: Game::Camera` &mdash; selected camera
- `charmap: string` &mdash; charmap for drawing using symbols.

# Initialization

To create objects of the Canvas class, we need to connect the following header file: Canvas.h

```cpp
// Initialization of int height, int width, Game game, Game::Camera camera, std::string charmap (optional)

Engine::Canvas canvas(height, width, game, camera, charmap);
```

# Methods 

To use the methods of the Canvas class, we need to connect the following header file: Canvas.h

- Draw()

This method draws a matrix for the selected camera.

- GetIntersectionDistance()

This method returns the distance to the intersection of the ray with the entity, depending on its type.

- Update()

This method updates distances matrix.





