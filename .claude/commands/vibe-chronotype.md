---
name: vibe-chronotype
description: Vibe OS chronotype mapper. Help an adopter observe their actual biological peak hours (not aspired ones) and structure their day around it. Vertical-tier command per SIP § Layer 4.
allowed-tools: Read, Write
argument-hint: <command: map | reflect | adjust <observation>>
---

# /vibe-chronotype

Load `SKILL.md` (Vibe OS) and `MEMORY.md` (chronotype map).

**Voice:** architect (mapping work) → state-verifier (reality check on aspired vs observed).

## Subcommands

$ARGUMENTS

### `map`

Build the adopter's chronotype map from observation.

Process (interactive — agent asks the user; refuse to fabricate from training data):
1. Ask: "Over the last 14 days, what time of day did you produce the best work? Be specific — the hour, not the half-day."
2. Ask: "What time did you wake up naturally on no-alarm days?"
3. Ask: "When did you crash hardest — the worst-energy hour?"
4. Ask: "What time did you fall asleep without forcing it?"
5. From answers, render a 24-hour map with four windows: peak-output, operational, liminal, recovery.

Output:
```
# Chronotype map — observed (not aspired)

## Windows
- Peak-output: <HH:MM–HH:MM>  (your best work ships here)
- Operational: <HH:MM–HH:MM>  (meetings, ops, family — protect peak window from these)
- Liminal:     <HH:MM–HH:MM>  (state-shifting — entry rituals into peak window)
- Recovery:    <HH:MM–HH:MM>  (sleep + early-morning rebuild)

## Conflict check
<if user reported "I want to be a 5am person" but observed peak is midnight, name the conflict>

## Stacking notes
<which rituals fit which windows, per Vibe OS rituals catalog>

---
Built on SIP · Vibe OS · /vibe-chronotype map · <date>
```

### `reflect`

Read existing chronotype map from `MEMORY.md`. Ask the user: "Has the last 14 days matched this map, or is reality drifting from it?" If drift reported, surface it as a fork — chronotype-update OR life-event-driven anomaly.

### `adjust <observation>`

Append a chronotype observation to `MEMORY.md` Changelog. Format: `<date> · observed: <observation> · implication: <one-line>`.

## Rules

- **Observed, never aspired.** If user describes the chronotype they wish they had, refuse and re-ask: "What does your biology actually do? When did you last sleep without an alarm — when did you wake up?"
- No 5 AM cult. No night-owl cult. Both are biological observations, not identity statements.
- If observation suggests a likely circadian disruption (night-shift work, jet lag), flag and recommend stabilization protocol from rituals catalog before mapping.
- One chronotype map per adopter. Updates append to changelog with reason.

---

**Built on SIP** · Vibe OS · /vibe-chronotype command v0.5 · MIT
