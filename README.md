# Bot HC API

API untuk membuat file konfigurasi dari akun SSH atau URI VMess, VLESS, dan Trojan.

API ini dapat digunakan untuk akun **trial, premium, dan reseller**. Endpoint utama yang digunakan:

```text
POST /api/generate
```

> `accountType` hanya penanda jenis akun. Masa aktif akun SSH tetap diatur oleh BOWA atau server SSH.

## Fitur API

- Cek status API.
- Mengambil daftar template SSH.
- Mengambil daftar template bug V2Ray.
- Generate SlowDNS `.hc`.
- Generate HTTP Custom `.hc`.
- Generate Dark Tunnel `.dark`.
- Generate dari akun SSH.
- Generate dari URI VMess, VLESS, dan Trojan.
- Mendukung custom payload, proxy, dan SNI.
- Download file hasil melalui URL.
- File hasil otomatis dibersihkan sesuai masa simpan internal.

## Instalasi dan konfigurasi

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

Jalankan API:

```bash
node app.js
```

Output yang diharapkan:

```text
🤖 Bot sedang berjalan...
🌐 API trial aktif di port 9889
```

## PM2

Project menyediakan file:

```text
ecosystem.config.cjs
```

Jalankan:

```bash
mkdir -p logs
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup
```

Jalankan perintah startup yang diberikan PM2, kemudian:

```bash
pm2 save
```

Perintah PM2:

```bash
pm2 status
pm2 logs bot-hc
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

Semua contoh di bawah memakai:

```bash
export API_URL="http://localhost:9889"
```

Pada Windows PowerShell:

```powershell
$API_URL = "http://localhost:9889"
```

# Endpoint

## 1. Health check

Mengecek apakah API aktif.

```http
GET /api/health
```

```bash
curl "$API_URL/api/health"
```

Response:

```json
{
  "success": true,
  "service": "bot-hc"
}
```

PowerShell:

```powershell
Invoke-RestMethod "$API_URL/api/health"
```

## 2. Daftar template SSH

Mengambil daftar paket/template yang dapat digunakan untuk akun SSH.

```http
GET /api/templates
```

```bash
curl "$API_URL/api/templates"
```

Agar bot hanya menampilkan nama paket:

```bash
curl -s "$API_URL/api/templates" | jq '.templates[] | {key, title}'
```

PowerShell:

```powershell
$data = Invoke-RestMethod "$API_URL/api/templates"
$data.templates | Select-Object key, title | Format-Table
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

Gunakan nilai `key` sebagai field `type` pada endpoint generate. Sebaiknya bot hanya menampilkan `title`, dan tidak menampilkan `payload`, `proxy`, atau `sni` kepada user.

## 3. Daftar template bug V2Ray

Mengambil daftar bug untuk URI VMess, VLESS, dan Trojan.

```http
GET /api/templates?kind=v2ray
```

```bash
curl "$API_URL/api/templates?kind=v2ray"
```

PowerShell:

```powershell
$data = Invoke-RestMethod "$API_URL/api/templates?kind=v2ray"
$data.templates | Select-Object key, title | Format-Table
```

# Generate konfigurasi

## Endpoint utama

```http
POST /api/generate
```

Header:

```http
Content-Type: application/json
```

Mode yang tersedia:

| `mode` | Output | Input |
|---|---|---|
| `slowdns` | `.hc` | SSH atau URI |
| `hc` | `.hc` | SSH atau URI |
| `dark` | `.dark` | SSH atau URI |

## Format jenis akun

Gunakan `accountType` jika ingin menandai jenis akun:

```json
"accountType": "trial"
```

atau:

```json
"accountType": "premium"
```

Field ini tidak wajib dan tidak mengubah masa aktif akun.

## 4. Generate SlowDNS dari SSH

```bash
curl -X POST "$API_URL/api/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "accountType":"trial",
    "mode":"slowdns",
    "filename":"trial123.hc",
    "nsDomain":"ns.example.com",
    "pubKey":"PUBLIC_KEY"
  }'
```

Jika host sudah terdaftar di `database/servers.json`, `nsDomain` dan `pubKey` dapat dihilangkan.

Contoh akun premium menggunakan endpoint yang sama:

```json
{
  "username": "premium001",
  "password": "passwordPremium",
  "host": "sg.example.com",
  "port": "443",
  "accountType": "premium",
  "mode": "slowdns",
  "filename": "premium001.hc"
}
```

## 5. Generate HTTP Custom dari SSH

Ambil `key` dari `GET /api/templates`, lalu kirim sebagai `type`.

```bash
curl -X POST "$API_URL/api/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "accountType":"trial",
    "type":"KEY_TEMPLATE",
    "mode":"hc",
    "filename":"trial123.hc"
  }'
```

