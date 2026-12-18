# Laporan Perbaikan — BatchStatusWorker Hisarglobal

**Tanggal:** 18 Desember 2026
**Status:** ✅ Worker sudah aktif. Portal masih 0 karena batch belum departure (normal).

---

## Pertanyaan Awal

"Kenapa Portal `login.berumrah.id/portal` halaman `/admin/travels/{id}` statistik Berangkat / Selesai = 0?"

## Jawaban Singkat

**Karena dua dashboard pakai logika hitung berbeda.** Portal (Laravel) benar menampilkan 0 — tidak ada batch yang sudah `departed`/`completed`. Dashboard Node.js menampilkan 29 karena menghitung berdasarkan `transaction.tahap`, bukan `batch.status`.

---

## Perbandingan Dua Dashboard

### A. `dash-travel.berumrah.id/admin/jamaahs` → **29**

- Backend: hisarglobal-dashboard (Node.js) → hisarglobal-backend
- Endpoint: `GET /api/admin/jamaah/stats`
- Controller: `adminJamaahController.getStatistics()`
- **Logika hitung:**

```sql
SELECT COUNT(DISTINCT tj.jamaah_id)
FROM transaction_jamaah tj
INNER JOIN transactions t ON t.id = tj.transaction_id
WHERE t.tahap IN ('tahap_3_keberangkatan', 'tahap_4_selesai');
```

- Hasil: **29 jamaah unik** (8 dari transaksi `b0a3e004` + 21 dari `b0a3e006`)
- **Tidak peduli status batch.** Hanya lihat kolom `transactions.tahap`.

### B. `login.berumrah.id/portal/admin/travels/{id}` → **0**

- Backend: Portal Laravel → hisarglobal-backend via enkripsi
- Endpoint: `POST /api/portal/jamaah/statistics`
- Controller: `portalController.getJamaahStatistics()`
- **Logika hitung (5 syarat):**

```
1. Batch berstatus departed ATAU completed
2. departure_date batch masuk bulan/date range
3. Transaction.status_pembayaran = 'paid'
4. selected_seats.seats[].package_batch_id cocok dengan batch
5. Ada row transaction_jamaah untuk participant
```

- Rumus: `jumlah participant × jumlah batch cocok`
- Hasil: **0** — karena semua batch masih `open`. Tidak ada batch `departed`/`completed`.

---

## Mengapa Batch Stuck `open`?

`WORKER_BATCH_ENABLED` tidak ada di `.env` Core (`/www/wwwroot/hisarglobal/backend/.env`).

BatchStatusWorker membaca:

```js
this.isEnabled = process.env.WORKER_BATCH_ENABLED === 'true';
```

Karena variabel tidak diset, worker langsung return:

```js
if (!this.isEnabled) {
  logger.warn(`[${this.name}] Worker is disabled (WORKER_BATCH_ENABLED is not set to 'true')`);
  return;
}
```

**Bukti dari log (19 Juni 2026):**

```
[BatchStatusWorker] Worker is disabled (WORKER_BATCH_ENABLED is not set to 'true')
```

---

## Tindakan Perbaikan

### 1. Tambahkan `WORKER_BATCH_ENABLED=true` ke `.env` Core

```bash
echo 'WORKER_BATCH_ENABLED=true' >> /www/wwwroot/hisarglobal/backend/.env
```

### 2. Restart worker PM2

```bash
pm2 restart hisarglobal-workers
```

---

## Verifikasi

Log setelah restart:

```
[BatchStatusWorker] Checking 8 batch(es) for status updates
[BatchStatusWorker] Worker execution completed {"duration":"0.23s","batchesClosed":0,"batchesDeparted":0,"batchesCompleted":0,"transactionsTahapUpdated":0}
```

**Masih 0 karena:** Semua batch departure_date masih 2027+. Worker akan otomatis transisi saat tanggal tiba.

| Batch | Departure | Status |
|---|---|---|
| Silver Batch Januari 2027 | 2027-01-27 | open |
| VIP Batch Januari 2027 | 2027-01-27 | open |
| Batch Laporan Freeze Test | 2027-02-27 | open |
| Silver Batch Maret 2027 | 2027-03-27 | open |
| Haji Khusus 2027 | 2027-04-27 | open |
| Gold Batch April 2027 | 2027-04-27 | open |
| Gold Batch Februari 2027 | 2028-02-24 | open |
| Keberangkatan Haji 2029 | 2029-08-16 | open |

---

## Kenapa Transaksi `b0a3e004` & `b0a3e006` Sudah `tahap_3_keberangkatan`?

Data test/manual. Batch-nya (`Batch Laporan Freeze Test`, departure 2027-02-27) masih `open`. Tahap transaksi di-set manual, bukan oleh worker.

Dashboard Node.js (`dash-travel`) menghitung berdasarkan `tahap` → muncul 29.
Portal (`login.berumrah.id`) menghitung berdasarkan `batch.status` → muncul 0.

---

## Flow Normal Portal (setelah worker aktif)

```
BatchStatusWorker aktif (WORKER_BATCH_ENABLED=true, interval 1 menit)
    ↓
Cek batch open/sold_out → booking_deadline lewat → closed
    ↓
Cek batch closed → departure_date lewat → departed
    ↓
Cek batch departed → return_date lewat → completed
    ↓
Batch departed/completed → transaksi paid → tahap_3 / tahap_4
    ↓
Portal /api/portal/jamaah/statistics cari batch departed/completed
    ↓
Hitung participant × batch → total_departed
    ↓
Portal tampilkan Berangkat / Selesai
```

---

## Catatan Tambahan

- Error minor `PackageBatch afterFind hook error` di log, tidak blocking worker.
- Dua dashboard memang dirancang dengan logika berbeda. Bukan bug.
- Dashboard Node.js: "Berangkat/Selesai" = jamaah dengan transaksi `tahap_3`/`tahap_4` (independen dari batch status).
- Portal Laravel: "Berangkat/Selesai" = participant batch `departed`/`completed` (bergantung batch status).

---

## Ringkasan Konfigurasi

| Item | Nilai |
|---|---|
| Core path | `/www/wwwroot/hisarglobal/backend` |
| Core PM2 | `hisarglobal-backend` (cluster, online) |
| Worker PM2 | `hisarglobal-workers` (fork, online) |
| Portal (Laravel) | `/www/wwwroot/login.berumrah.id/portal` |
| Portal base_url_backend | `https://api-hisar.berumrah.id` |
| Dashboard (Node.js) | `/www/wwwroot/hisarglobal/dashboard` |
| Dashboard API | `https://api-hisar.berumrah.id/api` |
| `WORKER_ENABLED` | `true` |
| `WORKER_BATCH_ENABLED` | `true` ← baru ditambahkan |
| `WORKER_BATCH_INTERVAL` | `1` (menit) |
| Core API port | `2000` |
