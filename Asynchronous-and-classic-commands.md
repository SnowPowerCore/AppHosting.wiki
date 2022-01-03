### Asynchronous and classic commands middleware
This library simplifies and provides new way to setup a communication between UI and ViewModel commanding interface. It looks for any decoration attributes on the element and assigns specified variants of the command based on the information provided in them.

#### Usage
To let the command attributes work, consume middleware by specifying the following extension method in your `Startup` class' `ConfigureElement` method.

For the asynchronous attached commands processing it would look like that:
```C#
//...
elementProcessing.AssignAttachedAsyncCommands();
//...
```

For the asynchronous relay commands processing it would look like that:
```C#
//...
elementProcessing.AssignAsyncCommands();
//...
```

For the synchronous attached commands processing it would look like that:
```C#
//...
elementProcessing.AssignAttachedCommands();
//...
```

For the synchronous relay commands processing it would look like that:
```C#
//...
elementProcessing.AssignCommands();
//...
```

### Asynchronous and classic command attributes
New attributes `Command` & `AsyncCommand` should be consumed on a particular page. Main goal of those attributes is to minimize the amount of code you would need to write both inside ViewModel & page's markup. Also, your ViewModel no longer needs to have those UI related structures like `ICommand` properties.

#### `AsyncCommand`
##### Parameters
- `controlName` - name of a particular component on the page you're trying to bind this command to;
- `commandName` - name of a command property (a property within the control you're referencing in the above parameter). Defaults to `"Command"`;
- `commandTaskName` - name of a specific method within your current binding context;
- `commandObjectName` - an object alongside with above method invocation, which you can pick for each call of the command above. Defaults to `string.Empty`;
- `commandCanExecuteDelegateName` - name of a specific method which will perform your custom check on whether it is allowed to execute the command above, or not;
- `continueOnCapturedContext` - boolean, whether you want to attempt to sync back with UI thread;
- `onException` - name of a specific method to handle exceptions.

##### Important notes
> A control which is referenced under `controlName` parameter should be derival of a type `Element`;

> `commandName` should have return type as `ICommand`;

> `commandTaskName` should have return type as `Task`;

> `commandObjectName`, if set, should exist within the assigned binding context environment;

> `commandCanExecuteDelegateName` should have its method return type set as `bool` and should be synchronous;

> `continueOnCapturedContext` is set to `false` here, by default, so if you do manipulations with data collections which are bind to UI - you should wrap them with something like `Device.InvokeOnMainThreadAsync()` or its synchronous analog.

> `onException` should have return type set to `void`. Catch any necessary exception which you may encounter during the asynchronous code execution right in the delegate you provide here.

##### Behaviour
Processing step instantiates modified version of [AsyncCommand](https://github.com/brminnick/AsyncAwaitBestPractices/blob/main/Src/AsyncAwaitBestPractices.MVVM/AsyncCommand/AsyncCommand.shared.cs) from [@brminnick](https://github.com/brminnick) - [AsyncRelayCommand](https://github.com/SnowPowerCore/AppHosting/blob/main/AppHosting.Xamarin.Forms/Utils/Commands/AsyncRelayCommand.cs). This command implementation is specifically designed to prevent multiple clicks when it's already executing and when you're attempting to tap as fast as possible to achieve double method execution.

#### `Command`
##### Parameters
- `controlName` - name of a particular component on the page you're trying to bind this command to;
- `commandName` - name of a command property (a property within the control you're referencing in the above parameter). Defaults to `"Command"`;
- `commandDelegateName` - name of a specific method within your current binding context;
- `commandObjectName` - an object alongside with above method invocation, which you can pick for each call of the command above. Defaults to `string.Empty`;
- `commandCanExecuteDelegateName` - name of a specific method which will perform your custom check on whether it is allowed to execute the command above, or not.

##### Important notes
> A control which is referenced under `controlName` parameter should be derival of a type `Element`;

> `commandName` should have return type as `ICommand`;

> `commandDelegateName` should have return type as `void`;

> `commandObjectName`, if set, should exist within the assigned binding context environment;

> `commandCanExecuteDelegateName` should have its method return type set as `bool` and should be synchronous;

##### Behaviour
This command implementation is a slight modification of the classic `Xamarin.Forms.Command` one which was tuned to ensure no double clicks may occur.