## 6. Generate Dark Tunnel dari SSH

```bash
curl -X POST "$API_URL/api/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "accountType":"trial",
    "type":"KEY_TEMPLATE",
    "mode":"dark",
    "filename":"trial123.dark"
  }'
```

## 7. Generate HC dari URI VLESS

```bash
curl -X POST "$API_URL/api/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "uri":"vless://UUID@server.com:443?type=ws&path=%2F#Trial",
    "accountType":"trial",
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

## 8. Generate Dark Tunnel dari URI

```bash
curl -X POST "$API_URL/api/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "uri":"vless://UUID@server.com:443?type=ws&path=%2F#Trial",
    "accountType":"trial",
    "mode":"dark",
    "filename":"trial-vless.dark"
  }'
```

## 9. Custom bug

Untuk custom bug, kirim `payload`, `proxy`, dan `sni` secara langsung.

```bash
curl -X POST "$API_URL/api/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "username":"trial123",
    "password":"password123",
    "host":"sg.example.com",
    "port":"443",
    "accountType":"trial",
    "type":"custom",
    "mode":"hc",
    "payload":"GET / HTTP/1.1[crlf]Host: bug.example.com[crlf][crlf]",
    "proxy":"bug.example.com:80",
    "sni":"bug.example.com",
    "filename":"trial-custom.hc"
  }'
```

Untuk Dark Tunnel, ubah:

```json
"mode": "dark",
"filename": "trial-custom.dark"
```

# Response generate

Response berhasil:

```json
{
  "success": true,
  "fileName": "trial123.hc",
  "downloadUrl": "http://localhost:9889/files/trial123.hc",
  "expiresIn": 3600000
}
```

Response gagal:

```json
{
  "success": false,
  "error": "Pesan error"
}
```

# Download file

Linux/macOS:

```bash
curl -L "$API_URL/files/trial123.hc" -o trial123.hc
```

PowerShell:

```powershell
Invoke-WebRequest `
  -Uri "$API_URL/files/trial123.hc" `
  -OutFile ".\trial123.hc" `
  -UseBasicParsing
```

Bot WhatsApp dapat menggunakan `downloadUrl` dari response untuk mengirim file kepada user.

# Contoh integrasi Bot WhatsApp

```js
const API_URL = 'http://IP-VPS:9889';

const templateResponse = await fetch(`${API_URL}/api/templates`);
const templateData = await templateResponse.json();

const selected = templateData.templates[0];

const generateResponse = await fetch(`${API_URL}/api/generate`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    username: 'trial123',
    password: 'password123',
    host: 'sg.example.com',
    port: '443',
    accountType: 'trial',
    type: selected.key,
    mode: 'hc',
    filename: 'trial123.hc'
  })
});

const result = await generateResponse.json();

if (!result.success) {
  throw new Error(result.error);
}

console.log(result.downloadUrl);
```

Contoh kirim file jika library WhatsApp mendukung URL:

```js
await sock.sendMessage(jid, {
  document: { url: result.downloadUrl },
  mimetype: 'application/octet-stream',
  fileName: result.fileName,
  caption: '✅ Config berhasil dibuat'
});
```

# Masa simpan file

Field `duration` bersifat opsional. Jika dikirim, nilai yang tersedia:

```text
1h = 1 jam
3h = 3 jam
1d = 1 hari
```

Contoh:

```json
"duration": "1h"
```

`duration` hanya mengatur masa simpan file hasil di API. Field ini tidak mengatur masa aktif dan tidak menonaktifkan akun SSH. Jika tidak dikirim, API menggunakan default internal.

# Firewall VPS

```bash
sudo ufw allow 9889/tcp
sudo ufw reload
```

Buka juga port `9889` pada firewall/security group provider VPS.

# Troubleshooting

## `Cannot GET /api/templates`

Restart aplikasi agar kode terbaru aktif:

```bash
pm2 restart bot-hc
```

atau:

```bash
node app.js
```

## Template tidak ditemukan

Pastikan `type` sama dengan `key` dari response `GET /api/templates`.

## SlowDNS gagal

Periksa host SSH, username, password, `nsDomain`, dan `pubKey`. Jika server sudah terdaftar, pastikan datanya benar di `database/servers.json`.

## API tidak dapat diakses dari luar VPS

Periksa apakah aplikasi aktif, port `9889` terbuka, dan gunakan IP/domain VPS bukan `localhost`.

# Catatan keamanan

API saat ini tidak menggunakan API key. Siapa pun yang dapat mengakses port API dapat mengirim request generate. Untuk deployment publik, disarankan menambahkan API key, rate limit, pembatasan IP, HTTPS/reverse proxy, dan validasi request.
