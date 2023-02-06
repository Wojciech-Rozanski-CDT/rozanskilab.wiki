# Table of Contents
- [Table of Contents](#table-of-contents)
- [Customer Prerequisites](#customer-prerequisites)
- [Access / Permission Level](#access--permission-level)
- [Background](#background)
- [Schedule / Process](#schedule--process)
- [CHECKS](#checks)
  - [Check Cost Management Recommendations](#check-cost-management-recommendations)
  - [Check Reservation Utilization](#check-reservation-utilization)
  - [Check Reservation Recommendations](#check-reservation-recommendations)
- [Escalation Contacts](#escalation-contacts)
- [Client Contacts](#client-contacts)

# Customer Prerequisites

## For Customers with CDT Lighhouse Onboarded:
- [x] Relevant CDT AAD-Groups added in customer Tenant

## For Customers without CDT Lighthouse Onboardiong:
- [x] Relevant User account in the Customer tenant with the required permissions

# Access / Permission Level

| Task                       | Required AAD role | Required RBAC role     |
|----------------------------|-------------------|------------------------|
| Planned Maintenance Check  | None              | Reader                 |
| Policy Compliance Check    | None              | Reader                 |
| Unassigned Resources Check | Reader            | Reader                 |

# Background

[Description needed]

# Schedule / Process

* Some of these tasks have to be performed every month starting xxx and going indefinitely until canceled by the customers squad lead.
* These tasks should start on the first working day of the given month, and completed at latest until EOB on the last working day of the week.
* Service Management ensures on-time completion of this ticket and that the assignee is available (no holiday/illness/OOO).
* Book your efforts to `xxx` . If you do not have access to this, contact the customers Squad Lead or COO.

# Checks

# Check Cost Management Recommendations

1. Log on to Azure.
2. Navigate to Cost Management.
3. For each subscription under the Client's scope, identify if there are any recommendations available.
4. For each recommendation - create a JIRA ticket.

[discussion - handling the JIRA ticket]

# Check Reservation Utilization

1. Log on to Azure
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Make a screenshot of the reservation utilization.
4. Create a JIRA ticket and attach the screenshot to it.

[decission - ticket handling]

# Check Reservation Recommendations

1. Log on to Azure
2. (optional) If accessing the portail via a Lighthouse account, set the subscription filter to show subscriptions from the relevant Tenant only.
3. Hit Purchase Now and selevt Virtual Machines. 
4. Make a screenshot of the recommended reservations.
5. Repeat for Blob Storage and Azure Backup.
5. Create a JIRA ticket and attach the screenshots.

[decision - ticket handling]