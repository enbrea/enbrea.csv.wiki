[[CSV|About CSV]] stands for Comma-Separated Values, a simple file format used to store tabular data, with each line representing a row of data, and commas separating the values within each row.

The ENBREA CSV library provides classes for parsing CSV sources and building CSV outputs.

## Reading from CSV sources

+ The [CsvReader](../blob/main/src/CsvReader.cs) class implements a low-level CSV reader which parses a CSV stream line by line and field by field.

+ The [CsvTableReader](../blob/main/src/CsvTableReader.cs) class is implemented on top of the CsvReader class and interprets the first line of the CSV stream as header line. Field access is by index or by header name. This reader supports type conversion for field values and mapping of POCO classes.

+ The [CsvLineParser](../blob/main/src/CsvLineParser.cs) class implements a low-level CSV parser which parses single CSV strings field by field.

+ The [CsvTableLineParser](../blob/main/src/CsvTableLineParser.cs) class is implemented on top of the CsvLineParser class. Field access is by index or by header name. This class supports type conversion for field values.

## Writing to CSV outputs

+ The [CsvWriter](../blob/main/src/CsvWriter.cs) class implements a low-level CSV writer which writes to a CSV stream line by line and field by field.	

+ The [CsvTableWriter](../blob/main/src/CsvTableWriter.cs) class is implemented on top of the CsvWriter class and interprets the first line of the CSV stream as header line. Field assignment is by index or by header name. This writer supports type conversion for field values and mapping of POCO classes.

+ The [CsvLineBuilder](../blob/main/src/CsvLineBuilder.cs) class implements a low-level CSV writer which builds single CSV strings field by field.	

+ The [CsvTableLineBuilder](../blob/main/src/CsvTableLineBuilder.cs) class is implemented on top of the CsvLineBuilder class. Field assignment is by index or by header name. This class supports type conversion for field values.

## CSV dictionaries

A CSV dictionary is a CSV file with 2 columns. Each record represents a key/value pair. The [CsvDictionary](../blob/main/src/CsvDictionary.cs) class implements a CSV dictionary that can be written to or read from a CSV file. Field access is by key name. This class supports type conversion for field values.