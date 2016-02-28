# Why another SQL schema?
Many database schema designs are not [normalized](http://en.wikipedia.org/wiki/Database_normalization) to best facilitate general-purpose querying and to minimize redesign when extending the database structure.

Creating a highly [normalized](http://en.wikipedia.org/wiki/Database_normalization) schema is not a simple task since complicated views and procedures must be created to make the database usable.

# Why [CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) free?
Schemata that implement the [Create, Read, Update and Delete](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) pattern for record access and management often loose correct information or any history of past changes. With a NoCRUD implementation, changes can be made by adding new records instead of editing/over-writing previous information.

# Why [Stored Procedures](http://en.wikipedia.org/wiki/Stored_procedure) for inserts?
An extremely simple insert may need to:
* Check for a previously assigned unique id
* Check for duplicates
* Retrieve and use data from more than one other table

To save client application programming steps while accessing the database, this schema is designed to act like all data already exists. So instead of doing an INSERT, a Get procedure will return the ID field of the data to be found/inserted.  Inside the procedure, if the data does not actually exist yet, then it is inserted before the ID field for the record is returned.  The procedure for inserting or retrieving data IDs is the same.

# Why use [Views](<http://en.wikipedia.org/wiki/View_(SQL)>)
The hardest thing to do in highly normalized databases is remembering how and correctly using all of a schema's complicated table relationships and business rules.  A [view](<http://en.wikipedia.org/wiki/View_(SQL)>) is an object that looks like a normal table to standard queries. [Views](<http://en.wikipedia.org/wiki/View_(SQL)>) also give the accessing programs a relatively static interface to the database, allowing more freedom to make significant schema changes without triggering changes in client applications.