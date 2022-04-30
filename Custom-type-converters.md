For working with typed values or POCOs, ENBREA uses CSV type converters to convert a typed value to its string representation and to convert a string back as a typed value. You can find all built-in type converters [here](../blob/main/src/Converters).

You can add your own converters for your custom types. Let's define a simple enumeration as an example:

``` csharp
public enum Gender
{
    Male,
    Female,
    Divers
}
``` 

By default, this enumeration type is serialized as `Male`, `Female` or `Divers`. We want to change this with our own custom type converter. For this we need to implement the [ICsvConverter](../blob/main/src/Converters/ICsvConverter.cs) interface:

``` csharp
public class GenderConverter : ICsvConverter
{
    public object FromString(string value)
    {
        return value switch
        {
            "F" => Gender.Female,
            "M" => Gender.Male,
            "D" => Gender.Divers,
            _ => null
        };
    }

    public string ToString(object value)
    {
        if (value is Gender genderValue)
        {
            return genderValue switch
            {
                Gender.Female => "F",
                Gender.Male => "M",
                Gender.Divers => "D",
                _ => null
            };
        }
        else
        {
            return string.Empty;
        }
    }
}
```

This custom type converter serializes the enumeration type now as `M`, `F` or `D`.

The following code uses our custom type converter to generate a CSV file:

``` csharp
// Create CSV file stream
using var strWriter = new StreamWriter("c:\\output.csv");

// Create CSV writer
var csvTableWriter = new CsvTableWriter(strWriter, new CsvConfiguration { Separator = ';' });

// Add our Gender type converter
csvTableWriter.AddConverter<Gender>(new GenderConverter());

// Write header line
csvTableWriter.WriteHeaders("Name", "Gender");

// Write first data line
csvTableWriter.SetValue("Name", "Alice");
csvTableWriter.SetValue("Gender", Gender.Female);
csvTableWriter.Write();

// Write second data line
csvTableWriter.SetValue("Name", "Bob");
csvTableWriter.SetValue("Gender", Gender.Male);
csvTableWriter.Write();

// Write third data line
csvTableWriter.SetValue("Name", "Dylan");
csvTableWriter.SetValue("Gender", Gender.Divers);
csvTableWriter.Write();
```

The result will be:

``` text
Name;Gender
Alice;F
Bob;M
Dylan;D
```

