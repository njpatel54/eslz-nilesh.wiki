### Important Files and their locations for this step.

|  Type                  |  Location                                            |
|:-----------------------|:-----------------------------------------------------|
| GitHub Workflow file   | .github/workflows/3-platform-vnets.yml               |
| Bicep template file    | ./eslz/platformVNets/deploy.bicep                    |
| Bicep parameters file  | ./eslz/platformVNets/.parameters/parameters.json     |
| json file for Tags     | ./eslz/tags.json                                     |

### This workflow carries out following tasks.

1. [Create Hub Resoruce Group](#1-create-hub-resoruce-group)
2. [Create Hub Network Security Group(s)](#2-create-hub-network-security-groups)
3. [Create Hub Virtual Network](#3-create-hub-virtual-network)
4. [Create Spoke Resoruce Group(s)](#4-create-spoke-resoruce-groups)
5. [Create Spoke Virtual Network(s)](#5-create-spoke-virtual-networks)
6. [Create Public IP Address for Azure Firewall](#6-create-public-ip-address-for-azure-firewall)
7. [Create Fireall Policy and Firewall Policy Rule Collection Groups](#7-create-fireall-policy-and-firewall-policy-rule-collection-groups)
8. [Create Firewall](#8-create-firewall)
9. [Create Public IP Address for Azure Bastion Host](#9-create-public-ip-address-for-azure-bastion-host)
10. [Create Azure Bastion Host](#10-create-azure-bastion-host)

### The Bicep parameters file contains following parameters.

| Parameter Name                       | Description                                             |
| :------------------------------------| :-------------------------------------------------------|
| `hubNetworkSecurityGroups`           | Array of NSGs for Hub Virtual Network                   |
| `hubVnetName`                        | Hub Virtual Network Name                                |
| `hubVnetSubscriptionId`              | `subscriptionId` of **Connectivity Subscription** where Hub Virtual Network will be created  |
| `hubVnetAddressPrefixes`             | Array of Hub Virtual Network Address Prefixes           |
| `hubVnetSubnets`                     | Array of Hub Virtual Network Subnets                    |
| `spokeVnets`                         | Array of Spoke Virtual Network(s)                       |
| `publicIPSkuName`                    | Public IP SKU Name                                      |
| `publicIPAllocationMethod`           | Public IP allocation method                             |
| `publicIPzones`                      | Public IP availability zone(s)                          |
| `firewallPolicyTier`                 | Azure Firewall Policy Tier                              |
| `firewallPolicyRuleCollectionGroups` | Array of Azure Firewall Policy Rule Collection Groups   |
| `firewallSkuTier`                    | Azure Firewall SKU                                      |
| `firewallZones`                      | Azure Firewall availability zone(s)                     |
| `firewallRoleAssignments`            | Array of Azure Firewall Role Assignments                |
| `bastionHostSkuType`                 | Bastion Host SKU                                        |
| `bastionHostScaleUnits`              | Bastion Host Scale Units                                |
| `bastionHostRoleAssignments`         | Array of Bastion Host Role Assignments                  |
| `projowner`                          | Project Owner                                           |
| `opscope  `                          | Operations Scope                                        |
| `region`                             | Region (e.g. usva)                                      |

### Tags

`tags.json` is located at **./eslz/tags.json** and contains all the tags that will be utilized for different Azure resoruces. Currently, we have tags grouped under parameter called `ccsTags` for all platform resoruces/deployments. Aditional parameter can be created to group tags for additional needs.

**Important** - `SecurityContactEmail` & `TechContactEmail` must be replaced with appropriate e:mail address.

Here's an example of `tags.json` file:

<details>

<summary>Parameter JSON format</summary>

```json
"ccsTags": {
    "value": {
        "Customer": "CCS Azure",
        "ProjectID": "A2g-0",
        "ProjectName": "A2g Platform",
        "SecurityContactEmail": "your@email.com",
        "TechContactEmail": "your@email.com"
    }
}
```
</details>

### Variables

1. `tags` variable is created using contnet from `tag.json` file.

    **var tags = json(loadTextContent('../tags.json'))**

2. `ccsCombinedTags` variable is created by combining two values (`dynamictags` & `tags.ccsTags.value`) using `union` function. This varibale will be used to assign tags to all Azure Resoruces created in this step.

    **var ccsCombinedTags = union(dynamictags, tags.ccsTags.value)**

## 1. Create Hub Resoruce Group

**Module (hubRg)** - This part of the Bicep code will create **Resrouce Group** in **Connectivity Subscription** to host following resoruces.

- **Virtual Network** for Hub
- **Network Security Groups** for Hub Virtual Network Subnets
- **Public IP** for Azure Fireawall
- **Fireall Policy**
- **Firewall Policy Rule Collection Groups**
- **Azure Firewall**
- **Public IP** for Azure Bastion Host
- **Azure Bastion Host**

## 2. Create Hub Network Security Group(s)

**Module (hubNsgs)** - This part of the Bicep code will create Network Security Groups for Hub Virtual Network Subnets. It iterates over `hubNetworkSecurityGroups` parameter defined in `parameters.json` to create Network Security Groups.

#### Parameter Usage: `hubNetworkSecurityGroups`

The `hubNetworkSecurityGroups` parameter accepts a JSON Array containing the Network Security Groups (name, securityRules, roleAssignments).

| Name                                                            | Description                                      |
| :---------------------------------------------------------------| :------------------------------------------------|
| `name`                                                          | Name of Network Security Group                   |
| `securityRules` --> `name`                                      | Name of Network Security Rule                    |
| `securityRules` --> `properties` --> `access`                   | Access type                                      |
| `securityRules` --> `properties` --> `direction`                | Direction                                        |
| `securityRules` --> `properties` --> `priority`                 | Priority                                         |
| `securityRules` --> `properties` --> `sourceAddressPrefix`      | Source Address Prefix                            |
| `securityRules` --> `properties` --> `destinationAddressPrefix` | Destination Address Prefix                       |
| `securityRules` --> `properties` --> `protocol`                 | Protocol                                         |
| `securityRules` --> `properties` --> `sourcePortRange`          | Source Port Range                                |
| `securityRules` --> `properties` --> `destinationPortRange`     | Destination Port Range                           |
| `securityRules` --> `properties` --> `destinationPortRanges`    | Destination Port Ranges                          |
| `roleAssignments`                                               | Array of Role Assignments                        |
| `roleAssignments` --> `roleDefinitionIdOrName`                  | Azure Role Definition Name                       |
| `roleAssignments` --> `principalIds`                            | `objectId`'s of user, group or service principle |

**Important** - `principalIds` must be replaced with `objectId` value of the appropriate user, group or service principle to be assigned the defiend role.

Here's an example of specifying a `hubNetworkSecurityGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
"hubNetworkSecurityGroups": {
    "value": [
        {
            "name": "nsg-css-prod-usva-abh",
            "securityRules": [
                {                                
                    "name": "AllowHttpsInbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 120,
                        "sourceAddressPrefix": "Internet",
                        "destinationAddressPrefix": "*",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }                                
                },
                {
                    "name": "AllowGatewayManagerInbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 130,
                        "sourceAddressPrefix": "GatewayManager",
                        "destinationAddressPrefix": "*",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }
                },
                {
                    "name": "AllowAzureLoadBalancerInbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 140,
                        "sourceAddressPrefix": "AzureLoadBalancer",
                        "destinationAddressPrefix": "*",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }
                },
                {
                    "name": "AllowBastionHostCommunication",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 150,
                        "sourceAddressPrefix": "VirtualNetwork",
                        "destinationAddressPrefix": "VirtualNetwork",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRanges": [
                            "8080",
                            "5701"
                        ]
                    }
                },
                {
                    "name": "AllowSshRDPOutbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 100,
                        "sourceAddressPrefix": "*",
                        "destinationAddressPrefix": "VirtualNetwork",
                        "protocol": "*",
                        "sourcePortRange": "*",
                        "destinationPortRanges": [
                            "22",
                            "3389"
                        ]
                    }
                },
                {
                    "name": "AllowAzureCloudOutbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 110,
                        "sourceAddressPrefix": "*",
                        "destinationAddressPrefix": "AzureCloud",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }
                },
                {
                    "name": "AllowBastionCommunication",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 120,
                        "sourceAddressPrefix": "VirtualNetwork",
                        "destinationAddressPrefix": "VirtualNetwork",
                        "protocol": "*",
                        "sourcePortRange": "*",
                        "destinationPortRanges": [
                            "8080",
                            "5701"
                        ]
                    }
                },
                {
                    "name": "AllowGetSessionInformation",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 130,
                        "sourceAddressPrefix": "*",
                        "destinationAddressPrefix": "Internet",
                        "protocol": "*",
                        "sourcePortRange": "*",
                        "destinationPortRange": "80"
                    }
                }
            ],
            "roleAssignments": [
                {
                    "roleDefinitionIdOrName": "Contributor",
                    "principalIds": [
                        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
                    ]
                }
            ]
        }
    ]
}
```

</details>


## 3. Create Hub Virtual Network
## 4. Create Spoke Resoruce Group(s)
## 5. Create Spoke Virtual Network(s)
## 6. Create Public IP Address for Azure Firewall
## 7. Create Fireall Policy and Firewall Policy Rule Collection Groups
## 8. Create Firewall
## 9. Create Public IP Address for Azure Bastion Host
## 10. Create Azure Bastion Host
