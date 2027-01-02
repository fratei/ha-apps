# Changelog

## 1.1.0

- The app no longer contains Ollama's parts for graphics cards: CUDA, JetPack, MLX and Vulkan. It never used them, because it runs on the CPU only. Everything else is unchanged (still Ollama 0.40.26).
- The app now adds about 0.1 GB to each backup. Before, it added 3.5 GB on amd64 and 2.6 GB on aarch64.
- For each new Ollama version, your host still downloads Ollama's full official image, because it builds the app from it.

## 1.0.7

- Update Ollama to 0.40.26 ([release notes](https://github.com/ollama/ollama/releases/tag/v0.40.26)).

## 1.0.6

- Update Ollama to 0.40.25 ([release notes](https://github.com/ollama/ollama/releases/tag/v0.40.25)).

## 1.0.5

- Update Ollama to 0.40.22 ([release notes](https://github.com/ollama/ollama/releases/tag/v0.40.22)).

## 1.0.4

- Update Ollama to 0.40.21 ([release notes](https://github.com/ollama/ollama/releases/tag/v0.40.21)).

## 1.0.3

- Update Ollama to 0.40.19 ([release notes](https://github.com/ollama/ollama/releases/tag/v0.40.19)).

## 1.0.2

- Update Ollama to 0.40.17 ([release notes](https://github.com/ollama/ollama/releases/tag/v0.40.17)).

## 1.0.1

- Ollama's official image is now pinned by digest as well as by version (still 0.40.16). Your host builds exactly the image that was tested, even if the tag is pushed again.
- Each Ollama update pins the digest of the image it was test-built from.

## 1.0.0

- First release, built from Ollama 0.40.16 ([release notes](https://github.com/ollama/ollama/releases/tag/v0.40.16)).
- Ollama's cloud is off (`OLLAMA_NO_CLOUD=1`): no cloud models and no web search.
- Runs at low CPU priority, keeps at most one model in memory and unloads it after 5 idle minutes.
- Opens no ports on your network, has no folder mappings and no access to Home Assistant's or Supervisor's API.
- Models are left out of backups.
