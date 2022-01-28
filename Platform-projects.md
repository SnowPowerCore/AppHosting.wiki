## Introduction
Platform-specific project is an entry point where initialization of `AppHosting` happens. You create your `IAppHostBuilder` there (register [services](Startup-class), connect an [app visual processor](Application-visual-processing), link proper [navigation provider](Navigation-services)), build it and start.

### Android
Use `MainActivity.cs` file of your Android project (or any file that you decorate with `[Activity]` attribute).
> It is allowed to start your `IAppHost` asynchronously on Android, which is demonstrated in the bottom example of this section.

First, provide a method `CreateMobileHostBuilder` to create `IAppHostBuilder`. Example of such method is:
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
	AppHost
            .CreateDefaultAppBuilder<Startup>(default)
            .ConfigureServices(ConfigureNativeServices)
            .UseAppVisualProcessor()
            .UseLegacyTabbedNavigation();
```
`CreateDefaultAppBuilder` creates `IAppHostBuilder` with pre-configured parts: **content root**, **current environment** (requires your input on this, head to the [Environments](Environments) page), **configuration**, **default console logging**, **default service provider**. Also, it consumes **startup** file (for more information, visit [Startup](Startup-class) page).
Here, we also setup native services, by passing `Action<IServiceCollection>` delegate and connect more stuff.

After managing `CreateDefaultAppBuilder` method, visit `OnCreate` method and modify it as following:
1. Change the return type of `OnCreate` to `async void`. It is not going to be a common thing to use `async void` throughout this architecture, don't worry :)
```C#
protected override async void OnCreate(Bundle savedInstanceState)
{
    //...
}
```

2. Append this method with the following:
```C#
var appHost = CreateMobileHostBuilder().Build();
LoadApplication(
    await appHost.StartAsync<App>().ConfigureAwait(false));
```
> You should pass a generic type of your application class into the `StartAsync` method. In this case it's your [Application](Shared-application-class) class's type.

#### Android's synchronous host start
You are free to use the synchronous version `appHost.Start<App>()`. Although, it's `StartAsync` anyway that's being called under the hood when you consume the sync version:
```C#
public TApp Start<TApp>() =>
    StartAsync<TApp>().GetAwaiter().GetResult();
```

### iOS
Use `AppDelegate.cs` file of your iOS project (or any file that you decorate with `[Register("AppDelegate")]` attribute).
> You won't be able to start your `IAppHost` truly asynchronous way on iOS.

First, provide a method `CreateMobileHostBuilder` to create `IAppHostBuilder`. Example of such method is:
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
	AppHost
            .CreateDefaultAppBuilder<Startup>(default)
            .ConfigureServices(ConfigureNativeServices)
            .UseAppVisualProcessor()
            .UseLegacyTabbedNavigation();
```
Just like with Android, here `CreateDefaultAppBuilder` creates `IAppHostBuilder` with pre-configured parts: **content root**, **current environment** (requires your input on this, head to the [Environments](Environments) page), **configuration**, **default console logging**, **default service provider**. Also it consumes **startup** file (for more information, visit [Startup](Startup-class) page).
Here, we also setup native services, by passing `Action<IServiceCollection>` delegate and connect more stuff.

After managing `CreateDefaultAppBuilder` method, visit `FinishedLaunching` method and modify it as following:
1. Append this method with the following:
```C#
var appHost = CreateMobileHostBuilder().Build();
LoadApplication(appHost.Start<App>());

return base.FinishedLaunching(app, options);
```
> You pass a generic type of your application class into the `Start` method. In this case it's your [Application](Shared-application-class) class's type.

### Platform-specific service configuration
Feel free to register your native services implementations by providing an additional delegate into the `ConfigureServices` method of `IAppHostBuilder`. An example of common services registered:
```C#
private void ConfigureNativeServices(IServiceCollection services)
{
	services.AddSingleton<ILocalizeService, LocalizeService>();
	services.AddSingleton<IAppQuit, AppQuit>();
	services.AddSingleton<IToast, Toast>();
	services.AddSingleton<IKeyboard, Keyboard>();
}
```
Then you can pass this method's delegate into the process of building your application host:
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
	AppHost
            //...
            .ConfigureServices(ConfigureNativeServices)
            //...
```