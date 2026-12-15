# SiberHarian — Platform Pemantauan & Analisis CTI (CSIRT Diskominfo Jatim)

**SiberHarian** adalah aplikasi web dan *pipeline* kecerdasan ancaman siber (*Cyber Threat Intelligence* / CTI) untuk **CSIRT Diskominfo Provinsi Jawa Timur**. Sistem ini mengumpulkan berita keamanan siber dari berbagai sumber RSS, menyaring relevansi dan duplikasi, merangkum konten dengan Google Gemini API, memetakan insiden ke standar keamanan siber internasional (MITRE ATT&CK, MITRE D3FEND, NIST SP 800-53 / CSF 2.0, dan taksonomi MISP/eCSIRT), serta menyajikan hasilnya melalui portal publik dan dashboard operasional admin.

---

## Fitur Utama

### 1. Pipeline Pengumpulan, Filter & Deduplikasi Berita
- **Scraping RSS & Ekstraksi Konten** (`src/scraper/`): Mengambil umpan berita keamanan siber (nasional, internasional, dan Google News) serta mengekstrak isi artikel.
- **Klasifikasi Relevansi** (`src/classifier/relevance_classifier.py`): Menyaring artikel berdasarkan kata kunci spesifik dan general yang dapat dikelola dari panel pengaturan.
- **Deduplikasi Hybrid** (`src/dedup/deduplicator.py`): Menghindari pemrosesan ulang berita yang sudah tersimpan atau memiliki kemiripan tinggi.

### 2. Perangkuman AI & Manajemen Kuota Gemini
- **Perangkuman Berita** (`src/summarizer/llm_summarizer.py`): Menghasilkan ringkasan terstruktur dan uraian fakta insiden.
- **Adapter LLM & Rate Limiter** (`src/utils/llm_adapter.py`): Mendukung rotasi multi-API key (`GEMINI_API_KEY` dipisahkan koma), *proactive rate limiting*, serta fallback model otomatis.

### 3. Analisis CTI Multi-Agen & RAG
- **Pemetaan Standar CTI** (`src/cti/`): Mengindeks dan memetakan referensi resmi **MITRE ATT&CK Enterprise (STIX 2.1)**, **MITRE D3FEND**, **NIST OSCAL (SP 800-53 Rev 5 & CSF 2.0)**, serta **MISP / eCSIRT Incident Taxonomy**.
- **Analisis Tren & Wilayah** (`src/analytics/cti_agents.py`, `src/analytics/trend_analyzer.py`, `src/analytics/rag_engine.py`):
  - Penyusunan analisis tren insiden mingguan, alur & vektor serangan, serta klasifikasi 11 kategori eCSIRT.
  - Deteksi tren isu wilayah Jawa Timur dan nasional.
  - Radar CVE *watchlist* dan distribusi taktik MITRE ATT&CK.

### 4. Portal Publik & Dashboard Admin
- **Portal Publik** (`/`): Menampilkan ringkasan berita terbaru (`/api/beranda`), arsip berita (`/api/arsip`), tren siber (`/api/tren`), statistik publik untuk masyarakat (`/api/statistik-publik`), dan ensiklopedia referensi keamanan siber (`/api/ensiklopedia`).
- **Panel Operasional Admin** (`/admin`, `/login`): Dilindungi autentikasi berbasis sesi (`bcrypt` & `SESSION_SECRET`) dengan peran `superadmin` dan `viewer`:
  - Eksekusi pipeline dan pemantauan log secara *real-time* melalui SSE (`/api/run`, `/api/stream`, `/api/cancel`).
  - Pengelolaan pengaturan API key, sumber RSS, dan filter kata kunci (2 tab: *Kata Kunci Spesifik* & *Kata Kunci General*).
  - Kustomisasi dan reset *prompt* AI (`/api/settings/prompts`).
  - Pembaruan referensi CTI dari sumber resmi secara atomik dengan validasi *drop guard* dan *incremental re-embedding* (`/api/settings/update-references`).
  - Pembersihan otomatis file log yang berusia lebih dari 14 hari (`src/utils/logger.py`).

