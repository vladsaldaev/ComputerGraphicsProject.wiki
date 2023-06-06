# Identifier class

This class is responsible for generating unique identifiers and storing used identifiers.

This class is in the namespace Engine.

## Attributes

- `existingIdentifiers: unordered_set<string>` &mdash; list of all used identifiers
- `value: string` &mdash; current identifier

Note: _`existingIdentifiers` is a static attribute_

## Initialization

To create object of identifier class, we need to connect the appropriate header file: Identifier.h
```cpp
Engine::Identifier id;
```

## Methods

To use the methods of the identifier class, we need to connect the appropriate header file: Identifier.h

- GetValue()

This method returns the value (string) of the specified identifier.

```cpp
Engine::Identifier id;

output << id.GetValue();
```

```cpp
[output]:
000001886741605a
```

- PrintExistingIdentifiers()

This method is static and it outputs to the specified stream all existing identifiers line by line.

```cpp
// ostream& output
Engine::Identifier id1;
Engine::Identifier id2;
Engine::Identifier id3;

Engine::Identifier::PrintExistingIdentifiers(output);
```

```cpp
[output]:
000001886741605a
000001886741605c
000001886741605d
```

- Generate()

This method is static and it generates (returns) new unique identifier (string).

```
string generatedIdValue = Engine::Identifier::Generate();

output << generatedIdValue;
```

```cpp
[output]:
0000018867405a42
```



