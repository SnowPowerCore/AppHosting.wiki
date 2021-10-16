## Introduction
Shared application class `App.xaml/App.xaml.cs` is available from your .NET Standard project. This page shows new possibilities when using this library and its host.

### Dependency injection
Because the entry point of shared application is processing through the host, you're able to inject any necessary dependency into your shared app class. Check it out:
```C#
public partial class App : Application
{
    //...

    public App(IApplicationService application,
               IAppHostLifetime appHostLifetime)
    {

        _application = application;
        _appHostLifetime = appHostLifetime;
    }

    //...
}
```
> You can read more about dependency injection [here](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection).

### App host lifetime notifications
Notifying application host about state changes is necessary for proper hosted services execution pause/resume mechanisms. You can set it up as following:
```C#
protected override void OnResume()
{
    _appHostLifetime.NotifyResuming();

    base.OnResume();
}

protected override void OnSleep()
{
    _appHostLifetime.NotifySleeping();

    base.OnSleep();
}
```