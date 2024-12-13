Layering code, for example using the repository pattern, is considered "best practice" because:

*   It separates concerns, making code easier to maintain, test, and reuse.

But, it can be bad because:

*   Simple changes can require modifying many layers, slowing development. This *increases coupling* (dependencies between parts of the code) and *reduces functional cohesion*.

**Vertical slicing** is an alternative:

*   It organizes code by features, not layers. Each feature is a self-contained "slice" of code.

This is better because:

*   Changes are usually isolated to one slice, making development faster and less risky. This *reduces coupling* between features and *increasess cohesion* (how well the parts within a feature belong together).

Essentially, layering is good for organization, but vertical slicing is often better for agility and faster development by reducing coupling and increasing cohesion.