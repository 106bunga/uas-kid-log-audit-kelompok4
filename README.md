# Implementasi Sistem Log-Audit Kriptografis (Studi Kasus Koperasi Simpan-Pinjam)

Proyek UAS Mata Kuliah **Keamanan dan Integritas Data** — Semester Gasal 2026/2027  
Program Studi S-1 Sains Data, FMIPA, Universitas Negeri Surabaya

## Identitas Kelompok 4
| Nama Lengkap | NIM |
| :--- | :--- |
| Bunga Desmitha Cahyarani | 25031554106 |
| Rhea Kisi Neysa Kalma | 25031554099 |
| Widhi Fajriyatur Ramdhani | 25031554075 |
| Ananda Nayla Kinanthi Sekartaji | 25031554113 |

## Konfigurasi Eksperimen
- **Config ID:** `6a5a12d4` (`mode_uji_cepat: False`)
- **Seed:** `4999`
- **Jumlah entri (`n_entri`):** `5.000`
- **Ukuran batch Merkle (`ukuran_batch`):** `1.000` (5 checkpoint)
- **Algoritma tanda tangan digital:** `Ed25519` (ukuran tanda tangan: 64 byte)

## Keputusan Desain
- **Serialisasi entri:** JSON kanonik (`sort_keys=True`, `separators=(",", ":")`) hanya pada field `id`, `timestamp`, dan `data` (tidak menyertakan `prev_hash`, `hash`, atau `hmac`).
- **Hash chain & HMAC:** `SHA-256` dan `HMAC-SHA256` atas byte serialisasi entri yang digabung dengan `prev_hash`.
- **Merkle tree (daun ganjil):** Menggandakan elemen terakhir pada lapisan yang berjumlah ganjil (konsisten dengan verifikasi bukti Merkle).
- **Verifikator rantai:** Memeriksa kecocokan `prev_hash` dan `hash_entri`, lalu meneruskan pengecekan memakai `entri["hash"]` agar satu kerusakan tidak menandai seluruh baris sesudahnya.

## Isi Repositori
- `Proyek_KID_2026_Audit_log(1).ipynb` — Notebook implementasi sistem log-audit, 7 skenario serangan, dan evaluasi metrik.
- `konfig_kelompok.json` — Identitas kelompok dan parameter konfigurasi final.
- `grafik1_deteksi.png` — Matriks deteksi serangan terhadap `V-hash`, `V-hmac`, dan `V-ttd`.
- `grafik2_waktu.png` — Grafik perbandingan waktu verifikasi penuh vs bukti Merkle satu entri.

## Ringkasan Hasil Evaluasi
1. **Deteksi Serangan (7 Skenario):**
   - `V-hash`: mendeteksi A1–A4, tetapi **LOLOS** pada A5, A6, dan A7.
   - `V-hmac`: mendeteksi A1–A5, tetapi **LOLOS** pada A6 (kunci HMAC bocor) dan A7 (truncation).
   - `V-ttd`: mendeteksi seluruh skenario **A1–A7** (menggabungkan hash chain, Merkle root, tanda tangan Ed25519, dan jumlah entri pada checkpoint).
   
   ![Matriks Deteksi Serangan](grafik1_deteksi.png)

2. **Akurasi Lokalisasi (`V-hash`):** Seluruh serangan A1–A4 pada indeks sasaran `2500` berhasil dilokalisasi dengan tepat (`±1`).
3. **Efisiensi Verifikasi:**
   - Pada `1.000` entri: verifikasi penuh `10.39 ms` vs bukti Merkle 1 entri `1.60 ms` (**`6.51x` lebih cepat**).
   - Pada `10.000` entri: verifikasi penuh `99.80 ms` vs bukti Merkle 1 entri `1.55 ms` (**`64.26x` lebih cepat**).

   ![Perbandingan Waktu Verifikasi](grafik2_waktu.png)

4. **Overhead Penyimpanan:** Total tambahan `96.06 byte/entri` (`32.00 B` hash rantai + `32.00 B` prev_hash + `32.00 B` HMAC + `0.06 B` tanda tangan checkpoint Ed25519).

## Cara Menjalankan
1. Buka `Proyek_KID_2026_Audit_log(1).ipynb` di Google Colab atau Jupyter Notebook (Python 3.10+).
2. Install dependensi jika belum tersedia:
   ```bash
   pip install cryptography pandas matplotlib
   ```
3. Jalankan seluruh sel secara berurutan dari atas ke bawah.
