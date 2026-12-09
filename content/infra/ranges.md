+++
title = "Ranges"
weight = 4
description = "The ranges the club runs: how to get access, the rules of engagement, practice and competition ranges, and how to report a problem."
icon = "fa-solid fa-crosshairs"
aliases = ["/lab/ranges/"]
+++

[Building an End-to-End Range](/infra/building-a-range/) explains what a range is
in general. This page is about the ones the club actually runs on its
[Proxmox](/infra/proxmox/) cluster: who they are for, how you get to them, and
what to do when something goes wrong.

There are two kinds, and they exist for different reasons. A practice range
is there all the time, so you can work at your own pace. A competition
range exists for one event, so every team gets the same fair start.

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

## 1. Practice Ranges

A practice range is a standing range for members. It is there between
events, and you do not need to book it.

- **Who:** any member with an approved club account.
- **How you reach it:** over the club VPN, from your own machine, with your
  own tools. See [Club Account](/infra/account/) and [VPN](/infra/vpn/).
- **Scored:** some practice ranges run with a scoring system, the same way
  a competition does, so practice feels like the real thing.
- **Resets:** breaking things is the point. When a range is broken badly
  enough that it is no longer useful, officers can roll its machines back to
  a known-good snapshot — the same idea the
  [Proxmox](/infra/proxmox/#3-storage-and-snapshots) page explains.

Your VPN access gives you the practice range, not the machines that run the
lab. Only attack what you have been told is in scope; see [Rules of Engagement](#rules-of-engagement) above.

---

## 2. Competition Ranges

A competition range is built for one event and torn down after it. These
are still being designed; nothing below is final, and it will change as the
club runs its first events on them.

The plan:

- **One isolated range per team.** Each team gets its own copy of the
  range. Teams are kept apart by design, so one team's traffic never reaches
  another's.
- **One sign-in.** Competitors sign in with their club account and can reach
  exactly their own team's machines — no more.
- **Two ways in.** Directly over the club VPN with your own tools, or in a
  browser as a fallback for when your laptop's VPN or tools fail on the day.
- **Setup and teardown in one step.** An officer stands up every team's
  range with one command, and removes it the same way, so nothing is
  configured by hand and nothing is left behind.
- **Access ends with the event.** When the event is over, competitors' access
  to its range is removed.
- **Organisers do not compete.** Anyone who can see an event's answer keys
  or scoring setup does not compete in that event, whatever their role in
  the club.

---

## 3. How Ranges Are Run

Ranges are built from **templates** — clean, pre-built machines that new
range VMs are cloned from (see [Proxmox](/infra/proxmox/#5-templates-and-cloning)).
The cluster runs **Ludus**, an open-source tool that builds ranges on
Proxmox: it clones the machines from templates and sets up their networks,
so a range is rebuilt by a tool instead of by hand.

Officers manage the ranges: powering machines on and off and rolling them
back to snapshots. Routine range work can also go through **Melete**, the
club's automation harness. It can check on, power, roll back and deploy
ranges, but every change it would make waits for an officer to approve it
first.

---

## 4. Reporting a Problem

Tell an officer. The club Discord is the quickest way.

Say which range, what you were doing, and what you saw. "The web server on
the practice range stopped answering about an hour ago" gets fixed faster
than "the range is down."

Report these:

- **The range is broken** — a machine is down, a service that should be
  there is gone, or the range is in a state that is no longer useful. An
  officer can roll it back.
- **You can reach something you should not.** Stop there. Do not look
  around to see how far it goes. Tell an officer what you could reach and
  how. That is the kind of report the lab needs, not a mistake on your part.
- **You cannot connect at all.** Check the [VPN](/infra/vpn/) page first,
  then ask.
