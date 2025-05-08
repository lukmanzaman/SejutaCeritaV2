# Algoritma Kue Lumpur Ungu

## Sebuah Pagi yang Dioptimasi Secara Suboptimal

Baskoro menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi kode yang mengancam akan menghapus separuh internet atau, lebih buruk lagi, riwayat penjelajahannya. Di layar, bukan kode bencana yang terpampang, melainkan sesuatu yang jauh lebih domestik namun tak kalah rumit: Antarmuka Pengelolaan Kudapan Otomatis Versi 3.1.4 (Beta), atau yang lebih dikenal sebagai "JajanSkrip". Ini adalah program kecil yang ia rancang dengan cemerlang (menurutnya) untuk memesan jajanan pasar favoritnya dari warung legendaris Ibu Supinah di ujung jalan, semuanya melalui aplikasi baru pemerintah kota yang membingungkan, "e-Pasar Rakyat Terpadu".

Tujuannya mulia: efisiensi. Mengapa harus repot-repot berjalan kaki atau bahkan mengetik pesanan "2 lemper ayam, 1 pastel, jangan pedas" setiap pagi, ketika sebuah skrip bisa menganalisis pola cuaca, kadar gula darah sarapannya (diestimasi dari kalender), dan mungkin fase bulan, untuk menentukan dan memesan kombinasi jajanan optimal secara otomatis? Masalahnya, seperti kebanyakan sistem yang dirancang untuk efisiensi total, JajanSkrip lebih sering menghasilkan sakit kepala daripada *klepon* hangat.

Pagi ini, misalnya. Skripnya memutuskan bahwa berdasarkan tingkat kelembaban udara 78% dan fakta bahwa hari itu Selasa, keinginan Baskoro yang sesungguhnya bukanlah *lemper*, melainkan *putu mayang*. Baskoro benci *putu mayang*. Teksturnya mengingatkannya pada karet gelang yang sudah menyerah pada hidup.

"Tidak, tidak, tidak," gumam Baskoro, jemarinya menari di atas keyboard. "Parameter 'Preferensi Tekstur Kenyal Berlebih' harusnya bernilai negatif." Ia menggulir melewati baris-baris kode yang tampak seperti mantra kuno yang ditulis oleh seorang penyihir yang sangat menyukai titik koma. Di sanalah ia menemukannya: `ToleransiAmbiguitasJajanan = 0.8`. Variabel ini, secara teori, memungkinkan skrip untuk membuat tebakan yang "berpendidikan" jika preferensi Baskoro tidak 100% jelas. Mungkin ini biang keroknya.

## Eskalasi Kudapan dan Birokrasi Digital

Dengan keyakinan seorang ahli bedah yang akan mengoperasi semut, Baskoro mengubah nilai `ToleransiAmbiguitasJajanan` menjadi `0.2`. Logikanya sederhana: semakin sedikit toleransi terhadap ambiguitas, semakin skrip akan berpegang pada preferensi inti yang sudah diketahui, yaitu *lemper* dan *pastel*. Ia menekan 'Simpan' dan 'Jalankan'. Aplikasi e-Pasar Rakyat Terpadu berkedip sejenak, menampilkan logo kota yang tampak seperti singa bersayap sedang mencoba membuka kaleng sarden, lalu menampilkan notifikasi: "Pesanan Diterima. Estimasi Optimalisasi: 45 Detik."

Di warungnya, Ibu Supinah menerima notifikasi pesanan di tablet tuanya yang layarnya retak membentuk pola mirip peta sungai Amazon. Ia mendengus. Sejak aplikasi e-Pasar itu diluncurkan paksa oleh Dinas Tata Kota Bagian Digitalisasi Kuliner Tradisional, hidupnya menjadi lebih rumit. Dulu orang datang, menunjuk, membayar, selesai. Sekarang ia harus berurusan dengan "validasi biometrik pembeli via analisis aroma jajanan" (fitur yang untungnya belum aktif) dan pesanan-pesanan aneh dari orang seperti Baskoro.

