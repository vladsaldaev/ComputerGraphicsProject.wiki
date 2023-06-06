# EntitiesList class

This class is responsible for storing (adding to, removing from) entities in the list.

This class is in the namespace Engine.

## Attributes

- `entities: list<Entity>` &mdash; list of entities

## Initialization

To create objects of the EntitiesList class, we need to connect the appropriate header file: EntitiesList.h

```cpp
Engine::EntitiesList lst;
```

## Methods

To use the methods of the EntitiesList class, we need to connect the corresponding header file: EntitiesList.h

- Append()

This method adds an entity to the entities list (if it's not already on this list).

```cpp
// Initialization of Entity e1, e2
Engine::EntitiesList lst();

lst.Append(e1);
// lst : e1
lst.Append(e2);
// lst : e1 e2

lst.Append(e2);
// lst : e1 e2
```

- Remove()

This method removes an entity from the specified entities list (if it is on the list) by its identifier.

```cpp
// Initialization of Entity e1
Engine::EntitiesList lst();

lst.Append(e1);
// lst : e1

lst.Remove(e1.identifier);
// lst : <empty>
```

- Get()

This method returns an entity from the specified entities list by its identifier.

```cpp
// Initialization of Entity e1
Engine::EntitiesList lst();

lst.Append(e1);

Engine::Entity e = lst.Get(e1.identifier);
```

If we try to get an entity which is not in the specified entities list, then we will get the corresponding Engine Exception.

- Execute()

This method..  (да, этот метод)

