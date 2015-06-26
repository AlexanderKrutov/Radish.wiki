To create documentation page, Radish uses own simple but extensible template engine, based on three concepts:

*Template*, *Tag* and *Replacement Rule*. 

Combination of these three entities is **Template Set**.

- **Template** is a HTML page (or part) with regular HTML markup, embedded CSS or/and JavaScript and special metatags, or just *Tags*.

- **Tag** is a string wrapped with double curly braces:
  
  `{{tag}}` &mdash; this is a tag;<br>
  `{{i-am-tag-too}}` &mdash; this is also a tag.

- **Replacement Rule** is a logical construction for replacement some *Tag* into valid HTML content according to optionally passed parameters.