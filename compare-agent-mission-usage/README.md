# Find the step where an agent workflow used more tokens

An integrator investigating a change in usage needs to identify the step responsible before asking what it cost. This local walkthrough compares two synthetic runs of a one-step classification mission. Both runs use the same measurement version.

1. Install the community node `n8n-nodes-neomundi` (0.2.1) on self-hosted n8n.
2. Choose **Import from File**, select **workflow.json**, and execute the workflow manually.
3. Open **Compare**. In the comparison, find the change for step **classify**, field **tokenCount**, with values **[151, 152]**.

Try editing **Fixture 2** to use 151 and execute again. The token-count change should disappear. This demonstrates comparison of input records. Live traffic, a provider account and a NeoMundi API key are unnecessary.

The workflow is distributed under the included MIT license. [Original workflow](https://github.com/neomundi-io/n8n-nodes-neomundi/blob/0ebfc594df82ad66eaeea7321ce44e9da46c95c8/examples/02_mission_passes.json).
