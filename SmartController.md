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

### Using a DI Container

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
