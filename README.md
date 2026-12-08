# Kelompok 5 — Ekstraksi Ringkasan Catatan Harian Magang / Kerja Paruh Waktu

**Mata Kuliah:** Kecerdasan Buatan (ST501) — Sesi #9  
**Tugas:** Membangun Core Logic Purwarupa (Sprint 1)

Modul *core logic* untuk mengekstrak catatan harian bebas mahasiswa magang atau pekerja paruh waktu menjadi JSON terstruktur (`aktivitas_utama`, `hambatan_ditemui`, `rencana_berikutnya`, dan `perlu_bantuan_pembimbing`) dengan pengaman *guardrails* dan *human-in-the-loop*.

## Struktur Repositori (Subbab 9.2 & Tabel 9.2.2)

```text
kelompok5-log-magang/
├── core.py            # Otak sistem: SYSTEM_PROMPT, sanitasi data, panggilan API Gemini, & CLI uji
├── app.py             # Dikosongkan pada Sprint 1 (antarmuka Streamlit ditunda ke Sprint 2)
├── .env.example       # Template variabel lingkungan (tanpa kunci API asli)
├── .gitignore         # Perisai keamanan agar .env & venv tidak ter-commit ke Git
├── requirements.txt   # Dependensi inti (requests, python-dotenv)
├── catatan_uji.md     # Tabel 9.3 (3 kasus uji U1–U3) & 10 kartu Kanban (Tabel 9.4)
└── README.md          # Dokumentasi instalasi & pengujian terminal
```

## Panduan Instalasi & Pengujian di Terminal

1. **Clone repositori tim**
   ```bash
   git clone <https://github.com/FFDLAN/kelompok5-log-magang.git>
   cd kelompok5-log-magang
   ```

2. **Buat dan aktifkan Virtual Environment (`venv`)**
   - **Windows (PowerShell / CMD):**
     ```bash
     python -m venv .venv
     .venv\Scripts\activate
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Instal dependensi inti**
   ```bash
   pip install -r requirements.txt
   ```

4. **Salin `.env.example` menjadi `.env`**
   Isi `GEMINI_API_KEY` secara lokal di file `.env` (jangan pernah memasukkan kunci API ke Git, commit message, README, atau tangkapan layar):
   ```bash
   cp .env.example .env
   ```

5. **Jalankan `python core.py`**
   ```bash
   python core.py
   ```
   Pastikan berkas `.env` tidak terlacak oleh Git:
   ```bash
   git status
   ```

## Paket Deliverable Sprint 1

1. Tautan repositori Git tim (tanpa berkas `.env`).
2. Tangkapan layar keluaran JSON valid di terminal (`python core.py`).
3. Tabel 9.3 (3 kasus uji U1–U3) terisi.
4. Lembar Definition of Done / Tabel 9.4 bertanda tangan ketua tim serta papan Kanban termutakhirkan.
