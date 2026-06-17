# Learning Journal: POC Integrasi Apache APISIX & ADC

Dokumentasi ini mencatat proses pembelajaran Proof of Concept (POC) integrasi Apache APISIX dengan API Declarative CLI (ADC).

---

## Daftar Isi

1. [Tujuan POC](#1-tujuan-poc)
2. [Arsitektur Sistem](#2-arsitektur-sistem)
3. [Komponen Utama](#3-komponen-utama)
4. [Langkah Implementasi](#4-langkah-implementasi)
5. [Troubleshooting](#5-troubleshooting)
6. [Konsep yang Dipelajari](#6-konsep-yang-dipelajari)
7. [Referensi](#7-referensi)

---

## 1. Tujuan POC

POC ini bertujuan untuk mempelajari dan membuktikan bahwa Apache APISIX dapat digunakan sebagai API Gateway untuk mengelola lalu lintas API di lingkungan perusahaan dengan contoh kasus adalah Universitas Sebelas Maret (UNS).

**Fitur yang akan diuji:**
- Routing API dasar
- Role-Based Access Control (RBAC)
- Response Filtering
- API Composition

---

## 2. Arsitektur Sistem

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│   ADC (CLI)     │────▶│  APISIX Admin   │────▶│     Etcd        │
│                 │     │     API         │     │  (Config DB)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│                 │     │                 │     │                 │
│     Klien       │────▶│  Apache APISIX  │────▶│  Backend        │
│   (curl/app)    │     │  (API Gateway)  │     │  (mock-httpbin) │
│                 │     │                 │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

**Alur Kerja:**
1. Admin mendefinisikan konfigurasi dalam file `apisix.yaml`
2. ADC membaca file YAML dan membandingkan dengan konfigurasi aktual di APISIX
3. ADC melakukan sinkronisasi (`sync`) untuk menerapkan perubahan ke APISIX
4. Klien mengirim request ke APISIX (port 9080)
5. APISIX merutekan request ke backend berdasarkan konfigurasi yang tersimpan di Etcd

---

## 3. Komponen Utama

### 3.1 Apache APISIX
- **Fungsi:** API Gateway (Data Plane)
- **Port:** 9080 (API Publik), 9180 (Admin API)
- **Keunggulan:** Performa tinggi, konfigurasi real-time tanpa restart

### 3.2 Etcd
- **Fungsi:** Database konfigurasi (Control Plane)
- **Port:** 2379
- **Keunggulan:** Penyimpanan key-value yang konsisten dan distributed

### 3.3 ADC (API Declarative CLI)
- **Fungsi:** CLI untuk mengelola konfigurasi APISIX secara deklaratif
- **Perintah Utama:**
  - `adc diff -f apisix.yaml` → Cek selisih konfigurasi
  - `adc sync -f apisix.yaml` → Push konfigurasi ke APISIX

### 3.4 Backend (Upstream)
- **Fungsi:** Sistem target yang menerima request dari APISIX
- **Contoh:** mock-httpbin, SIAKAD, Kepegawaian, dll.

---

## 4. Langkah Implementasi

### 4.1 Prasyarat

- Docker & Docker Compose terinstall
- Node.js terinstall (untuk ADC)
- Terminal / Command Line

### 4.2 Setup Infrastruktur

**1. Buat file `docker-compose.yml`:**

```yaml
networks:
  apisix-net:
    driver: bridge

services:
  etcd:
    image: bitnamilegacy/etcd:3.5.11
    environment:
      ALLOW_NONE_AUTHENTICATION: "yes"
      ETCD_ENABLE_V2: "true"
    ports:
      - "2379:2379"
    networks:
      - apisix-net

  apisix:
    image: apache/apisix:3.16.0-debian
    depends_on:
      - etcd
    ports:
      - "9080:9080"
      - "9180:9180"
    volumes:
      - ./config.yaml:/usr/local/apisix/conf/config.yaml:ro
    networks:
      - apisix-net

  mock-httpbin:
    image: kennethreitz/httpbin
    ports:
      - "7000:80"
    networks:
      - apisix-net
```

**2. Buat file `config.yaml`:**

```yaml
apisix:
  node_listen: 9080
deployment:
  admin:
    allow_admin:
      - 0.0.0.0/0
    admin_key:
      - name: "admin"
        key: edd1c9f034335f136f87ad84b625c8f1
        role: admin
  etcd:
    host:
      - "http://etcd:2379"
    prefix: "/apisix"
    timeout: 30
```

**3. Jalankan container:**

```bash
docker compose up -d
```

### 4.3 Install & Konfigurasi ADC

**1. Install ADC:**

```bash
curl -sL "https://run.api7.ai/adc/install" | sh
```

**2. Set environment variables:**

```bash
export ADC_BACKEND=apisix
export ADC_SERVER=http://localhost:9180
export ADC_TOKEN=edd1c9f034335f136f87ad84b625c8f1
```

**Atau buat file `.adc.yaml`:**

```yaml
server: http://localhost:9180
token: edd1c9f034335f136f87ad84b625c8f1
```

### 4.4 Definisikan Route

**Buat file `apisix.yaml`:**

```yaml
services:
  - name: httpbin-service
    upstream:
      name: mock-httpbin-upstream
      nodes:
        - host: mock-httpbin
          port: 80
          weight: 1
    routes:
      - name: get-httpbin-route
        uris:
          - "/api/httpbin/*"
          - "/api/httpbin"
        methods:
          - GET
        plugins:
          proxy-rewrite:
            regex_uri:
              - "^/api/httpbin/(.*)"
              - "/$1"
```

### 4.5 Sinkronisasi & Testing

**1. Cek selisih konfigurasi:**

```bash
adc diff -f apisix.yaml
```

**2. Push konfigurasi ke APISIX:**

```bash
adc sync -f apisix.yaml
```

**3. Test route:**

```bash
curl http://localhost:9080/api/httpbin/get
```

**Expected Response:**

```json
{
  "args": {},
  "headers": {
    "Accept": "*/*",
    "Host": "localhost:9080",
    "User-Agent": "curl/8.18.0",
    "X-Forwarded-Host": "localhost"
  },
  "origin": "172.19.0.1",
  "url": "http://localhost/get"
}
```

---

## 5. Troubleshooting

### 5.1 Error: `volumes must be a array`

**Penyebab:** Tidak ada spasi setelah tanda strip `-` pada definisi volumes.

**Salah:**
```yaml
volumes:
  -./config.yaml:/usr/local/apisix/conf/config.yaml:ro
```

**Benar:**
```yaml
volumes:
  - ./config.yaml:/usr/local/apisix/conf/config.yaml:ro
```

### 5.2 Error: `unknown key "name"` di ADC

**Penyebab:** ADC tidak mengenali key `name` dan `version` di level root file YAML.

**Solusi:** Hapus `name` dan `version` dari level root. Langsung definisikan `services` atau `routes`.

### 5.3 Error: `Unrecognized key: "uri"`

**Penyebab:** ADC menggunakan `uris` (array), bukan `uri` (string).

**Salah:**
```yaml
uri: "/api/httpbin"
```

**Benar:**
```yaml
uris:
  - "/api/httpbin"
```

### 5.4 Error: `401 Unauthorized`

**Penyebab:** ADC tidak bisa autentikasi ke APISIX Admin API.

**Solusi:**
1. Pastikan environment variable `ADC_TOKEN` sudah diset (bukan `ADC_API_KEY`)
2. Token harus sama dengan `admin_key` di `config.yaml`

```bash
export ADC_TOKEN=edd1c9f034335f136f87ad84b625c8f1
```

### 5.5 Error: `404 Route Not Found` (JSON response)

**Penyebab:** Route belum di-sync ke APISIX.

**Solusi:** Jalankan `adc sync -f apisix.yaml` terlebih dahulu.

### 5.6 Error: `404 Not Found` (HTML response)

**Penyebab:** Request berhasil di-route ke backend, tapi path tidak dikenali oleh backend.

**Solusi:** Gunakan plugin `proxy-rewrite` untuk mengubah path sebelum dikirim ke upstream.

```yaml
plugins:
  proxy-rewrite:
    regex_uri:
      - "^/api/httpbin/(.*)"
      - "/$1"
```

---

## 6. Konsep yang Dipelajari

### 6.1 API Gateway

API Gateway adalah pola arsitektur yang bertindak sebagai titik masuk tunggal untuk semua klien. Fungsinya:
- Routing request ke service yang tepat
- Autentikasi dan otorisasi
- Rate limiting
- Logging dan monitoring

### 6.2 Declarative Configuration

ADC menggunakan pendekatan deklaratif, artinya:
- Admin mendefinisikan **apa yang diinginkan** (bukan bagaimana caranya)
- ADC menangani proses sinkronisasi ke APISIX
- Mendukung pendekatan GitOps (konfigurasi disimpan di version control)

### 6.3 Proxy Rewrite

Plugin `proxy-rewrite` memungkinkan modifikasi request sebelum dikirim ke upstream:
- Mengubah URI path
- Menambah/menghapus header
- Mengubah host header

### 6.4 Upstream & Nodes

- **Upstream:** Kumpulan backend server yang menangani request
- **Nodes:** Individual backend server dalam upstream
- **Load Balancing:** Distribusi request ke beberapa node (roundrobin, ewma, chash)

---

## 7. Referensi

- [Apache APISIX Documentation](https://apisix.apache.org/docs/)
- [ADC Documentation](https://docs.api7.ai/enterprise/reference/adc)
- [APISIX Plugin Hub](https://apisix.apache.org/docs/apisix/plugins/batch-requests/)
- [Etcd Documentation](https://etcd.io/docs/)

---

## Catatan Pembelajaran

### Apa yang Berhasil Dilakukan:
1. Setup infrastruktur APISIX + Etcd + Backend menggunakan Docker Compose
2. Install dan konfigurasi ADC
3. Membuat file konfigurasi `apisix.yaml` dengan format yang benar
4. Melakukan sinkronisasi konfigurasi dari ADC ke APISIX
5. Menggunakan plugin `proxy-rewrite` untuk modifikasi path

### Apa yang Perlu Dipelajari Selanjutnya:
1. RBAC (Role-Based Access Control) dengan `key-auth` dan `consumer-restriction`
2. Response Filtering dengan `response-rewrite` dan custom Lua
3. API Composition dengan `batch-requests` dan `ngx.location.capture_multi`
4. Monitoring dan Logging
5. SSL/TLS termination

---

*Dokumentasi ini dibuat berdasarkan proses pembelajaran POC Integrasi Apache APISIX & ADC.*
