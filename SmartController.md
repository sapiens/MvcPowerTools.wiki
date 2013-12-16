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
//todo
public ActionResult Order(OrderModel model)
{
    /*process*/
  return RedirectToAction("index");
}

```

todo wip