# Check for planned maintenance

1. Log on to Azure.
2. Navigate to Service Health.
3. Navigate to Planned Maintenance.
4. Check if there are any maintenance windows planned which affect the Client's resources.
5. If any found - raise a JIRA ticket.

[decission - ticket details]

# Check for policy compliance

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

[decision - how to communicate this to the customer]

# Check for unassigned resources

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

3. Open up a JIRA ticket and attach the csv to it.

[decission - further handling of the ticket]