Welcome to the xyOps wiki!

### Contents

- [Roadmap](Roadmap): See all the upcoming features in future releases!
- [Hidden Features](Hidden-Features): Discover shortcuts and quality-of-life features that are easy to miss.

### Extra Recipes

Here are some extra recipes that didn't fit into our [main recipe book](https://docs.xyops.io/recipes):

- [Remote File Processor](Remote-File-Processor): How to use xyOps to setup an automatic remote file processor.
- [S3 File Processor](S3-File-Processor): How to quietly poll an S3 bucket and automatically pick up and process files using the S3 Transfer Plugin.
- [Managing Background Services](Managing-Background-Services): How to start, stop, monitor, and recover long-running services on your servers.
- [Customize UID Per Event](Customize-UID-Per-Event): How administrators can run different events under different user and group accounts with one Event Plugin.
- [Intake Form Future Schedule](Intake-Form-Future-Schedule): How to let a non-technical manager submit a request today that will run later on a specific date and time.
- [Retarget Events](Retarget-Events): How to dynamically retarget events at different groups / servers at run time.
- [Multiplex Sub-Workflows](Multiplex-Sub-Workflows): How to run an entire sub-workflow once per server using the Multiplex Controller.
- [Processing Large Batches](Processing-Large-Batches): How to efficiently process large datasets using two-stage workflows, Split Controllers, concurrency limits, and queues.
- [Update Event Action Plugin](Update-Event-Action-Plugin): How to dynamically update events using a custom action plugin.
- [Trigger Category Max](Trigger-Category-Max): How to use a Trigger Plugin to enforce a total-concurrent-jobs-per-category limit.
- [Custom Calendar Triggers](Custom-Calendar-Triggers): How to use a Trigger Plugin to run events only on business days or outside calendar blackout dates.
- [Logo Bumper Video](Logo-Bumper-Video): How to build a xyOps workflow that turns a flat logo image into a short animated video bumper.
- [SFTP Customer Example](SFTP-Customer-Example): How to build a SFTP customer intake form, and a workflow to process SFTP files from each customer.
- [Global Daily Blackout](Global-Daily-Blackout): How to prevent jobs from launching during a scheduled daily maintenance window.
- [Update Live Workflows](Update-Live-Workflow): How to dynamically change active running workflows from jobs inside the workflow.

### Guides

- [AWS Setup Guide](AWS-Setup-Guide) walks through setting up a xyOps cluster in the AWS Management Console, from creating the network to running a job and testing failover.
- [Workflow Bubbling Migration Guide](Workflow-Bubbling-Migration-Guide): Learn about the workflow bubbling modes and options introduced in xyOps v1.1.8, how existing workflows are preserved, and how to opt in to the new behavior.

### Misc

- [Job Rate Limits](Rate-Limits): Learn how fixed-window rate limits interact with concurrency, queues, workflows, shared capacity keys, and conductor recovery.
- [Accessibility Options](Accessibility): Describes all the accessibility features in xyOps.
- [Low Bandwidth Networks](Low-Bandwidth-Networks): How to configure xyOps and xySat for slow public internet links.
