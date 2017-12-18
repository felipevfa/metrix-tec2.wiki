Describing and explaining the model of the application.

## MetricSuite

Class that enumerates all the possible choices for metrics has only a string name variable, indicating the metric it represents. Has setters and getters to that variable.

### Variables:
```java
String name
```
### Methods:
```java
MetricSuite(String name)
String getName()
```

## Measure

Class with setters and getters for both MetricSuite variable and value (Double) variable. Used to represent the result of a measurement of a certain metric on the code.

### Variables:
```java
MetricSuite metric
Double value
```
### Methods:
```java
Measure(MetricSuite metric, Double value)
MetricSuite getMetric()
Double getValue()
```

## MeasureSuite

Collective of all Measures applied to a certain class. Has setters and getters for a string className variable and the collection of Measures made on that class. Also, adds a new Measure to the collection already present.

### Variables: 
```java
String className
Collection<Measure> measures
```
### Methods:
```java
MeasureSuite(String className)
String getClassName()
setClassName(String className)
Collection<Measure> getMeasures()
addMeasure(Measure measure)
```

## MeasureDataset

Creates a dataset with all the MeasureSuite(s) made and can print it into a .CSV file. Creates the CSV file according to the DATASET_PATH variable.

### Variables: 
```java
String DATASET_PATH
Map<String, MeasureSuite> dataset
```
### Methods:
```java
void store(String className, Measure measure)
Collection<MeasureSuite> list()
String toCSV()
void generateCSVFile(String fileName)
```