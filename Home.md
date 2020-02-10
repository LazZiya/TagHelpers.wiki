# LazZiya.TagHelpers

## What is it?
A collection of useful TagHelpers for any ASP.NET Core project.

## Installation :

Install via nuget package manager:
````
Install-Package LazZiya.TagHelpers
````

Then add to _ViewImports.cshtml:
````razor
@addTagHelper *, LazZiya.TagHelpers
````

## Contents
- PagingTagHelper
- AlertTagHelper
- LanguageNavTagHelper
- LocalizationValidationScriptsTagHelper

### PagingTagHelper :
Create a pagination control _styled with bootstrap 4.x_ using simple html tag.

````html
<paging page-no="Model.PageNo" 
        page-size="Model.PageSize"
        total-records="Model.TotalRecords">
</paging>
````

### AlertTagHelper :
Create bootstrap alerts using very simple html tag.

````html
<alert-success>
    My alert text ...
</alert>
````
### LanguageNavTagHelper :
Create a language dropdown navigation for websites. Supported cultures will be used to create the navigation items.

````html
<language-nav></language-nav>
````

### - LocalizationValidationScriptsTagHelper :
Add all client side scripts that are required for validating localized inputs like decimal numbers, dates, ..etc.
````html
<localization-validation-scripts></localization-validation-scripts>
````

## Live demos:
http://demo.ziyad.info/en/