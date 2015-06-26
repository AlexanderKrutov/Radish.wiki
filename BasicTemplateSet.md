***Note:*** *It's recommended to familiarize with [[key concepts]] before reading this article*

### Designation

This is a base class for two predefined template sets used by Radish: `SimpleTemplateSet` and `BootstrapTemplateSet`. 

The `BasicTemplateSet` class is needed as a layer because two template sets use the same templating logic, including common tags, replacement rules and template names. 
The difference between template sets is only in appearance of output content.

Below is a comprehensive information about templates and their tags defined in `BasicTemplateSet` (and therefore in two descendant template sets).

#### Page
Template for whole documentation page. Inherited from `AbstractTemplateSet`. Tags:

- `{{title}}` &mdash; title of the documentation page. Will be displayed at the top of the documentation page. To set the title, please use a `Title` property of `BasicTemplateSet`
- `{{methods-list}}` &mdash; list of REST API methods. Will be replaced by rendering results of `Method` template
- `{{json-methods-list}}` &mdash; will be replaced by JSON object that contains info about REST API methods. Used for navigation and for searching by methods.

#### MethodsGroup
Template for displaying information about group of methods. There are two tags defined:

- `{{title}}` &mdash; for displaying group's title
- `{{description}}` &mdash; for displaying group's description

#### Method
Template for displaying information about particular REST API method. Tags:

- `{{method}}` &mdash; prints REST API method type defined by `MethodAttribute.MethodType`, like *GET*, *POST*, *PUT* and etc.
- `{{id}}` &mdash; prints unique id of a method defined by `MethodAttribute.Id`
- `{{title}}` &mdash; prints method title defined by `MethodAttribute.Title`
- `{{description}}` &mdash; prints a method description defined by `MethodAttribute.Description`
- `{{request-parameters-list}}` &mdash; will be replaced by [table of request parameters](#requestparameterslist) template output
- `{{request-body}}` &mdash; will be replaced by [request body description](#requestbodydescription) template output
- `{{request-body-example}}` &mdash; will be replaced by [request body example](#requestbodyexample) template output
- `{{response-body}}` &mdash; will be replaced by [response body description](#responsebodydescription) template output
- `{{response-body-example}}` &mdash; will be replaced by [responsebody example](#responsebodyexample) template output
- `{{response-codes-list}}` &mdash; will be replaced by [table of response codes](#responsecodeslist) template output

#### RequestParametersList
Template for rendering header and a table of request parameters of the method. Header of the table is a text: *Request Parameters*;. Only one tag is defined:

- `{{request-parameters-list}}` &mdash; prints the table itself

#### RequestParameter
Displays particular row from the table of parameters. Information for each row is taken from [`RequestParameterAttribute`] (./Attributes#requestparameterattribute)

- `{{name}}` &mdash; prints name of the request parameter as defined by `RequestParameterAttribute.Name`
- `{{type}}` &mdash; prints type of the parameter as defined by `RequestParameterAttribute.Type`
- `{{required}}` &mdash; prints *True* or *False* word depend on value of `RequestParameterAttribute.Required`
- `{{description}}` &mdash; prints description of the parameter as defined by `RequestParameterAttribute.Description`

#### RequestBodyDescription
Used for displaying documentation section that contains description of the request body. Section has header text: *Request*. Only one tag is defined:
- `{{description}}` &mdash; prints the description of the request body

#### RequestBodyExample
Template for documentation section with an example of REST API method request body. Has title *Request example* at the top. Uses tags:



#### ResponseBodyDescription

#### ResponseBodyExample

#### ResponseCodesList

#### ResponseCode