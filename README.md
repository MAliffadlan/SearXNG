# 🔍 Self-Hosted SearXNG with FRP (Fast Reverse Proxy)

Repository ini berisi konfigurasi deployment untuk mesin pencari privat **SearXNG** yang terhubung secara hybrid menggunakan **FRP (Fast Reverse Proxy)**. Konfigurasi ini memungkinkan instans SearXNG lokal diakses secara aman dari internet publik melewati limitasi CGNAT (Carrier-Grade NAT) tanpa perlu membuka port (*port-forwarding*) pada router domestik.

## 🌐 Arsitektur Jaringan

```mermaid
graph LR
    User([Pengguna]) -->|HTTPS| Cloudflare[Cloudflare DNS & SSL]
    Cloudflare -->|HTTP| VPS[VPS Publik - FRPS]
    VPS -->|FRP Tunnel| HomeRouter[Router Domestik - CGNAT]
    HomeRouter -->|Docker Network| FRPC[FRP Client Container]
    FRPC -->|Local Proxy| SearXNG[SearXNG Container]
    SearXNG <--> Valkey[(Valkey/Redis Cache)]
```

## 🛠️ Persyaratan Sistem

* **Docker & Docker Compose** terpasang di server lokal.
* **FRP Server (FRPS)** berjalan pada VPS publik dengan port `7000` terbuka.
* Domain publik yang diarahkan ke IP VPS publik.

## 🚀 Panduan Setup & Jalankan

### 1. Kloning Repository
```bash
git clone https://github.com/MAliffadlan/SearXNG.git
cd SearXNG
```

### 2. Konfigurasi SearXNG
Salin template konfigurasi SearXNG dan sesuaikan pengaturannya (seperti `secret_key`):
```bash
cp config/settings.yml.example config/settings.yml
```
> **Penting:** Generate `secret_key` baru menggunakan perintah:
> `openssl rand -hex 32` dan masukkan ke dalam `config/settings.yml`.

### 3. Konfigurasi FRP Client (FRPC)
Salin template konfigurasi FRPC dan masukkan token autentikasi server FRP Anda:
```bash
cp frpc.toml.example frpc.toml
```
Sesuaikan detail berikut pada `frpc.toml`:
* `serverAddr`: IP VPS Publik Anda.
* `auth.token`: Token rahasia yang sama dengan konfigurasi `frps.ini`/`frps.toml` di VPS.
* `customDomains`: Domain publik Anda (contoh: `search.domain.com`).

### 4. Jalankan Stack
Pastikan jaringan Docker eksternal yang didefinisikan di `docker-compose.yml` (`proxy-network`) sudah ada, atau ganti dengan jaringan default. Untuk membuat jaringan eksternal:
```bash
docker network create proxy-network
```
Jalankan seluruh layanan menggunakan Docker Compose:
```bash
docker compose up -d
```

## 📦 Isi Layanan Stack

1. **SearXNG**: Mesin pencari privat utama (port internal `8080`).
2. **Redis/Valkey**: Digunakan untuk caching hasil pencarian demi performa optimal.
3. **FRPC**: Menghubungkan SearXNG lokal ke server FRPS di cloud.
4. **Watchtower**: Mengotomatiskan pembaruan citra (image) SearXNG secara berkala.
