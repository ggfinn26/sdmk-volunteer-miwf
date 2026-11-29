---
name: sumber-wajib
description: Aturan kualitas sumber dan data. Pakai sebelum menyitir pustaka, mengutip angka, atau menulis klaim empiris di naskah mana pun di repo ini. Setiap sumber harus ada berkasnya dan terbaca oleh Claude; tidak ada kutipan dari ingatan.
---

# sumber-wajib

Berasal dari aturan PROJECT-SCOPUS: sumber data harus ada dan bisa dibaca Claude. Tanpa itu, naskah tidak boleh memakainya.

## Prosedur sebelum menyitir
1. Buka `sumber/daftar_sumber.csv`.
2. Cari sumbernya. Status harus `ADA_TERBACA`.
3. Buka berkasnya dan **baca bagian yang dikutip** (bukan hanya abstrak). Catat halaman atau bagian.
4. Bila status `TIDAK_ADA` atau berkas tak terbaca: **berhenti**. Minta istri mengirim berkasnya dengan cara paling ringan (foto/PDF/tautan unduhan, ke folder `sumber/`). Jangan menyitir dari ingatan, jangan menebak.
5. Setelah berkas masuk dan terbaca, ubah status menjadi `ADA_TERBACA` dan isi kolom catatan (tanggal baca, halaman penting).

## Registri (`sumber/daftar_sumber.csv`)
Kolom: `id, rujukan, jenis, berkas, status, catatan`. Status: `ADA_TERBACA`, `TIDAK_ADA`, `TAK_TERBACA`.

## Data
- Data mentah tidak diubah. Hasil olahan = berkas baru.
- Setiap angka di naskah menyebut berkas dan lokasinya (baris, id unit, halaman).
- Tanpa path absolut. Pakai path relatif dari akar repo.

## Pemeriksaan sebelum naskah dianggap selesai
- [ ] Semua rujukan di Daftar Pustaka berstatus `ADA_TERBACA`.
- [ ] Setiap kutipan langsung bisa ditunjukkan di berkasnya.
- [ ] Setiap angka bisa ditelusuri ke berkas data.
- [ ] Hal yang tidak terverifikasi ditandai "perlu verifikasi" atau dihapus.
