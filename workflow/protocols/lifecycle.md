# Lifecycle / migration

| State | Obligations | Transition guard → state |
|---|---|---|
| LOCATE | Ask location + proposed default; dedicated folder → ask root/subfolder; verify storage or record assumption; create A/PB + S + V/ignore + C; initialize Q,R,L,E,I,T,B,X | approved root ∧ durable route ∧ bootstrap → ALIGN |
| ALIGN | read-only product recon; INTAKE; research; target toolchain probes; ask ≈5 questions/batch; restate goal/constraints/criteria | user confirms R → PLAN |
| PLAN | split Q; define deps/scope/proof@target/user-check; backlog; order deps > risk reduction > easy/low-invasion; minimal end-to-end MVP first | ordered Q approved → BUILD |
| CLOSE | X categories/sizes → user approval → approved delete; full T+C; compare every criterion | checks green ∧ criteria satisfied/approved limitations ∧ final acceptance → CLOSED |

```text
approved_root≠1 ⇒ F(create/write new root)
storage unverified ⇒ ask ∨ record assumption
named_project absent ⇒ suggest once + give instructions-template.md
project/Instructions creation := user action; decline/unavailable ⇒ proceed
target_probe := node --version; python --version; git --version; applicable tools
probe target, not merely assistant workspace; record E
dependency_gap ⇒ ask(install vs alternate verification) before plan
small_project ⇒ MVP=project; F(invented stages)
unmet_criterion ⇒ ask(REPLAN vs explicit limitation); F(silent close/reopen)
CLOSED ⇒ S.close := outcome + approved limitations refs + resume route; CHECKPOINT
```

## Legacy / format migration

```text
legacy state := exists(MILESTONES.md)
MIGRATE:
  read legacy records once; preserve complete history(G);
  reconcile actual state, acceptance, open dependencies, retries;
  promote live R,L,E,D,Q; initialize S from evidence;
  preserve monotonic round; record migration receipt; CHECKPOINT;
  update bootstrap/host instructions; exclude MILESTONES from START
migrated := verified migration receipt
F(permanent deletion without approval ∨ guessing missing state)
FORMAT_MIGRATE:
  decode prior schema; preserve G; map live records to current schema;
  verify semantic equivalence, IDs/refs, acceptance, evidence, retries;
  ambiguous/missing field ⇒ ?; block affected transition; resolve;
  atomic replace managed records; CHECKPOINT; stale H ⇒ regenerate on demand
F(rewrite raw inputs ∨ unrelated/user-authored docs)
```


## Intake

```text
INTAKE(new_input):
  preserve originals(I) same round, subject to Secret;
  image ⇒ inspect visual/text/implications;
  material image meaning ⇒ ask user interpretation/reason;
  durable findings ⇒ MERGE_EVIDENCE; preserve framing/contradictions/probes by ref
  user analysis/opinion/feedback ⇒ preserve verbatim I; E/R as applicable
  F(repeated full excerpts)
```

## Merge evidence

```text
MERGE_EVIDENCE:
  durable := finding needed for a decision, reuse, acceptance or unresolved discrepancy
  ordinary run/status/retry ⇒ Q + proof ref; F(new E row for the run)
  raw logs, hashes, paths, build details ⇒ referenced proof; E holds concise claim + locator
  compare pending findings with E by semantic key; budget review ⇒ inspect all E
  same finding ∧ same conditions ⇒ reuse id; refresh only changed proof refs;
    preserve pinned acceptance, failure and reproduction evidence for the original revision
  distinct material conditions ⇒ separate scope; conflicting results ⇒ retain both refs
    + unresolved status until explained; F(last run wins)
  new durable finding ∧ no matching key ⇒ allocate fresh id; F(reuse retired id)
  duplicate ∨ superseded ∨ obsolete ⇒ verify history in G (prior rows + proof + provenance);
    preserve surviving id; retarget live refs only to equivalent evidence;
    remove from E only after verifying all live refs resolve and required proof is recoverable
  unknown scope ∨ missing archive ∨ unverified refs ⇒ keep affected rows; report blocker
  still over budget ⇒ report size + reason; retain required evidence; stop this pass
  unchanged batch ⇒ no rewrite; F(recursive checkpoint ∨ new E row for maintenance)
```

## Merge lessons

```text
MERGE_LESSONS(batch):
  compare pending lessons with L + each other; include cross-scope analogues;
  uncertain candidate coverage ⇒ widen read up to full L
  choose by verified semantic relation (first applicable):
    same/entailed ⇒ reuse existing mechanism; no new row
    refinement/validated correction ⇒ update existing ID
    shared invariant ⇒ merge N related rows into 1 mechanism + scoped exceptions
    independent ∧ no valid update/merge ⇒ add 1 row
    unresolved contradiction/coverage ⇒ record evidence(E); defer promotion
  Gate(preserve valid semantics, authority, scope, exceptions, rationale, evidence);
  no wider scope without proof; no policy/requirement changes by inference
  retain surviving ID; retarget live refs; preserve superseded rows + provenance(G);
  persist via CHECKPOINT transaction; no recursive promotion/checkpoint
F(duplicate lessons ∨ concatenating unrelated claims ∨ forced generalization)
F(new row while valid reuse/update/merge exists)
one pass per new batch; no lesson-triggered product refactor outside authorized scope
```
