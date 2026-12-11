# Workflow Playbook — compact LLM workflow

**Original source:** [naz888z/workflow-playbook (Gitea)](https://gitea.com/naz888z/workflow-playbook).

This repository is a token-oriented refactoring of the original playbook. It replaces explanatory prose with formal predicates, Boolean operators, fail-closed gates and state transitions. Completed rounds no longer inflate the mandatory context: live obligations remain in canonical project files, while history stays in Git or cold storage.

## Workflow at a glance

![Checkpoint, execution, resume and handoff](docs/workflow.svg)

```text
LOCATE → ALIGN → PLAN → BUILD → CLOSE → CLOSED
Done(t) := TechOK(t) ∧ Accept(t)
Prepare compact ⇒ CHECKPOINT; overwrite(HANDOFF.md); stop expansion
```

- **Last state:** replace-only execution cursor, not a chronological milestone log.
- **Handoff:** replace-only transfer snapshot; revision mismatch invalidates it. The agent prepares a handoff instead of invoking `/compact`.
- **Context:** load policy, current state and applicable project records; do not load README, diagrams or historical rounds.

## Context and compression

![Original versus formal playbook size](docs/compression.svg)

| Comparison (UTF-8 bytes) | Original | Current | Reduction |
|---|---:|---:|---:|
| Always-loaded core | 40,262 | 17,589 | 56.3% |
| Complete policy (core + modules) | 40,262 | 24,019 | 40.3% |
| Operational Markdown¹ | 46,956 | 26,177 | 44.3% |

¹ Core, binding protocol modules, instructions template, checker guide, and installed bootstrap (current only). Original baseline: [initial mirror commit](https://github.com/boogy777-lgtm/workflow-playbook/commit/b5ca92240591d0675b74221cd6d15598df23744d). These are measured byte counts, not claimed tokenizer counts. Actual token savings depend on the model, tokenizer and task; removing historical rounds from startup avoids context growth with completed iterations. Human-facing documentation is excluded from the installed package and the comparison.

## Stable policy layout

[PLAYBOOK.md](workflow/PLAYBOOK.md) is the router: read the core, then open the named binding file immediately before the matching operation. The always-loaded core is 17.6% smaller than the preceding monolithic policy (21,336 bytes).

| Module | Read before |
|---|---|
| [Lifecycle](workflow/protocols/lifecycle.md) | Setup, alignment, planning, closing, intake, migration, lesson merge |
| [Recovery](workflow/protocols/recovery.md) | Failure, retry, handoff, compaction, resume |
| [Security](workflow/protocols/security.md) | Credentials, scanner setup, publication |

Read all matching modules, not every module at startup. Normal BUILD keeps the core and task-specific records; a failure loads Recovery, and publication loads Security. Missing modules block the affected action. The core retains closure, backup, scope and security invariants, record schemas and the state machine. No executable router or new dependency is required.

**Stop rule:** deliver the agreed scope, checkpoint and stop. No unsolicited policy polishing or optimization loops.

## Requirement records

`REQUIREMENTS.md` is an active, machine-oriented contract: one semantic key and one constraint per line. No approval headings, explanatory prose, quotation marks for emphasis, or repeated metadata. Preserve exact names, modalities, scope, conditions and exceptions; retain raw user wording in the source when necessary.

**Before**

```md
### Согласованный объём
- `parts`: «Все электрические УГО», включая УГО, которые сейчас хранятся только в виде определений.
```

**After**

```text
parts:все электрические УГО, вкл. существующие только как определения
```

## Generated project records

All generated workflow MD files use one grammar defined in `PLAYBOOK.md`: KV (key:value) for requirements and snapshots, PSV (pipe-separated values) for record collections. Field order, state codes and escaping rules are defined once in the parent. Generated files contain data, not Markdown tables, headers or instructions. Raw source material and existing unrelated documents are exempt.

| File | Serialization | Example (illustrative) |
|---|---|---|
| `AGENTS.md` | Bootstrap | `Read PLAYBOOK.md; execute START.` |
| `REQUIREMENTS.md` | KV | `parts:all electrical symbols, incl. definition-only` |
| `todo.md` | PSV | `1\|W\|-\|parts, macros, scope\|sheets 5–7 → REQUIREMENTS.md` |
| `LEARNINGS.md` | PSV | `L1\|import\|duplicate ID\|reject before insert` |
| `RESEARCH.md` | PSV | `E1\|macro level supported\|spec.md#macros` |
| `LAST_STATE.md` | KV | `rev:42` (plus required state keys) |
| `HANDOFF.md` | KV | `state_rev:42` and `reason:prepare-compact` |
| Scoped specs | PSV / required native syntax | `INV1\|pin ID unique per device` |

Missing trailing optional fields are omitted; unknown is `?`, known absence is `-`. A format migration preserves live IDs, evidence, acceptance and retries rather than resetting project state.

## Learned mechanisms

`LEARNINGS.md` is a consolidated knowledge base, not an incident log. Each new lesson re-evaluates relevant existing lessons across scopes: reuse equivalent knowledge, refine an existing record, or consolidate related cases into a verified common mechanism with exceptions. Add a row only for an independent lesson that cannot be represented by an existing mechanism. Preserve evidence and superseded entries in history; do not generalize beyond the proof.

## Demand-loaded context

The parent policy defines phase-specific read sets. A host-side filter scans the canonical records but returns only the selected lines to the LLM. Requirements with verified scope tags, such as `@parts/import`, are matched against affected task scopes and transitive references. Global or unknown-scope constraints are always retained; ambiguous routing, malformed records or missing references require a wider read before execution.

```text
safety:PE continuity
parts.format:JSON|-|@parts
macros.format:JSON|-|@macros
1|P|-|@parts::Generate parts|coverage=100%
```

For task 1, the selected requirements include `safety` and `parts.format`. The unrelated macro constraint is excluded only when the affected scope has been verified. The selector can use host file/shell tooling; no mandatory new runtime dependency or persistent index is installed. Hosts without selective output must read the full applicable records. Closing and recovery widen the read set as required.

## Install only the workflow

| Source | Destination |
|---|---|
| [`workflow/`](workflow/) | Operational package; install contents at approved project root |
| [`AGENTS.md`](AGENTS.md) | Source-repository distribution contract; not a project bootstrap |
| README.md / docs/ / .git | Source-only documentation and history; never install |

Give an agent the repository URL and ask: **Install the workflow into my project using the root AGENTS.md distribution contract.** The source contract defines an exact allowlist. It must not clone/copy this repository into the target project, or load human documentation into the project's context.

<details>
<summary>Manual export (Git)</summary>

From a source checkout, export exactly the operational files at a single commit:

```sh
git archive --format=zip --output=workflow.zip HEAD:workflow \
  AGENTS.md PLAYBOOK.md instructions-template.md \
  protocols/lifecycle.md protocols/recovery.md protocols/security.md \
  .env.example .gitignore .gitattributes \
  checks/README.md checks/betterleaks-extra.toml \
  checks/run-secret-check.ps1 checks/run-secret-check.sh
```

Extract to temporary staging, then install into the approved project root. For an existing project, merge bootstrap and ignore/attribute/template files without replacing project-specific settings, existing state or secrets. Follow [PLAYBOOK.md](workflow/PLAYBOOK.md) for initialization or legacy MILESTONES migration.

</details>

## Operational entry points

| Event | Action |
|---|---|
| New project | [PLAYBOOK.md](workflow/PLAYBOOK.md) → LOCATE |
| Resume | Project AGENTS.md → START → LAST_STATE.next |
| Prepare compact | HANDOFF |
| Publish | [Secret checker](workflow/checks/README.md) |
| Host Instructions | [Optional template](workflow/instructions-template.md) |

The old root playbook and checker paths have moved under `workflow/`. The original rules remain in Git history. The scanner wrappers are carried forward; their coverage must satisfy the publish gate in the checker guide.
