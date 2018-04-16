## Prompting users

A conversation flow between a bot and a user often involves asking (prompting) the user for information, validating the user's response, and then acting on that information. The Dialogs library offers a convenient way to build an applications that prompts the user for information, and then recognizes and validates the responses. This topic reviews how to use dialogs and prompts to gather information from the user, then discusses using the Dialogs library to help do this.

> **NOTE**  
> This topic describes the use of the Dialogs library included with Azure Bot Service version 4. If you want to use prompting methodology similar to that used in version 3, see the **PromptDialog** class.

## Table of contents

* [Prompt-driven conversations](#prompt-driven-conversations)
* [Using the Dialog Prompts](#using-the-prompts-library)
    - [Validation and Retry](#validation-and-retry)
    - [Custom Validation](#custom-validation)
* [Waterfall](#waterfall)
* [Dialog](#dialog)

## Prompt-driven conversations

> **IMPORTANT**  
> The context object's lifetime lasts only for the duration of the [activity](Overview#activities-adapters-and-bots) that created it. To persist state values through the multiple activities that comprise a complete conversation, you must save those values out to persistent storage during the activity lifetime, then read them back into the new context object when the bot processes the next activity. The Bot Framework provides functionality that enables this state persistence. **This topic does not cover state persistence.**<!-- For more information, see the documentation on persistent storage.-->

First, let's examine a typical conversation flow between bot and user.

Many bot conversations involve the bot asking for information and the user providing it. For example, the bot may prompt the user with a question such as, "What is your name?", and the user responds with their name. Such *prompt-driven conversations* tend to follow a predictable flow.

Suppose you want your bot to ask a user's name, then their telephone number. This is simple enough using the context object. First the name:

```csharp
context.SendActivity("Hello. What's your name?");
```

Then the phone number:

```csharp
context.SendActivity("What's your telephone number?");
```

But keeping track of which question has been asked and which is being answered can be challenging. A common way to track such a conversation is to use a flag to mark where you are in the conversation; for example, whether or not you have asked a certain question. When the flag is **false**, the question has not been asked yet; when **true**, the question has been asked, and the next response should contain the answer.

```csharp
// context.Get("nameFlag") retrieves the value (if any) set in persistent storage for the
// flag "nameFlag". Similarly, context.Set("nameFlag", true) defines the value "nameFlag"
// in persistent storage and assigns it the value "true".
//
// For more information about persistent storage of values, see the documentation on
// persistent storage.

public async Task MyBotMethod(IBotContext context)
{
    if(context.Get("nameFlag") == null || context.Get("nameFlag") == false)
    {
        // Ask for the name.
        await context.SendActivity("Hello. What's your name?");

        // Set flag to show we've asked for the name. We might save this out so the
        // next context object can pick it up in the bool haveAskedName assignment
        // at the top.
        context.Set("nameFlag", true);
    }
    else
    {
        // Do something with the name.
        var name = context.Request.AsMessageActivity().Text;

        // Ask for the phone number. You might want a flag to track this, too.
        await context.SendActivity("What's your telephone number?");
    }
}
```

You will likely use some variation of this strategy to track your bot's prompt-driven conversations.

## Using the Dialog Prompts

The Dialogs library makes it easier to ask prompting questions, then recognize and validate the answers received. To use the Prompts library, add a dependency reference to the `Microsoft.Bot.Builder.Dialogs` assembly (either the DLL or through the NuGet package manager) and include this additional `using` statement:

```csharp
using Microsoft.Bot.Builder.Dialogs;
```

Usually you put the prompting logic in the bot object's **OnTurn** method as defined by the **IBot** interface.

However, before you use a prompt it is easiest to add it to a DialogSet. You can keep this DialogSet as a member of your IBot implementation and initialize it in the constructor.

```csharp
public class PromptBot : IBot
{
    private DialogSet _dialogs;

    public PromptBot()
    {
        _dialogs = new DialogSet();
        _dialogs.Add("number", new Builder.Dialogs.NumberPrompt<int>(Culture.English));
    }
```

In the actual implementation of the OnTurn function you will start by initializing a ConversationState object from the current turnContext. The next steps will be to create a DialogContext and then you will always call Continue. The Continue implementation understands the state of the prompt and we can examine this by looking at the DialogResult. If we don't have an Actiev dialog then we will be starting a new prompt. Otherwise we have the value. This is perhaps all simpler than it sounds as the following code illustrates:  

```csharp
    public async Task OnTurn(ITurnContext turnContext)
    {
        if (context.Request.Type == ActivityTypes.Message)
        {
            var state = ConversationState<ConversationData>.Get(turnContext);
            var dc = _dialogs.CreateContext(turnContext, state);
            await dc.Continue();
            var dialogResult = dc.DialogResult;
            if (!dialogResult.Active)
            {
                if (dialogResult.Result != null)
                {
                    var numberResult = (NumberResult<int>)dialogResult.Result;
                    await turnContext.SendActivity(
                        $"Bot received the number '{numberResult.Value}'.");
                }
                else
                {
                    await dc.Prompt("number", "Enter a number.");
                }
            }
        }
        // Other logic as needed
        return;
    }
}
```

> **NOTE**  
> Any asynchronous method call (one that uses **await**) must be used from within a method marked **async** that returns **void** or **Task**. Method calls from objects created from the Prompts library are asynchronous, so they must be used from within an **async** method. **OnReceiveActivity** itself is normally an **async** method. If you use a helper method instead of writing the code directly within **OnReceiveActivity**, as in the examples below, be sure to specify the helper method as **async** with a return type of **void** or **Task**.

As you can see in the example code the type of the result from a prompt will vary according to what type of Prompt you used. In this example we used a NumberPrompt<int> and so we will get a NumberResult<int>.

Most of the Prompts library class constructors require a string that specifies a culture for the object. These can easily be specified using the **Culture** enumeration from the **Microsoft.Recognizers.Text** assembly; for example, **Culture.English**.

The Prompts library contains many useful classes for common prompting situations. We'll look at several of them.

### Validation and Retry

One of the key features of a Prompt is that it will validate its input and keep prompting until that input matches what
it is expecting. In the previous example we had a NumberPrompt<int>. This prompt will not complete until it has received a number. You can specify different text to be used by the bot for subsequent retry turns, this is done when the prompt instance is created from the DialogContext. 

```csharp
   await dc.Prompt(
       "number",
       "Enter a number.",
       new PromptOptions
       {
           RetryPromptString = "It must be a number"
       });
```

Given something that can't be converted to a number this prompt will say "It must be a number." Under the covers the
prompts make us of the [Recognizers](https://github.com/Microsoft/Recognizers-Text) and in this particular case anything that can be converted to a number will be accepted.

### Custom Validation

When a prompt is created it may also be given a custom validator. This is code that executes when the input is received. For the NumberPrompt a custom validator might look something like this:

```csharp
private Task NumberValidator(IBotContext context, NumberResult<int> result)
{
    if (result.Value < 1)
    {
        result.Status = PromptStatus.TooSmall;
    }
    else if (result.Value > 10)
    {
        result.Status = PromptStatus.TooBig;
    }

    return Task.CompletedTask;
}
```

## Waterfall
In bot driven conversations it is often the case that the bot needs to present a series of prompts to the user
one after the other. The Dialog package contains a Waterfall class that is specifically designed to handle this scenario.
When using a waterfall it is added to the DialogSet in a similar manner to the prompt we saw earlier. Using a Waterfall
the IBot constructor will look like this:

```csharp
public class WaterfallAndPromptBot : IBot
{
    private DialogSet _dialogs;

    public WaterfallAndPromptBot()
    {
        _dialogs = new DialogSet();
        _dialogs.Add("waterfall", 
            new WaterfallStep[]
            {
                WaterfallStep1,
                WaterfallStep2,
                WaterfallStep3
            });
        _dialogs.Add("number", new Builder.Dialogs.NumberPrompt<int>(Culture.English));
    }
// ...
```

Where WaterfallStep1, WaterfallStep3 and WaterfallStep3 are functions we will define later. 

Although the Waterfall we will run consist of a number of prompt interactions we will use almost identical code in the
OnTurn function, except that we use the Begin function on the DialogContext when creating a Waterfall:


```csharp
    public async Task OnTurn(ITurnContext turnContext)
    {
        if (context.Request.Type == ActivityTypes.Message)
        {
            var state = ConversationState<ConversationData>.Get(turnContext);
            var dc = _dialogs.CreateContext(turnContext, state);

            await dc.Continue();
            var dialogResult = dc.DialogResult;

            if (!dialogResult.Active)
            {
                 if (dialogResult.Result != null)
                 {
                     await turnContext.SendActivity(
                         $"Waterfall concluded with '{dialogResult.Result}'.");
                 }
                 else
                 {
                     await dc.Begin("waterfall");
                 }
             }
        }
        // ...process other Activities
    }
```

The actual Waterfall logic is contained within functions referred to as Waterfall Steps. Typically a Waterfall Step will contain a prompt. Here are some examples:

```csharp
    private async Task WaterfallStep1(DialogContext dc, object args, SkipStepFunction next)
    {
        await dc.Context.SendActivity("step1");
        await dc.Prompt("number", "Enter a number.", new PromptOptions { RetryPromptString = "It must be a number" });
    }

    private async Task WaterfallStep2(DialogContext dc, object args, SkipStepFunction next)
    {
        if (args != null)
        {
            var numberResult = (NumberResult<int>)args;
            await dc.Context.SendActivity($"Thanks for '{numberResult.Value}'");
        }
        await dc.Context.SendActivity("step2");
        await dc.Prompt("number", "Enter a number.", new PromptOptions { RetryPromptString = "It must be a number" });
    }

    private async Task WaterfallStep3(DialogContext dc, object args, SkipStepFunction next)
    {
        if (args != null)
        {
            var numberResult = (NumberResult<int>)args;
            await dc.Context.SendActivity($"Thanks for '{numberResult.Value}'");
        }
        await dc.Context.SendActivity("step3");
        await dc.End("All Done!");
    }
```

## Dialog

Both the prompt classes and the Waterfall are subclasses of Dialog which is why the code to drive them is so similar. This also means they compose. Here we have used Waterfalls to drive a series of prompts. Another arrangement might be to
include a subset of our prompts in a Waterfall and then include that Waterfall in another Waterfall. You can subclass Dialog to create your own particular behavior or your own particular type of prompt.


