# Dunia Dua Setengah Dimensi Milik Kevin

## Ketika Kompilasi Menjadi Terlalu Personal

Kevin Muljono adalah seorang pria yang menganggap optimasi *shader* sebagai bentuk seni tingkat tinggi dan *debugging* kode grafis sebagai panggilan jiwa yang sedikit masokis. Pekerjaannya di studio game indie "Piksel Nyaris Sempurna" adalah memastikan karakter-karakter *visual novel* terbaru mereka, "Asmara di Perpustakaan Sepi Jilid 7: Balada Buku Terkutuk," tidak terlihat seperti tumpukan balok Lego yang baru saja mengalami kecelakaan lalu lintas. Suatu Selasa sore yang lembap, saat Kevin sedang berjuang meyakinkan sebuah *routine* untuk merender lipatan rok karakter utama, Synthea Kawaii-Desu (nama yang dipilih oleh departemen pemasaran, tentu saja), dengan benar, sesuatu yang sangat, *sangat* aneh terjadi.

Bukan sekadar *crash-to-desktop* yang biasa. Bukan juga layar biru kematian yang familiar. Kali ini, monitornya berkedip liar dengan warna magenta dan hijau limau, mengeluarkan suara seperti modem *dial-up* yang sedang tersedak roti panggang, dan kemudian... sunyi. Kevin mendapati dirinya tidak lagi duduk di kursinya yang ergonomis (dan sedikit reyot). Ia berdiri di tengah-tengah koridor sekolah bergaya anime yang familier. Terlalu familier. Dindingnya memiliki tekstur beresolusi rendah yang menyakitkan mata, dan pencahayaannya datar secara mencurigakan, seolah-olah seseorang lupa menambahkan *ambient occlusion*.

"Oh, bagus," gumam Kevin, melihat tangannya sendiri yang kini tampak seperti versi *low-poly* dari sarung tangan oven. "Ini pasti gara-gara fungsi `calculate_realistic_finger_bend()` yang kemarin."

## Navigasi Naratif yang Meragukan

Di ujung koridor, sesosok figur mendekat. Itu Synthea Kawaii-Desu, atau setidaknya, representasi *in-game* dirinya. Matanya yang besar dan berkilauan tampak tidak fokus, dan saat ia berjalan, kakinya sesekali menembus lantai virtual dengan cara yang akan membuat fisikawan mana pun menangis.

Sebuah kotak dialog transparan muncul di depan Kevin, lengkap dengan tiga pilihan:
1.  "Hei, Synthea! Cuaca hari ini cerah ya, sempurna untuk... uh... membaca?"
2.  *\[Bersikap Keren]* "Namaku Kevin. Aku tersesat. Bisa tunjukkan jalan ke... *compiler*?"
3.  *\[Panik]* "AAAA! PIKSEL! KENAPA SEMUANYA TERKOTAK-KOTAK?!"

Kevin menghela napas. Pilihan dialog ini ditulis oleh penulis magang yang jelas-jelas menganggap subtilitas adalah nama sebuah *band indie* era 90-an. Ia mencoba memilih opsi kedua dengan mengulurkan tangannya yang kikuk ke arah teks tersebut. Tidak terjadi apa-apa. Ia mencoba lagi. Masih nihil. Akhirnya, karena frustrasi, ia meninju udara ke arah pilihan ketiga.

Tiba-tiba, mulut Kevin versi *low-poly* terbuka dan mengeluarkan suara "AAAA!" yang terkompresi dengan buruk. Synthea, bukannya terkejut, malah menampilkan *sprite* tersipu-sipu standar. "Oh, Kevin-san," katanya dengan suara monoton yang direkam dalam lemari, "Kamu sangat lucu kalau sedang panik karena resolusi rendah!"

Sebuah ikon berbentuk disket penyimpanan berputar malas di pojok kanan atas pandangannya. *Progress saved.* Luar biasa.

Kevin menyadari bahwa ia terjebak. Terjebak dalam *visual novel* yang ia bantu ciptakan. Dan tampaknya, sistem interaksinya bekerja berdasarkan interpretasi paling harfiah dan paling tidak membantu atas niat penggunanya.

## Algoritma Asmara yang Rusak

Hari-hari berikutnya (atau mungkin hanya siklus render berikutnya, sulit untuk memastikannya) dihabiskan Kevin untuk mencoba memahami logika internal dunia digital yang kini menjadi penjaranya. Ia menemukan bahwa hukum fisika di sini lebih merupakan saran daripada aturan ketat. Ia bisa berjalan menembus beberapa dinding (terutama yang teksturnya belum selesai di-*load*), tetapi tidak bisa membuka pintu perpustakaan karena *script* peristiwanya hanya akan terpicu jika pemain memiliki "Poin Keberanian" di atas 50, sesuatu yang tidak dimiliki Kevin.

Ia juga terus-menerus bertemu Synthea, yang tampaknya terprogram untuk muncul di lokasi-lokasi strategis dengan ekspresi wajah yang berganti-ganti secara acak antara "malu-malu kucing," "sedih tanpa alasan jelas," dan sesekali, akibat *glitch* rendering yang parah, "horor kosmik tak terlukiskan dengan seribu mata melotot."

