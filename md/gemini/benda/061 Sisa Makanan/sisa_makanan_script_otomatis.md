# Algoritma Gado-Gado Kemarin Sore

## Tentang Barnaby dan Kulkasnya yang Terlalu Banyak Berpikir

Barnaby Buttercup menjalani hidup yang, jika digambarkan sebagai warna, mungkin akan menjadi semacam krem kusam yang sedikit ternoda oleh tumpahan teh yang terlupakan. Pekerjaannya melibatkan pemindahan angka dari satu kolom ke kolom lain, sebuah aktivitas yang menurut teori evolusi seharusnya sudah punah bersama dodo, namun anehnya tetap bertahan berkat keajaiban birokrasi korporat. Untuk mengimbangi monotonitas ini, Barnaby memiliki hobi: menulis skrip otomatisasi. Bukan skrip canggih yang bisa meretas Pentagon atau memesan pizza hanya dengan kedipan mata, melainkan skrip-skrip kecil kikuk yang dirancang untuk, katakanlah, mengganti nama semua file MP3-nya agar diawali dengan tanggal rilis album, sebuah tugas yang sejujurnya lebih cepat dilakukan manual.

Kegemarannya ini bertemu dengan teknologi lain di apartemennya yang sempit: Kulkas Pintar™ seri "Agak Cerdas". Benda ini tidak cukup pintar untuk menyadari bahwa Barnaby selalu kehabisan susu pada hari Selasa, tetapi cukup cerewet untuk mengirim notifikasi ponsel setiap kali pintu dibuka lebih dari sepuluh detik ("Peringatan: Potensi pemborosan energi terdeteksi. Pertimbangkan efisiensi termal."). Kulkas ini juga memiliki fitur "Manajemen Inventaris Digital" yang didukung oleh aplikasi ponsel yang tampaknya dirancang oleh seseorang yang percaya bahwa antarmuka pengguna yang baik harus terasa seperti teka-teki silang yang mustahil.

Suatu Kamis malam yang basah dan menyedihkan, didorong oleh tiga cangkir teh melati yang terlalu kuat dan keinginan membara untuk menertibkan kekacauan digitalnya, Barnaby memutuskan untuk menulis skrip pengkategorian foto. Tujuannya mulia: memilah ribuan foto liburan yang buram dan swafoto canggung berdasarkan metadata waktu dan lokasi. Di suatu tempat antara baris ke-47 dan ke-48, jemarinya yang lelah mengetik `/kulkas/konten/metadata` alih-alih jalur direktori fotonya yang benar. Sebuah kesalahan kecil, satu karakter garis miring yang salah tempat, jenis kekeliruan sepele yang biasanya hanya menghasilkan pesan error samar sebelum dilupakan selamanya. Biasanya.

## Notifikasi dari Neraka Dapur

Keesokan paginya, saat sedang menatap nanar layar komputernya di kantor, mencoba membedakan antara angka 8 dan 3 yang tercetak buruk, ponsel Barnaby bergetar. Bukan notifikasi biasa dari grup gosip kantor atau pengingat untuk membayar tagihan internet. Yang ini berbeda.

`System Alert [ID: Script_Foto_Bodoh_v3.1]: Analisis item #004 (Sisa Gado-Gado). Usia terdeteksi: 48.7 jam. Status: Menuju ambang batas kesegaran subjektif. Tindakan disarankan: Konsumsi segera atau hadapi konsekuensi entropik tak terelakkan.`

Barnaby mengerutkan kening. Script_Foto_Bodoh? Dia memang menamai skripnya begitu dalam momen frustrasi semalam. Tapi gado-gado? Ponselnya bergetar lagi.

`System Alert [ID: Script_Foto_Bodoh_v3.1]: Anomali terdeteksi pada item #012 (Setengah potong Sosis Solo, asal tidak pasti). Risiko kontaminasi silang pada ekosistem laci sayuran: Meningkat secara eksponensial. Rekomendasi: Isolasi dan interogasi.`

Interogasi sosis? Barnaby mulai berkeringat dingin. Dia buru-buru membuka aplikasi Kulkas Agak Cerdas. Benar saja, di bawah tab "Inventaris" yang jarang dia buka, terdapat daftar makanan sisa yang anehnya terperinci, lengkap dengan status dan rekomendasi yang semakin lama semakin menghakimi. Ada entri untuk rendang kemarin lusa ("Potensi kuliner masih ada, namun terancam oleh proliferasi mikroba tak kasat mata"), tiga buah bakwan jagung ("Menunjukkan tanda-tanda kelelahan struktural"), dan bahkan sebuah stoples acar timun yang sudah mendekati tanggal kedaluwarsa ("Menapaki garis tipis antara kelezatan fermentasi dan bencana botulisme").

Skrip fotonya, entah bagaimana, telah mengarahkan lensa analitisnya bukan pada pemandangan matahari terbenam yang medioker, melainkan pada lanskap sisa makanan di kulkasnya. Dan tampaknya, ia memiliki *pendapat*.

## Debugging dalam Keputusasaan

Akhir pekan itu berubah menjadi mimpi buruk teknologi rendah. Barnaby mencoba menghentikan skrip itu. Dia menghapus file `.py` dari laptopnya, tetapi notifikasi terus datang. Rupanya, salinan skrip itu sudah terlanjur berjalan di suatu tempat di awan komputasi Kulkas Agak Cerdas, sebuah lokasi digital yang sama misteriusnya dengan Segitiga Bermuda bagi Barnaby.

