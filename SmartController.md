Suppose you have a POST action

```csharp
[HttpPost]
public ActionResult Order(OrderModel model)
{
   if (ModelState.IsValid)
   {
      //process
      //redirect
   }
   return View(model);
}

```
When dealing with POSTs, is there a time when you DON'T want to check if the model is valid? Yeah, probably 1-2% of cases. But for the rest of 98% you still have to write the "if" stuff. Simple but boring and it gets repeated A LOT.

DRY you say? Hmm. How about the action should be invoked ONLY when the model is valid, otherwise the View with the invalid model is returned?

```csharp
[HttpPost]
[ValidModelOnly]
public ActionResult Order(OrderModel model)
{
    /*process*/
  return RedirectToAction("index");
}

```

That's all you need.

## Using a DI Container

If you're using one you need to register the view models and the default policy for invalid models. 

An example using Autofac

```csharp
var cb = new ContainerBuilder();

//default policy
ValidModelOnlyAttribute.RegisterInContainer(a=> builder.RegisterType(a).SingleInstance() ,t=>builder.RegisterGeneric(t));

//if view models have constructor dependencies you should register them too
var assembly = typeof(HomeController).Assembly;
var models = assembly.GetExportedTypes().Where(d => d.Name.EndsWith("Model")).ToArray();          
cb.RegisterTypes(models);

```
## When models need some setup
In a lot of situations you need to populate a view model with data from the db. [ValidModelOnly] uses the data sent by the user, but in order to fill the rest of the fields it needs a way to get that specific data. For that you need to create an implementation of **ISetupModel<T>** . 

In this example, we want to populate the view model with the available page templates (for a drop box)

```csharp

 public class SetupAddPageModel : ISetupModel<AddPageModel>
    {
        private readonly ISettingsRepository _settingsRepo;
        private readonly IFindPageTemplates _service;
        public SetupAddPageModel(ISettingsRepository settingsRepo,IFindPageTemplates service)
        {
            _settingsRepo = settingsRepo;
            _service = service;
        }

        public void Setup(AddPageModel model)
        {
            model.Template.Options.AddRange(_service.GetThemeTemplates(_settingsRepo.GetSettings<BrowsingSettings>().Theme));
        }      
    }
```
For this feature you do need a DI Container to register the model set up classes.

```csharp
ContainerBuilder builder;
 builder.RegisterAssemblyTypes(StaticConfig.AllAssemblies)
 .AsClosedTypesOf(typeof (ISetupModel<>));
```
