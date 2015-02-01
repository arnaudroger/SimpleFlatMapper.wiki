# Introduction

SimpleFlatMapper is a library specialised on mapping flat record - ResultSet, csv etc... - to deep Object. It aims to do it with a very low runtime cost and configuration.

The project is hosted on [github](https://github.com/arnaudroger/SimpleFlatMapper) and provides a Csv parser/mapper and ResultSet mapper. It also provides integration with Jooq, QueryDsl, Spring Jdbc and Sql2o. The binaries are available in [maven central](http://search.maven.org/#artifactdetails%7Ccom.github.arnaudroger%7CsimpleFlatMapper%7C1.4.1%7Cbundle).

I will here be focusing on the Jooq integration. Jooq is a very popular library to manage your interaction with a RDBMS that allow you to express your sql query in a type safe way.

# Jooq mapping

There are 2 mapping strategies available in Jooq.

* the generated classes from the db information you will get a record that will have named getters matching the column name.
* the fetchInto(Class) call that will call Jooq inner mapper or any specified in the configuration.

because fetchInto has to go through the Record creation it's uses will mainly be when you are querying on a Record that is not mapped to an object - ie sub set of field, joins -.

# SFM as a RecordMapperProvider

Sfm can be plug into the fetchInto mapping. 

All you need to do is 

```java
DSL.set(new SfmRecordMapperProvider()));
```

when instantiating your DSL. your will then be able to do fetchInto with a very low cost and the flexibility that SFM offers.

# SFM on the ResultSet

Also the RecordMapperProvider is useful you will still pay the price of instantiating the record object. Sfm can work directly on the ResultSet and thanks to the non intrusive nature of Jooq we can plug sfm at that point.

```java 
JdbcMapper mapper = JdbcMapperFactory.newInstance().newMapper(MyObject.class);

ResultQuery<MyRecord> query = dsl.select().from(TABLE);
try (ResultSet rs = query.fetchResultSet()) {
    mapper.stream(rs).forEach(System.out::println);
}

```

That will allow you to get the query generation power of Jooq and the close to pure Jdbc performance of SimpleFlatMapper.


# Benchmark





