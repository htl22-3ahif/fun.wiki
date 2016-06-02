Since there were people who showed interest in contributing to fun, we wanted to offer a crashcourse that explain the concept as it is quite hard to get an idea of how the code really works. The already existing documentation is lacking, so I decided it would be better create a crashcourse that familiarizes people with the code and helps them get into it easier.

### Core

Let us begin with the core. To understand fun you first have to understand the core. After understanding this, you will almost have no problems understanding the rest. Everything is based on these three relatively tiny classes:
- Environment
- Entity
- Element

With this abstract model you could create any type of world. For an instance, lets take yourself and the room you are in. Your room would be the environment. The entities would be you, the computer/phone you are reading this on, maybe your desk and so on. Lets also pretend you own a dog as a pet. This dog has several properties and can also behave in certain ways. These properties and this behaviour are defined in elements, the elements are what gives the entity "dog" his properties and behaviour. Your desk for example could have an element that keeps its position stored as information. 

Another example: Lets pretend you are a student sitting in a classroom. You are an entity. That room would be your environment. There is a teacher who teaches you. That teacher is an entity. His teaching behaviour would be defined as an element the entity "teacher" has. Other entites could be other students. They also behave in certain ways, this is defined in elements. You also got books. These books would be entities. But this books do not behave as they are used as static props, instead they hold information. The information would be defined as an element.

See? You can describe every possibly imaginable situation, every imaginable game environment with this concept, with these three tiny classes.

If you want to know exactly how the core works, please refer to the already existing documentation, where we describe their properties, methods and so on:<br>
[[Environment|https://github.com/htl22-3ahif/fun/blob/master/fun.Core/Environment.cs]], [[Entity|https://github.com/htl22-3ahif/fun/blob/master/fun.Core/Entity.cs]], [[Element|https://github.com/htl22-3ahif/fun/blob/master/fun.Core/Element.cs]]

### Basics

Lets continue with the basic elements we provide for you. They mainly contain basic 3D physics like collsition, gravity, movement etc. This is like the behaviour we define. It should be affected by 