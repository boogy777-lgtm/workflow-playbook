# Workflow Playbook

```text
Lifecycle := LOCATE → ALIGN → PLAN → BUILD → CLOSE → CLOSED
Done := TechOK ∧ UserAcceptance
HotContext := PLAYBOOK + LAST_STATE + applicable canonical records
History := Git/durable cold archive
F(append-only MILESTONES in HotContext)
```

## Install / invoke

| Trigger | Action |
|---|---|
| New project | [workflow-playbook.md](workflow-playbook.md) → PLAYBOOK.md; execute LOCATE |
| Bootstrap | AGENTS.md := Read PLAYBOOK.md; execute START. |
| Host-specific bootstrap | Same pointer |
| Thaura/other supported host | P(skill or [Instructions](instructions-template.md)) |
| External publication | [checks/](checks/README.md) gate |
| Resume | START → LAST_STATE.next |
| Prepare compact | HANDOFF → overwrite HANDOFF.md; F(agent /compact) |
| Stale HANDOFF | START → actual LAST_STATE |

## Migration

```text
exists(MILESTONES.md) ⇒
  read once; preserve full history(Git/durable cold archive);
  reconcile actual state + open tasks + pending acceptance + retry counters;
  promote active requirements/lessons/decisions/evidence;
  initialize LAST_STATE(actual phase,cursor,base,monotonic round,open refs);
  update PLAYBOOK + bootstrap + host Instructions;
  remove MILESTONES from startup load; verify START
F(permanent deletion without approval ∨ guessing missing state)
HANDOFF.md := create/replace iff transfer requested/triggered
README history := Git
```
