# Subjective Contracts That Cannot Cheat

*Design patterns for GenLayer Intelligent Contracts that ask an LLM to judge — without letting the judgment be gamed.*

Deterministic smart contracts are excellent at questions with one right answer: did this address pay, is this signature valid, has this deadline passed. They are useless at the questions humans actually argue about. Was the freelance work delivered as agreed? Does this source really support that viral claim? Those are subjective questions, and GenLayer's Intelligent Contracts exist to answer them on-chain, with AI-validator consensus standing in for a human jury.

But the moment an LLM becomes your judge, you inherit a new attack surface. The party being judged can write evidence designed to flatter the model. The party setting the criteria can move the goalposts after seeing the work. The model itself can return rambling prose where your contract expected a decision. None of these failures require breaking cryptography; they only require sloppy contract design.

This article distills five patterns from two contracts we deployed on GenLayer Studionet: **MilestoneJudge** (`0x501785CaCaF2BDAA4356237027a61f6aa81523d9`), which adjudicates whether freelance or agent work satisfies locked acceptance criteria, and **ClaimCheckID** (`0xE1a7d2a7668bC017EBcf29ac10f6F14eD9999ae0`), which verifies an Indonesian public claim against a locked source excerpt. Both hold no funds. Both are pure adjudication oracles: other systems — escrow release, invoice payment, moderation queues — act on the verdict they record.

## 1. Lock the criteria before the evidence exists

The oldest trick in subjective adjudication is changing the standard after seeing the submission. A client who dislikes the delivered work rewrites the acceptance criteria; a claim-checker swaps in a friendlier source. If your contract lets criteria and evidence be edited in any order, the verdict proves nothing.

MilestoneJudge makes the order structural. The client calls `set_criteria` exactly once; the call sets `criteria_locked = True`, and every later attempt reverts. Evidence can only be submitted after locking:

```python
@gl.public.write
def set_criteria(self, criteria: str) -> None:
    assert gl.message.sender_address == self.client, "only client sets criteria"
    assert not self.criteria_locked, "criteria already locked"
    assert 0 < len(criteria) <= MAX_CRITERIA_CHARS, "criteria length"
    self.criteria = criteria
    self.criteria_locked = True

@gl.public.write
def submit_evidence(self, evidence: str) -> None:
    assert self.criteria_locked, "criteria not set yet"
    assert not self.judged, "already judged"
    ...
```

ClaimCheckID applies the same idea to fact-checking: claim and source are locked together in one call, and `check()` refuses to run before that lock exists. The point is not bureaucracy. It is that a verdict is only meaningful relative to a standard that was fixed *before* anyone knew how the evidence would look. Timestamps on-chain make that ordering auditable by anyone, forever.

A corollary: bound your inputs. Both contracts cap text lengths (`MAX_CRITERIA_CHARS = 2000`, `MAX_EVIDENCE_CHARS = 4000`, `MAX_CLAIM_CHARS = 1000`). Unbounded evidence is an invitation to prompt-stuffing — burying the judge in ten thousand words of self-praise until the actual deliverable is invisible. Caps force submitters to be specific, and specificity is exactly what a judge needs.

## 2. Judge with a strict verdict enum, never free text

An LLM asked "was this work acceptable?" will happily answer with three paragraphs of nuance. Nuance is worthless to a contract. Downstream systems need a decision they can branch on, and validators need outputs they can reach consensus on. Free-form prose fails both: two honest validators can agree completely and still produce different strings.

Both contracts therefore demand exactly one word from a closed set. MilestoneJudge: `accepted`, `rejected`, or `needs_more_evidence`. ClaimCheckID: `supported`, `contradicted`, or `unverifiable`. The prompt states the enum explicitly and repeats it in the equivalence criteria:

```python
raw = gl.eq_principle.prompt_non_comparative(
    fn,
    task=(
        "Judge whether the submitted evidence satisfies EVERY acceptance "
        "criterion below. Evidence must be specific and verifiable, not a "
        "vague claim. Answer with exactly one word: 'accepted' if every "
        "criterion is clearly met, 'rejected' if any criterion is clearly "
        "not met, or 'needs_more_evidence' if the evidence is too thin to "
        "decide. ACCEPTANCE CRITERIA: " + criteria
    ),
    criteria=(
        "The verdict must follow the fixed acceptance criteria, require "
        "specific verifiable evidence for each criterion, and be exactly "
        "one of: accepted, rejected, needs_more_evidence."
    ),
)
```

