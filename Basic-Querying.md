This section uses the solr-examples (loaded with load_solrExamples.sh) and ch 8 (loaded with load_ch8.sh).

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
* “wt=xml” sets the Response Write type to xml.
* “start=0” sets the starting results page to the first page.  This is a zero based field.
* “rows=10” sets the number of documents that are returned per page.

# Querying Basics
## Terms and Phrases
In a Solr query, a term is a a single word, while a phrase consists of multiple terms.  When using phrases Solr will query for the exact phrase, with each term being in the order that it is within the phrase.  Putting double quotes around terms will create a phrase.  For example if you query the solr-examples collection with the terms: car power adapter for ipod, the query would return 4 results.
```
http://localhost:8983/solr/solr-examples/select?q=car+power+adapter+for+ipod&wt=json&indent=true
```  
If you run a query on the phrase “car power adapter for ipod” only 1 result will be returned because only 1 document contained the phrase “car power adapter for ipod”.
```
http://localhost:8983/solr/solr-examples/select?q=%22car+power+adapter+for+ipod%22&wt=json&indent=true
```

## Boolean Operations
|Operation|Description|Example|
|:-------:|:---------:|:-----:|
|AND|Returns a document as long as all terms linked by the AND operator are found.|game AND thrones|
|OR|Returns a document if any of the terms linked by the OR operator are found.  OR is the default operator; so if there is no Boolean operator between terms the OR operator is used. Double pipes "||" can also be used to signify the OR operator.|game thrones|
|NOT|Excludes a document that contains the term after the NOT symbol. "-" and "!" have the same function as NOT.|game NOT thrones|
|+|Requires that a term be in a document|+storm game|
The OR operation is the default query operator in Solr.  Therefore “game OR thrones” is the same as “game thrones”.  If you query each of the above examples from the solr-examples collection, you will get a different result each time.

## Grouping
You can also group boolean operations together with terms and phrases using parentheses.  For example, in the solr-examples collection, the query (game AND thrones) OR (storm AND swords) will return 2 types of documents. The first type of document will contain the both the terms “game” and “thrones”. The second type of document that will returned are those that contain the term “storm” and “swords”.
```
http://localhost:8983/solr/solr-examples/select?q=(game+AND+thrones)+OR+(storm+AND+swords)&wt=json&indent=true
```

## Fuzzy Searching
In similar fashion to regular expressions, you can use “*” within a term to match zero or more characters within a term and “?” within a term to match zero or one characters within a term.  For example in the solr-examples collection, using the query “i*” will return 17 results, while “i?” will return 7 results.
```
http://localhost:8983/solr/solr-examples/select?q=i*&wt=json&indent=true
http://localhost:8983/solr/solr-examples/select?q=i%3F&wt=json&indent=true
```
Fuzzy searching will only work on terms, but not phrases.  For example “Lucene in action” and Lucene i? action will work, but “Lucene i? action” will not work.

## Range Searching
Solr can query numeric as well as string ranges.  The syntax for Range searching is field:[value TO value1].  It is important to note that the “TO” must be capitalized.  Another feature of range searching is the use of inclusive and exclusive querying.  Square brackets are inclusive, while curly brackets are exclusive. Below are a few example queries performed on the solr-example collection using the "q" parameter.
* author:[g TO k] returns 6 results
* author:[g to i] returns 5 results
* author:[g to i} returns 4 results
* price:[7 TO 19.95] returns 8 results
* price:[7 TO 19.95} returns 7 results
* manufacturedate_dt:[2005-01-01T00:00:00Z TO 2006-01-01T00:00:00Z] returns 2 results

## Edit Distance Searching
Solr supports edit distance searching by using Damerau Levenshtein distances.  Edit distance is calculated by the number of insertions, deletions, transpositions, and substitutions made.  To use Edit Distance searching the “~” operator is used. For example, the term HD returns no results, but HD~2 returns 2 results.
```
http://localhost:8983/solr/solr-examples/select?q=HD~2&wt=json&indent=true
```

## Proximity Searching
Proximity searching uses the “~” operator, similar to Edit Distance searching, but is used for the terms in the phrases rather than the characters in a term. For example the phrase “car power adapter” returns 2 results. While “car adapter”~1 returns the same 2 results.  “car”~2 also returns the same 2 results. 
```
http://localhost:8983/solr/solr-examples/select?q=%22car+power+adapter%22&wt=json&indent=true
http://localhost:8983/solr/solr-examples/select?q=%22car+adapter%22~1&wt=json&indent=true
http://localhost:8983/solr/solr-examples/select?q=%22car%22~2&wt=json&indent=true
```

## Boosting
Boost a term or phrase increases the relevancy score of a particular term or phrase in a document. For example, the query cat:(electronics memory connector) returns 12 results. 
```
http://localhost:8983/solr/solr-examples/select?q=cat%3A(electronics+memory+connector)&fl=*%2Cscore&wt=json&indent=true
```
Note the order of the results.  Then use the query cat:(electronics memory^2 connector).  
```
http://localhost:8983/solr/solr-examples/select?q=cat%3A(electronics+memory%5E2+connector)&fl=*%2Cscore&wt=json&indent=true
```
This query will return 12 results still, but the order will different.  The returned order will favor those documents that contain the term memory in the cat field.

## Faceted Search
Faceting allows for a high level breakdown of a search based upon one or more facets in the document.  A facet is an aspect or feature of a document; for example the state a restaurant resides in could be a faceted search.  It is important to note that the documents faceted upon are reliant on the query ran.  If a query only returns 2 documents, the highest count a facet would return is 2 as the facet operates only on the query results.

Field faceting is faceting based upon a field. If a collection has a state field, a query with field faceting would return a list of the states and the number of times that a particular state occurred during the search.

Query faceting can return counts for subqueries, which can be useful for future queries or analytics.  Query faceting allows reduce multiple requests using a filter into a single request using faceting.  Instead of the following 2 queries
```
localhost:8983/solr/restaurants/select?q=*:*&fq=state:(“Texas”)
localhost:8983/solr/restaurants/select?q=*:*&fq=state:(“California”)
```
you could use 
```
localhost:8983/solr/restaurants/select?q=*:*&facet=true&facet.query=state:("Texas")&facet.query=state:("California")
```
getting back the counts for each individual state, rather than the sum of both states.

Range faceting can be achieved by setting a facet.query for every range or by settings the following parameters.

|Parameter|Description|Example|
|:-------:|:---------:|:-----:|
|facet.range|Name of the field on which to perform Range faceting|facet.range=price|
|facet.range.start|Value at which to start the faceting ranges|facet.range.start=0|
|facet.range.end|Value at which to end the facet range|facet.range.end=50|
|facet.range.gap|The size of each range. If the facet.range field is a date, use +1DAY, +2MONTH, +3HOUR|facet.range.gap=5|
The query would be
```
http://localhost:8983/solr/restaurants/select?q=*:*&facet=true&facet.range=price&facet.range.start=0&facet.range.end=50&facet.range.gap=5
```
