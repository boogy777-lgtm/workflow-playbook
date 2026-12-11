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
| Canonical playbook | 40,262 | 17,231 | 57.2% |
| Operational Markdown¹ | 46,956 | 19,389 | 58.7% |

¹ Playbook, instructions template, checker guide, and installed bootstrap (current only). Original baseline: [initial mirror commit](https://github.com/boogy777-lgtm/workflow-playbook/commit/b5ca92240591d0675b74221cd6d15598df23744d). These are measured byte counts, not claimed tokenizer counts. Actual token savings depend on the model, tokenizer and task; removing historical rounds from startup avoids context growth with completed iterations. Human-facing documentation is excluded from the installed package and the comparison.

## Requirement records

`REQUIREMENTS.md` is an active, machine-oriented contract: one semantic key and one constraint per line. No approval headings, explanatory prose, quotation marks for emphasis, or repeated metadata. Preserve exact names, modalities, scope, conditions and exceptions; retain raw user wording in the source when necessary.

**Before**

```md
### Согласованный объём
- `parts`: «Все электрические УГО», включая УГО, которые сейчас хранятся только в виде определений.
```

**After**

```text
parts: все электрические УГО (вкл. УГО только в виде определений).
```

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
