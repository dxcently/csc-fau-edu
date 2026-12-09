+++
title = "Club VPN"
weight = 2
description = "Join the club VPN with Tailscale: who can join, setup on every platform, and what to do when it breaks."
icon = "fa-solid fa-shield-halved"
+++

The club VPN is a private network run by the club. It lets you reach the member
practice ranges and the club sites from anywhere.

It only carries club traffic. Your other traffic, and your normal DNS for everything
outside the club, go the way they did before.

The VPN uses the free Tailscale app, pointed at the club's own server instead of
Tailscale's. You sign in with your club account.

## Who can join

Anyone with an **approved** club account. Officers and admins use the same steps.

A new account that is still pending cannot join. The sign-in ends on an "access denied"
page and no device is added. If you don't have an account yet, [sign up here](/new/join/).

## Join

1. Install Tailscale from [tailscale.com/download](https://tailscale.com/download), or
   from your phone's app store.
2. Point it at the club server, `https://vpn.minerva-csc.club`. The steps for your
   platform are below.
3. A browser page opens with the club sign-in. Sign in with your club account. When it
   says you are connected, close the browser; the app finishes on its own.
4. The app shows **Connected**.

The server address is only for the app. Opening it in a browser shows nothing. That is normal.

{{< tabs >}} {{% tab title="Windows" %}}

Install the Tailscale client, then in PowerShell or Command Prompt:

```
tailscale login --login-server https://vpn.minerva-csc.club
```

Finish the sign-in in the browser.

If the machine must stay connected when nobody is logged in, open **Preferences** from the
tray icon and tick **Run unattended**.

{{% /tab %}} {{% tab title="macOS" %}}

Install Tailscale for macOS (App Store or the standalone download). Then either:

1. Hold **Option** and click the Tailscale icon in the menu bar.
2. Open **Debug**, then under **Custom Login Server** choose **Add Account...**
3. Enter `https://vpn.minerva-csc.club` and finish the sign-in in the browser.

Or in Terminal:

```bash
tailscale login --login-server https://vpn.minerva-csc.club
```

{{% /tab %}} {{% tab title="Linux" %}}

```bash
sudo tailscale login --login-server https://vpn.minerva-csc.club --accept-routes
```

Open the URL it prints and sign in. On a fresh machine,
`sudo tailscale up --login-server https://vpn.minerva-csc.club --accept-routes` does the same.

`--accept-routes` is required on Linux to reach the practice ranges. The other apps
do this by default.

{{% /tab %}} {{% tab title="iOS" %}}

1. Install Tailscale from the App Store and open it.
2. Tap the account icon (top right), then **Log in...**
3. Tap the options menu (top right), then **Use custom coordination server**.
4. Enter `https://vpn.minerva-csc.club` and sign in.

{{% /tab %}} {{% tab title="Android" %}}

1. Install Tailscale from the Play Store or F-Droid and open it.
2. Open **Settings** (top right), then **Accounts**.
3. Tap the three-dot menu, then **Use an alternate server**.
4. Enter `https://vpn.minerva-csc.club` and sign in.

{{% /tab %}} {{< /tabs >}}

### Already using Tailscale for something else?

You don't have to log out of it. Add the club server as a second account. Tailscale keeps
both and lets you switch between them (see [Troubleshooting](#troubleshooting)).

## What you can reach

As a member, once connected:

- the member practice ranges
- the club sites, including the ones that only open on the VPN or the lab network

You still need a range's own details from an officer.
Officers and admins get more access on the same VPN.

## Device sign-ins, removing a device, leaving

**Sign-ins expire after 180 days.** When the app asks you to sign in again, run the
same login as when you joined. That is normal.

**Removing a device.** Ask an officer to remove it from the club VPN.

**Leaving the club.** Once your account is no longer an approved member, it cannot sign in
to the VPN again. Ask an officer to remove your devices.

## Troubleshooting

**"Access denied" after signing in.** Your club account has not been approved yet, so it
is in no member group. Ask an officer.

**The app can't reach the server, or the login hangs.** Your network may block the
connection. Try mobile data or a phone hotspot.

**Connected, but club names don't resolve or the ranges don't load.**

1. On Linux, check you used `--accept-routes`. If not, run `sudo tailscale set --accept-routes`.
2. Run `tailscale status`. Your device should be listed.
3. Run `tailscale dns status` to see the DNS settings the VPN gave you.
4. Still stuck? Ask in the [club Discord](http://discord.gg/2Yun8WAUuy).

**Switching back to your own Tailscale account.** In the desktop and phone apps, pick the
account from the account menu. On the command line:

```bash
tailscale switch --list          # shows your accounts
tailscale switch <account>       # switch to one of them
```

Switching is instant and needs no new sign-in. Switch back to the club account the same way.

## For officers

**Headplane** is the web admin console for the club VPN. It lives at
`headplane.minerva-csc.club`, reachable on the club LAN or over the VPN. Sign in with your
club account.

Only club admins can sign in. Everyone else is refused at sign-in. Inside Headplane, roles
are granted by the Owner on the **Users** page; an admin without a role sees nothing until
the Owner gives one.

Use it to:

- see, rename and delete devices (nodes)
- expire a device to force a re-login
- see users
- approve routes a device advertises

**Access rules do not live in Headplane.** They are in a reviewed policy file in the club's
infrastructure repo. Headplane shows the rules but cannot edit them. A change is a commit,
then a deploy.

### Promoting someone

Two edits, both needed:

1. Add the person to the right group in the club identity system (Authentik): officers or admins.
2. Add their club username to the matching list in the VPN policy file, commit, and deploy.

Demoting is the same two edits in reverse. Do both: removing the Authentik group alone does
not change the policy file. These lists are planned to be generated from Authentik later.
