This deprovisioning rule allows you to write code in an external DLL, just as if you weren't using the FIM.MARE framework. This option adds to the flexibility of the flow rules, so that anything that you cannot do with the built-in rules, you can write in your own DLL and use from there.

You can write a DLL and FIM.MARE will call the appropriate entry point in your DLL. It will call the [Deprovision](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/forefront-2010/ff771483(v=vs.100)) method of your DLL as defined by "CustomDLL". The framework will create an instance of a class that implements the "interface", instantiate it, and call your implemented method when the corresponding method  in the framework is called by MIM.

Under the [Management Agent](Structure-of-the-configuration-file) element, you can specify the name of your own DLL that is to be called.

No conditions are applied to this type of deprovisioning rule.

```xml
<DeprovisionRule DefaultAction="Disconnect" xsi:type="DeprovisionRuleCode" />
```
