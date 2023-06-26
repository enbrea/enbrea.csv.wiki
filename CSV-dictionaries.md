The [CsvDictionary](../blob/main/src/CsvDictionary.cs) class implements a CSV dictionary that can be written to or read from a CSV file. A CSV dictionary is a CSV file with 2 columns where each record represents a key/value pair. Field access is by key name. This class supports type conversion for field values.

As an example, let's have a look at the following CSV file.

``` csv
Key A,Value 1
Key B,Value 2
Key C,Value 3
```

## Read the CSV dictionary

The following code reads the CSV dictionary from a file to memory and gets values by key:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV dictionary instance
var csvDictionary = new CsvDictionary(new CsvConfiguration { Separator = ',' });

// Load CSV dictionary from CSV stream
await csvDictionary.LoadAsync(strReader);

// Read all 3 values from the CSV dictionary
Console.WriteLine($"Key A={csvDictionary.GetValue<string>("Key A")}");
Console.WriteLine($"Key B={csvDictionary.GetValue<string>("Key B")}");
Console.WriteLine($"Key C={csvDictionary.GetValue<string>("Key C")}");
```

## Write the CSV dictionary

The following code creates a CSV dictionary in memory and writes the values to a file:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV dictionary instance
var csvDictionary = new CsvDictionary(new CsvConfiguration { Separator = ',' });

// Write all 3 values to the CSV dictionary
csvDictionary.SetValue("Key A", "Value 1");
csvDictionary.SetValue("Key B", "Value 2");
csvDictionary.SetValue("Key C", "Value 3");

// Store CSV dictionary to CSV stream
await csvDictionary.StoreAsync(strWriter);
```
