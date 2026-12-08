# Bot HC + Trial API

Bot Telegram dan API generator file konfigurasi untuk akun SSH serta URI VMess, VLESS, dan Trojan.

## Fitur

- Generate konfigurasi SlowDNS (`.hc`) dari akun SSH.
- Generate HTTP Custom (`.hc`) dari akun SSH dengan template payload.
- Generate Dark Tunnel (`.dark`) dari akun SSH.
- Generate `.hc` atau `.dark` dari URI VMess, VLESS, dan Trojan.
- Custom payload, proxy, dan SNI.
- Daftar template SSH dan bug V2Ray melalui API.
- Download file hasil melalui URL.
- File hasil otomatis dihapus sesuai masa simpan.
- Endpoint dapat dipakai untuk akun trial maupun akun premium/asli.

> Nama endpoint `/api/generate` tidak membatasi akun menjadi trial. Endpoint yang sama dapat digunakan untuk akun trial, premium, dan reseller.

## Instalasi

```bash
npm install
```

Buat file `.env` di root project:

```env
BOT_TOKEN=TOKEN_BOT_TELEGRAM
API_PORT=9889
PUBLIC_BASE_URL=http://IP-VPS:9889
```

Contoh menggunakan domain:

```env
PUBLIC_BASE_URL=https://domain-kamu.com
```

Jalankan:

```bash
node app.js
```

Output yang diharapkan:

```text
🤖 Bot sedang berjalan...
🌐 API trial aktif di port 9889
```

## Menjalankan dengan systemd

Untuk VPS Linux, buat service systemd agar bot dan API otomatis berjalan setelah server restart.

### 1. Buat file service dengan echo

Ganti `/var/www/bot-hc` dengan lokasi project dan `YOUR_LINUX_USER` dengan username VPS.

```bash
echo "Membuat service bot-hc..."
sudo sh -c 'cat > /etc/systemd/system/bot-hc.service <<EOF
[Unit]
Description=Bot HC dan Trial API
After=network.target

[Service]
Type=simple
User=YOUR_LINUX_USER
WorkingDirectory=/var/www/bot-hc
EnvironmentFile=/var/www/bot-hc/.env
ExecStart=/usr/bin/node /var/www/bot-hc/app.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF'

echo "Service bot-hc berhasil dibuat"


```bash
sudo tee /etc/systemd/system/bot-hc.service > /dev/null <<'EOF'
[Unit]
Description=Bot HC dan Trial API
After=network.target

[Service]
Type=simple
User=YOUR_LINUX_USER
WorkingDirectory=/var/www/bot-hc
EnvironmentFile=/var/www/bot-hc/.env
ExecStart=/usr/bin/node /var/www/bot-hc/app.js
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

Jika Node.js dipasang melalui NVM, cari lokasi Node terlebih dahulu:

```bash
which node
```

Lalu ubah `ExecStart` sesuai hasilnya, misalnya:

```ini
ExecStart=/home/YOUR_LINUX_USER/.nvm/versions/node/v20/bin/node /var/www/bot-hc/app.js
```

### 2. Aktifkan service

```bash
sudo systemctl daemon-reload
echo "Mengaktifkan service bot-hc..."
sudo systemctl enable bot-hc
sudo systemctl start bot-hc
```

### 3. Cek status

```bash
echo "Status bot-hc:"
sudo systemctl status bot-hc --no-pager
```

### 4. Lihat log

```bash
sudo journalctl -u bot-hc -f
```

Log yang diharapkan:

```text
🤖 Bot sedang berjalan...
🌐 API trial aktif di port 9889
```

### 5. Perintah systemd lainnya

```bash
sudo systemctl restart bot-hc
sudo systemctl stop bot-hc
sudo systemctl start bot-hc
sudo systemctl disable bot-hc
```

Setelah mengubah kode:

```bash
echo "Memuat ulang Bot HC API..."
sudo systemctl restart bot-hc
sudo systemctl status bot-hc --no-pager
```

## Menjalankan dengan PM2

```bash
npm install -g pm2
pm2 start app.js --name bot-hc
pm2 save
pm2 startup
```

Jalankan perintah startup yang diberikan PM2, lalu:

```bash
pm2 save
pm2 status
pm2 logs bot-hc
```

Perintah umum:

```bash
pm2 restart bot-hc
pm2 stop bot-hc
pm2 delete bot-hc
```

## Base URL

Lokal:

```text
http://localhost:9889
```

VPS:

```text
http://IP-VPS:9889
```

## Endpoint

### Health check

```http
GET /api/health
```

```bash
curl http://localhost:9889/api/health
```

Response:

```json
{"success":true,"service":"bot-hc"}
```

### Daftar template SSH

Endpoint ini digunakan untuk mengambil daftar paket/template yang tersedia sebelum membuat file `.hc` atau `.dark` dari akun SSH.

