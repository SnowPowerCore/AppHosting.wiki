## Introduction
This middleware involves setting up your element's binding context. It looks for any decoration attribute on the element and retrieves binding context from the container. Ensure your binding context type is registered in your `ConfigureServices` method of [Startup](Startup-class) class.

#### Usage
To set the binding context of pages, consume middleware by specifying the following extension method in your [Startup](Startup-class) class' `ConfigureElement` method:
```C#
elementProcessing.AssignBindingContext();
//...
```
> Note that it is recommended to put this middleware as the first to be processed, because any other middleware may depend on a binding context.

To execute any page component's binding context assignment, consume middleware by specifying the following extension method in your [Startup](Startup-class) class' `ConfigureElement` method:
```C#
elementProcessing.AssignChildrenBindingContext();
//...
```

### Binding context attribute
It is required that you decorate your component with `[BindingContext]` attribute. This attribute consumes type of a class as an information.

#### Usage of `BindingContext` when applying to the current page
```C#
[BindingContext(typeof(AnyViewModel))]
//...
public partial class AnyPage
{
    //...
}
```

#### Usage of `BindingContext` when applying to any component on the page
```C#
[BindingContext(nameof(anyView), typeof(AnyViewModel))]
//...
public partial class AnyPage
{
    //...
}
```

Read more about binding context [here](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/app-fundamentals/data-binding/basic-bindings#bindings-with-a-binding-context).