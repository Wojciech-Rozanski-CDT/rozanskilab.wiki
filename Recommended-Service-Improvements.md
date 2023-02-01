# NSG Flow Logs should be enabled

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

This feature will work, or will not work.

# Backup Alerts should be configured

Cannot be done via terraform to my knowledge.

# All resource groups and resources should have mandatory tags assigned

At the very minimum we should align 

# A Policy Compliance Tracker should be created

This is to ensure that there is some actual work done on the Policies, and not that they are just applied and that's it.

# A Priviliged Role Assignment tracker should be created

_$older = Import-CSV "[Path to the older report]" | Group-Object -AsHashTable -AsString -Property 'RoleAssignmentId' _
_$newer = Import-CSV "[Path to the new report]"  | Group-Object -AsHashTable -AsString -Property 'RoleAssignmentId'_

_$delta = @()_

_ForEach ($assignment in $newer.Values) { if (!$older[$assignment.RoleAssignmentId]) { $delta += $assignment } }_

_$delta | Export-CSV -NoTypeInformation -Path "C:\Temp\RoleAssignmentChanges.csv"_

# Azure Active Directory Health Alerts should be configured

Administrators will receive alerts by default.
However, AAD Connect alerts should be configured.

# Service Health Alerts should be configured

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