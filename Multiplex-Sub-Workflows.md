# How to Multiplex a Sub-Workflow

> [!IMPORTANT]
> This feature requires xyOps v1.0.78 or newer.

The [Multiplex Controller](https://docs.xyops.io/#Docs/workflows/multiplex-controller) allows you to run a specific event or ad-hoc job across a selection of servers.  The controller ensures that each server in the set runs the job exactly once.  But what if you want to multiplex an entire workflow?  Meaning, you want to run an entire workflow on each server in set.  This wiki describes how to set this up.

To use the feature, all you really need to do is create a "nested" workflow.  That is, a workflow nested inside another workflow.  Then, you simply add a multiplex controller in the outer workflow, and target the inner one by selecting it's event.  The multiplex server selection "passes down" into the sub-workflow, and overrides all event/job nodes within each copy.

For example, say you have an inner workflow that runs a series of jobs (these targets will get overridden, so set them however you like):

![Inner Workflow](https://pixlcore.com/software/xywiki/multiplex-inner.png)

Save this as its own workflow (we'll call it "Inner Workflow" in our examples), and start a new one.  This will be the outer workflow:

![Outer Workflow](https://pixlcore.com/software/xywiki/multiplex-outer.png)

Now, we need to change something, because by default, workflows have no "targets" (only their event/job nodes do).  You can see this here:

![No Targets](https://pixlcore.com/software/xywiki/multiplex-no-targets.png)

So what we need to do is edit the node, and set the targets (i.e. server groups or individual servers) we want for the multiplex to use:

![Override Targets](https://pixlcore.com/software/xywiki/multiplex-edit-event.png)

Now that you've overridden the defaults for the inner workflow, the targets should show on the node:

![Targets Displayed](https://pixlcore.com/software/xywiki/multiplex-targets.png)

Now when you run the outer workflow, it should spawn multiple copies of the *inner* workflow, each one retargeted to a specific server.

Here is an example run showing the outer workflow job list:

![Completed Job List](https://pixlcore.com/software/xywiki/multiplex-completed-jobs.png)

In this case we have 3 servers in our Main Group, so 3 copies of the inner workflow ran.  And if we jump into one of them to see the details, we will see:

![Completed Inner Nodes](https://pixlcore.com/software/xywiki/multiplex-completed-inner.png)

Here you can see that the inner nodes had their targets overwritten to one of our 3 servers!

And if we jump into another inner job, we can see the same thing:

![Completed Inner Nodes 2](https://pixlcore.com/software/xywiki/multiplex-completed-inner-2.png)

Each copy of the inner workflow that ran will have all of of its nodes "retargeted" to eacn individual server in the multiplexed set.

> [!TIP]
> When a workflow launches a sub-workflow, it uses the "Manual Trigger" for the entrypoint.  So make sure your inner workflow has one, and it connects to the desired starting node.
