According to the [navigation provider](Navigation-services) you choose, there are two Xamarin.Forms controls to get familiar with.
- If you choose shell navigation provider, you have `HostedShell` control, which calls for each respective page processing;
- If you choose tabbed page navigation provider, you have `HostedTabbedPage` control, which calls for each respective page processing;

#### `HostedShell`
This is the derival of existing `Xamarin.Forms.Shell` component. This implementation lacks of a public parameterless contructor in a purpose. Instead, an instance of `IAppVisualProcessor` should be provided to power the processing action. It is recommended that you derive from the `HostedShell` and register your own definition in your `Startup.cs` class.

> Processing action takes place for the HostedShell at the time when navigation event happens.

> Processed pages are tracked, so they never have to be processed twice.