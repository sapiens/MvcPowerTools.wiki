A quicker way to write html conventions for a certain type. For _Display_ inherit from **DisplayWidgetBuilder<T>** . For _Editors_ inherit from **EditorWidgetBuilder<T>**. 

```csharp
 public class DateTimeBuilder : DisplayWidgetBuilder<DateTime>
    {
        public override HtmlTag Build(ModelInfo info)
        {
            var time = info.Value<DateTime>();
            var tag = new HtmlTag("span")
                .AddClass("last-update")
                .Attr("title", time)
                .Text(string.Format("Posted {0}", DateTime.Now.Subtract(time).ToHuman()));
            return tag;
        }
    }
```

Register all widget builders automatically

```csharp
HtmlConventionsManager.LoadWidgets(typeof(ConfigTask_HtmlConventions).Assembly);
```
