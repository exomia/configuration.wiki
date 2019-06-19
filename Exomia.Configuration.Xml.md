## `XmlConfig`

inheritdoc
```csharp
public class Exomia.Configuration.Xml.XmlConfig
    : ConfigBase, IConfig

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | Infos |  | 
| `Dictionary<String, String[]>` | KeyInfos |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddKeyInternal(`String` key, `String` value, `String` comment, `String[]` infos = null) |  | 


## `XmlConfigSource`

inheritdoc
```csharp
public class Exomia.Configuration.Xml.XmlConfigSource
    : ConfigSourceBase, IConfigSource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | SaveFileName | SaveFileName | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IConfig` | CreateConfig(`String` section, `String` comment) | creates a new IConfig | 
| `void` | OnReload() | called than IConfigSource reloaded | 
| `void` | OnSave() | called than IConfigSource saved | 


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
| `XmlConfigSource` | Parse(`Stream` stream, `XmlConfigSource` source, `String` fileName = ) | parse a xml file to a XmlConfigSource | 


