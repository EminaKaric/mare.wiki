A deprovisioning rule is a description of what, and optionally under what conditions, a connector should be deprovisioned. .


During transition from source to target, source values are converted to strings to be able to apply any [transforms](Transforms). It is the responsibility of the [transform](Transforms) rules to make sure that the value handed to the target value corresponds to the datatype (or can be converted to the target datatype).

You can have several rules with the same name and use [conditions|Conditions] to determine which rule is applied to specific objects.

Configuration based deprovisioning rules consists of a list of deprovisioning options, each of which can have different conditions and actions. 

A typical rule might look like this. Deprovisioning rules have the following attributes:
* _DefaultAction_ (One of Disconnect, ExplicitDisconnnect or Delete): The value is used as a default action if none of the options has conditions which evaluate to true.
* _xsi:type_ (optional, default is DeprovisionRule, the config based rule)

```xml
<DeprovisionRule xsi:type="DeprovisionRule" DefaultAction="Disconnect">
  <Option Name="Rule name" Action="Disconnect" Description="" >
    <Conditions Operator="Or">
        <Condition xsi:type="ObjectClassMatch" Pattern="^person$" Source="CSEntry"/>
        <Condition xsi:type="SubCondition" Operator="And">
            <Condition xsi:type="" Pattern="" Source="CSEntry"/>
            <Condition xsi:type="" Pattern="" Source="CSEntry"/>
        </Condition>
    </Conditions>
  </Option>
</DeprovisionRule>
```

Each rule is linked to a Management Agent and you can have many deprovisioning options under the deprovisioning rule for each MA. Each deprovisioning option must have these attributes

* _Name_ (required: used as the name of the flow rule specified in the Synchronization Service Manager)
* _Action_ ( required, on of Disconnect, ExplicitDisconnect, Delete)
* _Description_ (required: see below)
* _Conditions_: [Conditions](Conditions) can be complex, and are descibed in depth in the corresponding section

Rule type is specified using the 'xsi:type' attribute and can be one of the following -
* [DeprovisioningRule] (_this_)
* [DeprovisioningRuleCode](DeprovisioningRuleCode)

