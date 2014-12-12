# Getting started

All you need to do is instantiate a mapper via the JdbcMapperFactory. The JdbcMapper should be instantiated only once as it does a lot of reflection work on instantiation. It is thread safe and can be called from multiple thread without synchronisation.

```java 
JdbcMapper<MyObject> mapper = 
    JdbcMapperFactory.newInstance().newMapper(MyObject.class);
```

you can then get a Stream of MyObject from the ResultSet

```java
mapper.stream(rs).forEach(System.out::println);
```

You can see more information on the [Property Mapping here](Property-Mapping)

