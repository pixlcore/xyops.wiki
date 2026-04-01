# Recipe: Future User Offboarding with Magic Link and Single Shot

This recipe shows how to let a non-technical manager submit a request today that will run later on a specific date and time, without needing to log into xyOps.

Typical use case:

- A manager fills out a simple web form on Tuesday.
- The form says "Disable user `susy` on Friday at 5:00 PM."
- xyOps accepts the request immediately.
- xyOps then creates a brand new future event using the [Create Event API](https://docs.xyops.io/#Docs/api/create_event).
- That future event uses a [Single Shot trigger](https://docs.xyops.io/#Docs/triggers/single-shot) so it runs exactly once at the requested time.

This is a good fit for xyOps, because it combines several existing features:

- [Magic Link](https://docs.xyops.io/#Docs/triggers/magic-link) for the public, no-login request form.
- [API Keys](https://docs.xyops.io/#Docs/api/api-keys) plus [Secrets](https://docs.xyops.io/#Docs/secrets) so the intake job can safely call the API.
- [Single Shot](https://docs.xyops.io/#Docs/triggers/single-shot) so the real work is scheduled for one specific future time.
- [Delete Event](https://docs.xyops.io/#Docs/actions/delete-event) action, to automatically clean up the schedule after the single-shot job runs.

## Overview

The pattern uses two events:

1. An **intake event** that runs immediately when the manager submits the Magic Link form.
2. A **future execution event** that the intake event creates through the API.

The intake event can be a simple shell script. It just needs to read the user-submitted fields from environment variables, calculate the future Unix timestamp, and call the [Create Event API](https://docs.xyops.io/#Docs/api/create_event).  We'll use Node.js for this example, but you can use any language you want.

The future execution event is another script event with a [Single Shot](https://docs.xyops.io/#Docs/triggers/single-shot) trigger. In a real deployment, this is where you would disable the account in Active Directory, LDAP, Google Workspace, Microsoft 365, or whatever system you manage. In this recipe, it only prints the submitted parameters so the flow is easy to understand and test.

Note that you can write xyOps "shell" scripts in any language you want, as long as it supports a [Shebang](https://en.wikipedia.org/wiki/Shebang_%28Unix%29) (e.g. Bash, Node, Python, PHP, Go, Ruby, Lua, etc.).  We call these "Shebanguages".

## What The Manager Experience Looks Like

![Intake Form](images/intake-form.png)

From the manager's point of view, this is very simple:

1. Open a private Magic Link URL.
2. Fill out a form with fields like username, future date, and future time.
3. Click submit.
4. See a confirmation page showing that the request was accepted and a future job was scheduled.

![Intake Success](images/intake-success.png)

No xyOps login is required to access the form.  It is expected that the Magic Link URL will only be distributed internally in your org.

## What You Will Build

You will create:

- One API key with permission to create events.
- One Secret Vault containing that API key.
- One intake event with:
  - user fields for the manager form
  - a Magic Link trigger
  - a Node.js script that calls `create_event`
- A dynamically created one-time event that runs later with a single-shot trigger

## Step 1: Create A Dedicated API Key

The intake event needs to call the xyOps API, so start by creating a dedicated API key. See [API Keys](https://docs.xyops.io/#Docs/api/api-keys).

Recommended approach:

- Create a new API key just for this recipe.
- Grant it only the privilege it needs: [create_events](https://docs.xyops.io/#Docs/privileges/create_events).

Make sure you save the API Key when you create it, as it is only shown to you once!

## Step 2: Store The API Key In A Secret

Do not paste the API key directly into your shell script. Put it into a Secret Vault and assign that secret to the intake event. See [Secrets](https://docs.xyops.io/#Docs/secrets).

Create a secret with a variable named `XYOPS_API_KEY`, and paste in the API Key from the previous step.

Why use Secrets here:

- Secret values are encrypted at rest.
- xyOps injects them into the job environment automatically.
- The intake script can read `$XYOPS_API_KEY` without hardcoding credentials.

You only need to assign this secret to the **intake event**. The future execution event does not need the API key.

## Step 3: Create an Offboard Event Plugin

We need to create a new custom [Event Plugin](https://docs.xyops.io/#Docs/plugins/event-plugins) for running the actual offboarding process.  The reason is so we can target our new dynamically-generated event at it, and store the code safely in xyOps (i.e. not have to specify the raw code inside the intake event script).

Plugins can be written in any language.  In this case we'll just use bash script as an example, and just print out some basic information, and mark the job as successful.  So set the "Executable" to `/bin/bash`, and paste the following into the "Script" editor:

```sh
echo "Performing user offboarding..."
echo "Username: $target_username"
echo "Manager Name: $manager_name"
echo "Manager Email: $manager_email"
echo "Ticket Ref: $ticket_ref"

echo '{ "xy":1, "code":0, "description":"Offboard completed successfully." }'
```

Now add Plugin parameters that match the variables we need for the offboarding:

- `target_username`: The username of the target user to offboard.
- `future_date_time`: The date/time that the event should occur.
- `manager_name`: The name of the manager making the request.
- `manager_email`: The email address of the manager.
- `ticket_ref`: An optional ticket reference number for the offboarding.

![Plugin Parameters](images/intake-params.png)

We'll populate these dynamically when we create the event at intake time (see below).

After you create and save your plugin, copy the auto-generated [Plugin ID](https://docs.xyops.io/#Docs/data/plugin-id), as we'll need it later on.

## Step 4: Create The Intake Event

Create a normal event in the UI. This is the event the manager will launch through the Magic Link.

Suggested event settings:

- **Title**: `Request Future User Offboard`
- **Category**: Choose a category allowed for this workflow
- **Plugin**: `Shell Script`
	- Note: Do not select the Offboard Plugin we just created -- that is used later.
- **Target**: Pick a desired server or group

### Add User Fields

Now add the fields that the manager will fill out -- these are the same parameters we added to our Plugin above:

- `target_username`: The username of the target user to offboard.
- `future_date_time`: The date/time that the event should occur.
- `manager_name`: The name of the manager making the request.
- `manager_email`: The email address of the manager.
- `ticket_ref`: An optional ticket reference number for the offboarding.

![Event Fields](images/intake-params.png)

These field values are merged into the event parameters when the Magic Link launches the job. The Shell Plugin can read them directly as environment variables.

## Step 5: Add A Magic Link Trigger

Add a [Magic Link trigger](https://docs.xyops.io/#Docs/triggers/magic-link) to the intake event.

![Magic Link Setup](images/intake-magic-link.png)

This gives you two useful URLs:

- a direct API-style URL
- a landing page URL with a form and live job status

For this use case, the landing page URL is the better choice because it gives the manager a clean form and confirmation screen.  Make sure you copy the Landing Page URL to your clipboard, as it is only available once!

You can also add custom Markdown body text to the Magic Link trigger so the landing page explains exactly what the manager is doing. Example:

```md
## Schedule A Future User Disable

Fill out this form to schedule a one-time user disable request.

- The account will be disabled once at the requested date and time.
- Enter your name and email to be notified once the task is complete.
- Use the ticket field if you want to attach a change request or HR reference.
```

## Step 6: Add The Intake Script

Set the intake event to use the built-in [Shell Plugin](https://docs.xyops.io/#Docs/plugins/shell-plugin), and paste in a Node.js script like the following:

```js
#!/usr/bin/env node

// read job JSON data from STDIN
const chunks = [];
for await (const chunk of process.stdin) chunks.push(chunk);
const job = JSON.parse(chunks.join(''));

// construct request to create and schedule the event
const create_event = {
	"title": "Offboard User: " + job.params.target_username,
	"enabled": true,
	"category": "general",
	"plugin": "YOUR_PLUGIN_ID_HERE", // paste in your Offboard Plugin ID here
	"targets": ["main"],
	"algo": "random",
	"params": {
		target_username: job.params.target_username,
		future_date_time: job.params.future_date_time,
		manager_name: job.params.manager_name,
		manager_email: job.params.manager_email,
		ticket_ref: job.params.ticket_ref
	},
	"triggers": [
		{
			"type": "single",
			"enabled": true,
			"epoch": (new Date( job.params.future_date_time )).getTime() / 1000
		}
	],
	"actions": [
		{
			"type": "delete",
			"enabled": true,
			"condition": "success"
		}
	]
};

// send authenticated request to xyops
const url = job.base_url + '/api/app/create_event/v1';
const opts = {
	method: "POST",
	headers: {
		'X-API-Key': process.env.XYOPS_API_KEY,
		'Content-Type': "application/json"
	},
	body: JSON.stringify(create_event)
};

const res = await fetch( url, opts );
if (!res.ok) throw new Error(`HTTP error: ${res.status}`);

// send success message back to xyops
process.stdout.write( JSON.stringify({
	xy: 1,
	code: 0,
	description: "Offboard event scheduled successfully."
}) + "\n" );
```

**Important:** Make sure you replace `YOUR_PLUGIN_ID_HERE` with the Plugin ID of the Offboard Plugin we created above!

### What This Script Does

This script:

1. Reads in the [Job Data](https://docs.xyops.io/#Docs/data/job) object via STDIN and parses the JSON.
3. Converts the requested future date and time into a Unix timestamp.
4. Builds a new event payload for the [Create Event API](https://docs.xyops.io/#Docs/api/create_event).
5. Creates a future event that contains one single-shot trigger:

```json
{
	"type": "single",
	"enabled": true,
	"epoch": 1754631600
}
```

That is the key to the whole pattern. The manager is not directly scheduling a delayed shell command. Instead, the manager is submitting a request that causes xyOps to create a brand new one-time event in the future.

Finally, a [Delete Event Action](https://docs.xyops.io/#Docs/actions/delete-event) is added to the event as well:

```json
{
	"type": "delete",
	"enabled": true,
	"condition": "success"
}
```

This will automatically delete the scheduled event after the job completes successfully (there will still be a audit trail of the job running -- this just deletes the event to cleanup the schedule).

## Suggested Improvements

Once the basic recipe is working, you can extend it in a few useful ways:

- Add a `notes` or `reason` field so the future event records why the disable was requested.
- Add validation logic so the requested time must be in the future.
- Add logic to reject weekends or after-hours times if your process requires that.
- Add an email or web hook action to notify IT when a request is submitted.
- Add tags like `offboarding`, `future`, or `manager_request` to the created event.
- Create the future event in a dedicated category so it is easy to audit and search.

## Important Notes

### Timezone handling

The date/time collected by the user will be parsed in the server's timezone, so make sure your server is set correctly.

If your managers operate in multiple timezones, you have a few options:

- add a visible timezone field
- add separate intake events per region
- keep a locked timezone per business unit or category

### API key scope

Keep the API key narrow. This job does not need broad administrative power. Give it only what it needs to create the specific future events required for this workflow, i.e. the [create_events](https://docs.xyops.io/#Docs/privileges/create_events) privilege.

### Why not just sleep until Friday?

You could technically write a job that sleeps for days and then disables the account, but that is a poor scheduler design. It ties up a running job for no reason and makes retries, visibility, and auditing worse.

Using a real future event with a `single` trigger is much cleaner:

- the request is persisted as a first-class xyOps event
- the scheduled execution time is visible in the UI
- the actual work only runs when needed
- auditing and troubleshooting are much easier
