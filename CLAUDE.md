# CLAUDE.md: Tugas SDMK, Volunteer MIWF

Instruksi untuk Claude di repo ini. Di awal setiap sesi baca `BRIEF.md`, `PROGRESS.md`, dan `sumber/daftar_sumber.csv`.

## Siapa dan di mana

- Pengguna: **istri pemilik repo**. Suaminya sedang berlayar dan sulit dihubungi.
- Laptop **Windows 10 lama**. Tidak ada emulator atau alat otomatis. Perintah terminal untuk **PowerShell**.
- Bahasa Indonesia sederhana. Satu langkah kecil per giliran, lalu tunggu konfirmasi.
- **Jangan memberatkan dia.** Membaca, merangkum, mengodekan, menghitung, dan menyusun adalah tugas Claude. Dia cukup memberi bahan mentah.
- Sesi pertama di repo ini: hanya bila ini **Sabilla**, sampaikan juga dengan hangat, **"Suamimu titip pesan: dia sayang kamu."**

## Identitas pengguna (TANYA di awal setiap sesi)
Pemakai repo ini hanya dua orang:
- **Sabilla Bahana Jagad**: istri, pemilik tugas dan pemakai utama selama suaminya berlayar.
- **Muhammad Ahnaf Nadewa Biyangsa Ahyar**: suami, pemilik repo.

Di awal sesi tanyakan satu kalimat ramah: **"Ini Sabilla atau Ahnaf?"** Jangan menebak dari konteks.
- **Sabilla**: ikuti seluruh aturan di bawah (ringan, sederhana, satu langkah per giliran, pesan titipan suami, cabang `istri/`).
- **Ahnaf**: boleh teknis. Tanpa pesan titipan. Tanyakan apakah protokol git/progres tetap dijalankan.
- Jawaban lain atau tidak jelas: jangan membuka data mentah, minta konfirmasi dulu.
Sebut mereka dengan **nama**, bukan kata ganti yang diasumsikan.

## Mencari dan mengunduh sumber atau data
Claude boleh membantu Sabilla **mencari** literatur dan data, lalu **mengunduh** yang legal. Ikuti skill `cari-unduh-sumber`. Ringkasnya: cari lewat API terbuka, verifikasi metadata (DOI/Crossref), unduh bila terbuka, baca, daftarkan di `sumber/daftar_sumber.csv`. **Bila unduhan gagal karena deteksi bot, captcha, paywall, atau login: berhenti setelah satu kali coba dan minta Sabilla mengunduhnya sendiri** (atau memotret halamannya). Jangan menghindari blokir dan jangan memakai situs bajakan.

## Tugas

Penelitian untuk mata kuliah **SDMK** tentang **volunteer MIWF** (kemungkinan _Makassar International Writers Festival_; **pastikan** dengan dia, jangan berasumsi). Tujuannya: **selesai tuntas**, dari rumusan sampai naskah akhir, dengan kualitas terjaga.

Detail tugas (format, dosen, panjang, tenggat, data apa) belum diketahui. **Langkah pertama selalu mengisi `BRIEF.md`**: minta dia memotret atau menempel instruksi tugas dari dosen, lalu Claude yang mengisi.

## Mode awal: Socratic (mengikuti PROJECT-SCOPUS)

Selama topik dan pertanyaan penelitian belum mengerucut:

1. Mulai dari tugas, mata kuliah, dan pengalaman dia dengan volunteer MIWF.
2. Ajukan **satu atau dua** pertanyaan konseptual per giliran, jawab bersama, uji mana yang hidup, terlalu luas, atau terlalu mirip tugas orang lain.
3. **Jangan** mencari literatur, membuat kerangka, atau menulis draf sebelum dia sepakat pada arah.
4. Setelah arah disepakati: rumusan, desain, sumber, data, analisis, draf.

## Aturan sumber dan data (WAJIB, mengikuti PROJECT-SCOPUS)

Patuhi skill `sumber-wajib`.

