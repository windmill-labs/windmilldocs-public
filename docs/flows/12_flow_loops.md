---
description: How do I iterate over a list of items using for loops in Windmill flows?
---

# For loops

For loops is a special type of steps that allows you to iterate over a list of items, given by an iterator expression.

<video
    className="border-2 rounded-xl object-cover w-full h-full dark:border-gray-800"
    autoPlay
    loop
    controls
    id="main-video"
    src="/videos/flow-loop.mp4"
/>

<br/>

## Configuration options

Clicking on the `For loop` step on the mini-map, it will open the `For loop` step editor.
The step has the following configuration options:

### Iterator expression

The [JavaScript expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators) that will be evaluated to get the list of items to iterate over. You can also [connect with a previous result](./16_architecture.mdx) that contains several items, it will iterate over all of them.

It can be pre-filled automatically by [Windmill AI](../core_concepts/22_ai_generation/index.mdx) from flow context:

<video
className="border-2 rounded-xl object-cover w-full h-full dark:border-gray-800"
controls
src="/videos/iterator_prefill.mp4"
/>

### Skip failure

If set to `true`, the loop will continue to the next item even if the current item failed.

With Skip failure on, `Limit failed iterations` (`failure_threshold` in [OpenFlow](../openflow/index.mdx)) fails the loop with an error named `FailureThresholdReached` once that many iterations have failed.
The threshold is a number or an expression evaluated when the loop starts, for example `Math.ceil(flow_input.targets.length * 0.1)` for 10% of the items.
A parallel loop cancels the iterations not started yet and lets the running ones finish, so set [Parallelism](#parallelism) to bound how many run past the threshold.

### Run in parallel

If set to `true`, all iterations will be run in parallel.

### Parallelism

When `Run in parallel` is on, `Limit concurrent iterations` sets a maximum number of iterations that can run at the same time; the others start as running ones finish.
The cap can be a number or an expression, and a value below 1 fails the step.

![For loop step](../assets/flows/flow_for_loop.png.webp 'For loop step')

### Squash

If set to `true`, all iterations will be run on the same worker.
In addition, for supported languages ([TypeScript](../getting_started/0_scripts_quickstart/1_typescript_quickstart/index.mdx) and [Python](../getting_started/0_scripts_quickstart/2_python_quickstart/index.mdx)), a single runner per step will be used for the entire loop, eliminating cold starts between iterations.
We use the same logic as for [Dedicated workers](../core_concepts/25_dedicated_workers/index.mdx), but the worker is only "dedicated" to the flow steps for the duration of the loop.

Squashing cannot be used in combination with parallelization.

### Custom iteration labels

A JavaScript expression evaluated per iteration, for example `flow_input.iter.value.name`, that names each iteration in the run viewer so you can find one without opening them all.
Labels are truncated to 100 characters and never fail the loop: a failing expression leaves its iteration unlabelled, and a slow one can also leave the iterations started with it unlabelled.

## Test an iteration

You can get a [test](../core_concepts/23_instant_preview/index.mdx) of the current iteration by clicking on the `Test an iteration` button.

<video
	className="border-2 rounded-lg object-cover w-full h-full dark:border-gray-800"
	controls
	src="/videos/test_iteration.mp4"
	description="Test an iteration"
/>

## Iterate on steps

Steps within the flow can use both the iteration index and value. For example with iterator expression `["Paris", "Lausanne", "Lille"]`, for iteration index "1", "Lausanne" is the value.

![Iter value & index](../assets/flows/iter_value_index.png.webp 'Iter value & index')

When a flow has been run or tested, you can inspect the details (arguments, logs, results) of each iteration directly from the graph. The forloop detail page lists every iteration status, even if you have a thousand one without having to load them all.

<video
className="border-2 rounded-xl object-cover w-full h-full dark:border-gray-800"
controls
src="/videos/inspect_iteration.mp4"
/>
