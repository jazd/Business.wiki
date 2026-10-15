Simple Examples

# Language
## Words

Words in the I18NWord VIEW default to en-US code 1033.

Get a single word.

```sql
SELECT value
FROM I18NWord
WHERE id = 80000
;
```

| value |
|-------|
| Cat   |

Set session culture to fr-FR code 1036.
```sql
DELETE FROM inject_culture;
INSERT INTO inject_culture values (1036)
;
```

Run the exact query above again.

```sql
SELECT value
FROM I18NWord
WHERE id = 80000
;
```

| value |
|-------|
| Chat  |

Back to en-US default.

```sql
DELETE FROM inject_culture
;
```

## Words Plural

All the plural values for Cat in en-US(1033), fr-FR(1036) and pl-PL(1045).

```sql
SELECT culture, zero, singular, two, few, many
FROM WordPlurals
WHERE word = 80000
ORDER BY culture
;
```

| culture | zero  | singular |  two  |  few  | many  |
|---------|-------|----------|-------|-------|-------|
|    1033 | Cats  | Cat      | Cats  | Cats  | Cats  |
|    1036 | Chat  | Chat     | Chats | Chats | Chats |
|    1045 | Kotów | Kot      | Koty  | Koty  | Kotów |


# Individuals
## People

People View

```sql
SELECT fullname, goesBy, birthday, in_days, death
FROM People
WHERE individual IN (3, 14, 16)
;
```

|          fullname           | goesby |  birthday  | in_days |        death        |
|-----------------------------|--------|------------|---------|---------------------|
| Stephen Arthur Jazdzewski   | Steve  | 2014-11-22 |      64 |                     |
| Candace Lauren Fish         | Candy  | 2015-8-27  |     342 | 2008-10-23 00:00:00 |
| Franklin Patrick Herbert Jr | Frank  | 2014-10-8  |      19 | 1986-02-11 00:00:00 |


Actual Individual table records.

```sql
SELECT id, name, suffix, goesBy,
 DATE(birth) AS birth, DATE(nameChange) AS nameChange,
 DATE(death) AS death
FROM Individual
WHERE id IN (3, 14, 16)
ORDER BY id, nameChange
;
```

 id | name | suffix | goesby |    birth   | namechange |  death     
----|------|--------|--------|------------|------------|------------
  3 |    1 |        |     22 | 1963-11-22 |            | 
 14 |   11 |        |        | 1942-08-27 | 1953-01-01 | 
 14 |   11 |        |     28 | 1942-08-27 | 1961-01-01 | 
 14 |   12 |        |     28 | 1942-08-27 | 1978-01-01 | 
 14 |   13 |        |     28 | 1942-08-27 | 1985-01-01 | 
 14 |   14 |        |     28 | 1942-08-27 |            | 2008-10-23
 16 |   16 |    140 |     30 | 1920-10-08 |            | 1986-02-11

Id 3, Active entry, single record name change and death fields are NULL.

Id 14, Inactive entry, all records have non-NULL name change and death
fields. Notice that all the name changes, have been preserved.

When Id 14's name changed in 1953, the current entry name change field was
updated from NULL to '1953-01-01' and a new entry record was inserted with the
new name (12) and the initial name change and death fields set to NULL.

## Entities
### Entity View

```sql
SELECT individual, entity, name, goesBy, DATE(formed) AS formed, aged
FROM Entities
WHERE individual IN (10,1002)
ORDER BY individual
;
```
| individual | entity |                 name                  | goesby |   formed   |          aged           |
|------------|--------|---------------------------------------|--------|------------|-------------------------|
|         10 |      1 | International Business Machines, Inc. | IBM    | 1911-06-16 | 110 years 9 mons 4 days |
|       1002 |      5 | Oracle Corporation                    | Oracle | 1977-06-16 | 44 years 9 mons 4 days  |


Actual Individual table records.

```sql
SELECT Individual.id,
 DATE(birth) AS birth,
 DATE(nameChange) AS nameChange,
 GoesBy.value AS goesBy,
 Entity.name
FROM Individual
JOIN Entity ON Entity.id = Individual.entity
LEFT JOIN Given AS GoesBy ON GoesBy.id = Individual.goesBy
WHERE Individual.id IN (10,1002)
ORDER BY Individual.id, nameChange
;
```
|  id  |   birth    | namechange | goesby |                  name                  |
|------|------------|------------|--------|----------------------------------------|
|   10 | 1911-06-16 |            | IBM    | International Business Machines, Inc.  |
| 1002 | 1977-06-16 | 1979-01-01 |        | Software Development Labs Incorporated |
| 1002 | 1977-06-16 | 1983-01-01 |        | Relational Software, Inc               |
| 1002 | 1977-06-16 | 1995-01-01 |        | Oracle Systems Corporation             |
| 1002 | 1977-06-16 |            | Oracle | Oracle Corporation                     |


Tables used in People and Entities VIEWs ![People VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/individual.png)


### Entity Name Change

To change Individual 10's name to 'International Business Machines Corporation'

Mark the current entry for Id 10 as changed.
```sql
UPDATE Individual SET namechange = DATE(NOW())
WHERE id = 10 AND namechange IS NULL AND death IS NULL
;
```
Insert a new entry for Id 10.
``` sql
INSERT INTO Individual (id, entity, goesBy, birth)
SELECT 10,
 GetEntityName('International Business Machines Corporation'),
 Individual.goesBy,
 Individual.birth
FROM Individual WHERE id = 10 AND namechange = DATE(NOW()) LIMIT 1
;
```

The Entities VIEW shows the latest namem for Individual 10.

``` sql
SELECT name, goesBy FROM Entities WHERE individual = 10
;
```

 name                                        | goesby 
---------------------------------------------|--------
 International Business Machines Corporation | IBM

Actual Individual table records.
```sql
SELECT id, name, suffix, goesBy,
 DATE(birth) AS birth, DATE(nameChange) AS nameChange,
 DATE(death) AS death
FROM Individual
WHERE id = 10
ORDER BY nameChange
;
```

 id | name | suffix | goesby |   birth    | namechange | death 
----|------|--------|--------|------------|------------|-------
 10 |      |        | 100000 | 1911-06-16 | 2019-11-17 | 
 10 |      |        | 100000 | 1911-06-16 |            | 

# E-mail

Email addresses are split into their component parts using a stored
procedure. The email address `Steve+NoCRUD@ADb.Net` is actually stored in
the three Email table fields username, plus, host.

``` sql
SELECT username, plus, host FROM Email WHERE id = 2
;
```

 username |  plus  |  host   
----------|--------|---------
 Steve    | NoCRUD | ADb.Net

The VIEW EmailAddress combines the fields into a usable email address.

``` sql
SELECT email, value FROM EmailAddress WHERE email IN (1,2)
;
```

| email |         value         |
|-------|-----------------------|
|     1 | Steve+NoCRUD@Jazd.com |
|     2 | Steve+NoCRUD@ADb.Net  |

Assign an default email to a specific individual

``` sql
SELECT SetIndividualEmail (10,
 GetEmail('Support@IBM.com'),
 NULL
) FROM DUAL;
```

The new Email table entry

``` sql
SELECT id, username, plus, host
FROM Email
WHERE Email.id = GetEmail('Support@IBM.com')
;
```

   id    | username | plus |  host   
---------|----------|------|---------
 2000011 | Support  |      | IBM.com

The new record associating this email with Individual.id 10 as the default
type NULL

``` sql
SELECT individual, type, email, stop
FROM IndividualEmail
WHERE individual = 10
 AND type IS NULL
;
```

| individual | type |  email  | stop |
|------------|------|---------|------|
|         10 |      | 2000011 |      |

All IBM.com email addresses and the associated individuals

