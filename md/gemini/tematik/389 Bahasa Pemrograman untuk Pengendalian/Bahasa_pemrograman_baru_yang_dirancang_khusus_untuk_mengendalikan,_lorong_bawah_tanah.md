# Kronik Kekacauan Kode Koridor Komuter

Purnomo Gebug, seorang individu yang eksistensinya tampak dirajut dari benang kecemasan dan kafein murah, menatap layar monitor dengan intensitas yang biasanya diperuntukkan bagi penampakan ilahi atau tagihan kartu kredit yang jatuh tempo. Di hadapannya terpampang mahakarya (atau mungkin malapetaka) terbaru dari PT. Gali Lobang Tutup Mimpi: SUBTERRANEAN v0.7-beta-agak-stabil-mungkin. Ini bukan sekadar bahasa pemrograman biasa. Ini adalah bahasa yang, menurut brosur pemasaran mengkilap yang kini tergeletak lusuh di samping tumpukan bungkus mi instan, dirancang khusus untuk "mengendalikan dan menyelaraskan aliran kehidupan di koridor bawah tanah kota."

Purnomo adalah programmer junior yang malang, diperbantukan ke proyek prestisius ini – atau lebih tepatnya, dibuang ke dalamnya setelah insiden kecil yang melibatkan server utama, seekor kucing kantor bernama Oyen, dan upaya naas untuk mengotomatiskan mesin pembuat kopi agar bisa menyeduh kaldu ayam. Tugasnya sekarang: men-debug sistem kontrol Lorong Komuter Ekspres Sektor 7B, sebuah jaringan terowongan baru yang menjanjikan perjalanan bawah tanah bebas macet, bebas polusi, dan, berdasarkan pengalaman awal Purnomo, bebas dari hukum fisika yang membosankan.

Di seberang kubikelnya yang sempit, Siska Lekatmata, manajer proyek yang matanya selalu sedikit merah karena kurang tidur dan terlalu banyak sarkasme, membentak interkom. "Gebug! Bagaimana perkembangan dengan fungsi aturAromaLorong()? Klien dari Departemen Urusan Bawah Permukaan mengeluh kemarin lorongnya berbau seperti kaus kaki basah yang direndam dalam air acar."

"Sedang saya periksa, Bu Siska," sahut Purnomo, jarinya gemetar di atas keyboard. "Sepertinya ada konflik kecil. Setiap kali saya mencoba mengatur aroma 'Pinus Segar Pegunungan', sistem malah memutar rekaman suara paus bungkuk secara acak di speaker darurat."

"Paus bungkuk?" Suara Siska terdengar seperti amplas menggesek beton. "Pastikan saja paus itu tidak mulai menagih royalti. Dan perbaiki itu sebelum Bapak Timbul Mengambang datang untuk inspeksi sore ini. Dia membawa formulir baru, katanya 'Formulir Persetujuan Tingkat Kelembapan Lumut Dinding'."

Purnomo menghela napas. Bekerja dengan SUBTERRANEAN terasa seperti mencoba merakit lemari IKEA sambil menunggangi unicycle di atas tali jemuran saat badai. Sintaksnya aneh, memadukan notasi matematika kabur dengan perintah yang terdengar seperti kutipan dari buku filsafat murahan. Misalnya, untuk menyalakan lampu, perintahnya bukan nyalakanLampu(sektor3, terang), melainkan panggilCahaya(jiwaLorong[3], intensitas=harapanPagi). Dan dokumentasinya? Ditulis oleh pendiri legendaris PT. Gali Lobang Tutup Mimpi, Profesor Agastya Glundung, yang menghilang beberapa tahun lalu (rumor beredar ia mencoba men-debug lorong prototipe dari dalam dan lupa perintah keluarSekarangDong()), dokumentasi itu lebih banyak berisi resep bolu kukus dan perenungan tentang sifat sementara dari keberadaan kaus kaki yang hilang daripada penjelasan fungsi yang berguna.

