The v4 SDK includes a new `Microsoft.Bot.Builder.MessageFactory` class, designed to ease the task of sending rich messages to the user.
The class is task oriented.
<!--Both classes are task oriented and designed to be used in concert.-->


- [Sending an image](#sending-an-image)
- [Sending a HeroCard with buttons](#sending-a-herocard-with-buttons)
- [Sending a carousel of cards](#sending-a-carousel-of-cards)
- [Sending suggested actions](#sending-suggested-actions)
- [Sending Adaptive Cards](#sending-adaptive-cards)

## NuGet packages

[Add a reference](https://docs.microsoft.com/en-us/nuget/tools/package-manager-ui) to prerelease version `4.0.0-alpha2018041201` of the following NuGet packages:
- `Microsoft.Bot.Builder.Integration.AspNet.Core`
- `Microsoft.Bot.Builder.Core.Extensions`

> **Note**: To use Adaptive Cards, you will also need to reference the `Microsoft.AdaptiveCards` NuGet package.

## Sending an image
To send the user a single piece of content like an image or a video, you can add an attachment to a message:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Core.Extensions;
using Microsoft.Bot.Schema;

// Create the activity and add an attachment and summary text.
var activity = MessageFactory.Attachment(
    new Attachment()
    {
        ContentUrl = "imageUrl.png",
        ContentType = "image/png"
    });
activity.Summary = "This message contains a linked image.";

// Send the activity as a reply to the user.
await context.SendActivity(activity);
```

## Sending a HeroCard with buttons
To compose a message with a hero card and button, you can attach a `HeroCard` to a message:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Core.Extensions;
using Microsoft.Bot.Schema;

// Create the activity and attach a Hero card and summary text.
var activity = MessageFactory.Attachment(
    new HeroCard(
        title: "White T-Shirt",
        images: new CardImage[] { new CardImage(url: "imageUrl.png") },
        buttons: new CardAction[]
        {
            new CardAction(title: "buy", type: ActionTypes.ImBack, value: "buy")
        })
    .ToAttachment());
activity.Summary = "This message contains a Hero Card attachment.";

// Send the activity as a reply to the user.
await context.SendActivity(activity);
```

## Sending a carousel of cards
You can send a list of cards to the user that can be flipped through as a carousel:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Core.Extensions;
using Microsoft.Bot.Schema;

// Create the activity and attach a set of Hero cards and summary text.
var activity = MessageFactory.Carousel(
    new Attachment[]
    {
        new HeroCard(
            title: "title1",
            images: new CardImage[] { new CardImage(url: "imageUrl1.png") },
            buttons: new CardAction[]
            {
                new CardAction(title: "button1", type: ActionTypes.ImBack, value: "item1")
            })
        .ToAttachment(),
        new HeroCard(
            title: "title2",
            images: new CardImage[] { new CardImage(url: "imageUrl2.png") },
            buttons: new CardAction[]
            {
                new CardAction(title: "button2", type: ActionTypes.ImBack, value: "item2")
            })
        .ToAttachment(),
        new HeroCard(
            title: "title3",
            images: new CardImage[] { new CardImage(url: "imageUrl3.png") },
            buttons: new CardAction[]
            {
                new CardAction(title: "button3", type: ActionTypes.ImBack, value: "item3")
            })
        .ToAttachment()
    });
activity.Summary = "This message contains a crousel of Hero Cards.";

// Send the activity as a reply to the user.
await context.SendActivity(activity);
```

## Sending suggested actions
You can also create a message that contains a list of suggested actions (also known as "quick replies") that will be shown to the user for a single turn of the conversation:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Core.Extensions;
using Microsoft.Bot.Schema;

// Create the activity and add suggested actions and summary text.
var activity = MessageFactory.SuggestedActions(
    new CardAction[]
    {
        new CardAction(title: "red", type: ActionTypes.ImBack, value: "red"),
        new CardAction( title: "green", type: ActionTypes.ImBack, value: "green"),
        new CardAction(title: "blue", type: ActionTypes.ImBack, value: "blue")
    }, text: "Choose a color");
activity.Summary = "This message contains a set of suggested actions";

// Send the activity as a reply to the user.
await context.SendActivity(activity);
```

## Sending Adaptive Cards
You can also send an Adaptive Card as an attachment; however, only a few channels currently support Adaptive Cards.

> **Note**: You should test this feature with the channels your bot will use to determine whether those channels support Adaptive Cards.

```csharp
using AdaptiveCards;
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Core.Extensions;
using Microsoft.Bot.Schema;

// Create the activity and add an adaptive card and summary text.
var card = new AdaptiveCard();
card.Body.Add(new TextBlock()
{
    Text = "<title>",
    Size = TextSize.Large,
    Wrap = true,
    Weight = TextWeight.Bolder
});
card.Body.Add(new TextBlock() { Text = "<message text>", Wrap = true });
card.Body.Add(new TextInput()
{
    Id = "Title",
    Value = string.Empty,
    Style = TextInputStyle.Text,
    Placeholder = "Title",
    IsRequired = true,
    MaxLength = 50
});
card.Actions.Add(new SubmitAction() { Title = "Submit", DataJson = "{ Action:'Submit' }" });
card.Actions.Add(new SubmitAction() { Title = "Cancel", DataJson = "{ Action:'Cancel'}" });
var activity = MessageFactory.Attachment(new Attachment(AdaptiveCard.ContentType, content: card));
activity.Summary = "This message contains an adaptive card.";

// Send the activity as a reply to the user.
await context.SendActivity(activity);
```
