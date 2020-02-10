In order to have a clean html code, all settings can be saved in `appSettings.json` file. Then we need to provide only the settings identifier to the paging taghelper.

````html
<paging page-no="Model.PageNo"
        page-size="Model.PageSize"
        total-records="Model.TotalRecords"
        settings-json="basic">
</paging>
````

Json settings:
````json
{
    "lazziya": {
        "pagingTagHelper": {
            "basic": {
                "show-first-last": true,
                "max-displayed-pages": 7,
                "class-active-aage": "disabled"
              }
        }
    }
}
````

It is also possible to define multiple setting groups, below is a sample of two setting groups `basic` and `custom`
````json
{
    "lazziya": {
        "pagingTagHelper": {
            "basic": {
                "show-first-last": true,
                "max-displayed-pages": 7,
                "class-active-page": "disabled"
              },
              "custom": {
                "show-first-last": true,
                "show-prev-next": true,
                "show-first-numbered-page": true,
                "show-last-numbered-page": true,
                "max-displayed-pages": 2,
                "text-first": "go first",
                "text-last": "go last",
                "text-previous": "one step back",
                "text-next": "one step forward",
                "class-paging-control": "pagination pagination-lg"
              }
        }
    }
}
````

> If the settings group name is `default` it is not necessary to be passed into html tag, it will be applied to all paging taghelpers in the project unless another specific setting name is provided.

A sample json settings with all default options:
````json
{
    "lazziya": {
        "pagingTagHelper": {
          "default": {
            "max-displayed-pages": 10,
            "gap-size": 3,
            "page-size-dropdown-items": "10-25-50",
            "query-string-key-page-no": "p",
            "query-string-key-page-size": "s",
            "show-first-last": true,
            "show-prev-next": true,
            "show-page-size-nav": true,
            "show-total-pages": true,
            "show-total-records": true,
            "show-first-numbered-page": true,
            "show-last-numbered-page": true,
            "text-page-size": "",
            "text-first": "«",
            "text-last": "»",
            "text-previous": "‹",
            "text-next": "›",
            "text-total-pages": "pages",
            "text-total-records": "records",
            "sr-text-first": "First",
            "sr-text-last": "Last",
            "sr-text-previous": "Previous",
            "sr-text-next": "Next",
            "class": "row",
            "class-info-div": "col-1",
            "class-page-size-div": "col-1",
            "class-paging-control-div": "col-10",
            "class-paging-control": "pagination",
            "class-active-page": "active",
            "class-disabled-jumping-button": "disabled",
            "class-total-pages": "badge badge-secondary",
            "class-total-records": "badge badge-info"
          }
        }
    }
}
````