You can find here some first steps to get how to use this framework.

## Considerations
This framework adds a better Controller layer into the MVC concept. The standard JEE platform provides servlets and JSP, but not the concept of pages that you'll find in any websites.

A "Controller" in this framework is simply a page. A controller could be inherited to encapsulate some mechanics of specific pages, like pages that requires a login from the user. It allow the wrap of generic considerations of your website inside inheritances of pages.

## First step : Install the framework
Please see [this document](Quick Install) to install the framework and setup the project.

## Second step : Create a welcome page
Let's tell you want to create a "welcome" page. Create a new class that extends Controller :

```
@CPath(path = "index.html")
public class WelcomePage extends Controller
{
  @Override
  public void build(Template tpl)
  {
      tpl.display("/WEB-INF/welcome.jsp");
  }
}
```

In the concept of MVC, a Controller is the relation between the view and the model. This defines how the web pages must be computed for the view.

## Create a controller
For instance if you want to manage the webpage index.html, you must create a new controller.

This example creates a `WelcomePage` controller that is mapped to `index.html`, thanks to `CPath` annotation.
Each time the `index.html` page is requested, the system will use this controller to serve the result.

#### Handling Error pages
If you have to handle some error pages (like 404?), you can set a `CError` annotation.

```
@CError(errorCode = "404")
public class ErrorPäge extends Controller
{
  @Override
  public void build(Template tpl)
  {
      // What you want to do.
  }
}
```

#### Constructor
Your controller subclass have to get _ONLY_ the base constructor (without parameters). Prefer not defining any constructor, because in initialization, some methods are not initialized, like `getRequest()` and `getReponse()`.

#### Methods
From a controller, you can access the original `HttpServletRequest` (from the Servlet) by calling `getRequest()`.
By the same way, to get the original `HttpServletResponse` (from the servlet) by calling `getResponse()`.
Note these values are null during initialization.

By this way, you can do everything like inside a `Servlet`, like sessions or be able to forward any response, or send any headers you want.

Also, you get a `getContext()` method that returns a `ServletControllerContext`, allowing to get the state of the `ServletController` behind.

#### Implementation
Each controller subclass must implement the `build(Template)` method.
You can, if needed, throw an exception between these following:
* `BadRequestException`
* `ForbiddenAccessException`
* `InternalErrorException`
* `NotImplementedException`
* `ResourceNotFoundException`
* `TeapotException`
* `TooManyRequestException`
* `UnauthorizedAccessException`
* `UnavailableServiceException`
* Any other subclass of `HTTPException`

Each of these exceptions returns a HTTP Status Code Error, that could be managed by the `ServletController` to display an error page (if you set one).

## Manages the template
The `Template` variable serves as a messenger between the controller and the view.
For instance, to set the current view (JSP file that will be used) for the `WelcomePage` controller, just call `tpl.display(String jspPage)` in the `build(Template)` implementation.
If you want to add a variable to be available in the view (JSP file), just call `tpl.assign(String key, Object o)`.

Here's a very basic example :
```
@Override
public void build(Template tpl)
{
    tpl.assign("myVariable", "Hello World!");
    tpl.display("/WEB-INF/pagelets/index.jsp");
}
```
```
<!-- In the JSP file, I can wrap variables defined within the Template object. -->
myVariable contains <strong>${myVariable}</strong>.
```
Basically, the methods the Template class have are similar to Smarty (PHP Template Engine). More information [here](Template).

## Make the view (JSP file)

You can use all the mechanics that are normally available in JSP files. To access the "myVariable" variable in the view, here's an example :
```
<html>
  <head><title>${myVariable}</title></head>
</html>
```
Remember you can use JSTL or scriptlet as others ways. If you want to use scriptlets (even this is discouraged, because it is against the MVC mechanic), and access "myVariable", just use :
```
<%= request.getAttribute("myVariable") %>
```

To be able to use JSTL and the translation tag, be sure to set in top of your JSP file:
```
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
<%@ taglib prefix="t" uri="mvc-translation" %>
```

Of course you can also use any static or dynamic JSP includes:
```
<%@include file="/WEB-INF/includes/content_header.jsp" %>
```
```
<jsp:include page="/WEB-INF/includes/content_navbar.jsp" />
```