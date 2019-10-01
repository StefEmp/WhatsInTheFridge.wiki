## What is an interface?

An interface is a set of definitions for a group of functions that can be implemented by a class or struct. Interfaces allow you to use many different functions and behaviours from various sources within a class.
The reason interfaces are useful in C# is due to the fact C# does not allow multiple inheritance of classes.

You can define an interface by using the following syntax:

> interface IEquatable<T>

>{

>    bool Equals(T obj);

>}
