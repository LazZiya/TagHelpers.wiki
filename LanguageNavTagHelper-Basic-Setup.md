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