> # Important
> The Prompts library is deprecated, and will be replaced by a new dialogs library. This page is no longer actively maintained. This topic will be updated once the dialogs library is available via NuGet.

## Prompting users

A conversation flow between a bot and a user often involves asking (prompting) the user for information, validating the user's response, and then acting on that information. The Prompts library offers a convenient way to prompt the user for information, and then recognize and validate the response. This topic reviews how to use prompts to gather information from the user, then discusses using the Prompts library to help do this.

> **NOTE**  
> This topic describes the use of the Prompts library included with Azure Bot Service version 4. If you want to use prompting methodology similar to that used in version 3, see the **PromptDialog** class.

## Table of contents

* [Prompt-driven conversations](#prompt-driven-conversations)
* [Using the Prompts library](#using-the-prompts-library)
    - [TextPrompt](#textprompt)
    - [ConfirmPrompt](#confirmprompt)
    - [PhoneNumberPrompt](#phonenumberprompt)
    - [NumberPrompt](#numberprompt)
    - [AgePrompt](#ageprompt)
    - [RangePrompt](#rangeprompt)
    - [Custom validator](#custom-validator)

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

## Using the Prompts library

The Prompts library makes it easier to ask prompting questions, then recognize and validate the answers received. To use the Prompts library, add a dependency reference to the `Microsoft.Bot.Builder.Prompts` assembly (either the DLL or through the NuGet package manager) and include this `using` statement:

```csharp
using Microsoft.Bot.Builder.Prompts;
```

Usually you put the prompting logic in the bot object's **OnReceiveActivity** method as defined by the **IBotContext** interface, or in a helper method called from within **OnReceiveActivity**.

```csharp
public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        // Process the message.
        // Prompting logic goes here.
    }

    // Other logic as needed

    return;
}
```

> **NOTE**  
> Any asynchronous method call (one that uses **await**) must be used from within a method marked **async** that returns **void** or **Task**. Method calls from objects created from the Prompts library are asynchronous, so they must be used from within an **async** method. **OnReceiveActivity** itself is normally an **async** method. If you use a helper method instead of writing the code directly within **OnReceiveActivity**, as in the examples below, be sure to specify the helper method as **async** with a return type of **void** or **Task**.

To use a prompt from the Prompts library, you create a prompt object. You then prompt the user with the object's **Prompt** method, providing the context object and the wording of your prompt:

```csharp
await myPromptObject.Prompt(context, "Hello. What's your name?");
```

To receive input from the response to the prompt, use your prompts object's **Recognize** method to get a result. If that result is successful, you can read the recognized response value, typically from the *Value* field:

```csharp
var myResult = await myPromptObject.Recognize(context);
if (myResult.Succeeded())
{
    var theValue = myResult.Value;
}
```

In some Prompts objects, as with **ConfirmPrompt**, there is no *Value* field, and the validated result is stored in a different field:

```csharp
var confirmPromptObject = new ConfirmPrompt(Culture.English);
var myConfirmResult = await confirmPromptObject.Recognize(context);

if (myConfirmResult.Succeeded())
{
    bool theValue = myConfirmResult.Confirmation;
}
```

Most of the Prompts library class constructors require a string that specifies a culture for the object. These can easily be specified using the **Culture** enumeration from the **Microsoft.Recognizers.Text** assembly; for example, **Culture.English**.

The Prompts library contains many useful classes for common prompting situations. We'll look at several of them.

> **NOTE**  
> A useful technique is to define a helper class, basically a two-element class that includes:
>
> * A boolean flag (*Prompted*) to track whether the prompt has been given to the user
> * A value field (*Value*) to hold the value returned from the user
>
> We will use this strategy in each example.

The following examples store the helper object as a **static** class field for the sake of convenience. For production, you should persist the flag for the duration of the conversation, and you may want to permanently store the value.

### TextPrompt

**TextPrompt** validates that the incoming message is only Unicode text, and does not include an image or other attachment.

Use **TextPrompt.Prompt()** to ask the user for a text value. On the next response from the user, use **TextPrompt.Recognize()** to verify that the response contains only text. If so, **result.Succeeded()** returns **true** and you can store the text value from *result.Value*. If **result.Succeeded()** returns **false**, then **TextPrompt.Recognize()** did not recognize the user's message as only text. In this sample, the bot replies that it didn't understand and reprompts the user for text.

```csharp
// Internal helper class.
private class PromptTextState
{
    public bool Prompted { get; set; } = false;
    public string Value { get; set; } = string.Empty;
}

static PromptTextState textData = new PromptTextState();

public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        GetTextUsingPrompt(context);
    }

    return Task.CompletedTask;
}

private async void GetTextUsingPrompt(IBotContext context)
{
    TextPrompt textPrompt = new TextPrompt();

    if (!textData.Prompted)
    {
        // We haven't prompted yet, so ask for the information and set the flag.
        await textPrompt.Prompt(context, "Enter some text");
        textData.Prompted = true;
    }
    else
    {
        // We have prompted, so we assume the user has entered some text.
        // Check that the result succeeded validation.
        TextResult result = await textPrompt.Recognize(context);
        if (result.Succeeded())
        {
            // Validation passed, so save the value and acknowledge getting it.
            textData.Value = result.Value;
            await context.SendActivity($"You entered: \"{textData.Value}\"");
        }
        else
        {
            // Validation failed, so reprompt.
            await textPrompt.Prompt(context, "I did not understand that. Please enter some text.");
        }
    }
}
```

### ConfirmPrompt

**ConfirmPrompt** validates that the incoming message is interpreted as a boolean value. Appropriate answers may include <!--"true", "false",--> "yes", "no", "y", "n", "yep", "nope", and so forth. Responses such as "pig" and "54 meters" fail validation.

Use **ConfirmPrompt.Prompt()** to ask the user for a boolean value. On the next response from the user, use **ConfirmPrompt.Recognize()** to verify that the response contains a recognizable boolean value. If so, **result.Succeeded()** returns **true** and you can store the boolean value, which is found in *result.Confirmation*. If **result.Succeeded()** returns **false**, then **ConfirmPrompt.Recognize()** did not recognize the user's message as a boolean value. In this sample, the bot replies that it didn't understand and reprompts the user for a boolean value.

> **NOTE**  
> The value of *result.Confirmation* is meaningful only when **result.Succeeded()** returns **true**. Whenever **result.Succeeded()** returns **false**, *result.Confirmation* will always have the default value of **false** and should be ignored.

```csharp
// Internal helper class
private class PromptConfirmState
{
    public bool Prompted { get; set; } = false;
    public bool? Value { get; set; } = null;
}

static PromptConfirmState confirmData = new PromptConfirmState();

public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        GetConfirmationUsingPrompt(context);
    }

    return Task.CompletedTask;
}

private async void GetConfirmationUsingPrompt(IBotContext context)
{
    ConfirmPrompt confirmPrompt = new ConfirmPrompt(Culture.English);

    if (!confirmData.Prompted)
    {
        // We haven't prompted yet, so ask for the information and set the flag.
        await confirmPrompt.Prompt(context, "Confirmed?");
        confirmData.Prompted = true;
    }
    else
    {
        // We have prompted, so we assume the user has entered a boolean value.
        // Check that the result succeeded validation.
        ConfirmResult result = await confirmPrompt.Recognize(context);
        if (result.Succeeded())
        {
            // Validation passed, so save the value and acknowledge getting it.
            confirmData.Value = result.Confirmation;
            await context.SendActivity($"Confirmed: {confirmData.Value}");
        }
        else
        {
            // Validation failed, so reprompt.
            await confirmPrompt.Prompt(context, "I did not understand that. Please enter a confirmation.");
        }
    }
}
```

### PhoneNumberPrompt
**PhoneNumberPrompt** validates that the incoming message appears to be a valid phone number, with sufficient digits, including only digits and appropriate symbols such as (), -, and +.

Use **PhoneNumberPrompt.Prompt()** to ask the user for a telephone number. On the next response from the user, use **PhoneNumberPrompt.Recognize()** to verify that the response was recognized as a valid possible phone number. If so, **result.Succeeded()** returns **true** and you can store the value from *result.Value*. If **result.Succeeded()** returns **false**, then **PhoneNumberPrompt.Recognize()** did not recognize the user's message as a valid phone number format. In this sample, the bot replies that it didn't understand and reprompts the user for a phone number.

> **NOTE**  
> The telephone number is returned as a `string` and not as a numeric type such as `int` or `long`.

```csharp
// Internal helper class
private class PromptPhoneState
{
    public bool Prompted { get; set; } = false;
    public string Value { get; set; } = string.Empty;
}

static PromptPhoneState phoneData = new PromptPhoneState();

public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        GetPhoneUsingPrompt(context);
    }

    return Task.CompletedTask;
}

private async void GetPhoneUsingPrompt(IBotContext context)
{
    PhoneNumberPrompt phonePrompt = new PhoneNumberPrompt(Culture.English);

    if (!phoneData.Prompted)
    {
        // We haven't prompted yet, so ask for the information and set the flag.
        await phonePrompt.Prompt(context, "Enter a US telephone number");
        phoneData.Prompted = true;
    }
    else
    {
        // We have prompted, so we assume the user has entered their phone number.
        // Check that the result succeeded validation.
        TextResult result = await phonePrompt.Recognize(context);
        if (result.Succeeded())
        {
            // Validation passed, so save the value and acknowledge getting it.
            phoneData.Value = result.Value;
            await context.SendActivity($"Phone number: {phoneData.Value}");
        }
        else
        {
            // Validation failed, so reprompt.
            await phonePrompt.Prompt(context, "I did not understand that. Please enter a US telephone number.");
        }
    }
}
```

### NumberPrompt
The **NumberPrompt** class validates that the incoming message includes a valid number. Numbers can be either numerical (such as 1, -47.3, and 20,000) or words (such as "one hundred and fifty-seven").

> **NOTE**  
> **NumberPrompt** is a generic method, and can be used to prompt for either integer (`int`) or floating point (`float`) values. The sample below prompts for an `int` value.
<!-- I tried uint, long, double, and decimal. None worked. They all compiled and ran, but no numbers were recognized, even simple integers, when using one of those four types. -->

Use **NumberPrompt.Prompt()** to ask the user for a numeric value. On the next response from the user, use **NumberPrompt.Recognize()** to verify that the response was recognized as a valid number. If so, **result.Succeeded()** returns **true** and you can store the value from *result.Value*. If **result.Succeeded()** returns **false**, then **NumberPrompt.Recognize()** did not recognize the user's message as a valid number. In this sample, the bot replies that it didn't understand and reprompts the user for a number.

```csharp
// Internal helper class
private class PromptNumberState
{
    public bool Prompted { get; set; } = false;
    public int? Value { get; set; } = null;
}

static PromptNumberState numberData = new PromptNumberState();

public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        GetTheNumberUsingPrompt(context);
    }

    return Task.CompletedTask;
}

// Gets a number from the user by using the Number Prompt.
private async void GetTheNumberUsingPrompt(IBotContext context)
{
    // Create a new number prompt object that expects an integer.
    NumberPrompt<int> numberPrompt = new NumberPrompt<int>(Culture.English);

    if (numberData.Prompted == false)
    {
        // If the user has not been prompted to enter a number, prompt them.
        await numberPrompt.Prompt(context, "Enter an integer.");
        numberData.Prompted = true;
    }
    else
    {
        // Check to see that the user response is recognized by the prompt object.
        NumberResult<int> result = await numberPrompt.Recognize(context);
        if (result.Succeeded())
        {
            // The response was recognized as a valid answer. Store the value.
            numberData.Value = result.Value;
            await context.SendActivity($"You entered {numberPrompt.Value}.");
        }
        else
        {
            // The response was not recognized as a valid answer. Ask again.
            await numberPrompt.Prompt(context, "I did not understand that. Please enter an integer.");
        }
    }
}
```

### AgePrompt
The **AgePrompt** class validates that the incoming message includes a valid age. Ages can be values such as "47 years old," "six months old," or "two weeks old."

Use **AgePrompt.Prompt()** to ask the user for their age. On the next response from the user, use **AgePrompt.Recognize()** to verify that the response was recognized as a valid age. If so, **result.Succeeded()** returns **true** and you can store the value from *result.Value*. If **result.Succeeded()** returns **false**, then **AgePrompt.Recognize()** did not recognize the user's message as a valid age. In this sample, the bot replies that it didn't understand and reprompts the user for their age.

```csharp
// Internal helper class
private class PromptAgeState
{
    public bool Prompted { get; set; } = false;
    public float? Age { get; set; } = null;
    public string Unit { get; set; } = null;
    public string Text { get; set; } = null;
}

static PromptAgeState ageData = new PromptAgeState();

public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        GetUserAgeUsingPrompt(context);
    }

    return Task.CompletedTask;
}

// Gets a number from the user by using the age prompt.
private async void GetUserAgeUsingPrompt(IBotContext context)
{
    // Create a new age prompt object.
    AgePrompt agePrompt = new AgePrompt(Culture.English);

    if (ageData.Prompted == false)
    {
        // If the user has not been prompted to enter their age, prompt them.
        await agePrompt.Prompt(context, "How old are you?");
        ageData.Prompted = true;
    }
    else
    {
        // Check to see that the user response is recognized by the prompt object.
        NumberWithUnit result = await agePrompt.Recognize(context);
        if (result.Succeeded())
        {
            // The response was recognized as a valid answer. Store the value.
            ageData.Age = result.Value;
            ageData.Unit = result.Unit;
            ageData.Text = result.Text;
            await context.SendActivity($"You entered {ageData.Text}.");
        }
        else
        {
            // The response was not recognized as a valid answer. Ask again.
            await agePrompt.Prompt(context, "I did not understand that. Please enter your age. Typically, that will be a number followed by \"years old.\"");
        }
    }
}
```

### RangePrompt

The **RangePrompt** class validates that the incoming message includes a valid range of numbers. Ranges can be "between one and eight," "between 218 and -17," and "between -100 and one hundred."

> **NOTE**  
> **RangePrompt** is a generic method. The sample below prompts for a `float` value.

Use **RangePrompt.Prompt()** to ask the user for a range of numbers. On the next response from the user, use **RangePrompt.Recognize()** to verify that the response was recognized as a valid range. If so, **result.Succeeded()** returns **true** and you can store the value from *result.Value*. If **result.Succeeded()** returns **false**, then **RangePrompt.Recognize()** did not recognize the user's message as a valid range. In this sample, the bot replies that it didn't understand and reprompts the user for their range.

```csharp
// Internal helper class
private class PromptRangeState
{
    public bool Prompted { get; set; } = false;
    public float Start { get; set; }
    public float End { get; set; }
    public string Text { get; set; }
}

static PromptRangeState rangeData = new PromptRangeState();

public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        GetUserRangeUsingPrompt(context);
    }

    return Task.CompletedTask;
}

// Gets a number range from the user by using the range prompt.
private async void GetUserRangeUsingPrompt(IBotContext context)
{
    // Create a new number prompt object that expects an integer.
    RangePrompt<float> rangePrompt = new RangePrompt<float>(Culture.English);

    if (rangeData.Prompted == false)
    {
        // If the user has not been prompted to enter a number, prompt them.
        await rangePrompt.Prompt(context, "Give me a range of numbers and I will give you a random number between those numbers.");
        rangeData.Prompted = true;
    }
    else
    {
        // Check to see that the user response is recognized by the prompt object.
        RangeResult result = await rangePrompt.Recognize(context);
        if (result.Succeeded())
        {
            // The response was recognized as a valid answer. Store the value.
            rangeData.Start = result.Start;
            rangeData.End = result.End;
            rangeData.Text = result.Text;

            Random rnd = new Random();
            await context.SendActivity($"You entered {rangeData.Text}.");
            await context.SendActivity($"A random number in that range is {rnd.Next((int)Math.Ceiling((decimal)rangeData.Start), (int)Math.Floor((decimal)rangeData.End))}.");
        }
        else
        {
            // The response was not recognized as a valid answer. Ask again.
            await rangePrompt.Prompt(context, "I did not understand that. Please give me a range of numbers and I will give you a random number between those numbers.");
        }
    }
}
```

### Custom validator

The **Prompt** class allows for custom validation methods to enhance the validation provided by the existing **Prompt** classes. Custom validation can be written for any purpose, such as to validate credit card numbers or part numbers, or to check that responses are within a specific character limit. The validator method (called **NumberValidator** in this sample) is passed into the prompt object constructor as a callback for the prompt validator to use.

In this sample, the **NumberPrompt** class verifies that a valid number was entered. Then the validator checks that the number is between one and ten. If the number is too big or too small, or if the user entered something other than a number, we send an appropriate error message to the user and ask them to enter a number again.

```csharp
// Internal helper class
public class PromptNumberState
{
    public bool Prompted { get; set; } = false;
    public int? Value { get; set; } = null;
}

public async Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        GetTheNumberUsingPrompt(context);
    }

    return Task.CompletedTask;
}

// Gets a number from the user by using the Number Prompt.
private async void GetCustomNumberUsingPrompt(IBotContext context)
{
    // Create a new number prompt object that expects an integer, and provide it with the validator callback.
    NumberPrompt<int> numberPrompt = new NumberPrompt<int>(Culture.English, NumberValidator);

    if (numberData.Prompted == false)
    {
        // If the user has not been prompted to enter a number, prompt them.
        await numberPrompt.Prompt(context, "Enter a number between 1 and 10.");
        numberData.Prompted = true;
    }
    else
    {
        // Check to see that the user response is recognized by the prompt object.
        NumberResult<int> result = await numberPrompt.Recognize(context);

        if (result.Succeeded())
        {
            // The response was recognized as a valid answer. Store the value.
            numberData.Value = result.Value;
            await context.SendActivity($"You entered {numberData.Value}.");
        }
        // Otherwise, the number was unrecognizable or out of range. Specify the error and ask again.
        else if (result.Status == PromptStatus.TooSmall)
        {
            await numberPrompt.Prompt(context, $"The number {result.Value} was too small. Please enter a number between 1 and 10.");
        }
        else if (result.Status == PromptStatus.TooBig)
        {
            await numberPrompt.Prompt(context, $"The number {result.Value} was too big. Please enter a number between 1 and 10.");
        }
        else
        {
            // The response was not recognized as a number. Ask again.
            await numberPrompt.Prompt(context, "I did not understand that. Please enter a number between 1 and 10.");
        }
    }
}

// This is our custom validator that we passed into the NumberPrompt constructor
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