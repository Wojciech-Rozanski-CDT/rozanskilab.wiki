# Table of Contents
- [Table of Contents](#table-of-contents)
- [Customer Prerequisites](#customer-prerequisites)
- [Schedule / Process](#schedule--process)
- [CHECKS](#checks)
  - [RTT03-1 Check Cost Management Recommendations](#rtt03-1-check-cost-management-recommendations)
  - [RTT03-2 Check Security Recommendations](#rtt03-2-check-security-recommendations)
  - [RTT03-3 Check Reliability Recommendations](#rtt03-3-check-reliability-recommendations)
  - [RTT03-4 Check Operational Excellence Recommendations](#rtt03-4-check-operational-excellence-recommendations)
  - [RTT03-5 Check Performance](#rtt03-5-check-performance-recommendations)
  - [RTT03-6 Check Reservation Utilization](#rtt03-6-check-reservation-utilization)
  - [RTT03-7 Check Reservation Recommendations](#rtt03-7-check-reservation-recommendations)
  - [RTT03-8 Monthly backup report](#rtt03-8-monthly-backup-report)
  - [RTT03-9 Monthly security check](#rtt03-9-monthly-security-check)
  - [RTT03-10 Check for Policy Compliance](#rtt03-10-check-for-policy-compliance)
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

* Some of these tasks have to be performed every month starting xxx and going indefinitely until canceled by the customers squad lead.
* These tasks should start on the first working day of the given month, and completed at latest until EOB on the last working day of the week.
* Service Management ensures on-time completion of this ticket and that the assignee is available (no holiday/illness/OOO).
* Book your efforts to `xxx` . If you do not have access to this, contact the customers Squad Lead or COO.

# Checks

## RTT03-1 Check Cost Management Recommendations

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Navigate to Advisor.
3. Navigate to Cost Recommendations
4. For each subscription under the Client's scope, identify if there are any recommendations available.
5. For each recommendation - create a JIRA ticket.

[
Discussion - handling the JIRA ticket

Proposal:
1. Validate the actual possibility of implementing the recommendation.
2. Validate the potential cost impact of the implementation (both increase or decrease)
3. Depending on the outcome of the investigation, a change request should be raised. Possible outcomes are:
   - implementation
   - postpone
   - dismissal
]

## RTT03-2 Check Security Recommendations

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Navigate to Advisor.
3. Navigate to Security Recommendations
4. For each subscription under the Client's scope, identify if there are any recommendations available.
5. For each recommendation - create a JIRA ticket.

[discussion - handling the JIRA ticket]

## RTT03-3 Check Reliability Recommendations

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Navigate to Advisor.
3. Navigate to Reliability Recommendations
4. For each subscription under the Client's scope, identify if there are any recommendations available.
5. For each recommendation - create a JIRA ticket.

## RTT03-4 Check Operational Excellence Recommendations

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Navigate to Advisor.
3. Navigate to Operational Excellence Recommendations
4. For each subscription under the Client's scope, identify if there are any recommendations available.
5. For each recommendation - create a JIRA ticket.

## RTT03-5 Check Performance Recommendations

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Navigate to Advisor.
3. Navigate to Performanc Recommendations
4. For each subscription under the Client's scope, identify if there are any recommendations available.
5. For each recommendation - create a JIRA ticket.

## RTT03-6 Check Reservation Utilization

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Make a screenshot of the reservation utilization.
4. Create a JIRA ticket and attach the screenshot to it.

[decission - ticket handling]

## RTT03-7 Check Reservation Recommendations

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Hit Purchase Now and selevt Virtual Machines. 
4. Make a screenshot of the recommended reservations.
5. Repeat for Blob Storage and Azure Backup.
5. Create a JIRA ticket and attach the screenshots.

[decision - ticket handling]

## RTT03-8 Monthly backup report

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader / Backup Reader |

### Steps

1. Log on to Azure.
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Open the Backup Center.
4. Set the datasource type for Azure Virtual Machines.
5. Check for any failed backups from the past 1 month.
6. Check if there are any instances with _protection stopped_.
7. Repeat steps 5 and 6 for all other datasources.

### Alternative Method - if Recovery Services Vault Diagnostics data is sent to a Log Analytics Workspace

1. Log on to Azure.
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Open the Backup Center.
4. Make sure all subscriptions are selected as datasource subscription
5. Navigate to Backup Reports
6. In the Get Started tab click the "Click here" button in the pink-ish box
7. Navigate to the View Reports tab
8. Open the backup job history
9. Select the workspace which is receiving the Recovery Services Vault diagnostic settings
10. Set the time range to the last 1 month. Ensure that Datasource Location, Job Operation and Job Status are all set to "All"
11. Click the three dots in the upper right hand corner of the generated table and export it to Excel
12. Navigate to the Usage tab. 
13. Download the _Protected Instances Trend_, _Cloud Storage Trend_ and _Protected Instances and Storage by Billed Entity_ excel files.
12. Upload the exported Excel files to [location]

A JIRA ticket with the summarization should be raised. It should include all ticket numbers reported during the given month for failed backups. 

## RTT03-9 Monthly security check

### Access / Permission Level

| Required AAD role | Required RBAC role       |
|-------------------|--------------------------|
| None              | Reader / Security Reader |

### Steps

1. Log on to Azure.
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Navigate to Defender for Cloud.
4. Navigate to the Security Posture
5. Record the security posture for each subscription. 
6. Navigate to the Regulatory Compliance.
7. Record the number of passed controls.

The records should be kept for tracking in the [enter runbook or excel link here]
Squad Leads should be notified if there are no improvements in the security posture or the regulatory compliance.

## RTT03-10 Check for policy compliance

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

# Escalation Contacts

- Squad Lead
- Azure Chapter

# Client Contacts

[Insert Client contacts here]

# Completion Tracker

| Date | RTT03-1 | RTT03-2 | RTT03-3 | RTT03-4 | RTT03-5 | RTT03-6 | RTT03-7 | RTT03-8 | RTT03-9 |
|:----:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|:-------:|
|      | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | &check; | 
