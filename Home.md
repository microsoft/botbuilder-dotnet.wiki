This repository contains code for the .NET version of the [Microsoft Bot Builder SDK](https://github.com/Microsoft/botbuilder-dotnet).
The 4.x version of the SDK is being actively developed and should therefore be used for **EXPERIMENTATION PURPOSES ONLY**.
Production bots should continue to be developed using the [v3 SDK](https://github.com/Microsoft/BotBuilder/tree/master/CSharp). In addition to the .NET SDK, Bot Builder supports creating bots in other popular programming languages like [JavaScript](https://github.com/Microsoft/botbuilder-js), [Python](https://github.com/Microsoft/botbuilder-python), and [Java](https://github.com/Microsoft/botbuilder-java).

## Getting Started

The v4 SDK consists of a series of [packages](https://github.com/Microsoft/botbuilder-dotnet/tree/master/libraries).
You can find these packages on [NuGet](https://www.nuget.org/), or to build them locally, see [Building the SDK](Building-the-SDK).

### Create a "Hello World" bot

In Visual Studio, create a new ASP.NET Core Web Application:
- Target **.NET Core ASP.NET Core 2.0**.
- Pick the **Empty** project template.
- Select **No Authentication**.

Add [references](https://docs.microsoft.com/en-us/nuget/tools/package-manager-ui) to the following packages. Note that these are prerelease packages, so select **Include prerelease** and use the v4.0.0 alpha packages.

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
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Builder.BotFramework;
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

        // This method gets called by the runtime.
        // Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddSingleton(_ => Configuration);
            services.AddMvc();

            services.AddSingleton<BotFrameworkAdapter>(_ =>
            {
                return new BotFrameworkAdapter(
                    new ConfigurationCredentialProvider(Configuration));
            });
        }

        // This method gets called by the runtime.
        // Use this method to configure the HTTP request pipeline.
        public void Configure(
            IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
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
Create a `Controllers` folder, and create within it a `MessagesController.cs` class file.
Update the file to this:
```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.Bot.Builder;
using Microsoft.Bot.Builder.Adapters;
using Microsoft.Bot.Schema;
using System;
using System.Linq;
using System.Threading.Tasks;

namespace Microsoft.Bot.Samples
{
    [Route("api/[controller]")]
    public class MessagesController : Controller
    {
        protected readonly BotFrameworkAdapter _adapter;

        public MessagesController(BotFrameworkAdapter adapter)
        {
            this._adapter = adapter;
        }

        public Task ReceiveCallback(IBotContext context)
        {
            if (context.Request.Type is ActivityTypes.Message)
            {
                context.Reply($"Hello world.");
            }

            return Task.CompletedTask;
        }

        [HttpPost]
        public async Task<IActionResult> Post([FromBody]Activity activity)
        {
            try
            {
                await _adapter.ProcessActivity(
                    this.Request.Headers["Authorization"].FirstOrDefault(),
                    activity, ReceiveCallback);
                return this.Ok();
            }
            catch (UnauthorizedAccessException)
            {
                return this.Unauthorized();
            }
            catch (InvalidOperationException e)
            {
                return this.NotFound(e.Message);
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
- Start the emulator and connect to your bot. Say "hello", and the bot will respond with "Hello World" to every message.
- Use the localhost port number from the previous step to connect your bot while it is running locally. 
