## Introduction
There are some important possibilities for a `ViewModel` that you can implement to accompaign the new architecture.

### Notification about property changes
First and easy change you may consider implementing is to get rid of any `BaseViewModel` you may have (typically, this base class contains `OnPropertyChanged` method and `INotifyPropertyChanged` implementation event). Instead, introduce the `[AddINotifyPropertyChangedInterface]` attribute from the [Fody.PropertyChanged](https://github.com/Fody/PropertyChanged). Remove any manual `OnPropertyChanged` calls within your `ViewModel`.

Example:
```C#
//...
public Apple SelectedApple
{
    get => _apple;
    set
    {
        _apple = value;
        OnPropertyChanged();
    }
}
//...
```
should become like that
```C#
public Apple SelectedApple { get; set; }
```

By default, you'll end up having all the properties in the class packed with notification logic at the compile time. If you don't want to notify certain properties, you may flag them with `[DoNotNotify]`. Read more about this absolutely amazing library [here](https://github.com/Fody/PropertyChanged/wiki).

### No more `ICommand` structures
Consider switching from storing your commands in the `ViewModel` as properties to setting them up using new [commanding](Asynchronous-and-classic-commands) system with attributes in the code-behind file.

Example:
```C#
//AnyViewModel.cs
public IAsyncCommand LoadApplesCommand =>
    _loadApplesCommand ??= new AsyncRelayCommand(LoadApplesAsync);
```
becomes
```C#
//AnyPage.xaml.cs
[BindingContext(typeof(AnyViewModel))]
[AsyncCommand(
    controlName: nameof(anyControlInThisPage),
    commandTaskName: nameof(AnyViewModel.LoadApplesAsync),
    commandCanExecuteDelegateName: nameof(AnyViewModel.LoadApplesCanExecute))]
//...
```

### Constructor injection
If you use built-in [navigation provider](Navigation-services) and [\[BindingContext\]](Binding-context) system attached on a particular page, you're able to retrieve dependencies of your `ViewModel` right from the constructor.

Example:
```C#
//AnyViewModel.cs
public AnyViewModel(IApplicationService application,
                    IBluetoothService bluetoothProtocol,
                    ILogger<AnyViewModel> logger)
{
    _application = application;
    _bluetoothProtocol = bluetoothProtocol;
    _logger = logger;
}
```

### Page appearing & page disappearing from a `ViewModel` standpoint
If you use [\[PageAppearing\]](Page-appearing-&-page-disappearing) and/or [\[PageDisappearing\]](Page-appearing-&-page-disappearing) system, the only thing you need to do on the `ViewModel` side is to introduce new method and link it on a particular page where you define the attribute. Also, you may have multiple appearing and disappearing methods in your `ViewModel` if you re-use it for multiple pages.

Example:
```C#
//AnyViewModel.cs
public Task OnAnyPageAppearingAsync()
{
    //...
}
```
```C#
//AnyPage.xaml.cs
[BindingContext(typeof(AnyViewModel))]
[PageAppearing(nameof(AnyViewModel.OnAnyPageAppearingAsync))]
//...
public partial class AnyPage
{
    public AnyPage() =>
        InitializeComponent();
}
```