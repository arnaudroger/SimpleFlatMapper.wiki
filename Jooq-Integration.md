Sfm provides an [implementation](https://github.com/arnaudroger/SimpleFlatMapper/blob/master/src/main/java/org/sfm/jooq/SfmRecordMapperProvider.java) of [RecordMapperProvider](http://www.jooq.org/javadoc/3.4.0/org/jooq/RecordMapperProvider.html) that jooq will delegate to.

```java
		DSLContext dsl = DSL
				.using(new DefaultConfiguration()
						.set(dataSource)
						.set(new SfmRecordMapperProvider()));
		
		...
		
		List<DbObject> list = dsl.select()
				.from("TEST_DB_OBJECT").fetchInto(DbObject.class);
```
