The [CsvTableReader](../blob/main/src/CsvTableReader.cs) class reads a CSV data table from a stream. A CSV data table consists of a header row that defines the number of columns and any number of data records whose fields are assigned to the columns in the header row.

As an example, let's parse the following CSV data table and write the values back to Console output:

``` text
Name;Birthdate;Gender
Alice;2001-12-06;Female
Bob;2001-01-20;Male
Dylan;2001-08-16;Divers
```

## Get values by header name

The following code reads values by header name:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvTableReader = new CsvTableReader(strReader, new CsvConfiguration { Separator = ';' });

// Write header line from CSV stream 
csvTableReader.ReadHeaders();

// Read line by line from CSV stream 
while (csvTableReader.Read() > 0)
{
    Console.WriteLine($"{csvTableReader["Name"]}, {csvTableReader["Birthdate"]}, {csvTableReader["Gender"]}");
}
```

## Get values by header index

The following code reads values by header index:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvTableReader = new CsvTableReader(strReader, new CsvConfiguration { Separator = ';' });

// Write header line from CSV stream 
csvTableReader.ReadHeaders();

// Read line by line from CSV stream 
while (csvTableReader.Read() > 0)
{
    Console.WriteLine($"{csvTableReader[0]}, {csvTableReader[1]}, {csvTableReader[2]}");
}
```

## Get typed values

Let's first define a simple enumeration:

``` csharp
public enum Gender
{
    Male,
    Female,
    Divers
}
```

The following code reads typed values by header name:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvTableReader = new CsvTableReader(strReader, new CsvConfiguration { Separator = ';' });

// Configure date format
csvTableReader.SetFormats<DateOnly>("yyyy-MM-dd");

// Write header line from CSV stream 
csvTableReader.ReadHeaders();

// Read line by line from CSV stream 
while (csvTableReader.Read() > 0)
{
    Console.WriteLine($"{csvTableReader.GetValue<string>("Name")}, {csvTableReader.GetValue<DateOnly>("Birthdate")}, {csvTableReader.GetValue<Gender>("Gender")}");
}
```

## Read POCOs

Let's first define a simple object class:

``` csharp
public enum Gender
{
    Male,
    Female,
    Divers
}

public class Person
{
    public string Name;
    public DateOnly Birthdate;
    public Gender Gender;
}
```

The following code reads plain old class objects (POCOs) line by line:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvTableReader = new CsvTableReader(strReader, new CsvConfiguration { Separator = ';' });

// Configure date format
csvTableReader.SetFormats<DateOnly>("yyyy-MM-dd");

// Write header line from CSV stream 
csvTableReader.ReadHeaders();

// Read line by line from CSV stream 
foreach (var person in csvTableReader.ReadAll<Person>())
{
    Console.WriteLine($"{person.Name}, {person.Birthdate}, {person.Gender}");
}
```
