The Bot Builder SDK takes a layered approach to bot development. A small core provides orchestration logic to manage the flow of activities (messages) into and out of your bot. The components below can be layered on top of this core to help bring your bot to life.

> jump to: [Activity Adapters](#activity-adapters) - [Conversation Managers](#conversation-managers) - [Intent and Entity Recognizers](#intent-and-entity-recognizers) - [Memory and Storage](#memory-and-storage) - [Middleware](#middleware) - [Other Services](#other-services)

## Activity Adapters

- **botbuilder-services** - Contains a `BotFrameworkAdapter` class for connecting to the [Microsoft Bot Framework](https://dev.botframework.com/) and the [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator).
- **botbuilder-node** - Contains a `ConsoleAdapter` class for chatting with a user from the command line via a console window.

## Conversation Managers

## Intent and Entity Recognizers

- **botbuilder-ai** - Contains a `LuisRecognizer` class for calling the [LUIS](https://www.luis.ai/home) service.
- [@microsoft/recognizers-text-suite](https://github.com/Microsoft/Recognizers-Text) - A suite of entity recognizers which can be used to recognizes things like dates and numbers in a users reply to a prompt.

## Memory and Storage 

- **botbuilder-azure** - Contains classes for persisting a bots state to Azure services like [Table Storage](https://azure.microsoft.com/en-us/services/storage/tables/).
- **botbuilder-node** - Contains a `FileStorage` class for persisting a bots state to disk.


## Middleware

## Other Services

- **botbuilder-ai** - Contains classes for calling Microsoft services like [QnA Maker](https://qnamaker.ai/) and the [Translator Text API](https://azure.microsoft.com/en-us/services/cognitive-services/translator-text-api/).


