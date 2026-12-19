# Panduan unggah pengguna (siswa, orang tua, tutor)

Untuk Moodle 5.3 di https://belajar.smarttalent.id.

## Urutan kerja

1. **Siapkan kursus dulu.** Kursus yang ditulis di kolom `course1`, `course2` harus sudah ada. Kolom itu berisi **nama singkat (short name)** kursus, bukan nama lengkapnya.
2. Unggah **tutor**, lalu **siswa**, lalu **orang tua**.
3. Hubungkan orang tua dengan anaknya (lihat bagian di bawah).

## Cara mengisi templat

1. Salin file dari `templat-csv/` ke komputer Anda, **di luar folder repo** (atau ke folder `data-asli/`).
2. Buka dengan Excel atau Google Sheets. Hapus baris contoh, ganti dengan data asli.
3. Simpan sebagai **CSV UTF-8 (dipisah koma)**.
4. Jangan ubah baris pertama (judul kolom).

## Arti kolom

| Kolom | Wajib | Keterangan |
|---|---|---|
| `username` | Ya | Huruf kecil, tanpa spasi. Contoh: `budi.santoso` |
| `password` | Tidak | **Biarkan kosong.** Lihat bagian "Kata sandi" |
| `firstname`, `lastname` | Ya | Nama depan dan nama belakang |
| `email` | Ya | Email aktif pengguna |
| `auth` | Ya | Isi `manual` |
| `idnumber` | Disarankan | Nomor induk internal. Pola: `ST-2627-0001` (siswa Smart Talent), `KD-2627-0001` (siswa KDEC), `OT-…` (orang tua), `TU-…` (tutor) |
| `institution` | Ya | `Homeschooling Smart Talent` atau `LKP KDEC`. Jangan dicampur |
| `department` | Tidak | Paket A/B/C, program bimbel, atau "Orang Tua"/"Tutor …" |
| `city`, `country` | Tidak | `Bandung`, `ID` |
| `lang`, `timezone` | Tidak | `id`, `Asia/Jakarta` |
| `cohort1` | Disarankan | ID cohort. Bila belum ada, Moodle membuatnya |
| `course1`, `course2` | Tidak | Short name kursus tempat pengguna didaftarkan |
| `role1`, `role2` | Tidak | `student` (siswa), `editingteacher` (tutor yang boleh mengedit kursus), `teacher` (tutor tanpa hak edit) |
| `group1`, `group2` | Tidak | Sistem belajar: `Komunitas`, `Tutorial Rumah`, `Online Privat`, `Online Mandiri`. Bila grup belum ada, Moodle membuatnya |
| `profile_field_anak_username` | Hanya orang tua | Username anak. Lihat catatan di bawah |

Siswa yang memilih dua sistem belajar di kursus yang sama: tulis kursus yang sama di `course2`, dengan grup kedua di `group2` (lihat baris contoh kedua di `siswa.csv`).

Kode kelas di templat (`ST-PKTB-K7-2627` dan seterusnya) hanya contoh. Sesuaikan dengan kode kelas resmi yang dipakai di LMS.

## Kata sandi

Kolom `password` dikosongkan. Saat mengunggah, di bagian **Default values / Settings** pilih
**New user password: "Create password if needed and send via email"**. Moodle akan membuat kata sandi dan mengirimkannya ke email pengguna.
Bila ingin mengisi sendiri, isi kata sandi **hanya di file di komputer Anda**, jangan di repo.

## Langkah unggah di Moodle

1. Masuk sebagai admin.
2. Buka **Site administration → Users → Accounts → Upload users**.
3. Pilih file CSV, pemisah **comma**, encoding **UTF-8**. Klik **Upload users**.
4. Periksa pratinjau. Di **Upload type** pilih **Add new only, skip existing users**.
5. Klik **Upload users**, lalu baca hasilnya. Baris yang gagal akan diberi keterangan.

## Orang tua dan anak

Moodle tidak bisa langsung menghubungkan orang tua dengan anak lewat CSV. Caranya:

1. **Sekali saja:** buat peran **Parent (Orang Tua)** di **Site administration → Users → Permissions → Define roles**, dengan konteks **User**.
2. **Sekali saja:** buat isian profil tambahan dengan short name `anak_username` di **Site administration → Users → Accounts → User profile fields**. Bila tidak dibuat, **hapus kolom `profile_field_anak_username`** dari CSV, karena Moodle akan menolak kolom yang tidak dikenal.
3. Setelah unggah, buka profil anak → **Preferences → Assign roles relative to this user** → pilih **Parent** → tambahkan akun orang tuanya. Kolom `anak_username` membantu mencocokkan pasangannya.

## Periksa sebelum unggah

- [ ] Tidak ada kata sandi yang tersimpan di repo.
- [ ] File berisi data asli tidak berada di folder repo (atau ada di `data-asli/`).
- [ ] Siswa Smart Talent dan KDEC tidak tertukar `institution`-nya.
- [ ] Short name kursus sudah benar dan kursusnya sudah ada.
