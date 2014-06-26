**Note:** This feature is aimed at experienced developers who really need advanced view engine flexibility.

It's all about making the view engine play nice with your style (project structure, dynamic views names, themes etc). And since the default RazorViewEngine is too rigid, you can use the **FlexibleViewEgine**

```csharp

 FlexibleViewEngine.Enable(cfg =>
            {
                cfg.RegisterConventions(typeof (ConfigTask_ViewEngine).Assembly);
            },removeOtherEngines:true);

```

By default, it comes with the standard asp.net mvc view conventions, so your app should work without a change, the code above is the only change you need, in your app start up. And this allows you to customize things further, by creating your very own conventions.

As an example, I want to have a Themes folder to keep all my views organized by.. themes. Great for CMS, blog engines and everything requiring skin/theme support. I want _only_ the views there as a simple list, not organized by controller or in a Shared folder.

```csarp
 public class ThemedViews : IFindViewConvention
    {
        public virtual bool Match(ControllerContext context, string viewName)
        {
            return context.Controller.GetType().ShouldBeThemeable();
        }

        /// <summary>
        /// Gets relative path for view. 
        /// </summary>
        /// <param name="controllerContext"/><param name="viewName"/>
        /// <returns/>
        public string GetViewPath(ControllerContext controllerContext, string viewName)
        {
            var theme = controllerContext.HttpContext.GetThemeInfo();
            if (theme == null)
            {
                throw new InvalidOperationException("No theme is set. Bug!");
            }
            return theme.ViewsPath + "/" + viewName + ".cshtml";
        }

        /// <summary>
        /// Gets relative path for master (layout). If master name is empty, it should return empty
        /// </summary>
        /// <param name="controllerContext"/><param name="masterName"/>
        /// <returns/>
        public string GetMasterPath(ControllerContext controllerContext, string masterName)
        {
            return "";
        }
    }
```

Here I'm using the predefined themes support, by getting the current theme using an extension method. Then I'm composing the path of the view. Simple code.

Here's a more advanced example: I want to select a view based on a view model value.I have a Page which can support templates.If the _Template_ property of the view model is empty, use a default view, else use the specified template as the view. I know this can be implemented in the Controller, by this is view engine logic, it belongs to a view engine (Separation of Concerns). Think about mobile support in asp .net mvc, you have a 'viewname.Mobile.chstml' pattern, used automatically by the framework. It's the same thing, but now YOU are in control.

```csharp

public class ViewPage : IFindViewConvention
    {
        public bool Match(ControllerContext context, string viewName)
        {
            return context.Controller is ViewPageController;
        }

        public string GetViewPath(ControllerContext controllerContext, string viewName)
        {
            var model = controllerContext.Controller.ViewData.Model as ViewPageModel;
            var theme = controllerContext.HttpContext.GetThemeInfo();
            if (model.Template == null)
            {
                return theme.ViewsPath + "/Page.cshtml";            
            }
                return theme.ViewsPath + "/"+model.Template+".page.cshtml";            
        }

        public string GetMasterPath(ControllerContext controllerContext, string masterName)
        {
            return "";
        }
    }

```
If I Match the above convention to apply to mobile devices, and return 'viewName+"Mobile.cshtml"', I'm implementing the same Mvc mobile functionality.

You want even more cool stuff?