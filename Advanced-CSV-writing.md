The [CsvTableWriter](../blob/main/src/CsvTableWriter.cs) class writes a CSV data table to a stream. A CSV data table consists of a header row that defines the number of columns and any number of data records whose fields are assigned to the columns in the header row.

As an example, let's generate the following CSV data table:

``` text
Name;Birthdate;Gender
Alice;2001-12-06;Female
Bob;2001-01-20;Male
Dylan;2001-08-16;Divers
```

## Set values by header name

The following code sets values by header name:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvTableWriter = new CsvTableWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Write header line
csvTableWriter.WriteHeaders("Name", "Birthdate", "Gender");

// Write first data line
csvTableWriter.SetValue("Name", "Alice");
csvTableWriter.SetValue("Birthdate", "2001-12-06");
csvTableWriter.SetValue("Gender", "Female");
csvTableWriter.Write();

// Write second data line
csvTableWriter.SetValue("Name", "Bob");
csvTableWriter.SetValue("Birthdate", "2001-01-20");
csvTableWriter.SetValue("Gender", "Male");
csvTableWriter.Write();

// Write third data line
csvTableWriter.SetValue("Name", "Dylan");
csvTableWriter.SetValue("Birthdate", "2001-08-16");
csvTableWriter.SetValue("Gender", "Divers");
csvTableWriter.Write();
```

## Set values by header index

The following code sets values by header index:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvTableWriter = new CsvTableWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Write header line
csvTableWriter.WriteHeaders("Name", "Birthdate", "Gender");

// Write first data line
csvTableWriter.SetValue(0, "Alice");
csvTableWriter.SetValue(1, "2001-12-06");
csvTableWriter.SetValue(2, "Female");
csvTableWriter.Write();

// Write second data line
csvTableWriter.SetValue(0, "Bob");
csvTableWriter.SetValue(1, "2001-01-20");
csvTableWriter.SetValue(2, "Male");
csvTableWriter.Write();

// Write third data line
csvTableWriter.SetValue(0, "Dylan");
csvTableWriter.SetValue(1, "2001-08-16");
csvTableWriter.SetValue(2, "Divers");
csvTableWriter.Write();
```

## Set typed values

Let's first define a simple enumeration:

``` csharp
public enum Gender
{
    Male,
    Female,
    Divers
}
```

The following code writes typed values to the CSV file:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvTableWriter = new CsvTableWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Configure date format
csvTableWriter.SetFormats<DateOnly>("yyyy-MM-dd");

// Write header line
csvTableWriter.WriteHeaders("Name", "Birthdate", "Gender");

// Write first data line
csvTableWriter.SetValue("Name", "Alice");
csvTableWriter.SetValue("Birthdate", new DateOnly(2001, 12, 6));
csvTableWriter.SetValue("Gender", Gender.Female);
csvTableWriter.Write();

// Write second data line
csvTableWriter.SetValue("Name", "Bob");
csvTableWriter.SetValue("Birthdate", new DateOnly(2001, 1, 20));
csvTableWriter.SetValue("Gender", Gender.Male);
csvTableWriter.Write();

// Write third data line
csvTableWriter.SetValue("Name", "Dylan");
csvTableWriter.SetValue("Birthdate", new DateOnly(2001, 8, 16));
csvTableWriter.SetValue("Gender", Gender.Divers);
csvTableWriter.Write();
```

## Write POCOs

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

The following code writes plain old class objects (POCOs) to the CSV file:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvTableWriter = new CsvTableWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Configure date format
csvTableWriter.SetFormats<DateOnly>("yyyy-MM-dd");

// Write header line
csvTableWriter.WriteHeaders<Person>();

// Write first data line
csvTableWriter.Write(new Person { Name = "Alice", Birthdate = new DateOnly(2001, 12, 6), Gender = Gender.Female });

// Write second data line
csvTableWriter.Write(new Person { Name = "Bob", Birthdate = new DateOnly(2001, 1, 20), Gender = Gender.Male });

// Write third data line
csvTableWriter.Write(new Person { Name = "Dylan", Birthdate = new DateOnly(2001, 8, 16), Gender = Gender.Divers });
```
