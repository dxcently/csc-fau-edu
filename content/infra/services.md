+++
title = "Club Services"
weight = 3
description = "Every member-facing club service: what it is, who can use it, and how you sign in."
icon = "fa-solid fa-cubes"
+++

Every service here uses your **club account**. You sign in once at the club
sign-in page, and each service trusts that sign-in. A new account opens
nothing until an officer approves it. See [Account](/infra/account/).

| Service | What it is | Who can use it | How you sign in |
| ------- | ---------- | -------------- | --------------- |
| [Gitea](https://git.minerva-csc.club) | The club's own git server: repos, issues, member projects | Members and officers | Club account |
| [Account page](https://auth.minerva-csc.club/if/user/) | Your password, two-factor sign-in, security keys, and profile | Everyone with an account | Club account |
| Scorers | The scoreboards for club events and competitions | Everyone at an event | Club account |
| [VPN](/infra/vpn/) | A private connection to the practice ranges | Members and officers | Club account, in the Tailscale app |
| [Portal](/portal/) | A list of every service, with links | Anyone | No sign-in |

---

## Gitea

Gitea is the club's own git server at `git.minerva-csc.club`. It holds the
club's repositories, range files, challenge sources, and member projects. It
also keeps read-only mirrors of some outside public repositories.

You must sign in to see anything. The only way in is the **authentik**
button on the sign-in page, which uses your club account. There is no separate Gitea
password and no Gitea sign-up form. Your first sign-in creates your Gitea user
with the same username as your club account.

Cloning:

- **Over HTTPS** works from anywhere. Very large pushes over HTTPS can fail,
  because the tunnel caps the size of one request.
- **Over SSH** works only while you are connected to the club VPN. Add your
  public key under **Settings > SSH / GPG Keys** first. The SSH user is always
  `git`.

Gitea Actions (automated jobs, like GitHub Actions) is off on new
repositories. Ask an officer to turn it on for a repository.

---

## Account Page

The account page at `auth.minerva-csc.club/if/user/` is where you manage your
club account. Change your password, set up two-factor sign-in, add a security
key, and edit your profile here.

Your username is permanent. You cannot change it after sign-up, so pick it
with care.

---

## Scorers

A scorer is the scoreboard for a club event or competition. Each practice
range has its own scorer.

Scorers are open during events. You sign in with your club account. Officers
are scorer admins.

---

## VPN

The VPN connects your device to the practice ranges. You use the normal
Tailscale app, pointed at the club's own server, `vpn.minerva-csc.club`, and
sign in with your club account. Members reach the practice ranges and the club
sites. See [VPN](/infra/vpn/) for setup.

---

## The Portal and the Club Home Page

There are two places that list the services:

- **The [portal](/portal/) on this wiki** lists every service with who can use
  it. It is public and needs no sign-in.
- **The club home page** at `minerva-csc.club` shows only the tools your
  account can use, after you sign in. A new account that is not yet approved
  sees a "waiting for approval" note instead.

Hiding a link is only a convenience. Every service checks your access itself.

---

## Coming Soon

- **Range machines in your browser.** People on an event team will open their
  team's range machines (SSH and remote desktop) in a browser. This is not live
  yet.

---

## Officer Tools

Officers also have a dashboard and officer access to the range cluster. These
are not open to members. See the [Officer Runbook](/infra/officers/).
