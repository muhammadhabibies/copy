# Panduan Deploy Invoice Otomatis dan WhatsApp

Panduan untuk Portal Berumrah pada server Nginx, PHP-FPM, MySQL/MariaDB, Redis, Supervisor, Cron, dan Goowa WhatsApp.

Contoh path:

```text
/var/www/berumrah/portal
```

Sesuaikan path, domain, user, dan versi PHP dengan server.

## 1. Prasyarat

```bash
sudo apt update
sudo apt install -y nginx mysql-server redis-server supervisor unzip git
sudo apt install -y php8.2-fpm php8.2-cli php8.2-mysql php8.2-redis \
    php8.2-mbstring php8.2-xml php8.2-curl php8.2-zip php8.2-gd
```

Cek versi dan extension:

```bash
which php
php -v
php -m | grep -Ei 'curl|gd|mbstring|mysql|redis|xml|zip'
```

PDF invoice membutuhkan GD. Template PDF tidak memakai WebP, jadi `imagecreatefromwebp()` tidak wajib.

## 2. Permission aplikasi

```bash
sudo chown -R deploy:www-data /var/www/berumrah/portal
sudo chown -R www-data:www-data /var/www/berumrah/portal/storage
sudo chown -R www-data:www-data /var/www/berumrah/portal/bootstrap/cache
sudo chmod -R ug+rwx /var/www/berumrah/portal/storage
sudo chmod -R ug+rwx /var/www/berumrah/portal/bootstrap/cache
```

Ganti `deploy` dan `www-data` sesuai user deployment serta user PHP-FPM server.

## 3. Konfigurasi Nginx

Buat server block:

```bash
sudo nano /etc/nginx/sites-available/berumrah-portal
```

Isi:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name portal.example.com;

    root /var/www/berumrah/portal/public;
    index index.php index.html;
    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico {
        access_log off;
        log_not_found off;
    }

    location = /robots.txt {
        access_log off;
        log_not_found off;
    }

    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param DOCUMENT_ROOT $document_root;
        fastcgi_read_timeout 120;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }

    location ~* /(storage|bootstrap/cache|vendor)/.*\.(php|phar)$ {
        deny all;
    }

    client_max_body_size 20M;
}
```

Penting: Nginx harus menunjuk ke:

```text
/var/www/berumrah/portal/public
```

Bukan ke root project. Ini mencegah `.env`, source code, dan folder internal terbuka ke publik.

Cek socket PHP-FPM jika versinya berbeda:

```bash
ls -la /run/php/
```

Aktifkan site:

```bash
sudo ln -s /etc/nginx/sites-available/berumrah-portal \
    /etc/nginx/sites-enabled/berumrah-portal
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl enable --now php8.2-fpm
sudo systemctl reload nginx
```

Jika default site mengganggu:

```bash
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

Jangan menghapus site aktif tanpa memastikan konfigurasi penggantinya benar.

## 4. HTTPS

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d portal.example.com
sudo certbot renew --dry-run
```

Atur URL aplikasi:

```env
APP_URL=https://portal.example.com
```

## 5. File `.env`

```bash
cd /var/www/berumrah/portal
nano .env
```

Contoh konfigurasi:

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://portal.example.com
APP_TIMEZONE=Asia/Jakarta

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=berumrah_portal
DB_USERNAME=berumrah_user
DB_PASSWORD=PASSWORD_KUAT

CACHE_STORE=redis
SESSION_DRIVER=database
QUEUE_CONNECTION=redis

REDIS_CLIENT=phpredis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

WHATSAPP_GATEWAY=goowa
WHATSAPP_GOOWA_API_URL=https://api.goowa.id
WHATSAPP_GOOWA_TOKEN=TOKEN_GOOWA
```

Keamanan:

- `APP_DEBUG=false` pada production.
- Jangan commit `.env`.
- Jangan tulis token Goowa ke log.
- Jangan ganti `APP_KEY` pada aplikasi production yang sudah memiliki data terenkripsi.

Jika aplikasi belum punya key:

```bash
php artisan key:generate --force
```

## 6. Install dan migration

