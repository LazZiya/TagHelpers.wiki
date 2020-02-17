> All language navigation taghelper attributes are optional.

| Html attribute | type | default value | description |
|---|---|---|---|
| `culture-key-name` | `string` | `culture` | The route data or query string key name for culture value |
| `supported-cultures` | `string` |  | Manually specify a list of supported cultures. e.g. "en,tr,ar" |
| `language-label` | Enum of type [`LanguageLabel`][1] | `LanguageLabel.EnglishName` | The displayed text for each language in the dropdown. Possible values: `Name`, `DisplayName`, `EnglishName`, `NativeName`, `TwoLetterISOLanguageName` |
| `redirect-to` | Enum of type [`RedirectTo`][2] | `RedirectTo.SamePage` | On language change specify the place to redirect to. Possible values: `HomePage`, `SamePage`, `SamePageNoQueryString` |
| `home-page-name` | `string` | `Index` | Default name used for home page. |
| `render-mode` | Enum of type [`RenderMode`][3] | `RenderMode.Bootstrap` | Render a bootstrap dropdown or a classic `<select>` dropdown. Possible values: `Bootstrap`, `Classic`. |


[1]:https://github.com/LazZiya/TagHelpers/blob/master/LazZiya.TagHelpers/LanguageNavModels.cs#L6
[2]:https://github.com/LazZiya/TagHelpers/blob/master/LazZiya.TagHelpers/LanguageNavModels.cs#L37
[3]:https://github.com/LazZiya/TagHelpers/blob/master/LazZiya.TagHelpers/LanguageNavModels.cs#L60