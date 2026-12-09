+++
title = "How a Lab Works"
weight = 5
description = "Why the club runs a lab, and the three layers every lab is built from: hardware, network, targets."
icon = "fa-solid fa-server"
aliases = ["/lab/"]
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
## What a Lab Actually Is

A lab is not one VM you spin up and poke at. It is three layers stacked on
top of each other, and each layer depends on the one below it.

### The Hardware Layer

Somewhere, real hardware has to run the virtual machines. A **hypervisor**
is the software that turns one physical machine into several virtual ones.
Running it on dedicated servers, instead of everyone's personal laptop,
is what makes a *shared* lab possible in the first place. The club's lab
runs Proxmox. See [Proxmox](/infra/proxmox/) for how that works.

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
[Building an End-to-End Range](/infra/building-a-range/).

---

## Where to Go Next

Read these in order: [Proxmox](/infra/proxmox/) is the box the lab runs on,
[Building an End-to-End Range](/infra/building-a-range/) is what you build on
top of it, and [Ranges](/infra/ranges/) is what the club has built.

If you want to help build ranges or run the lab, show up and ask questions.
See [Projects & Guides](/projects/) for how to get involved.
