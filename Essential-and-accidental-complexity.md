Fred Brooks that argued that complexity is a major issue in software development.  [Out of the tar pit](http://curtclifton.net/papers/MoseleyMarks06a.pdf) by Moseley and Marks agree complexity is the major issue, but disagree with his assertion that most of the complexity in contemporary systems is essential.

## Essential Complexity

Complexity arising from the problem itself as seen by the user. If the user needs to understand it, or care about it, it's essential. It's the minimum required complexity in the ideal world (with limitless performance). This is what the users are concerned with. The key point is that this is the complexity of the problem before we even try to solve it.

## Accidental Complexity

Complexity introduced by the chosen solution or implementation approach, and not related to the underlying problem. Things like threading, loop counters, and data structures fall under this category (if they're not mentioned by the user). If we didn't need them, in an ideal world, we should classify them as accidental.

## Conclusion

It is our job to focus our efforts into solving essential complexity while minimizing the accidental complexity.  