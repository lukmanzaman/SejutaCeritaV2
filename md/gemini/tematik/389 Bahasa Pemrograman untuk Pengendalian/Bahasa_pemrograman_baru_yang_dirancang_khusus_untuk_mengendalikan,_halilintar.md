# Ketika Langit Menjadi Kompilator Yang Murung

## Prolog: Ambisi di Apartemen Penuh Dengung

Di jantung Kota Megapolis, sebuah kota yang terkenal karena koleksi lubang jalannya yang mengesankan dan populasi merpati yang secara kolektif memiliki kecerdasan setara sebongkah batu bata cerdas, hiduplah Profesor Adibusana Leksono. Profesor bukanlah gelar akademis resmi; lebih seperti julukan yang diberikan tetangganya karena kegemarannya memakai jas laboratorium berwarna krem pudar ke mana-mana, termasuk saat membeli kecap di warung pojok. Adibusana tinggal di sebuah apartemen di lantai tujuh belas sebuah gedung yang arsiteknya jelas memiliki hubungan cinta-benci dengan garis lurus. Interior apartemennya adalah simfoni kekacauan terorganisir: kabel-kabel berwarna-warni menjalar seperti tanaman rambat elektronik, papan sirkuit berserakan di atas tumpukan buku teks fisika kuantum yang diselingi komik silat lawas, dan di sudut ruangan, sebuah antena parabola yang dimodifikasi secara radikal berdengung lembut, sesekali mengeluarkan percikan api biru kecil yang menurut Adibusana "hanya menambahkan karakter".

Selama berbulan-bulan, bahkan mungkin bertahun-tahun (waktu menjadi konsep yang relatif ketika Anda menghabiskan sebagian besar hari berdebat dengan semikonduktor), Adibusana telah mencurahkan seluruh jiwa raganya, sebagian besar tabungannya, dan setidaknya tiga pemanggang roti yang secara tragis menyerah pada lonjakan daya tak terduga, untuk proyek mahakaryanya: Geledek++. Ini bukan sekadar bahasa pemrograman biasa. Oh, tidak. Java bisa membuat aplikasi perbankan yang membosankan. Python bisa menganalisis data tren penjualan kaus kaki belang. C++ bisa menjalankan simulasi fisika yang rumit. Tapi Geledek++? Geledek++ dirancang untuk melakukan satu hal, satu hal yang mulia dan sedikit menakutkan: berbicara dengan langit. Lebih spesifik lagi, memerintah halilintar.

"Sedikit lagi," gumam Adibusana pada dirinya sendiri, matanya yang sedikit merah karena kurang tidur terpaku pada layar monitor yang menampilkan baris-baris kode yang tampak seperti campuran antara hieroglif Mesir kuno dan instruksi perakitan furnitur Swedia yang sangat rumit. "Tinggal menyempurnakan fungsi getar_udara_dengan_penuh_perasaan() dan protokol hindari_sambaran_tak_diinginkan_ke_kucing_tetangga()."

Di bawah apartemennya, di lantai dasar, Bu Parmi, pemilik warteg legendaris "Warteg Sambal Halilintar" (nama yang ironisnya dipilih jauh sebelum Adibusana memulai eksperimen listriknya), sedang mengelap meja dengan tatapan waspada ke langit-langit. "Dengung lagi," keluhnya pada Pak Bejo, pelanggan setia yang sedang menikmati nasi rames ketiga hari itu. "Pasti si Profesor aneh itu lagi main setrum-setruman. Kemarin listrik warteg mati pas lagi jam makan siang! Ayam goreng saya sampai kaget, katanya." Pak Bejo hanya mengangguk simpatik sambil terus mengunyah. Sulit untuk terlalu khawatir tentang potensi bencana elektrostatis ketika Anda sedang berhadapan dengan rendang yang begitu empuk.

## Eksperimen Perdana dan Efek Samping Bebek

