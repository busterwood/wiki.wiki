Git is a fast distributed version control system originally developed by Linus Torvalds for the Linux Kernel.

### What version am I building

Sometimes you want to know at build time the version of the source code you are building, e.g. so you can add the version to the executable.  Git describe is your friend here, it reports the last tag of the current branch with optional commits since the tag, e.g.
```
git describe
v0.3.6-3-gd010c1e
```
Which says `3` commits after `v0.3.6`, with SHA1 `gd010c1e`