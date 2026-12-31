---
name: lazy
description: Plan a change (interview, short plan, or spec) or answer a question with next-step options, then stop until the user manually invokes /implement.
disable-model-invocation: true
---

# Lazy

Use this flow when the user explicitly invokes `/lazy` for a project change or a question. A request that mixes both is a change; answer the question part inline.

`/lazy` is a planning session, and this is its implementation gate. You may inspect the workspace, interview the user, and create spec artifacts through `/to-spec`. Do not edit source, configuration, skills, or any other file besides spec artifacts. The user must send `/implement` in a separate message after the `/lazy` handoff. Words like "update" or "fix" in the `/lazy` prompt do not lift this gate.

When the request asks for advice or an explanation and not a change, skip the steps below. Answer with your recommendation and why. Then offer 2 to 4 next moves, each with the exact command to type (for example `/lazy <specific change>` to plan it, or `/lazy <topic>` to dig further), the recommended one first and marked. Offer `/implement` only when the answer ends in a concrete plan. Make no edits, and stop there.

1. Check whether the request states the intended behavior and scope with no open user decisions. Find facts in the workspace yourself. An unknown implementation detail alone needs no interview.
2. Sort any open decisions:
   - Minor choices (a name, a default, an ordering): list your assumed answers and ask for one confirmation or correction, with no full interview. Once confirmed, go on to step 3. If the reply opens a real fork, run the interview.
   - Real design forks (behavior, scope, tradeoffs the user owns): run the interview in this session. In a project working directory, use [grill-with-docs](../grill-with-docs/SKILL.md) by following [grilling](../grilling/SKILL.md) and [domain-modeling](../domain-modeling/SKILL.md). Otherwise, use [grill-me](../grill-me/SKILL.md) by following `grilling`. Read and apply the linked instructions directly when the Skill tool is unavailable. Finish the interview, including its shared-understanding confirmation, before continuing.
3. Once the request is clear, whether at the start or through grilling, choose a handoff. When the change spans more than one skill, mod, or package, a decision must outlive this session, or the work will be split into tickets, ask the user whether they want a spec or a short plan, and recommend one. Otherwise skip the spec.
   - No spec: print a plan of 3 to 5 lines (files to touch, approach, test seams or "no tests needed", checks to run), then end with the exact line `/implement` for the user to type in this session. If the work needs tickets or holds a decision that must outlive this session, add one line before it naming the tickets or decision that this plan won't record.
   - Spec: read [to-spec](../to-spec/SKILL.md) and follow its workflow in this session. Give the user the Plane item or local spec path for review, and end with the exact line `/implement <path or ENG-N>` for them to type.

If the project workspace is unavailable, a no-spec plan still ends with `/implement` but is labelled unverified. If checking it later shows the change meets a condition in step 3, ask the same question. A spec is drafted from the conversation and shown, and not saved or published until the user opens the project. Once it is open, check the codebase and test seams, finish `/to-spec`, and give the path or ticket before the `/implement` line.

Stop after the handoff or the question answer.

Read [unslop](../unslop/SKILL.md) and apply it to every draft, question, spec, and final response in this flow.
