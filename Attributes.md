Radish uses attributes to generate documentation for REST API methods. 

When you call `Content` getter of `Documentor` instance, Radish scans calling assembly (or any other assemblies specified in parameters of `Documentor`'s constructor) and detects attribute-marked methods to be included in the documentation.

Only one attibute is mandatory and others are optional.

- [RadishAttribute](#radishattribute)
- [MethodAttribute](#methodattribute)
- [MethodTitleAttribute](#methodtitleattribute)
- [MethodDescriptionAttribute](#methoddescriptionattribute)

### RadishAttribute
All Radish attributes are derived from abstract `RadishAttribute`. If you plan to add new attribute to be recognized by documentor, inherit it from `RadishAttribute`.

### MethodAttribute
This is single mandatory attribute required by Radish. If this attribute is specified, method will be included in the documentation. 
Defines REST API method type (GET, POST, PUT and etc.) and method route (URL path).
Also you can specify optional identifier of the method within the documentation. This identifier can be used for many purposes, in particular, as html anchor tag. If no identifier is specified, Radish will generate new id from random GUID.

Specify method type and route. Id is not specified, random GUID will be used:
```csharp
[Method("GET", "/api/pets/")]
```

Specify method type, route and unique method id:
```csharp
[Method("GET", "/api/pets/", "get-all-pets")]
```

### MethodTitleAttribute
This attribute is used for defining title of the REST API method in the documentation:
```csharp
[MethodTitle("Get pet")]
```

### MethodDescriptionAttribute
Use this attribute to describe REST API method definition:
```csharp
[MethodDescription("Returns Pet object by specified id.")]
```

### RequestParameterAttribute
Used to define query parameters for the REST API method. 
You should specify at least query parameter name, parameter type and description.
Also you can specify:
- is the parameter required or optional;
- order of the query parameter in the documentation output. 

More than one instance of this attribute can be specified for the REST API method handler.
If more than one parameters were defined, they will be grouped in a table and ordered according to `order` value passed to the attribute constructor.

Minimal usage:
```csharp
// Route: "/api/pets/{id}"
[RequestParameter("id", "Integer", "Id of the Pet")]
```

Query parameter is optional:
```csharp
// Route: "/api/pets/{id}"
[RequestParameter("id", "Integer", "Id of the Pet", false)]
```

Specify order of the query parameter in the documentation output:
```csharp
// Route: "/api/pets/{id}"
[RequestParameter("id", "Integer", "Id of the Pet", 2)]
```

Specify optionalily and order:
```csharp
// Route: "/api/pets/{id}"
[RequestParameter("id", "Integer", "Id of the Pet", false, 2)]
```

Specify multiple query parameters for the one method, with order:
```csharp
// Route "/api/persons/{personId}/pets/{petIndex}"
[RequestParameter("personId", "Integer", "Id of the Person", 1)]
[RequestParameter("petIndex", "Integer", "Zero-based index of the Person's pet", 2)]
```
### RequestBodyDescription
Use this attribute to describe request body of the REST API method:

```csharp
// POST: "/api/pets"
[RequestBodyDescription("Json-serialized Pet object to be added")]
```

### RequestBodyExample
Use this attribute to give an example of data to be passed as request body for the REST API method:

```csharp
// POST: "/api/pets"
[RequestBodyExample(@"{""AnimalType"":""Cat"",""Name"":""Lisa""}")]
```
The above code will be transformed in the documentation to:
```json
{
    "AnimalType": "Cat",
    "Name": "Lisa"
}
```