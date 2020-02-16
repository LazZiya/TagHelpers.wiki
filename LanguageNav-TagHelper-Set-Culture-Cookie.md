To easily create a language navigation dropdown for changing the culture you can use [`LanguageNavTagHelper`][1].

Add the taghelpers to `_ViewImports.cshtml` :
````html
@addTagHelper *, LazZiya.TagHelpers
````

Add the language dropdown to `_Layout.cshtml` or any other place you want:
````html
<language-nav></language-nav>
````

Set the culture cookie on language change:
````cs
<language-nav cookie-handler-url="@Url.Page("/Index", "SetCultureCookie", new { area="" })"></language-nav>
````

Create cookie handler in `Index.cshtml.cs`, both parameters are provided automatically by `language-nav` taghelper
````cs
// Add required namespaces
using Microsoft.AspNetCode.Localization;
using Microsft.AspNetCore.Http;

/// <summary>
/// Set culture cookie value
/// </summary>
/// <param name="cltr">Culture name</param>
/// <param name="returnUrl">The url to return to after setting the cookie</param>
public IActionResult(string cltr, string returnUrl)
{
    Response.Cookies.Append(
        CookieRequestCultureProvider.DefaultCookieName,
        CookieRequestCultureProvider.MakeCookieValue(new RequestCulture(cltr)),
        new CookieOptions { Expires = DateTimeOffset.UtcNow.AddYears(1) }
    );

    return LocalRedirect(returnUrl);
}
````
For more details see [`LazZiya.TagHelpers`][6], [demo page][3], [github repository][4] and [article][5].

[1]:https://github.com/LazZiya/TagHelpers/blob/master/LazZiya.TagHelpers/LanguageNavTagHelper.cs
[2]:https://www.nuget.org/packages/LazZiya.TagHelpers/
[3]:http://demo.ziyad.info/en/LanguageNav
[4]:https://github.com/lazziya/taghelpers
[5]:http://www.ziyad.info/en/articles/14-Creating_Language_Dropdown_Navigation
[6]:https://github.com/LazZiya/TagHelpers/wiki