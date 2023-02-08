# Table of Contents
- [Table of Contents](#table-of-contents)
- [Customer Prerequisites](#customer-prerequisites)
- [Schedule / Process](#schedule--process)
- [CHECKS](#checks)
  - [RTT03-1 Check Cost Management Recommendations](#rtt03-1-check-cost-management-recommendations)
  - [RTT03-2 Check Reservation Utilization](#rtt03-2-check-reservation-utilization)
  - [RTT03-2 Check Reservation Recommendations](#rtt03-2-check-reservation-recommendations)
- [Escalation Contacts](#escalation-contacts)
- [Client Contacts](#client-contacts)

# Customer Prerequisites

## For Customers with CDT Lighhouse Onboarded:
- [x] Relevant CDT AAD-Groups added in customer Tenant

## For Customers without CDT Lighthouse Onboardiong:
- [x] Relevant User account in the Customer tenant with the required permissions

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
2. Navigate to Cost Management.
3. For each subscription under the Client's scope, identify if there are any recommendations available.
4. For each recommendation - create a JIRA ticket.

[discussion - handling the JIRA ticket]

## RTT03-2 Check Reservation Utilization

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

## RTT03-3 Check Reservation Recommendations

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