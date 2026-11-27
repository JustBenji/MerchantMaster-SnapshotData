# MerchantMaster SnapshotData

Public incremental Auction House snapshot feed (`snapshots-live` release assets) for **MerchantMaster** (WoW Classic Forever).

Do not clone this repository manually. Install and schedule automatic delta syncing via [JustBenji/MerchantMaster-Snapshots](https://github.com/JustBenji/MerchantMaster-Snapshots):

- **Windows (PowerShell):**
  ```powershell
  py -m pip install --upgrade https://github.com/JustBenji/MerchantMaster-Snapshots/archive/refs/heads/main.zip; py -m snapshot_builder configure --sync-mode github --apply-task --sync-now
  ```
- **Linux / Steam Deck (Terminal):**
  ```bash
  curl -fsSL https://raw.githubusercontent.com/JustBenji/MerchantMaster-Snapshots/main/install_linux.py -o install_linux.py && python3 install_linux.py --sync-mode github
  ```
- **macOS (Terminal):**
  ```bash
  python3 -m pip install --upgrade https://github.com/JustBenji/MerchantMaster-Snapshots/archive/refs/heads/main.zip && python3 -m snapshot_builder configure --sync-mode github --apply-task --sync-now
  ```