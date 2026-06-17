# POC: Integrasi Apache APISIX & ADC

> Proof of Concept untuk implementasi API Gateway menggunakan Apache APISIX dengan manajemen konfigurasi deklaratif melalui API Declarative CLI (ADC).

## Gambaran Umum

Project ini merupakan Proof of Concept (POC) untuk mengimplementasikan **Apache APISIX** sebagai API Gateway di lingkungan Universitas Sebelas Maret (UNS). POC ini menggunakan **ADC (API Declarative CLI)** untuk mengelola konfigurasi APISIX secara deklaratif, sehingga sangat mendukung pendekatan **GitOps**.

### Fitur POC

| Fitur | Status | Keterangan |
|-------|--------|------------|
| Routing API Dasar | ✅ Selesai | Route ke backend dengan path rewriting |
| RBAC (Role-Based Access Control) | 🔄 Rencana | Autentikasi & otorisasi per role |
| Response Filtering | 🔄 Rencana | Filter field rahasia dari response |
| API Composition | 🔄 Rencana | Gabungkan beberapa backend |

## Arsitektur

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

## Komponen

| Komponen | Fungsi | Port |
|----------|--------|------|
| **Apache APISIX** | API Gateway (Data Plane) | 9080 (API), 9180 (Admin) |
| **Etcd** | Database konfigurasi (Control Plane) | 2379 |
| **ADC** | CLI untuk manajemen konfigurasi deklaratif | - |
| **mock-httpbin** | Backend simulasi untuk testing | 7000 |

## Prasyarat

- [Docker](https://docs.docker.com/get-docker/) & [Docker Compose](https://docs.docker.com/compose/install/)
- [Node.js](https://nodejs.org/) (untuk ADC)
- Terminal / Command Line

## Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/adamfahmil96/apisix-adc-poc.git
cd apisix-adc-poc
```

### 2. Jalankan Infrastruktur

```bash
docker compose up -d
```

Verifikasi container berjalan:

```bash
docker ps
```

Expected output:

```
CONTAINER ID   IMAGE                         STATUS         PORTS
xxx            apache/apisix:3.16.0-debian   Up x minutes   0.0.0.0:9080->9080/tcp, 0.0.0.0:9180->9180/tcp
xxx            bitnamilegacy/etcd:3.5.11     Up x minutes   0.0.0.0:2379->2379/tcp
xxx            kennethreitz/httpbin           Up x minutes   0.0.0.0:7000->80/tcp
```

### 3. Install ADC

```bash
curl -sL "https://run.api7.ai/adc/install" | sh
```

### 4. Konfigurasi ADC

**Option A: Environment Variables**

```bash
export ADC_BACKEND=apisix
export ADC_SERVER=http://localhost:9180
export ADC_TOKEN=edd1c9f034335f136f87ad84b625c8f1
```

**Option B: File Konfigurasi**

Buat file `.adc.yaml` di root project:

```yaml
server: http://localhost:9180
token: edd1c9f034335f136f87ad84b625c8f1
```

## Penggunaan

### Cek Selisih Konfigurasi

```bash
adc diff -f apisix.yaml
```

### Sinkronisasi Konfigurasi

```bash
adc sync -f apisix.yaml
```

### Test API

```bash
curl http://localhost:9080/api/httpbin/get
```

Expected response:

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

## Struktur File

```
apisix-adc-poc/
├── docs/
│   ├── knowledge_base.md      # Base knowledge POC
│   └── LEARNING_JOURNAL.md    # Dokumentasi pembelajaran
├── apisix.yaml                # Definisi route, service, upstream (ADC)
├── config.yaml                # Konfigurasi APISIX
├── docker-compose.yml         # Orkestrasi container
├── .adc.yaml                  # Konfigurasi ADC (opsional)
└── README.md                  # File ini
```

## Konfigurasi

### config.yaml

Konfigurasi utama APISIX yang di-mount ke container:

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

### apisix.yaml

File deklaratif yang dikelola ADC:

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

## Troubleshooting

| Error | Penyebab | Solusi |
|-------|----------|--------|
| `volumes must be a array` | Tidak ada spasi setelah `-` | Tambah spasi: `- ./config.yaml:...` |
| `unknown key "name"` | ADC tidak mengenali key root | Hapus `name`/`version` dari root |
| `Unrecognized key: "uri"` | ADC mengharapkan `uris` (array) | Ubah `uri` menjadi `uris` |
| `401 Unauthorized` | Token salah | Pastikan `ADC_TOKEN` benar |
| `404 Route Not Found` (JSON) | Route belum di-sync | Jalankan `adc sync` |
| `404 Not Found` (HTML) | Path tidak dikenali backend | Gunakan `proxy-rewrite` |

## Dokumentasi

- [Knowledge Base](docs/knowledge_base.md) - Base knowledge POC
- [Learning Journal](docs/LEARNING_JOURNAL.md) - Dokumentasi pembelajaran detail

## Referensi

- [Apache APISIX Documentation](https://apisix.apache.org/docs/)
- [ADC Documentation](https://docs.api7.ai/enterprise/reference/adc)
- [APISIX Plugin Hub](https://apisix.apache.org/docs/apisix/plugins/batch-requests/)
- [Etcd Documentation](https://etcd.io/docs/)

## License

MIT

## Author

**Muhammad Adam Fahmil 'Ilmi**
- GitHub: [@adamfahmil96](https://github.com/adamfahmil96)
- LinkedIn: [adamfahmil](https://www.linkedin.com/in/adamfahmil/)
