While the v4 SDK does not include a built-in prompt system, it provides some helper packages that make it pretty easy to ask the user questions.

- [Installing packages](#installing-packages)
- [Asking questions](#asking-questions)
- [Recognizing numbers](#recognizing-numbers)
<!-- - [Recognizing Booleans](#recognizing-booleans) -->
- [Recognizing Datetime](#recognizing-datetime)
<!-- - [Recognizing Attachments](#recognizing-attachments)
- [Prompting for Choices](#prompting-for-choices) -->

### Installing Packages
For number recognition, add the following [NuGet](https://www.nuget.org/) packages to your Visual Studio project.

```
Microsoft.Recognizers.Text
Microsoft.Recognizers.Text.Number
Microsoft.Recognizers.Text.DateTime
```

### Asking Questions
Asking the user a question is pretty simple. Add a `using` statement for `Microsoft.Bot.Builder` to your code, then add a `BotStateManager` to your bot's middleware stack. (The Bot Framework defines a few storage classes in `Microsoft.Bot.Builder.Storage` that you may find useful, too.) This will give your bot the ability to remember that it just asked the user a question when the user replies with their answer. Make sure the following ``using`` statements are in your ``MessagesController.cs`` file:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.Storage;
```

Then add the following code to the **ReceiveHandler** method in ``MessagesController.cs``:

```csharp
if (context.Request.Type == ActivityTypes.Message)
{
    // Use context.State.ConversationProperties["flag"]
    //  as a flag for setting the user's name
    if (context.State.ConversationProperties["flag"] == null)
    {
        // Prompt user for name
        context.Reply("Hi. What's your name?");
        // Set flag to some non-null value
        context.State.ConversationProperties["flag"] = true;
    }
    else
    {
        // Save user's name in context.State.UserProperties["name"]
        var name = context.Request.AsMessageActivity().Text;
        context.State.UserProperties["name"] = name;
        // Greet user
        context.Reply($"Nice to meet you, {name}.");
        // Reset flag to null
        context.State.ConversationProperties["flag"] = null;
    }
}
```

On the first turn with the user, the `context.State.ConversationProperties["flag"]` property will be `null`, so we simply set it and ask the user for their name. When the user replies, the field will have been set to some value other than `null`. This will cause us to fall through to the `else` block, where we save their response as State.User["name"]. 

This pattern can easily be extended to ask the user a sequence of questions.

```csharp
if (context.Request.Type == ActivityTypes.Message)
{
    // Use context.State.ConversationProperties["flag"] as
    //  a flag for setting the user's name and location
    if (context.State.ConversationProperties["flag"] == null)
    {
        // Prompt user for name
        context.Reply("Hi. What's your name?");
        // Set flag to show that the name has been received
        context.State.ConversationProperties["flag"] = "nameReceived";
    }
    else if (context.State.ConversationProperties["flag"] == "nameReceived")
    {
        // Save user's name in context.State.UserProperties["name"]
        var name = context.Request.AsMessageActivity().Text;
        context.State.UserProperties["name"] = name;
        // Greet user and prompt for location
        context.Reply($"Nice to meet you, {name}. Where do you live?");
        // Set flag to some non-null value other than "nameReceived"
        context.State.ConversationProperties["flag"] = "done";
    }
    else
    {
        // Save user's location in context.State.UserProperties["location"]
        var location = context.Request.AsMessageActivity().Text;
        context.State.UserProperties["location"] = location;
        // Respond to user
        context.Reply($"Oh... I've heard of {location}. It sounds like a lovely place.");
        // Reset flag to null
        context.State.ConversationProperties["flag"] = null;
    }
}
```

There are any number of other approaches you could take to track where this bot is conversationally with the user, but they will all likely build off this simple pattern.

### Recognizing Numbers
The [Microsoft/Recognizers-Text](https://github.com/Microsoft/Recognizers-Text) project on GitHub makes the built-in entity recognizers that [LUIS](https://www.luis.ai/home) uses available for use in your own bot. For .NET, these are available in the `Microsoft.Recognizers.Text` and `Microsoft.Recognizers.Text.Number` package dependencies. Detailed samples are available on the projects GitHub repo. I'll show a few code snippets for some of the more common usage patterns.

Recognizing numbers in both numerical ("87") and word ("eighty-seven") is easily accomplished using the ``NumberModel`` class. Add the following ``using`` statements in ``MessagesController.cs``:

```csharp
using Microsoft.Recognizers.Text;
using Microsoft.Recognizers.Text.Number;
using System.Linq;
```

and, as an example, include the following code in the **ReceiveHandler** method in ``MessagesController.cs``:

```csharp
if (context.Request.Type == ActivityTypes.Message)
{
    // Use context.State.ConversationProperties "promptedFlag"]
    //  to track whether we have prompted for an integer
    if (context.State.ConversationProperties["promptedFlag"] == null)
    {
        // Prompt user for an integer
        context.State.ConversationProperties["promptedFlag"] = true;
        context.Reply("Enter an integer.");
    }
    else if (context.State.ConversationProperties["promptedFlag"] == true)
    {
        // Recognize number
        NumberModel numberModel = (NumberModel)NumberRecognizer.Instance.GetNumberModel(Culture.English);
        var result = numberModel.Parse(context.Request.AsMessageActivity().Text);

        if (long.TryParse(result[0].Resolution.Values.FirstOrDefault().ToString(), out long n))
        {
            context.Reply($"You entered: {n}");
        }
        else
        {
            context.Reply("Invalid number. Enter an integer.");
        }
    }
}
```





<!--
### Recognizing Booleans
You can use the BooleanModel to recognize yes/no responses as boolean true/false:

```JavaScript
const Recognizers = require('@microsoft/recognizers-text-options');

const booleanModel = Recognizers.OptionsRecognizer.instance.getBooleanModel('en-us');

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for a boolean
                context.state.conversation.prompt = 'boolean';
                context.reply(`Say "yes" or "no".`);
            } else if (context.state.conversation.prompt === 'boolean') {
                // Recognize boolean
                const results = booleanModel.parse(context.request.text);
                if (results.length > 0 && results[0].resolution) {
                    const value = results[0].resolution.value;
                    context.reply(`You entered: ${value}`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(`Not recognized. Say "yes" or "no".`);
                }
            }
        }
    });
```
-->

### Recognizing **DateTime**
The **DateTime** class recognizes a wide range of date and time expressions and is compatible with LUIS's [datetimev2 entities](https://docs.microsoft.com/en-us/azure/cognitive-services/luis/pre-builtentities#use-a-prebuilt-datetimev2-entity). Add the following ``using`` statement in ``MessagesController.cs``:

```csharp
using Microsoft.Recognizers.DateTime;
```

and, as an example, include the following code in the **ReceiveHandler** method in ``MessagesController.cs``:

```csharp
if (context.Request.Type == ActivityTypes.Message)
{
    if (context.State.ConversationProperties["datetime"] == null)
    {
        // Prompt user for a datetime
        context.State.ConversationProperties["datetime"] = true;
        context.Reply("Enter a date or time.");
    }
    else if (context.State.ConversationProperties["datetime"] == true)
    {
        try
        {
            // Recognize datetime
            DateTime result = DateTime.Parse(context.Request.AsMessageActivity().Text);
            context.Reply($"Date recognized: {result.ToString()}");
            context.State.ConversationProperties["datetime"] = null;
        } catch
        {
            context.Reply("Invalid date. Enter a date or time.");
        }
    }
}
```

<!-- 
### Recognizing Attachments
Prompting the user to upload an image and then recognizing the uploaded attachment is simply a matter of looking at the `context.request.attachments` field instead of `context.request.text`:

```JavaScript
const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for an image
                context.state.conversation.prompt = 'image';
                context.reply(`Send me an image.`);
            } else if (context.state.conversation.prompt === 'image') {
                // Recognize uploaded attachment
                const attachments = context.request.attachments || [];
                if (attachments.length > 0) {
                    context.reply(`You uploaded ${attachments.length} image(s)`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(`I didn't get anything. Please upload an image.`);
                }
            }
        }
    });
```

### Prompting for Choices
With the [botbuilder-choices](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-choices/README.md) package you can use the [ChoiceStyler](https://github.com/Microsoft/botbuilder-js/tree/master/doc/botbuilder-choices/classes/botbuilder_choices.choicestyler.md) to generate a rich prompt with a dynamically formatted list of choices and the [recognizeChoices()](https://github.com/Microsoft/botbuilder-js/blob/master/doc/botbuilder-choices/README.md#recognizechoices) function to then identify the users selection:

```JavaScript
const { ChoiceStyler, recognizeChoices } = require('botbuilder-choices');

const choices = ['red', 'green', 'blue'];

const bot = new Bot(adapter)
    .use(new MemoryStorage())
    .use(new BotStateManager())
    .onReceive((context) => {
        if (context.request.type === 'message') {
            if (context.state.conversation.prompt === undefined) {
                // Prompt user for a choice
                context.state.conversation.prompt = 'choice';
                const prompt = ChoiceStyler.forChannel(context, choices, `Pick a color`);
                context.reply(prompt);
            } else if (context.state.conversation.prompt === 'choice') {
                // Recognize choice
                const results = recognizeChoices(context.request.text, choices);
                if (results.length > 0) {
                    const choice = results[0].resolution;
                    context.reply(`Choice recognized: ${JSON.stringify(choice)}`);
                    delete context.state.conversation.prompt;
                } else {
                    context.reply(ChoiceStyler.forChannel(context, choices, `I didn't get that. Pick a color`));
                }
            }
        }
    });
``` 
-->