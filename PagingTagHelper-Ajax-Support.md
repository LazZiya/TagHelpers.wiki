## THIS PAGE IS STILL NOT FINISHED!!!

> Starting from `LazZiya.TagHelpers v4.0` ajax support is included with `PagingTagHelper`.

### Requirements

In order to have a paging control with ajax support, we must provide:
- A partial view for the items including the paging control
- A handler to process ajax call
- A div with specified id in and reference to ajax scripts in the main page 

### Ajax attributes for paging control
All ajax attributes are defined with `ajax-*` in the paging control

````html
<paging page-no="Model.PageNo"
        page-size="Model.PageSize"
        total-records="Model.TotalRecords"
        ajax="true"
        ajax-update="#items"
        ajax-url="/?handler=ItemsList">
</paging>
````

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