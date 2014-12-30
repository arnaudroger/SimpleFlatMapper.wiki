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

## Open csv
## Jackson data
## Sfm 
## Others


