# Entity class

This class is responsible for creating entities and their properties.

This class is in the namespace Engine.

## Attributes

- `identifier: Identifier` &mdash; entity identifier
- `cs: CoordinateSystem` &mdash; entity coordinate system
- `properties: map<string, PropertyType>` &mdash; entity properties

## Initialization

To create objects of the entity class, we need to connect the appropriate header file: Entity.h

```cpp
Engine::Entity entity;
// in this case coordinate system of the entity will be not initialized
```

```cpp
// initialization of Coordinate system cs
Engine::Entity entity(cs);
```

## Methods 

To use the methods of the entity class, we need to connect the appropriate header file: Entity.h

- SetProperty()

This method sets property for the specified entity.

```cpp
Engine::Entity entity();

entity.SetProperty("type", "circle");
entity.SetProperty("center", Point({0, 0}));
```

Property types are defined in PropertyType (variant<...>).

- GetProperty()

This method returns property of the specified entity by the key (string).

```cpp
Engine::Entity entity();

entity.SetProperty("type", "circle");
entity.SetProperty("center", Point({0, 0});

string type = get<string>(entity.GetProperty("type"));
Point center = get<Point>(entity.GetProperty("center"));
```

If we try to get the property by key that doesn't exists, we will get the corresponding Engine Exception.

- RemoveProperty()

This method removes property of the specified entity by key (string).

```cpp
Engine::Entity entity();

entity.SetProperty("type", "circle");
entity.RemoveProperty("type");
// now entity doesn't have property with key "type"
```

- HasProperty()

This method checks if specified entity has property with the given key.

```cpp
Engine::Entity entity();

entity.SetProperty("type", "circle");

bool hasType = entity.HasProperty("type");
// hasType : true
bool hasSize =  entity.HasProperty("size");
// hasSize : false
```


