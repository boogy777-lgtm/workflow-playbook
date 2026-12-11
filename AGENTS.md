# Distribution policy

```text
Repo := this source checkout
Runtime := tracked files under workflow/ at one resolved commit
InstallSet := {
  AGENTS.md
  PLAYBOOK.md
  instructions-template.md
  protocols/lifecycle.md
  protocols/recovery.md
  protocols/security.md
  .env.example
  .gitignore
  .gitattributes
  checks/README.md
  checks/betterleaks-extra.toml
  checks/run-secret-check.ps1
  checks/run-secret-check.sh
}
install/update ⇒ Gate(user-approved destination); resolve commit;
  fetch only InstallSet from Runtime into temporary staging;
  verify exact paths; install relative to destination root;
  merge existing AGENTS.md/.gitignore/.gitattributes/.env.example;
  preserve project policies, approved amendments, private config;
  preserve existing project state; record source repo/ref/commit
  new project ⇒ execute LOCATE using approved destination
  existing project ⇒ execute START (MIGRATE if applicable)
conflict ⇒ ask; pause affected writes
F(copy source README/docs/.git/root metadata/unknown files)
F(copy .env/scan-private.toml/LAST_STATE/HANDOFF/todo from source)
F(overwrite existing project memory or secret values)
repo_maintenance ⇒ modify authorized source scope only; STOP at requested scope
F(unsolicited optimization)
```