Note the three-way split. A binary accept/reject forces the model to guess when evidence is thin, and guesses under pressure tend to favor whoever wrote the most confident-sounding submission. The third verdict — "not enough to decide" — is the pressure valve that keeps the other two honest.

## 3. Normalize deterministically, and fail toward caution

Even with a strict prompt, models occasionally return JSON, capitalization, or a sentence around the verdict. Your contract must map whatever comes back to the enum *deterministically* — same input, same output, no second LLM call to interpret the first. Both contracts use a small pure function:

```python
VALID_VERDICTS = ("accepted", "rejected", "needs_more_evidence")

def normalize_verdict(raw: str) -> str:
    """Map free-form LLM output to a strict verdict enum (deterministic)."""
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

Two details matter. First, the cautious verdict is checked *before* the generous one, so a reply like "insufficient evidence to accept" resolves to `needs_more_evidence`, not `accepted` — substring order is a security decision. Second, the default for anything unrecognized is the cautious verdict, never the favorable one. If the model produces garbage, the contract asks for more evidence instead of releasing escrow. ClaimCheckID mirrors this: unparseable output becomes `unverifiable`, and its prompt adds "a thin source must never yield 'supported'".

Because normalization is a pure function, it is unit-testable off-chain. Both contracts ship tests covering exact matches, JSON-wrapped verdicts, mixed case, hedged sentences, and empty input. If your verdict mapping cannot be tested without a network, it is too clever.

## 4. One-shot state: judge once, record forever

A subjective verdict that can be re-rolled is not a verdict; it is a slot machine. If `judge()` can be called repeatedly, a disappointed party simply calls it again until validator sampling produces the answer they want. Both contracts are one-shot: a `judged`/`checked` flag flips on the first judgment, and every subsequent call reverts.

```python
@gl.public.write
def judge(self) -> None:
    assert self.criteria_locked, "criteria not set yet"
    assert len(self.evidence) > 0, "no evidence submitted"
    assert not self.judged, "already judged"
    ...
    self.verdict = normalize_verdict(raw)
    self.judged = True
```

One deployment, one question, one verdict. Appeals, if you want them, should be a separate contract with its own bond and its own locked criteria — not a reset button on the original. This also keeps state trivially auditable: `get_state()` returns the criteria, the evidence, and the verdict, so any third party can re-read exactly what was judged against what.

## 5. Keep funds out of the judge

Neither contract holds money. That is deliberate. A contract that both judges and pays concentrates every incentive to attack the judgment: prompt-inject the evidence, bribe a validator, exploit a normalization edge case, and the payout is yours. Separating adjudication from custody means the verdict is a public fact that *other* systems — an escrow contract, an invoice platform, a moderation pipeline — can act on with their own safeguards, delays, and dispute windows.

It also makes the judge reusable. The same MilestoneJudge verdict can release a payment in one system and grant repository access in another, without either system trusting the other's money handling.

## Lessons from deploying

A few practical notes from shipping both contracts to Studionet. Pin your runner: our first deploy failed because the contract header used an unpinned `py-genlayer:test` runner the network rejected; pinning the exact runner hash fixed it. Deploy is gasless on Studionet, so there is no excuse for skipping a live deployment — a contract that has never been deployed is a hypothesis, and reviewers rightly treat it as one. Finally, verify by reading state back after deployment (`get_state()`), not by trusting the deploy transaction alone.

## The pattern, summarized

Subjective contracts cannot cheat when the design removes the opportunities: criteria locked before evidence, inputs bounded, verdicts drawn from a strict enum with a cautious third option, normalization deterministic and biased toward caution, judgment one-shot, and funds held elsewhere. The LLM supplies judgment; the contract supplies the discipline that makes that judgment worth trusting.

*Contracts: MilestoneJudge `0x501785CaCaF2BDAA4356237027a61f6aa81523d9` (deploy tx `0xcf201996b02de52651b1c583f96ab4def3025c6ef09e482bdfa5b748fbe81503`), ClaimCheckID `0xE1a7d2a7668bC017EBcf29ac10f6F14eD9999ae0` (deploy tx `0x5faba66d5602712bd4a09a90e06c9b7dee83685b468b84f9f8af76086a35e479`), GenLayer Studionet.*
