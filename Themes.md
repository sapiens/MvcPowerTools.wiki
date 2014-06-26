MvcPowerTools provides some helpers that make your life easier when implementing apps supporting themes.

Meet **ThemeInfo**, the utility class you can't create :) , but you can use .

```csharp
// http context fun
var theme= httpContext.GetThemeInfo();
httpContext.UpdateTheme("MyTheme);

//in a view
@this.Theme() [..]

//ouputs a <link> to '~/Themes/[current_theme]/Style/site.css '
@this.ThemeCss("site.css")
//ouputs a <script> to '~/Themes/[current_theme]/Scripts/site.css '
@this.ThemeScript("myscript.js");
```

By default it's assumed this structure

```
~/ - Themes - [theme_name] - Style
                          - Scripts
                          - Views
```

You can change all these.

```csharp
ThemeInfo.ThemesDirectoryName = "Themes";
ThemeInfo.ScriptsDirectoryName = "static";
ThemeInfo.StyleDirectoryName = "static";
ThemeInfo.ViewsDirectoryName = "";
```