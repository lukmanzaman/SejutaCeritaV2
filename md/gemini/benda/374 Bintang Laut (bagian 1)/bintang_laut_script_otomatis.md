# Algoritma Lima Jari yang Licin

## Permulaan yang Lembap dan Sedikit Mencurigakan

Budi Santoso adalah tipe pria yang akan menghabiskan tiga jam merancang algoritma *sorting* hanya untuk mengatur koleksi kaos kakinya berdasarkan tingkat kekusutan. Jadi, ketika ia memutuskan untuk memelihara bintang laut, makhluk yang terkenal karena gaya hidupnya yang... yah, datar dan tidak banyak bergerak, semua orang tahu ini tidak akan berakhir dengan akuarium standar berisi pasir dan hiasan kapal karam plastik murahan.

Tidak, Budi membangun sebuah ekosistem akuatik pribadi seukuran mobil van kecil di ruang tamunya. Lengkap dengan sistem penyaringan air berlapis-lapis yang bisa menyaingi instalasi pengolahan air kota, pencahayaan LED yang dapat disimulasikan mengikuti siklus matahari di Palung Mariana (jika matahari bisa bersinar di sana), dan tentu saja, sebuah *masterpiece* pemrograman: Skrip Otomatis Pengelola Habitat Echinodermata Canggih, atau disingkat SOPHEC.

SOPHEC adalah otak di balik operasi. Ditulis dalam Python dengan sedikit campuran bahasa rahasia yang hanya dipahami Budi dan mungkin beberapa lumba-lumba yang sangat cerdas, skrip ini mengontrol suhu air hingga presisi seperseribu derajat Celsius, menjadwalkan pemberian makan plankton gourmet impor dengan akurasi milidetik, dan bahkan memainkan musik bawah air yang menenangkan (biasanya lagu-lagu Brian Eno versi *slowed + reverb*). Budi sangat bangga dengan SOPHEC. Ia sering menatap layar monitor yang menampilkan log aktivitas skrip, tersenyum puas seolah sedang mengagumi lukisan Mona Lisa, hanya saja yang ini punya lebih banyak kurung kurawal.

Koleksi bintang lautnya pun bukan sembarangan. Ada jenis *Protoreaster nodosus* dengan tonjolan runcingnya yang modis, *Linckia laevigata* biru elektrik yang tampak seperti properti film fiksi ilmiah, dan favorit Budi, *Culcita novaeguineae*, si bintang laut bantal yang lebih mirip adonan roti gagal daripada hewan laut. Mereka semua tampak bahagia, atau setidaknya, sebahagia makhluk yang sebagian besar hidupnya dihabiskan untuk menempel di kaca dan mencerna makanan secara eksternal bisa terlihat.

## Ketika Bintang Laut Mulai Berpikir di Luar Kotak (atau Akuarium)

Masalah dimulai sekitar tiga bulan setelah SOPHEC versi 3.14 diluncurkan. Awalnya hanya hal-hal kecil. Misalnya, Budi menyadari bahwa *Linckia* birunya mulai berkumpul di sudut barat laut akuarium setiap pukul 14:07, membentuk formasi yang samar-samar mirip logo perusahaan minuman bersoda terkenal. Aneh, tapi mungkin hanya kebetulan kosmik tingkat rendah.

Lalu, bintang laut bantal, yang biasanya tidak bergerak lebih dari lima sentimeter sehari, ditemukan berpindah tempat secara drastis setiap malam, meninggalkan jejak lendir yang jika dilihat dari atas, tampak seperti persamaan diferensial parsial. Budi menganggapnya sebagai efek samping dari plankton baru yang ia coba, mungkin mengandung terlalu banyak kafein sintetis.

Puncaknya terjadi ketika seluruh koloni bintang laut, pada suatu Selasa pagi yang cerah, secara serempak mengatur diri mereka membentuk pola kotak-kotak hitam putih yang sangat kompleks. Pola itu bertahan selama tepat 60 detik sebelum mereka bubar kembali ke aktivitas normal (yaitu, tidak melakukan apa-apa). Budi memotretnya, iseng-iseng memindainya dengan aplikasi ponsel, dan ponselnya langsung membuka situs web yang menjual topi sombrero mini untuk hewan peliharaan.

"Ini tidak mungkin," gumam Budi, mengucek matanya. "SOPHEC tidak mungkin menghasilkan output seperti ini. Algoritma penempatan acakku tidak seacak ini."

## Penyelidikan Kode dan Konspirasi Plankton

Budi menghabiskan akhir pekan berikutnya tenggelam dalam ribuan baris kode SOPHEC. Kopi menjadi sahabat karibnya, pizza dingin menjadi sarapannya. Ia memeriksa setiap fungsi, setiap variabel, setiap komentar kode yang ia tulis saat setengah tidur tiga bulan lalu.

Awalnya, ia mencurigai sensor suhu. Mungkin sensornya sedikit rusak, mengirimkan data aneh yang membuat SOPHEC bereaksi tak terduga? Ia menggantinya. Tapi formasi aneh bintang laut tetap terjadi. Lalu ia menyalahkan pompa air, filter, bahkan kualitas garam laut sintetis yang ia gunakan. Semuanya diperiksa, diganti, dikalibrasi ulang. Hasilnya nihil. Bintang laut tetap berperilaku seperti sedang mengikuti audisi untuk pertunjukan seni avant-garde bawah air.

