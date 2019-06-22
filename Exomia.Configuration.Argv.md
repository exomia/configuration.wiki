# <code>ArgvConfig</code>

An argv configuration. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Argv.ArgvConfig
    : ConfigBase, IConfig

```

## Constructors

<details><summary><code>.ctor</code> ArgvConfig(<code>IConfigSource</code> configSource, <code>String</code> name, <code>String</code> comment = )</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Configuration.Argv#argvconfig">Exomia.Configuration.Argv.ArgvConfig</a> class.</p><h3>Parameter:</h3><p><ul><li><code>configSource</code> - The configuration source.</li><li><code>name</code> - The name.</li><li><code>comment</code> - (Optional) The comment.</li></ul></p><hr /></details>

___
# <code>ArgvConfigSource</code>

An argv configuration source. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Argv.ArgvConfigSource
    : ConfigSourceBase, IConfigSource

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> ArgvConfigSource()<br /></dl>

___
## Methods

<details><summary><code>IConfig</code> CreateConfig(<code>String</code> section, <code>String</code> comment)</summary><h3>Summary:</h3><p>creates a new IConfig.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li><li><code>comment</code> - comment.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnReload()</summary><h3>Summary:</h3><p>called than IConfigSource reloaded.</p><hr /></details>
<details><summary><code>void</code> OnSave()</summary><h3>Summary:</h3><p>called than IConfigSource saved.</p><hr /></details>

___
# <code>ArgvParser</code>

An argv parser.
```csharp
public static class Exomia.Configuration.Argv.ArgvParser

```

## Static Fields

<details><summary><code>String</code> ESCAPE_COMMENT</summary><h3>Summary:</h3><p>The escape comment.</p><hr /></details>

___
## Static Methods

<details><summary><code>void</code> Merge(<code>ArgvConfigSource</code> source, <code>String[]</code> argv, <code>Int32</code> startIndex, <code>String</code> section, <code>String</code> comment = )</summary><h3>Summary:</h3><p>merge a command line with an existing ArgvConfigSource.</p><h3>Parameter:</h3><p><ul><li><code>source</code> - source.</li><li><code>argv</code> - command line args.</li><li><code>startIndex</code> - start index.</li><li><code>section</code> - section.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>
<details><summary><code>ArgvConfigSource</code> Parse(<code>String[]</code> argv, <code>Int32</code> startIndex, <code>String</code> section, <code>String</code> comment = )</summary><h3>Summary:</h3><p>parse a command line to a ArgvConfigSource.</p><h3>Parameter:</h3><p><ul><li><code>argv</code> - command line args.</li><li><code>startIndex</code> - start index.</li><li><code>section</code> - section.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>

___
