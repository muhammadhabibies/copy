# Panduan Cek Statistik `Berangkat / Selesai`

## Konteks

Halaman Portal:

```text
/admin/travels/{id}
```

menampilkan nilai:

```text
statistics.total_departed
```

Nilai tersebut berasal dari Core melalui endpoint terenkripsi:

```text
POST /api/portal/jamaah/statistics
```

Untuk billing `per_jamaah`, Portal memakai endpoint berbeda:

```text
POST /api/portal/jamaah/departed
```

Keduanya menghitung **jumlah jamaah/participant**, bukan jumlah batch.

Syarat jamaah masuk hitungan:

```text
1. Batch berstatus departed atau completed.
2. departure_date batch masuk bulan/date range.
3. Transaction.status_pembayaran = paid.
4. selected_seats.seats[].package_batch_id cocok dengan batch.
5. Ada row transaction_jamaah untuk participant.
```

Rumus Core:

```text
jumlah participant × jumlah batch cocok
```

Contoh:

```text
2 participant pada 1 batch = 2 jamaah
2 participant pada 2 batch = 4 hitungan participant
```

Label Portal `Berangkat / Selesai` menggabungkan batch dengan status:

```text
departed + completed
```

---

## Penyebab umum nilai `0`

Periksa dengan urutan berikut:

1. Filter Portal hanya bulan berjalan.
2. Tidak ada batch `departed` atau `completed` pada bulan filter.
3. `BatchStatusWorker` Core tidak aktif.
4. Tanggal batch belum lewat.
5. Transaksi belum `paid`.
6. `selected_seats.seats[].package_batch_id` kosong atau tidak cocok.
7. Row `transaction_jamaah` tidak tersedia.
8. Portal mengarah ke Core/database berbeda.

---

## Aturan keamanan

Jalankan pengecekan read-only terlebih dahulu.

Jangan menjalankan tanpa konfirmasi:

- `UPDATE` atau `DELETE` database.
- `php artisan migrate`.
- `npm run migrate`.
- Restart PM2.
- Mengubah `.env`.
- Mengubah status batch production secara manual.
- Mengaktifkan worker production.
- Mengirim test WhatsApp.

Redact dari laporan:

- Password DB.
- `APP_KEY`.
- RSA private key.
- Token API.
- Secret Redis.
- Nomor WhatsApp.
- Email dan data pribadi jamaah.

---

## 1. Tentukan path aplikasi

Gunakan path production sebenarnya. Contoh:

```bash
CORE_DIR=/var/www/berumrah/berumrah-core/backend
PORTAL_DIR=/var/www/berumrah/portal
```

Pastikan file tersedia:

```bash
test -f "$CORE_DIR/server.js" && echo "Core path OK"
test -f "$PORTAL_DIR/artisan" && echo "Portal path OK"
```

Jika path berbeda, gunakan path yang berisi `server.js` untuk Core dan `artisan` untuk Portal.

---

## 2. Cek PM2

```bash
pm2 list
pm2 show core-be
pm2 show portal
```

Catat:

- Status process.
- `exec cwd`.
- Script yang dijalankan.
- Uptime.
- Jumlah restart.

Core API dan worker bukan hal yang sama. Process seperti:

```text
npm run dev
```

belum membuktikan `BatchStatusWorker` aktif.

Cari process worker:

```bash
pm2 list | grep -Ei 'worker|core|berumrah'
pgrep -af 'workers/index.js|BatchStatusWorker|npm run dev|node server.js'
```

---

## 3. Cek konfigurasi worker Core

Jalankan dari Core. Jangan tampilkan seluruh `.env`.

```bash
cd "$CORE_DIR"
grep -E '^(WORKER_ENABLED|WORKER_BATCH_ENABLED|WORKER_BATCH_INTERVAL|WORKER_TIMEZONE|PORT)=' .env
```

Konfigurasi yang relevan:

```env
WORKER_ENABLED=true
WORKER_BATCH_ENABLED=true
WORKER_BATCH_INTERVAL=10
```

Makna konfigurasi:

- `WORKER_ENABLED=true`: mengaktifkan Worker Manager.
- `WORKER_BATCH_ENABLED=true`: mengaktifkan `BatchStatusWorker`.
- `WORKER_BATCH_INTERVAL=10`: worker mengecek batch setiap 10 menit.

Jika `WORKER_BATCH_ENABLED=false`, batch tidak otomatis berubah berdasarkan tanggal.

Jangan mengubah nilai saat pengecekan.

---

## 4. Pahami flow status batch Core

File sumber:

```text
$CORE_DIR/workers/batchStatusWorker.js
```

Worker memeriksa batch dengan status:

```text
open
sold_out
closed
departed
```

Transisi:

```text
open/sold_out + booking_deadline lewat
    ↓
closed

closed + departure_date lewat
    ↓
departed

departed + return_date lewat
    ↓
completed
```

