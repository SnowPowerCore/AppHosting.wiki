## Introduction
According to the [navigation provider](Navigation-services) you choose, there are two Xamarin.Forms controls to get familiar with.
- If you choose shell navigation provider, you have `HostedShell` control, which calls for each respective page processing;
- If you choose tabbed page navigation provider, you have `HostedTabbedPage` control, which calls for each respective page processing;

### `HostedShell`
This is the derival of existing `Xamarin.Forms.Shell` component. This implementation lacks of a public parameterless constructor on a purpose. Instead, an instance of [IAppVisualProcessor](Application-visual-processing) should be provided to power the processing action. It is recommended that you derive from the `HostedShell` and register your own definition in your [Startup](Startup-class) class.

> Processing action takes place for the `HostedShell` at the time when navigation event happens.

> Processed pages are tracked, so they never have to be processed twice.

#### Usage
Make sure you've added `UseAppVisualProcessor` and `UseShellNavigation` in your `CreateMobileHostBuilder` on both [platform projects](Platform-projects):
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
    AppHost
        //...
        .UseAppVisualProcessor()
        .UseShellNavigation();
```
Also make sure you have `services.AddVisualProcessingCore()` call under `ConfigureServices` method of your [Startup](Startup-class) file.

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
Now you can setup your `Shell`!

Don't forget to register this class under `ConfigureServices` method in [Startup](Startup-class):
```C#
//...
services.AddSingleton<YourShell>();
//...
```

#### Caching processed pages
You typically want to populate your Shell items with `Xamarin.Forms.DataTemplate`s instead of actual page instances, because this way you'd get those pages created and processed on-demand. There's one additional step you need to perform in order to make this behaviour work with this library's capabilities.
You need to use `MemorizedDataTemplate` instead of the classic `Xamarin.Forms.DataTemplate` to let the processing behaviour take place no more than once.

Consume this custom template as following:
```XAML
<ShellContent x:Name="otherPage" Route="otherPage">
    <ShellContent.ContentTemplate>
        <utils:MemorizedDataTemplate>
            <x:Arguments>
                <wrappers:TypeWrapper Type="{x:Type pages:OtherPage}"/>
            </x:Arguments>
        </utils:MemorizedDataTemplate>
    </ShellContent.ContentTemplate>
</ShellContent>
```
Both `MemorizedDataTemplate` and [TypeWrapper](Type-wrapper) types are available from the `AppHosting.Xamarin.Forms` library.

### `HostedTabbedPage`
This is the derival of existing `Xamarin.Forms.TabbedPage` component. This implementation lacks of a public parameterless contructor in a purpose. Instead, an instance of [IAppVisualProcessor](Application-visual-processing) should be provided to power the processing action. It is recommended that you derive from the `HostedTabbedPage` and register your own definition in your [Startup](Startup-class) class.

> Processing action takes place for the `HostedTabbedPage` at the time of children pages population.

> Processed pages are tracked, so they never have to be processed twice.

#### Usage
Make sure you've added `UseAppVisualProcessor` and `UseLegacyTabbedNavigation` in your `CreateMobileHostBuilder` on both [platform projects](Platform-projects):
```C#
public IAppHostBuilder CreateMobileHostBuilder() =>
    AppHost
        //...
        .UseAppVisualProcessor()
        .UseLegacyTabbedNavigation();
```
Also make sure you have `services.AddVisualProcessingCore()` call under `ConfigureServices` method of your [Startup](Startup-class) file.

Derive from `HostedTabbedPage` control:
```XAML
<!--YourTabbedPage.xaml-->
<?xml version="1.0" encoding="UTF-8"?>
<controls:HostedTabbedPage xmlns="http://xamarin.com/schemas/2014/forms"
                      xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
                      x:Class="Your.Namespace.YourTabbedPage">
<!--...-->
</controls:HostedTabbedPage>
```
```C#
public partial class YourTabbedPage : HostedTabbedPage
{
    public YourTabbedPage(IAppVisualProcessor appVisualProcessor) : base(appVisualProcessor) =>
        InitializeComponent();
}
```
Now you can setup your `TabbedPage`!

Don't forget to register this class under `ConfigureServices` method in [Startup](Startup-class):
```C#
//...
services.AddSingleton<YourTabbedPage>();
//...
```