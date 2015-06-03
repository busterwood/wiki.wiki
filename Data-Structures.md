## Adaptive Radix Tree

An [Adaptive Radix Tree](http://www-db.in.tum.de/~leis/papers/ART.pdf) is a cache friendly tree structure for modern CPUs.  It has `O(k log n)` lookup time, where k is the size of the key.

[Kelly Dunn](https://github.com/kellydunn) has already developed an [implementation for Go](https://github.com/kellydunn/go-art).

## Bloom Filters

[Bloom Filters](http://en.wikipedia.org/wiki/Bloom_filter) are a probabilistic data structure that has some very interesting properties.  Bloom filters are a space efficient way of detecting set membership with some certainty:
+ 100% certainty that an item is not in the set
+ tunable certainty that an item is in a set (90%, 99.9%, 99.999%? you choose)

A [bloom filter](http://en.wikipedia.org/wiki/Bloom_filter) is often used to prevent unnecessary access to slow services, for instance disk access or remote services. [Bloom filters](http://en.wikipedia.org/wiki/Bloom_filter) are also interesting in that it does not directly contain the source items, just the hash codes of the items, so that it can be used to detect sensitive information without needing to have that information in memory.