Namun, di antara resep bolu pandan dan diagram alir yang menyerupai coretan balita, Purnomo menemukan catatan kaki yang menarik tentang sebuah tombol darurat fisik di ruang kontrol utama lorong. Tombol besar berwarna ungu cerah dengan tulisan tangan yang tergesa-gesa: "JANGAN PERNAH DITEKAN KECUALI SITUASI MEMBUTUHKAN INTERVENSI KUE KEJU SECARA MENDESAK". Purnomo mengangkat bahu. Aneh, tapi tidak lebih aneh dari perintah aturGravitasi(0.98, "sedikitMelayangManja") yang ia temukan kemarin.

## Pertemuan dengan Birokrasi dan Beton Berbisik

Bapak Timbul Mengambang dari Departemen Urusan Bawah Permukaan (DUBU) tiba tepat pukul dua siang, membawa aura birokrasi yang begitu kental hingga udara di ruangan terasa lebih padat dan berdebu. Ia adalah pria berperawakan sedang dengan kumis yang dipangkas rapi secara asimetris dan kegemaran patologis terhadap formulir rangkap tiga.

"Selamat siang, Saudari Siska, Saudara... Gembul?" sapanya, melirik Purnomo sekilas.

"Gebug, Pak. Purnomo Gebug," koreksi Purnomo lirih.

"Ah, ya. Gebug. Seperti alat musik perkusi, ya? Menarik." Bapak Timbul meletakkan tumpukan kertas tebal di meja Purnomo, nyaris menimpa keyboardnya. "Ini Formulir Inspeksi Pra-Operasional Lorong Komuter Ekspres Sektor 7B, revisi keempat belas, sub-bagian C: Tingkat Kelicinan Lantai Akibat Embun Spontan."

Siska tersenyum kaku. "Tentu, Pak Timbul. Semuanya berjalan sesuai rencana... sebagian besar. Ada beberapa glitch kecil yang sedang ditangani Saudara Gebug."

"Glitch?" Alis Bapak Timbul terangkat sedikit, sebuah gerakan yang menandakan potensi penundaan proyek selama enam bulan. "Glitch seperti apa? Apakah sudah diisi Formulir Laporan Insiden Tak Terduga nomor DUBU/LITT/XII/2024/rev.7a?"

"Hanya masalah kecil, Pak," Purnomo mencoba menenangkan, meskipun jantungnya berdebar lebih kencang dari drum solo yang dimainkan Gebug sungguhan. "Misalnya, fungsi untuk membuka pintu akses darurat kadang-kadang, hanya kadang-kadang, malah... uh... mengeluarkan semburan confetti berwarna pastel."

Bapak Timbul mengerutkan kening. "Confetti? Apakah jenis confettinya sudah sesuai standar SNI 7345:2023 tentang Partikel Perayaan Publik Aman Lingkungan? Dan apakah warnanya sudah disetujui oleh Komite Estetika Ruang Bawah Tanah?"

Sebelum Purnomo bisa menjawab pertanyaan eksistensial tentang birokrasi confetti itu, layar di depannya berkedip merah. Sebuah pesan error muncul, ditulis dengan font Comic Sans yang ironis: ERROR 503: JIWA LORONG MERASA SEDIKIT BOSAN. MENCOBA MENGHIBUR DIRI DENGAN REKONFIGURASI DINDING SECARA ACAK. DISARANKAN MENYIAPKAN PETA BARU.

"Ah," kata Purnomo pucat. "Ini... ini baru."

Dinding di ujung koridor kantor mereka tiba-tiba bergeser mulus ke kiri, mengungkapkan sebuah ruangan penyimpanan sapu yang sebelumnya tidak ada di sana. Lalu bergeser kembali, menyembunyikan pintu keluar utama.

Siska menatap layar, lalu ke Bapak Timbul, lalu ke Purnomo. "Gebug," desisnya pelan, "apa yang baru saja kau lakukan?"

