# Tanya Jawab

## Memasang dan menjalankan

### Windows menampilkan "Windows protected your PC". Apakah game ini berbahaya?

Peringatan itu berasal dari Windows SmartScreen. Ia muncul karena berkas game ini belum punya tanda tangan digital, bukan karena ditemukan sesuatu yang berbahaya.

Cara melewatinya: klik **More info**, lalu klik **Run anyway**.

Pastikan kamu mengunduh game hanya dari halaman [Releases](https://github.com/Nivlam25/babad-kompas-waktu-nusantara/releases) repositori ini. Kalau ragu, tanyakan dulu kepada orang tua atau guru.

### Bagaimana memastikan berkas yang saya unduh asli?

Dengan SHA-256, yaitu sidik jari berkas: deretan huruf dan angka yang berubah bila isi berkas berubah sedikit saja. Langkah ini boleh dilewati.

SHA-256 untuk `BABAD-Kompas-Waktu-Nusantara-v1.0.0-win64.zip` tercantum di catatan rilis pada halaman [Releases](https://github.com/Nivlam25/babad-kompas-waktu-nusantara/releases) dan di berkas `SHA256SUMS.txt` di bagian Assets. Kami sengaja tidak menyalinnya ke halaman ini, supaya hanya ada satu sumber.

Untuk memeriksanya, buka PowerShell di folder tempat zip berada (di File Explorer: tahan Shift, klik kanan di tempat kosong, lalu pilih **Open PowerShell window here** atau **Open in Terminal**) dan jalankan:

```powershell
Get-FileHash .\BABAD-Kompas-Waktu-Nusantara-v1.0.0-win64.zip -Algorithm SHA256
```

Hasilnya harus sama dengan deretan di halaman rilis (huruf besar atau kecil tidak masalah). Kalau berbeda, unduh ulang dari halaman Releases.

### Saya mengunduh "Source code (zip)" dan tidak menemukan gamenya

Itu bukan berkas game. GitHub selalu menambahkan "Source code (zip)" dan "Source code (tar.gz)" di tiap rilis, dan di repositori ini isinya hanya dokumen. Begitu juga tombol hijau **Code** di halaman utama. Berkas game adalah yang namanya berakhiran `-win64.zip` di bagian **Assets**.

### Apakah game perlu dipasang?

Tidak. Ekstrak berkas zip, lalu klik dua kali `BABAD - Kompas Waktu Nusantara.exe`. Jangan menjalankannya langsung dari dalam zip; ekstrak dulu.

### Apa kebutuhan komputernya?

Yang sudah terbukti hanya ini:

- Windows 64-bit.
- Kartu grafis yang mendukung Vulkan.
- Ruang penyimpanan sekitar 114 MB sesudah diekstrak (unduhannya sekitar 42 MB).

Kebutuhan minimum untuk RAM, prosesor, dan kartu grafis **belum diukur**. Sampai versi ini dirilis, game baru dicoba menyala di satu laptop pengembang. Game belum dicoba di komputer dengan grafis terpadu atau di komputer lain, jadi kami belum bisa menjamin game berjalan lancar di semua komputer.

### Apakah perlu internet?

Game tidak punya fitur daring: tidak ada akun, tidak ada simpanan awan, tidak ada permainan bersama lewat internet. Internet hanya diperlukan untuk mengunduhnya.

### Game tidak mau jalan, langsung tertutup, atau layarnya hitam

Game memakai Vulkan untuk menggambar. Penyebab yang paling mungkin adalah kartu grafis atau driver yang tidak mendukung Vulkan. Coba langkah berikut:

1. Pastikan zip sudah diekstrak, dan game dijalankan dari folder hasil ekstrak.
2. Pastikan Windows kamu 64-bit. Tidak ada versi 32-bit.
3. Perbarui driver kartu grafis dari situs resmi pembuatnya (Intel, AMD, atau NVIDIA), lalu nyalakan ulang komputer.
4. Bila laptop punya dua kartu grafis, coba jalankan game dengan kartu grafis yang lebih kuat lewat pengaturan grafis Windows.

Bila kartu grafismu memang tidak mendukung Vulkan, untuk saat ini game tidak bisa dijalankan di komputer itu. Versi ini tidak menyertakan cara menggambar lain sebagai cadangan.

Kalau masih gagal, laporkan lewat tab [Issues](https://github.com/Nivlam25/babad-kompas-waktu-nusantara/issues). Sebutkan versi Windows dan nama kartu grafismu.

### Game jalan, tetapi tersendat

Buka Pengaturan, tab Grafik, lalu coba satu per satu: turunkan Ketajaman gambar, ubah Bayangan menjadi Rendah atau Mati, matikan Bayangan sudut (SSAO), ubah Partikel menjadi Sedikit, dan ubah Penghalus tepi menjadi Mati atau FXAA. Batas gambar per detik 30 membuat laptop lebih dingin dan hemat baterai.

### Bisakah bermain dengan gamepad?

Tombol gamepad sudah disiapkan di dalam game, tetapi belum diuji, dan petunjuk di layar hanya menyebut keyboard dan tetikus. Kami menyarankan keyboard dan tetikus.

### Bisakah tombol diubah?

Belum. Tidak ada menu pengubah tombol di versi ini.

## Simpanan

### Di mana letak simpanan?

Di folder:

```text
%APPDATA%\Godot\app_userdata\BABAD- Kompas Waktu Nusantara\
```

Tempel alamat itu ke kolom alamat File Explorer, lalu tekan Enter. Nama foldernya memang "BABAD-" diikuti spasi.

| Berkas | Isi |
|---|---|
| `babad_save.json` | Kemajuan permainan: tokoh, bab, halaman catatan, rekor latihan, nilai kuis |
| `babad_settings.cfg` | Pilihan di menu Pengaturan |

Folder `logs`, `shader_cache`, dan `vulkan` di tempat yang sama dibuat otomatis dan boleh diabaikan.

### Berapa banyak simpanan yang bisa dibuat?

Satu. Game menyimpan sendiri, dan tidak ada tombol simpan. Simpanan hanya ada di komputer itu.

### Bagaimana menghapus simpanan dan mulai dari awal?

Tidak ada tombol hapus simpanan di dalam game. Ada dua cara:

- **Dari dalam game:** pilih **Mulai Baru** di layar judul. Simpanan lama ditimpa begitu kartu pelajar selesai diisi. Hati-hati, kami tidak menemukan peringatan khusus sebelum simpanan ditimpa.
- **Secara manual:** tutup game, buka folder simpanan di atas, lalu hapus `babad_save.json`. Tombol **Lanjutkan** di layar judul akan hilang.

Untuk mengembalikan Pengaturan, pakai tombol **Kembalikan ke bawaan** di menu Pengaturan, atau hapus `babad_settings.cfg`.

### Bagaimana mencadangkan simpanan?

Tutup game, lalu salin `babad_save.json` ke tempat lain. Untuk memulihkannya, tutup game dan salin berkas itu kembali ke folder simpanan. Cara ini berguna bila satu komputer dipakai bergantian.

### Kalau folder game dihapus, apakah simpanan ikut hilang?

Tidak. Simpanan berada di folder `%APPDATA%`, terpisah dari folder game. Hapus folder simpanan secara manual bila ingin membersihkan semuanya.

### Saya keluar di tengah bab. Dari mana saya melanjutkan?

Dari awal bagian terakhir yang sudah kamu mulai. Tiap bab punya 12 bagian, dan game menyimpan setiap kali bagian baru dimulai.

## Tentang game

### Apakah game ini gratis?

Ya. Game boleh dimainkan dan dibagikan gratis dalam bentuk zip aslinya. Game tidak boleh dijual atau diubah. Tidak ada pembelian di dalam game dan tidak ada iklan.

Hak cipta (c) 2026 Tim BABAD. Semua hak dilindungi. Mesin game Godot berlisensi MIT; rincian lisensi pihak ketiga ada di berkas `LISENSI_PIHAK_KETIGA.md` di repositori, dan salinannya (`LISENSI_PIHAK_KETIGA.txt`) ikut di dalam zip game bersama `LICENSE.txt`.

### Apakah kode sumbernya tersedia?

Repositori ini hanya memuat berkas rilis dan dokumentasi, tidak memuat kode sumber game.

### Apakah ada versi Android, Mac, Linux, atau web?

Belum ada. Versi 1.0.0 hanya untuk Windows 64-bit, dan kami tidak bisa menjanjikan versi lain.

### Bahasa apa saja yang tersedia?

Bahasa Indonesia saja. Tidak ada pilihan bahasa lain di versi ini.

### Apakah ada suara tokoh?

Tidak. Semua dialog berupa teks. Game punya musik dan efek suara.

### Untuk usia berapa game ini?

Rentang usia sasaran belum ditetapkan oleh tim, jadi kami tidak mencantumkan angka usia. Isinya ditulis lembut untuk anak: tidak ada adegan perang atau kekerasan yang digambarkan rinci, dan lawan berupa bayangan dan benda, bukan manusia. Orang tua dan guru kami persilakan menilai sendiri.

### Berapa lama menamatkannya?

Belum ada angka terukur, karena game belum dimainkan manusia dari awal sampai akhir. Isinya Prolog, enam bab yang masing-masing terdiri atas 12 bagian, dan Penutup. Layar Tamat akan menampilkan waktu bermainmu sendiri.

### Apakah isi sejarahnya bisa dipercaya?

Belum sepenuhnya. Isi sejarah game ini belum selesai diperiksa guru sejarah. Di dalam game, tiap halaman Buku Catatan diberi label (antara lain Catatan Sejarah, Fiksi Game, dan Cerita Rakyat), dan isi sejarah yang belum diperiksa diberi tanda "belum diverifikasi". Pakailah game ini untuk mengenal dan bertanya, lalu cocokkan dengan buku pelajaran dan gurumu. Penjelasan lengkap ada di [Untuk Guru](Untuk-Guru).

### Apakah sifat yang saya pilih mengubah akhir cerita?

Tidak. Sifat mengubah sebagian dialog dan halaman catatan yang terbuka, bukan jalan cerita.

### Siapa yang membuat game ini?

Tim BABAD: Fakhri (pemilik cerita), Nilvam (pemrogram), Fayy (artis), dan Pak Faiz (guru sejarah, pemeriksa fakta). Game ini dibuat dengan bantuan AI (Claude).

### Saya menemukan bug atau kesalahan sejarah. Lapor ke mana?

Lewat tab [Issues](https://github.com/Nivlam25/babad-kompas-waktu-nusantara/issues). Untuk bug, tulis sedang di bab mana, apa yang kamu lakukan, dan apa yang terjadi; tangkapan layar sangat membantu. Untuk koreksi sejarah, sertakan sumbernya. Panduannya ada di [Untuk Guru](Untuk-Guru).
