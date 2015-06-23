Radish uses attributes to generate documentation for REST API methods. 

When you call `Content` getter of `Documentor` instance, Radish scans calling assembly (or any other assemblies specified in parameters of `Documentor`'s constructor) and detects attribute-marked methods to be included in the documentation.

Only one attibute is mandatory and others are optional.

- [RadishAttribute](#RadishAttribute)
- [MethodAttribute](#MethodAttribute)
- [MethodTitleAttribute](#MethodTitleAttribute)
- [MethodDescriptionAttribute](#MethodDescriptionAttribute)

### RadishAttribute
All Radish attributes are derived from abstract `RadishAttribute`. If you plan to add new attribute to be recognized by documentor, inherit it from `RadishAttribute`.

### MethodAttribute
This is single mandatory attribute required by Radish. If this attribute is specified, method will be included in the documentation.
Defines REST API method type (GET, POST, PUT and etc.) and method route (URL path).
Also you can specify optional identifier of the method within the documentation. This identifier can be used for many purposes, in particular, as html anchor tag. If no identifier is specified, Radish will generate new id from random GUID.
```csharp
// Specify method type and route. Id is not specified, random GUID will be used.
[Method("GET", "/api/pets/")]

// Specify method type, route and unique method id.
[Method("GET", "/api/pets/", "get-all-pets")]
```

### MethodTitleAttribute
This attribute is used for defining title of the REST API method in the documentation.
```csharp
[MethodTitle("Get pet")]
```

### MethodDescriptionAttribute
Use this attribute to describe REST API method definition.
```csharp
[MethodDescription("Returns Pet object by specified id.")]
```