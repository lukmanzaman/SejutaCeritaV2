# DOS dan Tempe Bacem: Panduan Sistem Operasi Kuliner

## Sebuah Masalah yang Tidak Pernah Diminta

Bayangkan sebuah kota kecil di Jawa Tengah bernama Desa Sambung Komputer. Desa ini begitu terpencil sehingga penduduknya lebih mengenal nama-nama seperti "Pak Joko Tukang Tambal Ban" daripada "Bill Gates." Namun, entah bagaimana, desa ini memiliki satu keistimewaan: komputer pertama yang dimiliki seluruh desa masih menjalankan sistem operasi DOS. Bukan Windows, bukan Linux, tetapi DOS, sistem operasi yang lebih kuno daripada resep nenek moyang mereka untuk membuat Tempe Bacem.

Masalahnya dimulai ketika Bu Siti, juru masak legendaris desa, memutuskan untuk mendigitalkan resep Tempe Bacem miliknya. Dia mendengar dari keponakannya di kota besar bahwa "digitalisasi itu masa depan." Sayangnya, komputer satu-satunya di desa hanya bisa menjalankan DOS, dan satu-satunya program yang mereka miliki adalah editor teks sederhana bernama `EDIT.COM`. Tentu saja, ini bukanlah alat yang dirancang untuk resep kuliner.

## Masuk ke Dunia Digital dengan DOS

"Kalau ini bisa buat mengetik surat cinta Pak Lurah ke Bu Guru, pasti bisa buat resep Tempe Bacem juga," kata Pak Budi, teknisi desa yang sebenarnya hanya tahu cara memukul monitor agar nyala.

Maka dimulailah proyek ambisius untuk mengubah resep Tempe Bacem menjadi file `.TXT`. Namun, ada satu masalah: DOS memiliki keterbatasan ruang dan tidak mendukung font yang indah atau tata letak halaman seperti Microsoft Word. Jadi, setiap bahan dan langkah harus ditulis dengan efisiensi maksimal.

"1kgTempe|2sdmGula|3btrBawang|Rebus20mnt" adalah baris pertama yang mereka ketik. Tapi Bu Siti, yang terbiasa dengan catatan resep yang penuh margin dan coretan, merasa ini terlalu kaku.

"Mana bisa orang ngerti kalau cuma begitu? Tempe Bacem itu seni, bukan matematika!" katanya sambil mengibas-ngibaskan sendok kayu ke arah Pak Budi.

Pak Budi, yang tidak ingin sendok kayu itu mendarat di kepalanya, memutuskan untuk memasukkan elemen interaktif ke dalam file tersebut. "Kita bisa pakai batch file!" katanya dengan penuh semangat.

## Batch File yang Mengubah Segalanya

Pak Budi menjelaskan bahwa batch file adalah cara untuk membuat DOS melakukan sesuatu secara otomatis. Dia mengetik:

```
@echo off
echo Selamat datang di Panduan Tempe Bacem Interaktif!
echo --------------------------------------------
echo 1. Lihat Bahan
echo 2. Lihat Langkah
echo 3. Keluar
choice /c 123 /n /m "Pilihan Anda:"
if errorlevel 3 goto keluar
if errorlevel 2 goto langkah
if errorlevel 1 goto bahan

:bahan
echo 1kg Tempe, 2sdm Gula Jawa, 3btr Bawang Merah...
pause
goto start

:langkah
echo Rebus semua bahan selama 20 menit...
pause
goto start

:keluar
echo Terima kasih telah menggunakan Panduan Tempe Bacem!
exit
```

"Ini seperti permainan video," kata Pak Budi dengan bangga. Bu Siti hanya mengangguk, meskipun dia sebenarnya tidak mengerti apa itu "permainan video."

## Ujian Pertama Sistem

Ketika batch file itu akhirnya diuji, seluruh desa berkumpul untuk menyaksikan. Anak-anak kecil duduk di lantai, para ibu membawa keranjang belanja, dan Pak Lurah berdiri di depan, mengamati layar hitam dengan tulisan putih berkelap-kelip.

"Tekan 1 untuk melihat bahan," kata Pak Budi dengan suara seorang presenter televisi. Pak Lurah menekan tombol "1," dan layar menampilkan daftar bahan.

"Wow," gumam seorang anak kecil. "Komputer bisa memasak?"

"Tentu saja tidak," jawab Bu Siti dengan cepat. "Yang memasak tetap aku. Ini cuma untuk catatan!"

Namun, masalah muncul ketika Pak Lurah iseng menekan tombol yang tidak ada di pilihan, seperti "4." Komputer langsung mengeluarkan pesan kesalahan, dan Bu Siti mulai panik.

"Apakah ini artinya resepnya rusak?" tanyanya.

"Tidak, tidak," jawab Pak Budi sambil berkeringat. "Ini hanya sistem operasi DOS, Bu. Dia sensitif."

## Resep yang Mendunia

Meski begitu, proyek ini sukses besar. Batch file itu menjadi sensasi di desa, dan bahkan diliput oleh media lokal. "Desa Sambung Komputer: Menghidupkan Kembali DOS Demi Tempe Bacem!" adalah judul yang terpampang di koran.

Namun, dampak terbesar datang ketika seorang wisatawan dari kota besar mengunjungi desa itu dan membawa pulang batch file tersebut. Dalam waktu singkat, file itu menjadi viral di kalangan komunitas penggemar teknologi retro. Orang-orang dari seluruh dunia mulai mengunduhnya, meskipun sebagian besar tidak tahu apa itu Tempe Bacem.

"Apakah ini bagian dari permainan teka-teki?" tanya seorang pengguna forum teknologi.

"Tidak, ini adalah resep sungguhan," jawab Pak Budi, yang kini memiliki akun media sosial dengan nama pengguna @DOS_chef.

## Pelajaran dari Sambung Komputer

Proyek ini mengajarkan banyak hal kepada penduduk Desa Sambung Komputer. Pertama, teknologi kuno seperti DOS masih bisa relevan jika digunakan dengan kreativitas. Kedua, Tempe Bacem adalah bahasa universal. Dan ketiga, jangan biarkan Pak Lurah menekan tombol sembarangan di komputer.

Bu Siti kini menjadi selebriti kuliner, dan Pak Budi membuka kursus online tentang "Pemrograman Batch File untuk Resep Tradisional." Desa Sambung Komputer tidak hanya menjadi pusat teknologi retro, tetapi juga tempat ziarah bagi pencinta kuliner dan penggemar DOS di seluruh dunia.

---

**Ilustration:** "a whimsical scene of villagers gathered around an old DOS computer, with a chef and a technician arguing while a batch file displaying a tempeh recipe runs on the screen; a confused mayor pressing random keys on the keyboard"