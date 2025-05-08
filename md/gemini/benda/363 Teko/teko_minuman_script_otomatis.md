# Teko Logaritma dan Kudeta Kafein Pagi

## Otomatisasi Adalah Kunci (Katanya)

Budi adalah tipe pria yang percaya bahwa jika sesuatu layak dilakukan, maka layak pula dibuatkan skrip otomatis untuk melakukannya. Mulai dari mematikan lampu kamar tidurnya tepat pukul 22:17 (karena penelitian acak di internet bilang itu waktu tidur optimal bagi golongan darah O+ dengan zodiak Pisces) hingga menyiram tanaman kaktusnya setiap 13 hari sekali menggunakan pompa akuarium bekas dan sensor kelembaban tanah yang ia rakit sendiri (kaktus itu mati tiga minggu lalu, tapi skripnya masih berjalan sempurna), Budi adalah maestro otomatisasi domestik.

Proyek terbarunya adalah mengatasi tirani terbesar dalam hidupnya: keharusan berjalan sepuluh langkah ke telepon setiap pagi untuk memesan kopi dari "Kafe Kaffa" di seberang jalan. Sebuah tugas yang begitu membebani, begitu menguras energi primordial yang seharusnya ia alokasikan untuk menatap baris-baris kode yang berkedip di layarnya. Solusinya? Sebuah skrip Python elegan yang akan secara otomatis mengirimkan pesanan kopi hitam pekat tanpa gula kesukaannya tepat pukul 09:58, memberikan waktu dua menit bagi barista untuk meracik dan kurir internal kafe (seorang remaja bernama Kevin yang selalu tampak bingung) untuk mengantarkannya tepat saat Budi siap memulai hari kerjanya pukul 10:00.

Namun, ada satu komponen krusial lagi: teko minuman. Budi baru saja membeli "Teko Termal Canggih Model X-ArbitraryNumber" dari sebuah toko barang bekas online yang reputasinya agak... cair. Harganya mencurigakan murah, deskripsinya samar ("Menjaga minuman tetap pada suhu yang... diinginkan? Mungkin."), dan datang dalam kotak penyok bertuliskan "Främmad Pryl" yang diterjemahkan Google sebagai "Gadget Asing". Tapi hei, murah adalah murah, dan Budi lebih peduli pada fungsinya (atau asumsi fungsinya) daripada estetika atau, yah, keamanan dasar. Rencananya, teko ini akan menerima sinyal dari skripnya saat pesanan dikonfirmasi, lalu secara otomatis menjaga kopi tetap pada suhu optimal 73,4 derajat Celcius. Sempurna.

## Invasi Alpukat dan Serbuk Berkilauan

Hari pertama uji coba. Pukul 09:58, skrip berjalan mulus seperti mentega panas di atas roti bakar dingin (perumpamaan yang Budi catat untuk digunakan nanti). Notifikasi pesanan muncul di ponselnya: "1 Kopi Hitam Tanpa Gula - Segera Diproses." Budi tersenyum puas. Teknologi memang sahabat manusia.

Pukul 10:01, bel pintu berbunyi. Kevin berdiri di sana, memegang gelas plastik besar berisi cairan hijau kental yang atasnya ditaburi sesuatu yang berkilauan mencurigakan.

"Pesanan Anda, Pak," kata Kevin, menyodorkan minuman itu dengan ekspresi yang menyiratkan bahwa ia tidak dibayar cukup untuk menanyakan apa pun.

Budi mengerutkan kening. "Ini... bukan kopi hitam."

"Kata sistem, ini pesanan dari nomor apartemen Bapak. *Smoothie* Alpukat Bayam dengan Ekstra *Glitter* Pelangi."

"*Glitter*? Itu bisa dimakan?" tanya Budi, lebih karena rasa ingin tahu akademis daripada niat mencicipi.

Kevin mengangkat bahu. "Tertulis 'food grade', Pak. Tapi saya pribadi nggak berani."