Malam itu, langit Megapolis sedang dalam suasana hati yang cukup kooperatif: sedikit mendung, kelembaban yang pas, dan potensi elektrostatik yang, menurut perhitungan Adibusana, "cukup menggairahkan". Ini adalah malam pembuktian Geledek++. Targetnya sederhana, bahkan bisa dibilang membosankan untuk sebuah bahasa yang mengklaim bisa mengendalikan amukan langit: menyalakan lampu taman di seberang jalan dengan sambaran petir mini yang terkontrol.

Adibusana duduk di depan konsolnya, jari-jarinya menari di atas keyboard dengan kecepatan yang mencurigakan. Ia mengetikkan serangkaian perintah:
    
    
          // Inisialisasi Atmosfer Lokal
    VAR atmosfer = new Atmosfer(koordinat="TamanSeberangJalan", radius=5_meter);
    atmosfer.kondisikan(kelembaban=75%, suhu=28_celcius, potensi_ion=MENJANJIKAN);
    
    // Definisikan Target Sambaran
    VAR target_lampu = new ObjekFisik(jenis="TiangLampuBesi", ketinggian=3_meter, daya_tahan=LUMAYAN_LAH);
    
    // Panggil Petir!
    PANGGIL_PETIR(
        dari=atmosfer,
        ke=target_lampu,
        intensitas=KECIL_BANGET_SUMPAH,
        durasi=0.1_detik,
        bentuk="KlasikZigZag",
        warna=BIRU_MUDA_MENENANGKAN,
        efek_suara=GUNTUR_SOPAN,
        opsi_tambahan=[HINDARI_MERPATI, JANGAN_BIKIN_PANIK_WARGA]
    );
    
    // Fungsi Misterius (ditambahkan jam 3 pagi, jangan tanya kenapa)
    atur_aroma_ozon(level_kangen_mantan=CUKUP_MELANKOLIS);
    
    // Akhiri dengan Gaya
    SELESAI_DENGAN_PUAS();
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Geledek++

IGNORE_WHEN_COPYING_END

Ada jeda sesaat setelah ia menekan tombol 'Eksekusi'. Antena di sudut ruangan berdengung lebih keras, mengeluarkan percikan api yang sedikit lebih besar dan berwarna ungu kali ini. Di luar jendela, kilatan biru muda yang elegan melesat dari awan rendah tepat menuju tiang lampu taman. Terdengar bunyi 'zzzt!' yang sopan, diikuti oleh suara 'pop' kecil saat bola lampu taman menyala terang benderang.

"Berhasil!" seru Adibusana, melompat dari kursinya dan melakukan tarian kemenangan kecil yang melibatkan banyak gerakan siku canggung. Ia begitu gembira hingga tidak menyadari efek samping kecil yang menyertainya. Selama tepat lima menit setelah sambaran petir mini itu, semua radio di blok apartemennya – dari radio mobil Pak RT hingga radio transistor antik milik Nenek Minah di lantai tiga – tiba-tiba berhenti menyiarkan apa pun yang sedang mereka siarkan dan serempak mengeluarkan suara kwak-kwak bebek yang sangat realistis. Bu Parmi, yang sedang mendengarkan siaran wayang kulit, nyaris melempar centong sayurnya ke arah radio.

"Ini pasti ulah Profesor lagi!" gerutunya. Ia tidak tahu seberapa dekat tebakannya dengan kebenaran, meskipun ia mungkin akan membayangkan sesuatu yang lebih dramatis daripada fungsi atur_aroma_ozon yang salah dikonfigurasi secara halus mengganggu gelombang radio frekuensi rendah dengan pola interferensi yang secara kebetulan mirip vokalisasi Anas platyrhynchos domesticus. Adibusana sendiri, setelah euforianya mereda, hanya mencatat dalam lognya: "Eksperimen 1 berhasil. Lampu menyala. Terdeteksi anomali akustik minor pada spektrum AM/FM, kemungkinan interferensi burung liar. Perlu investigasi lebih lanjut (nanti kalau mood)."

