# Issue tracker: Plane Engineering

Use Plane Engineering for published specs, tickets, wayfinder maps, implementation references, reviews, and triage. Repo tracker configuration does not change this choice. When the user declines publication of new work, use the local path specified by the invoking skill.

Use Plane MCP tools. List projects and select the one named `Engineering` with identifier `ENG`; resolve its current ID before project-scoped calls. If it is unavailable, report the missing connection or project instead of creating a substitute. Resolve state and label IDs from the project when needed.

## New work items

These rules cover every new spec, ticket, and wayfinder item.

- **State and assignee:** `Backlog`, assigned to the user (`member me`). Leave wayfinder decision tickets unassigned, because an assignee marks them as claimed.
- **Module and cycle:** once the user agrees to publish, ask which module and cycle to use. Look up the real choices with `module list` and `cycle list`. Recommend the parent item's values, or none when it has no parent. Ask once per batch and apply the answer to every item, except where the user names exceptions. Add them after creation with `module manage_workitems` and `cycle manage_workitems`.
- **Estimate:** give each ticket story points for a developer working alone, without agents. A spec gets an estimate only when it won't be split into tickets; if that is unclear, ask along with the module and cycle. Wayfinder maps and decision tickets get none. Show the proposed estimates with the module and cycle question, then set `estimate_point`.

Read the point scale with `project_estimate list_points`, taking the `estimate` ID from `project retrieve`. If the lookup fails, find Engineering items of similar size that have an estimate and reuse their `estimate_point`. Show the user which items you matched before saving. If nothing is comparable, leave the estimate empty and report your suggested size.

## GitHub issues

This rule covers every skill that reads issue references. When the Plane tools are not connected, read GitHub issue references such as `#123` with `gh issue view <number> --comments`. When Plane is connected, ignore GitHub issue references. Either way, create new work only in Plane or local files.

## Work items

- Create a spec with `workitem create`. Put the full spec in its description. Return its `ENG-N` identifier and project location for review, with a direct link when available. Leave labels unset.
- Read an `ENG-N` reference with `workitem retrieve_by_identifier`, then read its discussion with `workitem_comment list`.
- Create each approved ticket with `workitem create`. If it came from a Plane spec, set `parent` to the spec's work item ID. For blockers, call `workitem_relation create` on the dependent item with `relation_type=blocked_by` and the blocker IDs. Leave labels unset.
- For an accepted triage request, post the agent brief with `workitem_comment create` and move the item to `Todo` with `workitem update`. Resolve or create the remaining triage labels only when a triage outcome needs one. A rejected item moves to `Cancelled` after its explanation and rejection record.
- For triage categories, use the project's existing `bug` and `enhancements` labels when they match the request. Do not create a duplicate `enhancement` label.
- Use `workitem list`, `workitem search`, and `workitem_comment list` for discovery. Keep project operations inside `ENG` unless the user names another project.

## Wayfinding operations

- Create the map as an Engineering work item. Create each decision ticket with the map's ID as `parent` and use Plane's native `blocked_by` relation for dependencies.
- Find children with `workitem list` and `childOf("ENG-N")`, then inspect relations and assignees to find open, unblocked, unclaimed tickets.
- Claim a ticket with `workitem manage_assignee`. On resolution, post the answer with `workitem_comment create`, move it to `Done`, and add a context pointer under the map's `## Decisions so far` heading.
- Resolve or create `wayfinder:map` and `wayfinder:<type>` labels only when that flow uses them.
