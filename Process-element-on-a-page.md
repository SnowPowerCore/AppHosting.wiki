You may be curious: what will i do if i have an element on my page that is derival of the `View` class and needs to have his own binding context from the service provider (container)? `ProcessElement` attribute would be your answer and a solution to this situation. It tags your page that a certain `View` needs its own processing. You can add all other attributes to the code-behind class of your `View` and get them processed too.

> You would need an `x:Name` tag for your `View` derival in order to pass it into the attribute.

> Because you're setting up a `View` derival page component, certain attributes, that can be applied to a `Page`, won't work here (for example: `PageAppearing` and `PageDisappearing`).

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
```

Read more about views [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/controls/views).