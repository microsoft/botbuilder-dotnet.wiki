The v4 SDK includes new static `Microsoft.Bot.Builder.MessageFactory` and `Microsoft.Bot.Builder.CardFactory` classes that are designed to ease the task of sending rich messages to the user. Both classes are task oriented and designed to be used in concert.


- [Sending an Image](#sending-an-image)
- [Sending a HeroCard with Buttons](#sending-a-herocard-with-buttons)
- [Sending a Carousel of Cards](#sending-a-carousel-of-cards)
- [Sending Suggested Actions](#sending-suggested-actions)

### Sending an Image
To send the user a single piece of content like an image or a video, you can add an attachment to a message:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Schema;

// Create the activity and add an attachment.
var activity = Activity.CreateMessageActivity();
Attachment attachment = new Attachment()
{
    ContentUrl = "http://example.com/sample.jpg",
    ContentType = "image/jpg"
};
activity.Attachments.Add(attachment);

// Copy the channel data and queue the activity.
activity.ChannelData = context.Request.ChannelData;
activity.ChannelId = context.Request.ChannelId;
activity.Conversation = context.Request.Conversation;
activity.From = context.Request.Recipient;
activity.ReplyToId = context.Request.From.Id;
activity.ServiceUrl = context.Request.ServiceUrl;
context.Responses.Add(activity);
```

### Sending a HeroCard with Buttons
To compose a message with a hero card and button, you can attach a `HeroCard` to a message:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Schema;

// Create the activity and attach a Hero card.
var activity = Activity.CreateMessageActivity();
var card = new HeroCard(
    title: "White T-Shirt",
    images: new CardImage[] { new CardImage(url: "https://example.com/whiteShirt.jpg") },
    buttons: new CardAction[] { new CardAction(text: "buy") });
activity.Attachments.Add(card.ToAttachment());

// Copy the channel data and queue the activity.
activity.ChannelData = context.Request.ChannelData;
activity.ChannelId = context.Request.ChannelId;
activity.Conversation = context.Request.Conversation;
activity.From = context.Request.Recipient;
activity.ReplyToId = context.Request.From.Id;
activity.ServiceUrl = context.Request.ServiceUrl;
context.Responses.Add(activity);
```

### Sending a Carousel of Cards
You can send a list of cards to the user that can be flipped through as a carousel:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Schema;

// Create the activity and attach a set of Hero cards.
var activity = Activity.CreateMessageActivity();
activity.AttachmentLayout = AttachmentLayoutTypes.Carousel;
activity.Attachments.Add(
    new HeroCard(
        title: "title1",
        images: new CardImage[] { new CardImage(url: "imageUrl1") },
        buttons: new CardAction[] { new CardAction(text: "button1") }
    ).ToAttachment());
activity.Attachments.Add(
    new HeroCard(
        title: "title2",
        images: new CardImage[] { new CardImage(url: "imageUrl2") },
        buttons: new CardAction[] { new CardAction(text: "button2") }
    ).ToAttachment());
activity.Attachments.Add(
    new HeroCard(
        title: "title3",
        images: new CardImage[] { new CardImage(url: "imageUrl2") },
        buttons: new CardAction[] { new CardAction(text: "button3") }
    ).ToAttachment());

// Copy the channel data and queue the activity.
activity.ChannelData = context.Request.ChannelData;
activity.ChannelId = context.Request.ChannelId;
activity.Conversation = context.Request.Conversation;
activity.From = context.Request.Recipient;
activity.ReplyToId = context.Request.From.Id;
activity.ServiceUrl = context.Request.ServiceUrl;
context.Responses.Add(activity);
```

### Sending Suggested Actions
You can also create a message that contains a list of suggested actions (also known as "quick replies") that will be shown to the user for a single turn of the conversation:

```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Schema;

// Create the activity and add suggested actions.
var activity = Activity.CreateMessageActivity();
activity.Text = "Which color would you like that in?";
activity.SuggestedActions =
    new SuggestedActions(
        actions: new CardAction[] {
            new CardAction(type: "imBack", text: "red", title: "red"),
            new CardAction(type: "imBack", text: "green", title: "green"),
            new CardAction(type: "imBack", text: "blue", title: "blue")
});

// Copy the channel data and queue the activity.
activity.ChannelData = context.Request.ChannelData;
activity.ChannelId = context.Request.ChannelId;
activity.Conversation = context.Request.Conversation;
activity.From = context.Request.Recipient;
activity.ReplyToId = context.Request.From.Id;
activity.ServiceUrl = context.Request.ServiceUrl;
context.Responses.Add(activity);
```
