Add a language navigation that lists all supported languages automatically.

### How to use: 
Add `LazZiya.TagHelpers` to _ _viewImports.cshtml_
````razor
@addTagHelper *, LazZiya.TagHelpers
````

Add the language navigation to the _ _layout.cshtml_ :
````html
<language-nav></language-nav>
````

Output:
...