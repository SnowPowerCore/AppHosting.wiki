## Introduction
Goal of this library is to introduce every Xamarin.Forms developer to the world of `ASP.NET Core` platform, with some additional integration involved to end up having modular and transparent architecture with full control over the things with no compromise on the fundamentals of `Xamarin.Forms`. Read the [overview](Overview) page to get acquainted with the features of this library. You may also simply look at the right sidebar to meet the possibilities by the titles.

> Attention: the following section may describe subjective opinion!

### Pros

The "best" thing of this library and the main goal is how **`ASP.NET Core`'s `Host`-centric architecture** integrates with `Xamarin.Forms` environment. Developers, who worked with both technologies, can leverage best of both worlds and experience confortable integration where it is expected.

A good thing is **`attributes`-driven** system, which enables you to quickly attach new functionality to your page or view component. It also follows `AOP` principles and lets you extact common block of logic into the module that gets applied at the runtime (and you control this behaviour).

Talking about `MVVM` - **`ViewModel`** layer upgrades towards being a **`Controller`**: you may get rid of all the `ICommand` properties in it, constructor injection is applied, [Fody.PropertyChanged](https://github.com/Fody/PropertyChanged) makes it so you can consume specific attribute to set your `ViewModel`'s properties notification behaviour.

Interesting feature is that you're able to create **custom modules** and attach them to specific pages or view components you define.

Implementing more **asynchronous code** where possible is the big background idea of this library (including **multitask fires of `Task.WhenAll`**). This may be considered as a +1 to the pros array.

### Cons

Now to the things you may consider as bad:

**`ASP.NET Core Host` system** - depends on whether you like the overall approach, or not: for some developers it may be too heavy solution. Although, `Microsoft's Dependency Container` is considered as a reasonably fast container from all available options: [benchmarks](https://github.com/danielpalme/IocPerformance).

**Reflection** - it is being used in this library along with the `Host` and `HostBuilder` system in the `ASP.NET Core`. There are some techniques applied for direct & indirect minimization of the impact of a reflection usage:
* [Startup](Startup-class) class derives from the `IAppStartup` interface (no extra process of determining and building each method in this class is involved, in comparison with `ASP.NET Core`, where you may leave your `Startup.cs` without any interface inherit);
* Asynchronous start for the Android platform;
* Ability to extract your main page assign from the constructor to the `OnStart` method of your [application](Shared-application-class) class;
* Page and view component processing takes place only once.

You may also abandon the attributes system completely to minimize the reflection usage for page and view components processing.

**Migrating your existing architecture** - if you already have a project. This may be painful, requires time and heavily depends on how you structured your existing code. Although, it is common for this kind of "architecture-reimagined" libraries.