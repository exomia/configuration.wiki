# <code>ConfigBase</code>

A configuration base.
```csharp
public abstract class Exomia.Configuration.ConfigBase
    : IConfig

```

## Constructors

<details><summary><code>.ctor</code> ConfigBase(<code>IConfigSource</code> configSource, <code>String</code> name, <code>String</code> comment = )</summary><h3>Summary:</h3><p>ConfigBase constructor.</p><h3>Parameter:</h3><p><ul><li><code>configSource</code> - The configuration source.</li><li><code>name</code> - The name.</li><li><code>comment</code> - (Optional) new comment.</li></ul></p><hr /></details>

___
## Fields

<details><summary><code>String</code> _comment</summary><h3>Summary:</h3><p>The comment.</p><hr /></details>
<details><summary><code>IConfigSource</code> _configSource</summary><h3>Summary:</h3><p>The configuration source.</p><hr /></details>
<details><summary><code>String</code> _name</summary><h3>Summary:</h3><p>The name.</p><hr /></details>

___
## Properties

<details><summary><code>String</code> Comment</summary><h3>Summary:</h3><p>return the comment of the config section.</p><hr /></details>
<details><summary><code>IConfigSource</code> ConfigSource</summary><h3>Summary:</h3><p>return the IConfigSource parent.</p><hr /></details>
<details><summary><code>String</code> Item</summary><h3>Summary:</h3><p>get or set a value with the key in the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>IEnumerable<String></code> Keys</summary><h3>Summary:</h3><p>get all keys in the config.</p><hr /></details>
<details><summary><code>String</code> Name</summary><h3>Summary:</h3><p>return the name of the config section.</p><hr /></details>
<details><summary><code>Dictionary<String, ValueCommentPair></code> VcPairs</summary><h3>Summary:</h3><p>Gets the vc pairs.</p><hr /></details>

___
## Events

<details><summary><code>ConfigKeyEventHandler</code> KeyRemoved</summary><h3>Summary:</h3><p>Occurs when Key Removed.</p><hr /></details>
<details><summary><code>ConfigKeyEventHandler</code> KeySet</summary><h3>Summary:</h3><p>Occurs when Key Set.</p><hr /></details>

___
## Methods

<details><summary><code>Boolean</code> Contains(<code>String</code> key)</summary><h3>Summary:</h3><p>checks if the config contains the given key.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - Key.</li></ul></p><hr /></details>
<details><summary><code>String</code> ExpandValue(<code>String</code> value)</summary><h3>Summary:</h3><p>ExpandValue.</p><h3>Parameter:</h3><p><ul><li><code>value</code> - new value.</li></ul></p><hr /></details>
<details><summary><code>T</code> Get(<code>String</code> key)</summary><h3>Summary:</h3><p>get a value from the given key in the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>T</code> GetExpanded(<code>String</code> key)</summary><h3>Summary:</h3><p>get a value from the given key in the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnKeyRemove(<code>IConfig</code> sender, <code>String</code> key, <code>String</code> value, <code>String</code> comment)</summary><h3>Summary:</h3><p>called than IConfig removes a key.</p><h3>Parameter:</h3><p><ul><li><code>sender</code> - sender.</li><li><code>key</code> - old key.</li><li><code>value</code> - old value.</li><li><code>comment</code> - old comment.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnKeySet(<code>IConfig</code> sender, <code>String</code> key, <code>String</code> value, <code>String</code> comment)</summary><h3>Summary:</h3><p>called than IConfig set a key.</p><h3>Parameter:</h3><p><ul><li><code>sender</code> - IConfig.</li><li><code>key</code> - new key.</li><li><code>value</code> - new value.</li><li><code>comment</code> - new comment.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> Remove(<code>String</code> key)</summary><h3>Summary:</h3><p>removes a given key from the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>void</code> Set(<code>String</code> key, <code>T</code> value, <code>String</code> comment = )</summary><h3>Summary:</h3><p>set a key - value pair in the config if a key already exists it will be overwritten.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>value</code> - value.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>
<details><summary><code>void</code> SetExpanded(<code>String</code> key, <code>String</code> format, <code>String</code> comment, <code>String[]</code> keys)</summary><h3>Summary:</h3><p>set a key - value pair in the config if a key already exists it will be overwritten.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>format</code> - format.</li><li><code>comment</code> - comment.</li><li><code>keys</code> - keys.</li></ul></p><hr /></details>
<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>String</code> ToString()<br /></dl>
<details><summary><code>Boolean</code> TryGet(<code>String</code> key, <code>T&</code> outValue)</summary><h3>Summary:</h3><p>try to get a value from the given key in the config if the key does not exists false will  be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>outValue</code> - [out] out value.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TryGetExpanded(<code>String</code> key, <code>T&</code> outValue)</summary><h3>Summary:</h3><p>try to get a value from the given key in the config if the key does not exists false will  be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>outValue</code> - [out] out value.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TryRemove(<code>String</code> key)</summary><h3>Summary:</h3><p>tries to removes a given key from the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TrySet(<code>String</code> key, <code>T</code> value, <code>String</code> comment = )</summary><h3>Summary:</h3><p>try to set a new key - value pair in the config if a key all ready exists nothing happen  and false will be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>value</code> - value.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TrySetExpanded(<code>String</code> key, <code>String</code> format, <code>String</code> comment, <code>String[]</code> keys)</summary><h3>Summary:</h3><p>try to set a new key - value pair in the config if a key all ready exists nothing happen  and false will be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>format</code> - format.</li><li><code>comment</code> - comment.</li><li><code>keys</code> - keys.</li></ul></p><hr /></details>

