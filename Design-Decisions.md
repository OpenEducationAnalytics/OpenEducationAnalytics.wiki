### Naming of resources
Provisioned resources are named according to this guidance:
* [Best practices - naming convention](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
* [Recommended abbreviations for Azure resource types](https://docs.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations)
* [Naming rules and restrictions for Azure resources](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/resource-name-rules)

We are using "oea" as the abbreviation for Open Edu Analytics throughout the naming because:
* It's small. It could be more explicit if made longer, but this would reduce the number of available characters available for other aspects of the name.
* It's lowercase because synapse workspace names are restricted to lowercase. Most other resources are not restricted to lowercase, but for consistency we're using lowercase for all resources.

### Use of cloudshell and bash