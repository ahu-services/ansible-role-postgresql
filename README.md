Ansible Role: PostgreSQL
=========

[![CI](https://github.com/ahu-services/ansible-role-postgresql/workflows/CI/badge.svg?event=push)](https://github.com/ahu-services/ansible-role-postgresql/actions?query=workflow%3ACI)

Installs and configures PostgreSQL Server 14-18 on EL8/EL9 servers and upgrades existing clusters to a new major version (`pg_upgrade`).

Role Variables
--------------

This role uses the original sources from postgresql.org instead of the OS source to install PostgreSQL Server versions.
The setup is only tested on RockyLinux 8 and 9, but should also work on any other EL8/9 as well with other PostgreSQL Server version. 
Following OS and PostgreSQL versions have been verified:

|OS|OS Version|PostgreSQL Version|Status|
|--|---------:|-----------------:|:------:|
|Rocky Linux|8|14.19|:white_check_mark:|
|Rocky Linux|9|14.19|:white_check_mark:|
|Rocky Linux|8|15.14|:white_check_mark:|
|Rocky Linux|9|15.14|:white_check_mark:|
|Rocky Linux|8|16.10|:white_check_mark:|
|Rocky Linux|9|16.10|:white_check_mark:|
|Rocky Linux|8|17.6|:white_check_mark:|
|Rocky Linux|9|17.6|:white_check_mark:|

By default the role preloads the `pg_stat_statements` extension and installs it in the `postgres` database. Adjust or extend this behavior with `postgresql_required_shared_preload_libraries` and `postgresql_extensions`:

```
postgresql_required_shared_preload_libraries:
  - pg_stat_statements

postgresql_extensions:
  - name: pg_stat_statements
    db: postgres
    state: present
```

Versions
--------

`postgresql_version` takes a major (`"17"`, the default) or major.minor (`"17.12"`):

- Major only: installs `postgresql17-server` and `-contrib` in the newest version the repository has when they are missing; later minor updates are left to the patch process.
- Major.minor: pins the packages exactly (`postgresql17-server-17.12`). If a newer minor of that major is installed, the role stops instead of trying a downgrade; `postgresql_allow_downgrade: true` allows it.
- `postgresql_package_release` is empty by default. PGDG builds carry the OS minor in the release (`1PGDG.rhel9.9`), so a fixed release breaks with the next OS minor update; set it only to pin a build.
- `postgresql_pgdg_retired_majors` (default 12, 13, 14): majors whose repository PGDG has removed. The role disables their entries in `postgresql_pgdg_repo_file`, otherwise every dnf call on the host fails. Installed packages stay; new packages of these majors are no longer available.
- A change to `pg_hba.conf` reloads PostgreSQL, `listen_addresses` and `shared_preload_libraries` restart it.

Major upgrade
-------------

The role looks for clusters below `postgresql_upgrade_search_root` (`/var/lib/pgsql/<major>/data`). If `postgresql_version` names a newer major than the newest existing cluster and that major has no cluster yet:

- default: the role stops with a message (before, it would have created a second, empty cluster);
- `postgresql_upgrade_allow: true`: the role migrates with `pg_upgrade`:
  1. refreshes the PGDG repository package, installs the new major next to the old one;
  2. reads encoding, locale, checksum setting, port and the settings from the configuration files of the running old cluster;
  3. checks free space (copy mode: old cluster + 10 %), optionally writes a `pg_dumpall` to `postgresql_upgrade_dump_dir`;
  4. `initdb` of the new cluster with the same encoding, locale and checksum setting, `pg_upgrade --check` against the running old cluster;
  5. stops the old cluster, runs `pg_upgrade` (copy, or hard links with `postgresql_upgrade_link: true`), copies `pg_hba.conf` and `pg_ident.conf`;
  6. starts and enables the new cluster, disables the old one, carries the old settings over with `ALTER SYSTEM` (only names the new major knows, without `postgresql_upgrade_carry_exclude`; the others are listed), restarts if needed;
  7. `vacuumdb --all --analyze-in-stages`, `update_extensions.sql` if pg_upgrade wrote one, marker file `ansible_upgraded_from` in the new data directory;
  8. then the role continues as usual (pg_hba from the inventory, users, databases, extensions).

If anything fails before the new cluster starts, the role rolls back: it removes the new data directory, renames `pg_control.old` back (link mode) and starts the old cluster again. The old cluster and its packages are never removed; delete them after acceptance (`delete_old_cluster.sh` in `postgresql_upgrade_work_dir`). In link mode the old cluster cannot be used once the new one has started: take a backup first.

In check mode the role reports the planned upgrade and skips the rest of the role for that host.

| Variable | Default | |
|--|--|--|
| `postgresql_upgrade_allow` | `false` | allow the major upgrade |
| `postgresql_upgrade_link` | `false` | `pg_upgrade --link` |
| `postgresql_upgrade_jobs` | vCPUs | `--jobs` for pg_upgrade and vacuumdb |
| `postgresql_upgrade_carry_settings` | `true` | carry settings from the old configuration files over |
| `postgresql_upgrade_dump_dir` | `""` | `pg_dumpall` target before the upgrade |
| `postgresql_upgrade_analyze` | `true` | vacuumdb analyze afterwards |
| `postgresql_upgrade_timeout` | `86400` | seconds for pg_dumpall, pg_upgrade and vacuumdb each |
| `postgresql_upgrade_initdb_options` | `""` | initdb options instead of the derived ones (needed for ICU clusters) |

Only clusters in the PGDG layout are detected; the application using the database decides whether the new major is supported (check its release notes first).


Passwords in the output
-----------------------

The tasks for `postgresql_users` and `postgresql_databases` run with `no_log`, because Ansible prints every item of a loop with its password. To look into an error, set `postgresql_no_log: false` for one run and do not share the output.

Dependencies
------------

collections:
  - community.postgresql

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: database
      vars:
        postgresql_version: "17"
        postgresql_databases:
          - name: foobar # required; the rest are optional
            owner: barfoo
        postgresql_users:
          - name: barfoo # required; the rest are optional
            password: secret
            db: foobar
        postgresql_hba_entries:
          - {type: local, database: all, user: postgres, auth_method: trust}
          - {type: local, database: all, user: all, auth_method: "{{ postgresql_auth_method }}"}
          - {type: host, database: all, user: all, address: '127.0.0.1/32', auth_method: "{{ postgresql_auth_method }}"}
          - {type: host, database: all, user: all, address: '::1/128', auth_method: "{{ postgresql_auth_method }}"}        
          - {type: host, database: foobar, user: barfoo, address: all, auth_method: "{{ postgresql_auth_method }}"}
      tasks:
        - name: Setup PostgreSQL Server
          ansible.builtin.include_role:
            name: "ahu_services.postgresql"

License
-------

MIT

Author Information
------------------

This role was created in 2023 by [Andreas Hubert](https://ahu.services)
