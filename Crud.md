```java

Crud crud = JdbcMapperFactory.newInstance().crud(DbObject.class).table(connection, "mytable");

DbObject object = crud.read(1l);

object.setName("updated");

crud.update(object);

```