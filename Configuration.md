## Basic configuration

The [CsvConfiguration](../blob/main/src/CsvConfiguration.cs) class can be passed to all reader and writer classes and provides the following properties:

Property      | Description
------------- | -----------
AllowComments | Specifies whether comments are allowed or not inside a CSV line (default is `false`).
CacheValues   | Specifies whether parsed values should be cached and reused (default is `true`).
Comment       | Specifies the character for signaling a comment (default is `#`).
ForceQuotes   | Specifies whether values should be always quoted (default is `false`).
IgnoreQuotes  | Specifies whether quotes should be ignored and handled as normal characters (default is `false`)
Quote         | Specifies the character for quoting values (default is `"`).
Separator     | Specifies the character for separating values (default is `,`)

## Configure type converters	

For working with typed values or POCOs, ENBREA uses CSV type converters to convert a typed value to its string representation and to convert a string back as a typed value. You can find all built-in type converters [here](../blob/main/src/Converters).

There are many ways to influence the parsing and writing of these built-in types.

### CultureInfo

You can change [CultureInfo](https://docs.microsoft.com/de-de/dotnet/api/system.globalization.cultureinfo) for every type which supports this:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvTableReader = new CsvTableReader(strReader, new CsvConfiguration { Separator = ';' });

// Configure CultureInfo
csvTableReader.SetCultureInfo<DateTime>(new CultureInfo("fr-FR"));
csvTableReader.SetCultureInfo<DateTimeOffset>(new CultureInfo("fr-FR"));
```

### Formatting

You can change [formatting](https://docs.microsoft.com/de-de/dotnet/standard/base-types/standard-date-and-time-format-strings) for every type which supports this:

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvTableReader = new CsvTableReader(strReader, new CsvConfiguration { Separator = ';' });

// Configure time formats
csvTableReader.SetFormats<TimeOnly>("HH:mm:ss");
csvTableReader.SetFormats<TimeSpan>("h'h 'm'm 's's'");

// Configure date formats
csvTableReader.SetFormats<DateOnly>("yyyy-MM-dd");
csvTableReader.SetFormats<DateTime>("yyyy-MM-dd'T'HH:mm:ss", "yyyy-MM-dd'T'HH:mm", "yyyy-MM-dd");
csvTableReader.SetFormats<DateTimeOffset>("yyyy-MM-dd'T'HH:mm:ss.FFFK", "yyyy-MM-dd'T'HH:mm.FFFK", "yyyy-MM-dd");

// Configure GUID formats
csvTableReader.SetFormats<Guid>("N");
```

### True and False

You can change the string representation of [bool](https://docs.microsoft.com/de-de/dotnet/csharp/language-reference/builtin-types/bool):

``` csharp
// Open CSV file
using var strReader = new StreamReader("c:\\input.csv");

// Create CSV reader
var csvTableReader = new CsvTableReader(strReader, new CsvConfiguration { Separator = ';' });

// Configure bool values
csvTableReader.SetTrueFalseString<bool>("TRUE", "FALSE");
```
