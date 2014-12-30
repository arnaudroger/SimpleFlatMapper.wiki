# How not to do it
It's easy to think you can just write a quick loop line by line and split the line on the ,

## BufferedReader + split

```java
try (BufferedReader reader = Files.newBufferedReader(path)) {
    String line;
    while((line = reader.readLine()) != null ){
        String[] row = line.split(",");
        doSomeStuff(row);
    }        
}
```

If you can guarantee that you have no carriage return in your value, no field protected by a quote and you don't mind it being slow then you will be good.

# Using a library 

There are a pletora of library available that allows you to read the file easily without having to worries about multi lined quote protected field. Most of them will also delivered better performance than your hand written code.

## Reading Strings

### Opencsv
The opencsv library is quote easy to use, it will provide a reader that works like an iterator.
There has not been much happening on it, but then csv has not changed for a while. There are now multiple forks of the original.

```java
try (CSVReader reader = new CSVReader(new FileReader(myfile))) {
    String [] nextLine;
    while ((nextLine = reader.readNext()) != null) {
        doSomeStuff(nextLine);
    }
}
```
### jackson-dataformat-csv
Jackson data is made to map to object and is a bit more cumbersome to just return String[]. 

```java
CsvMapper csvMapper = new CsvMapper();
csvMapper.enable(CsvParser.Feature.WRAP_AS_ARRAY);
ObjectReader oReader = jacksonCsvMapper.reader(String[].class);

try (Reader reader = new FileReader(myfile)) {
    MappingIterator<String[]> mi = oReader.readValues(reader);
    while (mi.hasNext()) {
        doSomeStuff(mi.next());
    }
}
```

### SimpleFlatMapper 
Sfm is my project so anything I said will be highly biased.

```java
try (Reader reader = new FileReader(myfile)) {
    CsvParser.stream(reader).forEach(this::doSomeStuff)
}
```

## Reading Objects
### OpenCSV

```java
CsvToBean<MyObject> csvToBean = new CsvToBean<MyObject>();
HeaderColumnNameTranslateMappingStrategy<MyObject> strategy =
    new HeaderColumnNameTranslateMappingStrategy<MyObject>();
strategy.setType(MyObject.class);

try (Reader reader = new FileReader(myfile)) {
    List<MyObject> list = csvToBean.parse(strategy, new CSVReader(reader));
    for(MyObject o : list) {
         doSomeStuffWithObject(o);
    }
}finally {
	reader.close();
}
```

### Jackson

```java
CsvMapper csvMapper = new CsvMapper();
CsvSchema schema = CsvSchema.emptySchema().withHeader(); 

ObjectReader oReader = mapper.reader(MyObject.class).with(schema)

try (Reader reader = new FileReader(myfile)) {
    MappingIterator<MyObject> mi = oReader.readValues(reader);
    while (mi.hasNext()) {
        doSomeStuffWithObject(mi.next());
    }
}
```
###  SimpleFlatMapper 1.2.0

```java
try (Reader reader = new FileReader(myfile)) {
    CsvParser
        .mapTo(MyObject.class)
        .stream(reader)
        .forEach(this::doSomeStuffWithObject);
}
```

# So what?

- hand coded parser will be slower and will very likely cause problem in the future
- the csv library are very easy to use
- Why would I use jackson over opencsv? jackson is faster than open csv.
- SimpleFlatMapper is now easy to use to parse csv and is also faster.
- SimpleFlatMapper expose java 8 streams, other should do so to.

