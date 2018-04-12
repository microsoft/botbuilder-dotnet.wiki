Microsoft provides a couple of rich services which you can use to make your bot richer.
You can easily add rich Language Understanding to your bot using the [LUIS](https://www.luis.ai/home) service or add simple question and answer support to your bot using the [QnA Maker](https://qnamaker.ai/) service.

In this example, we're defining an `AiBot` in an `AiBot.cs` file.

- [NuGet Packages](#nuget-packages)
- [Using LUIS](#using-luis)
- [Using QnA Maker](#using-qna-maker)

## NuGet packages

[Add a reference](https://docs.microsoft.com/en-us/nuget/tools/package-manager-ui) to prerelease version `4.0.0-alpha2018041201` of the following NuGet packages:
- `Microsoft.Bot.Builder.Integration.AspNet.Core`
- `Microsoft.Bot.Builder.Ai.QnA` (required for QnA Maker)
- `Microsoft.Bot.Builder.Ai.Luis` (required for LUIS)

## Using LUIS
Update the `ConfigureServices` method in your `Startup.cs` file to add a `LuisRecognizerMiddleware` object bound to your LUIS model. You can configure your bot to call your model for every message received from a user, by simply adding it to your bot's middleware stack. The middleware stores the recognition results on the context object.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Bot.Builder.Ai.LUIS;
using Microsoft.Bot.Builder.BotFramework;
using Microsoft.Bot.Builder.Integration.AspNet.Core;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using System;
```
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton(_ => Configuration);
    services.AddBot<AiBot>(options =>
    {
        options.CredentialProvider = new ConfigurationCredentialProvider(Configuration);

        options.Middleware.Add(
            new LuisRecognizerMiddleware(
                new LuisModel("luisAppId", "subscriptionId", new Uri("luisModelBaseUrl"))));
    });
}
```
> **Note**:
> Use the app ID, subscription ID, and base URL for your LUIS model. The base URL will be "https://_region_.api.cognitive.microsoft.com/luis/v2.0/apps/", where _region_ is the region associated with the key you are using. Some examples of regions are, `westus`, `westcentralus`, `eastus2`, and `southeastasia`.
>
> You can find your base URL by logging into [www.luis.ai](https://www.luis.ai), going to the **Publish** tab, and looking at the **Endpoint** column under **Resources and Keys**. The base URL is the portion of the **Endpoint URL** before the subscription ID and other parameters.

Replace the code in the `AiBot.cs` file with the following:
```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Ai.LUIS;
using Microsoft.Bot.Schema;
using System.Threading.Tasks;

namespace Microsoft.Bot.Samples
{
    public class AiBot : IBot
    {
        public async Task OnTurn(ITurnContext context)
        {
            if (context.Activity.Type is ActivityTypes.Message)
            {
                // Get the recognition result from the context object.
                var result = context.Services.Get<RecognizerResult>(LuisRecognizerMiddleware.LuisRecognizerResultKey) as RecognizerResult;
                var topIntent = result?.GetTopScoringIntent();
                switch ((topIntent != null) ? topIntent.Value.key : null)
                {
                    case null:
                        // Add app logic when there is no result.
                        break;
                    case "None":
                        await context.SendActivity("Sorry, I don't understand.");
                        break;
                    case "Help":
                        await context.SendActivity("<here's some help>");
                        break;
                    case "Cancel":
                        // Cancel the process.
                        await context.SendActivity("<canceling the process>");
                        break;
                    default:
                        // Add app logic for the recognition results.
                        await context.SendActivity($"Intent: {topIntent.Value.key} ({topIntent.Value.score}).");
                        break;
                }
            }
        }
    }
}
```
Test your bot using the emulator.
> **Note**:
> Each time it's called, the LUIS middleware sends an event activity that includes a `LuisTraceInfo` object, which you can use to help debug your LUIS model.

## Using QnA Maker
Update the `ConfigureServices` method in your `Startup.cs` file to add a `QnAMakerMiddleware` object. You can configure your bot to check your knowledge base for every message received from a user, by simply adding it to your bot's middleware stack.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Bot.Builder.Ai.QnA;
using Microsoft.Bot.Builder.BotFramework;
using Microsoft.Bot.Builder.Integration.AspNet.Core;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using System;
```
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddSingleton(_ => Configuration);
    services.AddBot<AiBot>(options =>
    {
        options.CredentialProvider = new ConfigurationCredentialProvider(Configuration);

        options.Middleware.Add(new QnAMakerMiddleware(
            new QnAMakerMiddlewareOptions()
            {
                SubscriptionKey = "subscriptionKey",
                KnowledgeBaseId = "knowledgebaseId",
                EndActivityRoutingOnAnswer = true
            }));
    });
}
```
> **Note**:
> Use the subscription key and knowledge base ID for your QnA Maker knowledge base.

Setting the `EndActivityRoutingOnAnswer` option to true will short circuit the middleware pipeline if an answer is found in the knowledge base and sent to the user.

Replace the code in the `AiBot.cs` file with the following:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Schema;
using System.Threading.Tasks;

namespace Microsoft.Bot.Samples
{
    public class AiBot : IBot
    {
        public async Task OnTurn(ITurnContext context)
        {
            if (context.Activity.Type is ActivityTypes.Message)
            {
                // Add app logic for when QnA Maker doesn't find an answer.
                await context.SendActivity("No good match found in the KB.");
            }
        }
    }
}
```
If no response is found, an appropriate message is displayed to the user.
