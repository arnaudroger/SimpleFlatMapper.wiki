# Quick Start

Java 8 
```java

try (FileReader reader : new FileReader(myfile)) {
    CsvParser
        .skip(2)
        .stream(reader)
        .map(Arrays::toString)
        .forEach(System.out::println);
}

```

Java 7

```java
try (FileReader reader : new FileReader(myfile)) {
    Iterator<String[]> it = CsvParser.skip(2).iterate(reader);
    while(it.hasNext()) {
        System.out.println(Arrays.toString(it.next()));
    }
}
```

# Customised separator
```java

try (FileReader reader : new FileReader(myfile)) {
    CsvParser
        .separator('\t').quote('\'')
        .stream(reader)
        .map(Arrays::toString)
        .forEach(System.out::println);
}

```

# With CsvMapper

## Map to object
```java

try (FileReader reader : new FileReader(myfile)) {
    CsvParser
        .separator('\t').quote('\'')
        .mapTo(MyObject.class)
        .stream(reader)
        .forEach(System.out::println);
}
```

## Map to tuple
```java

try (FileReader reader : new FileReader(myfile)) {
    CsvParser
        .separator('\t').quote('\'')
        .mapTo(String.class, Date.class, MyObject.class)
        .stream(reader)
        .forEach(System.out::println);
}
```

## Map with mapper
```java
CsvMapper mapper = ...;

try (FileReader reader : new FileReader(myfile)) {
    CsvParser
        .separator('\t').quote('\'')
        .mapWith(mapper)
        .stream(reader)
        .forEach(System.out::println);
}

```

