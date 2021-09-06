# LanguageInfo
Contains language information.

```csharp
public sealed class LanguageInfo<TLangCode, GCollectionCode, KTextCode>
```

## Examples
```csharp
LanguageInfo<string, string, int> languageEn = new("en", new()
{
    {"Home", new()
    {
        { 0, "Hello" },
        { 1, "Wellcome" }
    }}
});
```

## Constructors
```csharp
public LanguageInfo([NotNull] TLangCode langCode, TextBookCollection<GCollectionCode, KTextCode> textBookCollection = null)
```

## Properties
| Name | Description  |
|------|--------------|
| langCode | Identifies the language by a unique code for each one. |
| textBookCollection | Contains language strings collections. |