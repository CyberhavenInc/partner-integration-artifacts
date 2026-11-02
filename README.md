# partner-integration-artifacts

Artifacts that power Cyberhaven marketplace apps. These are files (JSON, scripts, and sometimes
binaries) that cannot be packaged with the marketplace app we ship. Customers download them from
here and add them to the marketplace app themselves. Each subdirectory is a self-contained set of
artifacts for one partner integration, with its own README.

| Integration | Description |
|---|---|
| [Datadog](datadog/incident-automation/README.md) | Creates and updates a Datadog incident for every Cyberhaven incident streamed into Datadog. Includes the Workflow Automation definition (`cyberhaven_create_update_incident.json`) and a setup script for the **Cyberhaven Incident** incident type. |
