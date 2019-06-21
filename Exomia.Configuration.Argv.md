## `ArgvConfig`

An argv configuration. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Argv.ArgvConfig
    : ConfigBase, IConfig

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | ArgvConfig(`IConfigSource` configSource, `String` name, `String` comment = ) | Initializes a new instance of the [Exomia.Configuration.Argv.ArgvConfig](Exomia.Configuration.Argv#argvconfig) class. | 


## `ArgvConfigSource`

An argv configuration source. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Argv.ArgvConfigSource
    : ConfigSourceBase, IConfigSource

```

Constructors

| Type | Name | Summary | 
| --- | --- | --- | 
| `.ctor` | ArgvConfigSource() |  | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IConfig` | CreateConfig(`String` section, `String` comment) | creates a new IConfig. | 
| `void` | OnReload() | called than IConfigSource reloaded. | 
| `void` | OnSave() | called than IConfigSource saved. | 


## `ArgvParser`

An argv parser.
```csharp
public static class Exomia.Configuration.Argv.ArgvParser

```

Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ESCAPE_COMMENT | The escape comment. | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Merge(`ArgvConfigSource` source, `String[]` argv, `Int32` startIndex, `String` section, `String` comment = ) | merge a command line with an existing ArgvConfigSource. | 
| `ArgvConfigSource` | Parse(`String[]` argv, `Int32` startIndex, `String` section, `String` comment = ) | parse a command line to a ArgvConfigSource. | 


