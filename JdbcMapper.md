# Getting started

All you need to do is instantiate a mapper via the JdbcMapperFactory. The JdbcMapper should be instantiated only once as it does a lot of reflection work on instantiation. It is thread safe and can be called from multiple thread without synchronisation.

```java 
JdbcMapper<MyObject> mapper = 
    JdbcMapperFactory.newInstance().newMapper(MyObject.class);
```

you can then get a Stream of MyObject from the ResultSet, the mapping will be done using the ResultSetMetaData.

```java
mapper.stream(rs).forEach(System.out::println);
```

You can see more information on the [Property Mapping here](Property-Mapping)

# Static Mapping

If you don't want to pay the cost of building the mapping from the ResultSetMetaData you can create a static mapper.

```
JdbcMapper<MyObject> mapper = 
    JdbcMapperFactory.newInstance().newBuilder(MyObject.class)
				.addMapping("id")
				.addMapping("name")
				.addMapping("email")
				.addMapping("year_started").mapper();
```

# Cleanup resources

The mapper does not close the result set, it is still you responsibility to close the used resource.

# Error handling
By default if an exception is thrown during the building of the mapper, the mapping or the for each loop the error is rethrown it is possible to provide your own handler error that will override that behaviour.

## Field Mapping Error

```java
JdbcMapperFactory
    .newInstance()
    .fieldMapperErrorHandler((key, source, target, error) -> {
        System.out.println("Error ! on " + key + " " + error);
    });
```

## Mapper Builder Error

```java
JdbcMapperFactory
    .newInstance()
    .mapperBuilderErrorHandler(
        new MapperBuilderErrorHandler() {
	    @Override
            public void getterNotFound(String msg) {}
	    @Override
	    public void propertyNotFound(Type target, String property) {}
	});
```

## Row Error Handler

The could thing about writing the documentation is that you identify gaps in the code. The row error handler is called when the RowHandler throws an exception in the for each loop.

It should be possible to change it, but it is currently not...


```java
JdbcMapperFactory
    .newInstance()
    .rowErrorHandler((t, target) -> System.out.println("Error ! " + t ));

```