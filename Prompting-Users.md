# Prompting users

A conversation flow between a bot and a user typically involves asking (prompting) the user for information, validating the user's response, and then acting on that information. The Prompts library offers a convenient way to prompt the user for information, and then recognize and validate the response. This topic reviews how to use prompts to gather information from the user, then discusses using the Prompts library to help do this.

First, let's examine a typical conversation flow between bot and user.

## Prompt-driven conversations
Many bot conversations involve the bot asking for information and the user providing it. For example, the bot may prompt the user with a question such as, "What is your name?", and the user responds with their name. Such *prompt-driven conversations* tend to follow a predictable flow and are easy to track.

Suppose you want your bot to ask a user's name, and then their telephone number. This is simple enough, using the context object:

```cs
context.Reply("Hello. What's your name?");
```

Similarly, asking for the phone number is easy:

```cs
context.Reply("What's your telephone number?");
```

But tracking which question is being answered can be challenging. A typical and very useful way to keep track is to use a *flag* to keep track of where you are in your conversation. When the flag is **false**, the question has not been asked yet. When **true**, the question has been asked, and the next response should contain the answer:

```cs
// GetValue("name") represents some function that returns a state variable telling
// whether we have asked for the user's name yet.
bool haveAskedName = GetValue("name");

MyBotMethod(IBotContext context)
{
    if(haveAskedName == false)
    {
        // Ask for the name.
        context.Reply("Hello. What's your name?");

        // Set flag to show we've asked for the name. We might save this out so the
        // next context object can pick it up in the haveAskedName definition at the
        // top.
        haveAskedName = true;
    }
    else
    {
        // Do something with the name.
        var name = context.Request.AsMessageActivity().Text;

        // Ask for the phone number.
        context.Reply("What's your telephone number?");
    }
}
```

You will likely use some variation of this strategy to track your bot's prompt-driven conversations.

## Using the Prompts library

The Prompts library makes it easier to ask prompting questions, then recognize and validate the answers received. To use the Prompts library, add a dependency reference to the `Microsoft.Bot.Builder.Prompts` assembly and include this `using` statement:

```cs
using Microsoft.Bot.Builder.Prompts;
```

Typically, you put the prompting logic in the **OnReceiveActivity** method or in a helper method called from **OnReceiveActivity**. To use a prompt from the Prompts library, you create a prompt object. You then prompt the user with the **Prompt** method, providing the context object and the wording of your prompt:

```cs
myPromptObject.Prompt(context, "Hello. What's your name?");
```

To receive input from the response to the prompt, use your prompts object's **Recognize** method to get a result. If that result is successful, you can read the validated response value, typically from the *Value* field:

```cs
var myResult = myPromptObject.Recognize(context);
if (myResult.Succeeded())
{
    var theValue = myResult.Value;
}
```

In some cases, as with **ConfirmPrompt**, there is no *Value* field, and the result of the validation is stored in a different field:

```cs
var myResult = myConfirmPromptObject.Recognize(context);
if (myResult.Succeeded())
{
    bool theValue = myConfirmResult.Confirmation;
}
```

The Prompts library contains many useful classes for common prompting situations. We'll look at several of them.

> ![NOTE]
> A useful trick is to make a helper class, basically a two-element class that includes:
>
> * A boolean flag (*Prompted*) to track whether the prompt has been given to the user
> * A value field (*Value*) to hold the value returned from the user
>
> We will use this strategy in each example.

<!-- *[**TBD** EXPLAIN WHY WE INHERIT FROM **StoreItem**]*-->

> ![NOTE]
> The following examples store the flag and value object as a `static` class field for the sake of convenience. For production, you want the flag to persist for the duration of the conversation, and the value potentially permanently. To persist values, use [Storage middleware]().

### TextPrompt

**TextPrompt** validates that the incoming message is only Unicode text, and does not include an image or other attachment.

Use **TextPrompt.Prompt()** to ask the user for a text value. On the next response from the user, use **TextPrompt.Recognize()** to verify that the response contains only text. If so, **result.Succeeded()** returns `true` and you can store the text value from *result.Value*. If **result.Succeeded()** returns `false`, then **TextPrompt.Recognize()** did not recognize the user's message as only text. In this sample, the bot replies that it didn't understand and reprompts the user for text.

