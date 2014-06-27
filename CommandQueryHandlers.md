Ever since I've read Jimmy Bogard's [article about Query Handlers ](http://lostechies.com/jimmybogard/2013/10/29/put-your-controllers-on-a-diet-gets-and-queries/) I knew I want to support that approach for MvcPowerTools. It's also my current preferable approach to handle the query part of CQRS.

My implementation is a bit different than Jimmy's, but it has the same results. We need a DI Container, an input and output model (very often this is the view model) and the query handler itself

```csharp
public class DocumentsListInput {}

public class ArticlesListModel {}

public class AdminArticlesListQuery : IHandleQuery<DocumentsListInput, ArticlesListModel>
{
    public ArticlesListModel Handle(DocumentsListInput input)
    {
     //do stuff 
    }
}

//register things with DI Container (autofac)
builder.RegisterAssemblyTypes(typeof(IFulldotSettings).Assembly)
       .AsClosedTypesOf(typeof(IHandleAction<,>)).AsImplementedInterfaces();

public class AddPostModel {}

 public class AddPostHandler:IHandleCommand<AddPostModel,int>
 {
         public NoResult Handle(AddPostModel input)
        {
           var post = new Post();
            post.Title = input.Title;
            post.Author = input.Author;
            _db.Save(post);
           return post.Id;
        }
    }

public class ArticlesController:Controller
{
   public ActionResult Get(DocumentsListInput input)
   {
       var model = input.QueryTo<ArticlesListModel>();
       return View(model);
    }

  public ActionResult Post(AddPostModel input)
  {
     var id=input.SendAndReturn<int>();
     return RedirectToAction("view", new {ArticleId= id});
  }
}

```
A few words about the above code
- You have query interfaces (**_IHandleQuery<TInput,TOuput>_ and _IHandleQueryAsync<TInput,TOutput>_** ) and command interfaces (**_IHandleCommand<TInput,TResult>_**), which will be implemented by handlers. One handler per (input,output) combination;
- The DI Container registration uses a common interface to register all handlers regardless of their type. That line of code is all you'll ever need to use with a Di Container;
- No magic involved, the helpers (_input.Query<output>()_ and _input.SendAndReturn<result>()_) are using the Dependency Resolver to get and execute the concrete handler instances;
- When you want to return an empty command result, use the predefined **NoResult.Instance** (so that you don't need to create a new class for this single purpose);
- When there's an empty input (rare, but it can happen), use **NoInput.Instance**;
- From a design point of view, the handlers are actually application services;
- A query handler will usually reside in the DAL;
- A command handler should be part of the application layer (in a CRUD app, it doesn't matter).

## Command and Query Controllers
If you're using the Controller as Handler convention, then you can make use of the predefined **_QueryController_** and **_CommandController_**

```csharp
    public class ListArticlesController:QueryController<DocumentsListInput,ArticlesListModel>
    {
        public override ActionResult Get(DocumentsListInput input)
        {
            return this.Handle(input);
        }
    }

   public class AddPostController : CommandController<AddPostModel,NoResult>
    {
        public ActionResult Get()
        {
           return View(new AddPostModel());
        }

        public override ActionResult Post(AddPostModel model)
        {
           return this.Handle(model, noResult => this.RedirectToController<PostsListController>(c => c.Get(new PagedInput())));
        }
    }
```