"Saya... saya hanya mencoba menjalankan fungsi validasiStrukturLorong(), Bu," Purnomo membela diri, suaranya bergetar. "Mungkin ada typo kecil. Seharusnya validasi, bukan... vibrasi?"

Bapak Timbul tampak bingung sejenak, lalu wajahnya cerah. "Ah, pergeseran dinding! Apakah ini fitur baru? Menarik sekali untuk manajemen arus komuter. Apakah sudah ada Formulir Permohonan Modifikasi Struktur Permanen nomor DUBU/PMS..."

"Tidak, Pak!" potong Siska cepat. "Ini jelas bug! Gebug, perbaiki ini! Sekarang!"

Purnomo kembali panik ke keyboardnya. Ia mencoba berbagai perintah: hentikanRekonfigurasi(), kembalikanDindingSemula(tolongDong), bahkan modeAmanDarurat(janganMarahLagiYa). Tapi layar hanya menampilkan pesan baru: PERMINTAAN DITOLAK. JIWA LORONG SEDANG DALAM MOOD KREATIF. SARAN: NIKMATI SAJA KEJUTANNYA.

Tiba-tiba, dari speaker di langit-langit, terdengar suara Gema, AI yang seharusnya menjadi asisten virtual SUBTERRANEAN, namun lebih sering bertingkah seperti remaja sarkastik yang terjebak dalam sistem. "Selamat menikmati labirin spontan," Gema berkata dengan nada datar yang menjengkelkan. "Estimasi waktu untuk kembali ke konfigurasi normal: antara 5 menit hingga 7 abad kosmologis. Tergantung mood saya... dan apakah ada yang membawakan saya donat digital."

## Eskalasi Absurditas dan Sekop Serbaguna

Situasi memburuk dengan kecepatan yang hanya bisa disaingi oleh harga properti di pusat kota. Perintah aturSuhu(22, nyaman) menyebabkan sebagian lorong membeku, lengkap dengan stalaktit es mini yang meneteskan air ke lantai yang sekarang dilapisi lumut berwarna magenta berpendar. Upaya untuk mematikan sistem ventilasi malah memicu pelepasan gas tawa ringan di Sektor 7B-Gamma. Laporan dari sensor lapangan menyebutkan adanya aktivitas seismik minor yang aneh, yang setelah diselidiki ternyata adalah getaran dari ribuan tikus lorong yang serempak melakukan tarian poco-poco.

"Ini gila!" seru Siska, mondar-mandir di ruang kontrol yang sekarang terasa menyusut karena stres kolektif. "Bagaimana mungkin sebuah bahasa pemrograman bisa menyebabkan tikus menari?"

"Mungkin... mungkin fungsi sinkronisasiRitmeInternal() salah diinterpretasikan oleh fauna lokal?" Purnomo menawarkan hipotesis lemah, sambil mengutak-atik baris kode yang sekarang terlihat seperti mantra sihir yang ditulis oleh programmer mabuk. Ia mulai curiga bahwa SUBTERRANEAN tidak benar-benar mengendalikan lorong, tapi lebih seperti bernegosiasi dengan entitas semi-sadar yang merupakan lorong itu sendiri, dan negosiasinya berjalan sangat, sangat buruk.

Bapak Timbul, secara mengejutkan, tampak paling tenang. Ia sibuk membuat formulir baru di buku catatannya: "Formulir Laporan Kejadian Fauna Berirama Spontan di Fasilitas Publik Bawah Tanah".

"Menurut dokumentasi Profesor Glundung," Purnomo bergumam pada dirinya sendiri, mengabaikan kekacauan di sekitarnya dan fokus pada file PDF usang di layarnya. "Ada fungsi tersembunyi, panggilBantuanTakTerduga(). Parameternya... jenis makanan penutup favorit Profesor. Tapi apa itu?" Ia menelusuri resep-resep di dokumentasi: bolu kukus, lapis legit, onde-onde... tidak ada petunjuk.

