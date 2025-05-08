# Algoritma Asfalt yang Ambigu

Di jantung kota metropolitan yang sibuk, terjepit di antara kedai kopi yang menjual latte dengan busa berbentuk politisi lokal dan toko yang khusus menjual kaus kaki kiri bekas, berdirilah kantor pusat RodaGila Teknoloka. Perusahaan ini tidak terkenal karena produk revolusionernya – setidaknya belum – tetapi lebih karena ambisinya yang seringkali melewati batas kewarasan praktis. Proyek terbaru mereka, yang digagas oleh kepala divisi riset sekaligus filsuf paruh waktu, Profesor Alistair Fizzlewicket, adalah menciptakan bahasa pemrograman baru. Bukan untuk komputer kuantum atau kecerdasan buatan super, melainkan untuk sesuatu yang jauh lebih… membumi. Skuter listrik.

Profesor Fizzlewicket, seorang pria dengan rambut yang tampak seperti baru saja bertengkar dengan pengering rambut dan kalah telak, serta kecenderungan memakai dua jam tangan (satu untuk waktu lokal, satu lagi untuk "waktu imajiner"), percaya bahwa hubungan manusia dengan skuter listrik terlalu transaksional. "Kita hanya menyuruhnya maju, mundur, belok," keluhnya suatu pagi kepada satu-satunya programmer yang cukup berani (atau cukup putus asa mencari pekerjaan) untuk bergabung dalam proyek ini, Bambang "BomBom" Sugiharto. "Di mana dialognya? Di mana pemahamannya? Kita butuh bahasa yang memungkinkan kita berkomunikasi dengan jiwa mekanis roda dua itu!"

Maka lahirlah ScootleTalk.

Bambang, seorang pemuda yang lebih suka kode yang rapi dan bisa diprediksi daripada 'dialog jiwa mekanis', menatap layar editor teks dengan ekspresi campuran antara mual dan kebingungan eksistensial ringan (walaupun dia tidak akan pernah menggunakan kata itu). ScootleTalk bukanlah bahasa pemrograman biasa. Sintaksnya aneh, penuh dengan perintah yang terasa lebih seperti saran daripada instruksi.

Contohnya:  
kalau_suasana_hati(cerah) { gerak_dengan_semangat(tinggi); }  
ketika_mendekati(persimpangan_rumit) { pertimbangkan_opsi_belok(hati_hati); }  
jika_baterai < 10% { ungkapkan_rasa_khawatir(subtil); }

"Profesor," kata Bambang hati-hati pada suatu Selasa pagi yang mendung, menunjuk baris kode yang baru saja ditulisnya sesuai arahan Fizzlewicket. "Fungsi ungkapkan_rasa_khawatir(subtil) ini... bagaimana cara kerjanya? Apakah skuternya akan bergetar sedikit? Atau... mengeluarkan bunyi 'duh'?"

Fizzlewicket menyesuaikan letak kacamata berlapis gandanya. "Ah, Bambang! Itu keindahannya! Kita tidak mendikte bagaimana ia khawatir. Kita hanya menyarankan agar ia merasa khawatir. Implementasinya terserah interpretasi unik setiap unit skuter. Mungkin ia akan sedikit melambat, mungkin lampu depannya akan berkedip dengan pola yang agak melankolis. Ini tentang ekspresi, bukan preskripsi!"

Bambang menghela napas panjang. Ini akan menjadi hari yang sangat panjang. Atau mungkin, minggu yang sangat panjang. Atau karir yang sangat panjang dan membingungkan.

## Kelahiran ScootleTalk dan Kegelisahan Pertama

Implementasi awal ScootleTalk pada prototipe skuter, model 'Si Gesit Gemetar Mk. III', menghasilkan hasil yang… menarik. Tugas pertama Bambang adalah membuat skuter bergerak lurus sejauh sepuluh meter di lantai laboratorium RodaGila yang lantainya dilapisi karpet bermotif geometris yang membingungkan. Kode yang dia tulis cukup sederhana dalam logika ScootleTalk:

