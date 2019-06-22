# <code>IniConfig</code>

An initialise configuration. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Ini.IniConfig
    : ConfigBase, IConfig

```

## Constructors

<details><summary><code>.ctor</code> IniConfig(<code>IConfigSource</code> configSource, <code>String</code> name, <code>String</code> comment = )</summary><h3>Summary:</h3><p>Initializes a new instance of the <a href="Exomia.Configuration.Ini#iniconfig">Exomia.Configuration.Ini.IniConfig</a> class.</p><h3>Parameter:</h3><p><ul><li><code>configSource</code> - The configuration source.</li><li><code>name</code> - The name.</li><li><code>comment</code> - (Optional) The comment.</li></ul></p><hr /></details>

___
## Properties

<details><summary><code>String[]</code> Infos</summary><h3>Summary:</h3><p>Gets or sets the infos.</p><hr /></details>
<details><summary><code>Dictionary<String, String[]></code> KeyInfos</summary><h3>Summary:</h3><p>Gets the key infos.</p><hr /></details>

___
## Methods

<details><summary><code>void</code> AddKeyInternal(<code>String</code> key, <code>String</code> value, <code>String</code> comment, <code>String[]</code> infos = null)</summary><h3>Summary:</h3><p>Adds a key internal.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - The key.</li><li><code>value</code> - The value.</li><li><code>comment</code> - The comment.</li><li><code>infos</code> - (Optional) The infos.</li></ul></p><hr /></details>

___
# <code>IniConfigSource</code>

An initialise configuration source. This class cannot be inherited.
```csharp
public class Exomia.Configuration.Ini.IniConfigSource
    : ConfigSourceBase, IConfigSource

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> IniConfigSource()<br /></dl>

___
## Properties

<details><summary><code>String</code> SaveFileName</summary><h3>Summary:</h3><p>Gets or sets the filename of the save file.</p><hr /></details>

___
## Methods

<details><summary><code>IConfig</code> CreateConfig(<code>String</code> section, <code>String</code> comment)</summary><h3>Summary:</h3><p>creates a new IConfig.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li><li><code>comment</code> - comment.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnReload()</summary><h3>Summary:</h3><p>called than IConfigSource reloaded.</p><hr /></details>
<details><summary><code>void</code> OnSave()</summary><h3>Summary:</h3><p>called than IConfigSource saved.</p><hr /></details>

___
# <code>IniParser</code>

An init file parser.
```csharp
public static class Exomia.Configuration.Ini.IniParser

```

## Static Fields

<details><summary><code>String</code> ESCAPE_COMMENT</summary><h3>Summary:</h3><p>The escape comment.</p><hr /></details>

___
## Static Methods

<details><summary><code>void</code> Merge(<code>String</code> fileName, <code>IniConfigSource</code> source)</summary><h3>Summary:</h3><p>merge a ini file with an existing IniConfigSource.</p><h3>Parameter:</h3><p><ul><li><code>fileName</code> - fileName.</li><li><code>source</code> - source.</li></ul></p><hr /></details>
<details><summary><code>void</code> Merge(<code>Stream</code> stream, <code>IniConfigSource</code> source)</summary><h3>Summary:</h3><p>merge a ini file stream with an existing IniConfigSource.</p><h3>Parameter:</h3><p><ul><li><code>stream</code> - stream.</li><li><code>source</code> - source.</li></ul></p><hr /></details>
<details><summary><code>IniConfigSource</code> Parse(<code>String</code> fileName)</summary><h3>Summary:</h3><p>parse a ini file to a IniConfigSource.</p><h3>Parameter:</h3><p><ul><li><code>fileName</code> - fileName.</li></ul></p><hr /></details>
<details><summary><code>IniConfigSource</code> Parse(<code>Stream</code> stream, <code>String</code> fileName = )</summary><h3>Summary:</h3><p>parse a ini file to a IniConfigSource.</p><h3>Parameter:</h3><p><ul><li><code>stream</code> - stream.</li><li><code>fileName</code> - (Optional) fileName.</li></ul></p><hr /></details>
<details><summary><code>IniConfigSource</code> Parse(<code>Stream</code> stream, <code>IniConfigSource</code> source = null, <code>String</code> fileName = )</summary><h3>Summary:</h3><p>parse a ini file to a IniConfigSource.</p><h3>Parameter:</h3><p><ul><li><code>stream</code> - stream.</li><li><code>source</code> - (Optional) source.</li><li><code>fileName</code> - (Optional) fileName.</li></ul></p><hr /></details>

___
