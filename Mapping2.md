Mapping between similar things is a very common activity is my work.

For example:
* mapping from XML to an object
* mapping from JSON to an object
* mapping from a domain class to a [DTO](https://en.wikipedia.org/wiki/Data_transfer_object)
* mapping from an [DbDataReader](https://msdn.microsoft.com/en-us/library/system.data.common.dbdatareader(v=vs.110).aspx) and an obje*ct
* mapping from a object to the parameters of a database query or command

Mapping can be done a number of ways:
* hard coded
* configured in XML
* configured via [attributes](https://msdn.microsoft.com/en-us/library/system.attribute(v=vs.110).aspx)
* by some defined rules (known as 'convention')

h2. Symmetric

Mappings should be work both ways, i.e. from XML to object and object to XML. 
This is not usually the case for database mapping, for example:
* mapping from a n object to a [DbDataReader](https://msdn.microsoft.com/en-us/library/system.data.common.dbdatareader(v=vs.110).aspx)
* mapping from the parameters of a database query or command to an object

h2. TODO why I prefer convention
