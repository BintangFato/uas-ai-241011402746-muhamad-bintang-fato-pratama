# OtotPakar

Sistem pakar rekomendasi program latihan dan kebutuhan gizi untuk pembentukan massa otot, menggunakan metode **forward chaining**.

Proyek UAS Kecerdasan Buatan, Universitas Pamulang, Fakultas Ilmu Komputer (Kategori A: Sistem Pakar Cerdas).

- Penulis: Muhamad Bintang Fato Pratama (NIM 241011402746), Teknik Informatika
- Dosen pengampu: Hardiansyah, S.Kom., M.M., M.Kom.
- Aplikasi: https://bintangfato.github.io/-OtotPakar/

## Fitur

- Formulir konsultasi dengan 11 isian dan validasi masukan.
- 17 aturan IF-THEN yang dijalankan oleh mesin inferensi forward chaining.
- Keluaran: target kalori, protein, karbohidrat, lemak, split latihan, jadwal per hari, volume mingguan, dan tips.
- Jejak inferensi: daftar aturan aktif beserta urutannya.
- Tombol "Isi ulang" untuk menguji skenario lain.

## Cara menjalankan

Tidak perlu instalasi atau dependensi.

1. Unduh atau clone repository ini.
2. Buka berkas `index.html` di browser (Chrome, Edge, Firefox, atau Safari).

Atau buka langsung versi online pada tautan di atas. Font Barlow dimuat dari Google Fonts; tanpa internet aplikasi tetap berjalan dengan font bawaan.

## Cara kerja

1. Masukan pengguna disimpan sebagai fakta awal.
2. Mesin inferensi (`infer()` pada `index.html`) memeriksa setiap aturan yang belum aktif. Jika syaratnya terpenuhi, aturan dijalankan dan hasilnya menjadi fakta baru.
3. Pemeriksaan diulang sampai tidak ada aturan baru yang aktif.
4. Jadwal latihan disusun dari pola split, lalu gerakan dipilih sesuai alat dan diganti jika ada cedera.

### Basis pengetahuan (ringkasan)

| ID | Ringkasan |
|---|---|
| R1 | Hitung BMI dan kategorinya |
| R2 | Hitung BMR (Mifflin-St Jeor) |
| R3 | Hitung TDEE = BMR x faktor aktivitas |
| R4 | Cutting dan BMI kurus: ganti ke recomp |
| R5 | Bulking dan BMI obesitas: ganti ke recomp |
| R6 | Tetapkan tujuan akhir |
| R7 | Bulking: kalori TDEE +10% (pemula) atau +7%; protein 1,8 g/kg |
| R8 | Cutting: kalori TDEE -15%; protein 2,2 g/kg |
| R9 | Recomp: kalori = TDEE; protein 2,0 g/kg |
| R10 | Hitung gram protein, lemak, karbohidrat |
| R11 | Pemula dengan 5-6 hari: batasi 4 hari |
| R12 | Tetapkan jumlah hari akhir |
| R13 | Pilih split dari jumlah hari |
| R14 | Tentukan volume mingguan dari pengalaman |
| R15 | Tidur kurang dari 7 jam: volume dikurangi 20% |
| R16 | Usia di atas 40: tambah catatan pemanasan |
| R17 | Tentukan set, repetisi, dan intensitas |

Penjelasan lengkap tiap aturan ada di laporan akhir (Bab III).

## Contoh masukan

Pria, 22 tahun, 170 cm, 62 kg; tujuan menambah massa otot; pemula; 4 hari per minggu; gym lengkap; aktivitas cukup aktif; tidur 7 jam; tanpa cedera.

Hasil: BMI 21,5 (normal), kalori 2.386 kkal, protein 112 g, karbohidrat 336 g, lemak 66 g, split Upper/Lower.

## Struktur berkas

```
index.html   Aplikasi lengkap (HTML, CSS, JavaScript)
README.md    Dokumentasi ini
```

## Keterbatasan

- BMI tidak membedakan massa otot dan lemak.
- Belum ada batas bawah kalori atau karbohidrat.
- Belum memakai faktor kepastian (certainty factor).
- Basis pengetahuan belum divalidasi oleh pakar.
- Prototipe untuk edukasi, bukan pengganti ahli gizi atau dokter.

## Referensi

- Mifflin, M. D., et al. (1990). *American Journal of Clinical Nutrition*, 51(2), 241-247.
- Morton, R. W., et al. (2018). *British Journal of Sports Medicine*, 52(6), 376-384.
- Schoenfeld, B. J., Ogborn, D., dan Krieger, J. W. (2017). *Journal of Sports Sciences*, 35(11), 1073-1082.
- Iraki, J., et al. (2019). *Sports*, 7(7), 154.
- Helms, E. R., Aragon, A. A., dan Fitschen, P. J. (2014). *Journal of the International Society of Sports Nutrition*, 11, 20.

## Penggunaan AI generatif

Claude (Anthropic) digunakan sebagai alat bantu untuk menyarankan topik, membantu menulis kode dan rancangan antarmuka, menjalankan skenario uji, serta menyusun draf laporan dan README. Seluruh kode telah dibaca dan dapat dijelaskan oleh penulis.