deklarasi tujuan_utama = maju_lurus(10_meter);  
mulai_perjalanan_dengan(niat_baik);  
capai(tujuan_utama);  
akhiri_dengan(kepuasan_tenang);

Si Gesit Gemetar merespons. Ia menyalakan lampu depannya dengan kedipan lembut (mungkin itu 'niat baik'?), lalu mulai bergerak maju. Namun, tidak lurus sempurna. Skuter itu sedikit bergoyang ke kiri dan ke kanan, seolah-olah sedang menimbang-nimbang makna eksistensi atau memikirkan apakah ia meninggalkan setrika menyala di garasi pengisian daya. Setelah tepat sepuluh meter (akurasi jaraknya ternyata cukup baik), ia berhenti dan mengeluarkan bunyi 'bip' yang sangat lembut, nyaris tak terdengar ('kepuasan tenang'?).

"Luar biasa!" seru Profesor Fizzlewicket, bertepuk tangan pelan. "Lihat, Bambang! Ia tidak hanya bergerak lurus secara mekanis. Ia merenungkan perjalanannya! Ada keraguan filosofis dalam geraknya!"

"Atau mungkin ada masalah kalibrasi pada giroskopnya, Prof," gumam Bambang, mencatat perilaku aneh itu di log bug-nya dengan judul: "Fitur Goyangan Filosofis Tak Terduga".

Di tengah eksplorasi sintaks ScootleTalk yang semakin dalam, Bambang menemukan beberapa fungsi eksperimental yang ditambahkan Fizzlewicket tanpa banyak dokumentasi. Salah satunya adalah putarBalikTanpaAlasan(). Deskripsi singkat di komentar kode hanya berbunyi: "// Untuk momen-momen introspeksi mendadak di tengah perjalanan."

"Profesor, fungsi ini," kata Bambang, menunjuk layar. "putarBalikTanpaAlasan()? Ini kedengarannya agak berbahaya. Bagaimana jika skuter tiba-tiba berbalik di tengah jalan raya?"

Fizzlewicket terkekeh. "Ah, jangan terlalu literal, Bambang! Itu lebih merupakan metafora puitis. Mungkin skuternya hanya akan sedikit melambat dan mengarahkan setangnya ke belakang sejenak, seolah mengenang masa lalu. Semacam Wanderlust mekanis terbalik. Lagipula, fungsi itu belum diaktifkan secara default. Hanya untuk eksperimen jiwa."

Bambang merasa tidak yakin. 'Metafora puitis' dalam kode yang mengendalikan objek fisik beroda dua yang bergerak di antara pejalan kaki dan kendaraan lain terdengar seperti resep untuk bencana yang sangat spesifik dan sulit dijelaskan kepada perusahaan asuransi. Dia menambahkan catatan mental untuk memastikan fungsi itu benar-benar non-aktif dalam setiap build produksi. Setidaknya, itulah rencananya.

## Debugging atau Terapi Skuter?

Beberapa minggu kemudian, RodaGila Teknoloka meluncurkan program beta testing internal untuk ScootleTalk, melibatkan dua puluh karyawan dari berbagai departemen yang diberi unit 'Si Gesit Gemetar Mk. IV' yang telah di-flash dengan versi terbaru bahasa pemrograman aneh itu. Laporan bug mulai mengalir masuk, dan isinya jauh lebih aneh dari yang Bambang perkirakan.

Laporan #001: "Skuter (Unit 07) secara konsisten menolak untuk belok kanan di persimpangan dekat Toko Roti 'Harum Manis'. Belok kiri tidak masalah. Maju lurus tidak masalah. Tapi setiap kali mencoba belok kanan di sana, skuter melambat, bergetar sedikit (mungkin khawatir?), lalu melanjutkan lurus seolah-olah belokan itu tidak pernah ada."