Kotak dialog terus bermunculan, menawarkan pilihan-pilihan yang semakin absurd. Suatu kali, saat mencoba bertanya di mana *debug console* berada, pilihannya adalah:
1.  "Synthea-chan, apakah hatimu memiliki *firewall* yang bisa aku tembus dengan... cintaku?"
2.  "Bisakah kamu mengarahkan aku ke lokasi *runtime error* terdekat?"
3.  "Aku suka roti."

Kevin, yang mulai curiga sistem ini sengaja mempermainkannya, secara mental memilih opsi kedua. Tentu saja, karakter Kevin malah berkata dengan nada riang, "Aku suka roti." Synthea bertepuk tangan pelan. "Aku juga, Kevin-san! Roti itu seperti algoritma kehidupan. Mengembang dan penuh kejutan!"

"Ini bukan kejutan," gerutu Kevin dalam hati. "Ini adalah dokumentasi kode yang buruk."

## Menemukan Bug Eksistensial

Setelah gagal merayu *sprite* penjaga kantin untuk memberinya akses ke "ruang server" (yang ternyata hanya *skybox* yang dicat menyerupai tumpukan kardus), Kevin mulai putus asa. Bagaimana cara keluar dari simulasi romansa sekolah menengah yang ditulis dengan buruk ini?

Kemudian ia teringat sesuatu. Selasa sore itu, sebelum insiden modem tersedak, ia sedang mencoba memperbaiki *bug* aneh di mana bayangan karakter terkadang tertinggal beberapa detik di belakang gerakan mereka, menciptakan efek hantu yang tidak disengaja. Dalam keputusasaannya, ia telah mencoba solusi paling konyol: mengomentari seluruh blok kode yang berhubungan dengan fungsi `exit_game()`, hanya untuk melihat apakah itu memengaruhi *rendering* bayangan (logikanya cacat, ia tahu itu bahkan saat melakukannya). Ia lupa mengembalikannya sebelum melakukan *compile* terakhir.

"Jangan-jangan..."

Sebuah ide gila, namun sangat cocok dengan logika absurd tempat ini, terbentuk di benaknya. Jika ia terjebak karena tidak ada fungsi keluar yang aktif, mungkin ia harus... memicunya dari dalam? Tapi bagaimana?

Ia ingat pernah menambahkan *easter egg* kecil untuk para *tester*: jika pemain berhasil memberikan jawaban yang salah secara spektakuler untuk semua pertanyaan kuis sejarah di kelas Pak Guru Botak (aset karakter yang dibeli murah), sebuah *debug menu* tersembunyi akan muncul sebentar. Itu adalah ide bodoh saat itu, tapi sekarang...

## Resolusi Rendah Menuju Kebebasan

Kevin menghabiskan siklus render berikutnya dengan sengaja mengacaukan setiap interaksi. Ia memilih opsi dialog paling aneh, berjalan menabrak dinding berulang kali, dan mencoba memberikan bunga layu (aset yang belum selesai) kepada Synthea sambil membicarakan teori relativitas umum.

Akhirnya, saat pelajaran sejarah virtual dimulai, ia menjawab setiap pertanyaan dengan jawaban yang paling tidak masuk akal. Ibukota Perancis? "Segitiga Bermuda." Penemu bola lampu? "Seekor platipus yang sangat cerdas." Penyebab Perang Dunia Pertama? "Kurangnya pilihan *font* yang baik dalam dokumen diplomatik."

Pak Guru Botak, yang *AI*-nya jelas tidak dirancang untuk menangani tingkat kebodohan ini, mulai mengeluarkan asap digital dari telinganya. Lalu, layar berkedip. Sebuah *command prompt* bergaya DOS muncul mengambang di udara, berkedip malas:

`C:\ASMARA_PERPUS7\DEBUG>`

Tangan Kevin (yang masih seperti sarung tangan oven) gemetar saat ia mengetik di keyboard virtual yang kikuk:

`// un-comment section 8.1._exit_routine.cpp`

Ia menekan Enter virtual.

Dunia di sekelilingnya mulai bergetar hebat. Tekstur meregang dan robek. *Sprite* Synthea berputar tak terkendali sebelum hancur menjadi hujan piksel berwarna pelangi. Suara modem tersedak kembali terdengar, kali ini sepuluh kali lebih keras. Lalu, kegelapan.

Kevin terbatuk, menghirup udara nyata yang beraroma AC kantor dan sedikit keputusasaan. Ia kembali duduk di kursinya. Monitornya menampilkan pesan kesalahan fatal yang panjangnya hampir seperti novel. Di lantai, di sebelah kakinya, tergeletak bungkus keripik kentang kosong.

Ia selamat. Entah bagaimana. Ia mengulurkan tangan ke keyboard, siap untuk menghapus seluruh direktori "Asmara di Perpustakaan Sepi Jilid 7". Tapi pertama-tama, ia perlu secangkir kopi. Kopi yang sangat, sangat nyata. Dan mungkin memeriksa apakah fungsi `make_real_coffee()` di otaknya masih berfungsi.

---
**Illustration:** "A low-polygon man with oven-mitt hands frantically typing on a floating, green-text DOS prompt inside a glitching anime school hallway. A poorly rendered anime girl sprite nearby is dissolving into a chaotic rainbow pixel storm. The overall style is humorously janky computer graphics from the late 90s."