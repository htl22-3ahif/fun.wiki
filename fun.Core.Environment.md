The environment is a container for its entities. All it does is create a world for entities. The primary purpose is to provide communication between entities. 

### private variables

```c# 
private readonly List<Entity> entities;
```
This is just a simple list containing all entites in the environment. Should be self explanatory.
___
```c#
private bool inizialized;
```
This variable has a more complicated function. There is the Method `Inizialize()`. It's true after `Inizialize()` gets called. You can use this variable to check if the environment has been initialized. Currently, it's only used in `AddEntity(Entity entity)` (I will also explain why).

### properties

```c#
public Entity[] Entities { get { return entities.ToArray(); } }
```
This property is just an interface for accessing the currently contained entities.

### constructors

```c#
Environment();
```
It is the standard constructor, who initializes all variables.

### methods
```c#
public void AddEntity(Entity entity);
```
This method is the most important. With it you have the ability to add entities to the environment. It's structured in three parts.

1. Check if there already is an entity with the same name (if there is => ArgumentException)

2. Add the entity

3. If the environment has already been initialized, call the entity's initialize function and trigger the `OnEntityAdded(Entity entity)` event for every other entity. 

I think their purposes should be clear. The last one is little bit special. We want to be able to dynamically add entities, even if the program's is aleady running. So we inizialize it, because the `Initialize()` Method of the entity will never be called from this moment on. We also want to inform all other entities that a new entity joined the environment, so that they can react properly. 
___
```c#
public Entity GetEntity(string name);
```
This function returns entities by name. All it does is going through the list of entities and returning one entity that's name matches the parameter given. If the method finds no entity, it throws an ArgumentException.
___
```c#
public void Close();
```
This method should be called when the program closes. Calling this method will make it go through the list of all entities and call their `Close()` method.
___
```c#
public void Initialize();
```
This method should be called when the programs starts. Calling this method will make it go through the list of all entities and call their `Initialize()` method. It also sets `initialized` to true.
___
```c#
public void Update(double time);
```
The purpose of this method is to update all entities globally. The time parameter is the time in seconds that's passed since the method was last called.