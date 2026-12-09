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

This is how the pieces connect. Machines are named by their job, not their real names. The three numbered paths are colored: **blue** opens a club site, **orange** joins the VPN, **green** is your traffic once you are on the VPN.

{{< mermaid >}}
flowchart LR
    you(["Your laptop or phone"])

    subgraph internet["The internet"]
        cf["Cloudflare<br/>DNS + tunnel"]
        relay["Tailscale relays<br/>(only if a direct path fails)"]
        wiki["FAU web server<br/>this wiki"]
    end

    subgraph lab["Club lab network"]
        router["Border router<br/>lets in HTTPS only"]

        subgraph cluster["Proxmox cluster"]
            subgraph edgevm["Edge VM (NixOS)"]
                tunnel["Tunnel connector<br/>dials out to Cloudflare"]
                caddy["Caddy<br/>HTTPS front door"]
                hs["Headscale<br/>VPN control server"]
                dns["Club DNS<br/>club names for VPN users"]
                gw["VPN gateway<br/>route into the ranges"]
            end
            idp["Identity VM<br/>Authentik: your club account"]
            svc["Services VM (NixOS)<br/>Gitea and officer tools"]
            ranges["Practice ranges<br/>VMs you may attack"]
            scorer["Scorers"]
        end
    end

    you -->|"read the wiki"| wiki
    you -->|"1 open a club site"| cf
    cf ==>|"through the tunnel"| tunnel
    tunnel --> caddy
    caddy --> svc
    caddy --> idp
    caddy --> scorer
    svc -.->|"who is this?"| idp

    you -->|"2 join the VPN"| router
    router --> caddy
    caddy --> hs
    hs -.->|"sign in"| idp

    you <==>|"3 encrypted VPN tunnel"| gw
    you -.-> relay -.-> gw
    you -.->|"club names"| dns
    gw --> ranges
    ranges -.- scorer
    linkStyle 1,2,3,4,7 stroke:#1E90FF,stroke-width:2px
    linkStyle 8,9,10,11 stroke:#FF8C00,stroke-width:2px
    linkStyle 12,13,14,15,16 stroke:#00B83A,stroke-width:2px
{{< /mermaid >}}

### Follow a request

**1. Opening a club site, like Gitea (blue).** Your browser asks Cloudflare for the name. Cloudflare does not connect to the lab: the lab's tunnel connector already holds an outbound connection open to Cloudflare, and your request comes back down that connection. Caddy, the front door on the edge VM, picks the right service by name. The service sends you to the identity VM to sign in, then trusts the answer. No port is open on the lab's router for this path.

**2. Joining the VPN (orange).** The Tailscale app talks to Headscale, the VPN control server. This is the one path that comes straight in: the border router forwards HTTPS to the edge VM, and Caddy passes only the VPN's own requests through. Headscale sends you to the same club sign-in. Once you are in, it hands your device the network map: which devices exist, their keys, and which routes you may use.

**3. Reaching a range (green).** Your device now builds an encrypted WireGuard tunnel straight to the VPN gateway on the edge VM. If a firewall blocks a direct path, the traffic goes through a Tailscale relay instead; the relay only passes encrypted packets and cannot read them. The gateway routes you into the practice range network. Club names resolve through the club DNS, and only for club names. The rest of your traffic never touches the VPN.

**What is not on the map.** The officer tools, the management side of the cluster and anything you are not allowed to touch. The VPN's access rules decide what your device can reach; seeing a machine on the network does not make it a target. See the [rules of engagement](/lab/#rules-of-engagement).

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
