## Introduction

CSV, or Comma-Separated Values, is a simple and widely used file format for storing tabular data in plain text. CSV files consist of records, where each record represents a single row of data, and fields within each record are separated by delimiters, typically commas or semicolons.

Key technical aspects of CSV include:

1. **Data Structure**: CSV files organize data into rows and columns. Each row represents a single record, and columns are separated by delimiters, usually commas. The first row often contains column headers, providing names for each field.

2. **Delimiters**: The delimiter character separates fields within each record. While commas are the most common delimiter, other characters such as semicolons, tabs, or pipes may also be used. The choice of delimiter depends on factors like data complexity and compatibility with different software.

3. **Quoting**: To handle cases where the delimiter character appears within the data itself, CSV files may employ quoting. Fields containing delimiter characters are enclosed within quotation marks, allowing them to be treated as single values. Quotation marks within quoted fields are typically escaped using double quotation marks.

4. **Escape Characters**: Escape characters, such as the double quotation mark in CSV, allow for the inclusion of special characters within fields. By preceding special characters with escape characters, CSV files can represent a wide range of data types without ambiguity.

5. **Encoding**: CSV files are typically encoded using UTF-8 or ASCII encoding to ensure compatibility across different systems and languages. UTF-8 is preferred for its support of a broader range of characters and internationalization.

6. **Line Endings**: CSV files use specific characters, such as newline (CR/LF) or carriage return (CR), to indicate the end of each record or row. The choice of line ending convention varies across different operating systems and platforms.

7. **Header Row**: While not mandatory, CSV files often include a header row at the beginning, containing column names. This header row provides context for the data and aids in readability and interpretation.

The ENBREA CSV library provides classes for parsing CSV sources and building CSV outputs.

## Reading from CSV sources

+ The [CsvReader](../blob/main/src/CsvReader.cs) class implements a low-level CSV reader which parses a CSV stream line by line and field by field.

+ The [CsvTableReader](../blob/main/src/CsvTableReader.cs) class is implemented on top of the CsvReader class and interprets the first line of the CSV stream as header line. Field access is by index or by header name. This reader supports type conversion for field values and mapping of POCO classes.

+ The [CsvLineParser](../blob/main/src/CsvLineParser.cs) class implements a low-level CSV parser which parses single CSV strings field by field.

+ The [CsvLineTableParser](../blob/main/src/CsvLineTableParser.cs) class is implemented on top of the CsvLineParser class. Field access is by index or by header name. This class supports type conversion for field values.

## Writing to CSV outputs

+ The [CsvWriter](../blob/main/src/CsvWriter.cs) class implements a low-level CSV writer which writes to a CSV stream line by line and field by field.	

+ The [CsvTableWriter](../blob/main/src/CsvTableWriter.cs) class is implemented on top of the CsvWriter class and interprets the first line of the CSV stream as header line. Field assignment is by index or by header name. This writer supports type conversion for field values and mapping of POCO classes.

+ The [CsvLineBuilder](../blob/main/src/CsvLineBuilder.cs) class implements a low-level CSV writer which builds single CSV strings field by field.	

+ The [CsvLineTableBuilder](../blob/main/src/CsvLineTableBuilder.cs) class is implemented on top of the CsvLineBuilder class. Field assignment is by index or by header name. This class supports type conversion for field values.

## CSV dictionaries

A CSV dictionary is a CSV file with 2 columns. Each record represents a key/value pair. The [CsvDictionary](../blob/main/src/CsvDictionary.cs) class implements a CSV dictionary that can be written to or read from a CSV file. Field access is by key name. This class supports type conversion for field values.