Since version [1.6.0](https://github.com/arnaudroger/SimpleFlatMapper/wiki/SimpleFlatMapper-v1.6.0) it is possible to map 1-N relationship without getting multiple rows return for the master of the relationship.

ie.  

```sql
select p.id as id, p.name as name, s.id as students_id, s.name as students_name
from professor p, students s
where p.id = s.professor_id (+)
order by p.id
```
for the following rows

|id|name|students_id|students_name|
|---|---|---|---|
|1|professor1|10|student1|
|1|professor1|20|student2|

the JdbcMapper will return 2 professors with 1 students each. But from 1.6.0 if you define the column "id" as a key.

```java 
JdbcMapper<Professor> mapper 
   = JdbcMapperFactory
        .newIntance()
        .addKeys("id", "students_id")
        .newMapper(Professor.class);
```

then the mapper will return 1 professor with 2 students.

Also what we are able to do is identify null object. For the following row

|id|name|students_id|students_name|
|---|---|---|---|
|1|professor1|null|null|

The mapper would have return a professor with one student in it with null values. But because we define the student key it now returns a professor with an empty list of students.

Note that the simple flat mapper can handle any number of join that way. It also possible to specify multiple field as key. The only current limitation is that the keys needs to be at the same level of the object, there is a ticket in the backlog to make it more flexible.


