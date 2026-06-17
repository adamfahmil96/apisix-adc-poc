Knowledge Base: Proof of Concept (POC) Integrasi Apache APISIX & ADC
====================================================================

1\. Arsitektur Dasar Sistem
---------------------------

POC ini menggunakan pendekatan infrastruktur berbasis _container_ (Docker) untuk membangun API Gateway yang terisolasi, modular, dan portabel. Komponen utama meliputi:

*   **Apache APISIX**: Berfungsi sebagai komponen Data Plane dan API Gateway utama yang mengelola serta merutekan seluruh lalu lintas masuk (seperti `api.uns.ac.id`) ke sistem backend internal. APISIX bekerja di atas NGINX/OpenResty dan didesain memiliki performa tinggi.

*   **Etcd**: Sistem penyimpanan _key-value_ yang bertindak sebagai database pusat konfigurasi (sebagai _Control Plane_). APISIX membaca seluruh konfigurasi secara _real-time_ dari sini sehingga tidak diperlukan proses _restart_ setiap kali ada perubahan aturan API.

*   **Backend Sistem / Upstream**: Sistem-sistem target (seperti SIAKAD, Kepegawaian, dll.) yang bisa menggunakan framework seperti Django atau Laravel. (Pada tahap awal uji coba _routing_, _image_ Docker `kennethreitz/httpbin` sering digunakan sebagai sistem pemantul sementara).

*   **Dashboard GUI Custom:** Aplikasi web kustom (Laravel/Django) yang dirancang untuk menjadi antarmuka tata kelola administrator. Fungsinya bukan untuk terhubung langsung ke database APISIX, melainkan mencetak dan mengatur aturan dalam format file YAML, lalu memicu ADC.

2\. API Declarative CLI (ADC)
-----------------------------

ADC adalah antarmuka baris perintah (CLI) yang disediakan oleh API7 untuk mengelola status konfigurasi Apache APISIX secara deklaratif, sehingga sangat mendukung pendekatan GitOps.

*   **Cara Kerja**: Admin (atau GUI Web) hanya perlu mendefinisikan hasil akhir dari API (rute, _upstream_, dan plugin) dalam file YAML (seperti `apisix.yaml`). ADC akan membandingkan isi file ini dengan konfigurasi aktual APISIX yang berjalan, lalu melakukan penyesuaian.

*   **Sintaks ADC**: Perintah `adc diff -f apisix.yaml` digunakan untuk mengecek selisih (_drift_) aturan yang ada, sementara `adc sync -f apisix.yaml` adalah perintah ajaib yang mendorong konfigurasi lokal langsung ke server APISIX.

*   **Keamanan & Koneksi**: ADC memerlukan pendefinisian variabel lingkungan (_environment variables_) lokal seperti `ADC_SERVER` (berisi alamat Admin API APISIX) dan token otentikasi agar bisa berkomunikasi secara sah.

3\. Jawaban atas Kebutuhan POC (Features Requirement)
-----------------------------------------------------

### A. Role-Based Access Control (RBAC)

APISIX mampu menerapkan batasan berbasis peran (_Role-Based Access Control_) pada tiap-tiap API secara independen menggunakan pendekatan rantai otentikasi:

1.  **Otentikasi**: Plugin `jwt-auth` memastikan pengguna memiliki token yang sah, atau `key-auth` untuk akses menggunakan token API.

2.  **Otorisasi Lanjutan**: Plugin `consumer-restriction` digunakan setelah token divalidasi. Plugin ini memungkinkan administrator membuat _whitelist_ atau _blacklist_ nama konsumen/grup, bahkan membatasi metode HTTP tertentu per peran (misalnya: Mahasiswa dilarang POST ke API Keuangan). Alternatif lain, APISIX memiliki plugin bawaan `authz-casbin` yang mengimplementasikan kerangka kebijakan akses Casbin yang lebih mutakhir (RBAC, ABAC, ACL).

### B. Manipulasi dan Filter Respons (Response Filtering)

Sistem ini mampu memfilter struktur balasan data JSON sebelum tiba di pengguna akhir:

*   **Plugin response-rewrite**: Digunakan untuk modifikasi respons sederhana seperti mengubah status kode, menambah _header_, atau mengganti statis keseluruhan badan/payload respons.

*   **Custom Lua via serverless-post-function**: Untuk menghapus variabel (field) rahasia pada respons JSON yang dinamis, fungsi ini disematkan di fase `body_filter` APISIX. Di dalamnya, skrip Lua menggunakan perintah bawaan APISIX `core.response.hold_body_chunk(ctx)` untuk menampung bagian-bagian respons asinkron menjadi JSON utuh. Setelah itu, pustaka Lua mengubahnya, menghapus bagian rahasia, lalu mengirim balasan yang telah tersensor secara akurat.

### C. Agregasi API (API Composition)

Untuk kasus di mana satu titik kumpul (endpoint baru) bertugas memanggil sistem A, B, dan C, lalu menggabungkannya:

*   **Plugin batch-requests**: Fitur bawaan APISIX yang memungkinkan klien merangkum bermacam-macam request API secara majemuk dan mengirimnya ke HTTP _pipeline_ dalam satu tarikan.

*   **Paralel API (ngx.location.capture_multi)**: Kita juga bisa menugaskan plugin Serverless kustom pada _route_ tanpa _upstream_. Dengan memanfaatkan arsitektur inti OpenResty, APISIX sanggup menembakkan permintaan HTTP internal secara masif dan bersamaan ke banyak sistem mikro. NGINX Lua lalu menangkap _response_ dari berbagai mesin tersebut di dalam memorinya, dan memformulasikannya dalam wujud JSON tunggal yang merangkum hasil keseluruhan API kepada klien.

4\. Konfigurasi Pendukung
-------------------------

Agar skema ini beroperasi, konfigurasi `config.yaml` pada sisi APISIX (bukan file sinkronisasi rute ADC) perlu mengarahkan `host` koneksi ke sistem _database_ Etcd internal pada port 2379. Selain itu, APISIX juga harus mendefinisikan kunci rahasia (_secret key_) pada `admin_key` agar ADC dapat diotorisasi untuk menulis aturan. File pendukung ini dan semua image diorkestrasikan menggunakan `docker-compose.yml` agar setiap elemen bisa hidup pada sub-jaringan Docker yang sama.