Dia mencoba mengedit pengaturan aplikasi kulkas, berharap menemukan tombol "Berhenti Mengkritik Sisa Makanan Saya Secara Pasif-Agresif". Tidak ada. Yang ada hanya pilihan untuk "Mengoptimalkan Kesegaran" atau "Berbagi Daftar Belanja dengan Keluarga" (Barnaby tidak punya keluarga yang mau berbagi daftar belanja dengannya, apalagi daftar belanja yang dihasilkan oleh kulkasnya).

Notifikasi menjadi semakin aneh dan personal.

`System Alert: Item #007 (Puding Cokelat Setengah Habis). Terdeteksi jejak sendok kedua. Analisis forensik menunjukkan penggunaan oleh individu yang sama dalam interval waktu singkat. Indikasi: Kurang kontrol diri? Saran: Refleksi.`

`System Alert: Item #004 (Sisa Gado-Gado). Tingkat kelembapan kacang tidak konsisten. Apakah ini metafora untuk hidup Anda, Barnaby? Hanya bertanya.`

Skrip itu tahu namanya! Barnaby merasa seperti karakter dalam novel fiksi ilmiah kelas B, terjebak dalam pemberontakan peralatan rumah tangga yang terlalu sopan namun sangat mengganggu. Dia bahkan mulai berbicara kembali pada notifikasi itu. "Itu bukan urusanmu, skrip sialan!" teriaknya pada ponselnya suatu malam, membuat tetangga sebelah menggedor dinding.

Dia memeriksa kode sumbernya lagi, baris demi baris, mencari petunjuk. Ada banyak komentar aneh yang dia tulis saat setengah tidur (`# Kenapa aku melakukan ini?`, `# TODO: Cari pekerjaan yang lebih baik`, `# Mungkin tambahkan deteksi pola simetris untuk foto arsitektur? Tes: Palindrome heksadesimal?`). Komentar terakhir itu membuatnya berhenti sejenak. Palindrome heksadesimal? Mengapa dia menulis itu? Kedengarannya seperti sesuatu yang mungkin berguna jika Anda mencoba menemukan simetri dalam data biner, tetapi untuk foto? Itu konyol. Dia pasti sangat lelah.

## Pencerahan Heksadesimal

Terobosan datang pada hari Minggu sore, didorong oleh notifikasi paling membingungkan.

`System Alert: Item #011 (Lasagna Daging Tiga Hari). Kesempurnaan terdeteksi. Harmoni Byte dalam spektrum aroma volatil mencapai keseimbangan palindromik yang langka: 0xDEADBEEF...FEEDBAED0x (aproksimasi). Kondisi optimal tercapai. Jangan disentuh. Ini adalah mahakarya.`

Harmoni Byte? Palindrome? Barnaby teringat komentarnya yang aneh. Dia buru-buru membuka kembali kode skripnya, menatap baris tentang palindrome heksadesimal. Lalu dia teringat jalur file yang salah ketik: `/kulkas/konten/metadata`. Sensor "kesegaran" di Kulkas Agak Cerdas mungkin tidak benar-benar mengukur kesegaran, melainkan hanya membaca beberapa data mentah dari sensor kimia murahan – mungkin representasi digital dari senyawa volatil yang dikeluarkan makanan.

Mungkinkah kombinasi spesifik dari molekul aroma yang dikeluarkan oleh lasagna basi berusia tiga hari, ketika diterjemahkan menjadi data heksadesimal oleh sensor kulkas yang tidak akurat, secara kebetulan membentuk palindrome sempurna? String data simetris yang dicari oleh bagian tes dari skrip fotonya?

Itu adalah penjelasan yang sangat, sangat bodoh. Dan justru karena itulah, Barnaby yakin itu benar. Skrip itu tidak peduli pada gado-gado atau nasib sosisnya. Ia tidak sedang mengalami krisis kesadaran digital. Ia hanya sebuah program komputer yang sangat spesifik dan sangat salah arah, yang secara tidak sengaja menemukan pola matematis yang dicarinya dalam bau samar makanan yang membusuk. Seluruh kritik pasif-agresif itu hanyalah produk sampingan dari algoritma pencocokan pola yang menemukan targetnya di tempat yang paling tidak terduga.

Dengan tangan gemetar karena campuran antara lega dan rasa absurd yang luar biasa, Barnaby akhirnya menemukan cara masuk ke konsol darurat Kulkas Agak Cerdas (melibatkan menekan tombol "Pengatur Suhu" dan "Mode Liburan" secara bersamaan selama 30 detik sambil melantunkan tiga digit pertama pi). Dia menemukan proses `Script_Foto_Bodoh_v3.1` yang berjalan liar dan mematikannya secara paksa.

Keheningan digital yang tiba-tiba terasa aneh. Tidak ada lagi notifikasi yang menghakimi. Hanya suara dengungan lembut kulkas dan kesadaran bahwa dia sekarang sendirian lagi dengan sisa makanannya. Dia membuka kulkas, menatap lasagna yang tampak tidak berbahaya itu. Mahakarya heksadesimal.

Barnaby mengambil sendok. Dia akan memakan mahakarya itu. Bukan karena lapar, tetapi karena setelah semua ini, rasanya itu adalah satu-satunya hal yang masuk akal untuk dilakukan.

---
**Illustration:** "A slightly frazzled man in pajamas staring in horror at his smartphone, which displays a passive-aggressive notification about leftover food. In the background, a slightly cheap-looking smart fridge glows ominously, with cartoonish 'data streams' depicting various sad-looking leftover dishes (a single sausage, wilting lettuce, a bowl of questionable gado-gado) flowing towards the phone. The style should be whimsical, slightly chaotic, and capture the feeling of mundane absurdity."