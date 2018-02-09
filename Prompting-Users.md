While the v4 SDK does not include a built-in prompt system, a couple of helper packages are provided that make it pretty easy to ask the user questions.

- [Installing Packages](#installing-packages)
- [Asking Questions](#asking-questions)
- [Recognizing Numbers](#recognizing-numbers)

### Installing Packages
For number recognition, add the following NuGet assemblies to your Visual Studio project dependencies.

```
Microsoft.Recognizers.Text
Microsoft.Recognizers.Text.Number
```

### Asking Questions
Asking the user a question is pretty simple. You'll need to add a `using` statement for `Microsoft.Bot.Builder` to your code, and then add a `BotStateManager` to your bot's middleware stack. (The Bot Framework defines a few storage classes in `Microsoft.Bot.Builder.Storage` that you may find useful, too.) This will give your bot the ability to remember that it just asked the user a question when the user replies with their answer:

```C#
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.Storage;
[...]

public static BotFrameworkAdapter adapter = null;
public static Bot bot = null;

// Key/Value storage type
IStorage storage = new Microsoft.Bot.Builder.Storage.FileStorage(System.IO.Path.GetTempPath());

bot = new Bot(adapter)
    .Use(new BotStateManager(storage))
    .OnReceive(async (context, next) =>
    {
        if (context.Request.Type == ActivityTypes.Message)
        {
            // Use State.Conversation["flag"] as a flag for setting the user's name
            if (context.State.Conversation["flag"] == null)
            {
                // Prompt user for name
                context.Reply("Hi. What's your name?");
                // Set flag to some non-null value
                context.State.Conversation["flag"] = true;
            }
            else
            {
                // Save user's name in State.User["name"]
                var name = context.Request.AsMessageActivity().Text;
                context.State.User["name"] = name;
                // Greet user
                context.Reply($"Nice to meet you, {name}.");
                // Reset flag to null
                context.State.Conversation["flag"] = null;
            }
        }
    });
```

On the first turn with the user, the `State.Conversation["flag"]` field will be `null`, so we simply set it and ask the user for their name. When the user replies, the field will have been set to some value other than `null`. This will cause us to fall through to the `else` block, where we save their response as State.User["name"]. 

This pattern can easily be extended to ask the user a sequence of questions.

```C#
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.Storage;
using System.Linq;
[...]

public static BotFrameworkAdapter adapter = null;
public static Bot bot = null;

// Key/Value storage type
IStorage storage = new Microsoft.Bot.Builder.Storage.FileStorage(System.IO.Path.GetTempPath());

bot = new Bot(adapter)
    .Use(new BotStateManager(storage))
    .OnReceive(async (context, next) =>
    {
        if (context.Request.Type == ActivityTypes.Message)
        {
            // Use State.Conversation["flag"] as a flag for setting the user's name and location
            if (context.State.Conversation["flag"] == null)
            {
                // Prompt user for name
                context.Reply("Hi. What's your name?");
                // Set flag to show that the name has been received
                context.State.Conversation["flag"] = "nameReceived";
            }
            else if (context.State.Conversation["flag"] == "nameReceived")
            {
                // Save user's name in State.User["name"]
                var name = context.Request.AsMessageActivity().Text;
                context.State.User["name"] = name;
                // Greet user and prompt for location
                context.Reply($"Nice to meet you, {name}. Where do you live?");
                // Set flag to some non-null value other than "nameReceived"
                context.State.Conversation["flag"] = "done";
            }
            else
            {
                // Save user's location in State.User["location"]
                var location = context.Request.AsMessageActivity().Text;
                context.State.User["location"] = location;
                // Respond to user
                context.Reply($"Oh... I've heard of {location}. It sounds like a lovely place.");
                // Reset flag to null
                context.State.Conversation["flag"] = null;
            }
        }
    });
```

There are any number of other approaches you could take to track where this bot is conversationally with the user, but they will all likely build off this simple pattern.

### Recognizing Numbers
The [Microsoft/Recognizers-Text](https://github.com/Microsoft/Recognizers-Text) project on GitHub makes the built-in entity recognizers that [LUIS](https://www.luis.ai/home) uses available for use in your own bot. For .NET, these are available in the `Microsoft.Recognizers.Text` and `Microsoft.Recognizers.Text.Number` package dependencies. Detailed samples are available on the projects GitHub repo. I'll show a few code snippets for some of the more common usage patterns.

Recognizing numbers in both numerical ("100") and word ("one hundred") is easily accomplished using the NumberModel.

```C#
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.Storage;
using Microsoft.Recognizers.Text;
using Microsoft.Recognizers.Text.Number;
using System.Linq;
[...]

public static BotFrameworkAdapter adapter = null;
public static Bot bot = null;

// Key/Value storage type
IStorage storage = new Microsoft.Bot.Builder.Storage.FileStorage(System.IO.Path.GetTempPath());
// We assume that context.State.User["PIN"] has already been populated

bot = new Bot(adapter)
    .Use(new BotStateManager(storage))
    .OnReceive(async (context, next) =>
    {
        if (context.Request.Type == ActivityTypes.Message)
        {
            if (context.State.Conversation["loggedIn"] == null)
            {
                if (context.State.Conversation["PINflag"] == null)
                {
                    // Set PINflag to indicate user has been asked for PIN
                    context.State.Conversation["PINflag"] = "PIN";
                    // Prompt user for PIN
                    context.Reply("What is your personal identification number (PIN)?");
                }
                else
                {
                    // Recognize PIN
                    string utterance = context.Request.AsMessageActivity()?.Text.Trim().ToLower();
                    NumberModel numberModel = (NumberModel)NumberRecognizer.Instance.GetNumberModel(Culture.English);
                    foreach (var entity in numberModel.Parse(utterance))
                    {
                        // Validate PIN; set State.Conversation["loggedIn"] to non-null
                        //   if State.User["PIN"] is the parsed value
                        if (string.Equals(context.State.User["PIN"], entity.Resolution.Values.FirstOrDefault()))
                        {
                            context.State.Conversation["loggedIn"] = true;
                        }
                    }

                    // Re-prompt if not a valid PIN
                    if (context.State.Conversation["loggedIn"] == null)
                    {
                        context.Reply("Sorry, that's not a valid personal identification number (PIN). What is your PIN?");
                    }
                    else
                    {
                        // You have the right PIN. Reset the PIN flag to null
                        context.State.Conversation["PINflag"] = null;
                        context.Reply("PIN verified.");
                    }
                }
            }
            else
            {
                context.Reply("You are already logged in.");
            }
        }
    });
```