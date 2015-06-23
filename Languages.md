## C&#35;

Since .NET 1.0 CTP 2 I have developed software in C#.  Why?  I was working a in Microsoft-oriented job developing user interfaces in VB6 so the [[.NET framework]] was the natural way to go.

I embraced generics with .NET 2.0 but didn't fully appreciate the [reification](http://en.wikipedia.org/wiki/Reification_(computer_science)) implementation until I starting using Java again which has implemented generics by [type erasure](http://en.wikipedia.org/wiki/Type_erasure).

I have written more lines of C# than any other language.  My favourite features include:
+ [iterators](https://msdn.microsoft.com/en-us/library/dscyy5s0.aspx), i.e. the `yield` keyword.  This allows you to generate a sequence of data without having to have all the data in memory.  I have used this feature to yield a sequence of tokens when implementing a parser.
+ [extension methods](https://msdn.microsoft.com/en-GB/library/bb383977.aspx) that allow you to write methods that appear to extend a type.  This allows you keep classes small and focused and add layers functionality via extension methods.  Another benefit is you can define extension methods on interfaces, which of course is why they were introduced, for LINQ...
+ [LINQ](https://msdn.microsoft.com/en-us/library/bb397676.aspx) brings higher order functions to the party, although I tend to use the LINQ extension methods rather than the query syntax.
+ `struct`s are not widely used or appreciated feature.  Want a non-nullable type? Use a `struct`.  Want to return multiple values from a function?  Use a `struct`.

Although its more of a [[.NET framework]] feature, [expression trees](https://msdn.microsoft.com/en-us/library/bb397951.aspx) are interesting for a generating dynamic methods at runtime.  I have used them to generate methods for an Excel-like language.

## F&#35;

I love [F#](http://fsharp.org/).  It has opened my eyes to functional programming and the benefits of [persistent data structures](http://en.wikipedia.org/wiki/Persistent_data_structure).

The F# syntax means you can write very compact code which is extremely testable. 

I love:

+ types are immutable by default, for example [record types](https://msdn.microsoft.com/en-us/library/dd233184.aspx)
+ [Discriminated unions](https://msdn.microsoft.com/en-us/library/dd233226.aspx) which are a natural fit to many situations
+ [match expressions](https://msdn.microsoft.com/en-us/library/dd233242.aspx) which is a bit like a superhero version of a switch statement
+ [asynchronous workflows](https://msdn.microsoft.com/en-us/library/dd233250.aspx) which allow asynchronous code to be written as like sequential code
+ [computation expressions](https://msdn.microsoft.com/en-us/library/dd233182.aspx) are a convenient way of builing [monads](https://en.wikipedia.org/wiki/Monad_(functional_programming)), and used to implement [asynchronous workflows](https://msdn.microsoft.com/en-us/library/dd233250.aspx).
+ a more recent feature that's getting a lot of attention is [type providers](https://msdn.microsoft.com/en-us/library/hh156509.aspx) which allow you to code directly against live data sources, which is best explained by [seeing some examples](http://blogs.msdn.com/b/dsyme/archive/2013/01/30/twelve-type-providers-in-pictures.aspx).

It seems the C# team also like F#, as they keep introducing features into C# that come from F#!

## Java

I wrote my first commercial Java code around the same time as I started using C#, but I have got back into it again in the last couple of years. Recently I have developed in Java 1.6, 1.7 and 1.8.  Mostly I just have to forget a lot of nice C# features and embrace the complexity of the "Java ecosystem".

## Go

I love [Go](http://golang.org/), I love the [pragmatism](http://golang.org/doc/effective_go.html), I love the tool chain, I love the fast compilation to static binaries, I love the easy of cross compilation, I have a windows build server that very easily cross compiles to Linux x64. 

For those that don't know yet, I think [Go](http://golang.org/) is going to be big.  It's been around since 2007 and is the technology of choice for many Silicon Valley start-ups. 

So what makes [Go](http://golang.org/) special?
+ simple yet familiar C-like language
+ module system allowing good design
+ object-oriented features without the complexity of allowing method overrides
+ [implicitly implemented interfaces](http://golang.org/doc/effective_go.html#interfaces) are a great idea, maybe my favourite [Go](http://golang.org/) feature :simile:
+ garbage collector built in, with concurrent design as of August 2015
+ lightweight threads and safe concurrency with [go routines and channels](http://golang.org/doc/effective_go.html#concurrency)
+ great designed feature rich [standard library](http://golang.org/pkg/)
+ fast compiler that produces static binaries, no runtime environment or JIT needed
+ simple cross compilation, my windows PC can easily build for Linux, Solaris, OS X, BSD, x86, x64, ARM, with Android and iOS being added
+ build in tools for testing, test coverage, benchmarking and profiling

Why use [Go](http://golang.org/)? Why use anything else?
+ C and C++ are slow to compile and you have to do manual memory management
+ Java requires the JVM to be installed and the JIT suffers from slow startup
+ C# requires the .NET framework and the JIT also has slow startup, although this is improving
+ Python requires the runtime, lots of [Go](http://golang.org/) developers have moved from Python for this reason