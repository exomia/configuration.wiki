## `IniConfig`

An initialise configuration. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Ini.IniConfig
    : ConfigBase, IConfig

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | IniConfig(`IConfigSource` configSource, `String` name, `String` comment = ) | Initializes a new instance of the [Exomia.Configuration.Ini.IniConfig](Exomia.Configuration.Ini#iniconfig) class. | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String[]` | Infos | Gets or sets the infos. | 
| `Dictionary<String, String[]>` | KeyInfos | Gets the key infos. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | AddKeyInternal(`String` key, `String` value, `String` comment, `String[]` infos = null) | Adds a key internal. | 


## `IniConfigSource`

An initialise configuration source. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Ini.IniConfigSource
    : ConfigSourceBase, IConfigSource

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | IniConfigSource() |  | 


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


## `IniParser`

An init file parser.
```csharp
public static class Exomia.Configuration.Ini.IniParser

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ESCAPE_COMMENT | The escape comment. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Merge(`String` fileName, `IniConfigSource` source) | merge a ini file with an existing IniConfigSource. | 
| `void` | Merge(`Stream` stream, `IniConfigSource` source) | merge a ini file with an existing IniConfigSource. | 
| `IniConfigSource` | Parse(`String` fileName) | parse a ini file to a IniConfigSource. | 
| `IniConfigSource` | Parse(`Stream` stream, `String` fileName = ) | parse a ini file to a IniConfigSource. | 
| `IniConfigSource` | Parse(`Stream` stream, `IniConfigSource` source = null, `String` fileName = ) | parse a ini file to a IniConfigSource. | 


