# scan3 — Runner Forex GitHub 2 (`discovery_lane` · Always-On 24/5 Hardened) & Ping DB 3

Repository ini adalah **GitHub Actions Runner (0-kode `.py`)** untuk [anakbakti70-byte/scan3-core](https://github.com/anakbakti70-byte/scan3-core) dengan Role Guard `vars.FOREX_WORKER_ROLE == 'discovery'` (fallback repo `anakbakti70-byte/scan3`).

## Daftar Worker & Fungsinya
| Workflow | Fungsi Utama | Jadwal Otomatis | Database |
| :--- | :--- | :--- | :--- |
| **Forex Discovery Worker (`forex-discovery-worker.yml`)** | **Always-On 24/5 Hardened (NOL Auto-Disable)** sesi 300 menit (`timeout-minutes: 330`) + Self-Chain Relay + Anti-Miss Bar `1H`: (1) Dynamic All-Pair MT5 scan (`4H → 1H`) + Rolling Window Auto-Prune (`1D:250/4H:300/1H:300`), (2) Full `1D` Daily Map `00:01 UTC` & rekap Jumat `17:00–17:15 NY`, (3) Refresh `SELL` display-only & auto-reclaim `IN_TRADE` yatim (Read-Only terhadap ledger), (4) **Mutual Watchdog Keep-Alive ONLY** (`enable`/`dispatch`, NOL `/disable`) untuk `christianjh01/pusatscan`. | `1,31 * * * 0-5` + Self-Chain Relay 24/5 (DST-aware NY Sun `17:00` → Fri `17:15`) | **DB 2 (`cflwuubcxsmjqmctvfgs`)** & **DB 3 (`kexgmlmkjzixwfdqtgjs`)** |
| **Keepalive Ping DB 3 (`keepalive-db3.yml`)** | Menjaga database Candle Warehouse (`scan3`) tetap aktif (ping `GET /rest/v1/forex_candles?select=symbol&limit=1`) | Otomatis **tiap 2 menit** (24/7) | **DB 3 (`scan3`)** |
