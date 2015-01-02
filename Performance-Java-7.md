See [orm-benchmarks](https://github.com/arnaudroger/orm-benchmark) for benchmark sources and results.

The introduction of log4j in the pom impacted the hibernate benchmark, I replace the last run number with a previous run.

In mem HsqlDb
-------
Average time ns/op to execute, fetch and map to object the result of a query with 1, 10, 100 and 1000 rows.
The lower the better.

|Type/NbRows|1|10|100|1000|
|---------|---:|---:|---:|---:|
|PureJdbc|1,932.90|4,986.56|35,174.76|338,329.42
|JdbcMapperStatic|1,954.16|5,279.25|37,706.48|358,078.39
|JdbcMapperStaticNoAsm|2,267.64|7,437.84|57,942.24|561,286.74
|JdbcMapperDynamic|2,200.64|6,257.11|45,709.15|438,085.40
|Roma|2,657.83|6,414.74|43,654.80|411,799.35
|JdbcMapperDynamicNoAsm|2,488.84|8,403.93|66,964.97|650,236.33
|Sql2O|6,465.33|12,188.29|66,407.25|601,473.37
|HibernateStatefull|19,145.09|41,438.27|253,079.29|2,529,606.26
|Jooq.testSqlSmfMapper|32,453.58|43,294.91|141,045.88|1,109,438.57
|Jooq.testFetchRecord|29,230.55|45,241.89|174,774.53|1,547,739.98
|MyBatis|19,646.33|53,041.10|357,459.33|3,584,767.10
|Jooq.testSqlWithJooqMapper|39,710.39|55,112.47|206,354.76|1,758,898.63
|BeanPropertyRowMapper|15,400.30|124,064.49|1,219,259.23|12,240,426.71

% Difference from PureJdbc Average Time, the lower the better
![HsqlDb Average time difference to PureJdbc](https://raw.githubusercontent.com/arnaudroger/orm-benchmark/master/src/main/resources/graphs/hsqldb-difference-from-purejdbc.png)

% Difference from PureJdbc Average Time Top 5, the lower the better
![HsqlDb Average time difference to PureJdbc Top5](https://raw.githubusercontent.com/arnaudroger/orm-benchmark/master/src/main/resources/graphs/hsqldb-difference-from-purejdbc-top5.png)

Local Mysql
-------
Average time ns/op to execute, fetch and map to object the result of a query with 1, 10, 100 and 1000 rows.
The lower the better.

|Type/NbRows|1|10|100|1000|
|---------|---:|---:|---:|---:|
|JdbcMapperDynamic|244,132.45|303,217.51|667,957.81|2,982,436.00
|PureJdbc|239,473.80|309,337.96|642,470.12|2,869,874.95
|JdbcMapperStatic|240,930.98|312,776.74|646,734.60|2,867,544.47
|JdbcMapperStaticNoAsm|241,145.05|315,291.14|661,614.65|2,913,358.80
|JdbcMapperDynamicNoAsm|243,952.93|321,778.82|682,339.77|3,003,549.52
|Roma|253,860.87|352,882.58|718,077.47|3,231,870.34
|Sql2O|260,788.27|368,675.83|776,665.14|3,625,665.28
|BeanPropertyRowMapper|304,083.26|466,785.52|1,998,807.89|14,649,609.80
|HibernateStatefull|335,260.63|408,728.39|1,109,191.34|5,605,682.38
|Jooq.testSqlSmfMapper|347,155.42|427,559.17|862,504.44|3,992,848.11
|Jooq.testFetchRecord|345,209.38|432,352.72|938,448.50|4,531,427.84
|Jooq.testSqlWithJooqMapper|350,431.61|438,528.91|892,823.06|4,042,104.61
|MyBatis|424,565.50|522,097.96|1,232,858.88|7,414,298.89

% Difference from PureJdbc Average Time, the lower the better
![Mysql difference to PureJdbc](https://raw.githubusercontent.com/arnaudroger/orm-benchmark/master/src/main/resources/graphs/mysql-difference-from-purejdbc.png)

% Difference from PureJdbc Average Time Top5, the lower the better
![Mysql difference to PureJdbc Top5](https://raw.githubusercontent.com/arnaudroger/orm-benchmark/master/src/main/resources/graphs/mysql-difference-from-purejdbc-top5.png)

Csv Mapping
-------


Jmh benchmark. Average time in us to parse and map to object a csv file with 10, 1000 and 100000 rows.
The lower the better.


|Type/NbRows|1|10|100|1000|
|---------|---:|---:|---:|---:|
|JacksonCsvMapper|1,118.47|9,118.87|85,848.88|792,258.04
|ReadSfmCsvMapper|2,316.74|6,360.36|54,518.06|569,732.59
|OpenCsvMapper|2,602.02|13,782.47|127,311.26|1,330,882.55

% Difference from Jackson Average Time, the lower the better
![Difference from Jackson](https://raw.githubusercontent.com/arnaudroger/orm-benchmark/master/src/main/resources/graphs/csv-java7.png)
