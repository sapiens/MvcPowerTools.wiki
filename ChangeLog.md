**1.3.3**
* creating a new Route now instantiates DataToken dictionary
* NamespaceBasedRouting now works with controllers with the same name but in different namespaces

**1.3.2**
* Added overloads for extension methods used to register controllers for Routing Conventions.
* Angular support doesn't Html encode attribute values now

**1.2.0**
* added UrlizeNamespace ext method
* added NamespaceBasedRouting convention
* added more view engine conventions to deal with partials in the same folder as controller

**1.1.0**
* helpers dealing with url generation take route values argument
* html conventions enhancements (thanks Matt Sollars)

**1.0.0**
* release

**0.15.0-pre**
* added Widget Builders

**0.14.0-pre**
* Moved IPagedInput to CavemanTools library (dep)

**0.13.0-pre**
* Added TwitterBootstrapFormElements html convention module. It adds bootstrap specific styles to Form fields.
* Added validation message support in html conventions. You can create conventions for the Validation messages, besides Labels, Editors and Displays.
* There is now an [EditorTemplate] which tells html conventions to
render an EditorTemplates/[type_name].chstml .
* Removed html helper which rendered a model template, just use the asp.net
mvc helpers to render templates (EditorFor, DisplayFor).
* Added TemplateModel() method which retrieves the template model when
rendering a model template. This can be used by view engine conventions to rewrite view name/path based on model data.

**0.12.0-pre**
* [ValidModelOnly] can register itself in a Di Container
* Added extension method to register filters conventions modules

**0.11.0-pre**
* Added html helpers for forms (for controller as handler convention)

**0.10.0-pre**
* You can assign an [Order] to view engine conventions, to be loaded in the specified order

**0.9.0-pre1**
* First publicly available version
