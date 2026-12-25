# Deploying Intelligent Contracts on GenLayer Studionet: A Field Guide

This guide documents what actually happened while deploying two Intelligent
Contracts to GenLayer Studionet on 25 December 2025 —
[MilestoneJudge](https://github.com/temunantilabs/milestone-judge-genlayer)
(`0x501785CaCaF2BDAA4356237027a61f6aa81523d9`) and
[ClaimCheckID](https://github.com/temunantilabs/claim-check-id-genlayer)
(`0xE1a7d2a7668bC017EBcf29ac10f6F14eD9999ae0`) — including the failure that
cost the first deployment attempt. Everything below is drawn from those two
deployments, not from speculation.

## 1. The runner header is not optional, and `:test` will fail

Every Python Intelligent Contract starts with a dependency header naming the
runner it executes on:

```python
# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }
from genlayer import *
```

Our first MilestoneJudge deployment used the header `py-genlayer:test`,
which appears in examples and templates. **Studionet rejected it at
execution time.** The deployment transaction was submitted, but execution
failed; no contract was created. The fix was to pin the exact runner build
shown above. With the pinned header, the identical contract deployed
successfully, consensus ACCEPTED.

Practical rules:

- Pin the full runner identifier, never a floating tag like `:test`, in
  anything you deploy to a shared network.
- Treat a failed execution as a header problem first. If your code compiles
  locally and the transaction lands but execution fails, check the
  `Depends` line before debugging contract logic.
- Keep the pinned value in version control with the contract, so a reviewer
  can reproduce the deployment byte-for-byte.

## 2. Studionet deployment is gasless; zero balance is fine

Both contracts were deployed with genlayer CLI 0.40.5 against Studionet
(chain ID 61999). The deployer account held **0 GEN**, and that did not
block deployment: Studionet is gasless for this flow, and no faucet step
was needed. If you are used to EVM testnets, unlearn the
"fund the deployer first" reflex here — but do not generalize this to other
GenLayer networks, where balances and fees apply.

Deployment checklist that worked:

1. Write the contract with the pinned runner header.
2. Run deterministic unit tests locally for every pure function (in our
   case, verdict normalization — 9 cases for MilestoneJudge, 10 for
   ClaimCheckID) and `py_compile` the contract file.
3. Deploy with the genlayer CLI to Studionet.
4. Record the contract address and deployment transaction hash immediately;
   you will need both for verification and for any Portal submission.

## 3. Verify by reading state back, not by trusting the deploy receipt

A successful deployment transaction is necessary but not sufficient. After
each deployment we called the contract's `get_state()` view method and
confirmed the returned state matched a fresh deployment: empty criteria /
claim fields, `locked: false`, `judged` / `checked: false`, and the
submitter set to the deployer account. This read-back catches a class of
problems a receipt cannot: wrong contract deployed, constructor state not
initialized as expected, or an address copied from a failed attempt.

Design your contracts so this check is easy: expose one view method that
returns the full state as a dictionary. It costs almost nothing and makes
both your own verification and a reviewer's verification trivial.

## 4. Portal evidence requirements (Builder submissions)

Submitting these contracts to the GenLayer Portal as Builder contributions
taught us the evidence shape stewards expect:

- **GitHub repository evidence.** The repo must be public and owned by the
  GitHub account linked to your Portal profile via OAuth; the Portal
  verifies ownership through that link. Our first repository was created
  under a different GitHub account than the one linked to the Portal
  profile, and we had to recreate it under the linked account before
  submitting. Check which GitHub account your Portal profile is linked to
  *before* creating the repo.
- **GenLayer Explorer contract evidence.** The submission form requires a
  contract evidence URL of the form
  `https://explorer-studio.genlayer.com/address/<contract-address>`. Have
  the deployed address ready; a repository link alone is not accepted for
  the Intelligent Contracts type.
- **Description limit.** The contribution description is capped at 1,000
  characters. Put the contract address and deployment transaction hash in
  the description text as well as in the evidence fields, so the record is
  self-contained even if evidence rendering changes.
- **Points only on acceptance.** Submission puts you in the steward review
  queue (status `PENDING REVIEW`); Builder Points are awarded only if a
  steward accepts. The Portal displays an acceptance rate of about 18.5%,
  so treat every submission as a quality gate, not a formality.

## 5. Minimal repository layout that reviewers can verify

Both of our submissions used the same three-file layout, which maps
directly onto what a steward needs to check:

```
README.md                        # what it does, address, tx, safety rules
contracts/<contract>.py          # pinned runner header, full source
tests/test_<pure_function>.py    # deterministic tests, runnable offline
```

The README should state the deployed address and transaction hash, the
verdict/state model, and the safety invariants (for example: criteria
locked before evidence exists, thin evidence never accepted, one judgment
per deployment, contract holds no funds). Stewards review many submissions;
a README that makes verification a five-minute job is a competitive
advantage.

## Summary

Pin your runner, deploy gasless on Studionet without worrying about the
deployer balance, verify with a state read-back, prepare GitHub and
Explorer evidence under the correct linked account, and keep the repo
layout boring and verifiable. Those five habits turned our second and
third deployments into non-events — which is exactly what deployment
should be.
