---
name: onboard-workflow
description: Use when the user gives a long voice dictation, monologue, or brain dump walking through how they run a workflow end to end, or asks to onboard an assistant onto a recurring job.
---

# Onboard workflow

## 1. Extract the workflow structure

Pull these from the dictation:

- Goal
- Trigger
- Ordered steps
- Decision rules
- Edge cases
- Approval and handoff gates: what stays human-approved and what can run autonomously
- Every tool or app mentioned

Keep the user's order. Do not invent steps they did not describe.

## 2. Restate before acting

Paraphrase the entire workflow in plain language, in your own words, so the user can confirm nothing was misunderstood.

List only real ambiguities or missing rules.

Do not save any skill, routine, or memory until the user confirms or corrects the restatement.

## 3. Audit tools and connectors

Check every mentioned app or service against the live connected tools.

Offer to connect each missing connector. Flag any tool that has no connector or needs a fallback.

## 4. Split and persist the artifacts

After the user confirms:

- Save the generic, repeatable recipe as a skill. Use the platform's skill-authoring skill or tool for `SKILL.md` mechanics. Do not restate authoring rules.
- If the workflow is recurring or event-driven, propose a routine or a scheduled or event automation.
- Store assistant-specific context in memory: accounts, channels, contacts, and personal preferences. Keep that context out of the reusable skill.

## Done

Onboarding is complete when the user has confirmed the restatement, missing connectors are offered or flagged, the confirmed recipe is saved as a skill, recurring or event-driven work has a proposed routine, and personal context lives in memory rather than in the skill.
