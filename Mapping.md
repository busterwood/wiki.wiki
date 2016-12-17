Mapping data between two _similar_ structures seems to be a very common activity in the type of software I work on.  Some examples:

* database to object
* DTO to object model
* XML to object
* JSON to object
* CSV to a object
* all the above the other way round

I'm not talking about serialisation, but subtle transformation with variations in _naming_ and/or type conversion, some examples:

* ORDER_ID maps to OrderId (or just Id)
* nullable int maps to int (null is treated as zero)
* integers (or strings) are mapped to enums
* all the above the other way round

While some serialisation libraries try to have some features for transformation it does not seem to be treated as a separate concept. 