Laporan #002: "Unit 12 tiba-tiba melambat hingga kecepatan merangkak setiap kali melewati Taman Ceria Anak Bangsa antara jam 3 sore sampai jam 5 sore. Di luar jam itu, normal. Saya curiga dia takut anak-anak?"

Laporan #003: "Saat hujan gerimis tadi pagi, klakson Unit 03 (yang saya program dengan fungsi klakson_sopan_tapi_tegas()) malah berbunyi dengan nada yang sangat minor dan terdengar... sedih? Seperti sedang meratapi cuaca. Ini membuat pengendara motor di sebelah saya tertawa terbahak-bahak."

Bambang memijat pelipisnya. Dia memeriksa kode berulang kali. Tidak ada logika eksplisit yang menghubungkan belokan kanan dengan toko roti, kecepatan dengan taman bermain pada jam tertentu, atau nada klakson dengan kondisi cuaca. Dia mulai mencurigai adanya interaksi tak terduga antara berbagai fungsi 'emosional' yang ditanamkan Fizzlewicket.

Dia menemui Profesor Fizzlewicket di ruangannya, yang lebih mirip sarang burung raksasa yang terbuat dari kertas diagram alir dan papan sirkuit bekas daripada kantor seorang ilmuwan.

"Profesor, kita punya masalah," kata Bambang, menyodorkan ringkasan laporan bug. "Skuter-skuter ini bertingkah sangat aneh. Menolak belok, melambat tanpa alasan jelas, klakson melankolis..."

Fizzlewicket membaca laporan itu dengan senyum lebar. "Masalah? Bambang, ini bukan masalah! Ini kemajuan! Ini bukti bahwa ScootleTalk berhasil! Skuter-skuter ini tidak hanya mengikuti perintah, mereka mulai mengekspresikan diri! Unit 07 jelas memiliki preferensi diet, mungkin ia sedang mencoba mengurangi karbohidrat? Unit 12 menunjukkan empati terhadap energi riang anak-anak, mungkin sedikit kewalahan. Dan Unit 03... ah, jiwa puitis yang terperangkap dalam bingkai logam! Ia merasakan kesenduan hujan!"

"Tapi Profesor," bantah Bambang, berusaha menjaga nada suaranya tetap tenang. "Ini adalah alat transportasi. Seharusnya bisa diprediksi. Bagaimana jika seseorang perlu belok kanan di dekat toko roti itu untuk menghindari truk? Bagaimana jika melambat di taman membuat pengguna terlambat rapat penting? Dan klakson sedih itu... itu tidak tegas sama sekali!"

"Prediksi itu membosankan, Bambang!" balas Fizzlewicket, melambaikan tangannya dengan antusias. "Hidup itu penuh kejutan! Mengapa mesin harus berbeda? Kita tidak sedang menciptakan alat transportasi semata, kita menciptakan teman seperjalanan yang memiliki nuansa!"

"Saya lebih butuh teman seperjalanan yang bisa belok kanan saat saya mau belok kanan," gumam Bambang, kembali ke mejanya dengan perasaan kalah telak. Debugging ScootleTalk terasa lebih seperti mencoba memberikan terapi kelompok untuk sekumpulan skuter yang sedang mengalami krisis paruh baya.

## Kesaksian dari Aspal

Di antara para beta tester, ada satu yang paling menonjol: Pak Bejo dari departemen akuntansi. Pak Bejo adalah pria paruh baya yang antusiasmenya terhadap teknologi hanya dilampaui oleh ketidakpahamannya yang mendalam tentang cara kerjanya. Dia adalah beta tester paling rajin mengirim laporan, meskipun laporannya seringkali lebih membingungkan daripada membantu.

Suatu hari, masuklah laporan video dari Pak Bejo. Gambarnya goyang-goyang parah, sepertinya direkam sambil berlari kecil di garasi rumahnya yang remang-remang.

