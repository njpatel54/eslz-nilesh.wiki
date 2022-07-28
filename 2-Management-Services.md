### Important Files and their locations for this step.

|  Type                  |  Location                                                 |
|:-----------------------|:----------------------------------------------------------|
| GitHub Workflow file   | **.github/workflows/2-management-services.yml**           |
| Bicep deployment file  | **./eslz/managementServices/deploy.bicep**                |
| Bicep parameters file  | **./eslz/managementGroups/.parameters/parameters.json** <br> **./eslz/managementServices/.parameters/parameters.json** |



### This workflow carries out following tasks.

1. [Create Management Groups](#1-create-management-groups)
2. [Create Role Assignments for Management Groups](#2-create-role-assignments-for-management-groups)
3. [Move Subscriptions to Management Groups](#3-move-subscriptions-to-management-groups)
4. [Create Role Assignments for Subscriptions](#4-create-role-assignments-for-subscriptions)
5. [Retrieve Tenant Root Management Group](#5-retrieve-tenant-root-management-group)
6. [Configure Default Management Group Settings](#6-configure-default-management-group-settings)

### The Bicep parameters file contains following parameters.

| Parameter Name                         | Description                                                                                             |
| :--------------------------------------| :------------------------------------------------------------------------------------------------------ |
| `onboardmg`                            | Settings that sets the default Management Group under which new subscriptions get added in this tenant. |
| `requireAuthorizationForGroupCreation` | Indicates whether RBAC access is required upon group creation under the root Management Group. [More info](https://docs.microsoft.com/en-us/rest/api/managementgroups/hierarchy-settings/create-or-update?tabs=HTTP#request-body)                                                    |
| `managementGroups`                     | Array of Management Groups hierarchy                                                                    |
| `subscriptions`                        | Array of Platform Subscription IDs and corresponding Management Group                                   |
| `tenantid`                             | Azure AD Tenant ID                                                                                      |
| `mgRoleAssignments`                    | Array of Role Assignemnts to be created at Management Group scope                                       |
| `subRoleAssignments`                   | Array of Role Assignemnts to be created at Subscription scope                                           |