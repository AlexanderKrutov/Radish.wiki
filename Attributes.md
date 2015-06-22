Radish uses attributes to generate documentation for REST API methods. 

When you call `Content` getter of `Documentor` instance, Radish scans calling assembly (or any other assemblies specified in parameters of `Documentor`'s constructor) and detects attribute-marked methods to be included in the documentation.

Only one attibute is mandatory and others are optional.

### RadishAttribute
All Radish attributes are derived from abstract `RadishAttribute`. If you plan to add new attribute to be recognized by documentor, inherit it from `RadishAttribute`.

### MethodAttribute
This is single mandatory attribute required by Radish. If this attrubute is specified, method will be included in the documentation.
Defines REST API method type (GET, POST, PUT and etc.) and method route (URL path).
```csharp
// specify method type and route: 
[Method("GET", "/api/pets/")]

// specify method type, route and unique method id:
[Method("GET", "/api/pets/", "get-all-pets")]
```

### MethodTitleAttribute
