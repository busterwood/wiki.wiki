Software systems are composed in layers, with higher-level [[modules]] calling lower-level [[modules]].  In a well-designed system, different layers use different abstractions.  If modules in adjacent layers use the same abstraction then this is a *smell* that suggests a problem with class decomposition.

### Pass-through methods

A method that calls another method in another layer *without adding extra functionality* is a smell that there is confusion over the division of responsibilities between different classes.  Each class should have a distinct and coherent set of responsibilities.

### Dispatchers

One example where modules with the same interface are okay is the *dispatcher* pattern, where the dispatcher uses the arguments to select the correct implementation to call.