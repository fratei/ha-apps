# Home Assistant app: PratiCar

A private study app for one family, on your own Home Assistant host.

**This app only installs with a key.** Its image is private, because its content isn't free to share. The listing is here so that Home Assistant can offer updates.

- Reachable only on Home Assistant's internal network, for example by a tunnel app: it opens no port on your LAN.
- Has its own accounts and login. There is no public sign-up.
- Sees only its own data folder, with no access to your Home Assistant configuration or API.
- Runs without root privileges and at low CPU priority.
- Backups always have a whole database: Home Assistant stops the app for a few seconds while it makes one.

Supports amd64. See the **Documentation** tab to set it up.
