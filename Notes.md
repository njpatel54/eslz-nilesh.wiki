## Current issue tracker

1. Resource Provider Registration

    Resoruce providers should automatically gets registered when user performs Azure Deployment with ARM templated or Bicep. However, there seems to be intermittent issue where your deployment trying to deploy a resource which requires specific resource provider registration and your deployment fails with following errors ...

    - **NoRegisteredProviderFound** or 
    - **MissingSubscriptionRegistration** or 
    - **SubscriptionNotRegisteredToUseMicrosoftInsights**

    There is open issue with Azure Product Group to resolve this issue. You can follow the thread [here](https://github.com/Azure/bicep/issues/3267). The issue is deployment is waiting for background resoruce provider registration to complete.

    **Tip** - Until the fix is provided by Microsoft Product Group, you will have to re-run your deployment again as your deployment is not waiting for the background resource provider registration to comlete.

2. Updating existing resource

    When updaing existing Azure Firewall Policy it fails with error **InternalServerError** or something to the effect that another operation is updating the resource. 

    There is open issue with Azure Product Group to resolve this issue. You can follow the thread [here](https://github.com/Azure/bicep/issues/1013). 

    **Tip** - Wait for few minutes and try you deployment update again. 