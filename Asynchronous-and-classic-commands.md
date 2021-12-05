This library simplifies and provides new way to setup a communication between UI and ViewModel commanding interface. New attributes `Command` & `AsyncCommand` should be consumed on a particular page. Main goal of those attributes is to minimize the amount of code. Also, your ViewModel no longer needs to have those UI related structures like `ICommand`.

#### Parameters of `AsyncCommand`
- `controlName` - name of a particular component on the page you're trying to bind this command to;
- `commandName` - name of a command property (a property within the control that has return type defined as `ICommand`). Defaults to `"Command"`;
- `commandTaskName` - name of a specific method within your current binding context with return type set as `Task` that you want to invoke when executing the command above;
- `commandObjectName` - an object, which you can pick for each call of the command above. This object should exist within the assigned binding context. Defaults to `string.Empty`;
- `commandCanExecuteDelegateName` - name of a specific method which will perform your custom check on whether it is allowed to execute the command above, or not.