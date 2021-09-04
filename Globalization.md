# Globalization
Management strings in ```LanguageInfo<TLangCode, KTextCode>```.

```csharp
public partial class Globalization<TLangCode, GCollectionCode, KTextCode>
```

> The types used in ```LanguageInfo<TLangCode, KTextCode>``` must be the same here.

## Exemples

```csharp
LanguageInfo<string, string, int> languagePtBr = new("pt_br");
languagePtBr.textBookCollection = new();
languagePtBr.textBookCollection.Add("Home", new()
{
    {0, "Olá"},
    {1, "Seja Bem-Vindo"}
});

LanguageInfo<string, string, int> languageEn = new("en", new()
{
    {"Home", new()
    {
        { 0, "Hello" },
        { 1, "Wellcome" }
    }}
});

Globalization<string, string, int> globalization = 
    new(new() {languagePtBr, languageEn}, "pt_br");
```

## Constructors
```csharp
public Globalization([NotNull] List<LanguageInfo<TLangCode, GCollectionCode, KTextCode>> languagesInfo, [NotNull] TLangCode langCodeNow)
```

## Properties
| Name       | Description                        |
|------------|------------------------------------|
| hasStarted | Get the state of the ```Globalization``` |

## Methods
| Name       | Description                        |
|------------|------------------------------------|
| SetText(GCollectionCode collectionCode, KTextCode key) | Set the text according to the current language. Must be used in ```LangTextObserver``` event.|
| UpdateLang(TLangCode newLangCode) | Switch from one language to another and update all strings in ```LangTextObserver``` event. |
| StartGlobalization() | Set all strings in ```LangTextObserverCall``` for the first time. |
| SyncStrings() | Call ```LangTextObserver``` to synchronize all strings with current language. |
| GetGlobalizationInstance() | Get the global instance of ```Globalization``` |
| SetGlobalizationInstance(Globalization<TLangCode, GCollectionCode, KTextCode> globalization) | Set the global instance of ```Globalization```. |
| Clone() | Creates a shallow copy of the current System.Object. |
| Clear() | Return ```globalizationInstance``` to null. |

## Events
| Name       | Description                        |
|------------|------------------------------------|
| LangTextObserver | This event is executed every time the language is changed, ```StartGlobalization``` or ```SyncStrings``` is called, updating all strings. |