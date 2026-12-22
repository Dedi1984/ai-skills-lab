---
name: verify-ui-change
description: Verify a changed web UI flow in a browser. Use when a form, setting, filter, or other user-visible change needs evidence that the intended action works, persists when expected, and handles a meaningful failure case.
---

# Verify a UI change

Start from the specific acceptance condition and a local or user-authorized test environment. Reuse the project's browser test tools and approved fixtures. If the relevant browser or environment is unavailable, report which checks are blocked and what can be verified from existing artifacts.

## Decide what proves the change

Write a short checkpoint for each of these boundaries when it applies: the state before the action, the visible outcome, and the state from a fresh view. Choose a discriminator for the new behavior. A success toast proves that a message appeared. A reload, reopen, or second authorized read can prove that the data survived. If the feature is supposed to be temporary or confined to a session, check its intended lifetime instead.

Use synthetic data with an identifiable value. Record the starting state and the test scope. Keep irreversible actions, customer data, production writes, and outbound messages out of the test unless explicitly authorized by the user for the environment and action. A click on a button that writes data is a state change even if it looks like a preview.

## Run and record the flow

1. Observe the starting page, test record, and previous value. Start from the same entry point a user would use.
2. Perform the intended action once. Capture the visible state and the evidence that distinguishes the changed value from the previous one. For a form, verify the next UI state or message that the product actually promises.
3. Reopen or reload when persistence is part of the requirement. If an effect has a second surface, check it in the same authorized test environment. A unit test passing or a screenshot of the filled form covers a different condition.
4. Choose one failure or alternate branch that can reveal a real regression. For example, submit a missing required field and check that the old saved value remains. If the intended action is read-only, use an empty result, reset, or back navigation when relevant.
5. Leave test state as intended. Restore a test fixture only when authorized and useful. If a remote action times out, observe state before retrying so a duplicate write is avoided.

## Return an evidence note

Return the environment, test data label, and a compact list of outcomes. For each outcome give the action, expected condition, observed condition, and the relevant screenshot, test result, or inspected UI state if available. Mark any step whose evidence is missing as **blocked** or **unverified**. Report a partial outcome when a visible success signal exists but persistence or the failure branch still lacks evidence.

### Example: a persisted preference

For a change to a test user's default list view, set the view from List to Grid. Verify that the list renders as a grid, then reload and verify both the setting and the rendered layout. Open the picker, choose List, cancel, and confirm that Grid is still selected. This distinguishes immediate display, persisted state, and an uncommitted edit.
