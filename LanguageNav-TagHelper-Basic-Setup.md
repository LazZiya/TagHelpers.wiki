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

[1]:https://github.com/LazZiya/TagHelpers/wiki/LanguageNav-TagHelper-Set-Culture-Cookie