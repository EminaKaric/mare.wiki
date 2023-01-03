For deprovisioning to be called you will need to enable the correct Deprovisioning Option in your connector on the "Configure Deprovisioning"-tab. 

![image](https://user-images.githubusercontent.com/71380642/210342111-7c7f6756-7b1c-4e3a-bd64-6ff8e165081d.png)

Once configured you can add the corresponding configuration. You can either use [DeprovisionRule](DeprovisionRule) as defined by configuration or if your needs are more advanced you can optionally utilize the deprovisioning in your externall dll as defined by your "CustomDLL"-setting using [DeprovisionRuleCode](DeprovisionRuleCode).
