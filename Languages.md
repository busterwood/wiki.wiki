## C&#35;

Since .NET 1.0 CTP 2 I have developed software in C#.  Why?  I was working a in Microsoft oriented job developing user interfaces in VB6 so the [[.NET framework]] was the natural way to go.

I embraced generics with .NET 2.0 but didn't fully appreciate the [reification](http://en.wikipedia.org/wiki/Reification_(computer_science)) implementation until I starting using Java again which has implemented generics by [type erasure](http://en.wikipedia.org/wiki/Type_erasure).

I have written more lines of C# than any other language.  My favourite features include:
+ [iterators](https://msdn.microsoft.com/en-us/library/dscyy5s0.aspx), i.e. the `yield` keyword.  This allows you to generate a sequence of data without having to have all the data in memory.  I have used this feature to yield a sequence of tokens when implementing a parser.
+ [extension methods](https://msdn.microsoft.com/en-GB/library/bb383977.aspx) that allow you to write methods that appear to extend a type.  This allows you keep classes small and focused and add layers functionality via extension methods.  Another benifit is you can define extension methods on interfaces, which of course is why they were introduced, for LINQ...
+ [LINQ](https://msdn.microsoft.com/en-us/library/bb397676.aspx) brings higher order functions to the party, although I tend to use the LINQ extension methods rather than the query syntax.

## F&#35;

I love [F#](http://fsharp.org/).  It has opened my eyes to functional programming and the benifits of [persistent data structures](http://en.wikipedia.org/wiki/Persistent_data_structure).

The F# syntax means you can write very compact code which is extremely testable. 

I love:

+ [option types](https://msdn.microsoft.com/en-us/library/dd233245.aspx) which are a natural fit to many situations
+ [match expressions](https://msdn.microsoft.com/en-us/library/dd233242.aspx) which is a bit like a superhero version of a switch statement
+ [asynchronous workflows](https://msdn.microsoft.com/en-us/library/dd233250.aspx) which allow asynchronous code to be written as like sequential code

It seems the C#?team also like F# as they keep introducting features into C# that come from F#. 

## Java

I wrote my first commercial Java code around the same time as I started using C#, but I have got back into it again in the last couple of years. Recently I have developed in Java 1.6, 1.7 and 1.8.  Mostly I just have to forget a lot of nice C# features and embrace the complexity of the "java ecosystem".

## Go

I love [Go](http://golang.org/), I love the [pragmatism](http://golang.org/doc/effective_go.html), I love the tool chain, I love the fast compilation to static binaries, I love the easy of cross compilation, I have a windows build server that very easily cross compiles to Linux x64. 