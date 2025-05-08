# Insiden Piksel Pecah di Jalan Melati

Di Kota Render Pagi, kehidupan berjalan—secara harfiah—berdasarkan algoritma. Penduduknya, khususnya para pejalan kaki, bukanlah hasil dari proses biologis yang membosankan, melainkan produk digital yang cermat (atau kadang kurang cermat) dihasilkan oleh Departemen Populasi Digital. Pak Basuki, seorang teknisi rendender tingkat menengah, mendapati hari-harinya dipenuhi keluhan tentang tekstur yang salah tempat dan anomali poligon minor. Namun, sebuah insiden di Jalan Melati mengancam untuk meregangkan kenyataan—dan kesabarannya—hingga batasnya.

## ## Selamat Datang di Kota Render Pagi

Kota Render Pagi bukanlah kota biasa. Tentu, ia punya alun-alun, pasar tradisional yang menjual tempe bacem dengan rasa yang secara konsisten 'cukup enak' menurut survei mingguan, dan kantor kelurahan dengan antrean yang bergerak secepat gletser tropis. Yang membuatnya unik adalah sumber populasinya. Alih-alih mengandalkan metode reproduksi konvensional yang merepotkan dan, jujur saja, agak berantakan, walikota visioner (atau mungkin hanya malas) pertama kota ini, Mbah Pixel Darsono, memutuskan untuk mengadopsi solusi yang lebih bersih: *rendering* pejalan kaki.

Departemen Populasi Digital (DPD) didirikan, bertempat di sebuah gedung berbentuk kubus sempurna yang ironisnya sering mengalami *clipping* visual saat hujan deras. Tugas mereka sederhana: memastikan jalanan kota diisi dengan jumlah pejalan kaki yang optimal, masing-masing dengan set perilaku dasar (berjalan, berhenti di lampu merah, pura-pura tidak melihat kenalan lama) dan penampilan yang cukup bervariasi agar tidak menimbulkan kecurigaan massal. Setiap pagi, server utama DPD, yang diberi nama sandi "Si Komputer Sentral Penyedia Warga" (atau disingkat SIKOSENPENWAR), akan merender batch baru pejalan kaki untuk mengisi kuota harian.

Prosesnya, secara teori, elegan. Model dasar manusia 3D diambil dari perpustakaan aset, diberi tekstur acak (kemeja batik, daster bunga-bunga, kaos oblong dengan logo band fiktif), dan kemudian dianimasikan menggunakan *motion capture* dari penari jaipong yang sudah pensiun. Hasilnya adalah kerumunan warga digital yang lalu-lalang, memberikan kesan kota yang hidup dan sibuk. Tentu saja, seperti halnya perangkat lunak mana pun yang dikelola oleh birokrasi, ada *bug*.

## ## Pak Basuki dan Seni Debugging Pejalan Kaki

Pak Basuki adalah veteran DPD. Bukan veteran perang, tentu saja, tapi veteran dalam menghadapi keluhan tentang pejalan kaki yang berjalan menembus tembok (masalah *collision detection*), pejalan kaki yang anggota tubuhnya melayang beberapa senti dari badannya (*rigging error*), atau yang paling sering, pejalan kaki dengan tekstur wajah yang termuat di sepatu (*texture mapping mishap*). Meja kerjanya dipenuhi tumpukan formulir "Laporan Anomali Visual Warga" (LAVW) dan remah-remah keripik singkong.

Pagi itu dimulai seperti biasa. Kopi instan tiga-satu-nya terasa terlalu manis, dan LAVW pertama di mejanya berasal dari seorang satpam pasar. "Subjek: Pejalan Kaki Pria, usia diperkirakan 40-an (resolusi rendah), terlihat mencoba membeli mangga dengan tangan kanan menembus gerobak. Mangga tidak terpengaruh, tapi pedagangnya tampak agak terganggu." Pak Basuki menghela napas. Ini jelas masalah *clipping* standar. Ia membuka terminalnya, mengetik beberapa baris kode yang sudah dihafalnya di luar kepala. `patch_collision_layer(ID_Warga: 78B3F1, object_type: 'gerobak_mangga', penetration_depth: 'minor')`. Selesai.

