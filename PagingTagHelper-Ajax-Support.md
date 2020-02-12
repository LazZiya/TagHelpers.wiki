# Paging with Ajax support

> Starting from `LazZiya.TagHelpers v4.0` ajax support is included with `PagingTagHelper`.

## Quick navigation
- [Required attributes](#required-attributes)
- [Optional attributes](#optional-attributes)
- [Ajax Requirements](#requirements)
- [Basic sample](#basic-sample)

### Required attributes
| Html attribute name | Json attribute | Value type | Default value | Description |
|:---|:---|:---|:---|:---|
| `ajax` | - | `bool` | `false` | Enable/disable ajax support |
| `ajax-update` | - | `string` |   | The ID of the DOM element to update by using the response from the server. |
| `ajax-url` | - | `string` |   | The URL to make the request to. |
| | | | | [Goto top](#quick-navigation) |

### Optional attributes
| Html attribute name | Json attribute | Value type | Default value | Description |
|:---|:---|:---|:---|:---|
| `ajax-loading` | - | `string` | `#loading-spinner` | The id attribute of an HTML element that is displayed while the Ajax function is loading. `PagingTagHelper` will create one by default. |
| `ajax-loading-duration` | - | `int` | `0` | A value, in milliseconds, that controls the duration of the animation when showing or hiding the loading element. |
| `ajax-mode` | - | `string` | `replace` | The mode that specifies how to insert the response into the target DOM element. Valid values are `before`, `after` and `replace`. Currently only `replace` mode provides the best functionality. |
| `ajax-confirm` | - | `string` |   | The message to display in a confirmation window before a request is submitted. |
| `ajax-begin` | - | `string` |   | The name of the JavaScript function to call immediately before the page is updated. |
| `ajax-complete` | - | `string` |   | The JavaScript function to call when response data has been instantiated but before 
| `ajax-success` | - | `string` |   | The JavaScript function to call after the page is successfully updated. |
| `ajax-failure` | - | `string` |   | The JavaScript function to call if the page update fails. |
| <img width="450" /> | | | | [Goto top](#quick-navigation) |


### Ajax Requirements

In order to have a paging control with ajax support, we must provide:
- A partial view for the items including the paging control
- A handler to process ajax call
- A div with specified id in and reference to ajax scripts in the main page 

### Basic sample

Before we add ajax attributes to the paging control, we have to do some infrastructure setup to add ajax support to the page.

1- Create a partial view to render the items list with the paging control. For example `_itemsList.cshtml`

````razor
<!-- _itemsListPartial.cshtml -->

@model IndexModel

<table class="table table-stripped>
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
        </tr>
    </thead>

    <tbody>
        @if(Model.TotalRecords == 0)
        {
            <td colspan="2">No records!</td>    
        }
        else
        {
            foreach(var item in Model.Items)
            {
                <td>@item.ID</td>
                <td>@item.Name</td>
            }
        }
    </tbody>

    <tfoot>
        <tr>
            <td colspan="2">
                <!-- paging control -->
                <paging page-no="Model.PageNo"
                        page-size="Model.PageSize"
                        total-records="Model.TotalRecords"
                        ajax="true"
                        ajax-update="#items"
                        ajax-url="?/handler=ItemsList">
                </paging>
            </td>
        </tr>
    </tfoot>
</table>
````

2- Add the target div to be updated to the page e.g. `Index.cshtml`, and put the partial view inside it _required for the initial request_:

````html
<!-- Index.cshtml -->

<div id="items">
    <partial name="_itemsListPartial.cshtml" />
</div>
````

3- Add ajax scripts

````html
@section Scripts
{
    <script .../>
}
````


4- Create the handler that will process the ajax request in `Index.cshtml.cs`

````cs
public IndexModel : PageModel
{
    // Page number
    [BindPropery(SupportsGet = true)]
    public int P { get; set; } = 1;

    // Page size
    [BindPropery(SupportsGet = true)]
    public int S { get; set; } = 10;

    // Total records
    public int TotalRecords { get; set; } = 0;

    public ICollection<Item> Items { get; set; }

    private readonly AppContext _context;
    public IndexModel(AppContext context)
    {
        _context = context;
    }

    public void OnGet()
    {
        ItemsList();
    }

    public IActionResult OnGetItemsList()
    {
        TotalRecords = _context.Set<Item>().AsNoTracking().Count();

        Items = _context.Set<Item>().AsNoTracking()
                        .OrderBy(x => x.Name)
                        .Skip((P-1)*S)
                        .Take(S)
                        .ToList();

        ViewBag = this.ViewBag...
        return ....
    }
}
````