## Misteri Petir Nyasar di Kota Megapolis

Beberapa hari kemudian, keanehan mulai melanda Kota Megapolis dalam skala yang lebih luas, dan kali ini tidak melibatkan bebek. Semuanya dimulai dengan insiden di Taman Kota Ceria. Patung perunggu besar berbentuk kuda nil yang sedang tersenyum ramah (sebuah karya seni publik yang sering memicu perdebatan sengit tentang definisi 'ceria') tiba-tiba tersambar petir pada siang bolong yang cerah. Anehnya, sambaran itu tidak merusak patung tersebut. Sebaliknya, petir itu tampaknya memberikan energi yang cukup untuk mengaktifkan mekanisme tersembunyi (yang tidak seorang pun tahu ada di sana) yang membuat patung kuda nil itu berputar perlahan di alasnya selama sepuluh menit, seolah-olah sedang mengikuti irama waltz yang hanya bisa didengarnya.

Kemudian, antena parabola raksasa di atap kantor Pak RT, yang biasanya digunakan untuk menangkap siaran sepak bola liga antah berantah, disambar petir berwarna jingga terang. Setelah itu, semua saluran TV di rumah Pak RT hanya menayangkan satu hal: video tutorial memasak rendang jengkol dengan narasi suara robotik yang monoton, diputar berulang-ulang. Pak RT, seorang penggemar berat sinetron India, sangat tidak senang.

Puncaknya adalah ketika petir menyambar mesin kasir di supermarket "Murah Meriah Mart". Alih-alih mencetak struk belanjaan normal berisi daftar harga deterjen dan mi instan, mesin itu mulai mencetak gulungan kertas panjang berisi puisi cinta yang sangat buruk, penuh dengan metafora canggung tentang rembulan dan kecap manis. Manajer supermarket, Pak Gugun, seorang pria pragmatis yang percaya bahwa satu-satunya puisi yang layak adalah diskon besar-besaran, hanya bisa menatap nanar pada gulungan kertas yang terus keluar.

Insiden-insiden aneh ini akhirnya mendarat di meja Inspektur Rengga dari Kepolisian Resor Megapolis Sektor Urban Absurditas. Rengga adalah seorang detektif paruh baya dengan kumis yang selalu tampak sedikit kecewa dengan dunia. Ia lebih terbiasa menangani kasus-kasus seperti sengketa batas jemuran antar tetangga, misteri hilangnya tutup panci kesayangan Bu Lurah, atau keluhan tentang kucing yang berlatih vokal di jam tiga pagi. Kasus "petir aneh dengan selera humor yang buruk" ini jelas berada di luar zona nyamannya.

"Jadi, biarkan saya luruskan," kata Rengga kepada bawahannya, Brigadir Polisi Dua (Bripda) Tukul, seorang pemuda antusias yang menganggap semua kasus adalah langkah menuju ketenaran ala detektif film. "Kita punya kuda nil berputar, TV yang terobsesi jengkol, dan mesin kasir puitis. Semuanya karena petir. Benar begitu?"

"Siap, Ndan! Menurut saksi mata, petirnya berwarna-warni. Ada yang bilang biru, jingga, bahkan ungu kehijauan seperti onde-onde basi!" lapor Tukul dengan semangat.

Rengga menghela napas panjang, memijat pelipisnya. "Baiklah, Tukul. Mari kita mulai dari awal. Adakah saksi yang melihat sesuatu yang... tidak biasa sebelum petir menyambar? Seseorang yang bertingkah aneh? Mungkin membawa antena raksasa atau meneriakkan rumus fisika?"

"Ada satu laporan dari pemilik warteg di dekat apartemen tempat insiden radio bebek terjadi, Ndan," kata Tukul sambil memeriksa catatannya. "Namanya Bu Parmi. Dia bilang ada seorang profesor aneh di lantai atas yang suka main listrik. Katanya sering ada dengungan dan percikan api dari apartemennya."

