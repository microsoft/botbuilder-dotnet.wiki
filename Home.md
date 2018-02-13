This repository contains code for the .NET version of the [Microsoft Bot Builder SDK](https://github.com/Microsoft/botbuilder-dotnet).
The 4.x version of the SDK is being actively developed and should therefore be used for **EXPERIMENTATION PURPOSES ONLY**.
Production bots should continue to be developed using the [v3 SDK](https://github.com/Microsoft/BotBuilder/tree/master/CSharp). In addition to the .NET SDK, Bot Builder supports creating bots in other popular programming languages like [JavaScript](https://github.com/Microsoft/botbuilder-js), [Python](https://github.com/Microsoft/botbuilder-python), and [Java](https://github.com/Microsoft/botbuilder-java).

## Getting Started

The v4 SDK consists of a series of [packages](https://github.com/Microsoft/botbuilder-dotnet/tree/master/libraries).
You can find these packages on [NuGet](https://www.nuget.org/), or to build them locally, see [Building the SDK](Building-the-SDK).

### Create a "Hello World" bot

Create a new ASP.NET Core Web Application:
- Target **.NET Core ASP.NET Core 2.0**.
- Pick the **Web API** project template.
- Select **No Authentication**.

Add references to the following packages:

```text
Microsoft.Bot.Builder
Microsoft.Bot.Builder.BotFramework
Microsoft.Bot.Connector
Microsoft.Bot.Connector.AspNetCore
Microsoft.Bot.Schema
```
Add a `default.html` file under the `wwwroot` folder.

Remove the two "launchUrl" properties, from the `launchSetting.json` file.

In the `Program.cs` file, change the namespace to `Microsoft.Bot.Samples`.

Update the `Startup.cs` file to this:
```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace Microsoft.Bot.Samples
{
    public class Startup
    {
        public Startup(IHostingEnvironment env)
        {
            var builder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json", optional: true, reloadOnChange: true)
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                .AddEnvironmentVariables();
            Configuration = builder.Build();
        }

        public IConfigurationRoot Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddSingleton(_ => Configuration);
            services.AddMvc();
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.UseDefaultFiles();
            app.UseStaticFiles();
            app.UseMvc();
        }
    }
}
```
The Web API template includes a pre-built `ValuesController` class in the `Controllers` folder.
Change the name of the file to `MessagesController.cs`, and modify this code as follows:
```csharp
using System;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Bot.Builder.BotFramework;
using Microsoft.Bot.Schema;
using Microsoft.Extensions.Configuration;

namespace Microsoft.Bot.Samples
{
    [Route("api/[controller]")]
    public class MessagesController : Controller
    {
        BotFrameworkAdapter _adapter;

        public MessagesController(IConfiguration configuration)
        {
            var bot = new Builder.Bot(new BotFrameworkAdapter(configuration));
            _adapter = (BotFrameworkAdapter)bot.Adapter;
            bot.OnReceive(async (context, next) =>
            {
                if (context.Request.Type == ActivityTypes.Message)
                {
                    context.Reply("Hello World");
                }
                await next();
            });
        }

        [HttpPost]
        public async Task<IActionResult> Post([FromBody]Activity activity)
        {
            try
            {
                await _adapter.Receive(this.Request.Headers["Authorization"].FirstOrDefault(), activity);
                return this.Ok();
            }
            catch (UnauthorizedAccessException)
            {
                return this.Unauthorized();
            }
        }
    }
}
```

Now start your bot (with or without debugging).
- Your `default.html` page will be displayed in a browser.
- Note the localhost port number for the page. You will need this information to interact with your bot.

To interact with your bot:
- Download the [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator).
- The start the emulator, connect to your bot, and say "hello" and the bot will respond with "Hello World" to every message.
- Use the localhost port number from the previous step to connect your bot while it is running locally. 
