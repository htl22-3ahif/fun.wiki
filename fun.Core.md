This is the core of our project. As you have maybe noticed, it is pretty small. That is acually on purpose. Because of the tiny core, you can modify even more. And that is what our engine is supposed to do.

Our goal was to create a core, that can classify all states of an world with a minimum of effort. We came up with an idea, which was pretty good in our sights. It could remain at the known entity-model in games, but we modified it a little bit.

The core just contains three classes:
* [[Environment|fun.Core.Environment]]
* [[Entity|fun.Core.Entity]]
* [[Element|fun.Core.Element]]

In every game, there is an environment you play in, and this environment is filled with entities. This entities are specified by elements, so you can add or remove any element for any entity. The elements give them a function in the environment.

With that you have the possiblity to make any kind of game you want.

But that is not all (it would be too easy if it is). There are many other thinks a game should contain, but this thinks decide you! We will build up an framework you can use to make it less costly. But be aware that you always have the posibility to modify it or even build a completly new one. It is all up on you.