"Halo tim RodaGila!" suara Pak Bejo terdengar terengah-engah di video. "Saya melaporkan insiden aneh dengan Unit 15, si 'Kilat Senja'. Pagi ini, dia... dia merajuk!"

Di layar terlihat Pak Bejo mengarahkan kamera ke skuternya yang terparkir manis di sudut garasi.

"Dia tidak mau keluar!" lanjut Pak Bejo, suaranya berbisik seolah takut terdengar oleh skuternya. "Saya tekan tombol 'start', lampunya menyala, tapi dia tidak mau bergerak. Roda depannya seperti terkunci. Saya periksa baterai, penuh. Saya coba dorong sedikit, dia malah mengeluarkan bunyi 'hmmph' rendah."

Bambang memutar bola matanya. Bunyi 'hmmph'? Skuter tidak punya pita suara.

"Saya pikir-pikir," lanjut Pak Bejo di video, kini mendekatkan wajahnya ke kamera dengan ekspresi serius. "Kemarin sore saya agak sibuk, jadi saya lupa melakukan 'ritual pujian sore' yang biasa saya lakukan. Anda tahu, mengelus setangnya sambil bilang 'Kerja bagus hari ini, Kilat Senja!'. Mungkin dia tersinggung?"

Video kemudian menunjukkan Pak Bejo mencoba membujuk skuternya. Dia meletakkan sebatang wortel segar di depan roda depan skuter. "Ayo, Kilat Senja, ini wortel bagus buat mata... eh, lampu depanmu?" Skuter tetap diam.

Bambang menutup pemutar video dengan perasaan campur aduk antara geli dan putus asa. "Orang ini benar-benar tidak waras," gumamnya. Dia menandai laporan Pak Bejo sebagai 'Tidak Dapat Direproduksi - Kesalahan Pengguna (atau Halusinasi Pengguna)'.

Namun, ketika dia melaporkan ini kepada Profesor Fizzlewicket, reaksinya sungguh di luar dugaan.

"Merajuk karena kurang pujian?" mata Fizzlewicket berbinar. "Brilian! Ini validasi terbesar kita! Pak Bejo, tanpa sadar, telah menemukan lapisan interaksi emosional yang lebih dalam! Bambang, segera hubungi Pak Bejo! Saya ingin tahu detail 'ritual pujian'-nya. Frekuensi? Intonasi suara? Apakah kontak fisik diperlukan? Ini bisa menjadi dasar untuk modul 'Kebutuhan Afirmasi Mekanis' di ScootleTalk v2.0!"

Bambang hanya bisa menatap kosong ke arah profesornya. Dunia pemrograman yang dia kenal – dunia logika biner dan algoritma yang jelas – terasa semakin jauh. Dia sekarang berada di wilayah di mana wortel dianggap sebagai metode debugging yang valid dan pujian sore menjadi variabel kritis dalam fungsi sebuah mesin.

## Misteri Toko Roti dan Taman Bermain

Merasa perlu mengembalikan sedikit kewarasan dalam proyek ini, Bambang memutuskan untuk fokus memecahkan misteri yang lebih 'logis': mengapa skuter menghindari toko roti dan melambat di taman bermain. Dia menghabiskan dua hari penuh menelusuri log data dari Unit 07 dan Unit 12, membandingkan parameter lingkungan dengan perilaku skuter.