Perhatian:

```text
open tidak langsung menjadi departed.
```

Core harus melewati status `closed` terlebih dahulu. Worker dapat menjalankan dua transisi berurutan dalam satu siklus jika semua tanggal sudah lewat.

Saat batch berubah:

- `departed` mengubah transaksi paid menjadi `tahap_3_keberangkatan`.
- `completed` mengubah transaksi paid menjadi `tahap_4_selesai`.

Statistik Portal tidak memakai nilai `tahap` sebagai filter utama. Statistik memakai status batch, status pembayaran, seat batch, dan participant.

---

## 5. Cek data batch Core

Gunakan query read-only melalui tool DB yang biasa dipakai server. Contoh MySQL:

```sql
SELECT
    id,
    name,
    status,
    booking_deadline,
    departure_date,
    return_date
FROM package_batches
ORDER BY departure_date ASC;
```

Ringkasan status:

```sql
SELECT status, COUNT(*) AS total
FROM package_batches
GROUP BY status
ORDER BY status;
```

Cari batch yang sudah seharusnya berangkat berdasarkan tanggal:

```sql
SELECT
    id,
    name,
    status,
    booking_deadline,
    departure_date,
    return_date
FROM package_batches
WHERE departure_date IS NOT NULL
  AND departure_date < NOW()
ORDER BY departure_date ASC;
```

Jika hasil berisi batch lama dengan status `open`, cek:

- `booking_deadline`.
- `departure_date`.
- `return_date`.
- Worker aktif atau tidak.
- Error worker.

Jangan mengubah status manual sebelum akar masalah worker jelas.

---

## 6. Cek transaksi dan relasi jamaah

Ringkasan status pembayaran:

```sql
SELECT status_pembayaran, COUNT(*) AS total
FROM transactions
GROUP BY status_pembayaran
ORDER BY status_pembayaran;
```

Ambil transaksi paid secara terbatas. Jangan tampilkan data sensitif pada laporan:

```sql
SELECT
    id,
    status_pembayaran,
    tahap,
    total_seats,
    created_at,
    updated_at
FROM transactions
WHERE status_pembayaran = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

Periksa relasi participant:

```sql
SELECT
    transaction_id,
    COUNT(*) AS participant_count
FROM transaction_jamaah
GROUP BY transaction_id
ORDER BY participant_count DESC;
```

Periksa struktur `selected_seats` tanpa menampilkan seluruh JSON jika data production sensitif. Gunakan query sesuai versi MySQL. Contoh diagnosis terbatas:

```sql
SELECT
    id,
    status_pembayaran,
    JSON_LENGTH(JSON_EXTRACT(selected_seats, '$.seats')) AS seat_group_count
FROM transactions
WHERE status_pembayaran = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

Core mencari batch di:

```text
selected_seats.seats[].package_batch_id
```

Bukan lagi di kolom transaksi lama:

```text
transactions.package_batch_id
```

---

## 7. Cek log Core worker

Cari lokasi log dari PM2:

```bash
pm2 show core-be
```

Baca baris terbaru tanpa menampilkan secret:

```bash
pm2 logs core-be --lines 300 --nostream 2>&1 \
  | grep -Ei 'WorkerManager|BatchStatusWorker|Batch status updated|worker execution|failed|error' \
  | tail -n 100
```

Log yang diharapkan saat worker aktif:

```text
[WorkerManager] Starting all workers
[BatchStatusWorker] Starting worker
[BatchStatusWorker] Checking ... batch(es)
[BatchStatusWorker] Worker execution completed
```

Log masalah:

```text
Workers are disabled
Worker is disabled
Failed to start worker
Error processing batch status updates
```

Catat timestamp. Bedakan error lama dan error terbaru.

---

## 8. Cek date range Portal

Halaman Portal:

```text
/admin/travels/{id}
```

Default date range:

```text
start_month = bulan berjalan
end_month   = bulan berjalan
```

Untuk batch dengan `departure_date` tertentu, gunakan URL:

```text
/admin/travels/{id}?start_month=YYYY-MM&end_month=YYYY-MM
```

Contoh batch berangkat Februari 2027:

```text
/admin/travels/{id}?start_month=2027-02&end_month=2027-02
```

Jika batch berangkat pada 2027-02 tetapi halaman memakai 2026-12, hasil `0` memang benar.

Filter `total_departed` berdasarkan:

```text
departure_date batch
```

Bukan berdasarkan:

```text
tanggal transaksi
tanggal pembayaran
tanggal perubahan tahap
```

---

## 9. Cek endpoint dari sisi Portal

Jangan membuat request manual tanpa enkripsi. Gunakan service Portal yang memang dipakai aplikasi.

Jalankan dari Portal:

```bash
cd "$PORTAL_DIR"
php artisan tinker
```

Di Tinker:

