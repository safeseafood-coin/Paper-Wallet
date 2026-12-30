![Paper-Wallet](assets/safe-seafood-coin-wallet-desktop-app-banner.png)

# Paper-Wallet

Browser-based paper wallet generator for Safe SeaFood Coin (SSF). The downloads below are the companion Safe SeaFood Coin desktop app.

<p align="center"><a href="https://github.com/safeseafood-coin/Paper-Wallet/blob/HEAD/package.json"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.1.0.8

<p align="center"><a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`safe-seafood-wallet-v1.1.0.8-windows.exe`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`safe-seafood-wallet-v1.1.0.8-macos.dmg`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`safe-seafood-wallet-v1.1.0.8-linux.zip`](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest/download/safe-seafood-wallet-v1.1.0.8-linux.zip) |


## What this repository does

Paper-Wallet is the SSF paper wallet tool kept in the Safe SeaFood Coin account. It is a client-side web page. The HTML and JavaScript files run in the browser on your own computer and generate a paper wallet record with the keys and address for your SSF backup. No server sends your keys anywhere, because the generator runs locally in the browser.

The site starts at `index.html`. The page loads the scripts from `src/`, the wallet definitions from `wallets/`, the text from `l10n/` and the artwork from `logos/` and `images/`. The build uses Grunt. The `Gruntfile.js` combines the source files and normalizes line endings through the `grunt-combine` and `grunt-lineending` tasks listed in `package.json`.

The goal is a simple offline backup. A paper wallet records a key and its address on a printed page. Store the printed page in a private, dry place, and never type the printed key into a website or send it in a message. The repository README names the project `SSF Paper Wallet`.

## Who uses it

Paper-Wallet is for SSF holders who want a physical backup of a key and address. It helps when you keep long-term funds offline and want a copy that does not depend on one computer. It also helps when you follow the wallet backup routine and want a second, separate record next to your recovery phrase.

Moderators and translators use the repository too. All visible text sits in `l10n/`, so a new language is a translation file, not a code change. Designers change the wallet layout in `wallets/` and the artwork in `logos/` and `images/`.

Paper-Wallet is a backup tool, not the wallet app. For daily sending, receiving and swaps, use the [official Safe SeaFood Coin Wallet release](https://github.com/safeseafood-coin/safe-seafood-coin-wallet/releases/latest). The [wallet download guide](https://github.com/safeseafood-coin/ssf-wallet-guide/blob/HEAD/safe-seafood-coin-wallet-download.md) lists the Windows, macOS and Linux files.

## Setup

Paper-Wallet runs as a static site, so the first run needs only a modern browser.

1. Get the repository files onto your computer.
2. Open `index.html` in a browser. The generator page loads with its scripts, wallet definitions and artwork from the repository folders.
3. Follow the on-page fields to create the paper wallet record for your SSF backup.
4. Print the page or save it as a PDF on a machine that is offline, then store the paper copy in a private place.

To rebuild the combined assets, install Node.js and run `npm install` in the repository root, then run `grunt` with the included `Gruntfile.js`. The build reads the same `src/`, `wallets/` and `l10n/` folders. The [wallet backup guide](https://github.com/safeseafood-coin/ssf-wallet-fixes/blob/HEAD/safe-seafood-coin-wallet-backup.md) explains where to keep the printed copy.

## Paper wallet safety habits

A paper wallet is only as safe as the place you keep it and the computer that creates it.

- Create the paper wallet on a computer you control, and disconnect it from the network before you generate and print the page.
- Print two copies and store them in separate private places. Keep the print away from heat, water and direct sunlight.
- Never type the printed key into a website, a chat, an email or a support form. The key belongs only in a wallet import screen on your own device.
- Do not photograph the print or store it in cloud notes. A photo gives an attacker the same access as the paper.
- After you move funds from the paper wallet, keep the print safe until you are sure the balance is empty.

The [recovery phrase guide](https://github.com/safeseafood-coin/ssf-wallet-fixes/blob/HEAD/safe-seafood-coin-recovery-phrase.md) explains the same rules for the desktop wallet phrase.

## Contents

| Path | Purpose |
| --- | --- |
| `index.html` | The generator page. Open it in a browser to run the tool. |
| `src/` | JavaScript source files for the generator. |
| `wallets/` | Wallet layout definitions used by the page. |
| `l10n/` | Translation files for the on-page text. |
| `logos/` and `images/` | Logo and image assets used by the page. |
| `Gruntfile.js` | Build file that combines source files and sets line endings. |
| `package.json` | Package name, build dependencies and the declared license. |
| `package-lock.json` | Locked dependency versions. |
| `README.md` | Short repository README for the SSF paper wallet. |

## Documentation and license

The repository README identifies the project as the SSF Paper Wallet. The `package.json` manifest declares the MIT license. Read the [package.json file](https://github.com/safeseafood-coin/Paper-Wallet/blob/HEAD/package.json) for the license field, scripts and dependencies. The build settings are in `Gruntfile.js`.

The main wallet repository is [safe-seafood-coin-wallet](https://github.com/safeseafood-coin/safe-seafood-coin-wallet). For recovery phrase storage, read the [recovery phrase guide](https://github.com/safeseafood-coin/ssf-wallet-fixes/blob/HEAD/safe-seafood-coin-recovery-phrase.md). For project background, read the [Safe SeaFood Coin project guide](https://github.com/safeseafood-coin/ssf-coin-guide/blob/HEAD/safe-seafood-coin-what-is.md).

## Questions people ask

### Does Paper-Wallet send my key to a server?

No. The generator is a client-side web page. The scripts run in your browser on your own computer.

### Is a paper wallet a replacement for the recovery phrase?

No. Keep your recovery phrase on paper as the main backup. A paper wallet is a separate record for a key and address, so store both safely.

### Can I use Paper-Wallet on a phone?

The page is a browser tool. For best results, create and print the paper wallet on a computer that you control, then store the print offline.

### Does the paper wallet replace my desktop balance?

No. The paper wallet stores a key and address for a backup. Your active balance stays in the wallet where you sent the funds, and the paper record gives you a separate copy for the future.