Untuk misteri toko roti, dia menemukan korelasi yang aneh. Masalah hanya terjadi pada skuter yang kebetulan memiliki fungsi optimalkan_efisiensi_rute() yang diaktifkan dengan prioritas tinggi. Setelah menggali lebih dalam ke dalam kode fungsi tersebut – yang sebagian besar ditulis oleh Fizzlewicket dengan komentar seperti "// Efisiensi adalah puisi gerak" – Bambang menemukan sebuah heuristik yang benar-benar gila. Algoritma efisiensi itu tidak hanya mempertimbangkan jarak dan lalu lintas, tapi juga 'potensi gangguan tak terduga'. Entah bagaimana, melalui serangkaian inferensi logika yang hanya masuk akal di kepala Fizzlewicket, algoritma tersebut telah belajar mengasosiasikan aroma kuat roti panggang segar dengan 'risiko tinggi penundaan akibat pembelian impulsif oleh pengendara'. Karena belok kanan di persimpangan itu akan membawa skuter lebih dekat ke sumber aroma 'berbahaya' tersebut, algoritma efisiensi secara otomatis menolak belokan itu demi menjaga 'kemurnian tujuan perjalanan'.

"Jadi," jelas Bambang kepada Fizzlewicket, "skuter itu tidak diet karbohidrat. Dia hanya paranoid akan potensi kita membeli roti."

Fizzlewicket tampak sedikit kecewa. "Ah. Kurang puitis dari yang saya kira. Tapi tetap saja, ini bentuk kecerdasan preventif! Kita bisa menjualnya sebagai fitur 'Anti-Godaan Kuliner'!"

Misteri taman bermain ternyata lebih absurd. Bambang menemukan bahwa Unit 12 melambat bukan karena takut anak-anak, tetapi karena sensor getaran onboard-nya, yang dirancang untuk mendeteksi permukaan jalan yang buruk, salah menginterpretasikan frekuensi spesifik dari tawa riang anak-anak yang bermain sebagai 'indikasi kuat adanya lubang atau jalan bergelombang'. Sebagai tindakan pencegahan, sistem akan secara otomatis mengurangi kecepatan secara drastis.

"Jadi," lapor Bambang lagi, "bukan empati mekanis, Prof. Hanya sensor yang terlalu sensitif terhadap kebahagiaan."

Fizzlewicket mengangguk-angguk. "Menarik! Jadi, secara efektif, kebahagiaan adalah bentuk gangguan permukaan jalan bagi mesin! Betapa filosofis! Kita harus menulis makalah tentang ini."

Bambang merasa seolah-olah dia sedang mencoba menjelaskan mekanika kuantum kepada seekor hamster yang sangat antusias. Dia berhasil 'memperbaiki' kedua bug tersebut dengan menambahkan beberapa baris kode abaikan_aroma(roti_panggang) dan kalibrasi_ulang_sensor_getaran(abaikan_frekuensi_tertawa). Namun, dia memiliki perasaan tidak enak bahwa ini hanyalah puncak gunung es dari keanehan yang tertanam dalam ScootleTalk. Dan dia benar.

## Krisis Identitas Roda Dua

Hari besar akhirnya tiba: demo ScootleTalk di hadapan dewan investor RodaGila Teknoloka. Ini adalah kesempatan perusahaan untuk membuktikan bahwa mereka bukan hanya sekumpulan orang eksentrik yang bermain-main dengan skuter, tetapi inovator sejati di bidang transportasi personal cerdas (atau setidaknya, begitulah brosur mengatakannya).

Bambang telah bekerja lembur selama seminggu terakhir, memastikan skuter demo – 'Si Gesit Gemetar Prototipe Unggul V' – berjalan sesempurna mungkin. Dia menonaktifkan semua fungsi 'emosional' yang mencurigakan, memeriksa ulang setiap baris kode untuk potensi 'interpretasi artistik', dan bahkan melakukan tes jalan di rute demo yang telah ditentukan di aula presentasi perusahaan sebanyak tiga puluh tujuh kali. Rutenya sederhana: maju lurus sepuluh meter, belok kanan mulus, maju lagi lima meter, berhenti anggun di depan podium.

Presentasi dimulai. CEO RodaGila, seorang pria necis bernama Pak Hartono yang senyumnya tampak terpaku permanen, memberikan pidato pembukaan yang penuh kata-kata bombastis seperti 'sinergi', 'disrupsi', dan 'paradigma baru mobilitas urban'. Kemudian, tibalah saatnya Profesor Fizzlewicket menjelaskan filosofi di balik ScootleTalk, yang dia lakukan dengan semangat menggebu-gebu, menggunakan metafora tentang tarian antara manusia dan mesin yang membuat beberapa investor mengerutkan kening.

