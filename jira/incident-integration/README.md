# Cyberhaven for Jira

Cyberhaven for Jira creates and updates a Jira issue for every Cyberhaven incident. Issues are created as Jira Service Management (JSM) incidents or as normal Jira issues. Status, assignee and resolution changes can optionally go back to Cyberhaven.

## Requirements

- A Cyberhaven tenant, with permission to create a streaming destination and profile.
- Jira Cloud, and Jira administrator rights to install and configure the app.
- For **service incidents**: a Jira Service Management project that has an incident request type.
- For **normal issues**: a company-managed project.
- For **reverse sync** (optional): a Cyberhaven API token that can read and update incidents.

## What the app does

- Creates a Jira issue for each new Cyberhaven incident, and updates it when the incident changes.
- Closes the Jira issue when the incident is closed in Cyberhaven, and reopens it when the incident is reopened (if the workflow allows it).
- Fills the issue with the policy, dataset, user, severity and the start and end event details.
- Adds links back to the incident, the file lineage and the user risk profile in Cyberhaven.
- Sets the Jira priority from the policy severity.
- Optionally links to the evidence file in your cloud storage (Amazon S3, Google Cloud Storage or Azure).
- Optionally sends Jira changes (status, assignee, close reason and close note) back to Cyberhaven.
- Shows delivery health, alerts and an activity log on its admin page.

## Install

1. Install **Cyberhaven for Jira** from the Atlassian Marketplace.
2. In Jira, open the settings (gear) menu, choose **Apps**, then **Cyberhaven**. Only Jira administrators see it.

## Set up

### 1. Choose where incidents go (Setup tab)

1. Enter your **Cyberhaven tenant hostname** (it ends with `cyberhaven.io`).
2. Choose **Create incidents as**:
   - **Jira Service Management incident**: issues appear on the Incidents panel of a service project.
   - **Normal Jira issue**: any company-managed project.
3. Pick the **Project**. For a service incident, also pick the **Incident request type**.
4. Choose whether to keep the Jira priority in sync with the Cyberhaven policy severity. When on, every update from Cyberhaven sets the priority again. When off, the priority is set only when the issue is created.
5. Optional: under **Evidence file link**, choose where Cyberhaven keeps captured files and enter the storage details. The link appears only for incidents that carry an evidence file, and analysts need read access to the storage.
6. Press **Save**. The first save creates the Cyberhaven fields and a screen in the project. This takes a few seconds. If it stops at a step, press **Save** again: it continues from there.

### 2. Generate the API key

Press **Generate API key** and copy it. It is shown once and only its hash is stored. If you lose it, press **Regenerate API key**. The old key stops working at once, so update Cyberhaven with the new one.

### 3. Connect Cyberhaven

In Cyberhaven, create a streaming destination and a profile with these settings. The webhook URL is shown on the Setup tab.

| Setting | Value |
|---|---|
| Destination type | `https` |
| Format | `json_lines` |
| Encoding | not set (no compression) |
| URI | the webhook URL from the Setup tab |
| HTTP header | `x-api-key` with the generated API key |
| Profile source | Incidents |
| Change types | `new` and `update` |
| `include_event_details` | true (required for the start and end event fields) |
| `include_ai_summary` | true (recommended) |
| `count_threshold` | up to 500 |

The webhook URL changes if the app is reinstalled. Copy the new one into Cyberhaven then.

### 4. Reverse sync (optional)

Turn on **Send status, assignee, close reason and close note changes to Cyberhaven** only if Jira changes should go back. Enter a Cyberhaven API token. It is checked when you press **Save** and shown masked afterwards. You can change which Cyberhaven close reason each Jira resolution maps to.

- The assignee is sent by email address. Nothing is sent when an assignee is removed, or when Jira does not show the person's email address to the app.
- On closing, the close note holds the Jira resolution and the latest public comment. Internal comments are not sent.
- A change to priority or severity in Jira is not sent to Cyberhaven.

### 5. Check that it works

- **Integration Health** shows recent deliveries, updates sent to Cyberhaven and active alerts. It shows **Active** after incidents arrive and are processed.
- **Activity** lists what the app did (created, updated, closed) and the errors.
- **FAQ** explains the common messages.

## How it behaves

- **Batches:** incidents are created in batches, so a large number does not appear in Jira all at once. A few thousand can take several minutes or more. Nothing needs to be sent again.
- **Description:** the issue description is managed by Cyberhaven and is replaced on every update. Add your own notes as comments.
- **Closing and reopening:** closing an incident in Cyberhaven closes the Jira issue. A JSM incident is moved to Resolved, not Closed, so it can still be updated and reopened. If your workflow later closes it (for example automatically after some days), it stays closed and the Activity tab says so.
- **Changing mode or project:** existing issues keep updating where they are. Only new incidents go to the new place.

## Permissions

| Permission | Why |
|---|---|
| Read and write Jira work | Create, update, close and reopen issues, and add comments |
| Read Jira users and email addresses | Send the assignee's email address to Cyberhaven |
| Manage Jira configuration and projects | Create the Cyberhaven fields, screens and schemes in the chosen project |
| Read service desk requests | Look up the incident request type in the chosen service project |
| Read and write JSM incidents | Create incidents with the Incident API |
| App storage | Keep the data listed below |

## Data

- Incident details are written into Jira issues in your own site. They can include usernames, email addresses and file names.
- Incoming incidents are held in Atlassian Forge storage until they are processed, for 7 days at most.
- The app also stores its configuration, the Cyberhaven API tokens (encrypted), a hash of the webhook key, the links between incidents and issues, an activity log, alerts and delivery records. The activity log, alerts and delivery records expire automatically.
- The app sends data only to your own Cyberhaven tenant, for reverse sync and token renewal.
- Privacy policy: https://www.cyberhaven.com/legal/privacy-policy

## Troubleshooting

| Problem | What to do |
|---|---|
| Nothing arrives in Jira | Open Integration Health and Activity. No deliveries means Cyberhaven is not reaching the app: check the destination URL and the API key. |
| Not all incidents are in Jira yet | A large delivery takes time. Wait before sending again. If the number of issues stops rising, check Activity for errors. |
| Rejected a delivery (401) | The `x-api-key` header is missing or wrong. Add it to the Cyberhaven destination, or regenerate the key and update the destination. A rejected delivery is not created later by itself. |
| Delivery refused (503), app not configured | Save the Setup tab. Cyberhaven keeps refused deliveries and sends them again. |
| Delivery refused (415) | Set the destination format to `json_lines`. |
| Delivery refused (400) | The delivery was cut off or is not JSON Lines. Check the destination format. |
| Alert: Missing event details | Turn on `include_event_details` on the Cyberhaven profile. |
| "Not saved" on the Setup tab | The message names the cause, such as a wrong hostname, a project that is not company-managed, a missing request type, missing permissions in the project or a rejected API token. |
| Provisioning did not finish | Saving needs a Jira administrator. Fix what Activity names and press **Save** again. |
| The issue is closed and cannot be edited | A closed JSM incident is locked by its workflow. The app skips the update and says so in Activity. |
| My description edit disappeared | The description is replaced on every update. Use comments for your own notes. |

## Support

Cyberhaven support portal: https://support.cyberhaven.com

## Release notes

**First release:** incident creation and updates, close and reopen, two-way status sync, links to Cyberhaven, evidence file link, JSM incident support, and an admin page with health, alerts and activity log.
