Middleware allows you to write rich plugins for your bots as well as people's bots. Here we'll show how to add and implement basic middleware, and show how it works. The SDK provides some middleware for you, for things such as state management, LUIS, QnAMaker, and translation. Take a look at the [Bot Builder SDK](https://github.com/Microsoft/botbuilder-dotnet) for more information.

### Adding Middleware

To add the middleware to your bot, add `options.Middleware.Add(new MyMiddleware());` method calls to your bot service options. In the example below, based on our basic HelloBot sample, two different pieces of middleware are added to our services with a new instance of each of those classes. 

**Startup.cs**
```cs
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton(_ => Configuration);
    services.AddBot<HelloBot>(options =>
    {
        options.CredentialProvider = new ConfigurationCredentialProvider(Configuration);
        options.Middleware.Add(new MyMiddleware());
        options.Middleware.Add(new MyOtherMiddleware());
    });
}
```

### Implementing your Middleware

Each piece of middleware inherits from `IMiddleware` and always implements `OnProcessRequest()`, which is run on every activity that gets sent to your bot. 
For each piece of middleware added, `OnProcessRequest()` gets a chance to modify the context object or perform a task, such as logging, before allowing other middleware or bot logic to interact with the context object as it continues down the pipeline.

**ExampleMiddleware.cs**
```cs
public class MyMiddleware : IMiddleware
    {
        public async Task OnProcessRequest(IBotContext context, MiddlewareSet.NextDelegate next)
        {            
            // This simple middleware reports the request type and if we responded
            await context.SendActivity($"Request type: {context.Request.Type}");
            
            await next();            

            // Report if any responses were recorded
            string response = context.Responded ? "yes" : "no";
            await context.SendActivity($"Responded?  {response}");

        }
    }

    public class MyOtherMiddleware : IMiddleware
    {
        public async Task OnProcessRequest(IBotContext context, MiddlewareSet.NextDelegate next)
        {
            // simple middleware to add an additional send activity
            await context.SendActivity($"My other middleware just saying Hi before the bot logic");

            await next();
        }
    }

```

Calling `next()` causes execution to continue to the next piece of middleware. The ability to choose when execution is passed on allows you to write code that runs **after** the rest of the middleware stack has run. We can take action on the 'trailing edge' of `OnProcessRequest()`, after the bot logic and other middleware has run.  In the example above, `MyMiddleware` did just that, reporting if we responded for this context object, before passing execution back up the pipeline.

### Short circuit routing

In some cases, you may want to stop any further processing of the received activity, which we call short-circuiting. This is useful for cases where the middleware completely takes care of a request, provides an easy response for specific commands, or otherwise can handle an incoming request without the bot logic needing to see it.

Let's create a piece of middleware that will send a reply and prevent any further routing of the request anytime the user says "ping":

```cs
public class ExampleMiddleware : IMiddleware
{
    public async Task OnProcessRequest(IBotContext context, MiddlewareSet.NextDelegate next)
    {
        var utterance = context.Request?.AsMessageActivity()?.Text.Trim().ToLower();

        if (utterance == "ping") 
        {
            context.SendActivity("pong");
            return;
        } 
        else 
        {
            await next();
        }
    }
}
```

### Fallback processing

Another thing thing you might need to do is respond to a request that has not been responded to yet. This is easily accomplished using the trailing edge of the `OnProcessRequest()` method by checking the `context.Responded` property. Let's create a simple piece of middleware that automatically says "I didn't understand", should the bot fail to handle the request:

```cs
public async Task OnProcessRequest(IBotContext context, MiddlewareSet.NextDelegate next)
{
    await next();

    if (!context.Responded) 
    {
        context.SendActivity("I didn't understand.");
    }
}
```
> [!NOTE] 
> This might not work in all cases, such as when other middleware might be able to respond to the user or when the bot receives a message correctly but does not reply. Responding with an "I don't understand." would be misleading to our user.

### Adding activity handlers

Handlers are useful when you need to do something on every future activity for the current context object. Handlers are often added as lambda expressions, which you'll see in this example. Here, we're adding a  `OnSendActivity()` handler within our middleware code, however handlers can be added in bot code as well.

```cs
public Task OnProcessRequest(IBotContext context, MiddlewareSet.NextDelegate next)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        context.OnSendActivity(async (handlerContext, activities, handlerNext) => 
        { 
            // Add handler logic here
            await handlerNext(); 
        });

        // Continue bot code here
        // ...
    }
}
```

Unless otherwise intended, it is important to call `next()` within your handler, otherwise you will short-circuit the activity.