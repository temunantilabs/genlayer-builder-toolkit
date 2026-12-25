# Bug Report: `py-genlayer:test` Runner Header Rejected at Execution on Studionet

**Date encountered:** 25 December 2025
**Network:** GenLayer Studionet (chain ID 61999)
**Tooling:** genlayer CLI 0.40.5
**Severity:** Medium — deployment appears to submit but fails at execution;
no contract is created, and the failure mode is easy to misdiagnose as a
contract-logic error.

## Summary

An Intelligent Contract whose dependency header names the floating runner
tag `py-genlayer:test` fails execution when deployed to Studionet. The
identical contract with a pinned runner identifier deploys successfully.
If `:test` is not a supported runner on Studionet, the failure should be
reported clearly at submission/validation time rather than as an opaque
execution failure; if it is meant to be supported, it currently is not.

## Environment

- Contract: MilestoneJudge, a Python Intelligent Contract
  (repository: https://github.com/temunantilabs/milestone-judge-genlayer)
- Deployer balance: 0 GEN (Studionet deployment is gasless; balance was
  not a factor, confirmed by the successful redeployment from the same
  account)
- Local checks before deployment: unit tests passed (9 cases),
  `py_compile` clean

## Steps to reproduce

1. Write a minimal Python Intelligent Contract beginning with:

   ```python
   # { "Depends": "py-genlayer:test" }
   from genlayer import *
   ```

2. Deploy it to Studionet with genlayer CLI 0.40.5.
3. Observe the deployment result.

## Expected behavior

Either of:

- The contract deploys successfully, with `:test` resolving to a current
  runner build; or
- Deployment is rejected up front with a clear error stating that
  `py-genlayer:test` is not a valid/supported runner on Studionet and
  naming the pinned identifier format required.

## Actual behavior

The deployment transaction was submitted but **execution failed**; no
contract was created at a usable address. The failure did not, by itself,
identify the runner header as the cause. Diagnosis required ruling out
contract logic, account balance, and network issues first.

## Workaround / fix that resolved it

Change only the header line to the pinned runner build:

```python
# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }
from genlayer import *
```

With no other code changes, redeployment succeeded: consensus ACCEPTED,
contract `0x501785CaCaF2BDAA4356237027a61f6aa81523d9`, deployment
transaction
`0xcf201996b02de52651b1c583f96ab4def3025c6ef09e482bdfa5b748fbe81503`, and
`get_state()` read back the expected fresh state. A second contract
(ClaimCheckID, `0xE1a7d2a7668bC017EBcf29ac10f6F14eD9999ae0`) deployed the
same day with the pinned header also succeeded on the first attempt,
confirming the header was the variable.

## Why this matters

- The `:test` form appears in examples/templates a new builder is likely
  to copy, so this is a first-deployment trap for exactly the users least
  able to diagnose it.
- An execution failure after submission looks like a contract bug; builders
  will debug their logic, redeploy repeatedly, and only find the header by
  elimination — as happened here.
- Floating tags are also a reproducibility hazard even where they work;
  steering builders to pinned identifiers by default is good practice the
  tooling could enforce.

## Suggested improvements

1. Validate the `Depends` runner identifier at deploy time in the CLI and
   fail fast with an actionable message, e.g. "`py-genlayer:test` is not
   available on studionet; pin a runner build such as
   `py-genlayer:<build-id>`."
2. If `:test` is intended to work on Studionet, resolve it server-side and
   record the resolved build in the deployment receipt.
3. Update examples/templates to show the pinned form, with a note that
   floating tags are for local testing only (if that is the intent).

## Evidence

- Failed attempt: first MilestoneJudge deployment, 25 December 2025,
  header `py-genlayer:test`, execution failed, no contract created.
- Successful redeployment, same code, pinned header: contract
  `0x501785CaCaF2BDAA4356237027a61f6aa81523d9`, tx
  `0xcf201996b02de52651b1c583f96ab4def3025c6ef09e482bdfa5b748fbe81503`,
  consensus ACCEPTED, `get_state()` verified.
- Corroborating first-attempt success with pinned header: ClaimCheckID
  `0xE1a7d2a7668bC017EBcf29ac10f6F14eD9999ae0`.
