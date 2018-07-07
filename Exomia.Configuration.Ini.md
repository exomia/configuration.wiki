## `IniConfig`

```csharp
public class Exomia.Configuration.Ini.IniConfig
    : ConfigBase, IConfig

```

## `IniConfigSource`

```csharp
public class Exomia.Configuration.Ini.IniConfigSource
    : ConfigSourceBase, IConfigSource

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | SaveFileName | SaveFileName | 


## `IniParser`

IniParser class
```csharp
public static class Exomia.Configuration.Ini.IniParser

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Merge(`String` fileName, `IniConfigSource` source) | merge a ini file with an existing IniConfigSource | 
| `void` | Merge(`Stream` stream, `IniConfigSource` source) | merge a ini file with an existing IniConfigSource | 
| `IniConfigSource` | Parse(`String` fileName) | parse a ini file to a IniConfigSource | 
| `IniConfigSource` | Parse(`Stream` stream, `String` fileName = ) | parse a ini file to a IniConfigSource | 


