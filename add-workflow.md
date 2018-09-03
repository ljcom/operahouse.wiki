# Workflow Steps
* Create User Group
* Create Module Approval
* Setup Conditional Workflow

## User Group Settings
* Choose user group name.
* Select if all users included or excluded or selected user listed.
* Select if all module group included or excluded or selected user listed.
* Select if all module included or excluded or selected module listed. Add the capabilities: allow add, delete and etc.

# Module Approval Settings
* Choose User Group. 
* Set your level. 0 for requester, 100-199 for on approval level, 400-499 for released level.
* Choose your upper level.
* Fill A-Z for zoning for hide or read only fields. See Setup Conditional Workflow.
* Fill SQL Filter. See Setup Conditional Workflow.

# Setup Conditional Workflow
## Setup Zoning
* You can set certain groups cannot see or see as read only by set zoning. 
* Please choose one word: A-Z for each approval level. For example: Requester (Level 0) = A, Approver (Level 100) = B, Approval (Level 110) = C, Viewer (Level 400) = D
* Add at Module Column Info with infokey = ROZone or HideZone, infovalue=(selected zone you want to apply). For example: Field New Salary only can been seen by Approver Level 110, then you must set value for HideZone = "ABD", then User Group Approver Level 110 can see and edit this field.

## Setup SQL Filter
* You can set SQL Filter to filter or limit workflow. 
* There is alias table that reserved for you: [code] and [codeaprv]

### Implementation
* Example: director only need to approve above 1 milyar rupiah. SQLFilter="[code].amount>1000000000" (make sure you have amount field at the module.)
* Example: You can let a new approval group appear only if some level have been approved. SQLFilter="[codeaprv].lvl=110 and [codeaprv].status=100"