"Profesor aneh? Main listrik?" Alis Rengga terangkat. Ini adalah petunjuk pertama yang terdengar sedikit masuk akal, dalam konteks absurditas situasi ini. "Baiklah, Tukul. Siapkan mobil patroli. Kita akan berkunjung ke kediaman 'Profesor' ini."

## Kunjungan yang Canggung dan Resep Masakan Alien

Apartemen Adibusana Leksono bahkan lebih kacau dari yang Rengga bayangkan. Baunya seperti campuran ozon, solder panas, dan sesuatu yang samar-samar mirip buku tua yang lembab. Adibusana sendiri, ketika membuka pintu, tampak seperti seseorang yang baru saja dikejutkan oleh kenyataan bahwa ia memiliki pintu. Ia mengenakan jas labnya yang biasa, kacamata melorot di hidung, dan rambutnya mencuat ke segala arah seolah-olah baru saja beradu argumen sengit dengan generator Van de Graaff.

"Selamat siang, Profesor... Leksono?" sapa Rengga, mencoba terdengar seramah mungkin sambil berusaha tidak tersandung gulungan kabel di lantai.

"Eh? Oh! Selamat siang, Pak... Polisi?" jawab Adibusana, matanya bergerak cepat antara Rengga, Tukul, dan antena parabola yang berdengung di sudut. "Ada... ada yang bisa saya bantu? Apakah ini tentang pajak antena tidak berlisensi? Saya sedang mengurusnya, sungguh!"

"Bukan, Profesor. Kami di sini terkait beberapa insiden petir aneh yang terjadi di kota baru-baru ini," jelas Rengga, mengamati sekeliling ruangan dengan tatapan tajam seorang detektif (yang biasanya digunakan untuk mencari jejak kaki kucing di pot bunga).

Wajah Adibusana langsung memucat. "Pe-petir? Aneh? Wah, saya tidak tahu apa-apa, Pak. Saya hanya seorang ilmuwan sederhana yang sedang... eh... mengembangkan algoritma pengoptimalan antrian semut untuk proyek efisiensi trotoar!" Ia tertawa gugup, suara yang terdengar seperti kerikil diguncang dalam kaleng biskuit.

Rengga tidak terkesan. Matanya tertuju pada sebuah papan tulis yang dipenuhi rumus-rumus dan diagram aneh. Di sudut papan, tertulis beberapa baris kode yang jelas bukan tentang semut atau trotoar.

FUNCTION atur_kilat_romantis(target_pasangan, tingkat_kegombalan)  
BEGIN  
VAR awan = cari_awan_bentuk_hati();  
IF awan != NIHIL THEN  
PANGGIL_PETIR(dari=awan, ke=target_pasangan.lokasi, warna=MERAH_MUDA_MENYEBALKAN, efek=HUJAN_BUNGA_API_KECIL);  
ELSE  
// Gagal romantis, coba lagi besok  
KIRIM_PESAN_MAAF("Maaf, awan hatinya lagi cuti.");  
END IF  
END

"Algoritma pengoptimalan antrian semut yang cukup... puitis, Profesor," komentar Rengga datar, menunjuk ke papan tulis.

Adibusana menelan ludah. "Oh, itu... itu hanya... proyek sampingan! Untuk... eh... simulasi perilaku sosial serangga dalam kondisi cuaca ekstrem!"

Saat itulah mata Rengga menangkap secarik kertas yang tergeletak di dekat konsol komputer Adibusana. Kertas itu berisi coretan tangan yang lebih rapi, tampak seperti bagian dari dokumentasi. Judulnya: "Geledek++ Quick Start Guide - Jangan Sampai Bocor!". Di bawahnya ada contoh kode:

// Contoh: Menyalakan lampu taman (versi aman)  
PANGGIL_PETIR(target=patung_kuda_nil, intensitas=SEDANG_SAJA_KASIHAN, efek_samping=ROTASI_ARTISTIK);

// Catatan: Hindari penggunaan parameter 'KEJUTAN_LISTRIK_UNTUK_BURUNG_DARA' - masih dalam tahap beta.

Rengga mengambil kertas itu. "Profesor," katanya dengan suara tenang namun tegas. "Saya rasa kita perlu bicara serius tentang 'proyek sampingan' Anda ini. Dan tolong, kali ini tanpa melibatkan semut."

Adibusana Leksono akhirnya menyerah. Dengan wajah tertunduk dan suara bergetar, ia mulai menjelaskan tentang Geledek++, ambisinya untuk mengendalikan cuaca, dan eksperimen lampu tamannya yang sukses namun disertai efek samping bebek. Ia bersumpah tidak tahu menahu tentang kuda nil berputar atau mesin kasir puitis. "Saya hanya melakukan satu tes kecil, Pak Inspektur! Sumpah! Mungkin... mungkin ada bug? Atau... atau interferensi kosmik?"

Rengga mendengarkan dengan skeptis. Cerita ini terdengar gila, tapi entah bagaimana cocok dengan kegilaan kasus yang sedang dihadapinya. Namun, ada sesuatu yang tidak pas. Jika Adibusana hanya melakukan satu tes kecil, siapa yang menyebabkan kekacauan lainnya?

## Bau Popcorn dan Kafein Kilat

Penyelidikan Rengga menemui jalan buntu. Adibusana bersikeras ia tidak melakukan eksperimen lebih lanjut setelah insiden radio bebek. Analisis forensik pada patung kuda nil, antena Pak RT, dan mesin kasir hanya menemukan residu ozon tingkat tinggi dan partikel aneh yang tidak teridentifikasi – tidak banyak membantu. Rengga mulai frustrasi. Ia menghabiskan sore harinya duduk di sebuah bangku taman, mengamati lalu lintas Megapolis yang kacau, sambil memikirkan kasus aneh ini.

Sambil merenung, ia mencium aroma yang aneh namun familiar. Manis, sedikit gosong... seperti popcorn karamel. Ia mendongak. Tidak ada penjual popcorn di dekat situ. Aneh. Ia pernah mencium aroma ini sebelumnya... di mana ya? Oh ya! Saat memeriksa lokasi kejadian di dekat supermarket Murah Meriah Mart, ia mencium aroma yang sama. Dan juga samar-samar di dekat patung kuda nil. Ia mengabaikannya saat itu, menganggapnya hanya kebetulan. Tapi sekarang...

Matanya menyapu sekeliling. Tepat di seberang taman, sebuah kedai kopi baru yang trendi menarik perhatiannya. Namanya "Kafein Kilat". Kedai itu selalu ramai, terkenal dengan kopinya yang konon "memberi sengatan energi". Dan yang paling mencolok, di atas pintu masuknya terpasang logo neon berbentuk kilat berwarna biru terang. Rengga juga ingat, Kafein Kilat ini terletak tidak jauh dari semua lokasi insiden petir aneh. Sebuah pikiran mulai terbentuk di benaknya. Mungkinkah ini lebih dari sekadar kebetulan?

Sementara itu, Adibusana, merasa bersalah dan sedikit panik karena telah menarik perhatian polisi, memutuskan untuk memeriksa kembali kode Geledek++ miliknya. Ia ingin memastikan tidak ada bug tersembunyi yang bisa menyebabkan petir liar. Setelah berjam-jam menelusuri ribuan baris kode yang semakin terlihat seperti coretan ayam mabuk baginya, ia menemukan sesuatu yang ia lewatkan sebelumnya. Dalam sebuah modul utilitas internal yang jarang digunakan, yang berfungsi untuk menghitung osilasi partikel udara mikro saat terjadi pelepasan muatan listrik (sesuatu yang ia tambahkan karena terdengar keren secara ilmiah), ia menemukan kesalahan ketik kecil namun signifikan. Variabel frekuensi_getaran_molekul_udara telah salah diketik menjadi frekuensi_getaran_popcorn_karamel.

