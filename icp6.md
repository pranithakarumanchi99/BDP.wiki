Apache Lucene is a free and open-source search engine software library, originally written completely in Java by Doug Cutting. It is supported by the Apache Software Foundation and is released under the Apache Software License.

Solr is an open-source enterprise-search platform, written in Java, from the Apache Lucene project. Its major features include full-text search, hit highlighting, faceted search, real-time indexing, dynamic clustering, database integration, NoSQL features and rich document handling.

Insatance generation ,creation,collection creation,schema editing for films and books using following commands :

solrctl instancedir --generate /tmp/films solrctl instancedir --create films /tmp/films solrctl collection --create films
gedit /tmp/films/conf/schema.xml
commands:
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books%20commands.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books%20edited%20schema.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books-1-exactmatch.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books-2-multiterm%20query.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books-3-range%20query.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books-4-sorting.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books-5-proximity-search.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/books.schema.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films%20commands.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films%20edited%20schema.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films%20schema.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films-1-single_term_query.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films-2-multiterm-query.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films-3-wildcardquery.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films-4-exact-match.PNG)
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp6/documentation/films-5-fuzzy.PNG)