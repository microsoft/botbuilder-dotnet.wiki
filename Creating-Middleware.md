The v4 SDK has an all new multi-phase middleware system that lets you create rich plugins for your bots as well as other people's bots. What can you do in middleware? Just about anything... Every activity coming into or out of your bot flows through middleware. 

- [Overview](#overview)
- [Adding the middleware](#adding-the-middleware)
- [Implementing ContextCreated()](#implementing-contextcreated)
- [BotContext Lifetime](#botcontext-lifetime)
- [Implementing ReceiveActivity()](#implementing-receiveactivity)
- [Implementing SendActivity()](#implementing-sendactivity)
- [Short Circuiting Routing](#short-circuiting-routing)
- [Fallback Request Processing](#fallback-request-processing)

### Overview
Middleware is just a normal class that implements one or more of three optional functions; `ContextCreated()`, `ReceiveActivity()`, and/or `SendActivity()`. You add middleware to your bot using `Bot.Use()`. As activities flow in and out of the bot, the various methods you've implemented will be called to give you an opportunity to inspect/modify the incoming or outgoing activity.

What should you do as middleware versus as part of your bot's logic? That's largely up to you but anything you want to either do "every time" or at "any time" is potentially a good candidate to be done as middleware.

### Adding the middleware
To add the middleware to your bot, add `Bot.Use` method calls to your bot service for each layer of middleware you want to use. In this example, three layers of middleware are called to display "X", "Y", and "Z" in a stair-stepped fashion.

**MessagesController.cs**:
```cs
public MessagesController(IConfiguration configuration)
{
    var bot = new Builder.Bot(new BotFrameworkAdapter(configuration))
        .Use(new ExampleMiddleware("X"))
        .Use(new ExampleMiddleware("\tY"))
        .Use(new ExampleMiddleware("\t\tZ"))
        .OnReceive(BotReceiveHandler);

    _adapter = (BotFrameworkAdapter)bot.Adapter;
}
```

### Implementing ContextCreated()
The `IBotContext` object is a key component that your bot uses to persist conversation state and to communicate with the user. Anytime the bot creates a new instance of the context object it calls every middleware's `ContextCreated()` method giving registered plugins an opportunity to either extend the context object with new properties & methods or perform some task like logging the beginning of a turn with the user. To add the `ContextCreated()` method, you must also add the `IContextCreated` interface to your middleware class. For a simple example lets create a piece of middleware that writes a line before and after each call to `ContextCreated()`:

**ExampleMiddleware.cs**:
```cs
public class ExampleMiddleware : IContextCreated, IReceiveActivity, IPostActivity
{
    private string _name;
    private static object _syncRoot = new object();

    public ExampleMiddleware(string name)
    {
        _name = name;
    }

    public async Task ContextCreated(IBotContext context, MiddlewareSet.NextDelegate next)
    {
        Write($"BEFORE ContextCreated");
        await next();
    }

    private void Write(string message)
    {
        lock (_syncRoot)
        {
            using (var writer = new StreamWriter(@"C:\Users\Public\ExampleMiddleware.txt", true))
            {
                writer.WriteLine($"{_name} {message}");
            }
        }
    }

    private string PrettyPrint(IActivity activity)
    {
        if (activity.Type == ActivityTypes.Message)
        {
            return $"{ActivityTypes.Message}({((IMessageActivity)activity).Text})";
        }
        return activity.Type;
    }

    private string PrettyPrint(IList<IActivity> activities)
    {
        var s = new StringBuilder();
        foreach (var activity in activities)
        {
            s.AppendFormat($"{PrettyPrint(activity)} ");
        }
        return s.ToString();
    }
}
```

Calling `next()` causes execution to continue to the next piece of middleware. All middleware methods are required to return a `Task` and since the `next()` function returns the 'Task' from the next piece of middleware it's often simple enough to just return `next()`. The fact `next()` returns a 'Task' is powerful though because it lets you write code that runs **after** the rest of the middleware stack has run. We can extend our logger to log the trailing edge of the call as well:

```cs
public async Task ContextCreated(IBotContext context, MiddlewareSet.NextDelegate next)
{
    Write($"BEFORE ContextCreated");
    await next();
    Write($"AFTER ContextCreated");
}
```

### BotContext lifetime 
Middleware is executed in the order each layer is added and the flow varies slightly for **reactive messaging** versus **proactive messaging**.  

#### Reactive messaging

In the reactive case where the bot is responding to an activity received from the user, the code is executed in this order:

All of the `ContextCreated()` methods are called in order. The code in the first `ContextCreated()` is executed until the `await next()` is encountered. The `await next()` then passes execution to the start of the second `ContextCreated()`. When the `await next()` is encountered in the second layer, execution is passed to the third middleware layer, and so on.

After the `await next()` command in the last layer is executed, execution resumes directly after that `await next()` command and continues until `ContextCreated()` completes. Then execution resumes in the previous layer's `ContextCreated()` method after its `await next()` command, and continues until that layer's `ContextCreated()` completes. This process continues, working back layer-by-layer to the `ContextCreated()` in the first layer of middleware. After the first layer's `ContextCreated()` completes, the `IBotContext context` object is fully created.

    1st middleware layer's `ContextCreated()` before `await next()`
        2nd middleware layer's `ContextCreated()` before `await next()`
            3rd middleware layer's `ContextCreated()` before `await next()`
            3rd middleware layer's `ContextCreated()` after `await next()`
        2nd middleware layer's `ContextCreated()` after `await next()`
    1st middleware layer's `ContextCreated()` after `await next()`

After all the `ContextCreated()` method calls complete, the `ReceiveActivity()` methods are called in the same order as the `ContextCreated()` methods. The code before the `await next()` in each middleware layer is executed until there are no more layers, then the code after the `await next()` in each layer is executed. After all the `ReceiveActivity()` method calls complete, the bot calls its `OnReceive()` handler.

After the `OnReceive()` handler completes, the `SendActivity()` methods are called in the same order. The code before the `await next()` in each layer is executed first, then the code after the `await next()` in each layer is executed.

After all the `SendActivity()` method calls complete, things aren't quite finished yet. At that point the bot flushes queued up responses for the user by calling the adapter's `Send()` method. After all the queued responses are sent, the context object is disposed of and calls to any of its methods will result in an exception being raised.

#### Proactive messaging

The proactive flow is very similar. Instead of the bot responding to an activity received from the user, call the bot's `CreateContext()` method with an existing context and a proactive callback method. In response to the call to `CreateContext()`, the bot makes the same calls to the `ContextCreated()` methods. (Note that there is no incoming activity, and the `ReceiveActivity()` methods and `OnReceive` handler are not called.) After the all the `ContextCreated()` method calls complete, the bot calls your proactive callback method, and then makes the calls to the `SendActivity()` methods. The context object used for these calls is a new object, with information copied from the original.

Because of the multi-phase nature of the bots middleware stack the complete lifetime of the `BotContext` is from the leading edge of the call to `ContextCreated()` to the trailing edge of the last call to `PostActivity()`. I say last call because the bot can manually flush queued up responses which results in an additional call to `PostActivity()`.

The BotContext liftime is demonstrated in the [Custom Middleware Sample](https://github.com/Microsoft/botbuilder-dotnet/tree/master/samples/Microsoft.Bot.Samples.CustomMiddleware).

### Implementing ReceiveActivity()
As outlined in the flow described [above](#botcontext-lifetime) a middlewares `ReceiveActivity()` method is called anytime the bot receives an activity from the user. This is a great place to perform things like machine translation or sentiment analysis on a users message or handle a common user request like asking to start over. Lets expand on the implementation of our logger middleware by adding the `ReceiveActivity()` method just below the `ContextCreated()` method. Note that the `ReceiveActivity()` method requires that you add the `IReceiveActivity` interface to your middleware class.

```cs
public async Task ReceiveActivity(IBotContext context, MiddlewareSet.NextDelegate next)
{
    Write($"BEFORE ReceiveActivity {PrettyPrint(context.Request)}");
    await next();
    Write($"AFTER ReceiveActivity {PrettyPrint(context.Request)}");
}
```

As you can see the logic for implementing `ReceiveActivity()` is basically identical to the logic for `ContextCreated()`. The difference is really just when the two methods are called. The `ReceieveActivity()` method is called after **all** of the `ContextCreated()` have been called so it's possible (and likely) that the context object has been extended to include a bunch of additional members and state. 

### Implementing SendActivity()
Your middlewares' `SendActivity()` methods are called anytime the context response queue is flushed. This will happen at least once just before the context object is disposed of but can also happen anytime the bot manually flushes the response queue. Lets update our logger to log out the number of activities the bot sends by adding the `SendActivity()` method to just below the `ReceiveActivity()` method. Note that the `SendActivity()` method requires that you add the `ISendActivity` interface to your middleware class.

```cs
public async Task SendActivity(IBotContext context, IList<IActivity> activities, MiddlewareSet.NextDelegate next)
{
    Write($"BEFORE SendActivity{PrettyPrint(context.Responses)}");
    await next();
    Write($"AFTER SendActivity{PrettyPrint(context.Responses)}");
}
```

The signature for `SendActivity()` is a little different in that it gets passed an array of the activities being sent. Your middleware is free to inspect, modify, and even add/remove activites to and from the array. The sample shows how to log errors that occur during the actual delivery of the activities to the user and while you could `catch()` the error and prevent it from propogating, as a best practice you should return the error down the chain so that other middleware can perform their own error handling logic. 

### Short Circuiting Routing
One thing you might want to do in middleware is to short circuit any further routing of a received activity. You can do that by simply using `return` without calling `next()`. Let's create a piece of middleware that will send a reply and prevent any further routing of the request anytime the user says "ping":

```cs
public async Task ReceiveActivity(IBotContext context, MiddlewareSet.NextDelegate next)
{
    var utterance = (context.Request.Text == null) ? "" : context.Request.Text.Trim().ToLower();

    if (utterance == "ping") 
    {
        context.Reply("pong");
        return;
    } 
    else 
    {
        await next();
    }
}
```

### Fallback Request Processing
Another thing thing you might need to do is conditionally process a request should nothing else handle it. This is easily accomplished using the trailing edge of the `ReceiveActivity()` method by checking the `context.Responses.Count` property. Let's create a simple piece of middleware that automatically says "I didn't understand", should the bot fail to handle the request:

```cs
public async Task ReceiveActivity(IBotContext context, MiddlewareSet.NextDelegate next)
{
    await next();

    if (context.Responses.Count == 0) 
    {
        context.Reply("I didn't understand.");
    }
}
```
