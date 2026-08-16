# Update Any Event with an Action Plugin

> [!IMPORTANT]
> This feature requires xyOps v1.0.68 or newer.

xyOps already includes a built-in action for disabling the current event, but sometimes you need something a little more flexible.  For example, you might have one job start a long-running process, enable a "watcher" event that checks progress every few minutes, and then have the watcher disable itself when the process is finished.

You can do this today with an **Action Plugin**.  The plugin below can enable or disable any xyOps event selected from a menu.

The basic idea is:

- Create an API Key that is allowed to update events.
- Store the API Key in a Secret Vault.
- Create an Action Plugin with two parameters:
	- `event_id`: the event to update.
	- `event_enabled`: whether to enable or disable it.
- Assign the Secret Vault to the plugin, so the API Key is available at runtime.
- Add the plugin as an action wherever you need it.

## Step 1: Create an API Key

![API Key creation page with the event editing privilege selected.](https://pixlcore.com/software/xywiki/update-event-api-key.png)

First, create an API Key for the plugin to use when calling the xyOps REST API.

1. Open **API Keys** in the xyOps sidebar.
2. Click **New API Key**.
3. Give it a clear title, such as `Enable Disable Event Action`.
4. Grant it the event update privilege:
	- In the UI this is shown as **Edit Events**.
	- Internally this is the `edit_events` privilege.
	- This is the privilege required by the `update_event` API.
5. Save the API Key.
6. Copy the generated key value immediately.

The API Key secret is only shown once, so keep it handy for the next step.

> [!TIP]
> Scope this key as narrowly as your setup allows.  It only needs to call `update_event`, which requires `edit_events`, plus whatever category or target access applies to the events you plan to update.

## Step 2: Create a Secret Vault

![Secret Vault variable editor with XYOPS_API_KEY entered.](https://pixlcore.com/software/xywiki/update-event-secret-setup.png)

Now store the API Key in a Secret Vault, so it does not need to appear in the plugin source code or action parameters.

1. Open **Secrets** in the xyOps sidebar.
2. Click **New Vault**.
3. Give it a title, such as `Event Update Credentials`.
4. Add a secret variable:
	- **Variable Name:** `XYOPS_API_KEY`
	- **Variable Value:** paste the API Key from Step 1.
5. Save the vault.

You can leave **Plugin Access** empty for now, because the plugin does not exist yet.  We will come back and assign the vault after the plugin is created.

## Step 3: Create the Action Plugin

![New Action Plugin form with title, executable, and script fields.](https://pixlcore.com/software/xywiki/update-event-plugin-setup.png)

Next, create the Action Plugin itself.

1. Open **Plugins** in the xyOps sidebar.
2. Click **New Plugin**.
3. Set **Plugin Title** to something like `Enable or Disable Event`.
4. Check **Plugin Enabled**.
5. Set **Type** to **Action Plugin**.
6. Pick a cool icon like `toggle-switch`.
7. Set **Executable** to:

```sh
/bin/bash
```

8. Click **Edit Script** and paste this source code:

```sh
set -e
curl -s -X POST -H "Content-Type: application/json" -H "X-API-Key: $XYOPS_API_KEY" -d "{\"id\":\"$event_id\",\"enabled\":$event_enabled}" "${XYOPS_BASE_URL}/api/app/update_event/v1" >/dev/null
echo '{"xy":1,"code":0,"description":"Event updated successfully."}'
```

That is the whole plugin.  xyOps passes the plugin parameters as environment variables named after their Param IDs, so the shell script receives `event_id` and `event_enabled` automatically.  The assigned Secret Vault provides `XYOPS_API_KEY`.  xyOps also provides `XYOPS_BASE_URL`, which contains the correct local URL for reaching the primary conductor API.

## Step 4: Add Plugin Parameters

![Plugin parameter list showing event_id and event_enabled.](https://pixlcore.com/software/xywiki/update-event-plugin-params.png)

Still on the plugin edit page, add these two parameters.

### Parameter 1: Select Event

Create a new parameter with these settings:

| Field | Value |
|-------|-------|
| Param ID | `event_id` |
| Label | `Select Event` |
| Control Type | `System Menu` |
| System Menu | `Events` |
| Multi-Select Menu | Unchecked |

This presents a drop-down menu of all events.  When the action runs, xyOps passes the selected event ID to the plugin as `params.event_id`.

### Parameter 2: Enable or Disable

Create another parameter with these settings:

| Field | Value |
|-------|-------|
| Param ID | `event_enabled` |
| Label | `Enable or Disable` |
| Control Type | `Menu` |
| Menu Items | `Enable [true], Disable [false]` |
| Multi-Select Menu | Unchecked |

This presents a simple menu with two choices.  The visible labels are `Enable` and `Disable`, while the values passed to the plugin are `true` and `false`.

Save the plugin when both parameters are in place.

## Step 5: Assign the Secret Vault to the Plugin

![Secret Vault Plugin Access menu with the Action Plugin selected.](https://pixlcore.com/software/xywiki/update-event-secret-access.png)

Now that the plugin exists, go back and assign the Secret Vault to it.

1. Open **Secrets**.
2. Edit the vault you created earlier.
3. Find **Plugin Access**.
4. Select the `Enable or Disable Event` plugin.
5. Save the vault.

This is the step that makes the `XYOPS_API_KEY` environment variable available to the plugin when it runs.

## Step 6: Test the Plugin

![Test Action Plugin dialog.](https://pixlcore.com/software/xywiki/update-event-test-action.png)

Before wiring this into an important workflow, test it manually.

1. Open the `Enable or Disable Event` plugin.
2. Click **Test Action Plugin**.
3. Choose a safe test event in **Select Event**.
4. Choose **Disable**.
5. Run the test and confirm that the event is disabled.
6. Run the test again with **Enable** and confirm that the event is enabled again.

If both tests work, the plugin is ready to use in real actions.

## Step 7: Use It as an Action

You can now add this Action Plugin anywhere xyOps supports actions, including events, workflows, alerts, categories, and channels.

![Configure action plugin inside event.](https://pixlcore.com/software/xywiki/update-event-final-action.png)

For a watcher-style workflow, one common pattern looks like this:

1. On the job that starts the long-running process, add an action:
	- **Condition:** `start` or `success`, depending on when the watcher should begin.
	- **Action Type:** `Action Plugin`
	- **Plugin:** `Enable or Disable Event`
	- **Select Event:** your watcher event.
	- **Enable or Disable:** `Enable`
2. On the watcher event, add an action for when the watcher detects completion:
	- **Condition:** usually `success`, if your watcher exits successfully only when the process is done.
	- **Action Type:** `Action Plugin`
	- **Plugin:** `Enable or Disable Event`
	- **Select Event:** the watcher event itself.
	- **Enable or Disable:** `Disable`

This allows the watcher to stay disabled most of the day, turn on only when needed, and turn itself off once its work is complete.

## Troubleshooting

### Missing XYOPS_API_KEY

The Secret Vault is probably not assigned to the plugin, or the variable name is different.  Edit the vault and make sure:

- The variable is named exactly `XYOPS_API_KEY`.
- The plugin is selected under **Plugin Access**.
- The vault is enabled.

### API Key does not have permission

If the action fails with a privilege error, edit the API Key and make sure it has the event editing privilege.  In the API this is `edit_events`, and it is required by `update_event`.

Also check any category or target restrictions that may apply to the API Key via roles.

### Connection refused

The plugin could not reach the local xyOps API.  Make sure you are running xyOps v1.0.68 or newer, and confirm that `XYOPS_BASE_URL` is available to the plugin:

```sh
echo "$XYOPS_BASE_URL"
```

xyOps sets this automatically using the primary conductor's local protocol and port, so you should not need to hard-code or customize the URL in the script.

### The wrong event changed

Double-check the **Select Event** value in the action configuration.  The System Menu stores the selected event's internal ID, so event title changes will not break existing actions.

## Why This Works

Action Plugins run on the primary conductor server.  xyOps passes plugin parameters and assigned Secret Vault variables as environment variables.  This means the shell script can safely receive:

- `event_id`, selected from xyOps itself using a System Menu.
- `event_enabled`, selected from a simple two-item menu.
- `XYOPS_API_KEY`, injected from the Secret Vault.
- `XYOPS_BASE_URL`, injected by xyOps with the local primary conductor URL.

The plugin then calls:

```text
POST /api/app/update_event/v1
```

with this JSON body:

```json
{
	"id": "EVENT_ID_HERE",
	"enabled": true
}
```

Because `update_event` shallow-merges the request into the existing event, the plugin only needs to send the event ID and the new enabled state.  Everything else about the event remains unchanged.
