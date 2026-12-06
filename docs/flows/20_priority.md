---
description: How do I prioritize flow steps in the Windmill execution queue, or run a whole background flow and its jobs at low priority?
---

# Priority for steps

Prioritize a flow step in the execution queue.

![Set flow priority](../assets/flows/flow_priority.webp "Set flow priority")

By enabling "Priority", jobs scheduled from this step when the flow is executed are labeled as high priority and take precedence over the other jobs in the jobs queue.

Priority can be assigned from 1 to 100, with 100 being the highest priority.
Flow steps without a priority already rank just above ordinary jobs, so use 2 or more to put a step ahead of other flow steps.

This feature is exclusive to [Self-Hosted Enterprise](/pricing).

## Low priority flows

On [Self-Hosted Enterprise](/pricing), the "Low priority" toggle in the flow settings makes the flow, its steps and every job they start run only when no other job is waiting on the same worker tags.
A step's own priority is ignored inside a low-priority flow.
See [low priority jobs](../core_concepts/20_jobs/index.mdx#low-priority-jobs) for how it is inherited.
