You want to apply an action filter only to some controller/action, based on a convention.

In this example, we want that all controllers from the Admin namespace to be [Authorize]d

```csharp
//register controllers
FiltersConventions.Config.RegisterControllers(typeof(HomeController).Assembly);

//create a filter convention
  FiltersConventions.Config
                .If(d => d.DeclaringType.Namespace.Contains("Admin"))
                .Use<AuthorizeAttribute>();

//enable conventions
FiltersConventions.Config.BuildAndEnable();
```

### DI Container
If you're using one, remember to register all the action filters with it. FiltersConventions uses the DependencyResolver to instantiate types.