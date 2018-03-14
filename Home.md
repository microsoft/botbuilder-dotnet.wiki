This repository contains code for the .NET version of the [Microsoft Bot Builder SDK](https://github.com/Microsoft/botbuilder-dotnet).
The 4.x version of the SDK is being actively developed and should therefore be used for **EXPERIMENTATION PURPOSES ONLY**.
Production bots should continue to be developed using the [v3 SDK](https://github.com/Microsoft/BotBuilder/tree/master/CSharp). In addition to the .NET SDK, Bot Builder supports creating bots in other popular programming languages like [JavaScript](https://github.com/Microsoft/botbuilder-js), [Python](https://github.com/Microsoft/botbuilder-python), and Java (coming soon).

## Getting Started

The Bot Builder SDK for .NET consists of a series of [packages](https://github.com/Microsoft/botbuilder-dotnet/tree/master/libraries).
You can find these packages on [NuGet](https://www.nuget.org/), or to build them locally, see [Building the SDK](Building-the-SDK).

### Pre-requisite
- Basic knowledge of [ASP.Net Core](https://docs.microsoft.com/aspnet/core/)
- Install [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator)

### Create a "Hello World" bot

In Visual Studio, create a new ASP.NET Core Web Application:
- Target **.NET Core ASP.NET Core 2.0**.
- Pick the **Empty** project template.
- Select **No Authentication**.

**Note**: The locally built packages and the ones published to NuGet are sometimes out of sync. This "Hello World" bot uses the NuGet packages.

[Add a reference](https://docs.microsoft.com/en-us/nuget/tools/package-manager-ui) to the `Microsoft.Bot.Builder.Integration.AspNet.Core` package, version `4.0.0-alpha2018031101`. This is a prerelease package and includes references to other Botbuilder packages that you will need:

```text
Microsoft.Bot.Builder
Microsoft.Bot.Builder.Core
Microsoft.Bot.Connector
Microsoft.Bot.Schema
```
Add a `default.html` file under the `wwwroot` folder.

In the `Program.cs` file, change the namespace to `Microsoft.Bot.Samples`.

Update the `Startup.cs` file to this:
```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Bot.Builder.BotFramework;
using Microsoft.Bot.Builder.Integration.AspNet.Core;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace Microsoft.Bot.Samples
{
    public class Startup
    {
        public IConfiguration Configuration { get; }

        public Startup(IHostingEnvironment env)
        {
            var builder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                .AddEnvironmentVariables();
            Configuration = builder.Build();
        }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddSingleton(_ => Configuration);
            services.AddBot<HelloBot>(options =>
            {
                options.CredentialProvider = new ConfigurationCredentialProvider(Configuration);
            });
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.UseDefaultFiles();
            app.UseStaticFiles();
            app.UseBotFramework();
        }
    }
}
```
Create a `HelloBot.cs` class file.
Update the file to this:
```csharp
using Microsoft.Bot.Builder;
using Microsoft.Bot.Schema;
using System.Threading.Tasks;

namespace Microsoft.Bot.Samples
{
    public class HelloBot : IBot
    {
        public Task OnReceiveActivity(IBotContext context)
        {
            if (context.Request.Type is ActivityTypes.Message)
            {
                context.Reply($"Hello world.");
            }

            return Task.CompletedTask;
        }
    }
}
```

Now start your bot (with or without debugging).
- Your `default.html` page will be displayed in a browser.
- Note the localhost port number for the page. You will need this information to interact with your bot.

To interact with your bot:
- Start the emulator and connect it to your bot by entering the URL from the previous step. Your URL will look something like this: `http://localhost:portNumber/api/messages` 
- Type "hello", and the bot will respond with "Hello World" to every message. 