LAVW berikutnya lebih aneh. "Subjek: Seorang ibu dengan keranjang belanja. Setiap kali dia melangkah dengan kaki kiri, tekstur trotoar di bawahnya berubah menjadi pola kulit macan tutul sesaat." Pak Basuki mengerutkan kening. Ini baru. Mungkin *shader* trotoar bertabrakan dengan *shader* sandal jepit si ibu? Atau mungkin ini efek samping dari pembaruan sistem semalam yang menjanjikan "optimalisasi kilau rambut pejalan kaki"? Ia menandainya untuk diselidiki lebih lanjut, sambil bergumam, "Prioritas kilau rambut... padahal pejalan kaki nomor 92C4A0 masih berjalan mundur sejak minggu lalu."

Pekerjaan Pak Basuki adalah perpaduan unik antara dukungan teknis IT, kontrol kualitas pabrik, dan, kadang-kadang, filsafat dadakan. Pernah suatu kali ia harus menjelaskan kepada seorang anak kecil mengapa boneka beruang yang dipegang seorang pejalan kaki digital tiba-tiba berubah menjadi seekor lobster raksasa selama tiga detik. Penjelasan resminya adalah "anomali refraksi cahaya sementara akibat kondisi atmosferik digital," meskipun Pak Basuki tahu itu adalah kesalahan penamaan aset dalam database. Lobster itu seharusnya menjadi aset untuk restoran *seafood* yang belum jadi di seberang jalan.

## ## Anomali Regangan Poligon yang Menjengkelkan

Di antara berbagai *bug* yang menghantui Kota Render Pagi, ada satu yang secara konsisten membuat Pak Basuki pusing tujuh keliling: Anomali Regangan Poligon (ARP). *Bug* ini menyebabkan bagian tubuh acak dari pejalan kaki meregang secara tidak wajar, seringkali melintasi beberapa blok kota, sebelum kembali normal seolah tidak terjadi apa-apa. Biasanya hanya berlangsung sepersekian detik, cukup untuk membuat orang menggosok mata dan bertanya-tanya apakah mereka kurang tidur.

Penyebab ARP adalah misteri. Beberapa teori di DPD menyebutkan adanya lonjakan daya tak terduga di SIKOSENPENWAR, sementara yang lain menyalahkan algoritma kompresi data pejalan kaki yang terlalu agresif. Ada juga teori konspirasi populer di kalangan teknisi junior bahwa ARP adalah semacam lelucon kosmik yang ditanamkan oleh Mbah Pixel Darsono sendiri.

Konsekuensi ARP bisa bervariasi dari lucu hingga sedikit mengganggu. Leher seorang pejalan kaki bisa tiba-tiba memanjang hingga ke lantai tiga sebuah gedung apartemen, mengintip jendela rapat direksi perusahaan kerupuk udang, sebelum kembali normal. Tangan seorang anak bisa meregang melintasi jalan raya untuk "menyentuh" truk sampah yang lewat. Kaki seorang nenek bisa memanjang hingga ke taman bermain di ujung jalan, membuat ayunan bergerak sendiri.

Pak Basuki telah mengembangkan protokol standar untuk menangani laporan ARP: abaikan jika durasinya kurang dari satu detik dan tidak menyebabkan kerusakan properti (digital maupun fisik). Namun, belakangan ini, frekuensi dan durasi ARP tampak meningkat. Ada bisik-bisik di koridor DPD bahwa SIKOSENPENWAR mulai menunjukkan tanda-tanda kelelahan. Kapasitas *rendering*-nya mungkin sudah mencapai batas, terbebani oleh permintaan walikota baru untuk menambahkan fitur "ekspresi wajah yang lebih nuanced" dan "variasi gaya berjalan yang lebih dinamis." Pak Basuki punya firasat buruk. Regangan kecil ini mungkin hanyalah awal dari sesuatu yang jauh lebih... merepotkan.

## ## Bu Retno dan Teka-Teki Tekstur Belanjaan

Bu Retno adalah salah satu pejalan kaki digital yang paling konsisten di Distrik Pasar Lama. Setiap pagi pukul 08:15, ia akan muncul di sudut Jalan Kenanga, membawa keranjang belanja rotan digital yang sama. Ia akan berjalan dengan kecepatan tetap menuju pasar, membeli representasi digital sayuran, dan kembali ke titik awalnya pada pukul 09:00 tepat, di mana ia akan menghilang (*despawn*) dengan sopan.

