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
        // define content for 'DeprecatedMethod' template:
        DeprecatedMethod = "<p>This method was deprecated since version {{version}}.</p>";
        
        // override the 'Method' template content by inserting a tag before '{{request-parameters-list}}':
        Method = base.Method.Replace("{{request-parameters-list}}", "{{deprecated}}{{request-parameters-list}}");
    }
}
```
Note that we are overriding the `Method` [template content](../blob/master/Radish/Templates/Simple/Method.html) by embedding a new `{{deprecated}}` tag before another tag `{{request-parameters-list}}`. New tag will be replaced by `DeprecatedMethod` template content if the REST API method was marked with `DeprecatedMethod` attribute, or will be replaced by empty text otherwise. This logic should be implemented in replacement rules.

### Defining replacement rule
We need 2 replacement rules to achieve the required functionality. First one is for {{deprecated}}` tag in the `Method` template (will be replaced to `DeprecatedMethod` template content), and second one for the `{{version}}` tag in the nested `DeprecatedMethod` template.

We add replacement rules in the template set constructor:

```csharp
public class CustomTemplateSet : SimpleTemplateSet
{
    // template for displaying text about deprecated methods:
    public string DeprecatedMethod { get; set; }

    // template set constructor:
    public CustomTemplateSet() : base()
    {
        // define content for 'DeprecatedMethod' template:
        DeprecatedMethod = "<p>This method was deprecated since version {{version}}.</p>";
        
        // override the 'Method' template content by inserting a tag before '{{request-parameters-list}}':
        Method = base.Method.Replace("{{request-parameters-list}}", "{{deprecated}}{{request-parameters-list}}");
    
        // replacement rules:
        this.AddRule<CustomTemplateSet>(ts => ts.Method, "deprecated", Method_Deprecated_Handler);
        this.AddRule<CustomTemplateSet>(ts => ts.DeprecatedMethod, "version", DeprecatedMethod_Version_Handler);
    }
}
```

And finally add rule handlers to the `CustomTemplateSet` class:

```csharp
// rule handler for tag '{{deprecated}}' in 'Method' template
private string Method_Deprecated_Handler(DocumentorContext context, params object[] parameters)
{
    // take REST API method info from parameters
    MethodInfo restMethod = parameters[0] as MethodInfo;

    // get DeprecatedMethod attribute if it was defined 
    DeprecatedMethodAttribute attr = restMethod.GetRadishAttribute<DeprecatedMethodAttribute>();

    // render nested 'DeprecatedMethod' template or return empty string if DeprecatedMethod attribute was not defined 
    return (attr != null ? context.RenderTemplate<CustomTemplateSet>(ts => ts.DeprecatedMethod, restMethod) : "");
}

// rule handler for tag '{{version}}' in 'DeprecatedMethod' template
private string DeprecatedMethod_Version_Handler(DocumentorContext context, params object[] parameters)
{
    // take REST API method info from parameters
    MethodInfo restMethod = parameters[0] as MethodInfo;

    // get DeprecatedMethod attribute
    DeprecatedMethodAttribute attr = restMethod.GetRadishAttribute<DeprecatedMethodAttribute>();

    // return SinceVersion value
    return attr.SinceVersion;
}
```