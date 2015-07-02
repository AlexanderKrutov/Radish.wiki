To create documentation page, Radish uses own simple but extensible template engine, based on four concepts:

*Template*, *Tag*, *Replacement Rule* and  **Template Set**.

### Template Set
**Template Set** is a combination of *Templates*, *Tags* and *Replacement Rules*. In the source code template set is represented by a class inherited from [`AbstractTemplateSet`](./AbstractTemplateSet) or its descendants:
```csharp
// this is a template set
public class CustomTemplateSet : AbstractTemplateSet { ... }

// this is also template set
public class AnotherCustomTemplateSet : BasicTemplateSet { ... }

// and this is too
public class ThirdCustomTemplateSet : SimpleTemplateSet { ... }
```

### Template
**Template** is a HTML page (or part) with regular HTML markup, embedded CSS or/and JavaScript and special metatags, or just *Tags*.

From

- **Tag** is a string wrapped with double curly braces:
  
  `{{tag}}` &mdash; this is a tag;<br>
  `{{i-am-tag-too}}` &mdash; this is also a tag.

- **Replacement Rule** is a logical construction for replacement some *Tag* into valid HTML content according to optionally passed parameters.