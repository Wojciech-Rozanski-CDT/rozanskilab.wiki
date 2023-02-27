# Table of Contents
- [Table of Contents](#table-of-contents)
- [Customer Prerequisites](#customer-prerequisites)
- [Access / Permission Level](#access--permission-level)
- [Background](#background)
- [Schedule / Process](#schedule--process)
- [CHECKS](#checks)
  - [RTT02-1 Check for Planned Maintenance](#rtt02-1-check-for-planned-maintenance)
  - [RTT02-2 Check for Policy Compliance](#rtt02-2-check-for-policy-compliance)
  - [RTT02-3 Check for unassigned resources](#rtt02-3-check-for-unassigned-resources)
  - [RTT02-4 Check patch status](#rtt02-4-check-patch-status)
- [Escalation Contacts](#escalation-contacts)
- [Client Contacts](#client-contacts)

# Customer Prerequisites

## For Customers with CDT Lighhouse Onboarded:
- [x] Relevant CDT AAD-Groups added in customer Tenant

## For Customers without CDT Lighthouse Onboardiong:
- [x] Relevant User account in the Customer tenant with the required permissions

# Background

Successful completion of the outlined tasks will ensure that Cloudeteer offers the best possible service as agreed in the [Cloud.GO/Cloud.PRO] Managed Service contract.

# Schedule / Process

* Some of these tasks have to be performed every week starting xxx and going indefinitely until canceled by the customers squad lead.
* These tasks should start on the first working day of the given week, and completed at latest until EOB on the second working day of the week.
* Service Management ensures on-time completion of this ticket and that the assignee is available (no holiday/illness/OOO).
* Book your efforts to `xxx` . If you do not have access to this, contact the customers Squad Lead or COO.

# Checks

## RTT02-1 Check for planned maintenance

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Navigate to Service Health.
3. Navigate to Planned Maintenance.
4. Check if there are any maintenance windows planned which affect the Client's resources.
5. If any found - raise a JIRA ticket.

If any planned maintenance is identified, the squad lead should be contaced immediately to ensure proper action is taken.

## RTT02-2 Check for policy compliance

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Open the Azure Resource Graph Explorer.
3. Set the scope for the correct subscription.
4. Run the following query:

`PolicyResources`
`| where type =~ 'Microsoft.PolicyInsights/PolicyStates'`
`| extend complianceState = tostring(properties.complianceState)`
`| extend`
	`resourceId = tostring(properties.resourceId),`
	`policyAssignmentId = tostring(properties.policyAssignmentId),`
	`policyAssignmentScope = tostring(properties.policyAssignmentScope),`
	`policyAssignmentName = tostring(properties.policyAssignmentName),`
	`policyDefinitionId = tostring(properties.policyDefinitionId),`
	`policyDefinitionReferenceId = tostring(properties.policyDefinitionReferenceId),`
	`stateWeight = iff(complianceState == 'NonCompliant', int(300), iff(complianceState == 'Compliant', int(200), iff(complianceState == 'Conflict', int(100), iff(complianceState == 'Exempt', int(50), int(0)))))`
`| summarize max(stateWeight) by resourceId, policyAssignmentId, policyAssignmentScope, policyAssignmentName`
`| summarize counts = count() by policyAssignmentId, policyAssignmentScope, max_stateWeight, policyAssignmentName`
`| summarize overallStateWeight = max(max_stateWeight),`
`nonCompliantCount = sumif(counts, max_stateWeight == 300),`
`compliantCount = sumif(counts, max_stateWeight == 200),`
`conflictCount = sumif(counts, max_stateWeight == 100),`
`exemptCount = sumif(counts, max_stateWeight == 50) by policyAssignmentId, policyAssignmentScope, policyAssignmentName`
`| extend totalResources = todouble(nonCompliantCount + compliantCount + conflictCount + exemptCount)`
`| extend compliancePercentage = iff(totalResources == 0, todouble(100), 100 * todouble(compliantCount + exemptCount) / totalResources)`
`| project policyAssignmentName, scope = policyAssignmentScope,`
`complianceState = iff(overallStateWeight == 300, 'noncompliant', iff(overallStateWeight == 200, 'compliant', iff(overallStateWeight == 100, 'conflict', iff(overallStateWeight == 50, 'exempt', 'notstarted')))),`
`compliancePercentage,`
`compliantCount,`
`nonCompliantCount,`
`conflictCount,`
`exemptCount`

5. Export the compliance results to a .csv file.
6. Repeat the process for all subscriptions.
7. Create a JIRA ticket and assign all the csv files to it.

For any non-compliance resource found, a JIRA ticket dedicated to that resource should be raised. Based on the outcome of the ticket, the following actions might occur:
- the resource will be remediated
- a proper exception shall be raised with the ticket number in the description

## RTT02-3 Check for unassigned resources

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Open a powershell session and connect to Azure.
2. Run the following code to check for unassigned disks:

`$subsscriptions = @(`
    `"xxx-xxx-xxx",`
    `"xxx-xxx-xxx",`
    `"xxx-xxx-xxx",`
    `"xxx-xxx-xxx"`
`)`
`$table = @()`
`foreach ($subscription in $subscriptions){`
    `set-azcontext -Subscription `
    `$subscription.name`
    `$disks = Get-AzDisk | ? {$_.DiskState -eq "Unattached"} | select name, resourcegroupname`
    `foreach ($disk in $disks){`
        `$sub = Get-AzContext`
        `$props = @{`
            `'Subscription' = $sub.Subscription.Name`
            `'Disk' = $disk.Name`
            `'Size' = $disk.DiskSizeGB`
            `'Resource Group Name' = $disk.ResourceGroupName`
        `}`
        `$obj = New-Object -TypeName PSObject -Property $props`
        `$table += $obj`
    `}`
    `Start-Sleep -Seconds 10`
`}`
`$table | export-csv -Path ""`

3. Open up a JIRA ticket.

If no unassigned resources have been found the ticket can be closed immediately with the appropriate comment.
In case any unassigned resources are found, the csv should be uploaded and the squad lead and the Client should be notified. The contact on the Customer's side can be found by checking the appropriate tag of the Resource Group in which the unassigned resource is located.

## RTT02-4 Check patch status

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure
2. Navigate to Automation Accounts
3. Open the blade for [automation account used for patch management]
4. Navigate to Update Management
5. Check for any non-compliant machines and machines with update agent with an error status
6. Raise a JIRA ticket for any machine found

Important note: It is crucial to have this task completed on Monday due to the fact that, at least with Microsoft, regular patches are released on the second Tuesday of each month. Out-of-band patches are released ahead of schedule. 

# Escalation Contacts

- Squad Lead
- Azure Chapter

# Client Contacts

[Insert Client contacts here]

# Completion Tracker

| Date | RTT02-1 | RTT02-2 | RTT02-3 | RTT02-4 |
|:----:|:-------:|:-------:|:-------:|:-------:|
|      | &check; | &check; | &check; | &check; |