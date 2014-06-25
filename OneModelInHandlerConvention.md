RoutingConventions comes with a predefined convention (*OneModelInHandlerConvention*) that assumes that
- The 'Action' is implemented as a controller;
- Controllers methods are handlers for GET, POST requests;
- A method has at most 1 model, regardless of the input parameters.

```csharp
public class DocumentsListInput
{
    public DocumentsListInput()
    {
       Page=1;
      OptionalText="";
    }
    public string Title {get;set;} 
    [RouteSegmentDecorator("page-")]
    public int Page {get;set;}
    public string OptionalText {get;set;}
    public Guid? OptionalId {get;set;}
    public ComplexType Ctype {get;set;}
    [ExcludeFromRoute]
    public int Exclude { get;set;}
}

 public class ListArticlesController:QueryController<DocumentsListInput,ArticlesListModel>
 {
     public override ActionResult Get(DocumentsListInput input)
     {
         return this.Handle(input);
     }
 }

//the route will look like this
// ListArticles/{title}/page-{page}/{optionaltext}/{optionalid}
```
Title is a required parameter, Page has a default value, while the other properties are optional. Any user defined type is ignored, as well as member annotated with [ExcludeFromRoute]

```csharp
 RoutingConventions.Configure(c =>
            {
                c.RegisterControllers(typeof (ConfigTask_Routing).Assembly);
                c.LoadModules(typeof (ConfigTask_Routing).Assembly);
                
                //this or you can add it manually in a module
                c.UseOneModelInHandlerConvention();
                
                 c.LoadModule(new SemanticConstraints());
                c.HomeIs<HomeController>(h => h.Get(null));
            });
```

### Rules
- Any value type property with a non-default value will have that value as default;
- A nullable property is optional;
- A null string is required, while an empty string is considered optional.
- You can reorder route arguments either by changing their position in the class or by using [PropertiesOrder] on the input model.

You can customize *OneModelInHandlerConvention* by overriding it. Any subclass must be added manually  (like any defined convention) to conventions.

```csharp
 public class ArticlesRouting : OneModelInHandlerConvention
    {
        public override bool Match(ActionCall action)
        {
            return action.Controller.StripNamespaceAssemblyName().StartsWith("Articles");
        }

        protected override void FormatRouteTemplate(ActionCall callInfo, StringBuilder sb)
        {
            sb.Append("articles/");
            base.FormatRouteTemplate(callInfo, sb);            
        }

        //other overrides
    }
```