---

## Struktur Proyek

```text
.
├── config/
│   ├── config.yaml              # Konfigurasi utama model LLM, pipeline, & analisis CTI
│   ├── prompts/                 # Template prompt AI (klasifikasi, ringkasan, SITREP, wilayah)
│   └── rules/                   # Aturan kata kunci Jawa Timur, sektor, vektor, & statistik publik
├── data/
│   └── state.db                 # Basis data SQLite (berita, tren, pengaturan, akun admin)
├── logs/                        # Log aplikasi harian (retensi otomatis 14 hari)
├── src/
│   ├── analytics/               # Agen CTI, RAG engine, analisis tren, & lookup ensiklopedia
│   ├── classifier/              # Klasifikasi relevansi artikel
│   ├── cti/                     # Downloader, preparer, vector store, & updater referensi CTI
│   ├── dedup/                   # Deteksi duplikasi hybrid
│   ├── scraper/                 # Pengambilan RSS, ekstraksi artikel, & pemeriksaan robots.txt
│   ├── storage/                 # Skema SQLite, akses data dashboard, intelijen, & D3FEND
│   ├── summarizer/              # Perangkuman berita berbasis LLM
│   ├── utils/                   # Adapter LLM/embedding, HTTP client, logger, & settings manager
│   ├── web/                     # Aplikasi FastAPI, autentikasi, router API, static JS, & template HTML
│   └── pipeline_harian.py       # Orkestrasi pipeline pengumpulan & deduplikasi berita harian
├── .env.example                 # Contoh variabel lingkungan
└── requirements.txt             # Daftar dependensi Python
```

---

## Instalasi & Menjalankan Aplikasi

### 1. Prasyarat
- Python 3.12+
- Google Gemini API Key (dari Google AI Studio)

### 2. Instalasi Dependensi
```bash
pip install -r requirements.txt
```

### 3. Konfigurasi Lingkungan (`.env`)
Salin `.env.example` menjadi `.env`, lalu isi variabel yang diperlukan:
```bash
cp .env.example .env
```
Variabel penting di `.env`:
- `GEMINI_API_KEY`: Satu atau beberapa API key Gemini (pisahkan dengan koma untuk rotasi otomatis).
- `SESSION_SECRET`: String acak minimal 32 karakter untuk keamanan sesi web (wajib diisi).
- `ADMIN_USERNAME` & `ADMIN_PASSWORD`: Kredensial akun `superadmin` awal saat inisialisasi database baru.
- `VIEWER_PASSWORD` *(opsional)*: Mengaktifkan akun `viewer` bila diisi.
- `HOST` & `PORT`: Alamat dan port server web (default `0.0.0.0:8000`).

### 4. Menjalankan Server Web
```bash
uvicorn src.web.app:app --host 0.0.0.0 --port 8000
```
Setelah berjalan, akses:
- **Portal Publik:** `http://localhost:8000/`
- **Login & Dashboard Admin:** `http://localhost:8000/login`

---

## Daftar Endpoint API Utama

| Kategori | Method & Path | Deskripsi |
| :--- | :--- | :--- |
| **Halaman Web** | `GET /`, `GET /login`, `GET /admin` | Portal publik, halaman login, dan dashboard admin |
| **Autentikasi** | `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/status` | Manajemen sesi login admin |
| **Data Publik** | `GET /api/beranda`, `GET /api/arsip`, `GET /api/tren`, `GET /api/statistik-publik`, `GET /api/ensiklopedia` | Data berita, arsip, analisis tren, statistik publik, dan ensiklopedia CTI |
| **Pipeline** | `POST /api/run`, `GET /api/stream`, `POST /api/cancel` | Menjalankan, memantau log streaming, dan membatalkan pipeline |
| **Pengaturan** | `GET/POST /api/settings`, `POST /api/settings/prompts`, `POST /api/settings/rss`, `POST /api/settings/test-key`, `GET /api/settings/references-info`, `POST /api/settings/update-references` | Pengelolaan konfigurasi sistem, prompt AI, sumber RSS, uji API key, dan pembaruan referensi CTI |
