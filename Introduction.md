# Why another SQL schema?
Many database schema designs are not [normalized](http://en.wikipedia.org/wiki/Database_normalization) to best facilitate general-purpose querying and to minimize redesign when extending the database structure.

Creating a highly [normalized](http://en.wikipedia.org/wiki/Database_normalization) schema is not a simple task since complicated views and procedures must be created to make the database usable.

# Why [CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) free?
Databases that use the [Create, Read, Update and Delete](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete) pattern for records often loose correct information and any history of the change. When a field needs to be update, a new record is inserted instead.

# Why [Stored Procedures](http://en.wikipedia.org/wiki/Stored_procedure) for inserts?
A screamingly simple insert may:
* Have already been done
* Need to check for duplicates
* Span many tables

To save many programming steps while accessing the database, this schema is designed to act like all data already exists. So instead of doing an INSERT, a Get procedure will return the ID field of the data to be found/inserted.  Inside the procedure, if the data does not actually exist yet, then it is inserted before the ID field for the record is returned.  The procedure for inserting or retrieving data IDs is the same.