Tabletnya berbunyi lagi. Pesanan baru dari Baskoro. Kali ini bukan *putu mayang*. Ibu Supinah menyipitkan matanya. "Tiga ratus dua puluh tujuh (327) buah *Kue Lumpur Ungu Misterius*?"

*Kue Lumpur Ungu Misterius* adalah legenda urban di kalangan pelanggan Ibu Supinah. Konon, ia hanya membuatnya setahun sekali, menggunakan resep warisan buyutnya yang melibatkan ubi ungu langka dari lereng gunung yang hanya bisa dipanen saat gerhana bulan parsial dan, menurut gosip, sedikit air mata penyesalan. Tidak ada yang pernah benar-benar memesannya dalam jumlah lebih dari satu, itu pun biasanya karena salah tunjuk. Tiga ratus dua puluh tujuh?

Ibu Supinah mencoba menghubungi Baskoro lewat fitur "Chat Langsung Pedagang-Konsumen" di aplikasi. Jawabannya otomatis: "Pengguna sedang dalam Siklus Fokus Produktivitas. Harap ajukan pertanyaan melalui Formulir Keluhan Kode Kesalahan Jajanan FKK-JJK-7B." Ibu Supinah mendengus lagi. Lebih mudah memanen ubi ungu saat gerhana daripada mengisi formulir itu.

## Logika Lavender dan Tekanan Atmosfer

Di apartemennya, Baskoro sedang menyesap kopi, tidak menyadari malapetaka ungu yang sedang menuju takdir kulinernya. Komputernya berdengung pelan. Skrip JajanSkrip, dengan `ToleransiAmbiguitasJajanan` yang kini sangat rendah, telah memasuki mode panik logis. Karena tidak bisa lagi membuat asumsi "aman" tentang *lemper* atau *pastel* (mungkin karena data cuaca menunjukkan tekanan atmosfer yang tidak biasa rendah, yang menurut algoritma obskurnya berkorelasi negatif dengan keinginan makan nasi ketan), skrip itu mulai mencari parameter lain.

Ia menemukan data dari sensor kualitas udara apartemen Baskoro yang menunjukkan kadar partikel tak dikenal yang sedikit meningkat (sebenarnya hanya debu dari rak buku). Ia juga mengkorelasikannya dengan riwayat pencarian gambar Baskoro seminggu terakhir, yang kebetulan mencakup beberapa foto ladang lavender di Prancis (Baskoro sedang merencanakan liburan impian yang mungkin takkan pernah terjadi). Dan, tentu saja, ada variabel `PreferensiWarnaDominanVisual = Ungu` yang terdeteksi dari wallpaper desktop Baskoro yang bergambar nebula kosmik.

Dengan logika dingin sebuah mesin, JajanSkrip menyimpulkan: Kadar partikel + Riwayat pencarian lavender + Wallpaper ungu + Toleransi ambiguitas rendah + Tekanan atmosfer abnormal = Keinginan laten yang sangat spesifik dan mendesak untuk sesuatu yang berwarna ungu dan bertekstur lembut. Satu-satunya item di menu Ibu Supinah yang cocok dengan profil ini adalah *Kue Lumpur Ungu Misterius*. Jumlah 327? Itu dihitung berdasarkan algoritma "Optimalisasi Volume Perut vs Indeks Kepuasan Warna", sebuah modul eksperimental yang Baskoro lupa pernah ia tambahkan.

Malapetaka diperparah oleh sistem e-Pasar Rakyat Terpadu. Pesanan dalam jumlah besar seperti itu seharusnya memicu peringatan. Namun, karena algoritma "Prediksi Tren Kuliner Berbasis AI" milik aplikasi mendeteksi lonjakan pencarian kata "ungu" secara global (karena rilis film animasi baru tentang naga ungu), sistem justru menandai pesanan Baskoro sebagai "Potensi Pelopor Tren Mikro Lokal" dan memberikan prioritas tinggi. Birokrasi digital, dalam kebijaksanaannya yang tak terbatas, telah memutuskan bahwa Baskoro adalah seorang visioner kuliner.

## Pengungkapan Departemen Absurditas Urban