```cs
// Internal helper class.
private class PromptTextState : StoreItem
{
    public bool Prompted { get; set; } = false;
    public string Value { get; set; } = string.Empty;
}

static PromptTextState textData = new PromptTextState();

public Task OnReceiveActivity(IBotContext context)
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
        // We have prompted, so we assume the user has entered their name.
        // Check that the result succeeded validation.
        TextResult result = await textPrompt.Recognize(context);
        if (result.Succeeded())
        {
            // Validation passed, so save the value and acknowledge getting it.
            textData.Value = result.Value;
            context.Reply($"You entered: \"{textData.Value}\"");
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

**ConfirmPrompt** validates that the incoming message is interpreted as a boolean value. Appropriate answers may include "true", "false", "yes", "no", "y", "n", "yep", "nope", and so forth. Responses such as "statue" and "54 meters" fail validation.

Use **ConfirmPrompt.Prompt()** to ask the user for a boolean value. On the next response from the user, use **ConfirmPrompt.Recognize()** to verify that the response contains a recognizable boolean value. If so, **result.Succeeded()** returns `true` and you can store the boolean value, which is found in *result.Confirmation*. If **result.Succeeded()** returns `false`, then **ConfirmPrompt.Recognize()** did not recognize the user's message as text. In this sample, the bot replies that it didn't understand and reprompts the user for a boolean value.

> ![NOTE] *result.Confirmation* will always have the value `false` whenever **result.Succeeded()** returns `false`.

```cs
// Internal helper class
private class PromptConfirmState : StoreItem
{
    public bool Prompted { get; set; } = false;
    public string bool? { get; set; } = null;
}

static PromptTextState textData = new PromptTextState();

public Task OnReceiveActivity(IBotContext context)
{
    ConfirmPrompt confirmPrompt = new ConfirmPrompt("en-us");

    if (!confirmData.Prompted)
    {
        // We haven't prompted yet, so ask for the information and set the flag.
        await confirmPrompt.Prompt(context, "Confirmed?");
        confirmData.Prompted = true;
    }
    else
    {
        // We have prompted, so we assume the user has entered their name.
        // Check that the result succeeded validation.
        ConfirmResult result = await confirmPrompt.Recognize(context);
        if (result.Succeeded())
        {
            // Validation passed, so save the value and acknowledge getting it.
            confirmData.Value = result.Confirmation;
            context.Reply($"Confirmed: {confirmData.Value}");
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

Use **PhoneNumberPrompt.Prompt()** to ask the user for a telephone number. On the next response from the user, use **PhoneNumberPrompt.Recognize()** to verify that the response was recognized as a valid possible phone number. If so, **result.Succeeded()** returns `true` and you can store the value from *result.Value*. If **result.Succeeded()** returns `false`, then **PhoneNumberPrompt.Recognize()** did not recognize the user's message as a valid phone number format. In this sample, the bot replies that it didn't understand and reprompts the user for a phone number.

> ![NOTE} The telephone number is returned as a `string` and not as a numeric type such as `int` or `long`.

```cs
// Internal helper class
private class PromptPhoneState : StoreItem
{
    public bool Prompted { get; set; } = false;
    public string Value { get; set; } = string.Empty;
}

public Task OnReceiveActivity(IBotContext context)
{
    PhoneNumberPrompt phonePrompt = new PhoneNumberPrompt("en-us");

    if (!phoneData.Prompted)
    {
        // We haven't prompted yet, so ask for the information and set the flag.
        await phonePrompt.Prompt(context, "Enter a US telephone number");
        phoneData.Prompted = true;
    }
    else
    {
        // We have prompted, so we assume the user has entered their name.
        // Check that the result succeeded validation.
        TextResult result = await phonePrompt.Recognize(context);
        if (result.Succeeded())
        {
            // Validation passed, so save the value and acknowledge getting it.
            phoneData.Value = result.Value;
            context.Reply($"Phone number: {phoneData.Value}");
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
The **NumberPrompt** class validates that the incoming message includes a valid number. Numbers can be numerical like 1, 47 and 20,000, and numbers can be words, like "one hundred and fifty-seven."

Use **NumberPrompt.Prompt()** to ask the user for a numeric value. On the next response from the user, use **NumberPrompt.Recognize()** to verify that the response was recognized as a valid number. If so, **result.Succeeded()** returns `true` and you can store the value from *result.Value*. If **result.Succeeded()** returns `false`, then **NumberPrompt.Recognize()** did not recognize the user's message as a valid number. In this sample, the bot replies that it didn't understand and reprompts the user for a number.

```csharp
// Internal helper class
public class PromptNumberState : StoreItem
{
    public bool Prompted { get; set; } = false;
    public int? Value { get; set; } = null;
}

public Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        // Until the value we want has been retrieved and stored, ask for the value.
        if (userData.Value == null)
        {
            GetTheNumberUsingPrompt(context);
        }
        else
        {
            // Continue with your app logic here.
            context.Reply("You said: " + context.Request.Text);
        }
    }

    return Task.CompletedTask;
}

// Gets a number from the user by using the Number Prompt.
private async void GetTheNumberUsingPrompt(IBotContext context)
{
    // Create a new number prompt object that expects an integer.
    NumberPrompt<int> numberPrompt = new NumberPrompt<int>("en-us");

    if (userData.Prompted == false)
    {
        // If the user has not been prompted to enter a number, prompt them.
        await numberPrompt.Prompt(context, "Enter an integer.");
        userData.Prompted = true;
    }
    else if (userData.Value == null)
    {
        // Check to see that the user response is recognized by the prompt object.
        NumberResult<int> result = await numberPrompt.Recognize(context);
        if (result.Succeeded())
        {
            // The response was recognized as an answer to our prompt. Store the value.
            userData.Value = result.Value;
            context.Reply($"You entered {userData.Value}.");
        }
        else
        {
            // The response was not recognized as an answer to our prompt. Ask again.
            context.Reply("I did not understand that.");
            await numberPrompt.Prompt(context, "Please enter an integer.");
        }
    }
}
```

### AgePrompt
The **AgePrompt** class validates that the incoming message includes a valid age. Ages can be values such as "47 years old," "six months old," or "two weeks old."

Use **AgePrompt.Prompt()** to ask the user for their age. On the next response from the user, use **AgePrompt.Recognize()** to verify that the response was recognized as a valid age. If so, **result.Succeeded()** returns `true` and you can store the value from *result.Value*. If **result.Succeeded()** returns `false`, then **AgePrompt.Recognize()** did not recognize the user's message as a valid age. In this sample, the bot replies that it didn't understand and reprompts the user for their age.

```csharp
// Internal helper class
public class PromptAgeState : StoreItem
{
    public bool Prompted { get; set; } = false;
    public float Age { get; set; } = float.NaN;
    public string Unit { get; set; } = null;
    public string Text { get; set; } = null;
}

public Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        // Until the user's age has been retrieved and stored, ask for their age.
        if (float.IsNaN(userAge.Age))
        {
            GetUserAgeUsingPrompt(context);
        }
        else
        {
            // Continue with your app logic here.
            context.Reply("You said: " + context.Request.Text);
        }
    }

    return Task.CompletedTask;
}

