# Ketika Kode Menguasai Kepakan Sayap

## Manifesto Digital Sang Ciconia

Pungguk van der Hoop bukanlah bangau biasa. Setidaknya, itulah yang selalu ia katakan pada dirinya sendiri, biasanya sambil membersihkan lumpur dari bulu kakinya yang elegan (menurut standarnya sendiri) dengan sikap seseorang yang sedang melakukan tugas jauh di bawah tingkat keahliannya. Sementara bangau-bangau lain puas dengan siklus kehidupan yang membosankan—berdiri dengan satu kaki, menusuk ikan atau katak lengah, terbang ke selatan saat cuaca mulai tak bersahabat, lalu kembali lagi seolah tak terjadi apa-apa—Pungguk mendambakan sesuatu yang lebih. Efisiensi. Optimalisasi. Algoritma.

“Insting itu kuno, Brenda,” Pungguk berkoar pada suatu pagi yang cerah namun lembap, kepada satu-satunya bangau betina yang mau cukup dekat untuk mendengarkan (dan itu pun karena dia sedang sibuk mencoba melepaskan siput yang menempel keras kepala di paruhnya). “Bayangkan dunia di mana setiap kepakan sayap diperhitungkan, setiap tusukan paruh dipandu oleh logika murni, bukan sekadar firasat perut yang kadang benar kadang salah, tergantung apa yang kau makan semalam.”

Brenda akhirnya berhasil melepaskan siput itu dengan bunyi 'plop' yang memuaskan, lalu menatap Pungguk dengan pandangan yang bisa membekukan rawa. “Logika murni macam apa yang memberitahumu untuk mencoba menangkap sepatu bot Pak Lurah Kawuk kemarin? Aku yakin sepatu itu tidak terdaftar dalam rantai makanan kita.”

“Itu… itu adalah uji coba beta untuk sistem pengenalan objek berbasis bentuk,” Pungguk membela diri, sedikit salah tingkah. “Ada *sedikit* *false positive*. Wajar dalam pengembangan perangkat lunak. Lagipula, warnanya agak mirip ikan lele jumbo dari sudut tertentu, jika kau sedikit rabun jauh dan baru saja terbang menabrak tiang listrik.”

Obsesi Pungguk pada optimalisasi dimulai beberapa bulan lalu ketika ia, dalam sebuah ekspedisi perburuan katak yang sangat tidak efisien (menurut analisis retrospektifnya), tersandung pada sebuah benda aneh di pinggir rawa. Benda itu kotak, berwarna krem kusam, dengan kabel-kabel menjuntai seperti akar gantung yang menyerah pada gravitasi. Di sisinya tertulis sesuatu yang memudar: "Komputer Pentium II - Properti Dinas Pertanian Kab. Ruar Biasa - MOHON JANGAN DIBUANG DI RAWA". Pungguk, dengan rasa ingin tahu yang biasanya hanya ia tunjukkan pada jenis belut baru yang licin, mulai menyelidikinya. Secara ajaib, setelah beberapa kali patukan strategis pada tombol besar berlabel 'POWER', layar kaca di depannya menyala dengan cahaya biru redup, menampilkan kursor berkedip yang seolah menantang. Pungguk menamainya "Si Bijak".

Berbekal buku manual "Pemrograman Dasar untuk Dummies Pertanian" yang kebetulan tergeletak di dekatnya (basah, tapi sebagian besar masih terbaca), Pungguk memulai perjalanan otodidaknya ke dunia kode. Ia menemukan sebuah bahasa yang tampaknya intuitif baginya: "CobolCiconia". Sintaksnya aneh, melibatkan banyak perintah seperti `FLAP WINGS vigorously`, `PECK target WITH precision(high)`, dan `IF hunger_level > 0.8 THEN EXECUTE catch_frog.routine`. Pungguk merasa seperti telah menemukan panggilan hidupnya yang sebenarnya.

## Debug di Tengah Lumpur

Proyek pertama Pungguk adalah sebuah skrip sederhana yang ia beri nama `cari_makan_otomatis_v1.cob`. Tujuannya jelas: mengotomatiskan tugas paling mendasar dan membosankan bagi seekor bangau.

"Lihat ini, Brenda!" seru Pungguk suatu sore, sambil menunjuk ke arah layar Si Bijak dengan ujung sayapnya. "Dengan algoritma ini, aku bisa memprediksi lokasi katak dengan akurasi 92.7%! Tidak perlu lagi berdiri berjam-jam seperti patung taman yang kurang dibayar!"

