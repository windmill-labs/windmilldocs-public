---
slug: rerun-failed-iterations
version: v1.884.0
title: Rerun only the failed iterations of a parallel loop
tags: ['Flow editor']
description: Restarting a flow at a parallel for-loop or branch-all can rerun only the iterations (branches) that failed, keeping the results of the ones that succeeded. Select the loop, or any step inside it, then pick "Failed only" or "All" in the restart menu.
features:
  [
    'Each failed iteration reruns in its original position, on the item it originally ran on.',
    'Turn on "From the failed step" to resume each failed iteration at the step where it failed instead of its first step.',
    'On Enterprise Edition, the same rerun is available from the run page, and from the API and the CLI with the `failed_only` and `from_failed_step` restart parameters (`wmill job restart <job_id> --step <step_id> --failed-only --from-failed-step`).',
  ]
docs: /docs/flows/test_flows#restart-from-step-iteration-or-branch
---
