> Complexity is anything related to the structure of a software system that makes it hard to understand and modify the system.

Complexity makes it difficult and risky to modify an existing code base.

Also, see:
 * [[simple is not easy]] 
 * [[essential and accidental complexity]]

### Symptoms of complexity

* A seemly simple change requires code modifications in many different places.
* A high ratio of time taken reading & understanding the code versus modifying the code (cognitive load).
* There is something you need to know but there is no way for you to know it.  *Unknown unknowns* are the worst form of complexity as you only find them out *after* something breaks.

### Causes of complexity

Complexity is caused by two things:
1. **dependencies**, i.e. when a piece of code cannot be modified in isolation.
2. **obscurity**, i.e. when an important piece of information is not obvious.  This can be misleading names, inconsistency and missing documentation.

### Complexity is incremental

Complexity is not a single thing that you can fix, **it is the accumulation of dependencies and obscurities**.