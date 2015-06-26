This is a base class for two predefined template sets used by Radish: `SimpleTemplateSet` and `BootstrapTemplateSet`. 

The `BasicTemplateSet` class is needed as a layer because two template sets use the same templating logic, inluding common tagsm replacement rules and template names. The difference between template sets is only in appearance of output content.

Below we provide comprehensive information about templates and tags defined in `BasicTemplateSet` (and therefore in two descendant template sets)

#### Page
Template for whole documentation page. Inherited from `AbstractTemplateSet`. Tags:

- `{{title}}` &mdash; title of the documentation page. Will be displayed at the top of the documentation page;
- `{{methods-list}}` &mdash; list of REST API methods. Will be replaced by rendering results of `Method` template;
- `{{json-methods-list}}` &mdash; will be replaced by JSON object that contains info about REST API methods. Used for navigation and for searching by methods.