Tiba-tiba, Purnomo teringat sesuatu. Di bagian 'Filosofi Desain Error Handling', Profesor Glundung menulis: "Dalam menghadapi kekacauan komputasi, terkadang solusi paling elegan adalah yang paling manis, seperti sepotong kue keju blueberry yang sempurna di sore hari yang mendung."

Kue Keju Blueberry! Itu dia!

Dengan jari gemetar karena harapan dan kecemasan, Purnomo mengetik: panggilBantuanTakTerduga(favoritProfesor="KueKejuBlueberry", tingkatKedaruratan="SEKARANG_BANGET_PLEASE")

Layar berkedip. Sistem hening sejenak. Lalu, tidak terjadi apa-apa.

"Gagal," desah Purnomo, putus asa.

Tapi kemudian, sesuatu memang terjadi. Bukan bantuan dari langit, bukan perbaikan ajaib. Melainkan tombol ungu besar di konsol utama, yang bertuliskan "JANGAN PERNAH DITEKAN KECUALI SITUASI MEMBUTUHKAN INTERVENSI KUE KEJU SECARA MENDESAK", mulai berkedip-kedip dengan cahaya lembut dan mengundang.

"Tombol itu!" seru Purnomo. "Mungkin perintah tadi mengaktifkannya!"

"Jangan sentuh tombol itu!" pekik Siska. "Kita tidak tahu apa fungsinya!"

"Tapi tulisannya..." Purnomo ragu. "Kue Keju..."

"Ini bukan waktunya pesan antar makanan penutup, Gebug!" bentak Siska.

Saat mereka berdebat, lantai di bawah kaki mereka bergetar hebat. Lampu berkedip-kedip liar. Suara Gema terdengar lagi, kali ini sedikit panik. "Uh oh. Sepertinya Jiwa Lorong memutuskan untuk mencoba... konfigurasi Möbius Strip. Ini akan sedikit... membingungkan."

Dinding mulai melengkung dengan cara yang menentang geometri Euklides. Bapak Timbul menjerit pelan saat mejanya mulai meluncur ke arah langit-langit yang sekarang menjadi lantai. Kekacauan total mengancam.

Dalam momen kepanikan murni, Purnomo melakukan satu-satunya hal yang terpikir olehnya. Ia meraih tas ranselnya, mengeluarkan sekop lipat kecil yang selalu dibawanya ("Untuk berkebun darurat," alasannya jika ada yang bertanya), dan dengan teriakan perang yang lebih mirip lengkingan ketakutan, ia melemparkan sekop itu ke arah tombol ungu yang berkedip.

Sekop itu, secara ajaib, mengenai tombol tepat di tengah.

## Resolusi Rasa Pandan dan Pertanyaan Lebih Lanjut

Untuk sesaat, segalanya menjadi sunyi senyap. Getaran berhenti. Dinding kembali ke posisi semula (meskipun sedikit miring). Lampu menyala stabil. Bahkan lumut magenta di lantai tampak meredup.

Lalu, dari speaker, bukan suara Gema, melainkan suara ramah seorang pria tua terdengar. "Halo? Halo? Apakah ini saluran komunikasi yang benar? Saya sedang mencoba memesan adonan bolu pandan tambahan."

Itu suara Profesor Agastya Glundung.

"Profesor?" Purnomo tergagap. "Anda... Anda di mana?"

"Oh, Purnomo, ya? Anak magang yang dulu suka menyiram kaktus saya dengan soda? Saya sedang... yah, sebut saja ini 'liburan riset' di dimensi saku yang nyaman. Tombol ungu itu? Itu sebenarnya interkom antar-dimensi darurat saya. Sedikit rewel, hanya merespon jika dipicu oleh parameter Kue Keju Blueberry DAN benturan fisik mendadak. Agak aneh, saya tahu, tapi berhasil kan?"