"Popcorn karamel?" gumam Adibusana bingung. "Kenapa ada variabel itu di sini?" Ia mencoba mengingat kapan ia menambahkannya. Mungkin saat sesi coding larut malam sambil ngemil? Ia mengangkat bahu. "Ah, mungkin tidak penting. Hanya variabel internal. Tidak mungkin ini menyebabkan masalah," pikirnya, lalu mengoreksi kesalahan ketik itu dan menyimpan file-nya. Ia tidak menyadari bahwa 'bug' kecil yang tampaknya tidak berbahaya itu adalah kunci dari seluruh misteri.

## Pemasaran Gerilya yang Menggemparkan

Keesokan harinya, Kota Megapolis terbangun oleh pemandangan yang lebih aneh dari biasanya. Di langit yang sedikit mendung, awan-awan tampak bergerak dan berkumpul dengan cara yang tidak wajar. Kemudian, serangkaian kilatan petir berwarna-warni mulai membentuk huruf-huruf di angkasa. Perlahan tapi pasti, sebuah pesan terbentuk dari cahaya dan guntur:

**"DISKON 50% KOPI KILAT HARI INI! RASA YANG MENYENGAT LIDAH ANDA!"**

Warga kota terbelalak. Beberapa menganggapnya sebagai iklan paling inovatif sepanjang masa. Yang lain mengira itu adalah tanda-tanda kiamat yang disponsori oleh merek kopi. Kekacauan kecil terjadi. Lalu lintas macet total karena orang-orang berhenti untuk memotret langit. Saluran berita lokal langsung mengirim helikopter untuk meliput "fenomena iklan atmosferik" tersebut.

Di kantor polisi, Rengga menatap layar TV dengan mulut ternganga. "Popcorn karamel... Kafein Kilat... Iklan petir..." Gumamnya. Potongan-potongan puzzle mulai menyatu di benaknya. "Tukul!" panggilnya. "Kita ke Kafein Kilat. Sekarang!"

Di apartemennya, Adibusana juga melihat berita di TV. Wajahnya pucat pasi. "Tidak mungkin..." bisiknya. Hanya ada satu penjelasan: seseorang telah mendapatkan akses ke kode Geledek++ miliknya. Tapi siapa? Dan bagaimana? Kemudian ia teringat sesuatu. Beberapa bulan lalu, ia mempekerjakan seorang asisten magang yang sangat berbakat namun sedikit... terlalu ambisius. Seorang pemuda bernama Zephyr Lazuardi, yang terobsesi dengan ide menggunakan petir untuk aplikasi praktis sehari-hari. Adibusana terpaksa memecatnya setelah Zephyr hampir membakar habis laboratorium (dan alis Adibusana) dalam percobaan "memanggang roti tawar dengan sambaran petir mikro terkontrol". Mungkinkah Zephyr...?

## Pertarungan Kode di Kedai Kopi

Rengga dan Tukul tiba di Kafein Kilat bersamaan dengan Adibusana yang berlari tergopoh-gopoh. Kedai itu penuh sesak oleh pelanggan yang ingin memanfaatkan diskon spektakuler yang diiklankan di langit. Di belakang meja kasir, berdiri seorang barista dengan senyum licin, mengenakan kacamata hitam besar meskipun pencahayaan di dalam kedai cukup redup. Itu Zephyr Lazuardi.

"Zephyr!" seru Adibusana, menerobos kerumunan. "Apa yang telah kau lakukan?!"

