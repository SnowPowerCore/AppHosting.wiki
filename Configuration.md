## Introduction
You would need a mechanism of loading all your application settings/public key-value pairs and consuming them throughout your application.

#### Configuration files
You should create the `appsettings.json` file in the root directory of your shared .NET Standard project. If you're familiar with `ASP.NET Core` development, this works the same here. You should store your information using `JSON` format. 

#### Environment
Here, in the mobile architecture, environment is equal to the current configuration setting of your project (e.g. "Debug", "Release"). You may setup multiple `appsettings.[Configuration Name].json` for different environments. The default `appsettings.json` used for "Release" configuration out-of-box, so no need for a dedicated `appsettings.Release.json`.

#### Consuming data
You're able to consume data from the injected `IConfiguration` instance in the code.

Example:
```JSON
//appsettings.Debug.json
{
  //...
  "ApplicationName": "MyApplication",
  //...
}
```

```C#
//AnyService.cs
public AnyService(IConfiguration configuration)
{
    _appName = configuration["ApplicationName"];
}
```