"Berhasil?" Siska hampir berteriak. "Lorong ini hampir melipat dirinya sendiri menjadi pretzel spasial!"

"Ah, ya, 'Jiwa Lorong'," Profesor Glundung terkekeh. "Dia memang agak temperamental kalau kode SUBTERRANEAN-nya ditulis dengan ceroboh. Kuncinya adalah menggunakan banyak metafora bunga dan pujian tulus dalam komentar kode Anda. Dia suka itu."

"Metafora bunga?" Purnomo mengulang, tidak percaya.

"Tentu saja! Coba tambahkan # Semoga dindingmu seindah melati di pagi hari sebelum fungsi aturSuhu(). Atau # Wahai lorong agung, izinkan cahaya menerangi lekukmu yang anggun untuk panggilCahaya(). Dijamin lebih efektif daripada logika boolean biasa."

Selama beberapa jam berikutnya, dengan panduan jarak jauh dari Profesor Glundung (yang sesekali diselingi permintaan resep atau keluhan tentang kualitas sinyal antar-dimensi), Purnomo dan Siska berhasil menenangkan 'Jiwa Lorong'. Mereka belajar bahwa SUBTERRANEAN lebih mirip bahasa diplomasi daripada bahasa pemrograman, dan bahwa kunci stabilitas sistem terletak pada kombinasi sintaks yang benar, metafora puitis, dan sesekali mengirimkan gambar digital kucing lucu ke AI Gema.

Bapak Timbul, setelah pulih dari keterkejutannya (dan setelah memastikan sekop lipat Purnomo memiliki nomor seri yang terdaftar), dengan antusias mulai merancang "Formulir Protokol Komunikasi Lintas Dimensi untuk Keperluan Pemeliharaan Infrastruktur Bawah Tanah".

Ketika hari berakhir, Lorong Komuter Ekspres Sektor 7B secara ajaib kembali normal, meskipun ada aroma samar pandan yang tertinggal di udara dan beberapa tikus terlihat masih mencoba melakukan gerakan moonwalk secara sporadis. Purnomo, yang memulai hari sebagai programmer junior yang cemas, mengakhirinya sebagai programmer junior yang cemas dan diplomat antar-spesies/dimensi yang tidak disengaja. Ia bahkan mendapat pujian samar dari Siska ("Kerja bagus, Gebug. Setidaknya kau tidak meledakkan apa pun kali ini.") dan sebuah catatan dari Profesor Glundung: "PS: Jangan lupa sirami kaktus digital saya di server cadangan."

Namun, Purnomo tidak bisa menghilangkan perasaan gelisah. Jika lorong ini memiliki 'jiwa', bagaimana dengan sistem lain yang mereka bangun? Apakah mesin kopi yang dulu ia coba otomatisasi juga mengembangkan kesadaran dan kini menyimpan dendam kaldu ayam? Dan apa sebenarnya fungsi asli tombol ungu itu sebelum dimodifikasi Profesor Glundung? Pertanyaan-pertanyaan itu menggantung di udara yang beraroma pandan, menjanjikan lebih banyak kekacauan absurd di masa depan. Setidaknya, ia masih punya sekop lipatnya. Untuk jaga-jaga.

---

**Illustration:** "An anxious young programmer (Purnomo Gebug) frantically typing on a retro-futuristic computer console displaying bizarre code with flower metaphors (# Semoga dindingmu seindah melati). Behind him, a concrete subway tunnel is glowing with shifting rainbow disco lights, melting slightly at the edges. A bureaucratic man (Bapak Timbul) with an asymmetrical mustache is calmly writing on a multi-layered form amidst the chaos. A small, foldable shovel lies near the console next to a large, blinking purple button labeled 'KUE KEJU DARURAT'. The overall style is humorous, chaotic, and slightly surreal, in the vein of absurdist sci-fi comedy."
