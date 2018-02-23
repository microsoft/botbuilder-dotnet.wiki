While the v4 SDK does not include a built-in prompt system, it provides some helper packages that make it pretty easy to ask the user questions.

- [Installing packages](#installing-packages)
- [Asking questions](#asking-questions)
- [Recognizing numbers](#recognizing-numbers)
- [Recognizing booleans](#recognizing-booleans)
- [Recognizing Datetime](#recognizing-datetime)
- [Recognizing attachments](#recognizing-attachments)
- [Prompting for choices](#prompting-for-choices)

### Installing Packages
For number recognition, add the following [NuGet](https://www.nuget.org/) packages to your Visual Studio project.

```
Microsoft.Recognizers.Text
Microsoft.Recognizers.Text.Number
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
// Use context.State.ConversationProperties["flag"] as a flag for setting the user's name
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
```

On the first turn with the user, the `context.State.ConversationProperties["flag"]` property will be `null`, so we simply set it and ask the user for their name. When the user replies, the field will have been set to some value other than `null`. This will cause us to fall through to the `else` block, where we save their response as State.User["name"]. 

This pattern can easily be extended to ask the user a sequence of questions.

```csharp
// Use context.State.ConversationProperties["flag"] as a flag
//  for setting the user's name and location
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
```

There are any number of other approaches you could take to track where this bot is conversationally with the user, but they will all likely build off this simple pattern.

### Recognizing Numbers
The [Microsoft/Recognizers-Text](https://github.com/Microsoft/Recognizers-Text) project on GitHub makes the built-in entity recognizers that [LUIS](https://www.luis.ai/home) uses available for use in your own bot. For .NET, these are available in the `Microsoft.Recognizers.Text` and `Microsoft.Recognizers.Text.Number` package dependencies. Detailed samples are available on the projects GitHub repo. I'll show a few code snippets for some of the more common usage patterns.

Recognizing numbers in both numerical ("87") and word ("eighty-seven") is easily accomplished using the ``NumberModel`` class. For example, add the following ``using`` statements in ``MessagesController.cs``:

```csharp
using Microsoft.Recognizers.Text;
using Microsoft.Recognizers.Text.Number;
using System.Linq;
```

and include the following code in the **ReceiveHandler** method in ``MessagesController.cs``:

```csharp
// Use context.State.ConversationProperties["promptedFlag"] to track
//  whether we have prompted for an integer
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
```

### Recognizing booleans
TBD

### Recognizing Datetime
TBD

### Recognizing attachments
TBD

### Prompting for choices
TBD