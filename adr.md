# Architecture decision records

Each file records one decision: the situation, what we chose, and what it
costs us. Records are never edited after they are accepted. When a decision
changes, write a new ADR that supersedes the old one and link the two.

| #                                              | Decision                                                                                       |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| [0001](adr-0001-tenancy)                        | One database, orgs as tenants, resolved from the host                                          |
| [0002](adr-0002-schema-layout)                  | `public`/`private` schemas, declarative schema files, a single baseline                        |
| [0003](adr-0003-settings)                       | One settings table with instance → org → event precedence, secrets in Vault                    |
| [0004](adr-0004-windows-and-stages)             | Windows are the only authorization primitive; stages are derived                               |
| [0005](adr-0005-people-and-permissions)         | Event roles plus a permission matrix; judges aren't participants; teams are always the entrant |
| [0006](adr-0006-registrations)                  | One registrations table replaces imports, signups and pending users                            |
| [0007](adr-0007-judging-pipeline)               | Solutions, judgings and runs, with runner leases                                               |
| [0008](adr-0008-plugin-data)                    | Plugin tables are always installed; enablement is a setting                                    |
| [0009](adr-0009-plugins-ship-separately)        | Plugins ship separately; the repository contains none                                          |
| [0010](adr-0010-sessions)                       | Sessions: an agenda of time slots, written only through RPCs                                   |
| [0011](adr-0011-releases-and-upgrades)          | Releases are tags; instances follow tags; the baseline freezes at 2.0.0                        |
| [0012](adr-0012-plugin-distribution-and-trust)  | Plugins install from tagged releases, pinned in a lockfile, as trusted code                    |
| [0013](adr-0013-email-templates)                | Email is an instance layout plus Markdown content per kind                                     |
| [0014](adr-0014-org-limits-and-suspension)      | Per-org limits with overrides; restricted and suspended orgs                                   |
| [0015](adr-0015-operator-actions-cli-only)      | Operator actions are CLI-only; the web app reports and explains                                |
| [0016](adr-0016-check-in-in-core)               | Check-in is part of Bogey, not a plugin                                                        |
| [0017](adr-0017-runtime-instance-config)        | Instance config is read when the server starts                                                 |
| [0018](adr-0018-cli-in-the-image)               | The CLI ships inside the image                                                                 |
| [0019](adr-0019-all-in-one-compose)             | An all-in-one compose bundles the Supabase services                                            |
| [0020](adr-0020-ranking-providers)              | Other ways to rank are plugins                                                                 |
| [0021](adr-0021-email-outbox)                   | Bogey's own email goes through an outbox the app drains                                        |
| [0022](adr-0022-notifications)                  | Notifications are a core table; email is one channel                                           |
| [0023](adr-0023-lockdown-integrity)             | Lockdown is a deterrent and a record                                                           |
| [0024](adr-0024-languages)                      | Languages come from a small catalog seam and plugins                                           |
| [0025](adr-0025-operator-console)               | The operator console is a separate local app                                                   |
| [0026](adr-0026-bundled-plugins-and-team-board) | Challenges ships with Bogey; finding a team is core                                            |
| [0027](adr-0027-plugins-only-add)               | A plugin only adds to Bogey, so removing it is complete                                        |
| [0028](adr-0028-event-privacy)                  | Seeing an event is not being in it                                                             |
| [0029](adr-0029-operator-keys)                  | The keys that set the instance's trust boundary belong to the operator                         |
| [0030](adr-0030-about-for-members)              | One About, for members by default                                                              |
| [0031](adr-0031-plugin-gates)                   | Plugins can close an event to a participant                                                    |
| [0032](adr-0032-tags)                           | Tags label people, can grant permissions, and drive judging rules                              |
| [0033](adr-0033-runner-isolation)               | The runner is its own unit, with a key that can only judge and no Docker socket                |
| [0034](adr-0034-certificate-backgrounds)        | Certificate pages designed elsewhere come in as pictures, read in the browser                  |
