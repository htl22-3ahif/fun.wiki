The environment is the container of its entities. It just should classify an world, where entites exist. The main function is to provide communication between other entities, so they can interact with each other.

### private variables

```c# 
private readonly List<Entity> entities;
```
This is just a simple list containing all entites in the environment. Should be self explanatory.
___
```c#
private bool inizialized;
```
So this variable has a more complicated function. There is the Method `Inizialize()`. It is true, when `Inizialize()` was called. So you can use this variable for checking if the environment has initialized. At this time, it is only used in `AddEntity(Entity entity)` (I will also explain why).

### properties

```c#
public Entity[] Entities { get { return entities.ToArray(); } }
```
This property is just an interface to access the currently contained entities.

### constructors

```c#
Environment();
```
It is the standard constructor, who initializes all variables.

### methods
```c#
public void AddEntity(Entity entity);
```
This method is the most important. With it you have the ability to add entities to the environment. It is structured in three parts.

1. Checking if there is an entity with the same name (if it is => ArgumentException)

2. Adding the entity

3. If the environment was already initialized, call the initialize function of the entity, and trigger the `OnEntityAdded(Entity entity)` event for every other entity

I think the purposes should be clear. The last one is little bit special. We just wanted to have the ability to dynamicly add entities, even if it is aleady running. So we inizialize it, because the `Initialize()` Method of the entity will never be called from this moment on. We also wanted to inform all other entities, that a new entity joind the environment, so that they can react properly
___
```c#
public Entity GetEntity(string name);
```
This function provides the ability to get an entity by name. All it is doing is just to go through all entities and find one with the same name given as parameter. If it is not found, it throw an ArgumentException.
___
```c#
public void Close();
```
This method should be called when the program is about to close. When calling this function, it will go through all entities and call their `Close()` method.
___
```c#
public void Initialize();
```
This method is supposed to inizialize the entites. It should also be called once at the beginning. It is also setting `initialized` at true.
___
```c#
public void Update(double time);
```
The purpose is to get all entites updated. The time parameter is the time in seconds since the method was called last.