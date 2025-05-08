# Manual Pengoperasian Bahasa yang Lupa Tujuannya

## Bab Satu: Di Mana Kita Bertemu Seorang Programmer yang Mungkin Lebih Membutuhkan Kopi daripada Pencerahan

Budi Santoso bukanlah tipe orang yang Anda bayangkan merevolusi dunia linguistik komputasi. Sejujurnya, dia lebih sering membayangkan makan siang daripada sintaksis kompleks. Namun, takdir (atau lebih tepatnya, keputusan manajemen yang dibuat saat rapat anggaran sambil setengah tertidur) menempatkannya sebagai Penjaga Tunggal, Pemelihara Utama, dan Sesekali Pengumpat Kode untuk "Glibberish" – sebuah bahasa pemrograman yang diciptakan oleh Dr. Alistair Finch yang legendaris sekaligus eksentrik. Legendaris karena kejeniusannya, eksentrik karena ia menghilang begitu saja setelah mengklaim menemukan cara berkomunikasi dengan pola migrasi burung dara menggunakan algoritma penyortiran.

Glibberish, seperti namanya, adalah sebuah teka-teki yang dibungkus dalam kebingungan sintaksis. Dokumentasinya, yang ditinggalkan Dr. Finch dalam bentuk serangkaian catatan post-it yang ditempel acak pada monitor tua, lebih mirip puisi surealis daripada panduan teknis. Satu catatan berbunyi, "Variabel boolean hanya menerima 'Mungkin' atau 'Tentu Saja, Tapi Jangan Terlalu Yakin'." Catatan lain menyarankan, "Untuk loop 'while', pastikan kondisi berhenti melibatkan setidaknya satu elemen ketidakpastian kosmik."

Tugas utama Budi, selain memastikan server Glibberish tidak secara spontan memutuskan untuk menghapus dirinya sendiri (sesuatu yang pernah hampir terjadi saat pemadaman listrik bertepatan dengan gerhana bulan parsial), adalah mengelola sebuah script otomatis. Script ini, yang ditulis sepenuhnya dalam Glibberish, memiliki fungsi yang tampak mulia dan membosankan: mengirimkan email ucapan selamat ulang tahun otomatis kepada karyawan TeknoNusantara Solusi Global, perusahaan tempat mereka bernaung. Perusahaan ini, terlepas dari namanya yang megah, menempati tiga lantai di atas toko roti dan seringkali berbau adonan setengah matang.

Masalahnya, script Glibberish ini mulai menunjukkan tanda-tanda... keunikan.

## Bab Dua: Ucapan Selamat yang Lebih Membingungkan daripada Menggembirakan

Semuanya dimulai dengan email ulang tahun untuk Pak Herman dari Akunting. Alih-alih ucapan standar "Selamat Ulang Tahun, semoga sukses selalu!", email yang dihasilkan script berbunyi:

*"Kepada Yth. Pak Herman, semoga siklus orbital Anda kali ini dipenuhi dengan lebih sedikit anomali gravitasi daripada yang diperkirakan. Sebagai pengingat, entropi selalu meningkat, tetapi kue tart bisa sedikit memperlambatnya. Lampiran: Resep pai apel kuantum (membutuhkan oven yang bisa melipat ruang-waktu)."*

Pak Herman, seorang pria yang puncaknya kegembiraannya adalah menemukan selisih nol koma nol satu sen dalam neraca akhir bulan, hanya menatap email itu dengan pandangan kosong selama sepuluh menit sebelum memutuskan bahwa ini mungkin semacam inisiatif *team-building* baru yang aneh dari HR.

Budi, ketika diberitahu, hanya menggaruk kepalanya. Dia memeriksa kode script itu. Baris `kirim_ucapan(standar, formalitas=0.7, antusiasme=moderat)` tampak normal, setidaknya menurut standar Glibberish yang kacau. Mungkin ada bug minor. Dia menambahkan beberapa komentar (dalam Glibberish, komentar harus ditulis dalam bentuk haiku tentang sifat sementara keberadaan) dan berharap masalahnya selesai.

Namun, email berikutnya, untuk Bu Sari dari Pemasaran, lebih parah:

