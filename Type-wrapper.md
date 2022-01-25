## Introduction
`TypeWrapper` is just a convinient way to provide type of a class type into `<x:Arguments>` of a class. Good example is the `MemorizedDataTemplate` ([link](Hosted-shell-&-tabbed-page#caching-processed-pages)).

#### Usage
```XAML
<!--...-->
<utils:MemorizedDataTemplate>
    <x:Arguments>
        <wrappers:TypeWrapper Type="{x:Type pages:OtherPage}"/>
    </x:Arguments>
</utils:MemorizedDataTemplate>
<!--...-->
```


* `Type` is the desired type;
* `Parent` is _optional_ and is useful for situation described [here](Enhancing-collection's-items). You should provide a reference to the existing object instance or a new one.