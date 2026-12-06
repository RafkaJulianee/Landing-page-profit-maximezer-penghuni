# DESIGN.md: KosinAja Profit Maximizer Penghuni Landing Page

## Design Read
Reading this as: long-term tenant retention, room upgrade, and referral program landing page for active boarding-house residents (penghuni kos aktif, mahasiswa, dan pekerja), in a warm welcoming residential-companion language, dial ENERGY 2 / RHYTHM 3 / MOTION 1.

## Dial
Dial: ENERGY 2 / RHYTHM 3 / MOTION 1

- **ENERGY 2 (Balanced):** Hangat, akrab, dan menenangkan layaknya hunian kos yang terawat baik serta transparan, tanpa hiasan berlebihan.
- **RHYTHM 3 (Varied):** Enam bagian disusun dengan komposisi berbeda sesuai alur pengalaman penghuni aktif:
  1. Split hero editorial dengan kartu peta 4 kemudahan penghuni aktif (100% gratis akses website).
  2. Tata letak dua kolom konfirmasi perpanjangan sewa lengkap dengan simulasi pilihan durasi (6 bulan atau 1 tahun).
  3. Papan katalog ketersediaan tipe kamar di kos yang sama (lengkap dengan status Aktif, Kamar Penuh, Memuat, dan Gangguan) untuk simulasi pindah atau naik tipe kamar.
  4. Alur tiga tahap horizontal program ajak teman (referral penghuni) dilengkapi fitur salin pesan ajakan untuk teman kuliah atau rekan kerja.
  5. Tata letak buku kepastian layanan masa tinggal berdampingan dengan lembar komitmen akses 100% gratis di luar biaya sewa kamar.
  6. Penyusun pesan rencana hunian interaktif (perpanjang sewa, pindah tipe kamar, atau ajak teman) yang terhubung ke WhatsApp.
- **MOTION 1 (Calm):** Hanya transisi warna hover, penanda fokus papan ketik, dan pembaruan status interaktif tanpa animasi berulang.

## Identitas & Motif Khas (Identity Motif)
- **Motif Utama:** *Kartu Masa Tinggal Penghuni & Plakat Ketersediaan Kamar*. Menonjolkan penanda akses `100% Gratis bagi Penghuni`, status ketersediaan tipe kamar di kos yang sama, serta alur konfirmasi kontrak jangka panjang yang praktis.
- **Logo:** Wordmark teks murni `KosinAja` dengan penanda halaman `Penghuni Aktif · 100% Gratis` tanpa ikon generik.

## Palet Warna (Terverifikasi WCAG AA pada Mode Siang & Malam)

### Mode Siang (Default)
- **Kanvas Utama (`--bg-canvas`):** `#FAF6F0` (Krem Linen Hangat)
- **Permukaan Kartu (`--bg-surface`):** `#FFFFFF` dan `#F2EAE0` (Plester Hangat)
- **Permukaan Halaman Teduh (`--bg-courtyard`):** `#E6F0EB`
- **Teks Utama (`--text-primary`):** `#1F1A17` (rasio 16.01:1 di atas `#FAF6F0`)
- **Teks Sekunder (`--text-secondary`):** `#4F433B` (rasio 8.87:1 di atas `#FAF6F0`, 8.02:1 di atas `#F2EAE0`)
- **Warna Inti Brand (`--brand-green`):** `#1E4635` (Hijau Teduh Halaman Kos, rasio 9.84:1 di atas `#FAF6F0`; teks putih `#FFFFFF` di atas `#1E4635` rasio 10.59:1)
- **Satu Aksen Sengaja (`--accent-cta`):** `#B84324` (Terakota Genteng Kos, teks putih `#FFFFFF` rasio 5.43:1; hover `#99351A` rasio 7.30:1), khusus untuk tombol tindakan utama penghuni
- **Teks Aksen (`--accent-text`):** `#99351A` (rasio 6.78:1 di atas `#FAF6F0`, 7.30:1 di atas `#FFFFFF`)
- **Garis Batas Kontrol (`--border-strong`):** `#78695B` (rasio 4.91:1 di atas `#FAF6F0`, melampaui ambang 3:1 non-teks)

### Mode Malam
- **Kanvas Utama (`--bg-canvas`):** `#171412`
- **Permukaan Kartu (`--bg-surface`):** `#221D1A` dan `#2C2521`
- **Permukaan Halaman Teduh (`--bg-courtyard`):** `#1C3128`
- **Teks Utama (`--text-primary`):** `#F5EFE8` (rasio 16.06:1 di atas `#171412`)
- **Teks Sekunder (`--text-secondary`):** `#CFC3B6` (rasio 9.64:1 di atas `#221D1A`)
- **Warna Inti Brand (`--brand-green`):** `#8CD1AF` (rasio 9.42:1 di atas `#221D1A`)
- **Satu Aksen Sengaja (`--accent-cta`):** `#E86F4B` dengan teks gelap `#171412` (rasio 5.94:1)
- **Garis Batas Kontrol (`--border-strong`):** `#9E8E80` (rasio 5.27:1 di atas `#221D1A`)

## Tipografi & Skala Responsif
- **Tajuk (`Fraunces`):** Serif humanis hangat yang menghadirkan suasana hunian yang ramah dan serasi dengan halaman KosinAja lainnya.
- **Isi & Kontrol (`Plus Jakarta Sans`):** Sans-serif berdaya baca tinggi di layar ponsel maupun laptop dengan `font-variant-numeric: tabular-nums`.
- **Ukuran Fluid:** Menggunakan `clamp()` dengan 3 rentang tata letak (`<640px`, `640px-1023px`, `>=1024px`).

## Alasan Satu Baris untuk Setiap Keputusan Utama (R-31)
- **Warna:** Krem linen, hijau halaman, dan terakota genteng menyatukan halaman penghuni aktif ke dalam identitas visual keluarga KosinAja yang hangat dan akrab.
- **Tata Letak:** Urutan bagian mengikuti perjalanan penghuni yang sudah betah tinggal di kos: memperpanjang kontrak jangka panjang, memantau kamar lebih luas di kos yang sama, mengajak teman kuliah/kerja, menikmati kepastian layanan harian, hingga mengirim konfirmasi secara gratis.
- **Tipografi:** `Fraunces` memberi sentuhan hunian yang bersahabat pada tajuk bagian, sementara `Plus Jakarta Sans` memastikan keterbacaan informasi kontrak dan formulir rencana hunian.
- **Spasi:** Variasi ruang antarbagian membedakan penjelasan naratif dari papan simulasi interaktif sesuai dial RHYTHM 3.
- **Radius Sudut:** Tiga ukuran sudut fungsional (`6px` untuk tombol dan penanda status, `12px` untuk kartu tipe kamar dan tahapan, `16px` untuk panel simulasi utama) mencegah bentuk serba kapsul.
- **Bayangan:** Bayangan tipis hanya dipakai pada kartu peta kemudahan di hero dan panel penyusun pesan di bagian akhir untuk menandai fokus utama.
- **Ikon:** Hanya menggunakan ikon fungsional yang mewakili arti sebenarnya (matahari/bulan untuk mode tampilan dan tiga garis untuk tombol menu seluler).
