# Simulasi CAT UTBK UKPPPG

Media latihan mandiri berbasis GitHub Pages untuk lima bidang studi: Pendidikan Pancasila, PGSD, BK, Bahasa Indonesia, dan PJOK.

## Fitur
- Pemilihan bidang studi sebelum simulasi.
- Setiap bidang memiliki bank 200 soal: 20 soal umum dan 180 soal khusus bidang studi.
- Setiap sesi mengambil 80 soal: 20 umum + 60 khusus jurusan yang dipilih.
- Durasi simulasi 150 menit.
- Bentuk soal PG, PGK MCMA, dan PGK Kategori.
- Penilaian otomatis, navigasi soal, penanda ragu-ragu, dan pembahasan.
- Bank soal tiap bidang dipisahkan agar soal khusus tidak tercampur antarjurusan.

## Berkas bank soal
- `data/questions_pendidikan-pancasila.json`
- `data/questions_pgsd.json`
- `data/questions_bk.json`
- `data/questions_bahasa-indonesia.json`
- `data/questions_pjok.json`
- `data/majors.json` berisi manifest jumlah soal.

## Deploy ke GitHub Pages
1. Ekstrak ZIP ini.
2. Unggah seluruh isi folder ke root repositori GitHub (bukan folder ZIP-nya).
3. Pastikan `index.html`, `app.js`, `style.css`, dan folder `data/` berada pada level yang sama.
4. Aktifkan GitHub Pages melalui Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
5. Setelah deploy, buka situs dan uji satu sesi untuk masing-masing jurusan.

## Catatan penting
Aplikasi ini merupakan media latihan mandiri, bukan aplikasi resmi pemerintah dan bukan representasi soal/bocoran ujian UKPPPG. Bank soal pengembangan perlu ditelaah oleh ahli bidang studi dan diuji coba sebelum dipasarkan secara luas. Pastikan seluruh sumber, lisensi, merek, dan materi yang digunakan telah memiliki izin yang sesuai.
