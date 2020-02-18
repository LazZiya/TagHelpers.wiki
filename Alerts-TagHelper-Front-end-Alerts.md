### Setup
Install nuget package
````
Install-Package LazZiya.TagHelpers
````

Add taghelpers in __ViewImports.cshtml_
````razor
@addTagHelper *, LazZiya.TagHelpers
````
### Basic usage
Create bootstrap 4.x themed alerts with simple html tag.

````html
<alert-primary>
 This is a primary alert from the front end.
</alert-primary>
````

Output:
...

### Un-dismissable alert
Use `dismissable` attribute to remove the alert closing button. 
````html
<alert-info dismissable="false">
 This an alert that can't be dismissed!
</alert-info>
```` 

### Alert header
Add alert header using `alert-heading` attribute
````html
<alert-warning alert-heading="Warning!">
 This is a warning alert with header.
</alert-warning>
````

### Html content
It is possible to use html content inside the alert body.
````html
<alert-danger>
 <h3>Danger alert</h3>
 <p>This is a danger alert with html content.</p>
 <hr />
 <p class="text-light">Use your creativity to style the content as you wish.</p>
</alert-danger>
````

### All alerts
````html
<alert-primary>
<alert-secondary>
<alert-success>
<alert-info>
<alert-warning>
<alert-danger>
<alert-light>
<alert-dark>
````

See samples in the [demo page][1].

[1]:http://demo.ziyad.info/en/alerts