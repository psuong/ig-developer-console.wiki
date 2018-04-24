# 4. Global Events #

## What are Global Events? ##

Global Events are functionalities which affect many objects and occur throughout the entirity of 
the game. 

For example, take an alarm system. An alarm can be considered a global event - it can affect enemy AI, 
doors, a time constraint, etc. Instead of introducing the alarm system as a dependency for each object, 
we can decouple the alarm system and subscribe when an alarm activates to other components. This 
introduces a relationship between the alarm and the AI, doors, and a timer system without having a *hard*
dependency.

Each system can define how they're affected in a generic manner and can be subscribed.

## How do they work? ##

The Global Event System uses `Delegates` for method subscription, unsubscription, and invocations. `Delegates` 
in C# work like function pointers found commonly in C/C++. You can read more about Delegates on the MSDN 
[page](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/).

The `GlobalEventHandler` contains a global event table which allows any `void` method with 0 to 4 arguments to 
be subscribed.

<!--TODO: Add an example of subscribing methods-->
```
```