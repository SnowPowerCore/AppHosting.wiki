## Project description
This project aims to help you build a better architecture by delivering additional communication between `Xamarin.Forms` and `ASP.NET Core`-derived host. Please, head to [.NET Generic Host documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host) for more info about what is "host". If you need a better understanding of context here, please, read the entire **Fundamentals** section of [ASP.NET Core documentation](https://docs.microsoft.com/en-us/aspnet/core/getting-started).

## Highlights
### Host
Refer to the [ASP.NET Core overview - Host](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/#host) part. `AppHosting` behaves the same, with some additional processing involved (page & element building mechanisms, routes registering).

You can setup host initialization in your [platform-specific](Platform-projects) project. Example of Android's `MainActivity.cs` host part:
```C#
protected override async void OnCreate(Bundle savedInstanceState)
{
	//...
	var appHost = CreateMobileHostBuilder().Build();
	LoadApplication(
            await appHost.StartAsync<App>().ConfigureAwait(false));
}

public IAppHostBuilder CreateMobileHostBuilder() =>
	AppHost
            .CreateDefaultAppBuilder<Startup>(default)
            .ConfigureServices(ConfigureNativeServices)
            .UseAppVisualProcessor()
            .UseLegacyTabbedNavigation();
```

### Startup class
Refer to [App startup in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup?view=aspnetcore-5.0). `AppHosting` library introduces the same [Startup](Startup-class) class with additional `Xamarin.Forms` integration-related methods.

Sample `Startup.cs` file:
```C#
public class Startup : IAppStartup
{
    public void ConfigureServices(IServiceCollection services)
    {
        //...
    }

    public void ConfigurePage(IPageBuilder pageProcessing)
    {
        //...
    }

    public void ConfigureElement(IElementBuilder elementProcessing)
    {
        //...
    }

    public void RegisterRoutes()
    {
        //...
    }
}
```

### Middleware-based page & view component processing
This is similar to [ASP.NET Core Middlewares](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware), but designed for a page & view component processing. This feature enables you to write middlewares as modules and attach those modules on-demand by using attributes.

A couple of use-cases can help you understand this idea:
- Custom authentication middleware that is attached to pages and checks each time page is appearing that whether the current user is logged in, or not. If not, it swaps the main page with `UnauthorizedShell`, otherwise - with `AuthorizedShell`;
- Custom Bluetooth module that integrates into page's `ViewModel` and activates certain methods as you connect a device, send or receive data or encounter an error.

Explore all out-of-box middlewares and their related attributes in the **Features** section of sidebar.

### New commands attaching approach
Instead of having `ICommand` in your `ViewModel` and bind to it from the page, you may use [new commanding approach](Asynchronous-and-classic-commands) and define your commands in the code-behind class of your page or element.