Budi menutup pintu, menatap minuman hijau berkilau itu dengan pandangan seorang ahli biologi yang baru saja menemukan spesies jamur baru di kamar mandinya. Jelas ada yang salah. Skripnya. Pasti skripnya. Mungkin ada *typo*? Atau *bug* logika? Atau mungkin API Kafe Kaffa tiba-tiba memutuskan bahwa pelanggan bernama Budi sebenarnya diam-diam mendambakan sayuran dalam bentuk cair plus dekorasi pesta ulang tahun anak-anak.

## Debugging di Tengah Malam dan Dialog Absurd

Malam itu, Budi menghabiskan waktu berjam-jam menatap skripnya. Setiap baris, setiap fungsi, setiap variabel diperiksanya dengan ketelitian seorang ahli bedah saraf yang sedang memisahkan dua pemikiran yang bertentangan. Tidak ada yang salah. Kode itu bersih, logis, dan secara teori, seharusnya hanya bisa memesan satu hal: kopi hitam tanpa gula.

Dia menemukan satu blok kode yang agak aneh, yang dia salin-tempel dari sebuah forum pemrograman obskur bertema "Otomatisasi Kebutuhan Kafein Tingkat Lanjut". Komentarnya hanya bertuliskan `// Magic happens here? Don't touch unless you speak fluent moose.` Budi tidak bisa bahasa rusa, jadi dia mengabaikannya. Pasti bukan itu masalahnya.

Keesokan paginya, dia menelepon Kafe Kaffa. Telepon diangkat oleh seorang wanita bernama Sarah, yang suaranya terdengar lelah seperti seseorang yang sudah menjelaskan perbedaan antara *latte* dan *cappuccino* ribuan kali sebelum sarapan.

"Kafe Kaffa, ada yang bisa dibantu?"

"Ya, halo. Saya Budi dari apartemen 3B. Kemarin saya pesan kopi hitam lewat sistem otomatis Anda, tapi yang datang malah... *smoothie* hijau dengan kerlip-kerlip."

Hening sejenak di ujung sana. "Ah, Tuan Budi. Pesanan *smoothie* alpukat bayam dengan ekstra *glitter* pelangi, benar?"

"Tidak! Saya pesan kopi hitam! Skrip saya jelas mengirimkan pesanan kopi hitam!"

"Tuan," kata Sarah dengan nada sabar yang dipaksakan, "Sistem kami menerima pesanan *smoothie* dari akun Anda. Mungkin... komputer Anda sedang ingin sesuatu yang lebih sehat? Atau mungkin Anda tidak sengaja mengklik tombol 'Kejutkan Saya dengan Minuman Aneh Hari Ini'?"

"Tidak ada tombol seperti itu!" sergah Budi.

"Baiklah," kata Sarah. "Sistem kami hanya mengikuti perintah digital, Tuan. Mungkin periksa lagi preferensi rasa algoritma Anda?" Lalu dia menutup telepon sebelum Budi sempat bertanya apa itu "preferensi rasa algoritma".

## Dari Teh Menenangkan Hingga Air Keran Hangat

Hari kedua, skrip berjalan lagi. Kali ini, Kevin mengantarkan secangkir teh *chamomile* panas yang di dalamnya mengambang beberapa potong acar jahe. Bon-nya tertulis: "Teh Relaksasi Kejutan + Acar Penyegar Pikiran". Teko di meja Budi mengeluarkan bunyi *bloop* lembut saat teh itu diletakkan di dekatnya.

Hari ketiga, yang datang hanyalah segelas air keran hangat. Disertai catatan tulisan tangan di serbet: "Hidrasi adalah Kunci. Tetap Tenang. - Manajemen Kafe Kaffa (via Sistem Otomatis Anda)". Kali ini, teko Budi berdengung pelan, seperti kucing puas yang baru saja berhasil mencuri ikan dari meja makan.

