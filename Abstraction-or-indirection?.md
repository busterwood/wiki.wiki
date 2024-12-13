Abstraction is a useful but hard thing to do.

Good abstractions are things like the Unix file handle and methods, or SQL in databases.  Good abstractions hide a lot of complexity and detail behind a seeming simple interface.

**Indirection** is what I see a lot of in code bases, and often indirection disguised as abstraction.  Indirection does not hide any (or much) complexity and indirection often makes things harder to understand for the benefit of what?  Following conventions?  Making it easier to write mocked unit tests?

## Prefer integration tests

If a code base has indirection to allow for [[unit testing|testing]], then it is likely you don't understand what a [[module|Modules]] is and you are [[unit testing implmentation details|testing]].  

For example, often websites read and write data to a database, unit testing adds little value, but integration testing, testing the web site from the request to the database and back, is a very good test:
* integration tests check that parts work together to achieve a business goal or feature
* integration tests do not need to change when code is refactored, i.e. the test is *independent from the implementation*

