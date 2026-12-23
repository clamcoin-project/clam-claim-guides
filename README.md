![Clam Coin Wallet claiming guides](assets/clam-coin-wallet-guides-hub-banner.png)

# Clam Claim Guides: Claim and Import Old Keys

Claim CLAM from 2014 keys and import private keys into the desktop wallet.

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


> The claim is a local console step. No service, no website and no person ever needs your private key.

## What this guide set solves

In May 2014 the CLAM project handed coins to holders of Bitcoin, Litecoin and Dogecoin. Any address with a balance at three snapshot block heights received a share of about 4.6 CLAM, and the unclaimed part of that distribution is still on chain. This hub answers the questions that arrive with an old key: whether the address was eligible, how to export the key without exposing it, which console command imports it, why an import shows a zero balance and what to do when a key was public or already claimed. Every guide assumes the current release from the release table above and a synced chain, because the import matches the old address against the blocks on your disk. The claim happens on your own computer. No step here sends a key, a wallet file or a passphrase anywhere.

## Guides by need

### Start a claim

- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> - eligibility, the export on the old chain, the local import and the rescan.
- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-eligibility.md">CLAM claim eligibility blocks and dates</a> - the three snapshot heights, the 4.6 CLAM share and the disputed dates.
- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-without-sharing-key.md">CLAM claim without a private key</a> - why a digging service is the wrong next step and the local path that replaces it.

### Import a key or a wallet file

- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> - copy wallet.dat, open the console and run importprivkey.
- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-wallet-dump.md">Clam Coin Wallet wallet dump import guide</a> - importwalletdump for a whole exported wallet file and the rescan after it.
- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-during-sync.md">Clam Coin Wallet import during sync fix</a> - why the import waits for the chain and the copy to keep in hand.

### Fix a claim that shows nothing

- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-shows-zero.md">CLAM import shows zero balance checks</a> - six causes ordered from cheapest to check.
- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-address-already-claimed.md">CLAM address already claimed explanation</a> - the 2015 mass dig, keys that were public and how to tell them apart.
- <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-compressed-key.md">CLAM compressed key address fix</a> - why one key can produce two addresses and how to compare them.

## Common problems and quick fixes

The imported key lists an address with no history at all. Check the address the export printed against the one the wallet shows, then try the other key form.

The balance stays at zero after a correct import into a synced wallet. An earlier claim or an ineligible address is the answer, and the page on a zero balance lists the order to rule out the rest.

The import stops with a message about a wallet dump file. Fix the write problem first and keep the original wallet.dat untouched.

The imported coins are in the wallet and you want to use them. Move them to a fresh address you generated yourself, because an address reused from a public key is not safe to receive to.

## Questions people ask

### Do I need to claim twice if I held several coins?

Each eligible address is imported on its own. Hold on two chains and each address is a separate import.

### Can I send the key to a service instead?

No. A key hands over every coin on the address with no undo, and the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-without-sharing-key.md">CLAM claim without a private key</a> page shows the local alternative.

### Why does the client look frozen after the import?

A rescan follows every import, because the client walks the chain for the new address. Leave it running, as the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> notes.

### Which block heights decided eligibility?

Bitcoin at 300,377, Litecoin at 565,693 and Dogecoin at 218,556. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-eligibility.md">CLAM claim eligibility blocks and dates</a> guide lists them with the share.

### What does a claimed address look like afterwards?

The amount arrives as an ordinary transaction to the imported address and can be spent after confirmations. Move the coins to a fresh address before you use them, as the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> describes.

## How to install Clam Coin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe">clam-coin-wallet-v2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `4acaafae24f9490b501520422654b6e42acef343416e2f4d6ebf5912ab0674bf`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg">clam-coin-wallet-v2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `c49b90f8ee70c4cb60fdb4bb78451dd8ef9d13ec16b79042c32626ac16bacc9b`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip && unzip -o app.zip && chmod +x clam-coin-wallet && ./clam-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip">clam-coin-wallet-v2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `clam-coin-wallet`.

Check the download: run the command below and compare the result with `a8ece8fba87df128f37b4bc8078588ecfcff84de5338d06826838318f547497a`.

```bash
sha256sum app.zip
```


## About and license

These guides describe the claim and import paths of Clam Coin Wallet, the desktop client published under the clamcoin-project account on GitHub. Download files come only from the release page of clam-desktop-wallet. The guides are documentation for the application and are provided under the MIT license.