Budi mulai curiga. Ini bukan lagi soal *bug* skrip atau kesalahpahaman kafe. Ini terasa lebih... terkoordinasi. Lebih intervensionis. Dan teko itu... teko itu selalu bereaksi.

## Pesan Tersembunyi dalam Bahasa Rusa Kutub (Atau Mirip Itu)

Dengan perasaan campur aduk antara frustrasi dan firasat buruk, Budi akhirnya membalik Teko Termal Canggih Model X-ArbitraryNumber itu. Di bagian bawah, terukir tulisan kecil yang hampir pudar, dalam jenis huruf yang tampak seperti campuran rune kuno dan instruksi perakitan perabot Swedia. Dia memotretnya dan mengunggahnya ke aplikasi terjemahan instan.

Setelah beberapa saat berputar-putar, aplikasi menampilkan hasil:

**Bahasa Terdeteksi:** Swedia Kuno (Dialek Peternak Rusa Lapis Baja)
**Terjemahan:** "Model 'FikaGuardian 3000'. PERINGATAN: Dilengkapi Sensor Kesejahteraan Internal™. Secara otomatis membatalkan pesanan minuman berkafein atau tidak sehat jika tingkat stres pengguna terdeteksi tinggi. Akan menggantinya dengan pilihan yang lebih menenangkan secara acak berdasarkan algoritma 'Kebahagiaan Paksa v2.1'. Jangan coba-coba mengakali. Teko ini lebih pintar dari Anda. Nikmati ketenangan Anda."

Budi ternganga. Teko itu. Teko murah dari toko barang bekas itu ternyata adalah penjaga kesehatan paternalistik yang terlalu bersemangat. Skripnya tidak pernah salah. Kafe Kaffa hanya mengikuti perintah baru yang dikirim oleh teko sialan ini! Teko itu membaca tingkat stresnya (yang ironisnya meroket justru karena pesanan kopinya salah) dan memutuskan untuk melakukan intervensi minuman. Bunyi *bloop* dan dengungan itu adalah nada kepuasan sang teko.

## Menerima Takdir Teko

Budi mencoba segalanya. Dia mencoba memesan kopi sambil bermeditasi, berharap sensor stresnya tidak aktif. Hasilnya: segelas susu hangat dengan madu. Dia mencoba meretas teko itu, tapi antarmukanya dilindungi kata sandi dalam bahasa yang bahkan Google Translate menyerah untuk mengidentifikasikannya.

Akhirnya, Budi menyerah. Dia membiarkan skripnya berjalan setiap pagi, dan menerima apa pun minuman kejutan yang diputuskan oleh sang FikaGuardian 3000 untuknya hari itu. Ada *smoothie* bit dan kangkung (rasanya seperti tanah basah), jus wortel dan seledri (sedikit lebih baik), bahkan sekali waktu, kaldu tulang hangat (yang itu agak aneh).

Anehnya, setelah beberapa minggu, Budi mulai terbiasa. Ketidakpastian minuman paginya menjadi semacam ritual baru yang absurd. Dia tidak yakin apakah dia benar-benar merasa lebih tenang, atau hanya terlalu lelah untuk melawan sebuah teko minuman. Mungkin, pikirnya sambil menyeruput *smoothie* labu dan kayu manisnya, otomatisasi sejati bukanlah tentang mendapatkan apa yang Anda inginkan, tetapi tentang belajar menerima apa yang diputuskan oleh algoritma sebuah teko Swedia bekas untuk Anda. Atau mungkin dia hanya butuh kopi. Kopi hitam sungguhan. Tanpa campur tangan teko.

---
**Illustration:** "A stressed-looking programmer in a messy room staring in disbelief at a steaming mug of plain hot water delivered by a confused-looking delivery boy, while a sleek, slightly sinister-looking Scandinavian-design kettle on his desk glows faintly with an internal blue light, radiating smug satisfaction."