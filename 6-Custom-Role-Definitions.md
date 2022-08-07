### Important Files and their locations for this step.

|  Type                  |  Location                                                         |
|:-----------------------|:------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/6-custom-role-definitions.yml`                 |
| Bicep template file    | `./eslz/customRoleDefinitions/mgRoleDefinitions.bicep`            |
| Bicep parameters file  | `./eslz/customRoleDefinitions/.parameters/mgRoleDefinitions.json` |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/customRoleDefinitions/.parameters/mgRoleDefinitions.json`

| Parameter Name                    | Description                               |
| :---------------------------------| :-----------------------------------------|
| `mgRbacRoleDefinitions`           | Array of Custom RBAC role Definitions     |