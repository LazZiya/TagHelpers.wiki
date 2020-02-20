### Default setup
Paging taghelper requires below parameters to render the paging control:

````html
<paging page-no="Model.PageNo"
        page-size="Model.PageSize"
        total-records="Model.TotalRecords">
</paging>
````

Output:

![PagingTagHelper - default](https://github.com/LazZiya/WebXRObjects/blob/master/Shared/Images/LazZiya.TagHelpers/paging-tag-helper-full.PNG)

### Customized setup
PagingTagHelper can be customized using [`html`][1] or [`json`][2] attributes:
![PagingTagHelper - customization](https://github.com/LazZiya/WebXRObjects/blob/master/Shared/Images/LazZiya.TagHelpers/paging-tag-helper-samples.PNG)

[1]:https://github.com/LazZiya/TagHelpers/wiki/Paging-TagHelper-Attributes
[2]:https://github.com/LazZiya/TagHelpers/wiki/Paging-TagHelper-Json-Settings