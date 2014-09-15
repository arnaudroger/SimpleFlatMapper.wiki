|Library|Mapping|QueryGen|ObjectLifecycle|JdbcWrap|
|---|---|---|---|---|
|SimpleFlatMapper|Yes|No|No|No|
|Roma|Yes|No|No|No|
|Sql2o|Yes|No|No|Yes|
|BeanPropertyRowMapper|Yes|No|No|No|
|MyBatis|Yes|No|No|Yes|
|Hibernate|Yes|Yes|Yes|Yes|


|Library|Perf|NoConfig|Dep|ConstructorInj|
|---|---|---|---|---|
|SimpleFlatMapper|Very Good|Yes|asm*|Yes|
|Roma|Very Good|No|spring,javassit,cglib,slf4j|No|
|Sql2o|Pretty Good|Yes|none,but uses private jvm api|No|
|BeanPropertyRowMapper|Poor|Yes|spring|No|
|MyBatis|Poor|Kind of|slf4j,javassist,cglib|Yes|
|Hibernate|Poor|No|jboss-logging,javassist,cglib...|No|