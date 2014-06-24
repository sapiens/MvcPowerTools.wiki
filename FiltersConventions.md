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
### Modules
It's best to group your conventions into modules, it's easier to manage things that way. Then tell **FilterConventions** to register all modules.

```cssharp
 public class CommonFilters : FiltersConventionsModule
    {
        public override void Configure(IConfigureFilters filters)
        {
            filters.If(d => d.Name.StartsWith("Post"))
                .Use<ValidModelOnlyAttribute>();
            filters.If(d => 
                d.DeclaringType.Namespace.Contains("Admin") && !d.DeclaringType.Namespace.Contains("User"))
                .Use<AuthorizeAttribute>();
            filters.If(d =>d.DeclaringType.ShouldBeThemeable()).Use<ThemeableAttribute>();
        }
    }

```

In a startup task

```csharp
FiltersConventions.Config.RegisterControllers(typeof (ConfigTask_MvcFilters).Assembly);
FiltersConventions.Config.RegisterModules(typeof (ConfigTask_MvcFilters).Assembly);
FiltersConventions.Config.BuildAndEnable();

```

### DI Container
If you're using one, remember to register all the action filters with it. FiltersConventions uses the DependencyResolver to instantiate types.