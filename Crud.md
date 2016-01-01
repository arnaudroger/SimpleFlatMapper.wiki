It is now possible to create a Crud object from the metadata in the database.
You will need to provide 
 - the target object type
 - the key type
 - a connection to the db
 - the table name the object is mapped too.

It uses the metadata to detect the primary key and generated keys.

```java

Crud<DbObject, Long> crud = 
    JdbcMapperFactory
        .newInstance()
        .crud(DbObject.class, Long.class)
        .table(connection, "mytable");

crud.create(connection, object);
crud.read  (connection, object.getId());
crud.update(connection, object);
crud.delete(connection, object.getId());

```
see [CrudTest](https://github.com/arnaudroger/SimpleFlatMapper/blob/master/sfm/src/test/java/org/sfm/jdbc/CrudTest.java) for more samples
