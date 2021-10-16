## Introduction
This library lets you choose between different navigation schemes. Currently there are two navigations supported:
* "Shell" navigation
* Classic tabbed navigation

More navigation schemes will be supported soon.

### Choosing navigation scheme
Be sure to read about both "shell" & tabbed navigations [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/shell/navigation) and [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/navigation/tabbed-page#navigate-within-a-tab).
> Note that both navigation schemes consume what's called `Routing` class. This class provides ability to register & retrieve pages by their routes. This concept was introduced since the "Shell" feature and has been reused for the classic tabbed one too.

### Applying selected navigation
Visit your platform-specific projects for `CreateMobileHostBuilder` methods. Connect your chosen navigation scheme by appending the method using one of the options below:
* `UseShellNavigation` for "Shell" navigation
* `UseLegacyTabbedNavigation` for classic tabbed navigation
Example:
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
    AppHost
        .CreateDefaultAppBuilder<Startup>(default)
        .ConfigureServices(ConfigureNativeServices)
        .UseShellNavigation();
```

### Initializing with main page
Both schemes provide a convinient `DetermineAndSetMainPage` method. Visit your App.xaml.cs class and add it in your `OnStart` method. Provide your main page type as a generic type to this method. Example below:
```C#
protected override void OnStart()
{
    InitializeComponent();

    base.OnStart();

    //...
    _navigation.DetermineAndSetMainPage<AppTabbedPage>();
    //...
}
```
> Note that this `AppTabbedPage` type should be registered in your `Startup.cs` file `ConfigureServices` method. You may register it as a singleton.