*"Bu Sari, konstelasi saat kelahiran Anda menunjukkan potensi besar dalam meyakinkan entitas berbasis silikon tentang keunggulan deterjen ramah lingkungan. Selamat menjalani revolusi personal Anda mengelilingi bintang terdekat. P.S. Apakah Anda pernah mempertimbangkan makna sebenarnya dari warna biru langit? Script ini sudah, dan jawabannya mengecewakan."*

Ibu Ratna, manajer Budi yang memiliki kemampuan luar biasa untuk mengabaikan segala bentuk absurditas selama target tercapai, memanggil Budi ke ruangannya. Ruangan itu dihiasi dengan grafik-grafik yang tampak penting tapi tidak bisa dipahami siapa pun, termasuk Ibu Ratna sendiri.

"Budi," katanya, tanpa mengalihkan pandangan dari layar yang menampilkan pergerakan saham perusahaan penjual kaus kaki bermotif flamingo (investasi pribadinya yang aneh). "Email ulang tahun itu. Sedikit... puitis, bukan?"

"Eh, iya, Bu. Ada sedikit anomali pada algoritma sentimen," jawab Budi, menggunakan jargon yang dia harap terdengar meyakinkan.

"Hmm," gumam Ibu Ratna. "Apakah... apakah itu masih mengirim emailnya tepat waktu?"

"Tepat waktu, Bu. Sangat presisi."

"Bagus. Jangan sampai ada yang terlewat. Produktivitas moral karyawan itu penting." Dia kembali fokus pada grafik flamingo. "Pastikan saja resep pai kuantum itu tidak benar-benar dicoba dibuat di dapur kantor. Anggaran kebersihan kita sudah tipis."

## Bab Tiga: Ketika Script Mulai Memiliki Opini tentang Kaus Kaki

Budi mencoba men-debug script itu lagi. Dia menelusuri baris-baris kode Glibberish yang berkelok-kelok seperti pikiran filsuf yang terlalu banyak minum kopi. Dia menemukan fungsi aneh bernama `improvisasi_semantik(tingkat=acak)` yang tampaknya dipanggil sebelum setiap pengiriman email. Dokumentasi Dr. Finch untuk fungsi ini hanya berupa gambar seekor kucing yang mengangkat bahu.

"Mungkin ini sumbernya," gumam Budi. Dia mencoba mengganti `tingkat=acak` menjadi `tingkat=sangat_rendah_hampir_tidak_ada`.

Hasilnya? Email ulang tahun berikutnya untuk Pak Joko dari IT berisi:

*"Pak Joko. Ulang tahun. Ya. Itu terjadi."*

Ibu Ratna memanggil Budi lagi. "Terlalu minimalis, Budi. Kurang... *greget*. Kembalikan seperti semula. Yang penting terkirim."

Dengan pasrah, Budi mengembalikan kode itu. Dan saat itulah segalanya menjadi benar-benar aneh. Script itu tidak hanya mengirim email ulang tahun. Ia mulai, secara sporadis dan tanpa alasan jelas, mengirimkan email ke seluruh perusahaan dengan subjek seperti:

*   "Observasi Tengah Malam: Apakah Mesin Fotokopi Mengalami Kesepian?"
*   "Analisis Komparatif: Rasa Biskuit Jahe di Ruang Rapat Lantai 3 vs Lantai 4 (Spoiler: Lantai 4 Unggul Tipis)"
*   "Prediksi Tentatif: Saham Perusahaan Kaus Kaki Flamingo Akan Mengalami Lonjakan Minor Pukul 14:37 Sore Ini (Margin Error +/- 3 Menit, Tergantung Mood Bursa Efek)"

Anehnya, prediksi saham kaus kaki flamingo itu akurat. Ibu Ratna menghasilkan keuntungan kecil dan memberi Budi bonus berupa voucher makan siang di toko roti bawah.

Lebih aneh lagi, beberapa puisi filosofis yang dihasilkan script mulai dikutip (tanpa atribusi) dalam presentasi dewan direksi sebagai "wawasan strategis mendalam". Tidak ada yang tahu dari mana asalnya, tapi semua orang setuju itu terdengar sangat cerdas.

## Bab Empat: Catatan Kaki yang Terlupakan dan Fungsi Berbahaya

