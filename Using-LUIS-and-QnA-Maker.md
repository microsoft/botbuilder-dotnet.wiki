Microsoft provides a couple of rich services which you can use to make your bot richer.
You can easily add rich Language Understanding to your bot using the [LUIS](https://www.luis.ai/home) service or add simple question and answer support to your bot using the [QnA Maker](https://qnamaker.ai/) service.

- [Installing Packages](#installing-packages)
- [Using LUIS](#using-luis)
- [Using QnA Maker](#using-qna-maker)

### Installing Packages
Either of these services can be added to your bot using the `Microsoft.Bot.Builder.Ai` library. The v4 SDK prerelease libraries are available from NuGet.

## Using LUIS
Add the following code in the MessagesController.cs file:
```csharp
using System.Threading.Tasks;
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Schema;

protected readonly BotFrameworkAdapter _adapter;

public MessagesController(BotFrameworkAdapter adapter)
{
    this._adapter = adapter;         
}
```
You can configure your bot to call your model for every message received from a user, by simply adding it to your bot's middleware stack. The top scoring intent will be available via the `context` object's `TopIntent` property:

```csharp
public Task ReceiveCallback(IBotContext context)
{
    switch (context.Request.Type)
    {
        case ActivityTypes.Message:
            var intent = context.Get<IRecognizedIntents>()?.TopIntent;
            switch (intent?.Name)
            {
                case null:
                case "None":
                    // Add app logic when there is no result.
                    context.Reply("Sorry, I don't understand.");
                    break;
                default:
                    // Add app logic for the recognition results.
                    context.Reply($"Intent: {intent.Name}, with {intent.Entities.Count} entities.");
                    break;
            }
            break;
    }
    return Task.CompletedTask;
}

[HttpPost]
public async Task<IActionResult> Post([FromBody]Activity activity)
{
    try
    {
        await _adapter.ProcessActivity(this.Request.Headers["Authorization"].FirstOrDefault(), activity, ReceiveCallback);
        return this.Ok();
    }
    catch (UnauthorizedAccessException)
    {
        return this.Unauthorized();
    }
}
```
Add the following using statements in the Startup.cs file:
```csharp
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.Ai;
using Microsoft.Bot.Builder.BotFramework;
```

Add the `LuisRecognizerMiddleware` that is bound to your LUIS model in the ConfigureServices method:
```csharp
services.AddSingleton<BotFrameworkAdapter>(_ =>
{
    return new BotFrameworkAdapter(
        new ConfigurationCredentialProvider(Configuration))
        .Use(new LuisRecognizerMiddleware(
            "<Id>",
            "<Key>"));
});
```

## Using QnA Maker
First, add `QnAMakerMiddleware` that is bound to your knowledge base in the MessagesController.cs file.

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.Ai;
using Microsoft.Bot.Builder.BotFramework;
using Microsoft.Bot.Schema;

private static readonly HttpClient _httpClient = new HttpClient();

static BotFrameworkAdapter adapter;

public MessagesController(IConfiguration configuration)
{
    if (adapter == null)
    {
        var qnaOptions = new QnAMakerMiddlewareOptions
        {
            // add subscription key and knowledge base id
            SubscriptionKey = "<Key>",
            KnowledgeBaseId = "<Id>"
        };
        adapter = new BotFrameworkAdapter(new ConfigurationCredentialProvider(configuration))
            // add QnA middleware 
            .Use(new QnAMakerMiddleware(qnaOptions, _httpClient));
    }
}
```

The bot will query the knowledge base for every message received from a user. If a match is found, it is placed in the `context` object's `Responses` property:

```csharp
private Task BotReceiveHandler(IBotContext context, MiddlewareSet.NextDelegate next)
{
  if (context.Request.Type == ActivityTypes.Message && context.Responses.Count == 0)
     {
          // add app logic when QnA Maker doesn't find an answer
          context.Reply("No good match found in the KB.");
     }
  return Task.CompletedTask;
}
```
If no response is found, an appropriate message is displayed to the user. You can find the complete source code [here](https://github.com/Microsoft/botbuilder-dotnet/tree/master/samples/Microsoft.Bot.Samples.Ai.QnA).