```bash
cd /var/www/berumrah/portal
composer install --no-dev --optimize-autoloader
php artisan storage:link
php artisan migrate --force
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Pastikan migration billing berstatus `Ran`:

```bash
php artisan migrate:status
```

Migration terkait:

```text
2026_06_01_000001_create_travel_payment_settings_table
2026_06_01_000002_add_billing_metadata_to_generated_invoices_table
2026_06_01_000003_create_invoice_delivery_logs_table
```

Jika frontend berubah:

```bash
npm ci
npm run build
```

## 7. Redis

```bash
sudo systemctl enable --now redis-server
sudo systemctl status redis-server
php artisan tinker --execute='dump(Illuminate\Support\Facades\Redis::ping());'
```

Hasil normal:

```text
"PONG"
```

## 8. Cron Laravel Scheduler

Kode aplikasi menjadwalkan invoice pada tanggal 1 setiap bulan pukul 01:00 `Asia/Jakarta`.

Cron server menjalankan scheduler setiap menit. Edit crontab:

```bash
crontab -e
```

Tambahkan satu baris:

```cron
* * * * * cd /var/www/berumrah/portal && /usr/bin/php artisan schedule:run >> /var/www/berumrah/portal/storage/logs/scheduler.log 2>&1
```

Sesuaikan `/usr/bin/php` dengan hasil `which php`.

Cek jadwal dan dry-run:

```bash
php artisan schedule:list
php artisan schedule:run -v
php artisan invoices:generate-monthly --dry-run
php artisan invoices:generate-monthly --period=2026-06 --dry-run
```

Pastikan hanya ada satu cron scheduler.

## 9. Queue worker dengan Supervisor

Scheduler membuat job WhatsApp ke Redis. Worker harus selalu aktif.

```bash
sudo apt install -y supervisor
sudo systemctl enable --now supervisor
sudo nano /etc/supervisor/conf.d/berumrah-worker.conf
```

Isi:

```ini
[program:berumrah-worker]
process_name=%(program_name)s_%(process_num)02d
command=/usr/bin/php /var/www/berumrah/portal/artisan queue:work redis --sleep=3 --tries=3 --backoff=60,300,900 --timeout=120 --max-time=3600
directory=/var/www/berumrah/portal
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/berumrah/portal/storage/logs/queue-worker.log
stopwaitsecs=3600
```

Jika PHP-FPM atau storage memakai user lain, sesuaikan `user=` dan permission.

Aktifkan:

```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl start berumrah-worker:*
sudo supervisorctl status
```

Target:

```text
berumrah-worker:berumrah-worker_00   RUNNING
```

Setelah update kode:

```bash
sudo supervisorctl restart berumrah-worker:*
```

## 10. Login Goowa WhatsApp

Cek status:

```bash
cd /var/www/berumrah/portal
php artisan tinker --execute='dump(app(App\Services\WhatsAppService::class)->sessionStatus());'
```

Kondisi siap:

```text
ready => true
connected => true
```

Jika `connected=true` tetapi `ready=false`, Goowa belum login WhatsApp. Scan QR dari Goowa, lalu cek ulang.

Jika QR belum tersedia, mulai session:

```bash
php artisan tinker --execute='dump(app(App\Services\WhatsAppService::class)->connectSession());'
```

Portal tidak mengirim PDF ketika `loggedIn=false`. Pesan tersebut berarti QR belum dipindai:

```text
Goowa WhatsApp belum login. Scan QR pada Goowa terlebih dahulu, lalu coba Test WA lagi.
```

## 11. Test end-to-end

1. Buat payment setting aktif lewat menu admin **Pengaturan Pembayaran**.
2. Pastikan travel berstatus aktif.
3. Pastikan `travel.no_wa_pic` berisi nomor valid.
4. Pastikan Goowa `connected=true` dan `loggedIn=true`.
5. Jalankan:

```bash
php artisan invoices:generate-monthly --dry-run
```

6. Generate satu travel:

```bash
php artisan invoices:generate-monthly \
    --period=2026-06 \
    --travel=TRAVEL_ID
```

7. Cek invoice:

```bash
php artisan tinker --execute='dump(App\Models\GeneratedInvoice::latest()->first()?->only(["invoice_number","status","billing_period","generation_source"]));'
```

8. Cek delivery:

```bash
php artisan tinker --execute='dump(App\Models\InvoiceDeliveryLog::latest()->first()?->only(["status","attempts","error_message","provider_response"]));'
```

Status berhasil:

```text
sent
```

Klik **Test WA** dari daftar invoice untuk uji manual. Test WA tidak membuat invoice baru, tidak mengubah status invoice, dan tidak menaikkan sequence invoice.

## 12. Log dan troubleshooting

Nginx:

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

PHP-FPM:

```bash
sudo systemctl status php8.2-fpm
sudo journalctl -u php8.2-fpm -f
```

Laravel, scheduler, dan queue:

```bash
tail -f /var/www/berumrah/portal/storage/logs/laravel.log
tail -f /var/www/berumrah/portal/storage/logs/scheduler.log
tail -f /var/www/berumrah/portal/storage/logs/queue-worker.log
```

Supervisor:

```bash
sudo supervisorctl status
sudo supervisorctl tail -f berumrah-worker berumrah-worker_00
```

Failed queue:

```bash
php artisan queue:failed
php artisan queue:retry all
```

Jalankan `queue:retry all` hanya setelah akar masalah selesai, misalnya Goowa sudah login.

### Nginx 502 Bad Gateway

```bash
ls -la /run/php/
sudo systemctl status php8.2-fpm
```

Pastikan `fastcgi_pass` sesuai socket PHP-FPM yang tersedia.

### Invoice tidak dibuat

Cek travel aktif, payment setting aktif, Cron, `schedule:list`, dan:

```bash
php artisan invoices:generate-monthly --dry-run
```

### WhatsApp tidak terkirim

Cek worker Supervisor, Redis, status Goowa, nomor PIC, dan `invoice_delivery_logs.error_message`.

## 13. Deployment update kode

```bash
cd /var/www/berumrah/portal
git pull origin main
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan storage:link
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
sudo supervisorctl restart berumrah-worker:*
sudo systemctl reload php8.2-fpm
sudo nginx -t
sudo systemctl reload nginx
```

Jika frontend berubah, jalankan `npm ci` dan `npm run build` sebelum cache view.

## 14. Checklist production

- [ ] Nginx root mengarah ke `portal/public`.
- [ ] HTTPS aktif.
- [ ] `APP_DEBUG=false`.
- [ ] `.env` tidak dapat diakses publik.
- [ ] PHP-FPM aktif.
- [ ] MySQL/MariaDB aktif.
- [ ] Redis aktif.
- [ ] Migration sudah `Ran`.
- [ ] `storage:link` sudah dibuat.
- [ ] Permission `storage` dan `bootstrap/cache` benar.
- [ ] Cron `schedule:run` aktif setiap menit.
- [ ] Supervisor worker berstatus `RUNNING`.
- [ ] Payment setting aktif.
- [ ] Goowa `connected=true`.
- [ ] Goowa `loggedIn=true`.
- [ ] Nomor WhatsApp PIC tersedia.
- [ ] Test WA berhasil.
- [ ] `invoice_delivery_logs.status` menjadi `sent`.
