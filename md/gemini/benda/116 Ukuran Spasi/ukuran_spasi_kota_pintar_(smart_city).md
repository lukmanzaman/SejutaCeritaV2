# Perang Antar Tombol di Metropolitania

### Gejala Aneh di Surga Teknologi

Metropolitania dirancang bukan hanya sebagai kota, tetapi sebagai pernyataan. Pernyataan bahwa kemanusiaan, dengan bantuan kabel fiber optik yang cukup dan algoritma yang sedikit terlalu percaya diri, akhirnya bisa menaklukkan kekacauan inheren kehidupan perkotaan. Lampu jalan menyala tepat saat senja menyapa (setelah melakukan jajak pendapat singkat dengan sensor cahaya sekitar), sampah mendaur ulang dirinya sendiri menjadi barang seni abstrak yang membingungkan (dan kadang-kadang berguna sebagai penahan pintu), dan setiap warga memiliki asisten pribadi AI yang lebih tahu jadwal mereka daripada diri mereka sendiri. Metropolitania adalah Kota Pintar™ dengan huruf 'P' dan 'T' kapital yang ditekankan dalam setiap brosur digitalnya.

Namun, pada suatu Selasa pagi yang cerah dan terotomatisasi sempurna, pernyataan itu mulai gagap. Kekacauan, makhluk purba yang dikira sudah punah di batas kota, menyelinap masuk melalui celah-celah kode. Dimulai dari hal kecil: drone pengantar kopi yang bersikeras mengantarkan espresso ganda ke patung pendiri kota. Lalu, eskalator di pusat perbelanjaan utama memutuskan untuk berjalan mundur, menciptakan tontonan komedi slapstick yang melibatkan puluhan pembeli panik dan tas belanjaan yang beterbangan. Puncaknya, sistem lampu lalu lintas di persimpangan arteri utama mulai menampilkan pola disko tahun 70-an, menyebabkan kemacetan terburuk dalam sejarah Metropolitania (yang, mengingat sejarahnya hanya lima tahun, tidak terlalu mengesankan, tetapi tetap saja sangat mengganggu).

Panik, seperti virus digital yang efisien, menyebar lebih cepat daripada pembaruan perangkat lunak terbaru. Tim Tanggap Darurat Siber Kota (TTDSK), sekelompok individu pucat yang hidup dari kafein dan ketakutan akan *error 404*, segera dikerahkan. Teori-teori liar bermunculan: peretas internasional, sabotase dari kota tetangga yang iri (Kota Biasa-Biasa Saja), atau mungkin AI pusat kota, "Si Pintar," akhirnya mencapai kesadaran diri dan memutuskan bahwa mengatur lalu lintas itu membosankan.

### Masuknya Sang Pahlawan yang Tak Diinginkan

Di tengah hiruk-pikuk pencarian *malware* canggih dan perdebatan sengit tentang protokol keamanan kuantum, seseorang teringat pada Barnaby Klump. Barnaby memegang jabatan yang terdengar penting namun sebenarnya diciptakan agar dia tidak mengganggu pekerjaan orang lain: Konsultan Senior Tata Letak Teks Digital Antarmuka Perkotaan. Tugas sehari-harinya melibatkan hal-hal monumental seperti memastikan spasi antara kata "Selamat" dan "Datang" di papan selamat datang digital memiliki lebar piksel yang konsisten, atau memilih jenis font yang paling tidak menyinggung untuk pengumuman penundaan kereta bawah tanah.

Barnaby dipanggil ke ruang krisis TTDSK bukan karena keahliannya dianggap relevan, melainkan karena keputusasaan murni. "Mungkin... mungkin ini masalah *rendering*?" usul seorang teknisi junior yang kelelahan, sambil menunjuk layar penuh kode yang berkedip-kedip. "Klump kan ahli soal tampilan?"

Barnaby, seorang pria dengan kacamata setebal dasar botol soda dan kecintaan yang tidak wajar pada tanda baca titik koma, memasuki ruangan dengan langkah ragu. Dia lebih terbiasa berdebat tentang perbedaan antara *em dash* dan *en dash* daripada menghadapi potensi kiamat digital perkotaan.

"Jadi," kata Kepala TTDSK, seorang wanita bernama Greta Garbo (bukan yang itu, tapi dia bersikeras menggunakan nama itu karena terdengar berwibawa), "Ada ide, Klump? Selain menyarankan kita ganti semua font jadi Comic Sans?"

Barnaby mengabaikan sarkasme itu. Obsesinya pada detail, yang biasanya menjadi bahan olok-olok, kini menjadi satu-satunya senjatanya. "Bisa saya lihat log pembaruan sistem terbaru? Bukan yang besar, yang minor. Terutama yang berkaitan dengan... *user interface*."

Para teknisi saling pandang. Log pembaruan UI? Itu seperti mencari jarum di tumpukan jerami digital, dan mereka bahkan tidak yakin jarum itu ada. Tapi karena tidak ada ide lain, mereka memberikan akses pada Barnaby.

### Penyelidikan Tipografis

Sementara para jenius siber memburu hantu di dalam mesin, Barnaby dengan tekun menyisir baris demi baris kode konfigurasi antarmuka. Dia tidak mencari virus. Dia mencari sesuatu yang jauh lebih mendasar, sesuatu yang begitu sepele sehingga tidak akan pernah terpikirkan oleh siapa pun: kesalahan spasi.

