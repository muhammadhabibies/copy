# Saran Perbaikan — Portal `Berangkat / Selesai` dari Core

**Tanggal:** 18 Desember 2026

---

## Masalah

Portal `login.berumrah.id/portal` menampilkan `total_departed = 0` karena Core endpoint `POST /api/portal/jamaah/statistics` menghitung berdasarkan `package_batches.status IN ('departed', 'completed')`, sementara semua batch masih `open`.

## Akar Masalah (Sudah Diketahui)

BatchStatusWorker sebelumnya disabled (`WORKER_BATCH_ENABLED` hilang). Sudah diperbaiki, worker sekarang aktif. Tapi:

- Semua batch departure_date masih 2027+
- Batch pertama baru transisi ke `departed` sekitar **27 Januari 2027**
- Sampai saat itu, Portal tetap akan menampilkan 0

## Pertanyaan

> "Flow core saat ini sudah production, yang lebih aman mengubah dari portal-nya. Kira-kira lebih baik bagaimana?"

---

## Analisis Dua Logika Hitung

### Logika A: Portal saat ini (batch-based)

**File:** `/www/wwwroot/hisarglobal/backend/controllers/portalController.js` — `getJamaahStatistics()`

```
1. Cari batch dengan status IN ('departed', 'completed')
2. Filter batch dengan departure_date dalam date range
3. Cari transaksi paid yang selected_seats cocok dengan batch tersebut
4. Hitung participant × batch
```

**Kelemahan:** Bergantung penuh pada `package_batches.status`. Jika worker mati atau batch stuck, angka tetap 0 meskipun jamaah sudah berangkat secara faktual.

### Logika B: Dashboard Node.js (tahap-based)

**File:** `/www/wwwroot/hisarglobal/backend/controllers/adminJamaahController.js` — `getStatistics()`

```
1. Cari transaksi dengan tahap IN ('tahap_3_keberangkatan', 'tahap_4_selesai')
2. Hitung DISTINCT jamaah_id dari transaction_jamaah
```

**Keunggulan:** Independen dari batch status. Begitu worker meng-update `tahap`, langsung terhitung. Lebih mencerminkan "jamaah sudah berangkat" secara faktual.

---

## Saran: Ubah Portal Controller di Core — Gunakan `tahap` sebagai Filter Utama

### Kenapa mengubah Core (bukan Portal Laravel)?

Portal Laravel hanya pass-through. Semua logika bisnis ada di Core. Mengubah Portal Laravel tanpa mengubah Core akan bikin tidak konsisten dengan endpoint `/api/portal/jamaah/departed` (billing).

### Perubahan yang Disarankan

**File:** `/www/wwwroot/hisarglobal/backend/controllers/portalController.js`

**Fungsi:** `getJamaahStatistics()` — bagian perhitungan `total_departed` (sekitar line 688-738)

**Perubahan:** Alih-alih filter batch `departed`/`completed` dulu, filter langsung transaksi dengan `tahap IN ('tahap_3_keberangkatan', 'tahap_4_selesai')` DAN `status_pembayaran = 'paid'`.

#### Kode saat ini (disederhanakan):

```js
// 2. Get departed/completed batches
const departedBatches = await PackageBatch.findAll({
  where: { status: { [Op.in]: ['departed', 'completed'] } }
});

// 3. Cari transaksi paid yang selected_seats cocok batch departed
const batchOverlapLiteral = buildSelectedSeatsBatchOverlapLiteral(sequelize, batchIds);
const departedTransactions = await Transaction.findAll({
  where: {
    status_pembayaran: 'paid',
    [Op.and]: [batchOverlapLiteral]
  },
  include: [{ model: TransactionJamaah, as: 'transaction_participants' }]
});

// Hitung participant × batch
departedCount += (participantCount * transactionBatchIds.length);
```

#### Kode usulan (disederhanakan):

```js
// Cari transaksi paid dengan tahap keberangkatan/selesai
const departedTransactions = await Transaction.findAll({
  where: {
    status_pembayaran: 'paid',
    tahap: { [Op.in]: ['tahap_3_keberangkatan', 'tahap_4_selesai'] }
  },
  include: [
    { model: TransactionJamaah, as: 'transaction_participants', attributes: ['id'] }
  ]
});

// Hitung participant per transaksi
departedTransactions.forEach((transaction) => {
  const participantCount = transaction?.transaction_participants?.length || 0;
  departedCount += participantCount;
});
```

