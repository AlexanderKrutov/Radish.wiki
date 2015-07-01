***Note:*** *It's recommended to familiarize with [[key concepts]] before reading this article*.

### Why?

If you want to extend Radish functionality, for example, display some extra data in the generated documentation, Radish provides a way to do it with custom attributes. 

Let's say we want to display that some REST API methods were deprecated. In the generated documentation we would like to see it in the form:

> This method was deprecated since version 1.2.

&mdash; where *1.2* is a parameter passed via attribute.

To do this, we need:

1. Define custom attribute to mark deprecated methods; 
1. Define custom template (and/or extend existing) with a tag to be replaced by the attribute's metadata (version number);
1. Add rule with replacement logic;
1. Mark required methods with the attribute.

### Defining custom attribute
Each custom attribute should be inherited from a base class `RadishAttribute`. Our custom attribute will have single property to store API version number indicating when the REST API method was deprecated &mdash; `SinceVersion`:

```csharp
[AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
public class DeprecatedMethodAttribute : RadishAttribute
{
    public string SinceVersion { private set; get; }
    public DeprecatedMethodAttribute(string sinceVersion)
    {
        this.SinceVersion = sinceVersion;
    }
}
```

### Defining template
Let's choose the `SimpleTemplateSet` as a base class for the template set. Thus, we should extend `SimpleTemplateSet` like:

```csharp
public class CustomTemplateSet : SimpleTemplateSet
{
    // template for displaying text about deprecated methods:
    public string DeprecatedMethod { get; set; }

    // template set constructor:
    public CustomTemplateSet() : base()
    {
        // set the template content and define a tag for 'SinceVersion' value:
        DeprecatedMethod = "This method was deprecated since {{version}}.";

        // override the 'Method' template content with embedding a {{deprecated}} tag:
        Method = ""; 
    }
}
```
Note that we are overriding the `Method` [template content](../blob/master/Radish/Templates/Simple/Method.html) by embedding a `{{deprecated}}` tag into it. This tag will be replaced by `DeprecatedMethod` template content if the REST API method was marked with `DeprecatedMethod` attribute, or will be replaced by empty text otherwise.

### Defining replacement rule
Later it's needed to define a replacement rule
