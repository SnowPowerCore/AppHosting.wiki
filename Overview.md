## Project description
This project aims to help you build a better architecture by delivering additional communication between `Xamarin.Forms` and `ASP.NET Core`-derived host. Please, head to [.NET Generic Host documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/generic-host) for more info about what is "host". If you need a better understanding of context here, please, read the entire **Fundamentals** section of [ASP.NET Core documentation](https://docs.microsoft.com/en-us/aspnet/core/getting-started).

## Features introduction
### Startup class
The `Startup` class is where:

* Services required by the app are configured.
* The app's pages building pipeline is defined, as a series of middleware components.
* The app's elements building pipeline is defined, as a series of middleware components.
* The app's navigable pages added into the routing.

Here's a sample `Startup` class:

```C#
public class Startup : IAppStartup
{
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddVisualProcessingCore();

            services
                .AddSingleton<IApplicationService, ApplicationService>()
                .AddSingleton<IAnalyticsService, AnalyticsService>()
                .AddSingleton<ILanguageService, LanguageService>()
                .AddSingleton<IMessageService, MessageService>()
                .AddSingleton<ISettingsService, SettingsService>()

                .AddSingleton<WelcomeViewModel>()

                .AddSingleton<App>()
                .AddSingleton<AppTabbedPage>();
        }

        public void ConfigurePage(IPageBuilder pageProcessing)
        {
            pageProcessing
                .AssignPageAppearing()
                .AssignPageDisappearing();

            pageProcessing.ProcessPageElements();
        }

        public void ConfigureElement(IElementBuilder elementProcessing)
        {
            elementProcessing
                .AssignBindingContext()
                .AssignChildrenBindingContext();

            elementProcessing
                .AssignAttachedAsyncCommands()
                .AssignAttachedCommands()
                .AssignAsyncCommands()
                .AssignCommands();
        }

        public void RegisterRoutes()
        {
            Routing.RegisterRoute("welcomePage", typeof(WelcomePage));
            Routing.RegisterRoute("otherPage", typeof(OtherPage));
        }
}
```

### Dependency injection (services)
Just like `ASP.NET Core`, `AppHosting` includes a built-in dependency injection (DI) framework that makes configured services available throughout an app.
Code to configure (or register) services is added to the `Startup.ConfigureServices` method.

Sample code:
```C#
public void ConfigureServices(IServiceCollection services)
{
	services.AddVisualProcessingCore();
        services.AddFirstServices()
            .AddSecondServices()
            .AddThirdServices();
}
```
> Note, that `AddFirstServices` and below methods were formed as extension methods for `IServiceCollection` type. It's a good way to keep your project's `Startup` class clean and beautiful :)

### Page building
`AppHosting` includes built-in mechanism providing fluent way to build your in-app pages. `AppHosting.Xamarin.Forms` gives you some pre-configured middleware extensions which you can consume.

Example:
```C#
public void ConfigurePage(IPageBuilder pageProcessing)
{
	pageProcessing
            .AssignPageAppearing()
            .AssignPageDisappearing();

        pageProcessing.ProcessPageElements();
}
```
Basically, what happens with the code above is you're telling to process each page for page appearing attribute (if any), then page disappearing attributes (if any), then locate and setup any element, for which a particular `ProcessElement` attribute was added.
> Note that order of calling this processing matters!

### Element building
`AppHosting` also helps you determine how you want to setup elements on your page. `AppHosting.Xamarin.Forms` gives you some pre-configured middleware extensions which you can consume.

Example:
```C#
public void ConfigureElement(IElementBuilder elementProcessing)
{
	elementProcessing
            .AssignBindingContext()
            .AssignChildrenBindingContext();

        elementProcessing
            .AssignAttachedAsyncCommands()
            .AssignAttachedCommands()
            .AssignAsyncCommands()
            .AssignCommands();
}
```
Basically, what happens with the code above is you're telling to setup each element with binding context, then try to assign binding contexts to any elements that may have been specified, then connect commands for a particular element you've defined.
> Note that order of calling this processing matters! Also note, that page is considered as an element too and this `ProcessElement` method will be called for each page before the `ProcessPage` is called.

### Routes registration
`AppHosting` provides a way for registration of pages.

Example:
```C#
public void RegisterRoutes()
{
	Routing.RegisterRoute("welcomePage", typeof(WelcomePage));
        Routing.RegisterRoute("otherPage", typeof(OtherPage));
}
```

### Host
Refer to the [ASP.NET Core overview - Host](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/#host) part. `AppHosting` behaves the same, with some additional processing involved (page & element building mechanisms, routes registering).

You can setup host initialization in your platform-specific project. Example of Android's `MainActivity.cs` host part:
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

### Configuration
Navigate to [Configuration](Configuration) page for information.

### Content root
By default, `AppHosting` uses current application directory as a content root directory. This is recommended behaviour, especially for iOS platform.