```http
GET /api/templates
```

Request:

```bash
curl http://localhost:9889/api/templates
```

Contoh response:

```json
{
  "success": true,
  "kind": "ssh",
  "templates": [
    {
      "key": "template_key",
      "title": "Nama Paket",
      "payload": "...",
      "proxy": "...",
      "sni": "..."
    }
  ]
}
```

Dalam bot WhatsApp, tampilkan hanya `title` kepada user, lalu simpan `key` untuk request berikutnya. Jangan tampilkan `payload`, `proxy`, atau `sni` kepada user.

Ambil daftar `key` dan `title` saja:

```bash
curl -s http://localhost:9889/api/templates | jq '.templates[] | {key, title}'
```

PowerShell:

```powershell
$data = Invoke-RestMethod http://localhost:9889/api/templates
$data.templates | Select-Object key, title | Format-Table
```

Contoh alur penggunaan:

```text
1. Bot WhatsApp memanggil GET /api/templates
2. Bot menampilkan title sebagai pilihan paket
3. User memilih paket
4. Bot mengambil key dari pilihan tersebut
5. Bot mengirim key sebagai field type ke POST /api/generate
```

Contoh hasil pilihan di bot:

```text
Pilih paket config:

1. Nama Paket A
2. Nama Paket B
3. Nama Paket C

Balas dengan nomor paket.
```

Contoh kode JavaScript untuk menampilkan paket:

```js
const response = await fetch('http://IP-VPS:9889/api/templates');
const data = await response.json();

if (!data.success || !data.templates.length) {
  throw new Error('Paket tidak tersedia');
}

const message = data.templates
  .map((item, index) => `${index + 1}. ${item.title}`)
  .join('\\n');

console.log(`Pilih paket config:\\n\\n${message}`);
```

Setelah user memilih nomor paket:

```js
const nomorPilihan = 1;
const selected = data.templates[nomorPilihan - 1];

if (!selected) {
  throw new Error('Pilihan paket tidak valid');
}

console.log(selected.key);
```

Gunakan `selected.key` sebagai `type` saat generate:

```js
const result = await fetch('http://IP-VPS:9889/api/generate', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'trial123',
    password: 'password123',
    host: 'sg.example.com',
    port: '443',
    type: selected.key,
    mode: 'hc',
    filename: 'trial123.hc'
  })
}).then(res => res.json());
```

### Daftar template bug V2Ray

Endpoint ini digunakan untuk menampilkan pilihan bug untuk URI VMess, VLESS, atau Trojan.

```http
GET /api/templates?kind=v2ray
```

```bash
curl "http://localhost:9889/api/templates?kind=v2ray"
```

PowerShell:

```powershell
$data = Invoke-RestMethod "http://localhost:9889/api/templates?kind=v2ray"
$data.templates | Select-Object key, title | Format-Table
```

Alurnya sama seperti template SSH: tampilkan `title`, simpan `key`, lalu gunakan pilihan bug untuk proses berikutnya. Sebaiknya bot WhatsApp hanya menampilkan `key` dan `title`, bukan payload, proxy, atau SNI.

## Generate file

### Mode yang tersedia

| Mode | Output | Input |
|---|---|---|
| `slowdns` | `.hc` | SSH atau URI |
| `hc` | `.hc` | SSH atau URI |
| `dark` | `.dark` | SSH atau URI |

Endpoint utama:

```http
POST /api/generate
```

Content-Type wajib:

```http
Content-Type: application/json
```

### SlowDNS dari SSH

```bash
curl -X POST http://localhost:9889/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "mode":"slowdns",
    "filename":"trial123.hc",
    "nsDomain":"ns.example.com",
    "pubKey":"PUBLIC_KEY"
  }'
```

Jika host sudah terdaftar di `database/servers.json`, `nsDomain` dan `pubKey` dapat dihilangkan.

### HTTP Custom dari SSH

Gunakan `key` dari `/api/templates` sebagai `type`:

```bash
curl -X POST http://localhost:9889/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "type":"KEY_TEMPLATE",
    "mode":"hc",
    "filename":"trial123.hc"
  }'
```

### Dark Tunnel dari SSH

```bash
curl -X POST http://localhost:9889/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "type":"KEY_TEMPLATE",
    "mode":"dark",
    "filename":"trial123.dark"
  }'
```

### HC dari VLESS

```bash
curl -X POST http://localhost:9889/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "uri":"vless://UUID@server.com:443?type=ws&path=%2F#Trial",
    "mode":"hc",
    "filename":"trial-vless.hc"
  }'
```

URI yang didukung:

```text
vmess://...
vless://...
trojan://...
```

### Dark Tunnel dari URI

