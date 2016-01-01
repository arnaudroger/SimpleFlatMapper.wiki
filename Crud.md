see [CrudTest](https://github.com/arnaudroger/SimpleFlatMapper/blob/master/sfm/src/test/java/org/sfm/jdbc/CrudTest.java) for more samples

```java

Crud<DbObject, Long> crud = JdbcMapperFactory.newInstance().crud(DbObject.class).table(connection, "mytable");

crud.create(connection, object);
crud.read(connection, object.getId());
crud.update(object);
crud.delete(object.getId());

```