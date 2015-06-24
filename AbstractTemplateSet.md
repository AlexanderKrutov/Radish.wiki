This is is a base abstract class for all template sets used by Radish.

If you would like to control whole process of creating documentation content, like using custom templates with own replacement rules and tags, you should inherit from `AbstractTemplateSet`, but in most cases customization of the documentation output (like changing CSS styles and markup, or adding custom tags to existing templates) can be done with overriding `BasicTemplateSet` methods or even with inheritance from one of `SimpleTemplateSet` or `BootstrapTemplateSet` classes.

Hierarchy of template sets classes in Radish library is:
```
            ┌─────────────────────┐
            │ AbstractTemplateSet │
            └─────────────────────┘
                       ↑
                       │
            ┌─────────────────────┐
            │  BasicTemplateSet   │
            └─────────────────────┘
                    ↑      ↑
                    │      │
┌─────────────────────┐  ┌──────────────────────┐
│  SimpleTemplateSet  │  │ BootstrapTemplateSet │
└─────────────────────┘  └──────────────────────┘
```

`AbstractTemplateSet` has only one method required to be implemented in descendants:

```csharp
public abstract class AbstractTemplateSet
{
    // ...
    public abstract string Page { get; set; }
    // ...
}
```
The `Page` getter should return template for whole documentation page. Simpliest implementation of `AbstractTemplateSet` looks like:

```csharp
public class CustomSimpliestTemplateSet : AbstractTemplateSet
{
    public override string Page { get set; }
    public CustomSimpliestTemplateSet() : base() 
    {
       Page = 
           "<html><body>" + 
               "Hello world from Radish documentation!" + 
           "</body></html>";
    }
}
```