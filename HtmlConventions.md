Maybe the most interesting part of FubuMvc (IMO) is (was) Html Conventions. It took me some time to understand it, it seemed so complicated and useless, but once I've groked it, I had an epiphany. Unfortunately, there was something specific to Fubu and if you wanted to use it with asp.net mvc, you'd have to rip the Fubu code and adapt it. It worked for some people, but really, that's not a long term solution. 

MvcPowerTools brings the Html Conventions to Asp.Net Mvc in a 'native' form, meaning they're deeply integrated with .Net Mvc. You can mix together default mvc behaviour with HtmlConvetions at your leisure.

## What's the purpose of Html Conventions?
Simply put, you want to build html widgets in an automated way. The conventions are rules that specify how to build or modify a widget based on a model (meta data) criteria. But first let's enable them (in your favourite app start up task).

```csharp
           //predefined modifiers which mimic default asp.net mvc templating behaviour
            HtmlConventionsManager.LoadModule(new DataAnnotationModifiers(), new CommonEditorModifiers(), new SemanticModifiers()/*,new TwitterBootstrapFormElements()*/);

            //load all conventions defined in the assembly
            HtmlConventionsManager.LoadModules(typeof(ConfigTask_HtmlConventions).Assembly);
            
            HtmlConventionsManager.LoadWidgets(typeof(ConfigTask_HtmlConventions).Assembly);

            //predefined builders for use with model annotations
            HtmlConventionsManager.LoadModule(new DataAnnotationBuilders(), new CommonHtmlBuilders());   
```

We see here how **HtmlConventionsManager** loads many predefined conventions group in modules.  Then, it loads all the modules and widget builders that it finds in the assembly. These are the conventions used to mimic the Asp.Net Mvc generated html when you call " @Html.EditorFor" helpers.

Here's how a module looks like

```csharp
 public class Build : HtmlConventionsModule
    {
        public override void Configure(HtmlConventionsManager conventions)
        {
            IdIsHiddenField(conventions.Editors);
            
        }

        private void IdIsHiddenField(IDefinedConventions editors)
        {
            editors.If(m => m.Name.EndsWith("Id"))
                .Build(m => new HiddenTag().Name(m.HtmlName).IdFromName().Value(m.RawValue));
        }
    }
```
It contains a group of html conventions which themselves can be for editing purposes (_Editors_ - used above, _Labels_ , _Validation_) and for display (_Displays_) . The above example, says that for any property of our view model that ends with "Id", the widget should be a hidden input element. 

Now, every time you want to render a property like "SomethingId" or a type having such property , it will automatically generate a hidden field. MvcPowerTools doesn't hijack the default html helpers, so yo have to use the HtmlConventions helpers for that.

```csharp
//in your views
@Html.EditModel() 
@Html.Edit(m=>m.SomethingId)
```
So, it's pretty much the 'official' helper without the 'For' part. In an app based on HtmlConventions, these 2 helpers will be all the code required to render any form fields in any view. 

//todo