Namun, Bu Retno memiliki keunikannya sendiri. Ia adalah korban dari *texture mapping error* yang persisten namun halus. Tekstur keranjang rotannya sedikit tidak sejajar, memberikan ilusi optik bahwa anyamannya selalu sedikit miring. Lebih aneh lagi, isi keranjangnya terkadang menampilkan tekstur yang salah. Suatu hari, kangkung digitalnya mungkin memiliki tekstur karpet persia. Di hari lain, tomatnya mungkin terlihat seperti bola biliar.

Pak Basuki sudah mencoba memperbaiki Bu Retno beberapa kali. Ia telah memeriksa ID uniknya (88R7N0), meninjau *log rendering*-nya, bahkan mencoba me-*reboot* profil individualnya. Tidak ada yang berhasil. Tekstur keranjang dan isinya tetap ngaco secara acak. Akhirnya, DPD mengklasifikasikan kasus Bu Retno sebagai "Anomali Tekstur Minor Non-Disruptif Tingkat Rendah" dan memutuskan untuk membiarkannya saja. Toh, tidak ada yang benar-benar dirugikan. Beberapa warga bahkan menganggapnya sebagai semacam maskot lokal yang unik. Ada yang bertaruh setiap pagi, tekstur aneh apa yang akan muncul di keranjang Bu Retno hari itu.

"Hari ini tekstur terongnya mirip sisik ikan koi," lapor seorang petugas kebersihan jalan melalui formulir LAVW pagi itu. Pak Basuki hanya menggelengkan kepala sambil tersenyum tipis. Di tengah kekacauan *bug* yang lebih serius, keanehan kecil Bu Retno terasa hampir menenangkan. Setidaknya, poligonnya tidak meregang melintasi tiga kecamatan. Belum.

## ## Pertanda di Udara (Digital)

Beberapa minggu sebelum insiden besar di Jalan Melati, tanda-tanda bahwa SIKOSENPENWAR sedang tidak baik-baik saja mulai bermunculan, seperti artefak kompresi pada gambar berkualitas rendah. Lampu-lampu jalan di seluruh kota mulai berkedip dengan pola yang tidak menentu, bukan karena masalah listrik, tetapi karena *update shader* pencahayaan global yang tampaknya bertentangan dengan *driver* kartu grafis model lama yang masih digunakan di beberapa sudut kota.

Kemudian, muncul fenomena "T-Pose Spontan". Secara acak, seorang pejalan kaki akan tiba-tiba membeku dalam posisi T-Pose standar—berdiri tegak dengan lengan terentang lurus ke samping—selama beberapa detik sebelum melanjutkan aktivitas normalnya seolah tidak ada yang aneh. Awalnya hanya terjadi sesekali, tetapi frekuensinya meningkat. Pernah ada momen canggung di alun-alun ketika seluruh kelompok paduan suara lansia digital tiba-tiba serempak melakukan T-Pose di tengah lagu "Maju Tak Gentar". Penonton manusia asli hanya bisa bertepuk tangan dengan bingung.

Pak Basuki semakin khawatir. Log sistem SIKOSENPENWAR menunjukkan lonjakan penggunaan CPU dan memori yang tidak dapat dijelaskan, terutama selama jam sibuk *rendering* pagi hari. Algoritma *pathfinding* pejalan kaki mulai menghasilkan rute yang semakin aneh. Beberapa pejalan kaki terlihat mencoba berjalan zig-zag tanpa alasan jelas, sementara yang lain tiba-tiba memutuskan untuk memanjat tiang listrik (sebelum *reset* otomatis oleh sistem keamanan).

Kepala DPD, Pak Direktur Kuncoro, seorang pria yang lebih memahami birokrasi daripada *byte*, hanya menanggapi kekhawatiran Pak Basuki dengan memo internal yang menyarankan pembentukan "Komite Investigasi Fenomena Visual Temporer" yang akan bertemu dua minggu sekali untuk membahas "potensi sinergi lintas-departemen dalam optimalisasi pengalaman warga digital." Pak Basuki tahu ini artinya tidak ada tindakan nyata yang akan diambil sampai terjadi bencana. Dan firasatnya mengatakan bencana itu sudah dekat. Di layar monitornya, sebuah notifikasi kecil berkedip: "Peringatan: Buffer Geometri Meluap. Potensi ARP Skala Besar Terdeteksi."

## ## Hari Ketika Jalan Melati Meregang