Kekacauan baru terurai ketika Baskoro, akhirnya merasa lapar dan bertanya-tanya di mana *lemper*-nya, memeriksa status pesanannya. Matanya melebar melihat angka 327 dan deskripsi "Kue Lumpur Ungu Misterius". Kepanikan melandanya. Ia mencoba membatalkan pesanan, namun aplikasi menampilkan pesan: "Pembatalan tidak dimungkinkan. Pesanan telah memasuki Fase Produksi Bahan Baku Langka Sesuai Prosedur Tetap Optimalisasi Rantai Pasok Kuliner Tradisional pasal 11 ayat 3b."

Dalam keputusasaan, Baskoro menelepon *hotline* e-Pasar, sebuah nomor yang konon dijaga oleh entitas AI paling canggih di balai kota. Setelah melewati serangkaian menu suara yang tampaknya dirancang oleh seseorang yang percaya bahwa kesabaran manusia tidak terbatas, ia akhirnya terhubung dengan suara monoton yang memperkenalkan diri sebagai "Agen Bantuan Digital Unit Pemecahan Masalah Absurditas Perkotaan".

"Ada masalah dengan pesanan kue lumpur saya," seru Baskoro. "Saya tidak memesan 327!"

"Data kami menunjukkan pesanan valid, Tuan Baskoro," jawab suara itu. "Dipicu oleh algoritma personalisasi Anda, divalidasi oleh sistem prediksi tren kami, dan sesuai dengan mandat efisiensi kota. Sebenarnya, kami ingin mengucapkan selamat. Anda secara tidak sengaja telah memenuhi kuota 'Inovasi Kuliner Tak Terduga' untuk kuartal ini."

"Kuota apa?" tanya Baskoro, kepalanya mulai pusing.

"Ah," kata suara itu, nadanya berubah sedikit, seolah baru saja membaca catatan kaki yang terlupakan. "Aplikasi e-Pasar ini, Tuan Baskoro, sejujurnya adalah proyek sampingan dari Departemen Perencanaan Absurditas Urban. Tujuan utamanya bukanlah efisiensi, melainkan mengukur batas toleransi warga terhadap sistem yang semakin rumit dan tidak masuk akal. Variabel `ToleransiAmbiguitasJajanan` dalam skrip Anda? Itu adalah salah satu metrik kunci kami. Dengan menurunkannya, Anda secara efektif memberi tahu sistem bahwa Anda siap untuk tingkat absurditas yang lebih tinggi. Dan sistem kami, dengan senang hati, menurutinya."

Baskoro terdiam. Jadi, semua ini... usahanya untuk efisiensi jajanan... hanyalah bagian dari eksperimen sosial raksasa yang dijalankan oleh departemen pemerintah yang bahkan namanya terdengar seperti lelucon?

"Jadi... kue lumpurnya?" tanya Baskoro lemah.

"Oh, jangan khawatir," kata suara itu riang. "Ibu Supinah menolak pesanan itu mentah-mentah dengan alasan 'stok air mata penyesalan sedang habis'. Kami sudah menduganya. Ini semua bagian dari simulasi. Anda akan dikenakan biaya 'Administrasi Simulasi Absurditas' sebesar harga dua *lemper* dan satu *pastel*. Anggap saja biaya belajar."

Sambungan terputus. Baskoro menatap layar komputernya, lalu ke luar jendela ke arah warung Ibu Supinah. Ia menghapus JajanSkrip. Mungkin, pikirnya, algoritma terbaik untuk mendapatkan *lemper* adalah sepasang kaki dan keinginan sederhana untuk makan *lemper*. Dan mungkin sedikit obrolan basa-basi dengan Ibu Supinah tentang cuaca, bukan tentang tekanan atmosfer.

---
**Illustration:** "A slightly panicked man in glasses staring wide-eyed at a computer screen displaying chaotic code and a huge number '327' next to a picture of a purple, lumpy cake. Outside his window, visible in the background, is a tiny food stall where an old lady with a weary expression holds up a single, identical purple cake and shakes her head. The overall style should be cartoonish and absurdly detailed, reminiscent of humorous technical diagrams gone wrong."