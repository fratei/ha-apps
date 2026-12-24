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

## Backups

Home Assistant's backups include accounts, progress and settings. The app is stopped for a few seconds while its data is copied, so the database is always whole. Phones keep working meanwhile and catch up afterwards.

To go back, restore the app from a backup. Each phone then sends back anything it knows that the backup didn't have.

The app also keeps a daily copy of its database for two weeks. Those stay on your host and out of the backups.

## Security

- **Not on your network.** The app publishes no ports. Only other apps on the internal network can reach it.
- **Its own login.** Wrong passwords make people wait, counted for each address and each name. A device someone has used before can't be locked out by strangers. Only two passwords are checked at a time, so a flood of attempts can't slow down Home Assistant.
- **Nothing private in shared caches.** Everything behind the login is marked as private, so a CDN doesn't keep it.
- **Only its own folder.** It has no folder mappings, and no access to your configuration, media or shares.
- **No API access or extra privileges.** It can't call Home Assistant's or Supervisor's API. It gives up root privileges before it starts and runs under Docker's default AppArmor profile.
- **Logs.** The log shows starts, stops and errors. It has no names, addresses or passwords. The setup link is the only secret, and it stops working once it is used.

## Troubleshooting

- **The app doesn't start.** Check that `url` is filled in and starts with `https://` or `http://`.
- **The address answers with a tunnel error.** Check that the app is running, and the hostname and port in the tunnel's settings.
- **Someone has to wait after too many attempts.** They can use a device that has logged in before, or ask the administrator for a new link.

## License

The files of this listing are [MIT](https://github.com/fratei/ha-apps/blob/main/LICENSE). The app itself is private.
