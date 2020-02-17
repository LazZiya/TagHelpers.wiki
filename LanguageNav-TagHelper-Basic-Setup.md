Add a language navigation that lists all supported languages automatically.

### How to use: 
Add `LazZiya.TagHelpers` to __viewImports.cshtml_
````razor
@addTagHelper *, LazZiya.TagHelpers
````

Add the language navigation to the __layout.cshtml_ or any other page:
````html
<language-nav></language-nav>
````

Output:
...

Basically, this is enough to create a language dropdown that is able to switch the culture and set new culture value in the url. But to save the current culture value in a cookie as well, we need two additional steps. See [Culture cookie][1] for further details.

### Change redirect to url
By default language tag helper will redirect to the home page on culture change. But we can specify different url to redirect to:
````html
<language-nav redirect-to-url="@(Url.Page("/Index", new { culture="{0}" }))">
</language-nav>
````

### Show country flags
If you have country specific content and not culture specific, it is recommended to use cultures that are specific to that country. 

E.g. if we have our cultures like: "tr-tr", "ar-sy", and "en-us" we can use flags beside each culture name in the dropdown. But if our cultures are not country specific "en", "tr" and "ar" so flags will not shown.

````html
<language-nav flags="true"></language-nav>
````

The `culture` value must be specified as a placeholder "{0}" in the dictionary of route values, and the tag helper will take care of replacing it with the relevant culture name.

[1]:https://github.com/LazZiya/TagHelpers/wiki/LanguageNav-TagHelper-Set-Culture-Cookie