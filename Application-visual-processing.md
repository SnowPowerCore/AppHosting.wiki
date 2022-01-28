## Introduction
This library introduces new concept of setting up your pages using attributes in code behind `*.xaml.cs` file.

### Setting up
You have to enable this feature in your [platform-specific](Platform-projects) project file:

```C#
//MainActivity.cs for Android
//AppDelegate.cs for iOS
public IAppHostBuilder CreateMobileHostBuilder() =>
    AppHost
        .CreateDefaultAppBuilder<Startup>(default)
        .ConfigureServices(ConfigureNativeServices)
        .UseAppVisualProcessor();
```

Then you should add the following into your [Startup](Startup-class) class:
```C#
public void ConfigureServices(IServiceCollection services)
{
    services.AddVisualProcessingCore();
    //...
}
```
which adds core middlewares to the list of known services for the dependency container.

### Shaping page & element pipelines
You may have already seen two new methods `void ConfigurePage(IPageBuilder pageProcessing)` and `void ConfigureElement(IElementBuilder elementProcessing)` in the [Startup](Startup-class) class. You should use `ConfigurePage` to setup any page in your application and `ConfigureElement` to setup any element under any page.
You should be consuming **fluent builder** pattern to fully customize your invocation list.
> Please, keep in mind that the order of items matters.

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
will look into every page, that was decorated by specific attributes and navigated using any built-in [navigation provider](Navigation-services).
> `ConfigureElement` will be invoked earlier than the `ConfigurePage` one. We treat the page as an element in this case. This is also why `AssignBindingContext` method is used inside of the `ConfigureElement` method, but not in the `ConfigurePage`.