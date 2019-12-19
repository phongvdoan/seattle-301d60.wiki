# Database normalization
* A process used to organize a database into tables and columns
* A table should be specific to a topic and supporting topics
* By limiting a table to one purpose, chances of duplicate date is reduced
* Minimizes or avoid data modification issues
* Simplifies queries
## Duplicate Data
* Increase Storage and decreases performance
* Becomes more difficult to maintain data changes
## Modification Anomalies
* provide primary key
* to update, update all rows
* deletion causes removal of all information 
## Search and sort data
* Separate data into different tables which each has a single purpose
## Definition
### First Normal Form
* information is stored in a relational table with each column containing atomic values with no repeating columns.
### Second
* first normal form plus all the columns depend on the table primary key
### Third
* second normal form plus all of its columns are not transitively dependent on the primary key.
