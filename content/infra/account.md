+++
title = "Your Club Account"
weight = 1
description = "One sign-in for the club services: signing up, approval, passwords, multi-factor sign-in, and what to do when something goes wrong."
icon = "fa-solid fa-user"
+++

Your club account is one sign-in for the club's own services. It runs on Authentik at [auth.minerva-csc.club](https://auth.minerva-csc.club/login/). You sign in there once, and the services your account may use open from there.

The account is free. It is not your FAU student account. You do not need it to read this wiki.

## Sign up

1. Open [Join](/new/join/) and select **Sign up**. The sign-up page is titled "Join the FAU Cyber Security Club".
2. Complete the captcha check at the top of the page.
3. Pick a **username**: 2 to 32 characters, using lowercase letters, digits, dot, underscore and hyphen. You cannot change it later, so choose carefully.
4. Enter your **email address**. Use your `@fau.edu` address if you have one.
5. Pick a **password** of at least 12 characters and type it twice. Passwords that appear in known breaches or are easy to guess are refused.
6. Read the privacy box and tick **I have read the privacy notice**. The full notice is on the [privacy page](/new/join/privacy/).
7. Submit the form.

The club then sends you an email with the subject **Confirm your FAU Cyber Security Club account**.

8. Open the email and select the link in it. The link works once, for 30 minutes.

Selecting the link confirms that the address is yours and turns the account on. You are then signed in.

## Approval

What happens after you confirm depends on your email address.

| Your email | Your account |
| ---------- | ------------ |
| `@fau.edu` | Approved as soon as you confirm. The member services open right away. |
| Anything else | Pending. An officer approves it, usually within a few days. |

A pending account can sign in, but it opens no club service. Your account page will look empty until an officer approves you. Once approved, you get the member services, such as the club code repos on [Gitea](https://git.minerva-csc.club).

If you did not sign up and got the email anyway, ignore it. Without the confirmation, the account stays inactive.

## Forgot your password

1. Go to the [sign-in page](https://auth.minerva-csc.club/login/) and select **Forgot password?**.
2. Complete the captcha check.
3. Enter your email address or your username.
4. Open the email with the subject **FAU Cyber Security Club password reset** and select the link. It expires after 15 minutes.
5. Choose a new password. The same rules apply as at sign-up.

The reset does not sign you in. Go back to the sign-in page and sign in with the new password, plus your second factor if you have set one up.

## Change your password or add multi-factor sign-in

Both are on your account page: [auth.minerva-csc.club/if/user/](https://auth.minerva-csc.club/if/user/). Sign in first.

Multi-factor sign-in means you need a second thing besides your password, such as a code from an authenticator app or a security key. It is not required for members today, but it is recommended. Set it up from the account page.

## Troubleshooting

### The confirmation email did not arrive

1. Check your spam or junk folder.
2. Wait a few minutes. Mail can be slow.
3. Remember the link expires 30 minutes after you submit the form.
4. Still nothing? Ask in the [club Discord](http://discord.gg/2Yun8WAUuy).

### The link says it expired or was already used

The link works once and only for 30 minutes. An account that was never confirmed is deleted after a while. After that you can sign up again with the same username and address. If you do not want to wait, ask an officer in the [club Discord](http://discord.gg/2Yun8WAUuy).

### You see an error after selecting the link

Go to the [sign-in page](https://auth.minerva-csc.club/login/) and sign in. If that works, your email is confirmed. If it does not, ask in the [club Discord](http://discord.gg/2Yun8WAUuy) and say what the error message said.

### You signed in but cannot open anything

Your account is probably still pending. See [Approval](#approval). If you used an `@fau.edu` address and still see nothing, ask in Discord.

## For officers

### Noticing new sign-ups

Check the [admin interface](https://auth.minerva-csc.club/if/admin/): **Directory > Users**. A pending user is active, has the path `users/pending`, and is in no group. (Automatic announcements in the officers' Discord channel are planned but not running yet.)

An `.edu` address only proves that someone controls a mailbox at that school.
`@fau.edu` sign-ups are approved automatically when the email is confirmed. They do not wait for you.

### Approving someone

In the [admin interface](https://auth.minerva-csc.club/if/admin/):

1. Open **Directory > Users** and select the username.
2. Open the **Groups** tab and select **Add to existing group**.
3. Choose `csc-members` and select **Add**.
4. Select **Edit** on the user. Set **Path** to `users`, and in the attributes change the sign-up status from `pending` to `approved`.

Step 3 is what opens the member services. Step 4 is bookkeeping, so the account no longer shows up as pending. Only approve accounts that have confirmed their email (they show as active). Approval means `csc-members` only; never add a new sign-up to an officer or admin group this way.

### Rejecting someone

**Directory > Users**, tick the user, **Delete**.

### Someone used the wrong address

- **They made a typo.** The account can never be confirmed. It is deleted automatically after a while. To let them sign up again right away, delete it yourself (**Directory > Users**, tick the user, **Delete**). That frees the username and the address.
- **They confirmed a personal address but have an `@fau.edu` one.** You can approve the account as it is. Or delete it and ask them to sign up again with the `@fau.edu` address, which is then approved automatically.
