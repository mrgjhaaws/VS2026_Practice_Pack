# Slide 24/32: ASP.NET Core MVC

Controller request लेता है और View लौटाता है।

### Slide content

```text
Template: ASP.NET Core Web App (Model-View-Controller)
Request → Controller → Model → View → Response
CODE:
public class HelloController : Controller
{
    public IActionResult Index() => View();
}
View: Views/Hello/Index.cshtml
```

**Pro Tip:** Controller पतला रखो।

**Practice folder:** `practice/S24_MvcHello`

### Practice

F5 चलाकर address के आगे /Hello लगाओ।

### Answer

"Hello from MVC" दिखेगा।
