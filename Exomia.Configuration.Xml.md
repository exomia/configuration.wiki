## `XmlConfig`

```csharp
public class Exomia.Configuration.Xml.XmlConfig
    : ConfigBase, IConfig

```

## `XmlConfigSource`

```csharp
public class Exomia.Configuration.Xml.XmlConfigSource
    : ConfigSourceBase, IConfigSource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | SaveFileName | SaveFileName | 


## `XmlParser`

XmlParser class
```csharp
public static class Exomia.Configuration.Xml.XmlParser

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Merge(`String` fileName, `XmlConfigSource` source) | merge a xml file with an existing XmlConfigSource | 
| `void` | Merge(`Stream` stream, `XmlConfigSource` source) | merge a xml file with an existing XmlConfigSource | 
| `XmlConfigSource` | Parse(`String` fileName) | parse a xml file to a XmlConfigSource | 
| `XmlConfigSource` | Parse(`Stream` stream, `String` fileName = ) | parse a xml file to a XmlConfigSource | 