``` sql
SELECT IndividualEmail.individual, EmailAddress.value
FROM IndividualEmail
JOIN Email ON Email.id = IndividualEmail.email
JOIN EmailAddress ON EmailAddress.email = Email.id
WHERE UPPER(Email.host) = UPPER('IBM.com')
 AND IndividualEmail.stop IS NULL
;
```

| individual |      value      |
|------------|-----------------|
|         10 | Support@IBM.com |


Tables used for Individual emails ![Individual Email Tables](https://github.com/jazd/Business/blob/master/diagrams/individual_email.png)

# Path

## URL

URL Path table record for the Web page www.IBM.com

| id | protocol | secure |    host     | value | get |
|----|----------|--------|-------------|-------|-----|
| 10 | http     |      0 | www.IBM.com |       |     |

Path 10 record as a URL
```sql
SELECT value FROM URL WHERE path = 10
;
```
|        value        |
|---------------------|
| http://www.IBM.com/ |


Display a link to Individual 10 on a NoCRUD HTML page

IndividualPath record

| individual | type | path | track  | stop |
|------------|------|------|--------|------|
|         10 |   10 |   10 | NoCRUD |      |


```sql
SELECT individual, path, value AS anchor
FROM IndividualURL
WHERE individual = 10
;
```

| individual | path |           anchor           |
|------------|------|----------------------------|
|         10 |   10 | http://www.IBM.com/?NoCRUD |


## File

Files are stored using host, path and actual file name. These values are used differently depending on the context they are needed.
For example, as a relative path and file used in a application.

Insert a file that will located using relative path 'assets/text'

```sql
SELECT GetFile('localhost', 'assets/text', 'myFile.txt') FROM DUAL
;
```

Use this file path in an application query

```sql
SELECT '/var/app/' || file AS filePath
FROM Path
JOIN File ON File.path = Path.id
WHERE Path.get = 'myFile.txt'
;
```

|            filepath             |
|---------------------------------|
| /var/app/assets/text/myFile.txt |


Tables used for IndividualURL and URL VIEWs ![Individual Path Tables](https://github.com/jazd/Business/blob/master/diagrams/individual_path.png)

# Addresses

Addresses are made up of several tables.

Tables used for Addresses VIEW ![Addresses VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/addresses.png)

## Country


| id | name  | code | idd | ndd |
|----|-------|------|-----|-----|
|  1 | 50000 | USA  | 011 | 1   |

Code is the Long ISO Country code.

The International Dialing Prefix (idd) National Direct Dialing (ndd) fields are used for composing the numbers actually to dial when calling a phone number in another country.


## Postal

| id  | country | code  | state | stateabbreviation | county | city  |
|-----|---------|-------|-------|-------------------|--------|-------|
| 110 |       1 | 10504 | 60018 |             60017 |  61054 | 61056 |
| 111 |       1 | 20500 | 61055 |             60027 |  61055 | 60026 |

De-normalized view of the Postal records

```sql
SELECT Postal.id AS postal,
 State.value AS stateFullName,
 City.value AS city,
 StateAbbreviation.value AS state,
 Postal.code AS zipCode,
 Country.code AS countryCode
FROM Postal
JOIN Word AS State ON State.id = Postal.state
 AND State.culture = 1033
JOIN Word AS StateAbbreviation ON StateAbbreviation.id = Postal.stateabbreviation
JOIN Word AS City ON City.id = Postal.city
 AND City.culture = 1033
JOIN Country ON Country.id = Postal.country
WHERE Postal.id IN (110,111)
;
```

| postal |    statefullname     |    city    | state | zipcode | countrycode |
|--------|----------------------|------------|-------|---------|-------------|
|    111 | District of Columbia | Washington | DC    | 20500   | USA         |
|    110 | New York             | Armonk     | NY    | 10504   | USA         |


## Address

An address record consists of an address line, postal id and a postal plus 4.  Technically for addresses in the USA, only a postal and plus4 is needed for any street address.

```sql
SELECT id, line1, postal, postalPlus FROM Address WHERE id in (1,2)
;
```

| id |            line1            | postal | postalplus |
|----|-----------------------------|--------|------------|
|  1 | 1 New Orchard Road          |    110 | 1716       |
|  2 | 1600 Pennsylvania Avenue NW |    111 | 0005       |

Using the Addresses VIEW

```sql
SELECT address, line1, city, state, zipcode, countryCode
FROM Addresses WHERE address IN (1,2)
;
```

| address |            line1            |    city    | state |  zipcode   | countrycode |
|---------|-----------------------------|------------|-------|------------|-------------|
|       1 | 1 New Orchard Road          | Armonk     | NY    | 10504-1716 | USA         |
|       2 | 1600 Pennsylvania Avenue NW | Washington | DC    | 20500-0005 | USA         |


# Phones

Phone numbers are stored without any formatting.  Adding back the formatting is left up to the actual application or VIEW.

Phone table records.  Note that dashes have been stripped out of number field.

| id | country | area | number  |
|----|---------|------|---------|
|  1 |       1 | 914  | 4991900 |
|  2 |       1 | 202  | 4561111 |

The Phones VIEW puts all the formatting back in.  This includes the idd and ndd fields from the Country table for the international version of the phone number.

```sql
SELECT phone, local, international
FROM Phones
WHERE phone IN (1,2)
;
```

| phone |    local     |   international    |
|-------|--------------|--------------------|
|     1 | 914-499-1900 | 011-1-914-499-1900 |
|     2 | 202-456-1111 | 011-1-202-456-1111 |


Tables used for Phones VIEW ![Phones VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/phones.png)

# List

Tables used for List VIEW  ![List VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/lists.png)

List tables are complicated due to the ListIndividual.id field being a foreign key for the ListIndividualName table's listIndividual field.  They are further complicated by the ListIndividual table id field not being unique.

The ListIndividual table is a series of entry and removal records for and named list in the ListIndividualName table.

Subscribe an Individual to 4 lists by email address
```sql
SELECT ListSubscribeEmail('Clothing','Hats','Zippy@ADb.Net') FROM DUAL;
SELECT ListSubscribeEmail('Clothing','Socks','Zippy@ADb.Net') FROM DUAL;
SELECT ListSubscribeEmail('Job','Clown','Zippy@ADb.Net') FROM DUAL;
SELECT ListSubscribeEmail('Job','Santa','Zippy@ADb.Net') FROM DUAL;
```

Show lists this individual is now subscribed to

```sql
SELECT id, listNameValue AS listName, listSetValue AS listSet, send
FROM List
WHERE individual = GetIndividualEmail('Zippy@ADb.Net')
;
```

|   id    | listname | listset | send |
|---------|----------|---------|------|
| 2000001 | Clothing | Hats    | to|
| 2000002 | Clothing | Socks   | to|
| 2000003 | Job      | Clown   | to|
| 2000004 | Job      | Santa   | to|

Unsubscribe from a list.

```sql
SELECT ListUnSubscribe('Job', 'Clown',  GetIndividualEmail('Zippy@ADb.Net')) FROM DUAL
;
```

|   id    | listname | listset | send |
|---------|----------|---------|------|
| 2000001 | Clothing | Hats    | to|
| 2000002 | Clothing | Socks   | to|
| 2000004 | Job      | Santa   | to|

Unsubscribe from all lists by inserting the individual with id (List id) field set to null.

```sql
INSERT INTO ListIndividual (individual) VALUES (GetIndividualEmail('Zippy@ADb.Net'))
;
```

No longer on any list.

| id | listname | listset | send |
|----|----------|---------|------|


Re-subscribe to a list

```sql
SELECT ListSubscribeEmail('Job','Clown','Zippy@ADb.Net') FROM DUAL
;
```

Still not on any list. An individual can still maintain their subscriptions, even if they no longer show up in the List view due to the un-subscribe from all flag is set.

| id | listname | listset | send |
|----|----------|---------|------|


Set the unList field for the unsubscribe all lists entry.

```sql
UPDATE ListIndividual SET unList = DATE(NOW())
WHERE id IS NULL
 AND individual = GetIndividualEmail('Zippy@ADb.Net')
;
```

Back on all lists, even the list subscribed to when unsubscribed from all lists.

|   id    | listname | listset | send |
|---------|----------|---------|------|
| 2000001 | Clothing | Hats    | to|
| 2000002 | Clothing | Socks   | to|
| 2000004 | Job      | Santa   | to|
| 2000003 | Job      | Clown   | to|


Actual ListIndividual Table records

|   id    |           unlist           | individual |
|---------|----------------------------|------------|
| 2000001 |                            |    4000006 |
| 2000002 |                            |    4000006 |
| 2000003 | 2019-11-17 16:45:54.822776 |    4000006 |
| 2000004 |                            |    4000006 |
|         | 2019-11-17 00:00:00        |    4000006 |
| 2000003 |                            |    4000006 |


# Period

Time Periods can be made up of one or more entries in the Period tables Month, MonthDay, DayOfWeek, and TimeOfDay tables.

Each of these tables share an id sequence.  If the Month table has a record with id 5, then none of the other Period tables can have an entry for id 5.  This allows a simplified Period table where the span field can point to a record in any of the Period tables.

What time period is it right now?

```sql
SELECT TimePeriod.period, periodName
FROM TimePeriod
JOIN Periods ON Periods.period = TimePeriod.period
WHERE TimePeriod.open = true
;
```

| period |   periodname   |
|--------|----------------|
|     23 | Holiday Dinner |

Complicated Holidays

Period 9, Labor Day, first Monday in September

```sql
SELECT period, periodName, span, dayofweekstart, dayofmonth, month FROM PeriodSpans WHERE period = 9
;
```

| period | periodname   | span | dayofweekstart | dayofmonth | month |
|--------|--------------|------|----------------|------------|-------|
|      9 | Labor Day    |    9 |                |            |     9 |
|      9 | Labor Day    |   20 |              1 |          1 |       |

Period 4, Memorial Day, last Monday of May

```sql
SELECT period, periodName, span, dayofweekstart, dayofmonth, month FROM PeriodSpans WHERE period = 4
;
```

| period |  periodname  | span | dayofweekstart | dayofmonth | month |
|--------|--------------|------|----------------|------------|-------|
|      4 | Memorial Day |    5 |                |            |     5 |
|      4 | Memorial Day |   16 |              1 |         -1 |       |

Tables used for Periods and TimePeriod VIEWs ![List VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/events.png)

# Parts

Parts can be individual things or assemblies of multiple parts.

Each Part can be part of a hierarchy.  For example, the top of the hierarchy can be the kind of part,
all the way down to a part version with a serial number.

In this example, we have a Demo Printed Circuit Board called Alarm Demo version 1.0.0.  It has several discrete components.

Let's start by creating the discrete components.

```sql
SELECT GetPart('Module');
SELECT GetPartWithParent('Arduino Nano', 'v3.x', 'Module', 'Micro Controller');

SELECT GetPart('Capacitor');
SELECT GetPartWithParent('470pF', '50v', 'Capacitor', 'Ceramic Disc');
SELECT GetPartWithParent('1uF', '50v', 'Capacitor', 'Ceramic Disc');
SELECT GetPartWithParent('22uF', '450v', 'Capacitor', 'Electrolytic');

SELECT GetPart('Schottky Diode');
SELECT GetPartWithParent('SR250', '15', 'Schottky Diode', 'DO');

SELECT GetPart('MOSFET');
SELECT GetPartWithParent('IRF540NPBF', '220', 'MOSFET', 'TO');
SELECT GetPartWithParent('2N7000', '92', 'MOSFET', 'TO');

SELECT GetPart('Resistor');
SELECT GetPartWithParent('33k', '1/4w', 'Resistor', 'Axial Lead');
SELECT GetPartWithParent('1k', '1/4w', 'Resistor', 'Axial Lead');

```

After executing the above, the database Part table will have these entries
```sql
SELECT part, parent, name, version
FROM Parts
ORDER BY parent nulls first, part
;
```
| part  | parent |      name      | version           |
|-------|--------|----------------|-------------------|
| 10000 |        | Module         |                   |
| 10003 |        | Capacitor      |                   |
| 10009 |        | Schottky Diode |                   |
| 10012 |        | MOSFET         |                   |
| 10016 |        | Resistor       |                   |
| 10001 |  10000 | Module         | Micro Controller  |
| 10002 |  10001 | Arduino Nano   | v3.x              |
| 10004 |  10003 | Capacitor      | Ceramic Disc      |
| 10007 |  10003 | Capacitor      | Electrolytic      |
| 10005 |  10004 | 470pF          | 50v               |
| 10006 |  10004 | 1uF            | 50v               |
| 10008 |  10007 | 22uF           | 450v              |
| 10010 |  10009 | Schottky Diode | DO                |
| 10011 |  10010 | SR250          | 15                |
| 10013 |  10012 | MOSFET         | TO                |
| 10014 |  10013 | IRF540NPBF     | 220               |
| 10015 |  10013 | 2N7000         | 92                |
| 10017 |  10016 | Resistor       | Axial Lead        |
| 10018 |  10017 | 33k            | 1/4w              |
| 10019 |  10017 | 1k             | 1/4w              |

Another way to list the parts
```sql
SELECT parent.name AS part,
 parts.name,
 parent.version || parts.version AS type
FROM Parts, Parts AS Parent
WHERE Parent.part = Parts.parent
 AND Parent.version != ''
ORDER BY Parent.name
;
```
| part            |     name     |          type          |
|-----------------|--------------|------------------------|
| Capacitor       | 1uF          | Ceramic Disc 50v |
| Capacitor       | 470pF        | Ceramic Disc 50v |
| Capacitor       | 22uF         | Electrolytic 450v |
| Module          | Arduino Nano | Micro Controller v3.x |
| MOSFET          | 2N7000       | TO 92 |
| MOSFET          | IRF540NPBF   | TO 220 |
| Resistor        | 33k          | Axial Lead 1/4w |
| Resistor        | 1k           | Axial Lead 1/4w |
|  Schottky Diode | SR250        | DO 15 |

Create an Assembly and add the parts to it
```sql
-- Assembly
SELECT GetPart('PCB');
SELECT GetPartWithParentVersion('Alarm', GetVersionName('Demo', '1', '0', '0'), 'PBC', GetVersionName('Demo'));
-- Parts
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('IRF540NPBF', GetVersionName('220')), 'Q1', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('2N7000', GetVersionName('92')), 'Q2', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('33k', GetVersionName('1/4w')), 'R9', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('1k', GetVersionName('1/4w')), 'R4', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('1k', GetVersionName('1/4w')), 'R7', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('470pF', GetVersionName('50v')), 'C1', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('22uF', GetVersionName('450v')), 'C2', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('1uF', GetVersionName('50v')), 'C3', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('1uF', GetVersionName('50v')), 'C5', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('1uF', GetVersionName('50v')), 'C6', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('SR250', GetVersionName('15')), 'D2', NULL);
SELECT PutAssemblyPart(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), GetPart('Arduino Nano', GetVersionName('v3.x')), 'A1', NULL);

```

**`AssemblyParts`** lists rows with `AssemblyPart.stop IS NULL`.
`PutAssemblyPart` does not insert a second identical active row. On the same designator,
a different part or quantity sets `stop` on the prior active row and inserts a new row.
`RemoveAssemblyPart(assembly, part, designator)` sets `stop` on matching active rows
(`RemoveAssemblyPart(assembly)` for all active lines of that assembly).
`Assemblies` lists assemblies that appear in `AssemblyPart` for any `stop` value.

Show the Assembly
```sql
SELECT parentname, name, version, versionname
FROM Assemblies
;
```
| parentname | name  | version | versionname |
|------------|-------|---------|-------------|
| PBC        | Alarm |   10013 | Demo 1.0.0|

Show the parts for that Assembly
```sql
SELECT assemblyname, assemblyversionname, designator, partname, versionname
FROM AssemblyParts
ORDER BY designator
;
```
| assemblyname | assemblyversionname | designator |   partname   | versionname |
|--------------|---------------------|------------|--------------|-------------|
| Alarm        | Demo 1.0.0          | A1         | Arduino Nano | v3.x |
| Alarm        | Demo 1.0.0          | C1         | 470pF        | 50v |
| Alarm        | Demo 1.0.0          | C2         | 22uF         | 450v |
| Alarm        | Demo 1.0.0          | C3         | 1uF          | 50v |
| Alarm        | Demo 1.0.0          | C5         | 1uF          | 50v |
| Alarm        | Demo 1.0.0          | C6         | 1uF          | 50v |
| Alarm        | Demo 1.0.0          | D2         | SR250        | 15 |
| Alarm        | Demo 1.0.0          | Q1         | IRF540NPBF   | 220 |
| Alarm        | Demo 1.0.0          | Q2         | 2N7000       | 92 |
| Alarm        | Demo 1.0.0          | R4         | 1k           | 1/4w |
| Alarm        | Demo 1.0.0          | R7         | 1k           | 1/4w |
| Alarm        | Demo 1.0.0          | R9         | 33k          | 1/4w |

Each assembled PCB, of a specific version can be inserted into the database for tracking.

First assembled Alarm Demo 1.0.0 serial number 10001.
```sql
SELECT GetPartbySerial(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), '10001')
;
```
```sql
SELECT name, version, serial FROM Parts WHERE part = GetPartbySerial(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), '10001')
;
```
| name  | version    | serial |
|-------|------------|--------|
| Alarm | Demo 1.0.0 | 10001|



Tables used for Parts VIEW ![List VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/assemblies.png)

# Accounting


## Book Entries
This follows the [Wikipedia Example](https://en.wikipedia.org/wiki/Debits_and_credits#Further_examples) of debits and credits.

`Book(<Book Name>, <Amount>)`

```sql
SELECT Book('Rent',      100)   FROM DUAL;  -- A business pays rent with cash
SELECT Book('Sale',      50)    FROM DUAL;  -- A business receives cash for a sale
SELECT Book('Equipment', 5200)  FROM DUAL;  -- A business buys equipment with cash
SELECT Book('Loan',      11000) FROM DUAL;  -- A business borrows cash with loan
SELECT Book('Salary',    5000)  FROM DUAL;  -- A business pays salaries with cash
```

Booked business is automatically entered into the proper Journals.

### Generated Journal Entries

The result matches the table from [Wikipedia Debits and Credits Further examples](https://en.wikipedia.org/wiki/Debits_and_credits#Further_examples) exactly.

```sql
SELECT entry, account, type,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM JournalReport
WHERE ledger = 1 -- General Ledger
ORDER BY created, entry, rightSide
;
```

| entry |  account  |   type    | debit | credit|
|-------|-----------|-----------|-------|-------|
|     1 | Rent      | Expense   |   100 |       |
|     1 | Cash      | Asset     |       |    100|
|     2 | Cash      | Asset     |    50 |       |
|     2 | Sales     | Income    |       |     50|
|     3 | Equipment | Asset     |  5200 |       |
|     3 | Cash      | Asset     |       |   5200|
|     4 | Cash      | Asset     | 11000 |       |
|     4 | Loan      | Liability |       |  11000|
|     5 | Salary    | Expense   |  5000 |       |
|     5 | Cash      | Asset     |       |   5000|
|       | Total     |           | 21350 |  21350|

### Ledger Balances

The Ledger T Accounts are also automatically updated.

```sql
SELECT ledgerName AS ledger,
 accountName AS account,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM LedgerReport
ORDER BY ledger,
 sequence
;
```

| ledger  |  account  | debit | credit|
|---------|-----------|-------|-------|
| General | Asset     | 16250 |  10300|
| General | Liability |       |  11000|
| General | Income    |       |     50|
| General | Expenses  |  5100 |       |
| General | Total     | 21350 |  21350|

## More Complex Book Entries
Effects more than two accounts.

```sql
SELECT Book('Sale Jane Doe', 1000) FROM DUAL; -- Jane Doe makes a commission sale
SELECT Book('Sale John Doe', 1000) FROM DUAL; -- John Doe makes a commission sale
```

### Generated Journal Entries

```sql
SELECT entry, account, type,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM JournalReport
ORDER BY created, entry, rightSide
;
```

| entry |       account       |   type    | debit | credit |
|-------|---------------------|-----------|-------|--------|
|     1 | Rent                | Expense   |   100 |        |
|     1 | Cash                | Asset     |       |    100 |
|     2 | Cash                | Asset     |    50 |        |
|     2 | Sales               | Income    |       |     50 |
|     3 | Equipment           | Asset     |  5200 |        |
|     3 | Cash                | Asset     |       |   5200 |
|     4 | Cash                | Asset     | 11000 |        |
|     4 | Loan                | Liability |       |  11000 |
|     5 | Salary              | Expense   |  5000 |        |
|     5 | Cash                | Asset     |       |   5000 |
|     6 | Cash                | Asset     |  1000 |        |
|     6 | Commissions Payable | Liability |       |    200 |
|     6 | Sales               | Income    |       |    800 |
|     7 | Cash                | Asset     |  1000 |        |
|     7 | Commissions Payable | Liability |       |    150 |
|     7 | Sales               | Income    |       |    850 |
|       | Total               |           | 23350 |  23350 |



### Ledger Balances

```sql
SELECT ledgerName AS ledger,
 accountName AS account,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM LedgerReport
ORDER BY ledger,
 sequence
;
```

| ledger  |  account  | debit | credit |
|---------|-----------|-------|--------|
| General | Asset     | 18250 |  10300 |
| General | Liability |       |  11350 |
| General | Income    |       |   1700 |
| General | Expenses  |  5100 |        |
| General | Total     | 23350 |  23350 |

## Other seeded books

The General Ledger seed also includes these books. They are separate from the Wikipedia totals above.

```sql
SELECT Book('Capital', 100) FROM DUAL;   -- Cash invested by the owner; credit Equity
SELECT Book('Card Sale', 50) FROM DUAL;  -- Card sale deposited to Checking; credit Sales
SELECT Book('Hosting', 25) FROM DUAL;    -- Hosting expense paid from Cash
```

`Post('Capital', ...)` names the Equity account. Equity is Capital in es-MX. The Capital book is a separate BookName.

## Using I18N feature for Accounting VIEWs

The above accounting VIEW results using different cultures.

These examples where created using PostgreSQL.

### es-MX
```sql
SELECT ClientCulture();
DELETE FROM inject_culture;
INSERT INTO inject_culture values (2058)
;
```


```sql
SELECT entry, account, type,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM JournalReport
ORDER BY created, entry, rightSide
;
```
| entry |      account       |        type         | debit | credit |
|-------|--------------------|---------------------|-------|--------|
|     1 | Alquiler           | las expensas        |   100 |        |
|     1 | Dinero en efectivo | la posesión capital |       |    100 |
|     2 | Dinero en efectivo | la posesión capital |    50 |        |
|     2 | Ventas             | Ingresos            |       |     50 |
|     3 | Equipo             | la posesión capital |  5200 |        |
|     3 | Dinero en efectivo | la posesión capital |       |   5200 |
|     4 | Dinero en efectivo | la posesión capital | 11000 |        |
|     4 | el empréstito      | la obligación       |       |  11000 |
|     5 | Salario            | las expensas        |  5000 |        |
|     5 | Dinero en efectivo | la posesión capital |       |   5000 |
|     6 | Dinero en efectivo | la posesión capital |  1000 |        |
|     6 | Comisiones a pagar | la obligación       |       |    200 |
|     6 | Ventas             | Ingresos            |       |    800 |
|     7 | Dinero en efectivo | la posesión capital |  1000 |        |
|     7 | Comisiones a pagar | la obligación       |       |    150 |
|     7 | Ventas             | Ingresos            |       |    850 |
|       | Total              |                     | 23350 |  23350 |


```sql
SELECT ledgerName AS ledger,
 accountName AS account,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM LedgerReport
ORDER BY ledger,
 sequence
;
```
| ledger  |       account       | debit | credit |
|---------|---------------------|-------|--------|
| General | la posesión capital | 18250 |  10300 |
| General | la obligación       |       |  11350 |
| General | Ingreso             |       |   1700 |
| General | las expensas        |  5100 |        |
| General | Total               | 23350 |  23350 |

### fr-FR
```sql
SELECT ClientCulture();
DELETE FROM inject_culture;
INSERT INTO inject_culture values (1036)
;
```


```sql
SELECT entry, account, type,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM JournalReport
ORDER BY created, entry, rightSide
;
```
| entry |       account       |    type    | debit | credit |
|-------|---------------------|------------|-------|--------|
|     1 | Louer               | Dépenses   |   100 |        |
|     1 | encaisser           | le capital |       |    100 |
|     2 | encaisser           | le capital |    50 |        |
|     2 | Ventes              | Revenu     |       |     50 |
|     3 | Équipement          | le capital |  5200 |        |
|     3 | encaisser           | le capital |       |   5200 |
|     4 | encaisser           | le capital | 11000 |        |
|     4 | la dette            | les dettes |       |  11000 |
|     5 | le salaire          | Dépenses   |  5000 |        |
|     5 | encaisser           | le capital |       |   5000 |
|     6 | encaisser           | le capital |  1000 |        |
|     6 | Commissions à payer | les dettes |       |    200 |
|     6 | Ventes              | Revenu     |       |    800 |
|     7 | encaisser           | le capital |  1000 |        |
|     7 | Commissions à payer | les dettes |       |    150 |
|     7 | Ventes              | Revenu     |       |    850 |
|       | Total               |            | 23350 |  23350 |


```sql
SELECT ledgerName AS ledger,
 accountName AS account,
 CAST(debit AS NUMERIC(19,0)),
 CAST(credit AS NUMERIC(19,0))
FROM LedgerReport
ORDER BY ledger,
 sequence
;
```
| ledger  |  account   | debit | credit |
|---------|------------|-------|--------|
| Général | le capital | 18250 |  10300 |
| Général | les dettes |       |  11350 |
| Général | Revenu     |       |   1700 |
| Général | Dépenses   |  5100 |        |
| Général | Total      | 23350 |  23350 |


## Post to General Journal

This follows the example in [Grokipedia - Ledger Posting and Balancing](https://grokipedia.com/page/Double-entry_bookkeeping#ledger-posting-and-balancing).


`Post(<Debit Account>, <Amount>, <Credit Account>, <Date>)`

```sql
SELECT Post('Cash',     10000, 'Capital', '01/01/2024') FROM DUAL;  -- Initial investment
SELECT Post('Equipment', 2000, 'Cash',    '01/05/2024') FROM DUAL;  -- Equipment purchase
SELECT Post('Cash',       500, 'Sales',   '01/10/2024') FROM DUAL;  -- Sales Receipt
```

Report the results of these General Journal postings as Cash account ledger (running balance format)

```sql
WITH cash_lines AS (
 SELECT
  to_char(Entry.created, 'Mon FMDD') AS date,
  Sentence.value AS details,
  CASE WHEN Entry.credit = false THEN Entry.amount::NUMERIC(19,0) ELSE NULL END AS debit,
  CASE WHEN Entry.credit = true THEN Entry.amount::NUMERIC(19,0) ELSE NULL END AS credit,
  ROW_NUMBER() OVER (ORDER BY Entry.created, Entry.entry) AS sequence
 FROM JournalEntry AS Entry
 JOIN JournalEntry AS Contra ON
      Contra.journal = Entry.journal
  AND Contra.entry = Entry.entry
  AND Contra.credit != Entry.credit
  AND Contra.id != Entry.id
 JOIN AccountName ON AccountName.account = Contra.account
 JOIN Sentence ON Sentence.id = AccountName.name
  AND Sentence.culture = 1033
 WHERE Entry.journal = 1
  AND Entry.account = 100 -- Cash
),
running AS (
 SELECT
  date,
  details,
  debit,
  credit,
  sequence,
  SUM(COALESCE(debit, 0) - COALESCE(credit, 0))
   OVER (ORDER BY sequence ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS balance
 FROM cash_lines
),
detail_rows AS (
 SELECT
  date,
  details,
  debit,
  credit,
  balance::NUMERIC(19,0) AS balance,
  sequence,
  1 AS sort_group
 FROM running
),
totals AS (
 SELECT
  NULL::text AS date,
  'Total' AS details,
  SUM(debit)::NUMERIC(19,0) AS debit,
  SUM(credit)::NUMERIC(19,0) AS credit,
  NULL::NUMERIC(19,0)  AS balance,
  NULL::bigint AS sequence,
  2 AS sort_group
 FROM detail_rows
)
SELECT
 date,
 details,
 debit,
 credit,
 balance
FROM (
 SELECT * FROM detail_rows
 UNION ALL
 SELECT * FROM totals
) AS report
ORDER BY sort_group, sequence;
```
|  date  |  details  | debit | credit | balance |
|--------|-----------|-------|--------|---------|
| Jan 1  | Equity    | 10000 |        |   10000 |
| Jan 5  | Equipment |       |   2000 |    8000 |
| Jan 10 | Sales     |   500 |        |    8500 |
|        | Total     | 10500 |   2000 |         |


The result matches the **Cash account ledger** shown in [Grokipedia - Ledger Posting and Balancing](https://grokipedia.com/page/Double-entry_bookkeeping#ledger-posting-and-balancing) exactly.


## Accounting Table Diagram

Tables used for Accounting ![List VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/accounting.png)

# Inventory Movement

## Simple example
* Put a stuffed Bunny into a shopping cart.
* Turn that cart into an order.
* Ship the order to the customer.

### Create Wish list
```sql
-- Create bill of type wish list
SELECT CreateBill(
 GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'),
 'Wish' -- Wish list type bill
 )
FROM DUAL
;
```

#### Add Bunny to wish list
```sql
-- Add 1 Stuffed Animal Bunny to Wish list
SELECT AddCargo(
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Wish'), -- Wish List
 GetPart('Bunny'), -- Item
 1 -- Quantity
) FROM DUAL
;
```

Line items in Wish list
```sql
SELECT typeName AS type, consigneeName AS consignee, count, line, item, outstanding
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Wish')
;
```
| type |     consignee     | count | line | item  | outstanding |
|------|-------------------|-------|------|-------|-------------|
| Wish | Toys for Tots     |     1 |  100 | Bunny |           1 |


### Create Cart
```sql
-- Create Cart as immediate child of Wish list
SELECT CreateBill(
 GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'),
 'Cart', -- Cart type bill
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
  GetIndividualEntity('Toys for Tots'), 'Wish') -- Wish List as parent
) FROM DUAL
;
```

#### Add Bunny (all cargo) to Cart
```sql
-- Move all wish list line items (cargo) to Cart
SELECT MoveCargoToChild(
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Wish'), -- Wish List
 NULL, -- All cargo items
 NULL
) FROM DUAL
;
```


#### View Cart Contents

Line items in Wish list
```sql
SELECT typeName AS type, consigneeName AS consignee, count, line, item, outstanding
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Wish')
;
```
| type |     consignee     | count | line | item  | outstanding |
|------|-------------------|-------|------|-------|-------------|
| Wish | Toys for Tots     |     1 |  100 | Bunny |           0 |

Notice that outstanding is 0

Line items in Cart
```sql
SELECT typeName AS type, consigneeName AS consignee, count, line, item, outstanding
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Cart')
;
```
| type |     consignee     | count | line | item  | outstanding |
|------|-------------------|-------|------|-------|-------------|
| Cart | Toys for Tots     |     1 |  101 | Bunny |           1 |

### Create Quote

#### Create a price schedule

Default schedule for purchaser
```sql
-- Setup Default price schedule for Toys for Tots.
SELECT GetIndividualJobSchedule(GetIndividualEntity('Toys for Tots'),
 GetJob('Default'), GetSchedule('Default'))
;
```

Add prices to schedule
```sql
INSERT INTO Schedule (schedule, fromCount, toCount, rate)
VALUES
 (GetSchedule('Default'), 0, 99, 100),
 (GetSchedule('Default'), 100, NULL, 80)
;
INSERT INTO AssemblyIndividualJobPrice (assembly, individualJob, price)
VALUES (GetPart('Bunny'),
 GetIndividualJobSchedule(GetIndividualEntity('Toys for Tots'),
 GetJob('Default'), GetSchedule('Default')), 14.99)
;
```

#### Display price expanded line items for Cart

```sql
-- Display current line item unit price and line total
SELECT typeName AS type, consigneeName AS consignee, count, line, item,
 currentUnitPrice, outstanding, (currentUnitPrice * outstanding) as lineTotal
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Cart')
;
```
| type |     consignee     | count | line | item  | currentunitprice | outstanding | linetotal |
|------|-------------------|-------|------|-------|------------------|-------------|-----------|
| Cart | Toys for Tots     |     1 |  101 | Bunny |            14.99 |           1 |     14.99 |


#### Child Quote from Cart

```sql
-- Create Quote as immediate child of Cart
SELECT CreateBill(
 GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'),
 'Quote', -- Quote type bill
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Cart') -- Cart as parent
) FROM DUAL
;
```

#### Add Bunny (all cargo) to Quote
Fix quote prices by fixing IndividualJob in new cargo records


```sql
-- Move all cart line items (cargo) to Quote
SELECT MoveCargoToChild(
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Cart'), -- Cart as parent
 NULL, -- All cargo items
 NULL,
 GetIndividualJobSchedule(GetIndividualEntity('Toys for Tots'),
 GetJob('Default'), GetSchedule('Default'))
) FROM DUAL
;
```

Line items in Quote
```sql
SELECT typeName AS type,
 consigneeName AS consignee,
 count,
 line,
 item,
 currentUnitPrice,
 unitprice,
 totalprice,
 outstanding
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Quote')
;
```
| type  |     consignee     | count | line | item  | currentunitprice | unitprice | totalprice | outstanding |
|-------|-------------------|-------|------|-------|------------------|-----------|------------|-------------|
| Quote | Toys for Tots     |     1 |  102 | Bunny |            14.99 |     14.99 |      14.99 |           1 |



Increase the current default price of the Bunny for 'Toys for Tots'
```sql
-- Stop current default IndividualJob price on Bunny
UPDATE IndividualJob SET stop = NOW() WHERE individual = GetIndividualEntity('Toys for Tots')
;
-- Get new IndividualJob
SELECT GetIndividualJobSchedule(GetIndividualEntity('Toys for Tots'),
 GetJob('Default'),
 GetSchedule('Default'))
;
-- Insert new price
INSERT INTO AssemblyIndividualJobPrice (assembly, individualJob, price)
VALUES (GetPart('Bunny'),
 GetIndividualJobSchedule(GetIndividualEntity('Toys for Tots'),
 GetJob('Default'), GetSchedule('Default')), 23.44)
;
```

Line items in Quote again, showing new current price and quoted price
```sql
SELECT typeName AS type,
 consigneeName AS consignee,
 count,
 line,
 item,
 currentUnitPrice,
 unitprice,
 totalprice,
 outstanding
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Quote')
;
```
| type  |     consignee     | count | line | item  | currentunitprice | unitprice | totalprice | outstanding |
|-------|-------------------|-------|------|-------|------------------|-----------|------------|-------------|
| Quote | Toys for Tots     |     1 |  102 | Bunny |            23.44 |     14.99 |      14.99 |           1 |

### Create Order

#### Child Order from Quote

```sql
-- Create Order as immediate child of Quote
SELECT CreateBill(
 GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'),
 'Order', -- Order type bill
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Quote') -- Quote as parent
) FROM DUAL
;
```

#### Add Bunny (all cargo) to Order

```sql
-- Move all cart line items (cargo) to Order
SELECT MoveCargoToChild(
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
  GetIndividualEntity('Toys for Tots'), 'Quote'), -- Quote as parent
 NULL,   -- All cargo items
 NULL,   -- Default Job
 NULL,   -- Default Schedual
 'AR Sale' -- Accounting Book to used
) FROM DUAL
;
```

#### Display price expanded line items from Order
These current price and line total come from journal entries

```sql
-- Display current line item unit price and line total
SELECT typeName AS type, consigneeName AS consignee, count, line, item,
 currentUnitPrice,
 unitprice, outstanding,
 (currentUnitPrice * outstanding) as lineTotal
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Order')
;
```
| type  |     consignee     | count | line | item  | currentunitprice | unitprice | outstanding | linetotal |
|-------|-------------------|-------|------|-------|------------------|-----------|-------------|-----------|
| Order | Toys for Tots     |     1 |  103 | Bunny |            23.44 |     14.99 |           1 |     23.44 |

### Create Invoice

```sql
-- Create Invoice as immediate child of Order
SELECT CreateBill(
 GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'),
 'Invoice', -- Invoice type bill
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Order') -- Order as parent
) FROM DUAL
;
```

#### Add Bunny (all cargo) to Invoice

```sql
-- Move all cart line items (cargo) to Invoice
SELECT MoveCargoToChild(
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
  GetIndividualEntity('Toys for Tots'), 'Order'), -- Order as parent
 NULL,   -- All cargo items
 NULL,   -- Default Job
 NULL    -- Default Schedual
) FROM DUAL
;
```

#### Display price expanded line items for Invoice
```sql
-- Display current line item unit price and line total
SELECT typeName AS type, consigneeName AS consignee, count, line, item,
 unitprice, outstanding,
 (currentUnitPrice * outstanding) as lineTotal
FROM LineItems
WHERE bill = GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'), 'Invoice')
;
```
|  type   |     consignee     | count | line | item  | unitprice | outstanding | linetotal |
|---------|-------------------|-------|------|-------|-----------|-------------|-----------|
| Invoice | Toys for Tots     |     1 |  104 | Bunny |     14.99 |           1 |     23.44 |


### Create Payment
Payment receipt

```sql
-- Create Receipt as immediate child of Invoice
SELECT CreateBill(
 GetIndividualEntity('Bunnies-R-Us'),
 GetIndividualEntity('Toys for Tots'),
 'Receipt', -- Invoice type bill
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
  GetIndividualEntity('Toys for Tots'), 'Invoice') -- Invoice as parent
) FROM DUAL
;
```

#### Add Bunny (all cargo) to Receipt
Toys for Tots has and account with Bunnies-R-Us, so purchase on credit (Accounts Receivable).
```sql
-- Move all cart line items (cargo) to Receipt
SELECT MoveCargoToChild(
 GetOutstandingBill(GetIndividualEntity('Bunnies-R-Us'),
  GetIndividualEntity('Toys for Tots'), 'Invoice'), -- Invoice as parent
 NULL,   -- All cargo items
 NULL,   -- Default Job
 NULL,   -- Default Schedual
 'AR Payment' -- Accounting Book to used
) FROM DUAL
;
```

### Show Accounts for this transaction
```sql
SELECT entry, account, type, debit, credit
FROM JournalReport
ORDER BY created, entry, rightSide
;
```
| entry |  account   |  type  | debit | credit |
|-------|------------|--------|-------|--------|
|     1 | Receivable | Asset  | 14.99 |        |
|     1 | Sales      | Income |       |  14.99 |
|     2 | Cash       | Asset  | 14.99 |        |
|     2 | Receivable | Asset  |       |  14.99 |
|       | Total      |        | 29.98 |  29.98 |


### Ship Order

### Received Order

Mark clean

### Flow

Inventory Bin -> Shipper (received)  -> Carrier (loaded), (delivered)

## More complicated example
* Put a few stuffed animals into a shopping cart.
* Turn most of the cart into an order.
* Ship the order to the customer in multiple shipments.
* Customer returns one of the items.
* A replacement item is shipped to the customer.
* The customer is credited for the returned and not billed for the replacement

## Inventory Table Diagram

Tables used for Inventory ![List VIEW Tables](https://github.com/jazd/Business/blob/master/diagrams/inventory.png)

# Application Release

A use of Application Release is to record a version and build of firmware that is written (embedded) into a serial numbered physical device.

In the above [Parts](#parts) section, a physical device was defined and an assembled, tested and serial numbered
unit was inserted into the database. Demo Alarm board version 1.0.0, serial number `10001`.
```sql
SELECT GetPartbySerial(GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')), '10001')
;
```
If every Demo Alarm board version 1.0.0 of any serial number gets embedded software called 'Alarm Embeded' version 0.0.3 build 42.

```sql
SELECT GetAssemblyApplicationRelease(
 GetPart('Alarm', GetVersionName('Demo', '1', '0', '0')),
 GetApplicationRelease(
  GetApplication('Alarm Embedded'),
  GetRelease(GetVersion('0','0','3'), '42')))
;
```
```sql
SELECT assemblyName,
 assemblyVersion,
 applicationName,
 applicationVersionName,
 buildName
FROM AssemblyApplicationReleases
;
```

| assemblyname | assemblyversion | applicationname | applicationversionname | buildname |
|--------------|-----------------|-----------------|------------------------|-----------|
| Alarm        | Demo 1.0.0      | Alarm Embedded  | 0.0.3                  | 42        |


# Web Sessions

One join is used on every public host: a browser
token becomes a SessionToken (site via SiteApplicationRelease), then Session,
optional Credential, Individual, and email. Procedures write; views read.
Do not add a per-site session or email-keyed tenant table.

List names are Words (`varchar(25)`). A site name is a sentence stored by `GetSite`. Token types `session`, `mail`, and `trial` are culture-null words. DNS hosts
belong on **Path.host** (up to 96 characters), not in a Word. Optional Path.port
is set only when it is not 80 (insecure) or 443 (secure).

Worked SQL: `Sample/SQL/Session/Client.sql`.

## One product on one host

Once per public site, before traffic:

1. Site name: short label (usually the apex without `www.`). `GetSite` stores
   that sentence and find-or-inserts `Site`.
2. `GetApplication('Example')` and `GetApplicationRelease(application, NULL)`
   until you seed a real Release.
3. Find-or-insert **SiteApplicationRelease** (site, application release). That
   integer is the site application release (`SAR`) passed to every `SetSession`.
4. List name Word for the product (`Example`). List sets such as `Pro`,
   `Terms`, and a product set (`Watch`, …) are created by `GetWord` on first
   subscribe.

Several products on one DNS apex each get their own Site and/or Application,
SAR, and list name. Do not reuse another product's SAR. Cookie names are
application-owned; Business stores only the token string.

## Every request

1. Read the cookie (or create an unguessable 32–128 character token and
   Set-Cookie).
2. Resolve client IP.
3. Optional: `GetURL` / `GetPath` for the referring or request URL (include
   `inPort` when it is not the default).
4. `SetSession(token, SAR, agentString, credential, referring, ip, location [, start] [, type])`.
   First hit: credential NULL, type `'session'` or NULL. Returns `session.id`.
5. Call `SetSession` on each relevant request so `touched` moves.

Anonymous browsers do not appear in `IndividualSessions` (no credential). They
still have Session, SessionToken, and `Sessions` rows.

```sql
SELECT SetSession(
 'BKrB9cYbZYcP1xKbKBOeXsAxDmoybyHn',  -- token
 1,                                    -- SiteApplicationRelease
 NULL,                                 -- agent string id
 NULL,                                 -- credential
 NULL,                                 -- referring Path
 '107.77.97.52',                       -- client IP
 NULL,                                 -- location
 NULL,                                 -- start
 'session'                             -- token type
);
```

Token types (culture-null words, stored by `GetIdentifier`): **session** (18, browser cookie; NULL type on old rows means
this), **mail** (19, mailed restore link; leave timeout NULL), **trial** (20,
time-limited; set `SessionToken.timeout` once to seconds from `created`).
`SetSession` does not rewrite an existing token's type. Unique is
`(token, SiteApplicationRelease)`. Do not reuse the same token string on two
sites (`ClaimSession` looks up token without SAR).

```sql
SELECT individual, email, tokenType, site, siteName, credential
FROM IndividualSessions
WHERE token = 'BKrB9cYbZYcP1xKbKBOeXsAxDmoybyHn'
 AND site = 1
LIMIT 1
;
```

`AnonymousSession(...)` is the older User-Agent parser path **without** a
token. Prefer token plus `SetSession` for new sites. Use `AnonymousSession` when
post-processing NCSA Combined logs or logging a hit before a cookie exists.

## Work before email

Hosts, webhooks, and drafts hang on **SessionPath** until the visitor types an
email. Do not `CreateIndividual()` on the first anonymous page view.

```sql
SELECT SetSessionPath(1, 'Home', 10);
SELECT session, type, path, host, url
FROM SessionPaths
WHERE session = 1
;
SELECT session, value FROM SessionURL WHERE session = 1
;
```

`StopSessionPath(session, type, path)` sets `stop` on that unstopped row only.
Free caps are application logic: count unstopped rows; `Stop` extras instead of
DELETE.

## Claim by email

```sql
SELECT ClaimSession(1, 'helmet@example.com');
-- or
SELECT ClaimSession('BKrB9cYbZYcP1xKbKBOeXsAxDmoybyHn', 'helmet@example.com');
```

`ClaimSession` finds or creates the individual and an unrevoked credential,
calls `SetSession` on each token of that session (`IndividualSessionCreated`),
and copies each unstopped SessionPath to IndividualPath (SessionPath rows stay).
A second claim of the same email and session is a no-op. Then the **site**
subscribes:

```sql
SELECT ListSubscribeEmail('Example', 'Watch', 'helmet@example.com');
SELECT ListSubscribeEmail('Example', 'Terms', 'helmet@example.com');
SELECT ListSubscribeEmail('Example', 'Pro', 'helmet@example.com');  -- paid
SELECT ListUnSubscribe('Example', 'Pro', 1);                        -- cancel paid
```

Current members: view `List` (`unlist` IS NULL). History including stopped
membership: **`SiteMembership`**. Paid vs free is list set `Pro` (or your set
name), not a second subscriptions table.

A username/password credential is still valid (`Password` + `Credential` +
`SetSession` with that credential id). Email claim is the usual public-site
path.

Mail restore: mint a **new** token on the same SAR with type `'mail'` and the
credential already set. On click, either adopt that token as the cookie, or
`ClaimSession(existingBrowserToken, email)` so this anonymous session gains the
credential. `/t/{token}` routes are application routes; Business only stores
the token string.

## Paths the person owns

```sql
SELECT SetIndividualPath(1, 'Home', 10);
SELECT StopIndividualPath(1, 'Home', 10);

SELECT individual, type, path, host, url
FROM IndividualPaths
WHERE individual = 1
;
SELECT * FROM IndividualPathHistory WHERE individual = 1
;
```

Type `'Home'` is Word 10. Product types (`Watch`, …) are created by `GetWord`
on first `Set*Path`.

A secret for a URL uses **PathPassword**: insert `Password`, then
`SetPathPassword(path, password)`. Rotate with `RevokePathPassword` and a new
Password row. More than one unrevoked secret per path is allowed (overlap
during rotation).

## Reports

Filter in the `WHERE` (site name, list name). Do not bake a product into a new
view.

| View | What |
|------|------|
| **IndividualSessions** | Individual, session, token, tokenType, site, siteName, email, credential. Omits anonymous hits. |
| **Sessions** | Hit log, including anonymous SessionCredential |
| **SiteMembership** | individual, email, listNameValue, listSetValue, unlist, created |
| **IndividualPaths** / **IndividualPathHistory** | Person-owned URLs |
| **SessionPaths** / **SessionPathHistory** / **SessionURL** | Anonymous session URLs |
| **List** | Current list members only |

```sql
SELECT session, token, os, agent, credential, username
FROM Sessions
ORDER BY token, credential NULLS FIRST, touched
;
```
| session | token                            |  os   | agent  | credential | username |
|---------|----------------------------------|-------|--------|------------|----------|
|       1 | BKrB9cYbZYcP1xKbKBOeXsAxDmoybyHn | Linux | Chrome |            | |
|       1 | BKrB9cYbZYcP1xKbKBOeXsAxDmoybyHn | Linux | Chrome |          1 | helmet |

```sql
SELECT individual, individualName, session, token, tokenType, site, siteName, username
FROM IndividualSessions
WHERE individual = 1
ORDER BY touched
;
```

```sql
SELECT GetURL(1, 'example.com', NULL, NULL);           -- https://example.com/
SELECT GetURL(1, 'example.com', 'foo', NULL, 8443);    -- https://example.com:8443/foo
```

Tables used to record Web sessions  ![Web Sessions Tables](https://github.com/jazd/Business/blob/master/diagrams/web_session.png)

# DAG
[Directed Acyclic Graph](https://en.wikipedia.org/wiki/Directed_acyclic_graph)

The implementation is based heavily on [A Model to Represent Directed Acyclic Graphs (DAG) on SQL Databases](https://www.codeproject.com/Articles/22824/A-Model-to-Represent-Directed-Acyclic-Graphs-DAG-o)

## How to Use the Edge Table

### Company Structure

Will duplicate [figure 5](https://www.codeproject.com/Articles/22824/A-Model-to-Represent-Directed-Acyclic-Graphs-DAG-o#Figure5) from a Kemal Erdogan codeproject article.

```sql
SELECT AddEdgeName('HelpDesk', 'Admins');
SELECT AddEdgeName('Ali', 'Admins');
SELECT AddEdgeName('Ali', 'Users');
SELECT AddEdgeName('Burcu', 'Users');
SELECT AddEdgeName('Can', 'Users');
SELECT AddEdgeName('Managers', 'Users');
SELECT AddEdgeName('Technicians', 'Users');
SELECT AddEdgeName('Demet', 'HelpDesk');
SELECT AddEdgeName('Engin', 'HelpDesk');
SELECT AddEdgeName('Engin', 'Users');
SELECT AddEdgeName('Fuat', 'Managers');
SELECT AddEdgeName('G l', 'Managers');
SELECT AddEdgeName('Hakan', 'Technicians');
SELECT AddEdgeName('Irmak', 'Technicians');
SELECT AddEdgeName('ABCTechnicians', 'Technicians');
SELECT AddEdgeName('Jale', 'ABCTechnicians');
```

```sql
SELECT startName, hops
FROM Edges
WHERE stop = GetVertex('Admins')
ORDER BY hops
;
```

| startname | hops |
|-----------|------|
| HelpDesk  |    0 |
| Ali       |    0 |
| Demet     |    1 |
| Engin     |    1 |

```sql
SELECT stopName, hops
FROM Edges
WHERE start = GetVertex('Jale')
ORDER BY hops
;
```

|    stopname    | hops |
|----------------|------|
| ABCTechnicians |    0 |
| Technicians    |    1 |
| Users          |    2 |

### Family Tree

Simple Jazdzewski family tree

```sql
SELECT AddEdgeName('Family Tree', 'Jazdzewski') FROM DUAL;
SELECT AddEdge(GetVertex('Jazdzewski'), SetIndividualVertex(1)) FROM DUAL;
SELECT AddEdge(GetIndividualVertex(1), SetIndividualVertex(2)) FROM DUAL;
SELECT AddEdge(GetIndividualVertex(1), SetIndividualVertex(3)) FROM DUAL;
SELECT AddEdge(GetIndividualVertex(1), SetIndividualVertex(4)) FROM DUAL;
SELECT AddEdge(GetIndividualVertex(3), SetIndividualVertex(5)) FROM DUAL;
SELECT AddEdge(GetIndividualVertex(3), SetIndividualVertex(6)) FROM DUAL;
```

```sql
SELECT startName, StopIndividualname, hops
FROM EdgeIndividuals
WHERE start = GetVertex('Jazdzewski')
ORDER BY hops
;
```

| startname  |      stopindividualname       | hops |
|------------|-------------------------------|------|
| Jazdzewski | Terrence Edward Jazdzewski Sr |    0 |
| Jazdzewski | Terrence Edward Jazdzewski Jr |    1 |
| Jazdzewski | Stephen Arthur Jazdzewski     |    1 |
| Jazdzewski | Charles Paul Jazdzewski       |    1 |
| Jazdzewski | Alec Xavier Jazdzewski        |    2 |
| Jazdzewski | Devin Kyle Jazdzewski         |    2 |


```sql
SELECT stopIndividualname, hops
FROM EdgeIndividuals
WHERE start = GetIndividualVertex(3)
ORDER BY hops
;
```

|   stopindividualname   | hops |
|------------------------|------|
| Alec Xavier Jazdzewski |    0 |
| Devin Kyle Jazdzewski  |    0 |

Add grandmother

```sql
SELECT AddEdge(GetIndividualVertex(1), SetIndividualVertex(14, 'spouse')) FROM DUAL
;
```

```sql
SELECT stopIndividualname, stopType, hops
FROM EdgeIndividuals
WHERE start = GetIndividualVertex(1)
ORDER BY hops
;
```

|      stopindividualname       | stoptype | hops |
|-------------------------------|----------|------|
| Terrence Edward Jazdzewski Jr |          |    0 |
| Stephen Arthur Jazdzewski     |          |    0 |
| Charles Paul Jazdzewski       |          |    0 |
| Candace Lauren Fish           | spouse   |    0 |
| Alec Xavier Jazdzewski        |          |    1 |
| Devin Kyle Jazdzewski         |          |    1 |


Tables used for DAG ![DAG Tables](https://github.com/jazd/Business/blob/master/diagrams/dag.png)
