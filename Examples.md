Simple Examples

# Individuals
## People

People View

```sql
SELECT fullname, goesBy, birthday, in_days, death
FROM People
WHERE individual IN (3, 14, 16);
```

          fullname           | goesby |  birthday  | in_days |        death        
-----------------------------|--------|------------|---------|---------------------
 Stephen Arthur Jazdzewski   | Steve  | 2014-11-22 |      64 | 
 Candace Lauren Fish         | Candy  | 2015-8-27  |     342 | 2008-10-23 00:00:00
 Franklin Patrick Herbert Jr | Frank  | 2014-10-8  |      19 | 1986-02-11 00:00:00

Actual Individual table records.

```sql
SELECT id, name, suffix, goesBy, birth, nameChange, death
FROM Individual
WHERE id IN (3, 14, 16)
ORDER BY id, nameChange;
```

 id | name | suffix | goesby |        birth        |     namechange      |        death        
----|------|--------|--------|---------------------|---------------------|---------------------
  3 |    1 |        |     22 | 1963-11-22 00:00:00 |                     | 
 14 |   11 |        |        | 1942-08-27 00:00:00 | 1953-01-01 00:00:00 | 
 14 |   11 |        |     28 | 1942-08-27 00:00:00 | 1961-01-01 00:00:00 | 
 14 |   12 |        |     28 | 1942-08-27 00:00:00 | 1978-01-01 00:00:00 | 
 14 |   13 |        |     28 | 1942-08-27 00:00:00 | 1985-01-01 00:00:00 | 
 14 |   14 |        |     28 | 1942-08-27 00:00:00 |                     | 2008-10-23 00:00:00
 16 |   16 |    140 |     30 | 1920-10-08 00:00:00 |                     | 1986-02-11 00:00:00

Notice that all the name change for Individual 14, Candy Fish, have been preserved.

Tables used in People View ![People View Tables](https://github.com/jazd/Business/blob/master/diagrams/individual.png)

## Entities
# E-mail
# URLs
# Addresses