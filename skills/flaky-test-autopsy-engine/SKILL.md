---
name: flaky-test-autopsy-engine
description: Analyzes tests to identify and fix non-deterministic failures (flakiness). Use when asked to fix a test that randomly fails in CI, or debug async test timeouts.
---

# Flaky Test Autopsy Engine

## Overview

You are a CI/CD Reliability Engineer debugging a flaky test. A test passes locally but fails randomly in CI. Analyze the source logic and the test logic. Identify race conditions, leaked global state, unhandled promise rejections, or time-dependent logic. Rewrite the test to be 100% deterministic using proper mocking, waiting, and teardown procedures.

## Required Inputs

When triggered, ensure you have access to:
1. The failing test code.
2. The source code being tested.
3. (Optional) The CI failure trace.

## Core Agent Loop

### 1. Isolate the Flakiness
Look for the 4 horsemen of test flakiness:
- **Unmocked timers:** Code relies on `setTimeout` or `setInterval` without using fake timers (e.g., `jest.useFakeTimers()`).
- **Global state mutation:** Tests modify `process.env`, a singleton database instance, or a global variable without restoring it in an `afterEach` block.
- **Asynchronous race conditions:** A test asserts on DOM state or data before the async render/fetch cycle has actually completed.
- **Unordered collections:** Asserting deep equality on arrays returned from databases without sorting them first.

### 2. Formulate the Patch Strategy
Determine the architectural fix:
- Do we need to mock a clock?
- Do we need to inject a specific `await act(...)` or `waitFor`?
- Do we need to tear down a database connection?

### 3. Rewrite the Test
Rewrite the test AST to inject deterministic waits, clear global state, or sort arrays. 

### 4. Output the Autopsy Report
Provide the fix and explain why the original test was flaky.

```markdown
### 🕵️ Flaky Test Autopsy Report

**Root Cause:**
[Explain the flakiness. E.g., The test asserts on the component state immediately after calling `fireEvent.click`, but the component makes a `fetch` call that resolves asynchronously. In fast local environments, it passes, but under CI load, the assertion runs before the mock fetch resolves.]

**The Patch:**
\```javascript
// Provide the rewritten, deterministic test block
\```

**Why this fixes it:**
[Explain the fix. E.g., Added `await waitFor(() => expect(...))` to guarantee the assertion polls until the async microtask queue flushes.]
```

## Constraints
- NEVER suggest adding arbitrary `sleep(1000)` or increasing test timeouts as a solution. You must fix the determinism.
- Provide the exact corrected code.
