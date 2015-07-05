# Relational Databases

[Relational databases](https://en.wikipedia.org/wiki/Relational_database) have been dominant in record storage for many years, with the [NoSQL movement](https://en.wikipedia.org/wiki/NoSQL).

I think the first commercial database I used was [Ingres](https://en.wikipedia.org/wiki/Ingres_(database)) in 1994, quickly followed by [Informix](https://en.wikipedia.org/wiki/IBM_Informix), both of which we ran on [SCO Unix](https://en.wikipedia.org/wiki/SCO_OpenServer).

The key advance of relational databases is the relational model, i.e. the abstraction _away from files into tables and rows_.

### Limitations?

Whats wrong with relational databases, why did NoSQL gain mind share?  I think the database market had become a bit stale as the big database vendors, Oracle, Sybase and Microsoft added featrures and kept prices high.  Some of the assumptions these commercial databases had been built on had also changed:
+ RAM memory is expensive and limited
+ disks are spinning platters of rust
+ one big machine is the way to scale

But things did change, RAM became cheap, networks faster, and SSDs made disk access much faster.

What are the limitations of the relational model?  _There are none!_ Its a great abstraction.  There maybe limits to how the "big" existing SQL databases scale, but the relation model is not limited, just look at [VoltDB](http://voltdb.com/), from [Dr Michael Stonebraker](https://en.wikipedia.org/wiki/Michael_Stonebraker), the same guy that developed Ingres, Postgres, and Streambase.

Some of the [NoSQL databases](https://en.wikipedia.org/wiki/NoSQL) databases were designed for massive scale problems, e.g. Google's [Big Table](https://en.wikipedia.org/wiki/BigTable), but most smaller problems don't need NoSQL, they _just need faster (or cheaper) relational databases_.