
# Debugging Issues
The following are a list of possible errors and how to resolve them.

### Error: ...check error details for more information
For more info on any errors that occur during setup, go to Azure portal, then navigate to your subscription resource and click on Activity log.\
From here you can click on an error message and see the summary, or click in to the JSON to get more details.

![Check error details](https://github.com/microsoft/OpenEduAnalytics/blob/main/docs/pics/errors/check_error_details.PNG)

### Error: Must have role assignment of "Owner" on subscription.
You can verify your role assignments on an Azure subscription by going to Azure portal and navigating to Subscriptions -> Access control (see screenshot below)\
If you don't have the role assignment of "Owner" either add it for yourself, or ask your subscription admin to add it for you.

![Must have role assignment of Owner](https://github.com/microsoft/OpenEduAnalytics/blob/main/docs/pics/tips/setup_tip1.PNG)

### Error: Customer subscription xyz needs to be registered with Microsoft.Sql resource provider.
The setup script may report an error like this: Workspace request validation failed, check error details for more information \
If you dig into the Activity Log, you may find an error like this: Customer subscription xyz needs to be registered with Microsoft.Sql\
This means that you need to go Azure portal and go to your subscription, click on Resource providers, then select the provider from the list and click on Register. You can find more info on resolving this here: [Resolve errors for resource provider registration](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/error-register-resource-provider#solution-2---azure-cli)

![subscription needs to be registered](https://github.com/microsoft/OpenEduAnalytics/blob/main/docs/pics/errors/subscription_needs_to_be_registered.PNG)

### Error: The subscription is not registered to use namespace 'Microsoft.DataFactory'
You can find info on resolving this here: [Resolve errors for resource provider registration](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/error-register-resource-provider#solution-2---azure-cli)