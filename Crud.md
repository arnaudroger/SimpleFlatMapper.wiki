see [Crud](http://static.javadoc.io/org.simpleflatmapper/sfm/2.6.2/org/sfm/jdbc/Crud.html)

```java

Crud crud = JdbcMapperFactory.newInstance().crud(DbObject.class).table(connection, "mytable");

DbObject object = crud.read(1l);

object.setName("updated");

crud.update(object);

```