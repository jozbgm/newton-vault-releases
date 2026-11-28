# Newton Vault — downloads

**Newton Vault** is a local-first desktop library for everything you save: reels, videos, articles,
tools, repos, prompts, images and notes. Each person keeps their own vault, a plain folder on their
computer, with no account and no server. It works offline and without any API key; your own AI key
is optional.

This repository holds only the installers and the files the in-app updater needs.
It contains no source code.

## Download

Get the latest version from **[Releases](https://github.com/jozbgm/newton-vault-releases/releases/latest)**.

| System | File |
|---|---|
| Windows 10 / 11 | `NewtonVault-<version>-windows-setup.exe` |
| macOS 13.4+, Apple Silicon | `NewtonVault-<version>-macos-arm64.dmg` |

`latest.json` and the `.sig` files are for the updater; you don't need them.

## Opening an unsigned build

This early release is meant for experienced users: it is not code-signed or notarized yet.

- **Windows**: if SmartScreen says *"Windows protected your PC"*, click **More info → Run anyway**.
  The setup installs for your user only, with no administrator prompt.
- **macOS**: right-click the app in Applications → **Open** → **Open**. On macOS 15 and later, go to
  **System Settings → Privacy & Security → Open Anyway**. If macOS says the app *"is damaged"*, run:
  ```
  xattr -dr com.apple.quarantine "/Applications/Newton Vault.app"
  ```

## Updates

The app checks for a new version once a day and installs it after you agree. Every download is
verified against the Newton Vault signing key before it runs. An update never touches your vaults.

## Help

Open the app's built-in **Guide**: the **?** button in the sidebar, or F1.