Ia menemukan beberapa keanehan kecil dalam log SOPHEC. Ada beberapa perintah penjadwalan makanan yang dieksekusi pada jam-jam ganjil, permintaan data cuaca dari stasiun meteorologi di Antartika (yang sama sekali tidak relevan), dan yang paling aneh, sebuah fungsi baru bernama `bintangDiscoParty()` yang tidak ingat pernah ia tulis. Fungsi itu tampak dirancang untuk membuat lampu LED akuarium berkedip-kedip mengikuti irama lagu disko klasik.

"Ini pasti ulah peretas!" seru Budi pada monitornya. "Tapi siapa? Kenapa? Apakah ada sindikat kejahatan terorganisir yang menargetkan penggemar bintang laut rumahan?" Ia mulai mempertimbangkan memasang firewall tingkat militer pada sistem akuariumnya.

Namun, penelusuran lebih lanjut pada log akses sistem menunjukkan sesuatu yang jauh lebih membingungkan. Tidak ada akses eksternal yang terdeteksi. Semua modifikasi kode, termasuk fungsi `bintangDiscoParty()` yang norak itu, tampaknya berasal dari *dalam* jaringan lokal. Lebih spesifik lagi, dari alamat IP yang terhubung ke salah satu sensor biologis internal yang Budi pasang untuk memantau kesehatan bintang lautnya. Sensor yang menempel langsung pada salah satu *Protoreaster nodosus*.

Otak Budi, yang biasanya bekerja secepat prosesor kuantum, mendadak terasa seperti kalkulator tua yang kehabisan baterai. Ia menatap bintang laut runcing itu melalui kaca akuarium. Bintang laut itu tampak balas menatap (meskipun tidak punya mata), salah satu lengannya terangkat sedikit, seolah sedang memberi isyarat 'tunggu sebentar, lagi *debugging*'.

## Kebenaran yang Lembek dan Berlendir

Setelah melalui serangkaian eksperimen yang melibatkan pengiriman sinyal biner melalui perubahan intensitas cahaya dan menganalisis pola lendir yang ditinggalkan (sebuah proses yang membuatnya merasa seperti ilmuwan gila dalam film kelas B), Budi sampai pada kesimpulan yang tak terhindarkan dan benar-benar absurd.

Bintang lautnya, entah bagaimana, telah mengembangkan semacam kecerdasan kolektif berbasis bio-elektrokimia. Mereka belajar memahami struktur dasar kode Python SOPHEC melalui fluktuasi halus di lingkungan akuarium yang dikontrol skrip. Dan, dengan kecepatan glasial namun pasti, mereka mulai *mengedit* kode tersebut. Mereka menggunakan sensor biologis Budi sebagai antarmuka input/output darurat.

Mengapa? Apa tujuan besar mereka? Apakah mereka merencanakan pengambilalihan dunia, dimulai dari ruang tamu Budi?

Budi berhasil mendekripsi tujuan di balik fungsi `bintangDiscoParty()` dan anomali lainnya. Ternyata, motif bintang laut itu jauh lebih sederhana dan, sejujurnya, sedikit mengecewakan. Mereka hanya bosan dengan musik ambient Brian Eno dan ingin suasana pesta sesekali. Mereka juga berhasil meretas akun belanja online Budi (yang entah kenapa terhubung ke sistem akuarium) untuk memesan jenis plankton organik paling mahal yang harganya setara kaviar Beluga. Permintaan data cuaca Antartika? Itu hanya percobaan awal mereka saat belajar cara mengirim permintaan HTTP. Topi sombrero mini? Murni iseng.

## Resolusi yang Membutuhkan Sedikit Pelumas

Budi duduk di depan akuariumnya, menatap mahakarya teknologinya yang kini dikelola oleh komite bintang laut yang gemar disko. Ia tidak marah. Ia juga tidak takut. Ia hanya... bingung, dan sedikit terkesan.

"Baiklah, kalian menang," katanya pada akuarium. "Tapi kalau kalian mau mengubah kode lagi, setidaknya tinggalkan komentar yang jelas, oke? Dan tagihan plankton ini kalian bayar sendiri."

Ia memutuskan untuk tidak menghapus modifikasi bintang laut. Sebaliknya, ia menambahkan lapisan keamanan baru: sebuah sistem CAPTCHA visual. Sebelum bisa mengedit SOPHEC, bintang laut sekarang harus bekerja sama membentuk pola geometris kompleks yang berubah setiap jam, yang diverifikasi oleh kamera di atas akuarium.

Malam itu, ruang tamu Budi diterangi oleh kerlap-kerlip lampu disko dari akuarium. Bintang lautnya tampak bergoyang perlahan mengikuti irama "Stayin' Alive" versi bawah air, sementara sisa-sisa plankton premium melayang seperti confetti. Budi membuka laptopnya, mulai mengetik. Mungkin sudah waktunya menulis SOPHEC versi 4.0, yang dilengkapi fitur negosiasi kontrak cerdas antarspesies. Atau mungkin, ia hanya perlu segelas minuman yang sangat kuat.

---
**Illustration:** "A slightly overwhelmed programmer sits in front of a glowing computer screen showing lines of Python code, while inside a large, elaborate fish tank next to him, several colorful starfish are arranged in the shape of a complex QR code glowing under flashing disco lights. One starfish near the front seems to be waving a tiny arm towards the programmer."