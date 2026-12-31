---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

`/implement` authorizes implementation and validation only. Commit only when the user explicitly requests a commit. Push only when the user explicitly requests a push.

If passed a ticket reference, read it (and its spec, if any) and state its title before building. Ask if the reference is ambiguous.

Use [Plane Engineering](../setup-matt-pocock-skills/issue-tracker-plane.md) for `ENG-N` references. Read the full work item and comments before building. Follow its GitHub issue rule when Plane is not connected. If given a local spec or ticket path, read that file and its linked local context.

For coding work, read [ponytail](../ponytail/SKILL.md) and apply it throughout the implementation. Use its default level unless the user selects another.

Before you change behaviour, use /tdd. Skip it for changes ponytail calls trivial, and when the `/lazy` plan or the spec says "no tests needed". That phrase means adding no new tests, not even ponytail's small check; still run the existing tests and checks. Test seams named in the plan or spec count as confirmed once the user invokes `/implement`.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.
