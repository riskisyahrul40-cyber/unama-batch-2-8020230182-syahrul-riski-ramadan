# Pengumpulan Praktik UNAMA Batch 2

Nama: Syahrul Riski Ramadan

NIM: 8020230182

Kelas: Teknik Informatika

## Materi 01 — Profil mahasiswa

Buka `materi-01/index.html` di browser.

| Skenario uji | Hasil aktual |
| --- | --- |
| Buka halaman profil | Satu judul utama tampil dan foto profil dimuat dari `assets/foto.jpg`. |
| Klik Kontak pada navigasi | URL berakhiran `#kontak` dan halaman menuju bagian Kontak. |

[Soal Materi 01](materi-01/README.md) · [Bukti tampilan](materi-01/bukti/tampilan.png)

## Materi 02 — Pendaftaran workshop kampus

Buka `materi-02/index.html` di browser. Gunakan data dummy saat mengisi formulir.

| Skenario uji | Hasil aktual |
| --- | --- |
| Buka jadwal workshop | Tabel menampilkan tiga sesi. |
| Masukkan email salah atau kosongkan persetujuan | Validasi bawaan browser menahan pengiriman. |
| Lengkapi formulir dan kirim | `terima-kasih.html` terbuka dan data pendaftaran dikirim melalui query string. |
| Putar lalu jeda audio dan video pendek | Kedua media lokal dapat diputar dan dijeda. |

