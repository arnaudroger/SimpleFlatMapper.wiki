# Quick Start

Java 8 
```java

try (FileReader reader : new FileReader(myfile)) {
    CsvParser
        .skip(2)
        .stream(sr)
        .map(Arrays::toString)
        .forEach(System.out::println);
}

```