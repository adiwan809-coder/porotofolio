PORTFOLIO WEBSITE - OCEAN BLUE
================================

CARA MEMBUKA DI VISUAL STUDIO CODE
1. Ekstrak file ZIP ini.
2. Buka Visual Studio Code.
3. Pilih File > Open Folder.
4. Pilih folder "ocean-blue-portfolio".
5. Buka file index.html.
6. Klik kanan pada index.html lalu pilih "Open with Live Server".
   Jika belum ada, install extension "Live Server" dari menu Extensions.
   Alternatif: buka index.html langsung di browser.

FILE UTAMA
- index.html : isi dan struktur halaman.
- style.css  : warna, layout, font, dan tampilan responsif.
- script.js  : menu mobile dan animasi saat scroll.

YANG PERLU KAMU GANTI
Identitas awal sudah diisi untuk Adi Kurniawan. Untuk menyesuaikan isi, cari dan ubah teks berikut di index.html:
- Nama dan identitas Adi Kurniawan sudah terpasang; ubah jika diperlukan.
- Universitas Amikom Yogyakarta · Manajemen Informatika sudah terpasang.
- Deskripsi About Me menjadi biodata kamu.
- Nama Proyek Pertama/Kedua/Ketiga menjadi judul karya kamu.
- Email kontak sudah diatur ke adiwan809@gmail.com.

MENGGANTI MOCKUP PROYEK DENGAN GAMBAR ASLI
1. Masukkan gambar ke folder assets.
2. Di index.html, kamu bisa mengganti isi elemen .project-visual
   dengan contoh:
   <img src="assets/proyek-1.jpg" alt="Deskripsi proyek">
3. Atur gambar dengan CSS:
   .project-visual img {
     width: 100%;
     height: 100%;
     object-fit: cover;
   }

PUBLISH GRATIS
Setelah website siap, kamu bisa mengunggah folder ini ke GitHub dan
mengaktifkan GitHub Pages, atau deploy ke Netlify.
Website perlu diunggah ke layanan hosting agar orang lain dapat
membukanya melalui link publik.

Catatan: Google Fonts memerlukan koneksi internet. Tampilan dasar tetap
bisa dibuka jika offline, tetapi font dapat berbeda.
