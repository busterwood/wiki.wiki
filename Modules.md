Parnas published a paper in 1971 call [On the criteria to be used in decomposing systems into modules David L Parnas](https://www.win.tue.nl/~wstomv/edu/2ip30/.../criteria_for_modularization.pdf).

Modules are code units with a *public interface* separate from a *private implementation*. 
For example, in .NET:
 * a *class* is a module
 * a *static class* is a modules
 * an *interface* with separate implementation is also a module
 * an *assembly* is a module  

### Interface

The public part of a module is called its interface. The interface includes:
 * method signatures
 * the parameters and return values of the methods

A good interface *makes the common cases simple*.  Choose default parameters wisely, and don't require compositions of multiple abstractions to get a simple job done, e.g. Java IO buffering.

### Abstraction

An abstraction is a simplified view of an entity which omits *unimportant* details.  A good abstraction hides detail, often hiding *implementation* detail.  

## Deep modules

A good module hides a depth of complexity behind a simple interface.  

### Unix example
A good example is the IO methods of UNIX:
 * open
 * read
 * write
 * lseek
 * close

Those 5 methods hide all the complexity of reading and writing to hard drives, removable drives, tapes, directory structures and other hardware.

### Shallow modules

Shallow modules are those with little implementation relative to the size of the interface, i.e. they are not hiding much.