A deprovisioning rule is a description of what, and optionally under what conditions, a connector should be deprovisioned. 

Configuration based deprovisioning rules consists of a list of deprovisioning options, each of which can have different conditions and actions. [conditions|Conditions] are used to determine what objects a specific deprovisioning option is applied to.

A typical rule might look like this. Deprovisioning rules have the following attributes:
* _DefaultAction_ (One of Disconnect, ExplicitDisconnnect or Delete): The value is used as a default action if none of the options has conditions which evaluate to true.
* _xsi:type_ (optional, default is DeprovisionRule, the config based rule)

```xml
<DeprovisionRule xsi:type="DeprovisionRule" DefaultAction="Disconnect">
  <Option Name="Rule name" Action="Disconnect" Description="" >
    <Conditions Operator="Or">
      <Condition xsi:type="ObjectClassMatch" Source="CSEntry" Target="MVEntry" Pattern="^person" />
      <Condition xsi:type="SubCondition" Operator="And">
        <Condition xsi:type="SourceValueMatch" Source="MVEntry" AttributeName="company" Pattern="^Sales|Purchase$" />
        <Condition xsi:type="SourceValueMatch" Source="MVEntry" AttributeName="city" Pattern="^Beijing|New York$" />
      </Condition>
    </Conditions>
  </Option>
</DeprovisionRule>
```

A rule is linked to a Management Agent and you can have many _deprovisioning options_ under the deprovisioning rule for each MA. Each deprovisioning option must have these attributes

* _Name_ (required: can be used to clarify the intent for the rule and will show in trace)
* _Action_ ( required, on of Disconnect, ExplicitDisconnect, Delete)
* _Description_ (optional: can be used for longer intent documentation of purpose for the rule)

Additionally the element Conditions should be present
* _Conditions_: [Conditions](Conditions) can be complex, and are described in depth in the corresponding section. The conditions determine what objects to apply the action to. 

Rule type is specified using the 'xsi:type' attribute and can be one of the following -
* _DeprovisioningRule (this)_
* [DeprovisioningRuleCode](DeprovisioningRuleCode)

