# Home Assistant apps

[![Build](https://github.com/fratei/ha-apps/actions/workflows/build.yaml/badge.svg)](https://github.com/fratei/ha-apps/actions/workflows/build.yaml)

Apps (formerly called add-ons) for Home Assistant.

| App | Description |
| --- | --- |
| [Ollama](ollama/) | A minimal, locked-down local AI server, built from Ollama's official image without its graphics-card parts, with Ollama's cloud turned off. |
| [PratiCar](praticar/) | A private study app for one family. Its image is private, so it only installs with a key. |

## Installation

[![Open your Home Assistant instance and show the add app repository dialog with this repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffratei%2Fha-apps)

Or add the repository by hand:

1. In Home Assistant, go to **Settings** > **Apps** > **App store**.
2. Select ⋮ in the top right > **Repositories**.
3. Add `https://github.com/fratei/ha-apps`, select **Add**, then **Close**.
4. The apps appear in the store. If they don't, select ⋮ > **Check for updates**.

Apps need Home Assistant OS.

## Updates

### Ollama

A weekly GitHub Actions job looks for a new stable Ollama release. It reads the digest of the release's image once, test-builds the app from it for amd64 and aarch64, then pins the new version and that digest and raises the app version. Home Assistant then offers the update.

Ollama's image is pinned by digest, so your host builds from exactly the image that was tested. A tag that is pushed again later can't change it.

The app leaves out the parts of that image for graphics cards, which keeps backups small. The test build checks that everything else is unchanged and that the app is still small. If a new release doesn't pass, the job fails and the app stays on the version it has.

### PratiCar

Its image is built and tested in a private repository. A new version is offered when `praticar/config.yaml` names it.

## License

[MIT](LICENSE)
