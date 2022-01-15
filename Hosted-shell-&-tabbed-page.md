## Introduction
According to the [navigation provider](Navigation-services) you choose, there are two Xamarin.Forms controls to get familiar with.
- If you choose shell navigation provider, you have `HostedShell` control, which calls for each respective page processing;
- If you choose tabbed page navigation provider, you have `HostedTabbedPage` control, which calls for each respective page processing;

### `HostedShell`
This is the derival of existing `Xamarin.Forms.Shell` component. This implementation lacks of a public parameterless contructor in a purpose. Instead, an instance of `IAppVisualProcessor` should be provided to power the processing action. It is recommended that you derive from the `HostedShell` and register your own definition in your `Startup.cs` class.

> Processing action takes place for the HostedShell at the time when navigation event happens.

> Processed pages are tracked, so they never have to be processed twice.

#### Usage
Make sure you added `UseVisualProcessor` and `UseShellNavigation` in your `CreateMobileHostBuilder` on both platform projects:
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
    AppHost
        //...
        .UseShellNavigation()
        .UseAppVisualProcessor();
```
Also make sure you have `services.AddVisualProcessingCore()` call under `ConfigureServices` method of your `Startup.cs` file.

Derive from `HostedShell` control:
```XAML
<!--YourShell.xaml-->
<?xml version="1.0" encoding="UTF-8"?>
<controls:HostedShell xmlns="http://xamarin.com/schemas/2014/forms"
                      xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
                      x:Class="Your.Namespace.YourShell">
<!--...-->
</controls:HostedShell>
```
```C#
public partial class YourShell : HostedShell
{
    public YourShell(IAppVisualProcessor appVisualProcessor) : base(appVisualProcessor) =>
        InitializeComponent();
}
```
Now you can setup your Shell!