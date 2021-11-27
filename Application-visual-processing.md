## Introduction
### Setting up
This library introduces new concept of setting up your pages using attributes in code behind `*.xaml.cs` file. You would have to enable this feature in your platform-specific project file. Examples below:

```C#
//MainActivity.cs for Android
//AppDelegate.cs for iOS
public IAppHostBuilder CreateMobileHostBuilder() =>
    AppHost
        .CreateDefaultAppBuilder<Startup>(default)
        .ConfigureServices(ConfigureNativeServices)
        .UseAppVisualProcessor();
```

Then you should add the following into your `Startup.cs`:
```C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddVisualProcessingCore();
    //...
}
```
which adds core middlewares to the list of known services for the dependency container.

### Shaping page & element pipelines
You may have already seen two new methods `void ConfigurePage(IPageBuilder pageProcessing)` and `void ConfigureElement(IElementBuilder elementProcessing)`. You should use `ConfigurePage` to setup any page in your application and `ConfigureElement` to setup any element under any page.
You should be consuming **fluent builder** pattern to fully customize your order and invocation list.
> Please, keep in mind that order of items matters.

For example:
```C#
public void ConfigurePage(IPageBuilder pageProcessing)
{
    pageProcessing
        .AssignPageAppearing()
        .AssignPageDisappearing();

    pageProcessing.ProcessPageElements();
}
```
will look into every page, that was decorated by specific attributes and navigated using any built-in navigation provider.
> `ConfigureElement` will be invoked earlier than the `ConfigurePage` one. This is happening, because we should set BindingContext for the page and any linked element before the page processing happens. We treat the page as an element in this case. This is also why `AssignBindingContext()` method is available inside of the `ConfigureElement` method, but not in the `ConfigurePage`.