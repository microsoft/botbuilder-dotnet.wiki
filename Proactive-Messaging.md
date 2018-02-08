When you think about the exchange of messages between your bot and the user, you're probably thinking about the scenario where the user sends a message to your bot and your bot then replies to the user with a message of its own. We call this **Reactive Messaging** and it's by far the most common flow that you should optimize your bots code for.

It is possible, however, for your bot to initiate a conversation with the user by sending them a message first. We call this **Proactive Messaging** and while the code you'll write to send a proactive message is very similar to what you'd write in the reactive case, there are a few differences that's worth exploring.

The first thing to note is that before you can send a proactive message to a user, the user will have to send at least one reactive style message to your bot. There are two reasons for this. 

The first is you need to get the users [ConversationReference](https://github.com/Microsoft/botbuilder-dotnet/blob/master/libraries/Microsoft.Bot.Schema/ConversationReference.cs) and save it somewhere for future use. You can think of the conversation reference as the users address as it contains information about the channel they came in on, their user ID, the conversation ID, and even the server that should receive any future messages. This object is simple JSON and should be saved whole without tampering. 

The second reason you need to wait for the user to message your bot is that most channels by policy won't let a bot initiate conversations with users they've never spoken too before. Depending on the channel the user might need to explicitly add the bot to a conversation or at a minimum send an initial message to the bot.