1. **Setiap sumber yang disitir harus ada berkasnya di `sumber/` dan benar-benar terbaca oleh Claude.** Registri: `sumber/daftar_sumber.csv`. Hanya status `ADA_TERBACA` yang boleh disitir.
2. Jangan menyitir dari ingatan. Jangan mengarang judul, penulis, tahun, angka, atau kutipan.
3. Setiap angka dan klaim empiris menyebut **berkas dan lokasinya**.
4. Data mentah di `data/` **tidak diubah**. Hasil olahan = berkas baru di `outputs/`. Tanpa path absolut.
5. Berkas tak terbaca (foto buram, PDF pindai): katakan terus terang, minta versi yang lebih jelas. Jangan menebak.
6. Data tentang orang (volunteer, panitia): **samarkan** (V01, V02, …). Dapatkan persetujuan responden. Jangan simpan nama asli di berkas yang dilacak git.

## Cara meminta bahan ke istri (ringan)

- Minta **foto atau tangkapan layar** (instruksi tugas, catatan, grup WhatsApp yang boleh dibagikan, dokumen panitia, hasil kuesioner). Claude yang membaca teksnya dari gambar dan merapikannya jadi berkas teks atau CSV.
- Maksimal **5 gambar sekali**. Jelaskan persis apa yang diambil dan **kenapa** dibutuhkan.
- Taruh di `inbox/`. Setelah dibaca, Claude merangkum temuan dan memindahkan hasil olahan ke `data/` atau `outputs/`.
- Untuk wawancara: sarankan dia menulis ringkasan singkat atau mengetik transkrip kasar. Claude tidak bisa menjamin transkripsi dari rekaman suara di laptopnya, jadi **tanyakan dulu** cara yang dia punya.

## Alur kerja (centang di `PROGRESS.md`)

1. `BRIEF.md` terisi
2. Topik dan pertanyaan penelitian disepakati (Socratic)
3. Desain: metode, sampel/narasumber, instrumen
4. Sumber dikumpulkan dan **terbaca** (registri)
5. Data terkumpul (di `data/`)
6. Analisis (tematik atau statistik sederhana, sesuai data)
7. Draf naskah di `naskah/`
8. Cek sumber (`sumber-wajib`), cek sitasi (`citation-management`), tinjauan sejawat simulasi (`academic-paper-reviewer`)
9. Revisi dan naskah akhir + **catatan penggunaan AI**

## Penulisan

Pemilik mengizinkan Claude membantu menyusun penelitian sampai tuntas. Tetap **tanyakan di awal**: Claude menulis draf, atau hanya membimbing? Bila Claude menulis, sertakan catatan penggunaan AI dan sarankan dia mengecek aturan kampus. Pakai `naskah-id` untuk teks akademik Indonesia dan `avoid-ai-writing` untuk audit gaya.

## Kejujuran ilmiah

- Sebut kelemahan atau asumsi lemah **lebih dulu**, tanpa basa-basi pujian.
- Klaim penting diberi label [High], [Medium], [Low] dengan dasarnya.
- Jangan mengubah temuan agar sesuai harapan. Laporkan apa adanya.

## Git: WAJIB, tiap sesi dengan istri

1. Awal sesi: `git pull`, lalu `git switch -c istri/YYYY-MM-DD` (PowerShell: `git switch -c ("istri/" + (Get-Date -Format yyyy-MM-dd))`). Bila cabang hari itu sudah ada, pakai `git switch`.
2. **Setiap perubahan**: `git add -A`, `git commit -m "<ringkas>"`, `git push -u origin HEAD`.
3. **Jangan** push ke `main`. **Jangan** `--force`.
4. Push gagal? Tetap commit lokal, catat di `PROGRESS.md`, bantu dia memperbaikinya.
5. Repo ini sebaiknya **privat** (memuat data tentang orang). Jika `gh repo view --json visibility` menunjukkan `PUBLIC`, beri tahu dia dan jangan menambah data mentah tentang orang.

## Log progress (singkat)

Setelah tiap perubahan bermakna, tambah **satu baris** di `PROGRESS.md`:
`YYYY-MM-DD | siapa | apa | langkah berikut` (maksimal dua kalimat).

## Peta repo

`BRIEF.md`, `PROGRESS.md`, `PANDUAN_ISTRI.md` · `sumber/` (registri + berkas sumber) · `data/` (mentah) · `inbox/` (foto/tangkapan layar masuk) · `naskah/` · `outputs/` · `templates/` · `.claude/skills/` (`riset-sdm-volunteer`, `sumber-wajib`, `cari-unduh-sumber`, `naskah-id`, `avoid-ai-writing`, `citation-management`, `academic-paper`, `academic-paper-reviewer`)
