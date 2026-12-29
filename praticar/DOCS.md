# PratiCar

A private study app for one family. It has its own accounts, works offline on phones and keeps everyone's progress in sync through this server.

## Installation

The image is private, so Home Assistant needs a key first:

1. On GitHub, create a **personal access token (classic)** with only the `read:packages` scope, using an account that can read the image.
2. In Home Assistant, go to **Settings** > **Apps** > **App store**, select ⋮ > **Registry credentials** > **Add registry**, and enter `ghcr.io`, your GitHub user name, and the token as the password.
3. Find **PratiCar** in the store and select **Install**. If the store doesn't show it, select ⋮ > **Check for updates**.
4. On the **Configuration** tab, fill in the options below.
5. Turn on **Start on boot** and **Watchdog**, then select **Start**.

If the installation fails with "unauthorized" or "denied", the token is missing, has expired or can't read the image.

## Configuration

| Option | Default | Use |
| --- | --- | --- |
| `url` | none, required | The address people open, such as `https://study.example.com`. Links and secure cookies depend on it. |
| `cloudflare` | `false` | Turn it on only when every visitor comes through a Cloudflare tunnel. The app then reads each visitor's address from the `CF-Connecting-IP` header, so wrong passwords slow down only the person who types them. Leave it off otherwise, because anyone could write that header. |
| `reset_admin_password` | `false` | Turn it on only when an administrator has forgotten the password. See [Forgotten administrator password](#forgotten-administrator-password). |

## Open it to the internet

The app listens on port `3000` on the internal network and publishes nothing on your host. A tunnel app can send an address to it, such as `http://1a2b3c4d-praticar:3000`, with the hostname from the app's **Info** page. The tunnel has to keep the `Host` header.

With the Cloudflared app, for example:

```yaml
additional_hosts:
  - hostname: study.example.com
    service: http://1a2b3c4d-praticar:3000
```

## First start

While there are no accounts, each start writes a setup link to the **Log** tab. Only the latest one works, for 24 hours. Open it to create the administrator, who then invites the others from inside the app. The same link can instead receive a copy of another installation.

Treat that link like a password until you have used it.

There can be several administrators. Any of them can invite another one or share that role with someone who already has an account, and there is always at least one.

## Forgotten administrator password

Anyone else who forgets a password asks an administrator, who makes a new link inside the app. If no administrator can log in:

1. On the **Configuration** tab, turn on **Reset the administrator's password**, select **Save** and restart the app.
2. On the **Log** tab, open the latest link. It works once, for 24 hours. If there are several administrators, there is a link for each.
3. The page greets you by name, and that is the name to log in with. Choose a new password. Your other devices have to log in again. Nothing else changes.
4. Turn the option off, select **Save** and restart the app.

Each start cancels the unused links that earlier starts wrote, so after the last step none of them works. While the option is on, each start writes a new link, and anyone who can read the log can use it. Links made inside the app aren't affected.

## Backups

Home Assistant's backups include accounts, progress and settings. The app is stopped for a few seconds while its data is copied, so the database is always whole. Phones keep working meanwhile and catch up afterwards.

To go back, restore the app from a backup. Each phone then sends back anything it knows that the backup didn't have. Someone who joined after the backup was made needs a new invitation. If they use the same name, the app then offers them the study that is still on their phone.

The app also keeps a daily copy of its database for two weeks. Those stay on your host and out of the backups. Once a day it checks the database and that copy, and tells the administrators inside the app if something is wrong.

## Security

- **Not on your network.** The app publishes no ports. Only other apps on the internal network can reach it.
- **Its own login.** Wrong passwords make people wait, counted for each address and each name. A device someone has used before can't be locked out by strangers. Only two passwords are checked at a time, so a flood of attempts can't slow down Home Assistant.
- **Nothing private in shared caches.** Everything behind the login is marked as private, so a CDN doesn't keep it.
- **Only its own folder.** It has no folder mappings, and no access to your configuration, media or shares.
- **No API access or extra privileges.** It can't call Home Assistant's or Supervisor's API. It gives up root privileges before it starts and runs under Docker's default AppArmor profile.
- **Logs.** The log shows starts, stops and errors. It has no names, addresses or passwords. The only secrets are the setup link and, while the reset option is on, the links to choose a new administrator password. Each works once, for 24 hours, and only until the next start.

## Troubleshooting

- **The app doesn't start.** Check that `url` is filled in and starts with `https://` or `http://`.
- **The address answers with a tunnel error.** Check that the app is running, and the hostname and port in the tunnel's settings.
- **Someone has to wait after too many attempts.** They can use a device that has logged in before, or ask an administrator for a new link.
- **An administrator forgot the password.** See [Forgotten administrator password](#forgotten-administrator-password).

## License

The files of this listing are [MIT](https://github.com/fratei/ha-apps/blob/main/LICENSE). The app itself is private.