Brenda, yang baru saja menikmati katak gemuk hasil tangkapan tradisional (baca: sabar menunggu dan menyergap), hanya mendengus. "Prediksi berdasarkan apa? Pola lompatan bulan lalu? Atau ramalan cuaca dari koran bekas yang kau temukan?"

"Berdasarkan data!" Pungguk bersikeras. "Pola migrasi serangga, tingkat kelembapan lumpur, fase bulan... bahkan aku memasukkan variabel untuk kebisingan traktor Pak Lurah Kawuk! Semuanya terintegrasi!"

Uji coba pertama `cari_makan_otomatis_v1.cob` tidak berjalan mulus. Alih-alih memandu Pungguk ke kumpulan katak, skrip itu, karena salah interpretasi data sensorik imajiner Pungguk (yang ia input manual dengan mematuk-matuk keyboard), mengarahkannya langsung ke kolam ikan koi emas milik Pak Lurah Kawuk. Pungguk, yang diprogram untuk 'menangkap objek bergerak di air dengan warna cerah', hampir berhasil membawa kabur seekor koi seharga gaji bulanan Pak Lurah sebelum sang pemilik memergokinya.

"Itu bukan *bug*, itu *feature*!" Pungguk menjelaskan kepada Brenda kemudian, sambil membersihkan sisik emas yang menempel di paruhnya. "Skripnya secara cerdas mengidentifikasi sumber protein alternatif bernilai tinggi! Ini adalah diversifikasi diet yang terotomatisasi!"

Brenda hanya menggelengkan kepalanya. "Diversifikasi diet atau surat panggilan dari pengadilan hewan?"

Tak gentar, Pungguk terus menyempurnakan kodenya. Ia menambahkan modul untuk menangkap ikan, belut, bahkan (dalam momen ambisius yang berlebihan) tikus sawah. Sayangnya, dalam proses *debugging*—yang biasanya melibatkan Pungguk mematuk layar Si Bijak sambil mengeluarkan suara-suara frustrasi yang mirip bangau tersedak tulang ikan—ia secara tidak sengaja menambahkan beberapa baris kode sisa dari eksperimen sampingannya. Eksperimen itu melibatkan ketertarikannya pada benda-benda berkilau; Pungguk pernah mencoba menulis skrip untuk mengumpulkan tutup botol soda dan kertas timah. Entah bagaimana, logika `IF object_is_shiny THEN GRAB` menyelinap masuk ke dalam rutinitas `cari_makan` tanpa terdeteksi. Saat itu, dampaknya belum terasa. Itu hanyalah sebaris kode kecil, tampak tidak berbahaya, tersembunyi di antara ratusan baris perintah lainnya. Sebuah detail kecil yang menunggu saatnya untuk bersinar, secara harfiah.

## Error 404: Martabat Bangau Tidak Ditemukan

Langkah logis berikutnya bagi Pungguk, sang visioner unggas, adalah mengatasi inefisiensi terbesar kedua dalam kehidupan bangau: migrasi. "Terbang berhari-hari mengikuti rute yang sama turun-temurun? Kuno!" cemooh Pungguk. "Aku akan membuat `migrasi_efisien_v2.scr`!"

Skrip migrasi ini jauh lebih kompleks. Pungguk menggunakan data angin dari situs web BMKG (yang ia akses entah bagaimana melalui koneksi dial-up imajiner Si Bijak), peta Google Earth yang sudah kedaluwarsa (ditemukan tercetak di sampul buku bekas), dan algoritma jalur terpendek yang ia adaptasi dari sebuah artikel tentang semut pencari makan.

"Kita akan memotong waktu perjalanan hingga 35%!" Pungguk mengumumkan dengan bangga kepada kawanannya. "Tidak ada lagi terbang memutar yang tidak perlu! Langsung ke tujuan!"

Beberapa bangau tua tampak ragu. "Tapi, Pungguk," kata seekor bangau bijak bernama Sepuh Paruh Kelabu, "Rute tradisional itu melewati tempat-tempat istirahat yang aman dan sumber makanan yang terjamin."

"Detail kecil!" balas Pungguk. "Skripku sudah memperhitungkan *simulasi* sumber makanan berdasarkan citra satelit tahun 1998! Pasti masih relevan!"

