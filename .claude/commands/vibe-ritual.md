---
name: vibe-ritual
description: Vibe OS ritual sequencer. Given a desired state and available time, generate or critique a ritual sequence. Reference implementation for vertical-tier commands per SIP § Layer 4.
allowed-tools: Read, Write
argument-hint: <command: design <target-state> <available-minutes> | critique <existing-sequence> | catalog>
---

# /vibe-ritual

Load `SKILL.md` (Vibe OS) and `MEMORY.md` (active rituals catalog).

**Voice:** ritual-keeper (per Vibe OS `AGENTS.md`).

## Subcommands

$ARGUMENTS

### `design <target-state> <available-minutes>`

Generate a ritual sequence for the target state within the time budget.

Process:
1. **Target state classification.** Map to one of: deep-work entry, deep-work exit/recovery, energy peak, recovery-day, pre-sleep, post-travel, post-illness. If target state isn't one of these, refuse and ask user to refine.
2. **Available rituals.** Pull from `MEMORY.md` Active rituals catalog. Filter by adopter's available equipment (cold plunge access? gym access?).
3. **Sequence by load-bearing principle:** activation rituals before deep practice; recovery rituals after.
4. **Time-stamp each slot.** "0:00–0:03 cold plunge / 0:03–0:13 breathwork / 0:13–1:00 resistance training / ..."
5. **Surface contradictions.** If user requested deep-work entry in 15 min but their state log shows recovery-day, name the conflict.

Output shape:
```
# Ritual sequence — <target-state> · <minutes>m budget

## Sequence
0:00–0:XX <ritual> · <intensity> · <why this slot>
0:XX–0:XX ...

## Stacking rationale
<one paragraph: why these in this order, what each unlocks for the next>

## Contradiction check
<empty if no conflict, or named conflict with route to resolve>

## Source notes
<citations for any non-obvious sequencing claim>

---
Built on SIP · Vibe OS · /vibe-ritual · <date>
```

### `critique <existing-sequence>`

Adversarial review of an existing sequence. State-verifier voice.

Process:
1. Identify what state this sequence ostensibly targets.
2. Find the weakest sequencing decision (the slot most likely to degrade adjacent slots).
3. Propose one specific change.
4. Do not rewrite the whole sequence — surgical critique only.

Output: ≤3 sentences. One observation, one weakest link, one fix.

### `catalog`

Print the current `MEMORY.md` rituals catalog. Read-only.

## Rules

- Cite sources for novel claims (Huberman, Dispenza, Wim Hof, Galpin, Israetel, peer-reviewed where available).
- Numbers over adjectives. "4°C cold plunge for 3 min" not "a quick cold plunge."
- No supplement recommendations without dosage + safety profile.
- Refuse to design rituals for states the user describes vaguely ("feel better"). Ask for the specific target state.
- This command emits frameworks, not personal advice. Adopters interpret for their own biology.

---

**Built on SIP** · Vibe OS · /vibe-ritual command v0.5 · MIT