Zephyr menoleh, senyumnya semakin lebar. "Profesor Leksono! Suatu kehormatan. Mau coba Kopi Kilat spesial kami? Dijamin membangunkan sel-sel otak Anda yang tertidur." Di samping mesin kasir, Rengga melihat sebuah laptop terbuka, menampilkan antarmuka yang mirip dengan yang ia lihat di apartemen Adibusana, lengkap dengan tombol besar bertuliskan "AKTIFKAN BADAI PROMOSI".

"Hentikan ini, Zephyr!" kata Rengga tegas, menunjukkan lencananya. "Permainanmu sudah berakhir."

Zephyr tertawa. "Berakhir? Inspektur, ini baru permulaan! Geledek++ adalah alat pemasaran terhebat di dunia! Bayangkan potensinya! Pesan ulang tahun di langit! Pengumuman pernikahan dengan efek khusus! Ramalan cuaca yang bisa disesuaikan dengan mood Anda!"

"Itu berbahaya dan tidak bertanggung jawab!" balas Adibusana. "Kamu bisa menyakiti seseorang!"

"Relaks, Profesor. Semuanya terkendali," kata Zephyr sambil mengetikkan sesuatu di laptopnya. Di luar, awan badai promosi mulai berputar lebih cepat, kilatannya semakin intens. "Aku hanya perlu sedikit penyesuaian untuk efek dramatis."

"Aku tidak akan membiarkanmu!" Adibusana berlari ke arah konsol darurat yang ia pasang secara diam-diam di sudut kedai (ia selalu curiga pada Zephyr). Sebuah perang kode pun dimulai. Adibusana mencoba mengetikkan perintah pembatalan darurat, sementara Zephyr mencoba melawannya dengan perintah yang lebih kuat, mengirimkan gelombang petir berwarna-warni melintasi langit.

Di tengah kekacauan itu, Adibusana tiba-tiba teringat bug popcorn karamel. Mungkinkah? Mungkinkah aroma aneh itu adalah 'tanda tangan' digital yang tidak sengaja ditinggalkan oleh versi kode yang dicuri Zephyr? Dan fungsi atur_aroma_ozon yang misterius itu? Ia menambahkannya saat sedang merindukan mantan pacarnya yang suka popcorn karamel. Mungkin... mungkin ada hubungannya?

Dengan putus asa, ia mengetikkan perintah terakhir:  
atur_aroma_ozon(level_kangen_mantan=MAKSIMAL_SEKALI_SAMPAI_LUPA_DARATAN);

Sebuah gelombang energi aneh terpancar dari konsol Adibusana. Tidak ada kilat atau guntur, hanya dengungan frekuensi tinggi yang membuat gigi terasa ngilu. Di luar, badai promosi tiba-tiba berhenti. Awan-awan kembali ke formasi normal mereka. Pesan diskon di langit memudar menjadi kabut tipis.

Zephyr menatap laptopnya dengan tak percaya. "Tidak... tidak mungkin! Apa yang kau lakukan?!"

## Akhir yang Mengejutkan dan Pertanyaan yang Menggantung

Sebelum Rengga bisa bergerak untuk menangkap Zephyr, sebuah kejadian tak terduga terjadi. Mungkin karena lonjakan daya dari pertempuran kode, atau mungkin hanya nasib sial kosmik, sebuah sambaran petir – kali ini tampak seperti petir alami, besar dan berwarna putih menyilaukan – menyambar langsung antena komunikasi darurat di atap Kafein Kilat, menjalari kabel, dan mengenai mesin espresso canggih di sebelah Zephyr.

Mesin itu mendesis hebat, mengeluarkan kepulan asap berwarna ungu pekat yang berbau seperti kopi gosong dan ozon. Lampu-lampunya berkedip liar. Kemudian, dengan suara 'FWOOMP!' yang memuakkan, mesin kopi itu... menghilang. Dan Zephyr Lazuardi, yang berdiri tepat di sebelahnya, ikut menghilang bersamanya. Yang tersisa hanyalah ruang kosong, sedikit asap ungu, dan aroma samar popcorn karamel yang bercampur kopi.

