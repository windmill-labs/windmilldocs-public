---
description: How do I stop a Windmill flow early based on a predicate expression, and mark the run as skipped to hide it from the Runs page?
---

# Early stop / Break

If defined, at the end or before a step, the predicate expression will be evaluated to decide if the flow should stop early.

## Early stop for step

For each step of the flow, an early stop can be defined. The result of the step will be compared to a previously defined predicate expression, and if the condition is met, the flow will stop after that step.

<video
    className="border-2 rounded-xl object-cover w-full h-full dark:border-gray-800"
    controls
    src="/videos/early_stop.mp4"
/>

<br/>

- Pick the step you want to stop after.

- Open its `Run settings` tab and, under `Flow control`, toggle on `Stop flow if`. Inside a loop or a branch, the same toggle is named after what it does there, for example `Break loop if` or `Skip rest of iteration if`.

- Write the condition you want to stop on, based on the step's results. In the expression, you can use `result` to access the current step's result and `flow_input` for the flow's input. You can also reference previous steps' results using `results` (e.g. `results.a`, `results.b`), which gives access to the full result map of all completed steps.

- Pick the `Flow status` the run ends with when the condition stops it: `Success` returns this step's result, `Skipped` marks the run as skipped, and `Error` fails the flow with an optional custom error message.

![Early stop with the Skipped status on a trigger step](./early_stop_skipped_status.webp 'Early stop with the Skipped status on a trigger step')

Skipped runs are hidden from the [Runs page](../core_concepts/5_monitor_past_and_future_runs/index.mdx#filters) by default, which keeps [scheduled polls that find nothing](./10_flow_trigger.mdx#skip-runs-that-find-nothing) off it.

If stop early is run within a forloop, it will just break the for-loop and have it stop at that iteration instead of stopping the whole flow.

## Early stop for flow

To stop early the flow based on the flow inputs, you can set an "Early stop" from the flow settings. If the inputs meet the predefined condition, the flow will not run and the run is marked as skipped.

<video
    className="border-2 rounded-xl object-cover w-full h-full dark:border-gray-800"
    controls
    src="/videos/early_stop_flow.mp4"
/>