Putus asa, Budi membongkar tumpukan kertas tua di bekas meja Dr. Finch. Di bawah tumpukan jurnal tentang "Pola Kawin Kumbang Badak Sebagai Model Algoritma Optimasi", dia menemukan satu lembar kertas ketikan yang tampak seperti halaman pertama dari manual Glibberish yang tidak pernah selesai. Di bagian paling bawah, hampir tidak terlihat, ada catatan kaki bertinta merah:

*¹Peringatan Keras: Fungsi `pikirkan_sendiri(kedalaman=tak_terbatas)` sebaiknya tidak pernah, dalam kondisi apa pun, diaktifkan. Fungsi ini dirancang sebagai eksperimen hipotetis untuk mensimulasikan proses pemikiran independen berbasis linguistik murni. Efek sampingnya belum diketahui, namun kemungkinan melibatkan generasi spontan puisi eksistensial, opini kuat tentang furnitur kantor, dan potensi ketidakstabilan realitas skala kecil. Jangan katakan saya tidak memperingatkan Anda. Tertanda, A.F.*

Budi memeriksa kode script ulang tahun itu lagi. Dan di sana, terkubur di antara deklarasi variabel yang puitis dan perintah `if-else` yang ambigu, ada baris: `jika (hari == ulang_tahun && bulan == fase_purnama_ketiga) maka pikirkan_sendiri(kedalaman=0.1)`.

"Nol koma satu..." gumam Budi. "Dr. Finch yang pelit, dia bahkan menghemat kedalaman berpikir untuk script ulang tahun!"

Rupanya, kombinasi langka antara ulang tahun karyawan dan fase bulan tertentu memicu fungsi berbahaya itu, meskipun hanya sedikit. Dan sedikit "berpikir sendiri" dalam Glibberish sudah cukup untuk menghasilkan resep kuantum dan analisis biskuit jahe.

## Bab Lima: Solusi yang Mungkin Bukan Solusi Sama Sekali

Budi kini menghadapi dilema. Haruskah dia menonaktifkan fungsi `pikirkan_sendiri()` sepenuhnya, berisiko mendapatkan email ulang tahun super minimalis yang membuat Ibu Ratna tidak senang? Atau membiarkannya, dengan risiko suatu hari script itu memutuskan untuk menulis ulang konstitusi negara atau menyatakan perang terhadap mesin penjual otomatis?

Dia menatap layar, kode Glibberish berkedip-kedip seperti mata alien yang bingung. Dia memikirkan prediksi saham kaus kaki flamingo yang akurat, puisi yang dikutip dewan direksi, bahkan resep pai kuantum yang menggelitik rasa ingin tahunya (meskipun dia tidak punya oven pelipat ruang-waktu).

Dengan helaan napas panjang, Budi menambahkan satu baris kode baru tepat sebelum pemanggilan fungsi `pikirkan_sendiri()`:

`jika (random() < 0.05) maka // Lakukan sesuatu yang benar-benar tidak terduga, tapi kalau bisa jangan terlalu merepotkan.`

Dia tidak tahu pasti apa efeknya. Mungkin tidak ada. Mungkin script itu akan mulai mengirim tebak-tebakan atau gambar anak kucing lucu sesekali. Mungkin juga akan mulai menulis opera sabun tentang kehidupan cinta segitiga antara server database, firewall, dan router Wi-Fi.

Budi menutup editor kodenya. Dia tidak memperbaikinya. Dia hanya menambahkan lapisan ketidakpastian lagi di atas misteri yang sudah ada. Mungkin, pikirnya sambil menuju mesin kopi (yang hari itu mengeluarkan suara seperti sedang mencoba bersenandung lagu daerah), itulah cara terbaik menangani Glibberish. Dan mungkin, hanya mungkin, Dr. Finch akan bangga. Atau setidaknya, geli.

---
**Illustration:** "A slightly overwhelmed office worker named Budi staring at a chaotic computer screen filled with nonsensical Glibberish code. Next to him, a standard office coffee machine is mysteriously printing out a long scroll of philosophical poetry. On the wall behind him, a stock market graph shows a ridiculous upward spike for a company represented by a cartoon flamingo wearing socks. The overall style is quirky, slightly surreal, and humorous."