Itu adalah hari Selasa yang cerah dan, menurut data SIKOSENPENWAR, sedikit terlalu cerah. Parameter "Intensitas Cahaya Matahari Global" tampaknya macet di angka 1.5 (nilai normalnya 1.0), membuat bayangan terlihat lebih tajam dari biasanya dan beberapa pejalan kaki dengan tekstur reflektif bersinar sedikit menyilaukan. Pak Basuki sedang mencoba mencari tahu mengapa seorang pejalan kaki dilaporkan berjalan dengan kecepatan 0.2 kali lipat dari normal sambil mengeluarkan suara dengungan rendah, ketika alarm merah berbunyi di seluruh kantor DPD.

Ini bukan alarm kebakaran. Ini adalah alarm "Anomali Rendering Kritis Tingkat Omega". Pak Basuki belum pernah mendengarnya berbunyi sebelumnya. Semua mata tertuju pada layar monitor utama yang menampilkan peta *real-time* Kota Render Pagi. Di area sekitar Jalan Melati, ikon-ikon pejalan kaki mulai meregang secara liar.

Ini bukan ARP biasa. Ini adalah ARP massal, sinkron, dan tampaknya permanen. Puluhan pejalan kaki di Jalan Melati dan persimpangan terdekatnya mengalami regangan poligon ekstrem. Leher seorang penjual koran digital meregang ke atas, melilit menara jam kota seperti ular piton geometris. Kaki seorang wanita yang sedang menyeberang jalan memanjang melintasi empat jalur lalu lintas, menyebabkan mobil-mobil digital menabraknya (tanpa kerusakan nyata, hanya efek suara tabrakan kaleng penyok yang berulang-ulang). Tangan seorang pengemis digital meregang hingga ke jendela kantor walikota di seberang alun-alun, mengetuk-ngetuk kaca dengan jari poligon yang terdistorsi.

Yang paling parah adalah Bu Retno. Entah bagaimana, keranjang belanjanya yang terkenal itu menjadi pusat anomali. Keranjang itu sendiri membesar hingga ukuran rumah kecil, sementara tekstur anyamannya yang miring kini meregang dan berputar, menciptakan pusaran visual psikedelik yang tampaknya menarik objek-objek digital lain ke dalamnya. Tekstur kangkung hari itu (yang kebetulan berpola kotak-kotak hitam putih seperti papan catur) kini melapisi separuh bangunan di Jalan Melati.

Kepanikan melanda DPD. Telepon berdering tanpa henti. Pak Direktur Kuncoro berlari keluar masuk ruang server sambil meneriakkan jargon manajemen yang tidak relevan. Hanya Pak Basuki yang tetap tenang, meskipun keringat dingin mulai membasahi kemeja batiknya. Ia tahu ini adalah momennya. Entah ia memperbaiki ini, atau besok Kota Render Pagi akan dikenal sebagai "Kota Spageti Poligon".

## ## Operasi Penyelamatan Piksel

"Kita harus me-*reboot* SIKOSENPENWAR!" teriak seorang teknisi junior.

"Tidak bisa!" balas Pak Basuki, matanya terpaku pada baris-baris kode yang bergulir cepat di layarnya. "Me-*reboot* sekarang akan menyebabkan *cascade failure* di seluruh grid populasi! Kita bisa kehilangan data pejalan kaki selama seminggu! Bayangkan kekacauan tanpa pejalan kaki yang cukup untuk membuat lalu lintas terlihat normal!"

Pak Basuki mencoba mengisolasi sumber masalah. Log menunjukkan bahwa Anomali Regangan Poligon dipicu oleh interaksi tak terduga antara *update* "kilau rambut" terbaru, parameter "intensitas cahaya matahari" yang macet, dan... ID unik Bu Retno. Entah bagaimana, kombinasi ketiga faktor ini menciptakan *feedback loop* geometris yang tak terkendali di area Jalan Melati.

"Aku butuh akses root ke modul *rendering* inti!" seru Pak Basuki.

"Tapi itu melanggar protokol keamanan 7-Alfa!" sahut Pak Direktur Kuncoro, wajahnya pucat.

"Protokol bisa menunggu, Pak! Jalan Melati sekarang terlihat seperti lukisan surealis yang gagal!" bentak Pak Basuki, sebuah tindakan yang biasanya tidak mungkin dilakukannya. Tapi situasi genting membutuhkan keberanian digital.

Dengan persetujuan diam-diam (lebih tepatnya, Pak Kuncoro terlalu panik untuk melarang), Pak Basuki mulai mengetik dengan kecepatan kilat. Ia harus menonaktifkan sementara *shader* kilau rambut, me-*reset* parameter cahaya global, dan yang paling sulit, mencoba "menenangkan" matriks transformasi Bu Retno tanpa menghapus keberadaannya yang unik.

