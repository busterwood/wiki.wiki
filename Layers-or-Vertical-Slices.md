Layering code, for example using the repository pattern, is considered "best practice" because:

*   It separates concerns, making code easier to maintain, test, and reuse.  It often involves organizing files into folders based on these layers (e.g., `data/`, `services/`, `controllers/`).

But, it can be bad because:

*   Simple changes can require modifying many layers, slowing development. This *increases coupling* (dependencies between parts of the code) and *reduces functional cohesion*.

**Vertical slicing** is an alternative:

*   It organizes code by features, not layers. Each feature is a self-contained "slice" of code, often with its own folder containing all necessary files (e.g., `users/`, `products/`, `orders/`).

This is better because:

*   Changes are usually isolated to one slice, making development faster and less risky. This *reduces coupling* between features and *increasess cohesion* (how well the parts within a feature belong together).

Essentially, layering is familiar, but vertical slicing is often better for agility and faster development by reducing coupling and increasing cohesion, and by providing a clearer folder structure based on features.