The [CsvReader](../blob/main/src/CsvReader.cs) class parses a given CSV stream line by line.

As an example, let's parse the following CSV file and write the values back to the console output.

``` text
A1;B1;C1
A2;B2;C2
A3;B3;C3
```

## Get values as string array

The following code reads values as string array:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvReader = new CsvReader(strReader, new CsvConfiguration { Separator = ';' });

// Read line by line from CSV stream 
foreach (var csvValues in csvReader.ReadAll())
{
	Console.WriteLine($"{csvValues[0]}, {csvValues[1]}, {csvValues[2]}");
}
```

## Get values as ICollection

The following code reads values as ICollection:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvReader = new CsvReader(strReader, new CsvConfiguration { Separator = ';' });

// Create implementation of ICollection
var csvValues = new List<string>();

// Read line by line from CSV stream 
while (csvReader.ReadLine(csvValues) > 0)
{
	Console.WriteLine($"{csvValues[0]}, {csvValues[1]}, {csvValues[2]}");
}
`