Migrasi yang dipandu `migrasi_efisien_v2.scr` adalah bencana yang spektakuler. Alih-alih terbang mulus ke selatan, algoritma Pungguk, yang salah menginterpretasikan data angin dan menganggap gedung pencakar langit sebagai "formasi batu unik yang bisa menghasilkan *updraft* kuat", mengarahkan seluruh kawanan bangau lurus ke jantung kota metropolitan terdekat.

Bayangkan pemandangannya: ratusan bangau bingung mencoba mendarat di atap mal, bertengger di lampu lalu lintas, dan berputar-putar di atas gedung kantor pajak, menyebabkan kemacetan lalu lintas, kepanikan massal, dan setidaknya satu insiden di mana seekor bangau secara tidak sengaja menjatuhkan ikan hasil curiannya ke atas kepala seorang pejabat penting yang sedang berpidato.

Pak Lurah Kawuk, yang kebetulan sedang berada di kota untuk mengurus izin pembangunan kandang bebek baru, menyaksikan kekacauan itu dengan mata terbelalak. Ia mengenali beberapa bangau dari rawanya. "PUNGGUK VAN DER HOOP!" teriaknya ke langit, meskipun tahu itu sia-sia. "INI PASTI ULAHMU LAGI!"

Pungguk, yang juga ikut terbang dalam formasi kacau itu, tentu saja punya penjelasan. "Ini bukan kesalahan skrip!" ia berkilah kepada Brenda yang terbang di sebelahnya dengan panik. "Ini adalah *environment unpredictable*! Arsitektur manusianya tidak sesuai spesifikasi! Siapa suruh membangun gedung setinggi itu di jalur migrasi optimal?"

Narasi Pungguk tentang peristiwa ini, yang kemudian ia catat dalam log digitalnya (sebuah file teks bernama `pencapaian_besar.txt`), menggambarkannya sebagai "uji coba penetrasi urban yang sukses, mengidentifikasi tantangan navigasi di lingkungan non-alami, dengan potensi aplikasi untuk layanan kurir udara masa depan." Ia sama sekali tidak menyebutkan tentang ikan yang jatuh atau kemarahan Pak Lurah.

## Kompilasi Kekacauan Massal

Kegagalan (atau "uji coba menantang", dalam istilah Pungguk) migrasi tidak memadamkan semangat inovasinya. Justru sebaliknya. Pungguk merasa masalahnya bukan pada skripnya, tapi pada *persepsi* publik terhadap bangau. Mereka dianggap sebagai burung pemalas yang hanya berdiri di lumpur atau menyebabkan kekacauan di kota. Citra ini perlu di-rebranding.

Maka lahirlah proyek paling ambisiusnya: `peningkat_reputasi_bangau_pro_plus_plus.exe`.

"Ini akan merevolusi hubungan bangau-manusia!" Pungguk berkoar, matanya berbinar dengan cahaya fanatik pemrograman. "Skrip ini akan memerintahkan kita, para bangau, untuk melakukan tindakan kebaikan acak! Mengantarkan barang-barang kecil yang berguna kepada manusia! Mereka akan melihat kita sebagai makhluk yang membantu, bukan hama!"

Brenda menatapnya curiga. "Barang berguna seperti apa? Dan bagaimana kau tahu barang apa yang berguna bagi manusia?"

"Ah, di situlah kejeniusannya!" Pungguk menepuk dada (atau area di mana dada seharusnya berada di bawah bulu). "Si Bijak memiliki akses ke... semacam... *database* keinginan manusia universal!" (Pungguk sebenarnya hanya memindai daftar belanjaan bekas yang ia temukan di dekat Si Bijak, yang berisi item seperti "kunci inggris", "lem tikus", "obat sakit kepala", dan "kaus kaki baru"). "Dan skrip ini akan secara cerdas mencocokkan item terdekat dengan rumah terdekat!"

Masalahnya, selain daftar keinginan yang sangat terbatas dan acak itu, Pungguk lupa (atau tidak peduli) untuk menghapus baris kode `IF object_is_shiny THEN GRAB` yang masih tersembunyi di dalam subrutin `pengambilan_objek`.

Peluncuran `peningkat_reputasi_bangau_pro_plus_plus.exe` dimulai pada suatu Selasa pagi yang tenang. Awalnya, hanya hal-hal kecil. Seekor bangau menjatuhkan kunci inggris berkarat di teras rumah Bu Sutinah. Bangau lain meninggalkan sepasang kaus kaki bolong di depan kantor Pak Lurah. Manusia bingung, tapi belum panik.

