# harshpreet931/homebrew-tap

Homebrew tap for [Fumes](https://github.com/harshpreet931/fumes) and other tools by harshpreet931.

## Install Fumes

Fumes is a macOS menu bar meter for your Claude usage limits. It needs macOS 15 (Sequoia) or later.

```sh
brew install --cask harshpreet931/tap/fumes
```

Or tap first, then install by name:

```sh
brew tap harshpreet931/tap
brew install --cask fumes
```

### First launch (Gatekeeper)

Fumes is ad-hoc signed but not notarized yet, so macOS blocks the first launch. To allow it:

1. Open Fumes once. macOS will say it cannot be opened.
2. Go to **System Settings > Privacy & Security**, scroll down, and click **Open Anyway** next to the Fumes message.
3. Confirm, and Fumes appears in your menu bar.

On macOS 15 and later the old right-click > Open shortcut no longer bypasses this; use Open Anyway. You may need to repeat it after an upgrade.

### Upgrade and uninstall

```sh
brew upgrade --cask fumes
brew uninstall --cask fumes          # remove the app
brew uninstall --zap --cask fumes    # also remove its preferences
```

## Verify a download

Every Fumes release zip carries a GitHub build provenance attestation:

```sh
gh attestation verify Fumes.zip -R harshpreet931/fumes
```

## Issues

Problems with the app itself belong in the [Fumes repo](https://github.com/harshpreet931/fumes/issues).
