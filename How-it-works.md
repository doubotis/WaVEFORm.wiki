

### The Logic, as a Developer
A "webpage" is represented by a subclass of the  `Controller` abstract class.
So, just add to your source code a new subclass, like this:
```
@CPath(path = "mypage.html")
public class WelcomePage extends Controller
{
  @Override
  public void build(Template tpl)
  {
      // Make your Modeling stuff here, and bind the result here.
      Vector<String> myResults = Modeling.getResults();
      String firstResult = myResults.get(0);
      tpl.assign("result", firstResult);
  }
}
```

### The Logic, as a Web-Designer
You just need to know baiscally how JSTL and binding variables works. To display the "result" var, let's do this:
```
<html>
    <head>
        <title>${result}</title>
    </head>
</html>
```
