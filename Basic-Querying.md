# Basic Query Parameters
|Field|Description|
|:---:|:---------:|
|q|Main Query field|
|fq|Filter Query, which filters documents to documents that match the filter|
|sort|Sets the sort field and order|
|start|Start page for results|
|rows|Number of returned documents per page|
|fl|List of fields to return|
|df|Default search field for any query terms that do not specify which field to search on|
|wt|The write type.  Defines the return format of the results|
|indent|This boolean parameter will return the results with indents for readability if set to true|
The wt field has can return the following formats: json, xml, python, ruby, php, and csv.  The sort field can be sorted ascending (asc) or descending (desc).

# Anatomy of a Solr Query
```
http://localhost:8983/solr/solr-examples/select?q=iPod&fq=manu:Belkin&sort=price asc&fl=name,price,features,score&df=text&wt=xml&start=0&rows=10
```
* "http://localhost:8983” is the address and port of a Solr node.
* “/solr/solr-examples/select?” uses the Select Request Handler to query solr-examples.
* “q=iPod” is the main query field, which searches for “iPod”.  
* “fq=manu:Belkin” filters for documents that have the “manu” field equal to “Belkin”.  This is similar to a “WHERE” clause in an SQL query.
* “sort=price asc” sorts the results by price; similar to an “ORDER BY” clause in an SQL query.
* “fl=name,price,features,score” specifies the fields to be returned by each document.  In an SQL query this would be similar to “SELECT name, price, features, score FROM …”.
* “df=text” sets the default search field for terms that do not contain a specified search field.  In this example, the term “iPod” searched for in the “text” field.