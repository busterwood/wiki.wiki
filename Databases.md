# Relational Databases

[Relational databases](https://en.wikipedia.org/wiki/Relational_database) have been dominant in record storage for many years, with the [NoSQL movement](https://en.wikipedia.org/wiki/NoSQL).

I think the first commercial database I used was [Ingres](https://en.wikipedia.org/wiki/Ingres_(database)) in 1994, quickly followed by [Informix](https://en.wikipedia.org/wiki/IBM_Informix), both of which we ran on [SCO Unix](https://en.wikipedia.org/wiki/SCO_OpenServer).

The key advance of relational databases is the relational model, i.e. the abstraction _away from files into tables and rows_.

### Limitations?

Whats wrong with relational databases, why did NoSQL gain mind share?  I think the database market had become a bit stale as the big database vendors, Oracle, Sybase and Microsoft.

What are the limitations of the relational model?  _There are none!_

Some of the [NoSQL databases](https://en.wikipedia.org/wiki/NoSQL) databases were designed for massive scale problems, e.g. Google's [Big Table](https://en.wikipedia.org/wiki/BigTable), but most smaller problems don't need NoSQL, they _just need faster (or cheaper) relational databases_.