Adibusana dan Rengga hanya bisa berdiri terpaku, menatap tempat di mana Zephyr dan mesin kopi tadinya berada. Pelanggan lain terlalu sibuk berteriak panik dan berlarian keluar untuk memperhatikan detail aneh hilangnya sang barista.

"Dia... dia ke mana?" tanya Tukul, matanya sebesar piring kecil.

Rengga menggelengkan kepala, tak bisa berkata-kata. Apakah Zephyr berhasil kabur entah bagaimana? Atau apakah mesin kopi yang korsleting karena kombinasi Geledek++ dan petir alami itu secara tidak sengaja membuka portal ke dimensi lain yang penuh dengan kafein dan bahaya listrik? Tidak ada yang tahu pasti.

## Epilog: Ketenangan (yang Relatif) Kembali

Kota Megapolis perlahan kembali ke rutinitasnya yang biasa-biasa saja dan sedikit membosankan. Patung kuda nil di taman berhenti berputar, meskipun posisinya kini sedikit miring ke kiri secara permanen. TV Pak RT kembali menayangkan sinetron India kesayangannya. Mesin kasir di Murah Meriah Mart kembali mencetak struk normal, meskipun beberapa kasir bersumpah kadang-kadang mesin itu mengeluarkan bunyi bip dengan irama puisi.

Inspektur Rengga secara resmi menutup kasus ini sebagai "Serangkaian Insiden Cuaca Aneh Akibat Kebocoran Gas Rawa Eksotis Langka yang Mempengaruhi Peralatan Elektronik Sensitif". Penjelasan yang cukup masuk akal untuk menenangkan atasannya dan kembali ke kasus favoritnya: mencari Mochi, kucing Persia milik Bu Susi yang hilang (lagi). Namun, ia memutuskan untuk mengurangi konsumsi kopinya untuk sementara waktu.

Profesor Adibusana Leksono, setelah perenungan mendalam (dan beberapa mimpi buruk tentang bebek yang berbicara dalam kode biner), memutuskan bahwa Geledek++ terlalu berbahaya untuk umat manusia, atau setidaknya untuk kewarasannya sendiri. Ia menghapus hampir seluruh kode proyek ambisiusnya itu dari komputernya, hanya menyisakan satu baris komentar sebagai pengingat:

// TODO: Cari tahu cara bikin petir yang bisa nyanyi lagu keroncong dengan nada minor.

Ia kembali ke proyek-proyek yang lebih aman, seperti mencoba mengajari pemanggang rotinya bermain catur (sejauh ini belum berhasil). Dengungan dari apartemennya berkurang drastis, membuat Bu Parmi bisa tidur lebih nyenyak di malam hari, meskipun ia masih sesekali memeriksa radionya dengan curiga setiap kali langit mendung. Kehidupan di Megapolis kembali normal, atau setidaknya, senormal mungkin di kota yang memiliki patung kuda nil berputar dan sejarah singkat iklan petir. Dan di suatu tempat, mungkin di dimensi lain atau mungkin hanya bersembunyi di pinggiran kota, pertanyaan tentang nasib Zephyr Lazuardi dan mesin kopi teleportasinya tetap menggantung di udara, seperti aroma samar popcorn karamel setelah badai.

---

**Illustration:** "An eccentric, disheveled scientist (Professor Adibusana Leksono) in a cluttered apartment filled with wires and strange antennas, looking shocked as a nearby modified satellite dish antenna emits comical purple sparks and a nearby radio simultaneously broadcasts realistic duck quacking sounds (represented by musical notes shaped like ducks). Outside the window, a tiny, polite blue lightning bolt strikes a lamppost. The scene should feel absurd, slightly chaotic, and humorous in a quirky, technological way. Use a style reminiscent of humorous sci-fi book covers."
