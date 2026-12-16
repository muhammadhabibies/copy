# Hasil Setup Invoice Otomatis dan WhatsApp Portal

Tanggal: 16 Desember 2026

Project:

```text
/www/wwwroot/login.berumrah.id/portal
```

Commit aplikasi yang diaudit:

```text
c1111f1 feat: pengaturan pembayaran masing2 travel, generate invoice otomatis, kirim wa
```

## Perubahan server

### 1. Laravel Scheduler

File dibuat:

```text
/etc/cron.d/portal-berumrah-scheduler
```

Isi:

```cron
* * * * * www cd /www/wwwroot/login.berumrah.id/portal && /usr/bin/php artisan schedule:run >> /www/wwwroot/login.berumrah.id/portal/storage/logs/scheduler.log 2>&1
```

Cron sistem sudah aktif. Cron menjalankan Laravel Scheduler tiap menit sebagai user `www`.

Kode aplikasi menjadwalkan perintah berikut:

```text
invoices:generate-monthly
```

Jadwal invoice:

- Tanggal: 1 setiap bulan.
- Waktu: 01:00.
- Timezone: `Asia/Jakarta`.
- Proteksi overlap: `withoutOverlapping()`.

Log scheduler:

```text
/www/wwwroot/login.berumrah.id/portal/storage/logs/scheduler.log
```

Test scheduler dijalankan sebagai user `www`. Hasil:

```text
INFO  No scheduled commands are ready to run.
```

Hasil ini normal karena waktu eksekusi invoice belum tiba.

### 2. Queue worker WhatsApp

Queue production memakai driver database:

```env
QUEUE_CONNECTION=database
```

Redis tersedia di server, tetapi tidak dipakai sebagai queue portal saat audit.

File Supervisor dibuat:

```text
/www/server/panel/plugin/supervisor/profile/portal-berumrah-worker.ini
```

Worker yang dijalankan:

```bash
/usr/bin/php artisan queue:work database --sleep=3 --tries=3 --timeout=120
```

Directory worker:

```text
/www/wwwroot/login.berumrah.id/portal
```

User worker: `www`.

Status setelah konfigurasi:

```text
portal-berumrah-worker:portal-berumrah-worker_00   RUNNING
```

Supervisor panel membaca profile dari:

```text
/www/server/panel/plugin/supervisor/profile/
```

Worker dipasang melalui:

```bash
/www/server/panel/pyenv/bin/supervisorctl -c /etc/supervisor/supervisord.conf reread
/www/server/panel/pyenv/bin/supervisorctl -c /etc/supervisor/supervisord.conf update
```

Log worker:

```text
/www/server/panel/plugin/supervisor/log/portal-berumrah-worker.out.log
/www/server/panel/plugin/supervisor/log/portal-berumrah-worker.err.log
```

## Verifikasi aplikasi

### Migration

Migration billing sudah berstatus `Ran`:

```text
2026_06_01_000001_create_travel_payment_settings_table
2026_06_01_000002_add_billing_metadata_to_generated_invoices_table
2026_06_01_000003_create_invoice_delivery_logs_table
```

### Nginx dan health check

Nginx root portal sudah benar:

```text
/www/wwwroot/login.berumrah.id/portal/public
```

Hasil:

```text
nginx -t: syntax is ok
https://portal.berumrah.id/up: HTTP 200
https://portal.berumrah.id/: HTTP 301
```

### Storage dan runtime

Storage link tersedia:

```text
public/storage -> /www/wwwroot/login.berumrah.id/portal/storage/app/public
```

Extension PHP penting tersedia:

```text
curl, gd, mbstring, mysqli, mysqlnd, pdo_mysql, xml, zip
```

### WhatsApp Goowa

Status Goowa saat audit:

```text
ready=true
connected=true
```

Tidak ada pengiriman WhatsApp baru saat setup dan audit.

### Queue dan invoice

Status saat audit:

```text
Database queue pending: 0
Failed jobs: 0
Invoice otomatis yang sudah tercatat: 0
```

Perintah aman berikut dijalankan:

```bash
php artisan invoices:generate-monthly --dry-run
```

Hasil:

- Satu travel, `testing travel`, memiliki payment setting aktif: `Rp 300.000`, tipe `per_bulan`.
- Delapan travel aktif lain belum memiliki payment setting aktif.
- Dry-run tidak membuat invoice dan tidak mengirim WhatsApp.

Travel tanpa payment setting aktif akan dilewati otomatis oleh generator invoice.

## Operasional

### Cek scheduler

```bash
cd /www/wwwroot/login.berumrah.id/portal
php artisan schedule:list
tail -f storage/logs/scheduler.log
```

### Cek worker portal

```bash
/www/server/panel/pyenv/bin/supervisorctl -c /etc/supervisor/supervisord.conf status portal-berumrah-worker:*
tail -f /www/server/panel/plugin/supervisor/log/portal-berumrah-worker.out.log
tail -f /www/server/panel/plugin/supervisor/log/portal-berumrah-worker.err.log
```

Restart worker setelah perubahan kode queue/job:

```bash
/www/server/panel/pyenv/bin/supervisorctl -c /etc/supervisor/supervisord.conf restart portal-berumrah-worker:*
```

### Cek queue gagal

```bash
cd /www/wwwroot/login.berumrah.id/portal
php artisan queue:failed
```

Jangan jalankan `php artisan queue:retry all` sebelum penyebab kegagalan dipahami dan diperbaiki.

### Test invoice tanpa membuat data

```bash
cd /www/wwwroot/login.berumrah.id/portal
php artisan invoices:generate-monthly --dry-run
```

### Test satu travel dengan membuat invoice dan enqueue WhatsApp

Perintah ini membuat invoice sungguhan dan akan memicu pengiriman WhatsApp melalui worker. Jalankan hanya setelah nomor PIC dan payment setting travel benar.

```bash
cd /www/wwwroot/login.berumrah.id/portal
php artisan invoices:generate-monthly --period=YYYY-MM --travel=TRAVEL_ID
```

## Catatan keamanan

- Tidak ada token, password, nomor WhatsApp, atau nilai `.env` rahasia dicatat dalam dokumen ini.
- Tidak ada perubahan pada source code aplikasi.
- Tidak ada perubahan pada file lokal belum commit aplikasi: `composer.lock`, file `.gitignore`, `.user.ini`, atau `storage/keys/`.
- File server yang ditambahkan hanya cron scheduler dan profile Supervisor worker di atas.
