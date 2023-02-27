# Table of Contents
- [Table of Contents](#table-of-contents)
- [Customer Prerequisites](#customer-prerequisites)
- [Background](#background)
- [Schedule / Process](#schedule--process)
- [CHECKS](#checks)
  - [RTT01-1 Check Backup Status](#rtt01-1-check-backup-status)
  - [RTT01-2 Check Service Health Status](#rtt01-2-check-service-health-status)
  - [RTT01-3 Check for Alerts](#rtt01-3-check-for-alerts)
  - [RTT01-4 Check Azure AD Connect Health](#rtt01-4-check-azure-active-directory-connect-health)
  - [RTT01-5 Check Network Condition](rtt01-4-check-network-condition)
- [Escalation Contacts](#escalation-contacts)
- [Client Contacts](#client-contacts)

# Customer Prerequisites

## For Customers with CDT Lighhouse Onboarded:
- [x] Relevant CDT AAD-Groups added in customer Tenant

## For Customers without CDT Lighthouse Onboardiong:
- [x] Relevant User account in the Customer tenant with the required permissions

# Background

[Description needed]

# Schedule / Process

* Some of these tasks have to be performed every day starting xxx and going indefinitely until canceled by the customers squad lead.
* Service Management ensures on-time completion of this ticket and that the assignee is available (no holiday/illness/OOO).
* Book your efforts to `xxx` . If you do not have access to this, contact the customers Squad Lead or COO.

# Checks

## RTT01-1 Check Backup Status

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader / Backup Reader |

### Steps

1. Log on to Azure.
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Open the Backup Center.
4. Set the datasource type for Azure Virtual Machines.
5. Check for any failed backups from the past 24 hours.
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
10. Set the time range to the last 24 hours. Ensure that Datasource Location, Job Operation and Job Status are all set to "All"
11. Click the three dots in the upper right hand corner of the generated table and export it to Excel
12. Upload the exported Excel file to [location]

In case any failed backup operations are noticed, a JIRA ticket should be raised.
In case any Virtual Machine has _protection stopped_, a JIRA ticket should be raised.
The Client Contact responsible for the failed backup operation needs to be informed. 

## RTT01-2 Check Service Health Status

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| Global Reader     | Reader                 |

### Steps

1. Log on to Azure.
2. (optional) If accessing the portal via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Check if there are active service health issues.
4. Navigate to Azure Active Directory
5. Check for any active service issues and alerts.

In case of any service health issues, a JIRA ticket should be raised.
Alerts might show up about services that are not in use in that Customet's tenant. In such case the Squad Lead should be contacted to verify if a JIRA ticket is necessary.
The primary Client Contact should be informed about any service health issues.

## RTT01-3 Check for Alerts

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure.
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Check for any alerts fired in the past 24 hours.

For any alerts, a JIRA ticket should be opened.

## RTT01-4 Check Azure Active Directory Connect Health

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| Reader            | None                   |

### Steps

1. Log on to Azure
2. Navigate to Azure Active Directory
3. Navigate to Azure AD Connect 
4. Check the last sync time. By default the sync is done every 30 minutes. If there has been no synchronization for the past (24 hours?) a JIRA ticket needs to be raised.

## RTT01-5 Check Network Condition

### Access / Permission Level

| Required AAD role | Required RBAC role     |
|-------------------|------------------------|
| None              | Reader                 |

### Steps

1. Log on to Azure
2. Navigate to Monitor
3. Navigate to Networks
4. Check if there are any unavailable or degraded resources

A JIRA ticket should be raised for each identified resource.

[a backlog of any exceptions should be created]

# Escalation Contacts

- Squad Lead
- Azure Chapter

# Escalation Contacts

- Squad Lead
- Azure Chapter

# Client Contacts

[Insert Client contacts here]

# Completion Tracker

| Date | RTT01-1 | RTT01-2 | RTT01-3 | RTT01-4 | RTT01-5 |
|:----:|:-------:|:-------:|:-------:|:-------:|:-------:|
|      | &check; | &check; | &check; | &check; | &check; | 