// Gets a number from the user by using the age prompt.
private async void GetUserAgeUsingPrompt(IBotContext context)
{
    // Create a new age prompt object.
    AgePrompt agePrompt = new AgePrompt("en-us");

    if (userAge.Prompted == false)
    {
        // If the user has not been prompted to enter their age, prompt them.
        await agePrompt.Prompt(context, "How old are you?");
        userAge.Prompted = true;
    }
    else if (float.IsNaN(userAge.Age))
    {
        // Check to see that the user response is recognized by the prompt object.
        NumberWithUnit result = await agePrompt.Recognize(context);
        if (result.Succeeded())
        {
            // The response was recognized as an answer to our prompt. Store the value.
            userAge.Age = result.Value;
            userAge.Unit = result.Unit;
            userAge.Text = result.Text;
            context.Reply($"You entered {userAge.Text}.");
        }
        else
        {
            // The response was not recognized as an answer to our prompt. Ask again.
            context.Reply("I did not understand that.");
            await agePrompt.Prompt(context, "Please enter your age. Typically, that will be a number, followed by \"years old.\"");
        }
    }
}
```

### RangePrompt

The **RangePrompt** class validates that the incoming message includes a valid range of numbers. Ranges can be "Between one and eight," "between 218 and 17," and "between -100 and one hundred."

Use **RangePrompt.Prompt()** to ask the user for a range of numbers. On the next response from the user, use **RangePrompt.Recognize()** to verify that the response was recognized as a valid range. If so, **result.Succeeded()** returns `true` and you can store the value from *result.Value*. If **result.Succeeded()** returns `false`, then **RangePrompt.Recognize()** did not recognize the user's message as a valid range. In this sample, the bot replies that it didn't understand and reprompts the user for their range.

```csharp
// Internal helper class
public class PromptRangeState : StoreItem
{
    public bool Prompted { get; set; } = false;
    public float Start { get; set; }
    public float End { get; set; }
    public string Text { get; set; }
}

public Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        // Until the value we want has been retrieved and stored, ask for the value.
        if (userRange.Text == null)
        {
            GetUserRangeUsingPrompt(context);
        }
        else
        {
            // Continue with your app logic here.
            context.Reply("You said: " + context.Request.Text);
        }
    }

    return Task.CompletedTask;
}

// Gets a number range from the user by using the range prompt.
private async void GetUserRangeUsingPrompt(IBotContext context)
{
    // Create a new number prompt object that expects an integer.
    RangePrompt<float> rangePrompt = new RangePrompt<float>("en-us");

    if (userRange.Prompted == false)
    {
        // If the user has not been prompted to enter a number, prompt them.
        await rangePrompt.Prompt(context, "Give me a range of numbers and I will give you a random number between those numbers.");
        userRange.Prompted = true;
    }
    else if (userRange.Text == null)
    {
        // Check to see that the user response is recognized by the prompt object.
        RangeResult result = await rangePrompt.Recognize(context);
        if (result.Succeeded())
        {
            // The response was recognized as an answer to our prompt. Store the value.
            userRange.Start = result.Start;
            userRange.End = result.End;
            userRange.Text = result.Text;

            Random rnd = new Random();
            context.Reply($"You entered {userRange.Text}.");
            context.Reply($"A random number in that range is {rnd.Next((int)Math.Ceiling((decimal)userRange.Start), (int)Math.Floor((decimal)userRange.End))}.");
        }
        else
        {
            // The response was not recognized as an answer to our prompt. Ask again.
            context.Reply("I did not understand that.");
            await rangePrompt.Prompt(context, "Please give me a range of numbers and I will give you a random number between those numbers.");
        }
    }
}
```

### Custom validator

The **Prompt** classs allows for custom validation methods to enhance the validation provided by the existing **Prompt** classes. Custom validation can written to validate credit card numbers, part numbers, or that responses are within a specific character limit.

In this sample, the **NumberPrompt** class verifies that a valid number was entered. Then, the **ValidateNumber** method verifies that the number is between one and ten. If the number was too big or too small, an appropriate error message is sent to the user, then they are asked to enter a number again.

```csharp
// Internal helper class
public class PromptNumberState : StoreItem
{
    public bool Prompted { get; set; } = false;
    public int? Value { get; set; } = null;
}

public Task OnReceiveActivity(IBotContext context)
{
    if (context.Request.Type == ActivityTypes.Message)
    {
        // Until the value we want has been retrieved and stored, ask for the value.
        if (userData.Value == null)
        {
            GetTheNumberUsingPrompt(context);
        }
        else
        {
            // Continue with your app logic here.
            context.Reply("You said: " + context.Request.Text);
        }
    }

    return Task.CompletedTask;
}

// Gets a number from the user by using the Number Prompt.
private async void GetTheNumberUsingPrompt(IBotContext context)
{
    // Create a new number prompt object that expects an integer.
    NumberPrompt<int> numberPrompt = new NumberPrompt<int>("en-us", ValidateNumber);

    if (userData.Prompted == false)
    {
        // If the user has not been prompted to enter a number, prompt them.
        await numberPrompt.Prompt(context, "Enter a number between one and ten.");
        userData.Prompted = true;
    }
    else if (userData.Value == null)
    {
        // Check to see that the user response is recognized by the prompt object.
        NumberResult<int> result = await numberPrompt.Recognize(context);
        if (result.Succeeded())
        {
            // The response was recognized as an answer to our prompt. Store the value.
            userData.Value = result.Value;
            context.Reply($"You entered {userData.Value}.");
        }
        else if (result.Status == RecognitionStatus.TooSmall)
        {
            context.Reply($"The number {result.Value} was less than one.");
            await numberPrompt.Prompt(context, "Please enter a number between one and ten.");
        }
        else if (result.Status == RecognitionStatus.TooBig)
        {
            context.Reply($"The number {result.Value} was greater than ten.");
            await numberPrompt.Prompt(context, "Please enter a number between one and ten.");
        }
        else
        {
            // The response was not recognized as an answer to our prompt. Ask again.
            context.Reply("I did not understand that.");
            await numberPrompt.Prompt(context, "Please enter a number between one and ten.");
        }
    }
}

// Validates that the number entered is between 1 and 10.
public Task ValidateNumber(IBotContext context, NumberResult<int> result)
{
    if (result.Value < 1)
    {
        result.Status = RecognitionStatus.TooSmall;
    }
    else if (result.Value > 10)
    {
        result.Status = RecognitionStatus.TooBig;
    }

    return Task.CompletedTask;
}
```