___
# <code>ConfigSourceBase</code>

A configuration source base.
```csharp
public abstract class Exomia.Configuration.ConfigSourceBase
    : IConfigSource

```

## Constructors

<dl>&nbsp;&nbsp;&nbsp;&nbsp;<code>.ctor</code> ConfigSourceBase()<br /></dl>

___
## Fields

<details><summary><code>Dictionary<String, IConfig></code> _configs</summary><h3>Summary:</h3><p>The configs.</p><hr /></details>

___
## Properties

<details><summary><code>IConfig</code> Item</summary><h3>Summary:</h3><p>returns a IConfig from a given section.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li></ul></p><hr /></details>

___
## Events

<details><summary><code>ConfigSourceEventHandler</code> Reloaded</summary><h3>Summary:</h3><p>Occurs when Reloaded.</p><hr /></details>
<details><summary><code>ConfigSourceEventHandler</code> Saved</summary><h3>Summary:</h3><p>Occurs when Saved.</p><hr /></details>

___
## Methods

<details><summary><code>IConfig</code> Add(<code>String</code> section, <code>String</code> comment = )</summary><h3>Summary:</h3><p>adds a new config to the config source.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>
<details><summary><code>IConfig</code> CreateConfig(<code>String</code> section, <code>String</code> comment)</summary><h3>Summary:</h3><p>creates a new IConfig.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li><li><code>comment</code> - comment.</li></ul></p><hr /></details>
<details><summary><code>IConfig</code> Get(<code>String</code> section)</summary><h3>Summary:</h3><p>returns a IConfig from a given section.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li></ul></p><hr /></details>
<details><summary><code>IEnumerable<IConfig></code> GetConfigs()</summary><h3>Summary:</h3><p>gets all configs in the config source.</p><hr /></details>
<details><summary><code>void</code> Merge(<code>IConfigSource</code> source)</summary><h3>Summary:</h3><p>merge all configs from the given config source into current one.</p><h3>Parameter:</h3><p><ul><li><code>source</code> - Config source.</li></ul></p><hr /></details>
<details><summary><code>void</code> OnReload()</summary><h3>Summary:</h3><p>called than IConfigSource reloaded.</p><hr /></details>
<details><summary><code>void</code> OnSave()</summary><h3>Summary:</h3><p>called than IConfigSource saved.</p><hr /></details>
<details><summary><code>void</code> Reload()</summary><h3>Summary:</h3><p>reloads the config source Merged config sources will be lost.</p><hr /></details>
<details><summary><code>void</code> Save()</summary><h3>Summary:</h3><p>saves the current config source.</p><hr /></details>
<details><summary><code>Boolean</code> TryGet(<code>String</code> section, <code>IConfig&</code> config)</summary><h3>Summary:</h3><p>try to get a config from the given section in the config source if the section does not  exists false will be returned.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li><li><code>config</code> - [out] out config.</li></ul></p><hr /></details>

___
# <code>IConfig</code>

Interface for configuration.
```csharp
public interface Exomia.Configuration.IConfig

```

## Properties

<details><summary><code>String</code> Comment</summary><h3>Summary:</h3><p>return the comment of the config section.</p><hr /></details>
<details><summary><code>IConfigSource</code> ConfigSource</summary><h3>Summary:</h3><p>return the IConfigSource parent.</p><hr /></details>
<details><summary><code>String</code> Item</summary><h3>Summary:</h3><p>get or set a value with the key in the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>IEnumerable<String></code> Keys</summary><h3>Summary:</h3><p>get all keys in the config.</p><hr /></details>
<details><summary><code>String</code> Name</summary><h3>Summary:</h3><p>return the name of the config section.</p><hr /></details>

___
## Events

<details><summary><code>ConfigKeyEventHandler</code> KeyRemoved</summary><h3>Summary:</h3><p>called than the IConfig remove a key.</p><hr /></details>
<details><summary><code>ConfigKeyEventHandler</code> KeySet</summary><h3>Summary:</h3><p>called than the IConfig set a key.</p><hr /></details>

