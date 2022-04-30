The [CsvWriter](../blob/main/src/CsvWriter.cs) class writes string values to a CSV stream.

As an example, let's generate the following CSV file:

``` text
A1;B1;C1
A2;B2;C2
A3;B3;C3
```

## Write value by value

The following code writes to the CSV file value by value:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvWriter = new CsvWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Write first line
csvWriter.WriteValue("A1");
csvWriter.WriteValue("B1");
csvWriter.WriteValue("C1");
csvWriter.WriteLine();

// Write second line
csvWriter.WriteValue("A2");
csvWriter.WriteValue("B2");
csvWriter.WriteValue("C2");
csvWriter.WriteLine();

// Write third line
csvWriter.WriteValue("A3");
csvWriter.WriteValue("B3");
csvWriter.WriteValue("C3");
csvWriter.WriteLine();
```

## Write value arrays

The following code writes string arrays to the CSV file:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvWriter = new CsvWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Write first line
csvWriter.WriteValues("A1", "B1", "C1");
csvWriter.WriteLine();

// Write second line
csvWriter.WriteValues("A2", "B2", "C2");
csvWriter.WriteLine();

// Write third line
csvWriter.WriteValues("A3", "B3", "C3");
csvWriter.WriteLine();
```

And even more compact:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvWriter = new CsvWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Write lines
csvWriter.WriteLineValues("A1", "B1", "C1");
csvWriter.WriteLineValues("A2", "B2", "C2");
csvWriter.WriteLineValues("A3", "B3", "C3");
```