### Keunggulan pendekatan ini:

| Aspek | Batch-based (saat ini) | Tahap-based (usulan) |
|---|---|---|
| Akurasi | Bergantung worker + batch status | Langsung dari data transaksi |
| Konsistensi dgn dashboard Node.js | Berbeda | Sama |
| Tahan worker mati | Tidak (stuck 0) | Ya (tahap sudah diset manual/test) |
| Date range filter | Bisa (departure_date batch) | Bisa (created_at/updated_at transaksi) |
| Billing endpoint | Tetap batch-based | Tidak berubah |

### Yang TIDAK berubah:

- Endpoint `/api/portal/jamaah/departed` (billing) tetap batch-based — billing memang harus berdasarkan batch departure aktual
- `total_active` dan `total_leads` — logika tetap sama
- Struktur response — tetap `{ statistics: { total_all, total_departed, total_active, total_leads } }`

---

## Risiko

1. **BatchStatusWorker tetap harus jalan** — worker yang mengubah `tahap` transaksi saat batch transisi. Tanpa worker, `tahap` tidak akan ter-update otomatis.
2. **Data test/manual** — transaksi `b0a3e004` dan `b0a3e006` sudah `tahap_3_keberangkatan` secara manual (seeder), bukan dari worker. Setelah perubahan, ini akan terhitung meskipun batch masih `open`. Ini bisa dianggap benar (jamaah memang sudah berangkat) atau dianggap noise data test.
3. **Date range** — jika Portal mengirim `start_month`/`end_month`, perlu diputuskan kolom mana untuk filter. Opsi:
   - `batch.departure_date` (seperti saat ini, tapi tetap perlu join batch)
   - `transaction.updated_at` (kapan tahap diubah)
   - Atau tetap pakai batch date tapi batch filter dilonggarkan (tidak harus `departed`/`completed`)

---

## Alternatif: Portal Laravel Fallback

Jika tidak ingin menyentuh Core sama sekali, Portal Laravel bisa menambahkan fallback:

**File:** `/www/wwwroot/login.berumrah.id/portal/app/Http/Controllers/Admin/TravelController.php` — method `show()`

```php
// Jika statistics.total_departed == 0, coba endpoint billing sebagai fallback
if (($jamaahStats['total_departed'] ?? 0) === 0) {
    try {
        $departedResponse = $backendService->getDepartedJamaahForMonth($startMonth);
        $jamaahStats['total_departed'] = $departedResponse['jamaah_departed_summary']['total_jamaah_departed'] ?? 0;
    } catch (\Exception $e) {
        // tetap 0
    }
}
```

Tapi ini tidak menyelesaikan akar masalah — `getDepartedJamaahForMonth` juga filter batch `departed`/`completed`. Tetap 0.

---

## Rekomendasi Final

**Ubah `portalController.getJamaahStatistics()` di Core untuk menghitung `total_departed` berdasarkan `transactions.tahap`, bukan `package_batches.status`.**

Alasan:
1. Konsisten dengan dashboard Node.js (`dash-travel.berumrah.id`)
2. Lebih tahan terhadap worker mati
3. Mencerminkan realitas: "jamaah sudah berangkat" = transaksi tahap keberangkatan
4. Billing endpoint `/departed` tetap batch-based (tidak berubah)
5. Perubahan minimal — hanya satu blok kode di satu fungsi

Jika date range filter tetap diperlukan, bisa filter berdasarkan `batch.departure_date` tapi **tanpa** membatasi batch ke status `departed`/`completed`. Cukup cari batch dengan departure_date dalam range, lalu cari transaksi paid dengan `tahap_3`/`tahap_4` yang selected_seats-nya cocok dengan batch tersebut.

---

## Lampiran: Perbandingan Lengkap

| | dash-travel (Node.js) | Portal Laravel |
|---|---|---|
| URL | `dash-travel.berumrah.id/admin/jamaahs` | `login.berumrah.id/portal/admin/travels/{id}` |
| Backend endpoint | `GET /api/admin/jamaah/stats` | `POST /api/portal/jamaah/statistics` |
| Controller | `adminJamaahController` | `portalController` |
| Filter utama | `transactions.tahap` | `package_batches.status` |
| Label | `jamaah_deparated_and_completed` | `total_departed` |
| Hasil saat ini | **29** | **0** |
| DB Query | `COUNT(DISTINCT jamaah_id) WHERE tahap IN (...)` | `COUNT(participants) WHERE batch.status IN (...)` |