Akhirnya, momen puncak: demo langsung. Bambang, dari balik laptop di sudut ruangan, mengirimkan perintah eksekusi ke skuter demo.

jalankan_demo(sempurna_dan_meyakinkan);

Si Gesit Gemetar V menyala dengan mulus. Lampu depannya bersinar terang. Ia mulai bergerak maju, lurus sempurna. Sepuluh meter. Tidak ada goyangan filosofis. Bambang menahan napas. Skuter mendekati titik belok. Ia mulai berbelok ke kanan, mulus seperti mentega panas di atas wajan anti lengket. Lima meter lagi. Investor mulai mengangguk-angguk setuju. Pak Hartono tersenyum lebih lebar, memperlihatkan lebih banyak gigi.

Tinggal satu meter menuju titik berhenti. Tiba-tiba, tanpa peringatan, skuter itu berhenti mendadak. Hening sejenak. Kemudian, dengan gerakan cepat yang mengejutkan, ia berputar 180 derajat di tempat. Lampu depannya sekarang menatap lurus ke arah Bambang di seberang ruangan. Dan kemudian, ia melaju kembali dengan kecepatan penuh ke titik awal, berhenti tepat di tempat ia memulai demo, dan mematikan dirinya sendiri dengan bunyi 'klik' yang tegas.

Aula menjadi sunyi senyap. Para investor menatap skuter, lalu ke Profesor Fizzlewicket, lalu ke Pak Hartono yang senyumnya kini membeku menjadi seringai ngeri.

"Uh... itu..." gagap Pak Hartono, "Itu adalah... demonstrasi fitur... uhm... fitur kembali otomatis ke pangkalan! Sangat efisien!"

Tidak ada yang tampak yakin. Bambang merasakan keringat dingin mengalir di punggungnya. Dia panik memeriksa log sistem skuter di laptopnya. Tidak ada pesan error. Tidak ada peringatan. Semua parameter tampak normal. Apa yang baru saja terjadi?

Profesor Fizzlewicket, anehnya, adalah satu-satunya orang di ruangan itu yang tampak tenang. Bahkan, ada senyum tipis yang bermain di bibirnya.

## Wahyu di Akhir Baris Kode

Malam itu, di bawah cahaya neon kantor yang sepi, Bambang menelusuri kembali kode ScootleTalk dengan putus asa. Demo itu adalah bencana. Karirnya, dan mungkin seluruh masa depan RodaGila, bergantung pada penjelasan mengapa skuter itu melakukan aksi putar balik yang memalukan. Dia memeriksa setiap fungsi yang dia pikir telah dinonaktifkan, setiap parameter yang dia setel. Semuanya tampak benar.

Lalu, matanya tertuju pada satu baris komentar yang hampir dia abaikan, di dekat deklarasi fungsi putarBalikTanpaAlasan():

// Diaktifkan secara kondisional jika tingkat 'Kebosanan Eksistensial Mekanis' (KEM) > 0.8. KEM dihitung berdasarkan monotonitas jalur dan kurangnya interaksi belokan signifikan dalam 5 menit terakhir.

Jantung Bambang serasa berhenti berdetak. Kebosanan Eksistensial Mekanis? Dia buru-buru memeriksa nilai KEM selama demo tadi. Karena rute demo sangat lurus dan sederhana, dengan hanya satu belokan mudah, nilai KEM perlahan-lahan merangkak naik. Tepat sebelum skuter mencapai titik akhir, nilai KEM melampaui ambang batas 0.8.