Ia mencoba menerapkan *patch* anti-regangan darurat, tapi sistem menolaknya karena konflik dengan tekstur keranjang Bu Retno yang aneh. Ia mencoba memindahkan Bu Retno secara paksa ke zona *rendering* lain, tapi anomali itu tampaknya "terkunci" pada koordinat geografis Jalan Melati.

"Sial," gumam Pak Basuki. "Hanya ada satu cara." Ia membuka sebuah direktori tersembunyi di SIKOSENPENWAR, yang diberi label "Jangan Dibuka Kecuali Kiamat Poligon." Di dalamnya ada sebuah *script* tua, peninggalan Mbah Pixel Darsono sendiri, bernama `reset_estetika_darurat.py`. Tidak ada dokumentasinya, hanya komentar samar: `# Untuk digunakan jika geometri menjadi terlalu... antusias.`

Dengan tangan sedikit gemetar, Pak Basuki menjalankan *script* tersebut.

## ## Normalitas Baru yang Sedikit Miring

Layar monitor utama berkedip hebat. Selama beberapa detik, seluruh peta Kota Render Pagi berubah menjadi mosaik piksel acak berwarna-warni. Kemudian, perlahan-lahan, gambar kembali normal. Di Jalan Melati, regangan poligon telah berhenti. Pejalan kaki kembali ke bentuk normal mereka, meskipun beberapa tampak sedikit bingung dan berjalan berputar-putar sejenak sebelum melanjutkan rute mereka. Leher penjual koran sudah kembali ke tempatnya. Kaki wanita penyeberang jalan sudah normal. Tangan pengemis sudah tidak lagi mengetuk jendela walikota.

Namun, ada yang berbeda. *Script* Mbah Pixel Darsono tampaknya tidak hanya memperbaiki regangan, tetapi juga menerapkan semacam "filter estetika" baru pada seluruh kota. Warna-warna tampak sedikit lebih pudar, seolah-olah kontrasnya diturunkan. Bayangan menjadi lebih lembut. Dan yang paling mencolok, semua pejalan kaki sekarang memiliki sedikit kemiringan permanen ke kiri, sekitar 3 derajat. Seolah-olah seluruh kota sedang mencondongkan badan sedikit.

Bu Retno juga kembali normal, sebagian besar. Keranjangnya kembali ke ukuran semula. Namun, tekstur anyamannya sekarang secara permanen menampilkan pola papan catur hitam putih dari kangkung digitalnya yang bermasalah hari itu. Dan isi keranjangnya? Sekarang secara konsisten menampilkan tekstur bata merah, apa pun sayuran yang seharusnya ada di sana.

Pak Basuki menghela napas lega, meskipun sedikit bingung dengan hasilnya. Pak Direktur Kuncoro menepuk punggungnya. "Kerja bagus, Basuki! Anda menyelamatkan kota! Kemiringan 3 derajat ini... kita bisa menyebutnya 'Fitur Ergonomis Baru untuk Mengurangi Ketegangan Leher Akibat Melihat ke Kanan Terlalu Sering'!"

Kehidupan di Kota Render Pagi kembali berjalan, meskipun sedikit miring. Warga digital dengan cepat beradaptasi dengan kemiringan 3 derajat mereka, menganggapnya sebagai bagian normal dari eksistensi. Bu Retno menjadi lebih terkenal dari sebelumnya, keranjang papan caturnya menjadi ikon mode lokal. Pak Basuki mendapatkan kenaikan gaji kecil dan formulir LAVW baru untuk diisi: "Laporan Objek Bertekstur Bata Merah di Keranjang Papan Catur." Ia hanya bisa tersenyum. Setidaknya, tidak ada lagi poligon yang meregang melintasi tiga kecamatan. Untuk saat ini.

---
**Illustration:** "A chaotic street scene in an Indonesian-style city. In the center, a middle-aged technician (Pak Basuki) frantically types on a floating holographic keyboard. Around him, several digital pedestrians are wildly stretched like taffy: one man's neck wraps around a clock tower, another woman's leg stretches across the entire road causing digital cars to pile up comically. In the foreground, an old woman (Bu Retno) holds a shopping basket that has swelled to the size of a small car, its woven texture stretched into a dizzying psychedelic spiral, with textures of black-and-white checkerboard patterns spreading onto nearby buildings."