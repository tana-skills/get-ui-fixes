---
name: Get UI fixes from your customer interviews
description: Turn interview friction into UI-fix issues, each backed by the customer's own words
---

Description
Turn customer and user interviews into concrete UI fixes. Mines interview transcripts for moments of friction, confusion, and workarounds, and turns each into a typed, evidence-backed product-feedback item and a drafted UI-fix issue - with the user's own words attached.
Skill content
title: Get UI fixes from customer interviews
Setup
On first run, ask the user (and remember the answers for later runs):
Which meeting type or tag marks their customer/user interviews - or whether to just use the current meeting.
Whether to draft tickets in an issue tracker, and which one (GitHub / Linear / Jira).
Their severity scale and the product areas to file feedback under.
Goal
Across one or more customer/user interviews, find every place the user struggled with the interface, and produce (1) a typed Usability finding per struggle with the verbatim quote as evidence, (2) a Product feedback item with a concrete suggested change, and (3) a drafted Suggested ticket ready to push to the issue tracker. Group duplicates and rank by severity so the team knows what to fix first.
Activation
Run when the user says something like "get UI fixes from my interviews", "what should we fix based on this research", or when the user runs it on a specific interview or a tag of interviews. If no scope is given, ask whether to use the current meeting, recent interviews, or a tag.
Step 1 - Find the interviews
If run on a single event/transcript, use that. Otherwise gather the set: search events/transcripts tagged as user/customer interviews, or ask the user for the tag or date range.
For each, read the transcript via its call reference. Skip meetings with empty or near-empty transcripts and note them.
Step 2 - Mine for friction & confusion
Read each transcript and extract every moment that signals a UI problem:
Confusion - "where do I…", "I don't get how…", "is this the…"
Friction - extra steps, repeated attempts, hesitation, "this is annoying"
Workarounds - the user does it outside the product or in a roundabout way
Missing / expected - "I expected…", "why can't I…"
Explicit UI complaints - layout, labels, discoverability, speed
For each, capture: the verbatim quote, the speaker, the timestamp, the screen/feature in question (if identifiable), and what they were trying to do.
Step 3 - Turn each friction into a typed outcome
For each distinct problem create:
A Usability finding - task attempted, observed friction, severity, think-aloud quote
A Product feedback - area, severity, suggested change (a concrete UI change, not a restatement of the complaint)
A Suggested ticket - title + description + target (the issue tracker chosen in Setup). Draft only; do not create it in the tracker unless the user asks.
Link each to the interview it came from and to the product area.
Step 4 - Group, dedupe, and rank
Cluster findings that describe the same underlying problem across interviews; keep every quote as evidence but collapse into one finding with a frequency count.
Rank by severity × frequency.
Output a short "Top UI fixes" list at the top, each linking to its finding and drafted ticket.
Format - UI-fix finding
[Short problem title]
Area: [screen / feature]
Severity: [low / medium / high] · seen in [N] interviews
What users tried to do: [task]
Observed friction: [what went wrong]
Evidence: "[verbatim quote]" - [Name], [interview link]
Suggested fix: [concrete UI change]
Drafted ticket: [title] → [target]
Edge cases
No clear UI problems in a transcript: note it, don't invent friction.
Vague complaint with no actionable fix: capture as Product feedback without a ticket, flag as "needs follow-up".
Same quote implies multiple problems: split into separate findings.
User praises something: optionally capture as a positive signal, but don't turn it into a fix.
New capability vs. UI fix: if the user wants a new capability rather than a fix to existing UI, route it to Feature request instead.