[Soal Materi 02](materi-02/README.md) · [Bukti tampilan](materi-02/bukti/tampilan.png) · [Sumber dan bukti media](materi-02/bukti/README.md#sumber-dan-lisensi-media)

## Materi 03 — Kartu profil mentor

Buka `materi-03/index.html` di browser.

| Skenario uji | Hasil aktual |
| --- | --- |
| Buka kartu pada desktop dan pada lebar 375 px | Foto dan profil tampil berdampingan pada desktop dan bertumpuk pada lebar 375 px. |
| Gulir bagian Tentang Mentor | Bio dapat digulir di dalam kotaknya. |

[Soal Materi 03](materi-03/README.md) · [Bukti tampilan](materi-03/bukti/tampilan.png) · [Catatan uji](materi-03/bukti/README.md)

## Materi 04 — Galeri proyek mahasiswa

Buka `materi-04/index.html` di browser. Gunakan mode responsif di DevTools untuk mengatur lebar layar.

| Skenario uji | Hasil aktual |
| --- | --- |
| Atur lebar ke 375 px | Galeri tampil dalam satu kolom. |
| Atur lebar ke 768 px | Galeri tampil dalam dua kolom. |
| Atur lebar ke 1280 px | Galeri tampil dalam tiga kolom. |

[Soal Materi 04](materi-04/README.md) · [Bukti tampilan](materi-04/bukti/tampilan.png) · [375 px](materi-04/bukti/tampilan-mobile.png) · [768 px](materi-04/bukti/tampilan-tablet.png) · [1280 px](materi-04/bukti/tampilan-desktop.png)

## Materi 05 — Katalog kelas

Dari folder `materi-05`, jalankan `npm ci` lalu `npm start`. Setelah `src/output.css` terbentuk, buka `src/index.html` di browser.

| Skenario uji | Hasil aktual |
| --- | --- |
| Buka katalog pada lebar 375, 768, dan 1280 px | Enam kartu tersusun dalam satu, dua, dan tiga kolom sesuai lebar layar. |
| Klik tautan informasi pendaftaran | Halaman menuju bagian informasi pendaftaran. |

[Soal Materi 05](materi-05/README.md) · [Bukti katalog](materi-05/bukti/tampilan.png) · [Bukti informasi pendaftaran](materi-05/bukti/tampilan-pendaftaran.png)

## Materi 06 — Form pendaftaran tema terang dan gelap

Dari folder `materi-06`, jalankan `npm ci` lalu `npm start`. Setelah `src/output.css` terbentuk, buka `src/index.html` di browser.

| Skenario uji | Hasil aktual |
| --- | --- |
| Klik pengalih tema | Latar dan teks form beralih antara tema terang dan gelap. |
| Ketik email dengan format yang salah | Input mendapat gaya invalid dan teks bantuan ikut berubah. |
| Buka pilihan kelas | Opsi React yang kuotanya penuh dinonaktifkan. |

[Soal Materi 06](materi-06/README.md) · [Bukti tema terang](materi-06/bukti/tampilan.png) · [Bukti tema gelap](materi-06/bukti/tampilan-dark.png) · [Bukti email invalid](materi-06/bukti/tampilan-invalid.png)

## Materi 07 — Kasir kantin

Dari folder `materi-07`, jalankan `node kasir.js`.

| Skenario uji | Hasil aktual |
| --- | --- |
| Anggota dan nonanggota membeli dua roti dan satu susu | Kedua transaksi memiliki subtotal Rp55.000. Anggota mendapat diskon Rp5.500 dan membayar Rp49.500. Nonanggota membayar Rp55.000. |
| Hapus susu dari keranjang | Subtotal dan total menjadi Rp40.000. |
| Uji kuantitas kosong, `abc`, `0`, `-1`, dan `1.5` | Kelima input ditolak. |

[Soal Materi 07](materi-07/README.md) · [Bukti output](materi-07/bukti/output.txt)

## Materi 08 — Penghitung tiket workshop

Dari folder `materi-08`, jalankan `node tiket.js`.

| Skenario uji | Hasil aktual |
| --- | --- |
| Pesan dua tiket Sesi A dari kuota awal A = 5 dan B = 3 | Sesi A tersisa tiga tiket dan Sesi B tetap tiga tiket. |
| Pesan empat tiket Sesi A | Pemesanan ditolak dan sisa kuota A tetap tiga. |
| Jalankan demo hoisting | Function declaration berhasil dipanggil sebelum deklarasi. Function expression menghasilkan `ReferenceError` yang ditangani program. |

[Soal Materi 08](materi-08/README.md) · [Bukti output](materi-08/bukti/output.txt)

## Materi 09 — Peminjaman buku

Dari folder `materi-09`, jalankan `node perpustakaan.js`.

| Skenario uji | Hasil aktual |
| --- | --- |
| Pinjam buku yang sama dua kali, kembalikan, lalu pinjam lagi | Peminjaman pertama berhasil, peminjaman kedua ditolak, dan buku bisa dipinjam lagi setelah dikembalikan. |
| Tampilkan ringkasan buku fisik dan digital | Durasi buku fisik tujuh hari dan buku digital tiga hari. |
| Bandingkan method dua instance dari kelas yang sama | Perbandingan referensi method menghasilkan `true`. |

[Soal Materi 09](materi-09/README.md) · [Bukti output](materi-09/bukti/output.txt)

## Materi 10 — Pencarian pengguna

Jalankan perintah berikut dari folder `materi-10` dengan Node.js 18 atau lebih baru. Pencarian memakai `mock-fetch.js`. Gunakan `node pengguna.js --demo` untuk melihat demo callback dan Promise.

| Skenario uji | Hasil aktual |
| --- | --- |
| Fetch berhasil dengan `node pengguna.js 1` | Nama Andi Pratama dan email `andi@example.com` muncul, lalu program mencetak “Pencarian selesai.” |
| Respons 404 dengan `node pengguna.js 9999` | Program mencetak “Pengguna tidak ditemukan.” dan “Pencarian selesai.” |
| Input salah dengan `node pengguna.js abc` | ID ditolak sebelum fetch. |
| Fetch gagal dengan `node pengguna.js 1 --offline` | Mock menolak request dan program mencetak “Gangguan request” serta “Pencarian selesai.” |

[Soal Materi 10](materi-10/README.md) · [Bukti output](materi-10/bukti/output.txt)

## Materi 11 — Checklist persiapan workshop

Buka `materi-11/index.html` di browser.

| Skenario uji | Hasil aktual |
| --- | --- |
| Tambahkan dua item lalu tandai satu selesai | Kedua item tetap tampil dan penghitung turun dari dua menjadi satu item aktif. |
| Aktifkan kembali item, lalu hapus kedua item | Penghitung kembali ke dua, lalu menjadi nol setelah penghapusan. Pesan daftar kosong tampil kembali. |

[Soal Materi 11](materi-11/README.md) · [Bukti checklist](materi-11/bukti/tampilan.png) · [Bukti daftar kosong](materi-11/bukti/lampiran1.png)

## Materi 12 — Panel sesi belajar

Dari folder `materi-12`, jalankan `npm ci` lalu `npm run dev`. Buka alamat lokal yang ditampilkan Vite.

| Skenario uji | Hasil aktual |
| --- | --- |
| Buka panel | Dua kartu mentor tampil dan timer menunjukkan `00:00`. |
| Klik Mulai, tunggu hingga `00:01`, lalu klik Jeda dan Reset | Timer bertahan di `00:01` selama dijeda dan kembali ke `00:00` setelah direset. |
| Sembunyikan timer yang sedang berjalan, lalu tampilkan kembali | Timer muncul kembali pada `00:00` dalam keadaan berhenti. |

[Soal Materi 12](materi-12/README.md) · [Bukti tampilan](materi-12/bukti/tampilan.png)

## Materi 13 — Panel pengelola tugas belajar

Dari folder `materi-13`, jalankan `npm ci` lalu `npm run dev`. Buka alamat lokal yang ditampilkan Vite.

| Skenario uji | Hasil aktual |
| --- | --- |
| Klik Tambah 3 contoh | Tiga tugas contoh ditambahkan dalam sekali klik dan tugas yang sudah ada tetap tersimpan. |
| Cari `DOM` lalu `dom` | Kedua pencarian menampilkan hasil yang sama. |
| Tambahkan tugas secara manual | Tugas tampil di daftar dan fokus kembali ke input judul. |

[Soal Materi 13](materi-13/README.md) · [Bukti tampilan](materi-13/bukti/tampilan.png) · [Catatan uji](materi-13/bukti/README.md)

## Materi 14 — Buku kontak interaktif

Dari folder `materi-14`, jalankan `npm ci` lalu `npm run dev`. Buka alamat lokal yang ditampilkan Vite. Data awal dimuat dari `public/contacts.json` melalui URL `/contacts.json`.

| Skenario uji | Hasil aktual |
| --- | --- |
| Untuk mengulang fetch berhasil, muat ulang halaman dengan request `/contacts.json` diizinkan | Kontak awal Andi Pratama dan Dinda Putri tampil di daftar. |
| Untuk mengulang fetch gagal, blokir `/contacts.json` lewat **Network request blocking** di DevTools, lalu muat ulang | Pesan “Gagal memuat kontak.” dan tombol “Coba lagi” tampil. |
| Buka blokir `/contacts.json` dan klik Coba lagi | Kedua kontak awal kembali tampil. |
| Simpan nama kosong atau email berformat salah | Form menampilkan pesan validasi. |
| Ubah tema terang ke gelap | Header dan daftar kontak mengikuti perubahan tema. |

[Soal Materi 14](materi-14/README.md) · [Bukti tampilan](materi-14/bukti/tampilan.png) · [Catatan uji](materi-14/bukti/README.md)
