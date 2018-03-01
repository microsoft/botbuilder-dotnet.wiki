The v4 SDK includes a new `Microsoft.Bot.Builder.MessageFactory` class, designed to ease the task of sending rich messages to the user.
The class is task oriented.
<!--Both classes are task oriented and designed to be used in concert.-->


- [Sending an Image](#sending-an-image)
- [Sending a HeroCard with Buttons](#sending-a-herocard-with-buttons)
- [Sending a Carousel of Cards](#sending-a-carousel-of-cards)
- [Sending Suggested Actions](#sending-suggested-actions)

### Sending an Image
To send the user a single piece of content like an image or a video, you can add an attachment to a message:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Schema;

// Create the activity and add an attachment.
var activity = MessageFactory.Attachment(
    new Attachment()
    {
        ContentUrl = "http://example.com/sample.jpg",
        ContentType = "image/jpg"
    });

// Send the activity as a reply to the user.
context.Reply(activity);
```

### Sending a HeroCard with Buttons
To compose a message with a hero card and button, you can attach a `HeroCard` to a message:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Schema;

// Create the activity and attach a Hero card.
var activity = MessageFactory.Attachment(
    new HeroCard(
        title: "White T-Shirt",
        images: new CardImage[] { new CardImage(url: "https://example.com/whiteShirt.jpg") },
        buttons: new CardAction[] { new CardAction(title: "buy") })
    .ToAttachment());

// Send the activity as a reply to the user.
context.Reply(activity);
```

### Sending a Carousel of Cards
You can send a list of cards to the user that can be flipped through as a carousel:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Schema;

// Create the activity and attach a set of Hero cards.
var activity = MessageFactory.Carousel(
    new Attachment[]
    {
        new HeroCard(
            title: "title1",
            images: new CardImage[] { new CardImage(url: "imageUrl1") },
            buttons: new CardAction[] { new CardAction(title: "button1") })
        .ToAttachment(),
        new HeroCard(
            title: "title2",
            images: new CardImage[] { new CardImage(url: "imageUrl2") },
            buttons: new CardAction[] { new CardAction(title: "button2") })
        .ToAttachment(),
        new HeroCard(
            title: "title3",
            images: new CardImage[] { new CardImage(url: "imageUrl2") },
            buttons: new CardAction[] { new CardAction(title: "button3") })
        .ToAttachment()
    });

// Send the activity as a reply to the user.
context.Reply(activity);
```

### Sending Suggested Actions
You can also create a message that contains a list of suggested actions (also known as "quick replies") that will be shown to the user for a single turn of the conversation:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Schema;

// Create the activity and add suggested actions.
var activity = MessageFactory.SuggestedActions(new CardAction[] {
    new CardAction(type: "imBack", text: "red", title: "red"),
    new CardAction(type: "imBack", text: "green", title: "green"),
    new CardAction(type: "imBack", text: "blue", title: "blue")
});

// Send the activity as a reply to the user.
context.Reply(activity);
```
