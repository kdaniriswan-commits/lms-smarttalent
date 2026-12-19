# LMS Smart Talent — belajar.smarttalent.id

Repositori pendukung LMS Moodle 5.3 di **https://belajar.smarttalent.id**.
Isinya templat, panduan, dan skrip bantu. **Bukan** tempat menyimpan data siswa asli.

## Konsep: satu LMS, dua ruang

Satu instalasi Moodle dipakai oleh dua lembaga yang **manajemennya terpisah**:

| Ruang | Lembaga | Program | Kode awal kelas |
|---|---|---|---|
| Ruang 1 | **Homeschooling Smart Talent Bandung** — sekolah kesetaraan di bawah PKBM Bhinneka Bangsa | Paket A, B, C (setara SD, SMP, SMA) | `ST-` |
| Ruang 2 | **LKP Kak Dani Education Center (KDEC)** | Bimbel, les per bab, kursus | `KD-` |

Pemisahan di Moodle:

- **Kategori kursus** terpisah: satu kategori induk untuk Smart Talent, satu untuk KDEC.
- **Cohort** (kelompok pengguna) terpisah per lembaga dan per tahun ajaran, misalnya `st-2627-paketb` dan `kdec-2627-bimbel`.
- Kolom **institution** di profil pengguna diisi nama lembaga, supaya laporan bisa disaring.
- Ijazah dan ujian kesetaraan hanya milik ruang Smart Talent. KDEC tidak menerbitkan ijazah.

## Empat sistem belajar

Siswa memilih satu atau lebih sistem belajar. Di Moodle, tiap sistem menjadi **grup** di dalam kursus:

1. Komunitas
2. Tutorial Rumah
3. Online Privat
4. Online Mandiri

## Isi repositori

| Folder | Isi |
|---|---|
| `templat-csv/` | Templat CSV unggah pengguna Moodle: `siswa.csv`, `orang-tua.csv`, `tutor.csv` (baris contoh fiktif saja) |
| `docs/` | Panduan langkah demi langkah |

Mulai dari [docs/panduan-unggah-pengguna.md](docs/panduan-unggah-pengguna.md).

## Aturan wajib

- **Kata sandi tidak pernah ditulis di repo.** Kolom `password` di templat sengaja kosong. Kata sandi diisi sendiri oleh admin, atau dibuat otomatis oleh Moodle.
- **Data pribadi asli tidak boleh di-commit** (UU No. 27/2022 tentang Pelindungan Data Pribadi). Simpan file CSV berisi data asli di komputer admin, di luar folder repo, atau di folder `data-asli/` yang sudah diabaikan git.
- Semua contoh memakai nama fiktif dan alamat email `@example.com`.
- **Database Moodle tetap MariaDB.** Supabase hanya boleh dipakai untuk salinan data laporan **tanpa** data pribadi.
