### Page appearing & page disappearing middleware
This middleware involves setting up page appearing & page disappearing behaviour. It looks for any decoration attribute on the page and retrieves particular delegate by name from the current binding context environment. Ensure your binding context type is already set & method you're referring to - exists.

#### Usage
To fuel the page appearing processing, consume middleware by specifying the following extension method in your `Startup` class' `ConfigurePage` method:
```C#
//...
elementProcessing.AssignPageAppearing();
//...
```

To fuel the page disappearing processing, consume middleware by specifying the following extension method in your `Startup` class' `ConfigurePage` method:
```C#
//...
elementProcessing.AssignPageDisappearing();
//...
```

### Page appearing & page disappearing attributes
It is required that you decorate your component with `[PageAppearing]` and/or `[PageDisappearing]` attributes. These attributes consume method name.

#### Usage of `PageAppearing`:
```C#
//AnyPage.xaml.cs
[PageAppearing(nameof(AnyViewModel.OnPageAppearingAsync))]
//...
public partial class AnyPage
{
    //...
}

//AnyViewModel.cs
public class AnyViewModel
{
    //...
    public Task OnPageAppearingAsync()
    {
    }
    //...
}
```

#### Usage of `PageDisappearing`:
```C#
//AnyPage.xaml.cs
[PageDisappearing(nameof(AnyViewModel.OnPageDisappearingAsync))]
//...
public partial class AnyPage
{
    //...
}

//AnyViewModel.cs
public class AnyViewModel
{
    //...
    public Task OnPageDisappearingAsync()
    {
    }
    //...
}
```

> Use the `nameof()` keyword: it helps with defining actual existing method names in a particular class. It also helps when you decide to rename method and automatically renames it within this reference too.

> Page appearing & page disappearing attributes consume method with return type no other than `Task`.

Read more about page lifecycle methods [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/app-lifecycle#page-navigation-events).