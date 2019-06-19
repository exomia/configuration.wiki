## `IniConfig`

inheritdoc
```csharp
public class Exomia.Configuration.Ini.IniConfig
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


## `IniConfigSource`

inheritdoc
```csharp
public class Exomia.Configuration.Ini.IniConfigSource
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


## `IniParser`

IniParser class
```csharp
public static class Exomia.Configuration.Ini.IniParser

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ESCAPE_COMMENT |  | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Merge(`String` fileName, `IniConfigSource` source) | merge a ini file with an existing IniConfigSource | 
| `void` | Merge(`Stream` stream, `IniConfigSource` source) | merge a ini file with an existing IniConfigSource | 
| `IniConfigSource` | Parse(`String` fileName) | parse a ini file to a IniConfigSource | 
| `IniConfigSource` | Parse(`Stream` stream, `String` fileName = ) | parse a ini file to a IniConfigSource | 
| `IniConfigSource` | Parse(`Stream` stream, `IniConfigSource` source = null, `String` fileName = ) | parse a ini file to a IniConfigSource | 


