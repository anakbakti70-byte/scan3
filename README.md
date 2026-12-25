# scan3 — Runner Forex Worker #2 & Ping DB 3

Repository ini adalah **GitHub Actions Runner** untuk [anakbakti70-byte/scan3-core](https://github.com/anakbakti70-byte/scan3-core).

## Daftar Worker & Fungsinya
| Workflow | Fungsi Utama | Jadwal Otomatis (WIB) | Database |
| :--- | :--- | :--- | :--- |
| **Forex Worker #2 (Group C + Sniper + Backtest TP/SL)** | (1) Scan Grup C (Komoditas, Indeks `SP500/NAS100/US30/HSI/JP225`, Silver/Oil) memakai **Forex Master v6** (`5m–1D`), (2) Wait-Confirm Sniper (promosi sinyal siap entry anti late-entry), (3) Auto-Backtest TP1/TP2/TP3 + Cost-Safe `BE+` + Chandelier Exit Trailing Stop, (4) Auto-Pruner candle lama DB 3, (5) Auto-Stop saat libur | **Senin `00:00` – Jumat `23:59 WIB`** (early-wake Minggu `23:47 WIB`, **OFF penuh Sabtu–Minggu WIB**) | **DB 2 (`scan2`)** & **DB 3 (`scan3`)** |
| **Keepalive Ping DB 3** | Menjaga database Candle Warehouse (`scan3`) tetap aktif (anti-sleep) | Otomatis **tiap 2 menit** (24/7) | **DB 3 (`scan3`)** |
