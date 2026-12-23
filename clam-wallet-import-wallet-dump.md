![Clam Coin Wallet dump file import guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Import a Wallet Dump File Into Clam Wallet

Run importwalletdump on a whole exported wallet file.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Run the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> with the chain already synced.

Import a wallet dump file into Clam Coin Wallet with the importwalletdump command in the console. That command reads a wallet dump exported from another Bitcoin-family client, where importprivkey handles a single key. The client then rescans the chain for every address in the file.

<!-- ARTICLE-BODY-BEGIN -->

## When to use the dump command

A dump file holds many addresses at once, which is what you have when the old wallet was exported as a file rather than one key at a time. A single exported key uses the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> instead. Match the command to what you hold before you start, because each import starts a long rescan.

The client reads a wallet dump from the Bitcoin family, and the old project documented the command for MultiBit exports. A file from a client that never produced that format is a different case.

## Run the dump import and wait for the rescan

1. Close the client and copy wallet.dat somewhere safe.
2. Start the client and confirm the chain has finished syncing.
3. Open the console and run importwalletdump with the path to the dump file.
4. Leave the client alone while it walks the chain for the imported addresses.
5. List the addresses afterwards and check the balances you expect.

A rescan is slow by design. The client checks each block for transactions that belong to the new addresses, so a large file takes time to show its results.

## Keep the import writable

The client writes a dump of its own during a wallet dump, and the same folder has to accept that write. When the message "cannot open wallet dump file" appears, the folder is read-only, the disk is full or security software holds the file. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md">Clam Coin Wallet dump file error fix</a> covers each cause in turn.

The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md">Clam Coin Wallet data directory guide</a> shows the folder where that write lands on Windows, macOS and Linux.

Choose a destination you control when you export, because a protected folder fails the same way. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> explains what counts as a claimable address.

Check the build you run before the rescan starts. The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> lists the three files of the current release and their checksums.

## FAQ

### What is the difference between importprivkey and importwalletdump?

importprivkey adds one key and its address. importwalletdump reads a whole exported wallet file with many addresses.

### Can I import a dump file while the chain syncs?

No. Wait until the block height matches the network height, then import.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [Clam Coin Wallet private key import guide](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md)
- [Clam Coin Wallet dump file error fix](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-dump-file-error.md)
- [Clam Coin Wallet data directory guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-data-directory.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
