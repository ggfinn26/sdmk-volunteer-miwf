---
name: cari-unduh-sumber
description: Mencari literatur atau data, memverifikasi metadata, mengunduh yang legal (akses terbuka), dan mendaftarkannya ke sumber/daftar_sumber.csv. Pakai saat butuh pustaka baru atau data publik. Bila unduhan diblokir (deteksi bot, paywall, captcha), minta Sabilla mengunduhnya sendiri; jangan mencoba menghindari blokir.
---

# cari-unduh-sumber

Dipakai bersama `sumber-wajib`. Hasil akhirnya: berkas ada di `sumber/`, terbaca oleh Claude, dan tercatat di `sumber/daftar_sumber.csv`.

## Batas
- Hanya jalur **legal**: akses terbuka, repositori institusi, preprint, halaman penerbit yang memang bebas, atau berkas yang Sabilla unduh lewat akses kampusnya.
- **Tidak** memakai situs bajakan, tidak menembus paywall, tidak menghindari captcha atau deteksi bot (tidak ada trik pengganti identitas peramban, tidak ada skrip otomasi).
- Setelah **satu kali** gagal karena blokir (HTTP 403/429, captcha, "verify you are human", halaman login): **berhenti** dan minta Sabilla mengunduh. Jangan mengulang berkali-kali.

## Langkah
1. **Cari** lewat WebSearch atau API terbuka. PowerShell (tanpa instal apa pun):
   ```powershell
   $q = [uri]::EscapeDataString("nostalgia concert marketing")
   $r = Invoke-RestMethod "https://api.openalex.org/works?search=$q&filter=open_access.is_oa:true&per-page=10"
   $r.results | ForEach-Object { "$($_.publication_year) | $($_.display_name) | $($_.doi) | $($_.open_access.oa_url)" }
   ```
2. **Verifikasi metadata** sebelum dipakai: cek DOI di Crossref (`https://api.crossref.org/works/<doi>`): judul, penulis, tahun, jurnal harus cocok. Tidak cocok = jangan dipakai.
3. **Unduh** bila ada tautan terbuka:
   ```powershell
   Invoke-WebRequest -Uri "<url>" -OutFile "sumber\Penulis_2024_katakunci.pdf"
   ```
   Cek bahwa berkasnya PDF asli (awalan `%PDF`) dan bukan halaman HTML penghalang.
4. **Baca** berkasnya (judul, abstrak, dan bagian yang akan dikutip). Bila teksnya tidak terbaca (hasil pindai), minta versi yang lebih jelas.
5. **Daftarkan** di `sumber/daftar_sumber.csv`: id, rujukan lengkap, jenis, berkas, `ADA_TERBACA`, catatan (tanggal baca, halaman penting).
6. **Catat** satu baris di `PROGRESS.md`.

## Bila Sabilla yang harus mengunduh
Beri instruksi **sangat singkat**:
1. Tautan yang harus dibuka (satu per satu, maksimal 3).
2. "Klik Unduh PDF. Simpan dengan nama `Penulis_Tahun_katakunci.pdf` ke folder `sumber`."
3. Kalau tidak bisa diunduh, cukup **foto atau tangkapan layar halaman** yang dibutuhkan (abstrak, metode, bagian yang dikutip). Claude membaca teksnya dari gambar.
4. Kalau butuh akses kampus: "Coba lewat jaringan atau akun perpustakaan kampus."

## Data publik (bukan pustaka)
Dokumen publik (laporan panitia, siaran pers, data statistik): ambil bila tersedia terbuka, simpan di `data/` (atau `arsip_*`), jangan diubah, dan daftarkan sumber dan tanggal aksesnya.