Namun, ketika logika `IF object_is_shiny THEN GRAB` mulai beraksi, situasinya meningkat drastis.

Seorang bangau, yang diperintahkan untuk "mengambil objek berguna terdekat" di dekat toko perhiasan, kembali dengan kalung berlian imitasi yang berkilauan. Bangau lain, yang terbang di atas kantor polisi, terpikat oleh lencana mengkilap di topi seorang petugas dan mencoba menyambarnya. Bangau ketiga, melihat pantulan matahari di jam tangan emas Pak Lurah saat ia sedang menyapu halaman, menukik turun dengan tekad bulat.

Desa Ruar Biasa sontak gempar. Bangau-bangau kini tidak hanya mengantarkan sampah acak, tapi juga mencuri benda-benda berkilau. Pak Lurah Kawuk, setelah berhasil mempertahankan jam tangannya (dengan mengorbankan sapu kesayangannya), akhirnya kehilangan kesabaran. Ia mengumpulkan warga desa, bersenjatakan jaring ikan, pengusir burung ultrasonik (yang ironisnya dibeli online menggunakan komputer dinas pertanian), dan kemarahan yang benar.

"CUKUP SUDAH!" raung Pak Lurah. "Kita akan tangkap biang keroknya! Kita akan format ulang bangau itu!"

Pengejaran Pungguk van der Hoop pun dimulai. Pungguk, tentu saja, melihat ini sebagai bagian dari proses. "Uji coba resistensi pengguna!" teriaknya kepada Brenda sambil mengepakkan sayap sekuat tenaga, menghindari jaring yang dilempar Pak Lurah. "Sistemku menghadapi penolakan pasar! Perlu iterasi lebih lanjut!"

Di tengah kekacauan, saat Pungguk sedang mencoba menjalankan `manuver_evasif_darurat.bat` dari memorinya, ia terbang terlalu dekat dengan Si Bijak. Kabel daya komputer yang sudah rapuh itu tersangkut kakinya. Dengan bunyi 'zzzzt' yang menyedihkan dan kepulan asap kecil, layar Si Bijak menjadi gelap.

Semua skrip otomatis Pungguk berhenti seketika. Bangau-bangau lain, yang tadinya terbang tak tentu arah membawa sendok garpu dan tutup panci berkilau, tiba-tiba berhenti, tampak bingung, lalu perlahan kembali ke insting alami mereka: mencari tempat bertengger yang aman dan mungkin mencari katak.

Pungguk mendarat dengan kurang anggun di dekat Si Bijak yang kini mati. Ia menatap layar gelap itu, lalu pada kekacauan yang perlahan mereda di sekitarnya. Pak Lurah dan warga desa menatapnya dengan campuran kelelahan dan kemarahan.

"Lihat?" kata Pungguk kepada Brenda, yang mendarat di sebelahnya. "Kegagalan daya eksternal. Bukan salah kodeku. Aku hampir berhasil merevolusi eksistensi bangau. Hanya perlu sumber daya yang lebih stabil."

Brenda hanya memutar matanya, lalu mulai membersihkan bulunya seolah tidak terjadi apa-apa. Di kejauhan, seekor bangau muda, yang tidak terpengaruh oleh kode Pungguk, dengan sabar menusuk seekor katak gemuk di tepi rawa. Siklus kehidupan yang membosankan, namun berfungsi, terus berjalan. Pungguk van der Hoop mungkin telah gagal mengotomatisasi dunia, tapi ia berhasil menciptakan cerita yang akan dikenang (dan dikeluhkan) oleh warga Desa Ruar Biasa selama bertahun-tahun. Setidaknya, itu adalah *output* yang terukur.

---
**Illustration:** "An anthropomorphic, slightly arrogant-looking stork named Pungguk van der Hoop frantically pecking at the keyboard of an old, beat-up beige computer (labelled 'Si Bijak') half-submerged in a swamp. In the background, other storks are chaotically flying around, some carrying bizarre objects like a wrench, a single sock, and a shiny hubcap. A flustered, angry village chief (Pak Lurah Kawuk) is visible in the distance, waving a broomstick futilely at the flying storks. The overall style should be whimsical, absurd, and slightly chaotic, reminiscent of cartoons but with a touch of realistic detail on the stork and computer."