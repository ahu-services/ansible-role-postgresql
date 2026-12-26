# ahu_services.postgresql: Ansible role

Rules for people and agents. What the role does and its variables: [README.md](README.md).

## Hard rules

- **This repository is public.** No customer names, host names, addresses or database sizes, neither in files nor
  in commits, branch names or pull requests. Describe the case in general terms.
- **Check mode changes nothing.** No `pg_upgrade`, no `initdb`, no restart with `--check`. `check_mode: false`
  only on tasks that read.
- **Never delete the data directory of an existing cluster.** That is a manual step after acceptance.
- **A major upgrade is never a side effect.** It needs its own switch in the inventory, off by default.
- **Every tag starts an import into Ansible Galaxy,** and so does a published GitHub release. Do either only
  after an explicit go for that version.
- **Keep it simple.** Plain tasks and variables, no templating that has to be decoded.
- **No secrets,** neither in files nor in the output. Every task you add or change that handles passwords sets
  `no_log`, also when it loops over `postgresql_users`: the loop prints the whole item.

## Changes

- Several productive environments use this role, not all of them pin a version. A changed default or a new restart
  of PostgreSQL reaches them with the next run: say so in the pull request and in the README.
- Supported are Enterprise Linux 8 and 9 with the packages from postgresql.org. PostgreSQL removes the repository
  of a major some time after its end of life, a new installation of it then fails.
- The upgrade between majors is on the branch `feat/major-upgrade` and not released yet. Check there before
  you build something similar on `main`.
- Run ansible-lint and `molecule test` (Docker) before every push, the workflow runs both.
- Documentation, comments and commits in English, conventional commits, one topic per pull request.

## Where to read

| Topic | File |
|---|---|
| Variables, tested versions, example playbook | [README.md](README.md) |
| All defaults | [defaults/main.yml](defaults/main.yml) |
| Test scenario | [molecule/default/](molecule/default/) |
