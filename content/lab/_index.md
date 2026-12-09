+++
title = "Club Lab"
weight = 40
description = "The club's Proxmox cluster: practice ranges members can attack over the club VPN, competition ranges, and the rules for using them."
icon = "fa-solid fa-server"
+++

The club runs a shared lab for members to practice on.

Here is why that matters: if you want to practice attacking something, you
either use a public platform or you go looking for a target on your own. The
second option is how people end up somewhere they should not be, even by
accident. A club lab fixes that — it is a set of machines that exists
specifically so you are allowed to attack it. No permission-seeking, no
wondering if this is okay. It is the point of the thing.

That is the entire idea: a safe, shared, explicitly-in-scope target, so
nobody practices on something they should not touch.

---

## What Runs Today

**A Proxmox cluster.** The lab is a cluster of dedicated servers running
Proxmox, a bare-metal hypervisor. It hosts the ranges and the services that
keep the club's infrastructure running. See [Proxmox](./proxmox) for what
that means.

**Practice ranges.** Standing ranges that approved members can reach over
the club VPN, with their own tools. Some of them are scored, the same way a
competition is. If one breaks, officers can roll it back to a known-good
snapshot.

**Competition ranges.** Ranges built for an event, one isolated range per
team. They are still being designed; the plan is on the
[Ranges](./ranges) page.

**Melete.** The club's automation and agent harness, used by officers. One
of its jobs is routine range work — checking a range's status, powering
machines, rolling back to a snapshot, deploying a range. Anything that
changes a range waits for an officer to approve it first.

For how the lab, the club accounts and the VPN fit together, see
[Infrastructure](/infra/).

---

## Getting Access

You need two things:

1. **An approved club account.** An `@fau.edu` address is approved as soon
   as you confirm your email; any other address waits for an officer. Until
   then the account opens nothing. See [Club Account](/infra/account/).
2. **The club VPN.** Sign in to it with that same account. Once you are
   connected, the practice range is reachable from your own machine. See
   [VPN](/infra/vpn/).

---

## Rules of Engagement

The lab only works if everyone stays inside it.

- **Only attack what is in scope.** The practice range you were given, or
  the range for the event you are in. Nothing else.
- **Reachable is not the same as in scope.** Being able to connect to a
  machine over the VPN does not make it a target. The servers that run the
  lab, the VPN, the club's websites and other members' machines are never in
  scope.
- **Scope is announced, not guessed.** Officers announce what is in scope
  for each range and each event, in the club Discord or in the event brief.
  If you have not been told a machine is in scope, it is not.
- **Unsure? Stop and ask.** Ask an officer before you touch it, not after.

If you find you can reach something you should not, stop there and tell an
officer. That is a useful report, not a mistake.

---

## What a Lab Actually Is

A lab is not one VM you spin up and poke at. It is three layers stacked on
top of each other, and each layer depends on the one below it.

### The Hardware Layer

Somewhere, real hardware has to run the virtual machines. A **hypervisor**
is the software that turns one physical machine into several virtual ones.
Running it on dedicated servers, instead of everyone's personal laptop,
is what makes a *shared* lab possible in the first place. The club's lab
runs Proxmox. See [Proxmox](./proxmox) for how that works.

### The Network Layer

Every machine in the lab needs a network to talk on. That network must stay
separate from the FAU campus network — a lab is where you are allowed to
attack things, and that permission does not extend one inch past the lab's
own network boundary. Both pages below cover how this isolation is built,
because it matters at every layer.

### The Target Layer

One VM is a target. A **range** is several VMs wired together so they
behave like a small, real network — a domain controller, some clients, a
server, somewhere to attack from. This is the part that turns "a VM you can
poke at" into something worth practicing on. See
[Building an End-to-End Range](./building-a-range).

---

## The Pages Here

- **[Proxmox](./proxmox)** — the hypervisor that runs the lab's hardware
  layer. VMs vs. containers, storage and snapshots, and the isolated
  networking a shared lab needs.
- **[Building an End-to-End Range](./building-a-range)** — how you take a
  pile of VMs on that hypervisor and wire them into one environment that
  behaves like a real target network.
- **[Ranges](./ranges)** — the ranges the club actually runs, how members
  use them, and how to report a problem.

Read them in that order. The first page is the box the lab runs on. The
second is what you build on top of it. The third is what the club has
built.

---

If you want to help build ranges or run the lab, this is a good place to
show up and ask questions. See [Projects & Guides](/projects/) for how to
get involved.

---

{{< section-grid >}}
