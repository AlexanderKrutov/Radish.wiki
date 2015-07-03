Radish contains 2 predefined template sets for generating documentation pages:

- [[SimpleTemplateSet]] ([output example](https://cdn.rawgit.com/AlexanderKrutov/Radish/master/Radish.Demo.Output/Simple.html))
- [[BootstrapTemplateSet]] ([output example](https://cdn.rawgit.com/AlexanderKrutov/Radish/master/Radish.Demo.Output/Bootstrap.html))

To specify desired template set just change value of `TemplateSet` property of `Documentor` instance:

```csharp
// Create Documentor instance
Documentor documentor = new Documentor();
// Change template set to Bootstrap-based
documentor.TemplateSet = new BootstrapTemplateSet();
```

Default template set is `SimpleTemplateSet`, so you do not need to to specify it explicitly in most cases.

If you want to change existing template set or create your own, read [[Custom Template Sets]] topic.