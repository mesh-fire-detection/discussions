# Mesh Fire Detection roadmap

These outcomes already have maintainers and tracking issues. Follow each issue for its current owner, component work, and results.

| Outcome | Tracking issue | Owner at publication |
| --- | --- | --- |
| Connect a node while signed in and see it on your account. | [Node onboarding](https://github.com/mesh-fire-detection/discussions/issues/14) | @wm6000 |
| Trace a node’s path through its gateway to the backend so a missing reading can be investigated. | [Connection path](https://github.com/mesh-fire-detection/discussions/issues/15) | @wm6000 |
| Choose a backhaul option to evaluate on a RAK node, with a parts list and power budget. | [Radio module evaluation](https://github.com/mesh-fire-detection/discussions/issues/2) | @mpakunderscore |

The primary maintainers are [@wm6000](https://github.com/wm6000) and [@mpakunderscore](https://github.com/mpakunderscore). Either maintainer can help you find a reviewer.

## How to track an outcome

Open a component issue in the repository responsible for the change. Use this repository for work that spans repositories or needs a public tracker, including issues for the firmware fork. For work spanning disciplines, assign one person to the overall issue, describe what success looks like, and link the component issues. Close the overall issue when its owner can point to the result, such as a passing integration test or a bench observation with the hardware and firmware revisions.

Maintainers add `help wanted` when the scope, prerequisites, and completion criteria are clear. Add `good first issue` when a newcomer can get started with the published instructions. Self-service claims are live in web and discussions. For public volunteer work owned elsewhere, link the component work from a ready issue in discussions. A volunteer comments `/claim` on its own and the bot assigns the available task. The assignment removes it from the queue. The volunteer can comment `/unclaim` to release it. Remove `help wanted` if the task is blocked. GitHub Projects is an optional view. Update the issue when ownership or scope changes.

[Pick a task](https://github.com/search?q=repo%3Amesh-fire-detection%2Fweb+repo%3Amesh-fire-detection%2Fdiscussions+is%3Aissue+is%3Aopen+no%3Aassignee+label%3A%22help+wanted%22&type=issues)
