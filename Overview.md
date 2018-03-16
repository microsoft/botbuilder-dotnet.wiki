The Bot Builder SDK v4 is a modular and extensible framework for developing bots. It provides libraries, samples, and tools to help you build and debug bots. With Bot Builder SDK v4, you can create bots in C#, JavaScript, Java, and Python.

A bot is an application than can communicate conversationally with a user. A bot may be as simple as a basic pattern matching algorithm that returns a response, or it may include artificial intelligence, complex conversational state, and integration with existing business services.

## Architecture
The SDK provides a variety of ways to build a bot application. There will be some variation in how your application code is built into your bot, based on the language-specific library you use and the particular elements of the SDK you use.

Aside from the components used to communicate with the Bot Connector Service, your bot application contains your application-specific logic and a collection of more application-independent middleware components.

### Activities, adapters, and bots
The Bot Connector Service uses JSON to exchange information between the bot and the user. The Bot Builder SDK wraps this information in a language-specific _activity_ object. The most common type of activity is a message, but there are other activity types that indicate when a participant has been added or removed from a conversation, when the bot has been added or removed from a user's contact list, and so on.

Incoming and outgoing activities are managed in the SDK by a _bot adapter_ that can communicate with a user over various channels. The adapter handles authentication, processes the activity, and sends any outbound activities through a connector back to the channel.

When you configure your application, you or the SDK creates an adapter and routes incoming requests on the `api/messages` endpoint to it. The adapter will pass incoming activities to your bot. You also define your _bot_ object and application-specific logic for processing incoming activities. Your bot can respond to activities using the _send activity_, _update activity_, and _delete activity_ methods on the object passed to the bot's _on receive handler_.
You also add _middleware_ (reusable components) to the adapter at configuration time.

> **Note**: Your application and the adapter will handle requests asynchronously; however, your business logic does not need to be request-response driven.

### Context objects
For each activity that your application receives, the adapter creates a new _context_ object that includes information about the channel, the sender, the conversation, and the received activity. This context object exists only for the processing of that one activity. Your bot is otherwise stateless.

### Middleware
Middleware are reusable components that you can add to the adapter at initialization. Middleware allows you to do additional processing on activities before or after your bot's on receive handler. The adapter processes incoming activities by calling each middleware's _process request handler_.

- You add middleware to the adapter at initialization time.
- The adapter processes activities through its middleware layers, _the pipeline_.
- Middleware can establish and persist state and react to incoming requests.
- Middleware can _short circuit_ the pipeline, so that subsequent middleware is not called.
- The order in which you add middleware to the adapter determines the order in which the adapter calls the middleware.
- The SDK provides some predefined middleware, but you can define your own.

The SDK is designed around middleware that represents application-independent components, such as:
- State middleware that persist and restore state information on the context object. The SDK includes conversation and user state middleware.
- Intent recognizers that analyze user messages to extrapolate the user's _intent_. The SDK includes LUIS, QnA Maker, and RegEx recognizers.
- Translation middleware that can recognize the input language and translate to another language, such as one that your application understands.

### Application pipeline
When the adapter receives an activity, it creates a context object and starts a receive activity pipeline. Middleware's and the bot's request handlers can both generate activities and register handlers for generated activities.

Each middleware component in a pipeline is responsible for invoking the next component in the pipeline, or short-circuiting the chain, if appropriate.

If the receive activity pipeline is not short circuited, the adapter calls your receive callback after the _leading edge_ of the pipeline completes and before the _trailing edge_ starts.

### Send, update, or delete an activity
The context object provides activity response methods to allow code to respond to an activity:
- The _send activity_ method sends one or more activities to the conversation.
- If supported by the channel, the _update activity_ method updates an activity within the conversation.
- If supported by the channel, the _delete activity_ method removes an activity from the conversation.

The context object's activity response method sends the activity information to each appropriate response handler that has been added to the context object up to that point. Each handler is responsible for invoking the next handler, or short-circuiting the chain if appropriate.
If the chain is not short circuited, the adapter send the response to the channel, after the leading edge of the chain completes and before the trailing edge starts.

### Register an activity response handler
To register a handler for a response to the **current** activity, use one of the following methods provided by the context object:
- The _on send activity_ method to register a handler for send activity responses.
- The _on update activity_ method to register a handler for update activity responses.
- The _on delete activity_ method to register a handler for delete activity responses.