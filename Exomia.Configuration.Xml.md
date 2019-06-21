## `XmlConfig`

An XML configuration. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Xml.XmlConfig
    : ConfigBase, IConfig

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | XmlConfig(`IConfigSource` configSource, `String` name, `String` comment = ) | Initializes a new instance of the [Exomia.Configuration.Xml.XmlConfig](Exomia.Configuration.Xml#xmlconfig) class. | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | Infos | Gets or sets the infos. | 
| `Dictionary<String, String[]>` | KeyInfos | Gets the key infos. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddKeyInternal(`String` key, `String` value, `String` comment, `String[]` infos = null) | Adds a key internal. | 


## `XmlConfigSource`

An XML configuration source. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Xml.XmlConfigSource
    : ConfigSourceBase, IConfigSource

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | XmlConfigSource() |  | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | SaveFileName | Gets or sets the filename of the save file. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IConfig` | CreateConfig(`String` section, `String` comment) | creates a new IConfig. | 
| `void` | OnReload() | called than IConfigSource reloaded. | 
| `void` | OnSave() | called than IConfigSource saved. | 


## `XmlParser`

An XML parser.
```csharp
public static class Exomia.Configuration.Xml.XmlParser

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Merge(`String` fileName, `XmlConfigSource` source) | merge a xml file with an existing XmlConfigSource. | 
| `void` | Merge(`Stream` stream, `XmlConfigSource` source) | merge a xml file with an existing XmlConfigSource. | 
| `XmlConfigSource` | Parse(`String` fileName) | parse a xml file to a XmlConfigSource. | 
| `XmlConfigSource` | Parse(`Stream` stream, `String` fileName = ) | parse a xml file to a XmlConfigSource. | 
| `XmlConfigSource` | Parse(`Stream` stream, `XmlConfigSource` source, `String` fileName = ) | parse a xml file to a XmlConfigSource. | 