```bash
curl -X POST http://localhost:9889/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "uri":"vless://UUID@server.com:443?type=ws&path=%2F#Trial",
    "mode":"dark",
    "filename":"trial-vless.dark"
  }'
```

### Custom bug

```bash
curl -X POST http://localhost:9889/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "type":"custom",
    "mode":"hc",
    "payload":"GET / HTTP/1.1[crlf]Host: bug.example.com[crlf][crlf]",
    "proxy":"bug.example.com:80",
    "sni":"bug.example.com",
    "filename":"trial-custom.hc"
  }'
```

Untuk Dark Tunnel, ubah `mode` menjadi `dark` dan ekstensi filename menjadi `.dark`.

## Jenis akun

Gunakan `accountType` untuk menandai jenis akun:

```json
"accountType": "trial"
```

atau:

```json
"accountType": "premium"
```

`accountType` hanya penanda jenis akun. Masa aktif akun SSH tetap diatur oleh BOWA atau server SSH.

Field `duration` tidak wajib. Jika tidak dikirim, API menggunakan default internal untuk masa simpan file hasil. Jangan menganggap masa simpan file sebagai masa aktif akun SSH.

Contoh akun trial:

```json
{
  "username": "trial123",
  "password": "password123",
  "host": "sg.example.com",
  "port": "443",
  "accountType": "trial",
  "type": "KEY_TEMPLATE",
  "mode": "hc",
  "filename": "trial123.hc"
}
```

Contoh akun premium/asli:

```json
{
  "username": "premium001",
  "password": "passwordPremium",
  "host": "sg.example.com",
  "port": "443",
  "accountType": "premium",
  "type": "KEY_TEMPLATE",
  "mode": "hc",
  "filename": "premium001.hc"
}
```

## Response generate

```json
{
  "success": true,
  "fileName": "trial123.hc",
  "downloadUrl": "http://localhost:9889/files/trial123.hc",
  "expiresIn": 3600000
}
```

## Download file

Linux/macOS:

```bash
curl -L http://localhost:9889/files/trial123.hc -o trial123.hc
```

PowerShell:

```powershell
Invoke-WebRequest `
  -Uri "http://localhost:9889/files/trial123.hc" `
  -OutFile ".\trial123.hc" `
  -UseBasicParsing
```

## Contoh integrasi Bot WhatsApp

```js
const templates = await fetch('http://IP-VPS:9889/api/templates')
  .then(res => res.json());

const selected = templates.templates[0];

const result = await fetch('http://IP-VPS:9889/api/generate', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'trial123',
    password: 'password123',
    host: 'sg.example.com',
    port: '443',
    type: selected.key,
    mode: 'hc',
    filename: 'trial123.hc'
  })
}).then(res => res.json());

if (result.success) {
  console.log(result.downloadUrl);
}
```

Jika library WhatsApp mendukung pengiriman dokumen dari URL:

```js
await sock.sendMessage(jid, {
  document: { url: result.downloadUrl },
  mimetype: 'application/octet-stream',
  fileName: result.fileName,
  caption: '✅ Config berhasil dibuat'
});
```

## Masa berlaku

`duration` bersifat opsional dan hanya mengatur berapa lama file hasil disimpan di API.

Nilai yang didukung jika ingin dikirim:

```text
1h = 1 jam
3h = 3 jam
1d = 1 hari
```

Jika tidak dikirim, API memakai nilai default internal. `duration` tidak mengatur masa aktif akun SSH dan tidak menonaktifkan akun. Masa aktif akun trial maupun premium harus dikelola oleh BOWA atau server SSH.

## Firewall VPS

```bash
sudo ufw allow 9889/tcp
sudo ufw reload
```

Pastikan port `9889` juga dibuka pada firewall/security group provider VPS.

## Alur integrasi

```text
Bot WhatsApp
    |
    | GET /api/templates
    v
User memilih paket/template
    |
    | POST /api/generate
    v
Bot HC membuat file
    |
    v
API mengembalikan downloadUrl
    |
    v
Bot WhatsApp mengirim file ke user
```

## Troubleshooting

### `Cannot GET /api/templates`

Restart aplikasi agar kode terbaru aktif:

```bash
pm2 restart bot-hc
```

atau:

```bash
Ctrl+C
node app.js
```

### Template tidak ditemukan

Pastikan `type` sama dengan `key` atau `title` dari endpoint `/api/templates`.

### SlowDNS gagal

Periksa:

- Host SSH benar.
- Username dan password benar.
- `nsDomain` benar.
- `pubKey` benar.
- Host sudah terdaftar di `database/servers.json`, atau kirim NS dan public key langsung.

## Keamanan

API saat ini tidak menggunakan API key. Siapa pun yang dapat mengakses port API dapat mengirim request generate file. Untuk deployment publik, disarankan menambahkan API key, rate limit, pembatasan IP, HTTPS/reverse proxy, dan validasi request.
