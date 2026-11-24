# Hidden Features

xyOps includes a number of shortcuts and quality-of-life features that are easy to miss.  This guide collects them in one place so you can work faster without having to discover them by accident.

On macOS, use the <kbd>Option</kbd> key wherever this guide mentions <kbd>Alt</kbd>.  On Windows and Linux, use <kbd>Alt</kbd>.

## Alt Click Shortcuts

Holding <kbd>Alt</kbd> while you click unlocks several shortcuts throughout xyOps:

- **Skip a confirmation dialog.**  Hold <kbd>Alt</kbd> while clicking an action that normally asks for confirmation.  xyOps immediately accepts the dialog's primary action.  This works for regular and destructive confirmations, so use it carefully.
- **Toggle protected enable/disable checkboxes.**  When accidental-click protection is enabled by your administrator ([`client.alt_to_toggle`](https://docs.xyops.io/#Docs/config/client-alt_to_toggle)), hold <kbd>Alt</kbd> while toggling Events, Alerts, Plugins, Web Hooks, Roles, Buckets, or Channels.
- **Zoom out on a graph.**  Clicking a zoomable graph zooms in around the point under the pointer.  Alt-click the graph to zoom out instead.
- **Copy graph data as JSON.**  Hover over a graph to reveal its tools.  Hold <kbd>Alt</kbd> while clicking **Copy Image Link** to copy the graph's raw JSON data instead of uploading and copying an image link.
- **Dismiss all toasts of the same type.**  Hold <kbd>Alt</kbd> and click an error toast, for example, to dismiss all current error toasts at once.  This works whether the notifications are stacked or shown individually.  A regular click on a stack expands it.

Other Alt shortcuts for editing Events and Workflows are covered in the sections below.

## Select Ranges in Multi-Select Menus

You can select a continuous range of items in a multi-select menu with <kbd>Shift</kbd>:

1. Select the first item in the range.
2. Hold <kbd>Shift</kbd> and select the last item.
3. xyOps selects both items and everything between them.

This works in multi-select menus that stay open until you click **Accept**, such as target, tag, action-condition, and similar menus.

## Select Repeating Patterns in Multi-Select Menus

You can also select a repeating pattern of items in a multi-select menu with <kbd>Alt</kbd>:

1. Select the first item in the pattern.
2. Hold <kbd>Alt</kbd> and select the next item.
3. xyOps uses the distance between those two items as a step, then selects the same pattern through the rest of the menu.

For example, select item 2 normally and then Alt-click item 5.  xyOps also selects items 8, 11, 14, and so on.

## Edit Raw Event or Workflow JSON

For advanced edits, open an Event or Workflow's view page, hold <kbd>Alt</kbd>, and click **Edit**.  Instead of opening the normal form or Workflow editor, xyOps opens the underlying editable object in a JSON editor.

Make your changes and click **Save Changes** to update the object.  xyOps preserves the object's internal creation, modification, and revision metadata automatically.

> [!WARNING]
> Raw JSON editing bypasses many of the guardrails provided by the UI editor.  Invalid or inconsistent data can prevent an Event or Workflow from loading or running correctly.  Export a copy first if you are making a substantial change.

## Drop a Local File into the Code Editor

Whenever xyOps opens a Code Editor dialog, you can drag a local text or code file directly onto the editor to load its contents.  This works anywhere the shared Code Editor appears, including Plugin scripts, raw JSON editors, and other advanced configuration fields.

If the editor is not locked to a particular format, xyOps examines the file contents and automatically selects an appropriate syntax-highlighting mode.  Only the first dropped file is loaded.

> [!WARNING]
> Dropping a file replaces everything currently in the editor.  Copy any unsaved work you want to keep before loading the file.

## Drop Files into a Server Terminal

Drag one or more files from your computer into an open xyOps server terminal.  The **Upload Files to Server** dialog opens with your files selected.  This requires xyOps 1.1.17 or later and xySat 1.1.12 or later on the target server.

1. Review **Target Directory**.  xyOps fills in the terminal's current directory when available.  You can enter a different full path or leave the field blank to use the server's temporary directory.
2. On Linux and macOS servers, you can set the files' owner and group with **Save as User** and **Save as Group**.  Both fields accept names or numeric IDs.
3. Click **Transfer Now**.  You can keep using the terminal while the files transfer in the background.

## Skip a Job's Start or Retry Delay

When a job is waiting in **Start Delay** or **Retry Delay**, its state label is clickable.  Click the label, then confirm **Skip Delay** to release the job immediately instead of waiting for the countdown to finish.

This shortcut appears anywhere xyOps renders the live job state, including Job Details and live job tables.  You need the **Run Jobs** privilege to use it.

You can also hold <kbd>Alt</kbd> while clicking the delay label to accept the confirmation immediately.

## Add a Custom Icon to a Running Job

A Plugin can give its running job a custom icon by printing an `icon` message to STDOUT:

```json
{ "xy": 1, "icon": "database-alert" }
```

xyOps displays the icon with the job in search results and on the Job Details page.  The value must be a valid [Material Design Icons Icon ID](https://pictogrammers.com/library/mdi/).

## Add Job Tags by Title from a Running Job

Normally, tags in a Plugin's STDOUT push message are specified using their internal IDs.  When your running job needs to choose tags dynamically, you can specify each tag by its title instead:

```js
process.stdout.write(JSON.stringify({
	xy: 1,
	push: {
		tags: ['Needs Triage', 'Severity 1']
	}
}) + '\n');
```

When the job completes, xyOps looks for tag definitions with those exact titles and replaces the titles with their internal IDs.  This also means tag-based completion actions see the normalized IDs.

Title matching is exact and case-sensitive.  If xyOps cannot find a matching tag ID or title, it ignores that value and adds a warning to the job's activity log.  Continue to use tag IDs for tags configured through the xyOps UI and for tag actions.

## Send a Custom Email from a Running Job

A Plugin can add an email action to its own running job by printing a [push message](https://docs.xyops.io/#Docs/plugins/job-actions) to STDOUT.  The action can wait for a result condition such as `success`, `error`, or `complete`, so the Plugin can decide at runtime whether an email should be added and what it should contain.

Here is a Node.js example that adds an email to be sent when the job completes:

```js
const emailBody = [
	'<!-- Subject: Custom xyOps Job Report -->',
	'<!-- Title: Job Report -->',
	'<!-- Button: View Job | {{links.job_details}} -->',
	'',
	'The job has finished.  This message was created dynamically by the running Plugin.'
].join('\n');

process.stdout.write(JSON.stringify({
	xy: 1,
	push: {
		actions: [{
			condition: 'complete',
			type: 'email',
			enabled: true,
			users: [],
			email: 'admin@example.com',
			body: emailBody
		}]
	}
}) + '\n');
```

The `body` supports GitHub Flavored Markdown, xyOps expressions, and special HTML comments for metadata such as `Subject`, `Title`, and `Button`.  You can omit `body` to use the standard job notification email.

Pushed actions are appended to the job's existing actions.  They cannot replace or remove actions that are already present.  Use the special `instant` condition if the email should be sent as soon as xyOps receives the push instead of waiting for the job to finish.

## Fire a Web Hook from a Running Job

A Plugin can fire a configured Web Hook using the same dynamic-action technique.  Print a `push.actions` message to STDOUT with the `web_hook` action type and the ID of the Web Hook you want to invoke.

xyOps ships with a sample Web Hook named **Example Hook**, which has the fixed ID `example_hook`.  This Node.js example uses the `instant` condition, so xyOps fires the Web Hook as soon as it receives the message:

```js
process.stdout.write(JSON.stringify({
	xy: 1,
	push: {
		actions: [{
			condition: 'instant',
			type: 'web_hook',
			enabled: true,
			web_hook: 'example_hook',
			text: 'This Web Hook was fired dynamically by the running Plugin.'
		}]
	}
}) + '\n');
```

The optional `text` property is appended to the standard job message sent to the Web Hook.  The configured Web Hook controls the destination URL, HTTP method, headers, body template, timeout, retries, and other delivery settings.

The built-in **Example Hook** sends a JSON `POST` request to `https://httpbin.org/post`, making it useful for a quick test.  You can inspect the Web Hook result in the job's action details.  For a production integration, create or edit a Web Hook on the **Web Hooks** page and replace `example_hook` with its ID.

## Desolder One Workflow Solder Point

You do not have to detach an entire Workflow node just to remove the connections on one side of it.

1. Select a single node so its solder points appear.
2. Hold <kbd>Alt</kbd> and click the solder point you want to clear.
3. xyOps removes the connections attached to that solder point and leaves the node's other connections intact.

For Event and Job nodes, this lets you clear incoming connections, normal outgoing connections, or resource-limit connections independently.  If multiple connections share the selected solder point, they are all removed together.

## Create and Connect a Workflow Node in One Step

While soldering a Workflow connection, click an empty spot on the canvas instead of an existing solder point.  xyOps opens an **Add New Node** menu containing only node types that are compatible with the connection you started.

Choose a node type and complete its configuration.  xyOps places the new node at the clicked location and automatically connects it to the original node.

You can also finish a solder by clicking anywhere on a compatible existing node.  You do not have to click its small solder-point button.

## Quick-Edit Workflow Nodes and Conditions

The Workflow editor includes several quick gestures that save trips to the toolbar:

- **Edit a node:** Double-click a node to open its editor.
- **Change a condition:** Click the condition label on a connection to choose a new result condition or custom tag.
- **Add an area to the selection:** With the **Draw** tool active, hold <kbd>Shift</kbd> while dragging a selection rectangle.  Nodes inside the rectangle are added to the current selection instead of replacing it.

## Snap Workflow Nodes to the Grid

To line up Workflow nodes precisely, select one or more nodes and begin dragging them.  Hold <kbd>Alt</kbd> while you drag to snap every selected node to the Workflow editor's 20-pixel grid.

You can also select a node and use the arrow keys to move it one 20-pixel grid step at a time.

Hold <kbd>Shift</kbd> while clicking individual nodes to add or remove them from the current selection.

## Highlight a Workflow Node's Job Rows

On a Workflow Job Details page, click an Event, Job, or Controller node in the Workflow diagram.  xyOps highlights every related row in the job table below and smoothly scrolls the first matching row into view.

This is especially useful when a node ran more than once because of retries, loops, or multiplexing.  Click the selected node again, or click the diagram background, to clear the highlight.

You can also double-click an Event or Job node to open the first available job associated with that node.

## Hover Over Event Status for the Last Run Time

Hover over a completed result label in the **Status** column on the Event or Workflow list to see the exact date and time when the latest job completed.

The label updates live as jobs start and finish.  It also shows a relative age after the completed result is at least one minute old.

## Click Event Status to Open the Latest Job

Click a completed result label in the **Status** column to open that job's details page directly.

Active labels are clickable too.  Click one to open the live job.  If the Event has multiple active jobs, the label opens the Event view so you can see all of them.

## Test Unsaved Event or Workflow Changes

You can test edits without saving them first.  While editing an Event or Workflow, click **Test** or press <kbd>T</kbd>.  xyOps builds an ad-hoc test job from the form's current state, including any changes that have not been saved to the Event.

The Test dialog also lets you:

- Choose which action conditions are enabled for the test.
- Enable or disable all resource limits.
- Supply custom JSON input data.
- Upload input files.
- Enter values for user-defined Event parameters.

Click **Run Now** to launch the test in a new browser tab.  Your editor stays open in the original tab with all unsaved changes intact.  Test jobs are labeled and tagged as test runs so you can distinguish them in history and search results.

## Filter or Page the Event Graphs

The performance graphs on an Event view follow the **Completed Jobs** table.  When you change the completed-job filter or move to another page of results, xyOps rebuilds the graphs from that same filtered page of jobs.

This applies to the Performance, CPU, Memory, I/O, and Network graphs.  It also affects the summary values calculated from the completed jobs, including average elapsed time, average CPU and memory, average log size, and success rate.

This behavior is useful for comparing slices of history.  For example, select **Errors** to graph only failed runs, or move through the table's pages to compare an older batch of jobs with the newest batch.  A graph is hidden when the current result page contains fewer than two jobs.

## Open a Ticket with a Short URL

You can open a Ticket directly by putting its number after the xyOps URL hash.  For example, this shortened URL opens Ticket `1234`:

```text
https://your-xyops.example/#1234
```

xyOps automatically expands the numeric shortcut into the full Ticket view URL.  This is handy when typing a Ticket link manually or sharing one in chat.

## Navigate Server and Group History with Arrow Keys

On a Server or Group Historical View, press <kbd>Left Arrow</kbd> to move to the previous time slice and <kbd>Right Arrow</kbd> to move to the next one.

The amount of time depends on the current view:

| Historical View | Each Arrow-Key Step |
|-----------------|---------------------|
| Hourly | One hour |
| Daily | One day |
| Monthly | One month |
| Yearly | One year |

The shortcuts perform the same actions as the **Prev** and **Next** buttons in the page header.  xyOps also accounts for month and year boundaries and daylight-saving time changes when moving between slices.

## Import XYPDF Files from Any Page

You can drag and drop an xyOps Portable Data Format (XYPDF) file onto any xyOps browser window.  You do not need to navigate to the Events, Workflows, or Plugins page first.

Drop a plain `.json` XYPDF file or a Gzip-compressed `.json.gz` XYPDF file into the window.  xyOps reads the file, identifies the object types it contains, and opens the normal import confirmation flow.  Multi-item files, such as Workflows exported with dependent Events or Plugins, are imported together.

Before importing, xyOps shows the contents for inspection.  It also warns you when an object will replace existing data or when an imported Event or Workflow contains active triggers.  Review this information carefully and only import XYPDF files from sources you trust.

Your account still needs the required privileges for every object type in the file.  Drag and drop is a shortcut into the standard import process, not a way around its validation or security checks.

For details about the file format, see the [xyOps Portable Data Format documentation](https://docs.xyops.io/#Docs/xypdf).

## Keyboard Shortcuts

xyOps includes global shortcuts plus shortcuts that only apply on specific pages.  Open **Preferences** and find **Keyboard Shortcuts** to view the current bindings, change any shortcut, remove a binding, or reset everything to the defaults.

Shortcuts only perform an action when it is available on the current page.  For example, <kbd>N</kbd> activates the page's **New** button when that button exists.

### Global Shortcuts

| Keys | Action |
|------|--------|
| <kbd>Left Arrow</kbd> | Go to the previous page of search results. |
| <kbd>Right Arrow</kbd> | Go to the next page of search results. |
| <kbd>N</kbd> | Create a new item. |
| <kbd>Cmd</kbd>+<kbd>S</kbd> or <kbd>Ctrl</kbd>+<kbd>S</kbd> | Save changes. |
| <kbd>Escape</kbd> | Close the current editor when it is safe to do so. |
| <kbd>1</kbd> through <kbd>9</kbd>, or <kbd>0</kbd> | Scroll to the corresponding visible section on the page.  <kbd>0</kbd> selects the tenth section. |
| <kbd>/</kbd>, <kbd>Cmd</kbd>+<kbd>K</kbd>, or <kbd>Ctrl</kbd>+<kbd>K</kbd> | Focus the page's primary search or filter field. |

### Event and Workflow Shortcuts

These shortcuts are available while viewing an Event or Workflow:

| Keys | Action |
|------|--------|
| <kbd>E</kbd> | Edit the current Event or Workflow. |
| <kbd>R</kbd> | Run the current Event or Workflow. |
| <kbd>T</kbd> | Test the current Event or Workflow. |

The Workflow editor has additional shortcuts:

| Keys | Action |
|------|--------|
| <kbd>Escape</kbd> | Cancel the current solder operation. |
| <kbd>Cmd</kbd>+<kbd>A</kbd> or <kbd>Ctrl</kbd>+<kbd>A</kbd> | Select all nodes. |
| <kbd>Cmd</kbd>+<kbd>D</kbd> or <kbd>Ctrl</kbd>+<kbd>D</kbd> | Deselect all nodes. |
| <kbd>Backspace</kbd> or <kbd>Delete</kbd> | Remove the selected nodes. |
| <kbd>Cmd</kbd>+<kbd>Z</kbd> or <kbd>Ctrl</kbd>+<kbd>Z</kbd> | Undo. |
| <kbd>Cmd</kbd>+<kbd>Y</kbd> or <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Redo. |
| <kbd>=</kbd> | Zoom in. |
| <kbd>-</kbd> | Zoom out. |
| <kbd>E</kbd> | Edit the selected node. |
| <kbd>T</kbd> | Test the selected node. |
| <kbd>Arrow Keys</kbd> | Nudge the selection by one 20-pixel grid step. |
| <kbd>N</kbd> | Add a new node. |
| <kbd>V</kbd> | Select the Draw tool. |
| <kbd>H</kbd> | Select the Move tool. |
| Hold <kbd>Space</kbd> | Temporarily switch from the Draw tool to the Move tool.  Releasing the key returns to the Draw tool. |

The **Detach Selection** and **Duplicate Selection** commands can also be assigned shortcuts in **Preferences**, but they have no default bindings.

### Job Shortcuts

| Keys | Action |
|------|--------|
| <kbd>R</kbd> | Run the job again. |
| <kbd>E</kbd> | Edit the job's Event. |
| <kbd>A</kbd> | Add the job to a Ticket. |
| <kbd>C</kbd> | Create a new Ticket for the job. |
| <kbd>V</kbd> | View the Job JSON. |
| <kbd>D</kbd> | Download the Job JSON. |
| <kbd>Backspace</kbd> or <kbd>Delete</kbd> | Delete the job. |
| <kbd>Left Arrow</kbd> or <kbd>Right Arrow</kbd> | Move between slides when viewing job media. |

### Server and Group Shortcuts

| Page | Keys | Action |
|------|------|--------|
| Server view | <kbd>E</kbd> | Edit the server. |
| Server view | <kbd>H</kbd> | Open Historical View. |
| Server view | <kbd>Cmd</kbd>+<kbd>S</kbd> or <kbd>Ctrl</kbd>+<kbd>S</kbd> | Take a snapshot. |
| Server view | <kbd>W</kbd> | Add a server watch. |
| Server list | <kbd>A</kbd> | Add a new server. |
| Group view | <kbd>E</kbd> | Edit the group. |
| Group view | <kbd>H</kbd> | Open Historical View. |
| Group view | <kbd>Cmd</kbd>+<kbd>S</kbd> or <kbd>Ctrl</kbd>+<kbd>S</kbd> | Take a snapshot. |
| Group view | <kbd>W</kbd> | Add a group watch. |
| Group view | <kbd>A</kbd> | Add a server to the group. |
| Server or Group Historical View | <kbd>Left Arrow</kbd> or <kbd>Right Arrow</kbd> | Move to the previous or next time slice. |
