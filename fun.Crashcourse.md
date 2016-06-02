Since there were people, who were interested in contributing to fun, but its quite hard to find out how the code exactly works. We also have no good documentation to be honest, so I decided to just create this crashcourse to make you more familiar with the code so that you can go into it easier.

Let us begin with our core. To understand fun you first have to understand our core. After understanding it, you will almost have no problems in going further. Everything is based on this tiny 3 classes:
- Environment
- Entity
- Element

The only purpose of them is just to be able to classify every world you could imagine. As an instance, lets take you and your room you sit in. This would be the environment. The entities are you, your computer/phone you are reading this on, maybe also you desk and so on and lets say you got a dog as your pet. This dog would behave in a certain way. This way is defined in an element. But elements can also represent informations. Your desk could have an element that contains the information of its position.

Another example: Lets pretend you are a student sitting in an classroom. That room would be your environment. There is a teacher (an entity) who teaches you. This teach behaviour would be defined in an element. Other entites would be all the other students, that would also behave in a way, thats defined in an element or the desks and chairs you use. You also got books, but this books dont behave, instead they provide informations, so you would also use elements to define this informations.

You got what I mean? You can describe every kind of situation, every kind of game with this concept. With this tiny 3 classes.