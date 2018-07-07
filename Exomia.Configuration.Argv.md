## `ArgvConfig`

```csharp
public class Exomia.Configuration.Argv.ArgvConfig
    : ConfigBase, IConfig

```

## `ArgvConfigSource`

```csharp
public class Exomia.Configuration.Argv.ArgvConfigSource
    : ConfigSourceBase, IConfigSource

```

## `ArgvParser`

ArgvParser class
```csharp
public static class Exomia.Configuration.Argv.ArgvParser

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Merge(`ArgvConfigSource` source, `String[]` argv, `Int32` startIndex, `String` section, `String` comment = ) | merge a command line with an existing ArgvConfigSource | 
| `ArgvConfigSource` | Parse(`String[]` argv, `Int32` startIndex, `String` section, `String` comment = ) | parse a command line to a ArgvConfigSource | 


