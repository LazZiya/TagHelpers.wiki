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
Create a language dropdown navigation for websites. Languages will be coleted autoamtically from supported cultures list.

````html
<language-nav></language-nav>
````

## Live demos:
http://demo.ziyad.info/en/