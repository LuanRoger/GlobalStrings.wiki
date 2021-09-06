# TextBookCollection
Collection of strings with an identifier.

```csharp
public sealed class TextBookCollection<GCollectionCode, KTextCode> : IDictionary<GCollectionCode, Dictionary<KTextCode, string>>
```

## Exemples
```csharp
TextBookCollection<int, int> textBookCollection = new();
textBookCollection.Add(1, new()
{
    { 0, "Hello" }
});
            
LanguageInfo<string, int, int> languageInfo = new("en", textBookCollection);
```

## Constructors
```csharp
public TextBookCollection()
```

## Properties
| Name | Description |
|------|-------------|
| Keys | Gets a collection containing the keys of the ```TextBookCollection```. |
| Values | Gets a collection containing the values in the ```TextBookCollection```. |
| Count | Gets the number of key-value pairs contained in the ```TextBookCollection```. |
| IsReadOnly | Get if it is read only. |

## Methods
| Name | Description |
|------|-------------|
| Add(GCollectionCode key, Dictionary<KTextCode, string> value) | Adds the specified key and value to the ```TextBookCollection```. |
| Clear() | Remove all keys and values from the ```TextBookCollection```. |
| Contains(KeyValuePair<GCollectionCode, Dictionary<KTextCode, string>> item) | Determines whether the current ```TextBookCollection``` contains the specified key and value. |
| ContainsKey(GCollectionCode key) | Determines whether the current ```TextBookCollection``` contains the specified key. |
| CopyTo(KeyValuePair<GCollectionCode, Dictionary<KTextCode, string>>[] array, int arrayIndex) | Copies the elements of the ```ICollection``` to an Array, starting at a given Array index. |
| Remove(GCollectionCode key) | Removes the element with the specified key from the ```TextBookCollection``` object.
| TryGetValue(GCollectionCode key, [MaybeNullWhen(false)] out Dictionary<KTextCode, string> value) | Gets the value associated with the specified key.