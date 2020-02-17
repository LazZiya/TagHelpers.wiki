To easily create a language navigation dropdown for changing the culture you can use [`LanguageNavTagHelper`][1].

Add the taghelpers to `_ViewImports.cshtml` :
````html
@addTagHelper *, LazZiya.TagHelpers
````

Add the language dropdown to `_Layout.cshtml` or any other place you want:
````html
<language-nav></language-nav>
````
Basically, this is enough to create a language dropdown that is able to switch the culture and set new culture value in the url. But to save the current culture value in a cookie as well, we need two additional steps.

1- Create the handler that will save the culture value to cookie. E.g. create it under `Index.cshtml.cs`:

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

2- Set the culture cookie handler url in the language-nav taghelper:
````html
<language-nav cookie-handler-url="@Url.Page("/Index", "SetCultureCookie", new { area="", cltr="{0}", returnUrl="{1}" })">
</language-nav>
````

The place holders "{0}" and "{1}" will be filled by the tag helper with reference to each listed culture.

For more details see [demo page][3].

[1]:https://github.com/LazZiya/TagHelpers/blob/master/LazZiya.TagHelpers/LanguageNavTagHelper.cs
[2]:https://www.nuget.org/packages/LazZiya.TagHelpers/
[3]:http://demo.ziyad.info/en/LanguageNav