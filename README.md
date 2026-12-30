# partner-integration-artifacts

Artifacts that power Cyberhaven marketplace apps. These are files (JSON, scripts, and sometimes
binaries) that cannot be packaged with the marketplace app we ship. Customers download them from
here and add them to the marketplace app themselves. Each subdirectory is a self-contained set of
artifacts for one partner integration, with its own README.

| Integration | Description |
|---|---|
| [Datadog](datadog/incident-automation/README.md) | Creates and updates a Datadog incident for every Cyberhaven incident streamed into Datadog. Includes the Workflow Automation definition (`cyberhaven_create_update_incident.json`) and a setup script for the **Cyberhaven Incident** incident type. |
| [Jira](jira/incident-integration/README.md) | Creates and updates a Jira issue for every Cyberhaven incident, as a Jira Service Management incident or a normal issue. Delivered as the **Cyberhaven for Jira** app from the Atlassian Marketplace; this page has the setup guide. |