```php
$travel = \App\Models\Travel::where('status', 'active')->first();
$service = new \App\Services\BackendJamaahService($travel);
$result = $service->getJamaahStatistics('YYYY-MM', 'YYYY-MM');
dump($result['statistics']);
```

Expected response:

```text
success: true
statistics.total_all: angka all-time
statistics.total_departed: jumlah participant departed/completed
statistics.total_active: jumlah jamaah aktif sesuai filter pembayaran
statistics.total_leads: angka all-time
```

Cek endpoint billing:

```php
$result = $service->getDepartedJamaahForMonth('YYYY-MM');
dump($result['jamaah_departed_summary']);
dump($result['departed_batches']);
```

Expected:

```text
jamaah_departed_summary.total_jamaah_departed
```

harus sama dengan jumlah participant pada batch yang cocok.

---

## 10. Bandingkan dua nilai Portal

Untuk periode sama, bandingkan:

```text
statistics.total_departed
```

dengan:

```text
jamaah_departed_summary.total_jamaah_departed
```

Keduanya seharusnya sama karena memakai logika:

```text
batch departed/completed
status pembayaran paid
selected_seats batch cocok
transaction participants
```

Perbedaan dapat terjadi jika:

- Request memakai bulan berbeda.
- Core berjalan dengan kode berbeda.
- Data berubah di antara dua request.
- Ada error pada endpoint tertentu.

---

## 11. Checklist diagnosis

Isi hasil berikut dari server:

```text
Path Core:
Path Portal:
PM2 core-be: online / tidak
PM2 portal: online / tidak
Core API port:
Portal port:

WORKER_ENABLED:
WORKER_BATCH_ENABLED:
WORKER_BATCH_INTERVAL:
Worker process aktif: ya / tidak

Jumlah batch departed:
Jumlah batch completed:
Jumlah batch open:
Jumlah batch lama dengan departure_date lewat:

Travel Portal aktif: ya / tidak
base_url_backend benar: ya / tidak
Date range yang dites:

Endpoint statistics berhasil: ya / tidak
statistics.total_departed:
Endpoint departed berhasil: ya / tidak
jamaah_departed_summary.total_jamaah_departed:

Transaksi paid yang cocok:
Participant yang cocok:
Error worker terbaru:
Error Portal terbaru:
```

---

## 12. Interpretasi hasil

### Kondisi A — Endpoint berhasil, angka `0`, batch semua `open`

Kesimpulan:

```text
Flow Portal-Core normal.
Tidak ada batch yang memenuhi status departed/completed.
```

Lanjut cek worker dan tanggal batch.

### Kondisi B — Batch sudah lewat, status tetap `open`, worker disabled

Kesimpulan:

```text
Masalah runtime/configuration worker Core.
Statistik Portal mengikuti data Core dengan benar.
```

Rekomendasi hanya setelah konfirmasi admin:

```text
Aktifkan Worker Manager dan BatchStatusWorker melalui konfigurasi service production.
```

Jangan ubah `.env` atau restart service saat diagnosis tanpa izin.

### Kondisi C — Batch `departed`, transaksi paid ada, endpoint tetap `0`

Cek:

1. Date range.
2. `selected_seats.seats[].package_batch_id`.
3. `transaction_jamaah`.
4. URL Core yang dipakai Portal.
5. Log Core endpoint.

### Kondisi D — `/jamaah/departed` dan `/jamaah/statistics` berbeda

Kesimpulan belum boleh langsung dianggap bug. Pastikan:

- Bulan sama.
- Deployment Core sama.
- DB sama.
- Tidak ada perubahan data di antara request.

Jika semua sama, simpan response redacted dan log timestamp untuk investigasi kode.

### Kondisi E — Endpoint gagal atau dekripsi gagal

Cek:

- `base_url_backend`.
- Portal public key.
- Core private key.
- Path key.
- PM2 environment.
- Log Portal dan Core.

Ini berbeda dari hasil angka `0`. Error koneksi/dekripsi seharusnya membuat statistik tidak tersedia, bukan angka `0` normal.

---

## Kesimpulan teknis

Flow yang benar:

```text
Batch tanggal lewat
    ↓
BatchStatusWorker aktif
    ↓
batch open → closed → departed
    ↓
transaksi paid → tahap keberangkatan
    ↓
Core cari batch departed/completed pada date range
    ↓
Core cari transaksi paid dengan selected_seats batch cocok
    ↓
Core hitung transaction_jamaah participants
    ↓
Portal menerima total jamaah
    ↓
Portal tampilkan Berangkat / Selesai
```

Nilai `0` tidak berarti Portal gagal membaca data jika endpoint berhasil. Nilai `0` berarti tidak ada participant yang lolos seluruh syarat Core pada periode tersebut.

Tanggal keberangkatan saja belum cukup. Status batch dan relasi participant harus cocok.
