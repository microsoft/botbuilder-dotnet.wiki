When you think about the exchange of messages between your bot and the user, you're probably thinking about the scenario where the user sends a message to your bot and your bot then replies to the user with a message of its own. We call this _reactive messaging_ and it's by far the most common flow that you should optimize your bot's code for.

It is possible, however, for your bot to initiate a conversation with the user by sending them a message first. We call this _proactive messaging_ and while the code you'll write to send a proactive message is very similar to what you'd write in the reactive case, there are a few differences that are worth exploring.

The first thing to note is that before you can send a proactive message to a user, the user will have to send at least one reactive style message to your bot. There are two reasons for this.

1. You need to get the user's `ConversationReference` and save it somewhere for future use. You can think of the conversation reference as the user's address, as it contains information about the channel they came in on, their user ID, the conversation ID, and even the server that should receive any future messages. This object is simple JSON and should be saved whole without tampering.

1. Most channels by policy won't let a bot initiate conversations with users they've never spoken to before. Depending on the channel the user might need to explicitly add the bot to a conversation or at a minimum send an initial message to the bot.

The following middleware uses the following steps to do this:
1. Saves the user's conversation reference when they say "subscribe".
2. Calls a subscription method.
3. Notifies the user that they've been subscribed.

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.Middleware;
using Microsoft.Bot.Schema;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Microsoft.Bot.Samples
{
    public class SubscribeMiddleware : IMiddleware, IReceiveActivity
    {
        private readonly BotFrameworkAdapter adapter;
        private readonly Dictionary<string, ConversationReference> conversations =
            new Dictionary<string, ConversationReference>();

        public SubscribeMiddleware(BotFrameworkAdapter adapter)
        {
            this.adapter = adapter;
        }

        public async Task ReceiveActivity(IBotContext context, MiddlewareSet.NextDelegate next)
        {
            var utterance = context.Request.AsMessageActivity()?.Text.Trim().ToLower();
            if (string.Equals(utterance, "subscribe"))
            {
                var reference = context.ConversationReference;
                var userId = reference.User.Id;
                conversations[reference.User.Id] = reference;

                SubscribeUser(userId);
                context.Reply("Thank You! We will message you shortly.");

                // Short circuit the messages pipeline.
                return;
            }

            await next();
        }

        private void SubscribeUser(string userId)
        {
            CreateContextForUser(userId, async (IBotContext context) =>
            {
                context.Reply("You've been notified!");
                await Task.Delay(2000);
            });
        }

        private async void CreateContextForUser(string userId, Func<IBotContext, Task> proactiveCallback)
        {
            var reference = conversations[userId];
            await adapter.ContinueConversation(reference, proactiveCallback);
        }
    }
}
```

The snippet uses a simple dictionary to store the reference to the user but you can replace this with your actual storage provider. Once the reference is successfully saved, it calls the `SubscribeUser` method and notifies the user that they're now subscribed.

The `SubscribeUser` method is what sets up the actual subscription. We've used a simple implementation that starts a 2 second timer and proactively messages the user once the timer elapses.

The `SubscribeUser` method sets a timer to call a `CreateContextForUser` method. That method retrieves the conversation reference for the user and then passes that to the bot adapter's `ContinueConversation` method. The created `context` object will be returned to the `proactiveCallback` handler and you're then free to do pretty much anything you would normally do in your controller's `OnReceiveActivity` handler. The caveats being:

- No activity was received so `context.Request` will be null.
- The bot calls each registered middleware only on its context created and post activity pipelines. Registered middleware will not be called on the receive activity pipeline. Again that's because no activity was actually received.