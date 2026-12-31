---
name: seihouse-swarm
description: Coordinate multiple agents when the user requests a swarm or when parallel work or independent review would materially improve speed or reliability. Use for work such as tracing a bug across systems, building independent features, or checking a risky change. Handle routine, tightly coupled edits directly.
metadata:
  version: "2.2.0"
  last_updated: "2026-12-31"
---

# SEIHouse Swarm

Use the smallest team that helps. When you can name a useful independent
assignment worth the extra usage, delegate it to a subagent and keep moving
on your part. Act on that judgment without waiting for the user to ask.

When the user calls Swarm directly, put another agent to work where it adds
the most value. If there's no useful split or delegation is unavailable,
say so briefly and handle the task yourself.

## Divide the work

- Give each agent a specific outcome, the context it needs, and a clear
  stopping point. Keep the user's scope and permissions intact.
- Give each shared change one owner. When work overlaps, a second agent
  can reproduce the problem or test an assumption while you make the fix.
- Start with one helper when that's enough. Add more only for distinct
  work that justifies the cost. Keep delegation with the lead so helpers
  don't launch their own teams.

For example, if a mixer fader moves but the sound stays the same, have one
agent trace the value from the control to the audio engine while you check
where the engine applies gain. Compare the values at the handoff before
deciding what to fix.

## Bring it together

Ask for concise findings and evidence. Resolve disagreements with a focused
check, integrate the work, and verify the result end to end. Give the user
one answer covering what changed and what remains uncertain.
