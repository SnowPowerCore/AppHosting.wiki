## Introduction
Platform-specific project is an entry point where initialization of `AppHosting` happens. You create your `IAppHostBuilder` there (register services, connect an app visual processor, link proper navigation provider), build it and start.

### Android
Use `MainActivity.cs` file of your Android project (or any file that you decorate with `[Activity]` attribute).
> Android allows you to start your `IAppHost` asynchronously, which is demonstrated in the bottom example.

First, provide a method `CreateMobileHostBuilder` to create `IAppHostBuilder`. Example of such method is:
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
	AppHost
            .CreateDefaultAppBuilder<Startup>(default)
            .ConfigureServices(ConfigureNativeServices)
            .UseAppVisualProcessor()
            .UseLegacyTabbedNavigation();
```
`CreateDefaultAppBuilder` creates `IAppHostBuilder` with pre-configured parts: **content root**, **current environment** (requires your input on this, head to the [Environments](Environments) page), **configuration**, **default console logging**, **default service provider**. Also it consumes **startup** file (for more information, visit [Startup](Startup) page).