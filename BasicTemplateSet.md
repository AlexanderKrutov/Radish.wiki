This is a base class for two predefined template sets used by Radish: `SimpleTemplateSet` and `BootstrapTemplateSet`. 

The `BasicTemplateSet` class is needed as a layer because two template sets use the same templating logic, inluding common tags, replacement rules and template names. The difference between template sets is only in appearance of output content.

Below is a comprehensive information about templates and tags defined in `BasicTemplateSet` (and therefore in two descendant template sets).

#### Page
Template for whole documentation page. Inherited from `AbstractTemplateSet`. Tags:

- `{{title}}` &mdash; title of the documentation page. Will be displayed at the top of the documentation page. To set the title, please use a `Title` property of `BasicTemplateSet`;
- `{{methods-list}}` &mdash; list of REST API methods. Will be replaced by rendering results of `Method` template;
- `{{json-methods-list}}` &mdash; will be replaced by JSON object that contains info about REST API methods. Used for navigation and for searching by methods.

#### MethodsGroup
Template for displaying information about group of methods. There are two tags defined:

- `{{title}}` &mdash; for displaying group's title;
- `{{description}}` &mdash; for displaying group's description;

#### Method
Template for displaying information about particular REST API method. Tags:

- `{{method}}` &mdash; displays REST API method type ([`MethodAttribute.MethodType`] (./Attributes#methodattribute))
- `{{id}}` &mdash; 
- `{{title}}` &mdash; 
- `{{description}}` &mdash; 
- `{{request-parameters-list}}` &mdash; 
- `{{request-body}}` &mdash; 
- `{{request-body-example}}` &mdash; 
- `{{response-body}}` &mdash; 
- `{{response-body-example}}` &mdash; 
- `{{response-codes-list}}` &mdash; 
           
