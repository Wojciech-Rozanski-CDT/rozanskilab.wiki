# NSG Flow Logs should be enabled

## Justification

NSG Flow Logs provide one of the best, if not the best diagnostic capabilities when it comes to network traffic. Being able to identify if given packets reach the NSG close to the destination allow us to narrow down potential causes of the given issue.

The additional advantage of using NSG Flow logs is that they are kept in a Storage Account. This eliminates the necessity to use a Log Analytics Workspace, which in turn can potentially lead to cost savings. 

NSG Flow Logs is also a requirement to have Traffic Analytics enabled, a feature that can further boost the troubleshooting options. This does however require a Log Analytics Workspace.

## Enablement options

NSG Flow Logs can be easily enabled via Terraform.
As an example:

_resource "azurerm_network_watcher_flow_log" "nsg-ApplicationGateway-hub-001" {_
  _network_watcher_name = data.azurerm_network_watcher.NetworkWatcher_westeurope.name_
  _resource_group_name  = data.azurerm_resource_group.NetworkWatcherRG.name_
  _name                 = "flowLog-nsg-ApplicationGateway-hub-001"_

  _network_security_group_id = azurerm_network_security_group.nsg-ApplicationGateway-hub-001.id_
  _storage_account_id        = azurerm_storage_account.strozlabdiageuw001.id_
  _enabled                   = true_

  _retention_policy {_
    _enabled = true_
    _days    = 7_
  _}_

  _/*_
  _traffic_analytics {_
    _enabled               = true_
    _workspace_id          = azurerm_log_analytics_workspace.test.workspace_id_
    _workspace_region      = azurerm_log_analytics_workspace.test.location_
    _workspace_resource_id = azurerm_log_analytics_workspace.test.id_
    _interval_in_minutes   = 10_
  _}_
  _*/_
_}_

# Backup Reports should be configured

## Justification

Backup Reports provide valuable insights to the state of the backup service, as well as information about storage used for backups. It is a great enhancement over the standard checks.

## Enablement

Enabling backup reports essentially comes down to configuring diagnostic settings on the respective Recovery Services Vault. This can be done with Terraform using the azurerm_monitor_diagnostic_setting module.

# Backup Alerts should be configured

## Justification

While checking for failed backup jobs is a daily task in the Managed Service offering, enabling backup reports will provide an additional mechanism to limit out the possibility of human error. 

## Enablement

From what I know, this can only be done from the Recovery Services Vault level. It cannot be programmed via code. 

# All resource groups and resources should have mandatory tags assigned

## Justification

Espoecially important during any kind of troubleshooting. From the Managed Services perspective, there are 3 things that need to be easily identifiable:
- the workload name
- the Service Class of a given workload (Low / Medium / High / Critical / People are dying)
- the primary and secondary contact from the Client side (in case something critical breaks down in the middle of the night, the server needs to be rebooted etc. we need to know whom to contact to receive approvals)
- CDT managed - to identify if the resources are fully managed by CDT, or whether there is a third party managing this
- Service Contract number

Ideally, those two tags should be configured on the Resource Group level and inherited by underlying resources.

## Enablement

Unfortunately this will not be an easy process because it involves the following:
- identification of the workloads in all Resource Groups and the contacts for them
- manually adding the tags for those RGs that have not been created with Terraform
- updating the Terraform code for those that did

# A Policy Compliance Tracker should be created

## Justification

It is our standard to deploy certain auditing policies, like the Azure/CIS Policy. But the deployment itself is not enough.
A policy compliance tracker will ensure that there is some actual work done on the policy compliance, and not that they are just applied and left on their own.

## Enablement

This is to be decided. This can be either done via Excel sheet shared with the Client, with a markdown table in the Client's squad repo. To be discussed.
GitHub Project is another option.

# A Priviliged Role Assignment tracker should be created

## Justification

It should be a quarterly task to audit priviliged role assignments. Most importantly, we need to identify any deltas and ensure that JIRA tickets have been created for them. 

## Enablement

Just like with the policy compliance tracked, either an Excel sheet or a markdown table should be prepared. 
The deltas can be found using a simple Powershell script:

_$older = Import-CSV "[Path to the older report]" | Group-Object -AsHashTable -AsString -Property 'RoleAssignmentId' _
_$newer = Import-CSV "[Path to the new report]"  | Group-Object -AsHashTable -AsString -Property 'RoleAssignmentId'_

_$delta = @()_

_ForEach ($assignment in $newer.Values) { if (!$older[$assignment.RoleAssignmentId]) { $delta += $assignment } }_

_$delta | Export-CSV -NoTypeInformation -Path "C:\Temp\RoleAssignmentChanges.csv"_

# Service Health Alerts should be configured

## Justification

While checking the Service Health is a daily task in the Managed Service offering, enabling alerts will provide an additional mechanism to limit out the possibility of human error. 

## Enablement

Currently the OPS Team is investigating the possibility to use OPS Stack for this. 
Until it's done hoever, this can be easily done with a Terraform module.

Decission needs to be made who will receive those alerts and using which mechanism (email/sms/webhook etc.).

Sample Terraform code:

_resource "azurerm_monitor_action_group" "ag-ServiceHealthAlerts" {_
  _name                = "ag-ServiceHealthAlerts"_
  _resource_group_name = azurerm_resource_group.rg-AzureAlerts-euw-001.name_
  _short_name          = "SHA"_

    _email_receiver {_
    _name          = "SendToRozanski"_
    _email_address = "wr@cloudeteer.de"_
  _}_

_}_

_resource "azurerm_monitor_activity_log_alert" "alert-serviceHealth-global-001" {_
  _name                = "alert-serviceHealth-global-001"_
  _resource_group_name = azurerm_resource_group.rg-AzureAlerts-euw-001.name_
  _scopes              = [data.azurerm_subscription.current.id]_
  _description         = "This alert will monitor any Service Health actions"_

  _criteria {_
    _category = "ServiceHealth"_
	
	_service_health {_
      _locations = var.service_health_locations_
      _services  = var.service_health_services_
    _}_
	
  _}_

  _action {_
    _action_group_id = azurerm_monitor_action_group.ag-ServiceHealthAlerts.id_
  _}_
_}_