### Important Files and their locations for this step.

|  Type                  |  Location                                                                                                      |
|:-----------------------|:---------------------------------------------------------------------------------------------------------------|
| GitHub Workflow file   | .github/workflows/2-management-services.yml                                                                    |
| Bicep deployment file  | ./eslz/managementServices/deploy.bicep                                                                         |
| Bicep parameters file  | ./eslz/managementGroups/.parameters/parameters.json <br> ./eslz/managementServices/.parameters/parameters.json |
| json file for Tags     | ./eslz/tags.json                                                                                               |

 
### This workflow carries out following tasks.

1. [Create Resoruce Group](#1-create-resoruce-group)
2. [Create Log Analytics Workspace for Azure Sentinel](#2-create-log-analytics-workspace-for-azure-sentinel)
3. [Create Log Analytics Workspace for resource Diagnostics Settings - Log Collection](#3-create-log-analytics-workspace-for-resource-diagnostics-settings---log-collection)
4. [Create Storage Account](#4-create-storage-account)
5. [Create Event Hub Namespace and Event Hub](#5-create-event-hub-namespace-and-event-hub)
6. [Create Automation Account and link it to Log Analytics Workspace](#6-create-automation-account-and-link-it-to-log-analytics-workspace)
7. [Configure Diagnostics Settings for Subscriptions](#7-configure-diagnostics-settings-for-subscriptions)

### The Bicep parameters file contains following parameters.

| Parameter Name                         | Description                                                                                             |
| :--------------------------------------| :------------------------------------------------------------------------------------------------------ |
| `logaSentinelGallerySolution`                            | Settings that sets the default Management Group under which new subscriptions get added in this tenant. |
| `logaGallerySolutions` | Indicates whether RBAC access is required upon group creation under the root Management Group. [More info](https://docs.microsoft.com/en-us/rest/api/managementgroups/hierarchy-settings/create-or-update?tabs=HTTP#request-body)                                                    |
| `storageaccount_sku`                     | Array of Management Groups hierarchy                                                                    |
| `authorizationRules`                        | Array of Platform Subscription IDs and corresponding Management Group                                   |
| `eventHubs`                             | Azure AD Tenant ID                                                                                      |
| `diagSettingName`                    | Array of Role Assignemnts to be created at Management Group scope                                       |
| `subRoleAssignments`                   | Array of Role Assignemnts to be created at Subscription scope                                           |



##  1. Create Resoruce Group
##  2. Create Log Analytics Workspace for Azure Sentinel
##  3. Create Log Analytics Workspace for resource Diagnostics Settings - Log Collection
##  4. Create Storage Account
##  5. Create Event Hub Namespace and Event Hub
##  6. Create Automation Account and link it to Log Analytics Workspace
##  7. Configure Diagnostics Settings for Subscriptions