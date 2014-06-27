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

## Using Html Conventions
Now, every time you want to render a property like "SomethingId" or a type having such property , it will automatically generate a hidden field. MvcPowerTools doesn't hijack the default html helpers, so yo have to use the HtmlConventions helpers for that.

```csharp
//builds the whole view model editor widgets (by default,one for each property)
@Html.EditModel() 

//builds a property editor
@Html.Edit(m=>m.SomethingId)

//builds any model editor
@Html.EditorWidget(someModel)

//builds the whole view model widgets (by default,one for each property)
@Html.DisplayModel() 

//builds a property
@Html.Display(m=>m.SomethingId)

//builds any model
@Html.DisplayWidget(someModel)

//builds validation message 
@Html.ValidationMessage(m=>m.Title)

//other helpers
@Html.TextArea(d=>d.Title).Cols(5).Rows(10).AddClass("control")

@Html.LinkTo("controller","Hi there",new{Id=1}).Add("someClass")

@using (Html.BeginForm<AddPostController>(f => f.DoGET().Attr("role", "form")))
{}

@using(Html.BeginForm("controller","action",f=>f.DoGET().Attr("role", "form")))
{}
```
### Things to know
- The recommended approach is to have separated modules for _Build_ , _Modify_ , _Ignore_ conventions;
- _Build_ conventions (Builders) should be ordered from the most specific to the most generic;
- _Modifying_ conventions (Modifiers) should be ordered from the most generic to the most specific;
- [Widget builders](https://github.com/sapiens/MvcPowerTools/wiki/Widget-Builders) are shortcuts to define conventions for a type.

Check the [predefined conventions](https://github.com/sapiens/MvcPowerTools/tree/master/src/MvcPowerTools/Html/Conventions) for actual examples.

### Model attributes with conventions significance

Sometimes you want to tell Html Conventions (HC) some hints on how to approach a certain type, without creating your own convention.

- **[EditorTemplate]/[DisplayTemplate]** - tells HC to use a partial template with the type's name, exactly like in Asp.Net Mvc (in this case, HC mimics MVC behaviour). This way, you can render some properties via conventions while others are rendered via templates;
- **[PropertiesOrder]** - HC builds the widgets in the same order as the properties were declared. When having a view model inheriting from another, that order might not be what you want. Decorate the view model with this attribute to specify in which order the widgets should be built.
- **[AsOneElement]** - by default, every time HC encounters an user defined type it treats it as an element 
composed from the type's properties widgets. With this attribute, you tell HC to ignore the type properties.