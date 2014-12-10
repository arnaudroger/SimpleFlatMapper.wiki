# Quick Start

```java

try (FileReader reader : new FileReader(myfile)) {
   CsvParser.stream(reader).count();
}


try (FileReader reader : new FileReader(myfile)) {
   CsvParser.separator('\t').stream(reader).count();
}

```