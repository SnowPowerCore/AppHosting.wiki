## Introduction
Because this library features `.NET Generic Host`, it is possible to use any other third-party tool you'd normally meet in the classic `ASP.NET Core` or `.NET Core` project. This topic will cover some of the popular extra libraries, such as [Refit](https://github.com/reactiveui/refit), [Polly](https://github.com/App-vNext/Polly) and [LazyCache](https://github.com/alastairtree/LazyCache).

### [Refit](https://github.com/reactiveui/refit)
Refit helps you to organize your API endpoints in a declaractive, absolutely readable and maintainable way.
> Refit is a library heavily inspired by Square's Retrofit library, and it turns your REST API into a live interface.

Typically, you use this library in the mobile development to reduce steps needed to write the HttpClient request logic.

Based on the information provided in the description of this library, we can easily integrate it via `HttpClientFactory` in your [Startup](Startup-class) class' `ConfigureServices` method:
```C#
services
    .AddRefitClient<IAnyApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("https://anywebsite.com"));
```
This works the same way here, with `AppHosting`.

You're then able to consume this http client by retrieving the attached API interface:
```C#
//AnyService.cs
//...
public class AnyService : IAnyService
{
    private readonly IAnyApi _anyApi;

    public AnyService(IAnyApi anyApi)
    {
        _anyApi = anyApi;
    }

    //...

    public async Task<...> Get...ItemsAsync()
    {
        var items = await _anyApi.GetItemsAsync<...>()
            .ConfigureAwait(false);

        return items;
    }

    //...
}
```

### [LazyCache](https://github.com/alastairtree/LazyCache)
LazyCache helps you to cache anything in your application's memory with flexible management on this process.
> Lazy cache is a simple in-memory caching service. It has a developer friendly generics based API, and provides a thread safe cache implementation that guarantees to only execute your cachable delegates once (it's lazy!)

This library can hugely help you to cache your API calls.

Following the [Quickstart: Using LazyCache.AspNetCore and Microsoft.Extensions.DependencyInjection](https://github.com/alastairtree/LazyCache/wiki/Quickstart#using-lazycacheaspnetcore-and-microsoftextensionsdependencyinjection) section, you can register the `AppCache` service in your [Startup](Startup-class) class' `ConfigureServices` method by providing
```C#
services.AddLazyCache();
```
Retrieve it anywhere as a dependency:
```C#
//AnyViewModel.cs
//...
public class AnyViewModel
{
    private readonly IAnyService _anyService;
    private readonly IAppCache _appCache;

    public AnyViewModel(IAnyService anyService,
                        IAppCache appCache)
    {
        _anyService = anyService;
        _appCache = appCache;
    }

    //...

    public Task<...> LoadItemsAsync()
    {
        return _appCache
            .GetOrAddAsync(
                "Load...Items",
                async () =>
                {
                    var items = await _anyService.Get...ItemsAsync()
                        .ConfigureAwait(false);

                    return items;
                });
    }

    //...
}
```