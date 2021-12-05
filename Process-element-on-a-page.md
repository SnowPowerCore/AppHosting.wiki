You may be curious: what will i do if i have a component on my page that is derival of the `View` class and needs to be processed on his own? `ProcessElement` attribute would be your answer and a solution to this situation. It tags your page that a certain `View` needs its own processing. You can add all other attributes to the code-behind class of your `View` and get them processed too.

> You would need an `x:Name` tag for your `View` derival in order to pass it into the attribute.

> Because you're setting up a `View` derival page component, certain attributes, that can be applied to a `Page`, won't work here (for example: `PageAppearing` and `PageDisappearing`).

> You may have infinite tree by the level of deepness with `[ProcessElement]`. For the situations when you need to display a collection of data, a different approach is suggested.

A `[BindingContext]` attribute's overload is suggested for the main class instead of this, if you just want to set a binding context on your `View` derival.

#### Usage:
```C#
//AnyPage.xaml
<ContentPage ...>
    <MyCustomView x:Name="anyView" />
</ContentPage>

//AnyPage.xaml.cs
[ProcessElement(nameof(anyView))]
//...
public partial class AnyPage
{
    //...
}

//MyCustomView.xaml.cs
[Command(...)]
[ProcessElement(nameof(otherView))]
//...
public partial class MyCustomView
{
    //...
}
```

Read more about views [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/controls/views).