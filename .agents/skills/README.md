# Skills

Agent skills shared by Claude Code, Codex and Gemini CLI. Claude Code reads them through the `.claude/skills` symlink.

Most skills started as copies of upstream repos. The copies here are forks: many have local edits. The reviewed Matt Pocock baseline and local exceptions are recorded below. To take an upstream change, diff it against the copy here and merge by hand.

| Skill | Source | License |
| --- | --- | --- |
| ask-matt | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| bro | [backnotprop/pstack](https://github.com/backnotprop/pstack) | MIT |
| code-review | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| codebase-design | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| commit | local | |
| diagnosing-bugs | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| domain-modeling | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| frontend-design | [anthropics/skills](https://github.com/anthropics/skills) | Apache-2.0 (`LICENSE.txt`) |
| grill-me | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| grill-with-docs | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| grilling | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| handoff | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| how | [backnotprop/pstack](https://github.com/backnotprop/pstack) | MIT |
| impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 |
| implement | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| implement-spec | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| improve-codebase-architecture | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| lazy | local | |
| ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | MIT |
| pr | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| prototype | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| research | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| resolving-merge-conflicts | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| retro | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| setup-matt-pocock-skills | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| ship-draft | local | |
| tdd | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| teach | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| to-questionnaire | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| to-spec | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| to-tickets | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| triage | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| typescript-best-practices | [backnotprop/pstack](https://github.com/backnotprop/pstack) | MIT |
| unslop | [backnotprop/pstack](https://github.com/backnotprop/pstack) | MIT |
| wait-what | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| wayfinder | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| wizard | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| writing-for-agents | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |

## Matt Pocock merge baseline

Reviewed on 2026-12-31 against [558baad362af1352fb24c7998d758ba15ed8d581](https://github.com/mattpocock/skills/tree/558baad362af1352fb24c7998d758ba15ed8d581). The previous review was [688f28b](https://github.com/mattpocock/skills/tree/688f28b1fffc493a91d0d92f4a41ec1a8a853194) on 2026-12-24. This records the upstream revision reviewed, including deliberately skipped changes. It is not a claim that the copies match upstream. For the next merge, compare upstream changes since that revision with these local copies and reconcile by intent. The original import revision was not recorded.

Skipped in the 2026-11-13 review: the GitHub and GitLab tracker template fixes (only the Plane tracker is installed), the setup offer to rename legacy `CONTEXT` files to `GLOSSARY` names (local rule keeps them in place), and the in-progress `software-factory` skill.

Skipped in the 2026-11-30 review: the in-progress `chief-of-staff` and `software-factory` skills, and upstream's repo tooling (changesets, the frontmatter check script and its workflow).

Skipped in the 2026-12-24 review: `/implement` committing and reviewing its own work, the GitHub, GitLab, and local tracker template changes, the GitLab merge request line in setup, the in-progress `perfect-docs` and `ea` (formerly `chief-of-staff`) skills, and upstream's repo tooling.

Local differences to preserve:

- `/lazy` plans and stops for a separate `/implement` invocation. For larger changes it asks whether to write a spec or a short plan. Short plans name the test seams or say "no tests needed", and invoking `/implement` confirms that. They also name any tickets or lasting decision they won't record. `/to-spec` records the agreed seams, or "no tests needed", in the spec. `/implement` applies ponytail and validates; reviews, commits, and pushes need separate requests. `/implement` and `/implement-spec` skip `/tdd` for changes ponytail calls trivial and when the plan or spec says "no tests needed", which also rules out ponytail's small check. `/implement-spec` asks once for seams when the spec names none.
- Explicit `/implement-spec` invocation authorizes its local branches, commits, merges, and final review. Pushes, PR creation or readiness changes, PR comments, and tracker changes need explicit requests.
- Published work uses Plane Engineering. New specs, tickets, and maps require publication approval; declined publication uses the invoking skill's local fallback. New items go to Backlog, assigned to the user, without readiness labels. Skills ask for the module and cycle once per batch. Tickets get a story point estimate, and so do specs that won't be split; wayfinder items get none. `/to-tickets` may clear the estimate on a spec it splits, its one change to a parent item, and re-reads the spec to check. The [Plane guide](setup-matt-pocock-skills/issue-tracker-plane.md) has the full rules.
- `/triage` confirms every write to Plane, and accepted work uses Todo. `/wayfinder` asks before deleting a ticket and leaves new decision tickets unassigned.
- Skills read GitHub issues only when Plane is not connected. This also limits the "issue number or URL" in upstream's `/to-tickets` text.
- `/code-review` leaves every `.scratch/` folder out of the reviewed diff and follows a ticket to its spec, with the ticket setting the scope. `/implement-spec` runs it from the integration checkout, with the whole spec in scope. Tickets name their source spec, since upstream's local tracker guide is not installed.
- `/teach` keeps its learning glossary separate from the project glossary.
- Interviews prefer the harness question tool when available and permitted.
- New projects use `GLOSSARY` names. Existing `CONTEXT` glossaries remain supported in place. The [domain guide](setup-matt-pocock-skills/domain.md) defines selection and ambiguity handling.
- Keep the flat skill layout, the Claude symlink, and `resolving-merge-conflicts`, which upstream removed. Upstream skills outside the catalog are not installed.

The added [implement-spec](implement-spec/LICENSE), [pr](pr/LICENSE), and [retro](retro/LICENSE) copies retain Matt Pocock's MIT notice. The PR skill also retains its [upstream credits](pr/CREDITS.md).

Run the wizard helper regression checks with `python3 .agents/skills/wizard/template.test.py`. They use dummy values and temporary files without contacting services or opening a browser.

## Other source baselines

Reviewed on 2026-12-31. These copies match upstream at the listed revision except where noted.

| Source | Revision | Skills | Local differences |
| --- | --- | --- | --- |
| [backnotprop/pstack](https://github.com/backnotprop/pstack) | [dc8edf6](https://github.com/backnotprop/pstack/tree/dc8edf6e5e0dcff3bfd5ab6e4390916df0ad0c44) | bro, how, typescript-best-practices, unslop | None. |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | [c018488](https://github.com/DietrichGebert/ponytail/tree/c01848810e995f356b91dfcf5d1d24fa8c5dda67) | ponytail | None. |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | [98b3a9d](https://github.com/pbakaus/impeccable/tree/98b3a9d307d5e2477bac5fba66b557c8728bf3ad) | impeccable (from `.agents/skills/impeccable`) | None. |
| [anthropics/skills](https://github.com/anthropics/skills) | [719bc4d](https://github.com/anthropics/skills/tree/719bc4d770751e89b8937629f83a2f87bcdef070) | frontend-design | None. |
