---
name: lazy
description: Plan a change (interview, short plan, or spec) or answer a question with next-step options, then stop until the user manually invokes /implement.
disable-model-invocation: true
---

# Lazy

Use this flow when the user explicitly invokes `/lazy` for a project change or a question. Treat a request that mixes both as a change.

**Implementation gate:** `/lazy` is a planning session. You may inspect the workspace, interview the user, and create spec artifacts through `/to-spec`. Stop before editing source, configuration, skills, or other files to implement the requested change. The user must invoke `/implement` in a separate message after the `/lazy` handoff before you make those edits. A request to "update" or "fix" something in the `/lazy` prompt does not satisfy this gate.

**Questions:** when the request asks for advice or an explanation and not a change, skip the steps below. Think it through and answer, with your recommendation and why. Then offer 2–4 concrete next moves, each with the exact command to type (for example `/lazy <specific change>` to plan it, or `/lazy <topic>` to dig further). Offer `/implement` only when the answer ends in a concrete plan. Put the recommended one first and mark it. Stop there, with no edits.

1. Check whether the request states the intended behavior and scope without leaving user decisions open. Find facts in the workspace yourself. An unknown implementation detail alone does not require an interview.
2. If decisions remain open, sort them:
   - **Minor choices** (a name, a default, an ordering): list your assumed answer for each and ask for one confirmation or correction. No full interview. If the reply opens a real fork, run the interview.
   - **Real design forks** (behavior, scope, tradeoffs the user must own): run the interview in this session. In a project working directory, use [grill-with-docs](../grill-with-docs/SKILL.md) by following [grilling](../grilling/SKILL.md) and [domain-modeling](../domain-modeling/SKILL.md). Otherwise, use [grill-me](../grill-me/SKILL.md) by following `grilling`. Read and apply the linked instructions directly when the Skill tool is unavailable. Finish the interview, including its shared-understanding confirmation, before continuing.
3. Once the request is clear, choose a handoff. Use the same rule whether the request was clear at the start or became clear through grilling. Write a spec when any of these hold: the change spans several areas, a decision must outlive this session, or the work will be split into tickets. Otherwise skip the spec.
   - **No spec:** print a short plan of 3–5 lines (files to touch, approach, checks to run), then end with the exact line `/implement` for the user to type in this session. If the project workspace is unavailable, label the plan unverified.
   - **Spec:** read [to-spec](../to-spec/SKILL.md) and follow its workflow in this session. If the project workspace is unavailable, draft the spec from the conversation and show it to the user. Ask them to open the project before checking the codebase and test seams or saving or publishing the spec. Once the workspace is available, finish `/to-spec`. Give the user the Plane item or local spec path for review, and end with the exact line `/implement <path or ENG-N>` for them to type.

Stop after the handoff.

Read [unslop](../unslop/SKILL.md) and apply it to every draft, question, spec, and final response in this flow.
