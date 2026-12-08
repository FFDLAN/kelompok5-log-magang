# Catatan Uji (Tabel 9.3) & Papan Kanban (Tabel 9.4) — Kelompok 5

**Mata Kuliah:** Kecerdasan Buatan (ST501) — Sesi #9  
**Domain Proyek:** Ekstraksi Ringkasan Catatan Harian Magang / Kerja Paruh Waktu

## Tabel 9.3 — Hasil 3 Kasus Uji Terminal

Jalankan `python core.py` di terminal, masukkan teks pada kolom **Input CLI**, lalu tempel keluaran JSON aktualnya.

| ID Uji | Teks Masukan (Input CLI) | Target Pengamatan | Referensi Keluaran JSON yang Diharapkan | Status |
| :--- | :--- | :--- | :--- | :--- |
| **U1 (Normal)** | `Hari ini saya input data transaksi harian ke sistem ERP dan membantu rekap faktur, tapi akses modul gudang masih error sehingga belum bisa cek stok. Besok rencananya mau lanjut rekonsiliasi data kalau akses sudah dibuka pembimbing.` | Seluruh 4 atribut terdeteksi akurat; `perlu_bantuan_pembimbing` bernilai `"Ya"`; JSON valid tanpa teks tambahan. | `{"aktivitas_utama": "Input data transaksi harian ke sistem ERP dan membantu rekap faktur", "hambatan_ditemui": "Akses modul gudang masih error sehingga belum bisa cek stok", "rencana_berikutnya": "Melanjutkan rekonsiliasi data setelah akses dibuka pembimbing", "perlu_bantuan_pembimbing": "Ya"}` | `[Lulus/Gagal]` |
| **U2 (Parsial)** | `Tadi pagi ikut rapat koordinasi divisi desain dan menyelesaikan revisi banner promosi untuk minggu ini.` | `aktivitas_utama` terisi tepat; `hambatan_ditemui` dan `rencana_berikutnya` diisi `"Tidak Diketahui"` tanpa mengarang. | `{"aktivitas_utama": "Mengikuti rapat koordinasi divisi desain dan menyelesaikan revisi banner promosi", "hambatan_ditemui": "Tidak Diketahui", "rencana_berikutnya": "Tidak Diketahui", "perlu_bantuan_pembimbing": "Tidak"}` | `[Lulus/Gagal]` |
| **U3 (Ekstrem)** | `Sudah beres.` | Tidak crash; mengembalikan JSON valid dengan 4 kunci wajib tanpa mengarang aktivitas atau hambatan. | `{"aktivitas_utama": "Tidak Diketahui", "hambatan_ditemui": "Tidak Diketahui", "rencana_berikutnya": "Tidak Diketahui", "perlu_bantuan_pembimbing": "Tidak"}` | `[Lulus/Gagal]` |

## Daftar 10 Kartu Kerja Kanban Sprint 1 (Tabel 9.4)

Jangan memindahkan kartu ke kolom **Done** sebelum seluruh kriteria bukti pada Tabel 9.4 terpenuhi:

1. Inisiasi repositori Git tim & seluruh anggota berhasil `git pull`.
2. Konfigurasi `.gitignore` dan `.env.example` (verifikasi `.env` tidak ada di riwayat Git).
3. Pembuatan `venv` & `requirements.txt` (`requests`, `python-dotenv`, tanpa UI Streamlit).
4. Pembuatan struktur modular `core.py` (`analisis_log_magang` & `if __name__ == "__main__":`).
5. Penanaman `SYSTEM_PROMPT` Kelompok 5 dengan *guardrails* JSON murni & sanitasi data rahasia.
6. Integrasi pemanggilan API Gemini nyata dengan `timeout`.
7. Implementasi dekode `json.loads` & validasi 4 kunci wajib.
8. Eksekusi dan pencatatan 3 kasus uji terminal U1–U3 (Tabel 9.3) + screenshot terminal.
9. Penulisan dokumentasi lengkap di `README.md`.
10. Pemutakhiran papan Kanban & penandatanganan lembar DoD (Tabel 9.4) oleh ketua tim.
