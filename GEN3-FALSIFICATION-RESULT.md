# Gen-3 falsification — result: cannot run, and that's the finding

Hypothesis to test: composable multi-agent exploits exist in our own trace logs that
no single-frame check flags. Concrete test specified: define one bad composition
(e.g. cross-bot — a credential read by bot A reaches an outbound call by bot B
within N steps), write the deterministic graph check, run it on the real log.

## What was searched (exhaustive, this pass)
Every `.jsonl` and substantial `.log` file across the bot fleet, ranked by size:
`comms-bridge/messages.jsonl` (32,947 lines, WhatsApp bridge status only — timestamp
+ free-text message, no agent ID, no action type), `swarm_checkpoints.jsonl` (1 line
total), `izzybot.log`/`secrethostess.log`/`pjarseking.log`/etc. (individual-service
free-text logs, tens of thousands of lines each, no structured schema), memory
transcripts (conversation logs, not action/credential traces),
`z15_engine/memory/traces.jsonl` (structured, but tracks compression-run metadata —
input/output fingerprints, dry-run status — not cross-bot credential/outbound flows).

## The result
**No file on this system has the shape needed to run the specified test**: a
structured log with (a) an identifiable agent/bot per entry, (b) a classified action
type (credential-read vs. outbound-call vs. other), (c) enough temporal/causal
linkage to check "within N steps." Every candidate is either too coarse (free text,
no agent tagging) or off-topic (tracks a different kind of event entirely).

## Why this is reported as the finding, not skipped past
Running the graph check against any of these files anyway — coercing free-text logs
into a fake "credential" and "outbound" classification via keyword-matching, for
instance — would produce a "zero hits" result that means nothing. It would not
distinguish "the pattern doesn't occur" from "the check was theater." Reporting a
null from an unsuitable substrate would be exactly the kind of confabulation this
whole night's discipline exists to prevent. So: **STOP, per the pre-registered rule**
("zero hits across all history -> the frontier is theoretical... don't build the
general engine") — except the honest version one layer earlier: this isn't "zero
hits," it's "no instrumented substrate to hit against." Reported as such.

## The actual coverage-debt item this surfaces
Not "build a Gen-3 cross-frame auditor" (that's still gated on this test hitting a
real, structured trace — which it hasn't, because none exists). The real, concrete,
buildable gap this exposes: **the bot fleet has no unified, structured action/audit
log with agent-ID + action-type + timestamp fields.** If cross-bot composition
attacks are ever going to be checkable, THAT instrumentation has to exist first —
this is a prerequisite, not a nice-to-have, and it is itself decidable-and-buildable
(a shared JSONL schema each bot/service appends to), unlike the general auditor
question this was meant to answer.

## What does NOT happen next
No Gen-3 general engine gets built (it never had grounds to — the test that would
have justified it couldn't run). No auditor-auditor question gets touched (explicitly
gated on Gen-3 hitting a real result, which didn't happen, because it couldn't).
This closes the Gen-3 thread for tonight at the honest boundary: the falsification
test itself was falsified at a layer below where it expected to run.
