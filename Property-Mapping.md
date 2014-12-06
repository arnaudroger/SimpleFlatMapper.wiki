
# The rules

## property name matching

## inner object matching

## list/array

## Tuples

## index discovery

# Injection 
1. Constructor Injection
2. Setter Injection
3. Field Injection


# Property Finder

The property matching is done by the PropertyFinder. 
```java

ClassMeta<MyObject> classMeta = new ReflectionService().getClassMeta(MyObject.class);
PropertyFinder<MyObject> propertyFinder = classMeta.newPropertyFinder();

PropertyMeta<MyObject, ?> prop = propertyFinder.findProperty("my_property");

```
