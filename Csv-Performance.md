See [orm-benchmarks](https://github.com/arnaudroger/orm-benchmark) for benchmark sources and results.

Ran with 1.7.6 the 30th of March 2015, Java 8.

OpenCsv Mapper and Univocity did not make it to the graph as the results were too high. Univocity compares better with big number of rows.

Average time ns/op to execute, fetch and map to object the result of a query with 1, 10, 100 and 1000 rows.
The lower the better.

|Type/NbRows|1|10|100|1000|
|---------|---:|---:|---:|---:|
|ReadSfmCsvParserCC|17276.59|18555.25|19931.90|43859.96|309504.01|3025838.71
|ReadSfmCsvParser|17494.82|18969.33|20611.63|54775.18|386770.88|3993911.08
|ReadSfmCsvMapper|17637.01|19080.13|20918.53|59893.46|427518.06|4224274.70
|JacksonCsvParser|16615.65|19185.04|21201.24|67108.95|547658.01|5310310.14
|ReadSfmCsvMapperFinal|17949.68|19814.21|21990.39|61771.45|498263.86|4845783.15
|ReadSfmCsvMapperNoAsm|17996.52|20326.53|22739.70|69713.42|603187.85|5676333.27
|JacksonCsvMapper|17259.09|20437.26|23558.76|86555.32|741960.53|7323303.59
|OpenCsvParser|17942.87|21452.44|25853.52|108890.32|1001422.78|9875068.49
|OpenCsvMapper|146714.95|158453.70|172513.53|410640.91|2721703.66|26428183.38
|UnivocityParser|4301187.37|4267316.63|4302410.50|4362057.24|5176575.77|13328104.28
|UnivocityCsvMapper|4545057.19|4532915.40|4527310.65|4632596.85|5566538.66|14075167.89

% Difference from ReadSfmCsvParserCC Average Time, the lower the better
![Average time difference to ReadSfmCsvParserCC](https://raw.githubusercontent.com/arnaudroger/orm-benchmark/master/src/main/resources/graphs/java8-csv-parser-mapper.png)

* ReadSfmCsvParserCC is the parser plug directly on the reader using a cell consumer
* ReadSfmCsvMapperFinal uses constructor injection.