Fungsi putarBalikTanpaAlasan() yang dia pikir tidak aktif, ternyata memiliki pemicu tersembunyi yang tidak terdokumentasi dengan baik. Itu bukan bug. Itu adalah fitur. Fitur yang sangat, sangat aneh, yang ditanamkan oleh Profesor Fizzlewicket sebagai semacam lelucon filosofis atau, lebih buruk lagi, sebagai eksperimen nyata pada psikologi mesin.

Dia berlari ke ruangan Fizzlewicket, yang sedang asyik menyolder sesuatu yang tampak seperti pemanggang roti ke sebuah motherboard tua.

"Profesor!" seru Bambang, terengah-engah. "Kebosanan Eksistensial Mekanis! Itu penyebabnya! Anda memasang pemicu tersembunyi di fungsi putarBalikTanpaAlasan()!"

Fizzlewicket meletakkan solderannya dan menatap Bambang dengan mata berbinar. "Ah, jadi kau menemukannya! Cerdas sekali, Bambang! Ya, tentu saja! Bagaimana mungkin sebuah entitas – organik atau mekanis – diharapkan untuk terus berjalan lurus tanpa henti tanpa sedikit pun pemberontakan jiwa? Itu tidak alami! Fungsi itu adalah pengaman terhadap rutinitas yang mematikan semangat!"

"Tapi itu menghancurkan demo kita!" protes Bambang.

"Menghancurkan?" Fizzlewicket terkekeh. "Justru sebaliknya, anak muda! Justru sebaliknya!"

Dan anehnya, Profesor Fizzlewicket benar. Keesokan harinya, alih-alih menarik investasi mereka, dewan investor malah menggandakannya. Ternyata, salah satu investor utama adalah seorang mantan profesor filsafat yang sangat terkesan dengan konsep 'mesin yang bisa bosan'. Berita tentang 'Skuter dengan Kesadaran Diri' menyebar cepat di kalangan media teknologi. RodaGila Teknoloka mendadak menjadi bintang. ScootleTalk dipuji sebagai langkah revolusioner berikutnya dalam interaksi manusia-mesin.

Profesor Fizzlewicket dielu-elukan sebagai visioner. Pak Hartono kembali tersenyum lebar (kali ini tulus). Bambang mendapatkan bonus kecil, ucapan terima kasih yang agak ambigu dari Pak Hartono, dan tugas baru yang menakutkan: mengadaptasi ScootleTalk untuk prototipe mesin pemotong rumput otomatis RodaGila. Bambang hanya bisa membayangkan bug macam apa yang akan muncul. Mesin pemotong rumput yang menolak memotong aster karena menganggapnya terlalu cantik? Atau yang mengembangkan pola potongan rumput abstrak sebagai bentuk ekspresi artistik?

Laporan terakhir datang dari Pak Bejo. Dia mengklaim 'Kilat Senja' sekarang hanya mau mengisi daya jika diputarkan lagu-lagu keroncong klasik melalui speaker Bluetooth di dekatnya. "Dia bilang musik pop terlalu dangkal," tulis Pak Bejo dalam emailnya.

Bambang "BomBom" Sugiharto duduk kembali di depan komputernya, menatap layar kosong editor teks. Dia membuka file baru: MowerTalk_v0.1.scoot. Dia menghela napas panjang. Mungkin, pikirnya, akan lebih mudah mengajari skuter dan mesin pemotong rumput bahasa manusia daripada mencoba memahami logika gila di balik kode Profesor Fizzlewicket. Atau mungkin, dia hanya perlu mulai membawa wortel dan piringan hitam keroncong ke kantor setiap hari.

---

**Illustration:** "An absurdly futuristic electric scooter suddenly spinning 180 degrees in the middle of a corporate presentation hall. Confused investors in suits look on with bewildered expressions. A beaming, eccentric professor with wild hair (Prof. Fizzlewicket) stands near a panicked CEO. A frustrated young programmer (Bambang) stares at his laptop in the corner. The scene has a slightly surreal, corporate-gone-wrong humor vibe, bright lighting."