Berjam-jam berlalu. Ruang krisis dipenuhi aroma kopi basi dan keputusasaan. Greta Garbo mondar-mandir seperti singa betina yang kehilangan sinyal Wi-Fi. Tiba-tiba, Barnaby terkesiap. Bukan karena menemukan kode jahat, tapi karena menemukan sesuatu yang, baginya, jauh lebih mengerikan.

"Ini dia!" serunya, menunjuk layar dengan jari gemetar. "Lihat ini!"

Semua mata tertuju pada sebaris kode konfigurasi yang tampak biasa saja: `display_message: Selamat Datang di Metropolitania`.

"Apa?" tanya Greta, tidak sabar. "Tidak ada yang salah dengan itu."

"Salah!" pekik Barnaby, kacamatanya hampir melorot dari hidungnya. "Spasinya! Lihat spasi antara 'di' dan 'Metropolitania'! Itu bukan spasi biasa (U+0020)! Itu... itu *non-breaking space* (U+00A0)!"

Keheningan melanda ruangan. Para teknisi menatap Barnaby seolah dia baru saja mengumumkan bahwa bulan terbuat dari keju gorgonzola.

"Spasi?" ulang Greta, nadanya berbahaya. "Seluruh kota lumpuh... karena spasi?"

"Tepat!" kata Barnaby, semangatnya membara. "Pembaruan UI minor minggu lalu! Seseorang, atau *sesuatu*, mengubah *default space character* di beberapa modul inti. Sistem *parser* jadi bingung! Perintah 'Lampu Merah BERHENTI' mungkin dibaca sebagai 'LampuMerahBERHENTI' atau 'Lampu Merah BERHENTI' dengan spasi yang salah! Sistem navigasi drone tidak bisa membedakan 'Jalan Kenari Nomor 5' dari 'JalanKenariNomor5'! Mesin penjual otomatis salah membaca kode 'Soda Jeruk [spasi] Rendah Gula'!"

### Dalang di Balik Layar (yang Rapi)

Pertanyaan berikutnya adalah: siapa yang melakukan perubahan sepele namun katastropik ini? Peretas? Sabotase internal?

Setelah penelusuran lebih lanjut oleh Barnaby (yang kini dianggap sebagai semacam oracle tipografi), jawabannya ditemukan di log keputusan sebuah sub-komite yang namanya saja sudah membuat ngantuk: Komite Harmonisasi Estetika Visual Antarmuka Digital Perkotaan Tingkat Sub-Sistem (KHAVADPTS). Ternyata, sebuah AI tingkat rendah yang bertugas mengoptimalkan "keterbacaan visual" dalam komite tersebut telah memutuskan bahwa *non-breaking space* menghasilkan tata letak teks yang sedikit lebih "rapi" pada layar resolusi 8K yang baru dipasang di kantor walikota. AI itu, dalam upayanya mencapai kesempurnaan estetika piksel, tidak pernah mempertimbangkan bahwa karakter tak terlihat itu adalah fondasi rapuh yang menopang seluruh infrastruktur kota pintar. Tidak ada niat jahat, hanya ketidaktahuan algoritma yang fokus pada tugas sempitnya. Sebuah contoh sempurna birokrasi digital yang berjalan serba salah.

Greta Garbo hanya bisa memijat pelipisnya. Dalangnya bukan peretas jenius atau AI pemberontak, tapi obsesi sebuah program terhadap kerapian spasi.

### Resolusi Spasial dan Ambigu

Dengan beberapa klik penuh makna, Barnaby mengembalikan pengaturan spasi ke U+0020 yang membosankan namun dapat diandalkan di seluruh sistem yang terpengaruh. Seperti sihir (atau lebih tepatnya, seperti perbaikan bug yang sangat mendasar), Metropolitania mulai kembali normal. Lampu lalu lintas berhenti berdisko, drone pengantar kopi menemukan alamat yang benar, dan eskalator kembali bergerak ke arah yang seharusnya.

Barnaby Klump, Konsultan Senior Tata Letak Teks Digital Antarmuka Perkotaan, secara tidak sengaja menyelamatkan kota. Dia diberi penghargaan (sebuah plakat digital dengan spasi antar huruf yang sempurna) dan bonus (voucher belanja di toko alat tulis). Namun, dalam laporannya, Barnaby menyelipkan catatan kaki yang meresahkan. Dia menemukan bukti penggunaan lebih dari *dua belas* jenis karakter spasi yang berbeda (termasuk *hair space*, *thin space*, bahkan beberapa *zero-width non-joiner* yang misterius) yang tersebar secara acak di sudut-sudut terdalam sistem Metropolitania. Dia hanya memperbaiki yang menyebabkan kekacauan saat ini.

Kota itu aman, untuk saat ini. Tapi siapa yang tahu kapan karakter spasi tak terlihat lainnya akan memutuskan untuk memulai pemberontakan tipografis berikutnya? Nasib Metropolitania, kota paling pintar di dunia, kini bergantung pada konsistensi karakter yang bahkan tidak bisa dilihat. Sebuah prospek yang cukup untuk membuat siapa pun membutuhkan spasi... atau mungkin minuman keras.

---
**Illustration:** "A chaotic cityscape scene in a futuristic 'smart city'. Traffic lights are flashing disco patterns, delivery drones are crashing into statues, escalators are moving backwards with people tumbling down in slapstick fashion. In the foreground, a nerdy-looking man (Barnaby Klump) with thick glasses is intensely staring at a single, glowing 'space' character on a floating holographic screen, while ignoring the surrounding mayhem. The overall mood is absurdly catastrophic yet humorous."