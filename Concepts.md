# Database Servers

**The goal**

* Provide schema create statements, views and procedures for all major Database Servers.
* Provide sample access code in all major programming languages.

During the Alpha stage the focus will be on [PostgreSQL](http://www.postgresql.org) and [Mono C#](http://www.mono-project.com).

Other database servers that will be supported in the future include [NuoDB](http://www.nuodb.com), [DB2](http://www.ibm.com/software/data/db2) and [MySQL](http://www.mysql.com).  Future language support includes [Go](http://golang.org), C++, Python, and [PHP](http://php.net). Donations will gladly be accepted to move the time-table up on any of these, or to add to the list :smile:.

The [SQLFairy](http://sqlfairy.sourceforge.net) project will provide the translations from the XML schema specification to the target SQL Server.

Views and especially procedures will require some custom work.  The idea is to keep the custom work to a minimum.  [DBFit](http://dbfit.github.io/dbfit) Unit Testing will be used to help ensure the server specific views and procedures work across all supported database servers.

# People and legal entities

**People**

* Change their names over time
* Are born and have birthdays
* Do eventually die

1. These change events happen at specific times and places.
1. Just having a first, middle and last name fields may not be good enough.  In the case that every person does have a unique id, then updating those fields looses history.
1. Names are actually complicated.  A standard way to store and compose them is needed that does not complicate searches.
1. If a table needs a field to link to an actual person, then it is possible that that same field also needs the ability to link to legal entity.

**To solve these issues**
* People and legal entities are combined into a single table.
* Actual names are stored in another table to facilitate searches.
* That table is transaction based. Meaning that the individual person or entities ID is not unique in the table.
* Every change to an individual person or entity is recorded as a new transaction in the Individual table.

# Lists

**Individuals**

* Get put on lists
* Get taken off of specific lists
* Need to be removed from all lists, even new ones they are included in after global removal

1. These events happen over time
1. Individuals may need to stay on lists as inactive members
1. Global removal from all lists should not effect individual list membership or active status.  For example, for an individual on several lists, some as inactive members, when this individual is made inactive for all lists and then is later activated again, those previous membership states need to be preserved.

**To solve these issues**

* A transaction style subscribe and un-subscribe table
* Subscription to a NULL list name, un-subscribes the individual from all lists
* Only the latest subscription transaction is considered for each list

# E-mails, URLs, Address etc.
E-mails, URLs, Address and other Individual attributes.

1. These values change over time.
1. Individuals may have none or many of any particular type.
1. Individuals may share these attributes with each other.

These and other individual attributes are stored in their own tables and linked to individuals using a transaction based linking table.  There is not limit to the number of attributes any individual can have.  Each attribute change is recorded and saved in history.
