If you want to continue to use a V3 dialog on a v4 environment we have a compatibility library called **Microsoft.Bot.Builder.Classic**

# To add a V3 Dialog to a V4 bot
Using a V3 dialog in a V4 bot is pretty straight-forward 
* add **Microsoft.Bot.Builder.Classic** package
* Update **Microsoft.Bot.Builder.Classic** namespaces
* Invoke your dialogs using V4 **ITurnContext** based **Conversation.SendAsync()** 

## Add reference Microsoft.Bot.Builder.Classic nuget package
This gives you a new assembly which has FormFlow, IDialog etc defined in it. 

## Change namespaces to use **Microsoft.Bot.Builder.Classic**
Any place you have a V3 dialog you were using **Microsoft.Bot.Builder** V3 namespace and you should now use the **Microsoft.Bot.Builder.Classic** namespace.  This means that V3 **Microsoft.Bot.Builder.Dialogs** should be **Microsoft.Bot.Builder.Classic.Dialogs**, etc.

## Add **using Microsoft.Bot.Schema**
The Activity objects were split out into different package/namespace, so that you could consume the schema independent of the Bot Framework network protocol parts which are in the Microsoft.Bot.Connector package. You will need to update your using statement as appropriate to your code.

## Invoke your V3 dialog 
To invoke your V3 dialog you still use Conversation.SendAsync, only now it takes a V4 ITurnContext instead of an Activity.

```CSharp
// invoke a Classic V3 IDialog 
await Conversation.SendAsync(turnContext, () => new EchoDialog());
```

# Sample 
The [EchoBot-Classic](https://github.com/Microsoft/botbuilder-dotnet/tree/master/samples/Microsoft.Bot.Samples.EchoBot-Classic) sample uses the **Microsoft.Bot.Builder.Classic** package to invoke a classic EchoDialog class.

# Troubleshooting

## Missing Method Exception on startup
There is a bug with .NET Standard that seems to happen when you take a older .NET 46 project and upgrade to 4.61 and then attempt to use a .NET standard library with it. Essentially, there are 2 different System.Net.Http assemblies that they try to dynamic swap out.  The workaround is to add a binding redirect to your web.config for System.Net.Http like so:

```javascript
<dependentAssembly>
    <assemblyIdentity name="System.Net.Http" publicKeyToken="B03F5F7F11D50A3A" culture="neutral" />
    <bindingRedirect oldVersion="0.0.0.0-4.2.0.0" newVersion="4.2.0.0" />
</dependentAssembly>
```
For gory details on this issue: https://github.com/dotnet/corefx/issues/25773

# Limitations
* The Microsoft.Bot.Builder.Classic is a .NET 4.61 library only, it does not work on .NET core

