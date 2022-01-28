## Introduction
This library lets you choose between different navigation schemes. Currently there are two navigations supported:
* "Shell" navigation
* Classic tabbed navigation

More navigation schemes will be supported soon.

### Choosing navigation scheme
Be sure to read about both "shell" & tabbed navigations [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/shell/navigation) and [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/navigation/tabbed-page#navigate-within-a-tab).
> Note that both navigation schemes consume what's called `Routing` class. This class provides ability to register & retrieve pages by their routes. This concept was introduced since the "Shell" feature and has been reused for the classic tabbed one too. Read more about routes [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/shell/navigation#routes).

### Applying selected navigation
Visit your platform-specific projects for `CreateMobileHostBuilder` methods. Connect your chosen navigation scheme by appending the method using one of the options below:
* `UseShellNavigation` for "shell" navigation
* `UseLegacyTabbedNavigation` for classic tabbed navigation

Example:
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
    AppHost
        .CreateDefaultAppBuilder<Startup>(default)
        .ConfigureServices(ConfigureNativeServices)
        .UseShellNavigation();
```

### Injecting selected navigation service
Based on your decision, `INavigationService` interface will be linked with a different implementation:
* `ShellNavigationService` implementation if you choose to use "Shell" navigation
* `LegacyTabbedNavigationService` implementation if you choose the classic tabbed navigation

Consume `INavigationService` wherever you want to perform navigation.

### Initializing with main page
Both schemes provide a convenient `DetermineAndSetMainPage` method. Visit your [Application](Shared-application-class) class and add it in your `OnStart` method. Provide your main page type as a generic type to this method. Example below:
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
> Note that this `AppTabbedPage` type should be registered in your [Startup](Startup-class) file `ConfigureServices` method. You may register it as a singleton.

### Registering routes
In order for the navigation service to work further than just showing the main page, we need to define pages we have in application. Head to the [Startup](Startup-class) file of your project and visit `RegisterRoutes` method. You can register new page by calling `Routing.RegisterRoute("otherPage", typeof(OtherPage))`. Check out the example below:
```C#
public void RegisterRoutes()
{
    Routing.RegisterRoute("welcomePage", typeof(WelcomePage));
    Routing.RegisterRoute("otherPage", typeof(OtherPage));
}
```

### Navigating to a page
It's fairly easy. Inject an `INavigationService` service to any place you want to perform navigation and call for `_navigation.NavigateToPageAsync("otherPage")`.
> Just a reminder: "otherPage" route should be registered in your [Startup](Startup-class) class' `RegisterRoutes` method.

### Navigating to a page and passing data
Read the ["shell's" way on that](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/shell/navigation#pass-data), because It is mostly the same. If you are passing a complex object, you should definitely serialize it and escape the generated string. Perform this reversed to get your object back on the page you're navigating to. Following example demonstrates, how you can pass object from a `ViewModel` to the other page without any problems:
```C#
//AnyViewModel.cs
public Task NavigateToDetailsPageAsync(Apple data)
{
    return _navigation.NavigateToPageAsync($"appleDetail" +
        $"?data={ Uri.EscapeDataString(JsonConvert.SerializeObject(data)) }");
}

//AnyPage.xaml.cs
[QueryProperty(nameof(SelectedApple), "data")]
public partial class AnyPage
{
    private Apple _apple;

    public string SelectedApple
    {
        set => _apple = JsonConvert.DeserializeObject<Apple>(Uri.UnescapeDataString(value));
    }

    //...
}
```

### Navigating back programmatically
Just call `_navigation.NavigateBackAsync()`.

### Navigating to the root
Just call `_navigation.NavigateToRootAsync()`.

### Switching main page
You may want to perform that when you want the whole application scheme to be replaced. Typical example would be to have two different page stacks for authenticated & unauthenticated state of the application. In order to replace the entire main page tree, you should call `_navigation.SwitchMainPageAsync<TPage>(instance)` where `TPage` should be a `Xamarin.Forms.Page` derival.