+++
title = "Officer Runbook"
weight = 9
description = "For officers: where the infrastructure config lives, how a change gets deployed, backups, and who to ask."
icon = "fa-solid fa-screwdriver-wrench"
+++

This page is for club officers. It explains how the infrastructure is run at a
high level. The exact commands live in the infrastructure repository, not
here.

---

## Access Levels

Access comes from groups on the club account. There are three levels, and each
one includes the one below it:

| Level | What it opens |
| ----- | ------------- |
| Member | Gitea, the VPN, the practice ranges |
| Officer | Everything a member has, plus the officer dashboard, officer access to the range cluster, and scorer admin |
| Admin | Everything an officer has, plus admin rights on the sign-in server, the hypervisor cluster, and the VPN, and the right to deploy |

The account groups are the one place where access is granted. Other services
read your groups when you sign in. If you change what someone can do, change
their group first. The VPN also keeps its own list of officers; see
[VPN: for officers](/infra/vpn/#for-officers).

---

## Common Officer Tasks

- **Approve a new member.** See [Account: for officers](/infra/account/#for-officers).
- **VPN tasks.** See [VPN: for officers](/infra/vpn/#for-officers).
- **Turn on Gitea Actions for a repository.** Actions is off on new
  repositories. An officer turns it on per repository.
- **Range machines.** On the range cluster, officers can power range machines
  on and off, open a console, and roll a machine back to an existing snapshot.
  Officers cannot create, delete, or clone machines.

---

## Where the Config Lives

All infrastructure config lives in one **private git repository**. It holds:

- the **NixOS** configuration for the club's edge server and service server,
- the scripts that set up the parts that are not NixOS, such as the sign-in
  server and the hypervisor cluster,
- the docs and runbooks for each part.

Secrets are stored in the same repository, but only in encrypted form.
Plaintext secrets never go into git.

NixOS describes a whole machine in configuration files. You do not log in and
edit a server by hand. You change the files, and a deploy makes the server
match them.

---

## How a Change Gets Made

1. **Branch.** One branch and one pull request per change. Nobody pushes
   straight to the main branch.
2. **Review.** Another person reads the change before it merges.
3. **Deploy.** A person runs the deploy script for that part. AI tools may
   draft a change, but a person always runs the final step.

New features often land **switched off**. A setting in the config keeps the
feature off, so other deploys to the same server leave it alone. A separate,
small commit turns it on when it is ready.

---

## How a Deploy Works

Each deploy script follows the same pattern:

1. **Prechecks.** It checks that what the change needs is in place, such as
   the secrets it depends on.
2. **Build.** It builds the new system configuration before touching the
   server.
3. **Guard checks.** It compares the new config with the running one for the
   parts that must not change by accident, such as the web front door. Any
   difference it did not expect stops the deploy. There is no override.
4. **Switch.** It switches the server to the new configuration.
5. **Post-checks.** It checks that the services came back and answer
   correctly.
6. **Rollback info.** It prints the exact previous version of the system.

**Rollback** uses NixOS **generations**. Every switch keeps the previous
system as a numbered generation. If a deploy goes wrong, you switch back to
the generation the script printed. Nothing has to be rebuilt.

---

## Backups

- **Whole servers.** The management servers are backed up nightly as full VM
  backups to the club's backup server.
- **Gitea.** Gitea also dumps its database and repositories every day.
- **VPN server.** The VPN control server backs up its database every day.

If you need something restored, ask the infra lead. Do not try a restore on a
live server on your own.

---

## Who to Ask

- **The infra lead** for anything about servers, deploys, or backups.
- **An admin** for account group changes and VPN changes.
- **Any officer** for questions from members about accounts or access.

If you are not sure whether a change is safe, ask before you deploy it.
