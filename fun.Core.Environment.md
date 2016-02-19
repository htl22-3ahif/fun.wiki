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