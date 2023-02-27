# Table of Contents
- [Table of Contents](#table-of-contents)
- [Customer Prerequisites](#customer-prerequisites)
- [Background](#background)
- [Schedule / Process](#schedule--process)
- [CHECKS](#checks)
  - [RTT04-1 Audit Priviliged Role Assignments](#rtt04-1-audit-priviliged-role-assignments)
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

* Some of these tasks have to be performed every 3 months starting on the first working day of January, April, July and October and going indefinitely until canceled by the customers squad lead.
* Service Management ensures on-time completion of this ticket and that the assignee is available (no holiday/illness/OOO).
* Book your efforts to `xxx` . If you do not have access to this, contact the customers Squad Lead or COO.

# Checks

## RTT04-1 Audit priviliged role assignments

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. Navigate to Subscriptions.
3. For each of the subscriptions perform the following tasks:
   - Select the subscription and navigate to Access Control (IAM)
   - Download the Role Assignments
   - Upload the Role Assignments to the [xxx] storage account
   - Download the two most recent reports
   - Run the following script:

     `$older = Import-CSV "[Path to the older report]" | Group-Object -AsHashTable -AsString -Property 'RoleAssignmentId'`
     `$newer = Import-CSV "[Path to the new report]"  | Group-Object -AsHashTable -AsString -Property 'RoleAssignmentId'`

     `$delta = @()`

     `ForEach ($assignment in $newer.Values) {`
       `if (!$older[$assignment.RoleAssignmentId]) {`
          `$delta += $assignment`
       `}`
     `}`
     
     `$delta | Export-CSV -NoTypeInformation -Path "C:\Temp\RoleAssignmentChanges.csv"`
  
   - Open the newly generated report.
   - Confirm that all identified changes have a valid JIRA ticket set in the Description.

If any rogue assignments are identified - raise a JIRA ticket and find the cause of it. 

# Escalation Contacts

- Squad Lead
- Azure Chapter

# Client Contacts

[Insert Client contacts here]

# Completion Tracker

| Date | RTT04-1 |
|:----:|:-------:|
|      | &check; |