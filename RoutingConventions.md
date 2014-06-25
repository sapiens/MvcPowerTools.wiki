A routing convention represents a rule of how to generate a route based on the action/controller matching a specified criteria. You can use conventions to build routes and to modify the generated routes. The recommended way is to group the conventions into a **RoutingConvetionsModule**

```csharp
public class AdminModule : RoutingConventionsModule
{
    public override void Configure(IConfigureRoutingConventions conventions)
    {                 
        //namespace based urls for controller in the Admin namespace
         conventions.If(ac =>ac.Controller.StripNamespaceAssemblyName().StartsWith("Admin"))
           .Build(routeBuilderInfo=>{
                    var url=routeBuilderInfo.ActionCall.Controller.ToWebsiteRelativePath(GetType().Assembly)
                           .TrimStart('~')
                           .TrimStart('/')
                           .ToLowerInvariant();

                    var rt = routeBuilderInfo.CreateRoute(url);
                    return new[] {rt};
                                     });
    }
}
```