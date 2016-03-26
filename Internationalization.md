This library supports the internationalization system.
For this, we use the default way Java handles internationaliation, that means Resource Bundles.
If you discover how internationalization works in Java, [here's an explanation](https://docs.oracle.com/javase/7/docs/api/java/util/ResourceBundle.html).

To allow internationalization to work, we need to tell which Resource Bundle to use to the `Template` instance, while overriding the `build(Template)` method.

## Controller Side
So, here's an example of implementation that handles internationalization:
```
    @Override
    public void build(Template tpl) {
        
        String lang = getRequest().getParameter("lang");
        lang = (lang == null) ? lang = "en" : lang;
        
        ResourceBundle rb = ResourceBundle.getBundle("mypackage.MyPropertyFile", new Locale(lang));
        tpl.localize(new Locale(lang), rb);
    }
```

On this example, we get the request parameter "lang" to know in which locale the user want his page.
Next, we get the Resource Bundle to use.
Then, telling it to the template object.
No more than that.
Please note this allows you to switch your properties file as you want. The only limitation is, for a webpage, only one ResourceBundle could be used.

If you want to bypass this limitation, you can merge two ResourceBundle into one, by using a MultiResourceBundle:
```
ResourceBundle rb1 = ResourceBundle.getBundle("mypackage.MyPropertyFile", new Locale(lang));
ResourceBundle rb2 = ResourceBundle.getBundle("mypackage.MyPropertyFile", new Locale(lang));
MultiResourceBundle mrb = new MultiResourceBundle(rb1,rb2);
```
Beware that duplicates will be erased. In this example, if the same id exists in `rb1` and `rb2`, the last will be available (so the value of `rb2`).
So, you know what to do on the controller side. Let's see the View side.

## View Side (JSP)

First thing to do is to add a taglib tag on top of your JSP:
```
<%@ taglib prefix="t" uri="taglib" %>
```
We set the uri as "taglib" because we use a TLD file defined in the library for this one.
Now, we can use the tag.
```
The translation is <t:translate id="ThePropertyId" />.
```
Then Yay! Your web page will be translated when displayed to the user.