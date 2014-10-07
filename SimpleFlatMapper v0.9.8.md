[SimpleFlatMapper v0.9.8](https://github.com/arnaudroger/SimpleFlatMapper)

* Asm 
 * fix concurrency issue that triggered LinkageError

* JdbcMapper
 * increase perf to outperform Roma with the static mapper
 * change benchmark to match roma result set loop
 * fix for custom field mapping and primitive
 
* CsvMapper
 * add dynamic csv mapper that configure it self based on the row
 * add support for aliases and custom readers
 * ability to customized date format
 * add a Parsing Context to store the DateFormat per parsing.
 * remove byte array based parsing as benchmark so it would only be rarely lead to perf gain
 * fix for custom mapper
 * simplify parsing code

[Previous](https://github.com/arnaudroger/SimpleFlatMapper/wiki/SimpleFlatMapper-v0.9.4)