___
## Methods

<details><summary><code>Boolean</code> Contains(<code>String</code> key)</summary><h3>Summary:</h3><p>checks if the config contains the given key.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - Key.</li></ul></p><hr /></details>
<details><summary><code>T</code> Get(<code>String</code> key)</summary><h3>Summary:</h3><p>get a value from the given key in the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>T</code> GetExpanded(<code>String</code> key)</summary><h3>Summary:</h3><p>get a value from the given key in the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> Remove(<code>String</code> key)</summary><h3>Summary:</h3><p>removes a given key from the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>void</code> Set(<code>String</code> key, <code>T</code> value, <code>String</code> comment = )</summary><h3>Summary:</h3><p>set a key - value pair in the config if a key already exists it will be overwritten.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>value</code> - value.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>
<details><summary><code>void</code> SetExpanded(<code>String</code> key, <code>String</code> format, <code>String</code> comment, <code>String[]</code> keys)</summary><h3>Summary:</h3><p>set a key - value pair in the config if a key already exists it will be overwritten.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>format</code> - format.</li><li><code>comment</code> - comment.</li><li><code>keys</code> - keys.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TryGet(<code>String</code> key, <code>T&</code> outValue)</summary><h3>Summary:</h3><p>try to get a value from the given key in the config if the key does not exists false will  be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>outValue</code> - [out] out value.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TryGetExpanded(<code>String</code> key, <code>T&</code> outValue)</summary><h3>Summary:</h3><p>try to get a value from the given key in the config if the key does not exists false will  be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>outValue</code> - [out] out value.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TryRemove(<code>String</code> key)</summary><h3>Summary:</h3><p>tries to removes a given key from the config.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TrySet(<code>String</code> key, <code>T</code> value, <code>String</code> comment = )</summary><h3>Summary:</h3><p>try to set a new key - value pair in the config if a key all ready exists nothing happen  and false will be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>value</code> - value.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>
<details><summary><code>Boolean</code> TrySetExpanded(<code>String</code> key, <code>String</code> format, <code>String</code> comment, <code>String[]</code> keys)</summary><h3>Summary:</h3><p>try to set a new key - value pair in the config if a key all ready exists nothing happen  and false will be returned.</p><h3>Parameter:</h3><p><ul><li><code>key</code> - key.</li><li><code>format</code> - format.</li><li><code>comment</code> - comment.</li><li><code>keys</code> - keys.</li></ul></p><hr /></details>

___
# <code>IConfigSource</code>

Interface for configuration source.
```csharp
public interface Exomia.Configuration.IConfigSource

```

## Properties

<details><summary><code>IConfig</code> Item</summary><h3>Summary:</h3><p>returns a IConfig from a given section.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li></ul></p><hr /></details>

___
## Events

<details><summary><code>ConfigSourceEventHandler</code> Reloaded</summary><h3>Summary:</h3><p>called than the IConfigSource is reloaded.</p><hr /></details>
<details><summary><code>ConfigSourceEventHandler</code> Saved</summary><h3>Summary:</h3><p>called than the IConfigSource is saved.</p><hr /></details>

___
## Methods

<details><summary><code>IConfig</code> Add(<code>String</code> section, <code>String</code> comment = )</summary><h3>Summary:</h3><p>adds a new config to the config source.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li><li><code>comment</code> - (Optional) comment.</li></ul></p><hr /></details>
<details><summary><code>IConfig</code> Get(<code>String</code> section)</summary><h3>Summary:</h3><p>returns a IConfig from a given section.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li></ul></p><hr /></details>
<details><summary><code>IEnumerable<IConfig></code> GetConfigs()</summary><h3>Summary:</h3><p>gets all configs in the config source.</p><hr /></details>
<details><summary><code>void</code> Merge(<code>IConfigSource</code> source)</summary><h3>Summary:</h3><p>merge all configs from the given config source into current one.</p><h3>Parameter:</h3><p><ul><li><code>source</code> - Config source.</li></ul></p><hr /></details>
<details><summary><code>void</code> Reload()</summary><h3>Summary:</h3><p>reloads the config source Merged config sources will be lost.</p><hr /></details>
<details><summary><code>void</code> Save()</summary><h3>Summary:</h3><p>saves the current config source.</p><hr /></details>
<details><summary><code>Boolean</code> TryGet(<code>String</code> section, <code>IConfig&</code> config)</summary><h3>Summary:</h3><p>try to get a config from the given section in the config source if the section does not  exists false will be returned.</p><h3>Parameter:</h3><p><ul><li><code>section</code> - section.</li><li><code>config</code> - [out] out config.</li></ul></p><hr /></details>

___
