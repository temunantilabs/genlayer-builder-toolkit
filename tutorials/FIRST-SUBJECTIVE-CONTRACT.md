# Tutorial: Your First Subjective Intelligent Contract

In this tutorial you will build, test, and deploy a minimal subjective
Intelligent Contract on GenLayer Studionet: a contract where AI validators
judge a question that has no purely mechanical answer, and the result is
recorded as a strict on-chain verdict. The pattern is the one used by the
deployed [MilestoneJudge](https://github.com/temunantilabs/milestone-judge-genlayer)
and [ClaimCheckID](https://github.com/temunantilabs/claim-check-id-genlayer)
contracts, reduced to its essentials.

**You will need:** Python 3, the genlayer CLI (we used 0.40.5), and about
30 minutes. Studionet deployment is gasless, so you do not need a funded
account.

## Step 1: Decide the verdict enum before writing code

Subjective contracts fail when the model's free-form answer leaks into
state. Decide the exact set of outcomes first. For an acceptance judge:

```
accepted | rejected | needs_more_evidence
```

Three outcomes, not two: the third is the safe default for thin or
ambiguous input. A binary enum forces the model to guess; a cautious third
value lets it say "not enough to decide," and your normalization code will
default to it whenever anything is unclear.

✅ **Checkpoint:** you can state your verdicts in one line, and one of them
is the cautious default.

## Step 2: Write the normalization function (pure, testable)

This function maps whatever the model returns to your enum. It is
deterministic, has no GenLayer dependencies, and is where most of your
safety lives:

```python
import json

VALID_VERDICTS = ("accepted", "rejected", "needs_more_evidence")

def normalize_verdict(raw: str) -> str:
    text = (raw or "").strip().lower()
    try:
        parsed = json.loads(text)
        if isinstance(parsed, dict):
            text = str(parsed.get("verdict", "")).strip().lower()
    except Exception:
        pass
    for verdict in VALID_VERDICTS:
        if text == verdict:
            return verdict
    if "needs_more" in text or "more evidence" in text or "insufficient" in text:
        return "needs_more_evidence"
    if "accept" in text:
        return "accepted"
    if "reject" in text:
        return "rejected"
    return "needs_more_evidence"
```

Note the ordering: cautious phrases are checked *before* generous ones, so
"insufficient evidence to accept" normalizes to `needs_more_evidence`, not
`accepted`. Substring order is a security decision.

✅ **Checkpoint:** `normalize_verdict("insufficient evidence to accept")`
returns `"needs_more_evidence"`, and `normalize_verdict("garbage")` also
returns `"needs_more_evidence"`.

## Step 3: Write the contract

```python
# { "Depends": "py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6" }
from genlayer import *
import json

# ... normalize_verdict from Step 2 ...

class MiniJudge(gl.Contract):
    criteria: str
    evidence: str
    verdict: str
    judged: bool

    def __init__(self):
        self.criteria = ""
        self.evidence = ""
        self.verdict = ""
        self.judged = False

    @gl.public.write
    def set_criteria(self, criteria: str) -> None:
        assert not self.criteria, "criteria already locked"
        assert 0 < len(criteria) <= 2000, "criteria length"
        self.criteria = criteria

    @gl.public.write
    def submit_evidence(self, evidence: str) -> None:
        assert self.criteria, "criteria not set yet"
        assert not self.judged, "already judged"
        assert 0 < len(evidence) <= 4000, "evidence length"
        self.evidence = evidence

    @gl.public.write
    def judge(self) -> None:
        assert self.criteria and self.evidence, "not ready"
        assert not self.judged, "already judged"
        criteria, evidence = self.criteria, self.evidence
        raw = gl.eq_principle.prompt_non_comparative(
            lambda: evidence,
            task=(
                "Judge whether the evidence satisfies EVERY criterion. "
                "Answer with exactly one word: 'accepted', 'rejected', or "
                "'needs_more_evidence'. CRITERIA: " + criteria
            ),
            criteria=(
                "Verdict must follow the fixed criteria, require specific "
                "verifiable evidence, and be exactly one of: accepted, "
                "rejected, needs_more_evidence."
            ),
        )
        self.verdict = normalize_verdict(raw)
        self.judged = True

    @gl.public.view
    def get_state(self) -> dict:
        return {"criteria": self.criteria, "evidence": self.evidence,
                "verdict": self.verdict, "judged": self.judged}
```

Three design rules are baked in: criteria are locked before evidence
exists (no moving the goalposts), judging is one-shot (no re-rolling until
the model says yes), and the raw model output never touches state — only
the normalized enum does.

⚠️ **The header matters.** The first line pins the runner build. Using
`py-genlayer:test` instead caused our first real deployment to fail at
execution on Studionet. Pin the full identifier.

✅ **Checkpoint:** the file passes `python -m py_compile mini_judge.py`.

## Step 4: Test the pure logic offline

```python
from mini_judge import normalize_verdict

assert normalize_verdict("accepted") == "accepted"
assert normalize_verdict('{"verdict": "rejected"}') == "rejected"
assert normalize_verdict("insufficient evidence to accept") == "needs_more_evidence"
assert normalize_verdict("") == "needs_more_evidence"
print("all tests passed")
```

(If importing the contract file pulls in the `genlayer` module in your
environment, copy `normalize_verdict` into the test file or a small shared
module — the function has no chain dependencies by design.)

✅ **Checkpoint:** all assertions pass.

## Step 5: Deploy to Studionet

Deploy with the genlayer CLI targeting Studionet (chain ID 61999).
Deployment is gasless and a zero-GEN deployer account is fine. Record the
contract address and deployment transaction hash from the output.

✅ **Checkpoint:** you have an address and a transaction hash, and consensus
reported ACCEPTED.

## Step 6: Verify by reading state back

Call `get_state()` on the deployed contract. A fresh deployment returns
empty criteria and evidence, empty verdict, and `judged: false`. If the
read-back does not match, you are looking at the wrong contract or a failed
deployment — fix that before building on top.

✅ **Checkpoint:** `get_state()` returns the fresh state.

## Step 7: Run one full judgment

1. `set_criteria("The deliverable is a 500-word summary with three cited sources.")`
2. `submit_evidence(...)` with specific, verifiable evidence text.
3. `judge()`, then read `get_state()` again: `judged` is `true` and
   `verdict` is one of your three enum values.

Try a second run with deliberately thin evidence ("done, trust me") on a
fresh deployment and confirm you get `needs_more_evidence`. That negative
test is the one that proves your safety default works.

✅ **Checkpoint:** one accepted-or-rejected verdict from real evidence, and
`needs_more_evidence` from thin evidence.

## Where to go next

- Add access control: only the client sets criteria, only the worker
  submits evidence (MilestoneJudge does this with `gl.message.sender_address`).
- Fetch evidence from URLs inside the contract instead of accepting pasted
  text, so the judged material is the live source.
- Keep custody out of the judge: let an escrow or invoice system read the
  verdict and move funds. A judge that holds no funds has a much smaller
  attack surface.

You now have the complete loop — enum, normalization, lock, judge, verify —
that production subjective contracts are built from.
