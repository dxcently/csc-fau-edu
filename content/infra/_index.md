+++
title = "Club Infrastructure"
weight = 45
description = "How the club's own servers fit together: one club account, the websites, the VPN, and the practice ranges."
icon = "fa-solid fa-network-wired"
+++

The club runs its own small set of servers. This section explains what they
are, how you reach them, and how they connect. It does not cover setup on your
own machine in depth; the pages linked at the bottom do that.

---

## One Account for Everything

You get one **club account**. It signs you in to every club service: Gitea,
the scorers, the VPN, and your account page.

The account lives on **Authentik**, an open-source identity server. When a
service needs to know who you are, it sends you to the club sign-in page at
`auth.minerva-csc.club`. You sign in there once, and the service trusts the
answer. No club service keeps its own separate password for you.

A new account opens nothing until it is approved. After approval you are a
**member**. Officers and admins hold more access on the same account. See
[Account](/infra/account/) for how to sign up.

---

## The Websites

**This wiki** (`csc.fau.edu`) runs on its own server at FAU, separate from
the club's other machines. It is built with Hugo from a public git repository.
Anyone can read it.

**The club services** live under `minerva-csc.club`: the sign-in page, Gitea,
the scorers, and a signed-in home page that shows the tools your account can
use. The [portal](/portal/) on this wiki lists the same services, with who can
use each one.

---

## How Traffic Gets In

The club services are not exposed straight to the internet. A **Cloudflare
tunnel** carries them instead. A program on the club's edge server opens an
outbound connection to Cloudflare, and Cloudflare sends website visits back
down that connection. Nothing on the club side waits for connections from the
internet for these sites.

The edge server then hands each request to the right service. Some services
check your sign-in at the edge before you get through. Others, like Gitea, do
the sign-in check themselves through the club account.

The one exception is the **VPN control server** at `vpn.minerva-csc.club`.
The VPN software does not work through Cloudflare's proxy, so this one name is
reachable directly. It is the only club service reachable that way.

---

## The VPN

The club VPN is a private network for members. It uses **Headscale**, a
self-hosted, open-source version of the Tailscale control server. You install
the normal **Tailscale** app on your device and point it at the club's server
instead of Tailscale's own.

You sign in to the VPN with your club account. Once connected, you can reach
the practice ranges. Only traffic for club networks goes through the VPN. The
rest of your traffic goes the way it did before. See [VPN](/infra/vpn/) for
setup.

---

## The Ranges

The practice ranges run on a **Proxmox** cluster: several physical servers
that run many virtual machines. A **range** is a group of those VMs wired into
a small network you are allowed to attack. Each practice range has its own
scorer. See [Club Lab](/lab/) for what a range is and how one is built.

Members reach the practice ranges over the VPN. Officers have extra access to
manage range machines, such as opening a console or rolling a machine back to
a snapshot.

---

## The Big Picture

{{< mermaid >}}
flowchart TD
    you([You]) -->|"browser"| cf["Cloudflare tunnel"]
    cf --> edge["Edge server<br/>HTTPS front door"]
    edge --> idp["Identity server<br/>club sign-in"]
    edge --> svc["Club services<br/>Gitea, scorers, account page"]
    svc -. "who is this?" .-> idp
    you -->|"Tailscale app"| vpn["VPN control server<br/>on the edge server"]
    vpn -. "sign in" .-> idp
    vpn --> ranges["Practice ranges<br/>hypervisor cluster"]
{{< /mermaid >}}

---

## Config Lives in Git

The club's edge server and service server run **NixOS**, a Linux
distribution where the whole system is described in configuration files.
Those files live in a private git repository, together with the scripts that
set up the other parts. A change to a server is a change to that repository:
it is committed, reviewed, and then deployed by a script. See the [Officer Runbook](/infra/officers/) for how that
works.

---

## Pages in This Section

{{< section-grid >}}

The lab and its ranges have their own section: [Club Lab](/lab/).
