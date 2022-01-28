## Project description
This project aims to help you build a better architecture by delivering additional communication between `Xamarin.Forms` and `ASP.NET Core`-derived host. Please, head to [.NET Generic Host documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host) for more info about what is "host". If you need a better understanding of context here, please, read the entire **Fundamentals** section of [ASP.NET Core documentation](https://docs.microsoft.com/en-us/aspnet/core/getting-started).

## Features introduction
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

### Configuration
Navigate to [Configuration](Configuration) page for information.

### Content root
By default, `AppHosting` uses current application directory as a content root directory. This is recommended behaviour, especially for iOS platform.