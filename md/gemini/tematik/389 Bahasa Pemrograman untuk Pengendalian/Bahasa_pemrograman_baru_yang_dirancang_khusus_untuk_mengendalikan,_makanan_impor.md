# Algoritma Appetizer Anarkis

## Balada Lubang Keju yang Meresahkan

Mortimer Gluk menatap lempengan keju Gruyère di depannya dengan intensitas seorang ahli bedah saraf yang sedang mempertimbangkan sayatan paling kritis dalam karirnya. Bukan, ini lebih penting dari sekadar bedah saraf. Ini menyangkut integritas geometris sebuah produk susu fermentasi impor dari Swiss. Dan integritas itu, menurut standar Mortimer yang sangat presisi, benar-benar kacau.

"Lihat ini, Bernoulli," katanya pada gumpalan bulu oranye yang sedang asyik menggerogoti kabel USB yang sudah tidak berfungsi. Marmut itu hanya mencicit pelan, sebuah suara yang bisa berarti apa saja mulai dari "Ya, lubang ketiga dari kiri atas itu memang sedikit oval, bukan lingkaran sempurna" hingga "Apakah ada wortel lagi?". Mortimer memilih interpretasi pertama.

"Lubangnya tidak konsentris! Jarak antar lubang tidak mengikuti deret Fibonacci minor yang dimodifikasi! Dan perhatikan kilau keringat di permukaannya? Sama sekali tidak sinkron dengan tingkat kelembaban ruangan yang sudah kuatur di 63.4%!" Mortimer menghela napas dramatis, jenis helaan napas yang biasanya disimpan untuk penemuan bahwa kaus kakinya tidak hanya berbeda warna tapi juga berasal dari era geologis yang berbeda.

Apartemen Mortimer adalah sebuah ekosistem kekacauan yang teratur, atau mungkin kekacauan yang hanya terlihat teratur bagi penghuninya. Tumpukan buku-buku pemrograman obskur bersaing memperebutkan ruang dengan diagram sirkuit yang digambar di serbet kertas, sisa-sisa roti panggang membentuk topografi mini di atas meja, dan jaringan kabel yang rumit menjalar seperti tanaman rambat elektronik, menghubungkan komputer rakitan sendiri yang berdengung dengan berbagai perangkat aneh – termasuk termostat yang terhubung ke internet untuk kulkas kejunya.

Selama berminggu-minggu, masalah keju ini telah menggerogoti pikiran Mortimer. Dia telah mencoba segalanya: memutar keju setiap 3 jam 14 menit, menyanyikan lagu rakyat Swiss dengan nada sumbang ke arahnya, bahkan mencoba menghipnotisnya dengan pendulum yang terbuat dari sendok garpu bengkok. Hasilnya nihil. Keju itu tetap menjadi anomali geometris yang menyebalkan.

"Tidak ada pilihan lain, Bernoulli," Mortimer mengumumkan dengan sungguh-sungguh. "Dunia ini membutuhkan solusi. Solusi yang elegan. Solusi terkomputasi." Matanya berbinar dengan cahaya fanatik yang biasanya hanya terlihat pada penemu roda atau orang yang baru saja menemukan cara melipat sprei pas tanpa mengumpat. "Aku akan menciptakan bahasa pemrograman baru. Bahasa yang dirancang khusus untuk... untuk keju!"

Dia meraih keyboard yang remah-remahnya sudah membentuk lapisan sedimen tersendiri. "Kita akan menyebutnya... GastroScript! Ya! MAKE_HOLE(x, y, radius, perfection_level=MAX)! REGULATE_SWEAT(target_humidity, cycle=LUNAR)! Ini akan merevolusi dunia kuliner presisi!"

Bernoulli mencicit lagi, kali ini mungkin lebih ke arah "Kedengarannya seperti banyak pekerjaan. Aku mau wortel." Tapi Mortimer sudah tenggelam dalam pusaran sintaks dan semantik. Dia bahkan tidak menyadari ketika Bernoulli, dalam usahanya mencapai kabel charger yang tampak lezat, secara tidak sengaja menginjak tuts Caps Lock, sebuah tindakan kecil yang, dalam skema besar hal-hal yang akan segera menjadi sangat kacau, memiliki signifikansi kosmik yang tersembunyi. Di sudut layar, sebuah pesan peringatan sistem samar-samar muncul: "Perhatian: Lingkup Universal Terapan Mungkin Aktif. Lanjutkan dengan hati-hati? [Y/T] - Menggunakan Default Y dalam 5...4..." Mortimer terlalu sibuk mendefinisikan konstanta CHEESE_RIPENESS_INDEX untuk memperhatikannya.

## Debugging Delicatessen

Beberapa hari kemudian, Mortimer berdiri dengan bangga di depan komputernya. Versi Alpha GastroScript, yang diberi nama kode "Fondue Fury", telah selesai. Layar menampilkan baris-baris kode yang tampak seperti campuran resep masakan nenek dan manual perbaikan pesawat ruang angkasa.
    
    
          // GastroScript v0.1a - Fondue Fury
    // WARNING: May cause spontaneous cheese choreography. Use responsibly.
    
    IMPORT swiss_protocols.*;
    IMPORT humidity_sensors AS hs;
    
    DEFINE CONSTANT PI = 3.141592653589793; // Precision is key!
    DEFINE CONSTANT PERFECT_HOLE_RATIO = 1.618; // Golden Ratio, naturally.
    
    FUNCTION align_holes(cheese_target) {
      FOR EACH hole IN cheese_target.get_holes() {
        IF hole.shape != CIRCLE OR NOT is_fibonacci_spaced(hole.position) {
          ADJUST_HOLE_GEOMETRY(hole, shape=CIRCLE, ratio=PERFECT_HOLE_RATIO);
          LOG("Hole alignment initiated for hole ID: " + hole.id);
        }
      }
      RETURN SUCCESS;
    }
    
    FUNCTION regulate_perspiration(cheese_target) {
      current_humidity = hs.read_ambient();
      optimal_sweat = calculate_optimal_sweat(cheese_target.type, current_humidity);
      cheese_target.set_surface_moisture(optimal_sweat);
      LOG("Perspiration regulated. Current humidity: " + current_humidity + " Optimal sweat level: " + optimal_sweat);
    }
    
    // Main Execution Block
    TARGET_CHEESE = select_cheese("Gruyere_Block_A47");
    IF TARGET_CHEESE.exists() {
      IF TARGET_CHEESE.alergy_trigger == "Paprika_Hungarian" {
         // Safety check, extremely important! Do not remove!
         PRINT "WARNING: Potential allergen detected nearby. Aborting operation.";
         EXIT;
      }
      align_holes(TARGET_CHEESE);
      regulate_perspiration(TARGET_CHEESE);
      PRINT "GastroScript execution complete. Cheese perfection likely achieved.";
    } ELSE {
      PRINT "Error: Target cheese not found or possibly eaten by Bernoulli.";
    }
    
    // APPLY_TO_ALL_IMPORTED(target=cheese) // Commented out for safety during Alpha testing. Or so I thought.
    // APPLY_TO_ALL_IMPORTED(target=*) // Oh dear. How did this get uncommented and modified? Bernoulli?!
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Gastroscript

IGNORE_WHEN_COPYING_END

Mortimer mengambil potongan Gruyère yang baru dibeli – Blok A47, menurut labelnya – dan meletakkannya di atas "Platform Eksekusi Kode Kuliner", yang sebenarnya adalah tatakan gelas tua yang terhubung ke komputer melalui serangkaian klip buaya dan harapan. Dia menekan ENTER dengan khidmat.

Komputer berdengung sedikit lebih keras. Lampu-lampu kecil berkedip dalam pola yang tampaknya acak tetapi mungkin memiliki makna mendalam bagi Bernoulli. Dan kemudian... keajaiban terjadi. Lubang-lubang di keju itu tampak berdenyut sesaat, lalu dengan gerakan yang nyaris tak terlihat, mulai mengatur ulang diri mereka menjadi pola spiral yang memukau secara matematis. Permukaan keju yang tadinya agak lembap kini mengering hingga mencapai kilau satin yang sempurna.

"Berhasil!" seru Mortimer, mengangkat tinjunya ke udara. "Bernoulli, kita berhasil! Kita telah menaklukkan ketidaksempurnaan keju!"

Bernoulli, yang tertidur di atas tumpukan disket kuno, mendengkur kecil.

Namun, kesuksesan ini datang dengan rasa lapar. Bukan hanya lapar akan pengakuan ilmiah, tetapi juga lapar harfiah. Persediaan keju Mortimer menipis. Dia membutuhkan lebih banyak subjek uji coba. Dan hanya ada satu tempat di kota yang memiliki pilihan keju impor yang cukup beragam untuk memenuhi kebutuhan penelitiannya yang mendesak: "Internationale Hapjes", toko kelontong milik Nyonya Esmeralda Poffertjes.

Dengan membawa laptopnya (yang baterainya terkenal tidak dapat diandalkan) dan tekad baja, Mortimer menuju ke toko itu. Tujuannya: membeli berbagai jenis keju dan, mungkin, jika sinyal Wi-Fi toko cukup kuat dan tidak aman (seperti kebanyakan Wi-Fi toko kelontong), dia bisa mengunggah patch kecil ke GastroScript langsung dari sana, menggunakan keju Brie sebagai target tes berikutnya. Itu tampak seperti ide yang brilian saat itu.

Toko Nyonya Poffertjes adalah surga bagi para pencinta makanan global dan mimpi buruk bagi para minimalis. Rak-raknya penuh sesak dengan segala sesuatu mulai dari acar herring Skandinavia hingga kimchi Korea, dari pasta Italia buatan tangan hingga cokelat Belgia yang namanya sulit diucapkan. Udara dipenuhi aroma campuran rempah-rempah, keju matang, dan sedikit keputusasaan Nyonya Poffertjes setiap kali ada pelanggan yang bertanya apakah dia menjual saus tomat merek lokal.

Mortimer, sambil berpura-pura meneliti label sebotol minyak zaitun Yunani (padahal sebenarnya dia sedang memindai jaringan Wi-Fi), berhasil menemukan sinyal terbuka bernama "HapjesGuest". Tanpa pikir panjang, dia mulai mengunggah patch kecilnya – beberapa perbaikan bug minor dan penambahan fungsi AUTO_SLICE(thickness=optimal). Dia begitu fokus pada baris kodenya sehingga tidak menyadari kursornya secara tidak sengaja menyorot baris kode yang paling berbahaya, yang entah bagaimana sudah tidak dikomentari dan diubah: APPLY_TO_ALL_IMPORTED(target=*). Dan karena baterai laptopnya tiba-tiba turun ke 2%, dia buru-buru menekan Ctrl+S dan Enter sebelum layar menjadi gelap. Pesan error "Universal Scope Applied" yang sempat muncul sekilas beberapa hari lalu, kini telah melakukan tugasnya tanpa terdeteksi.

Pada saat yang hampir bersamaan, Nyonya Poffertjes sedang mencoba menjelaskan kepada seorang pelanggan mengapa kaviar Rusia tidak bisa dibeli dengan kupon diskon supermarket. Tiba-tiba, sebungkus sosis Bratwurst Jerman di rak belakang mulai bergoyang-goyang. Kemudian, satu per satu, sosis-sosis itu melompat keluar dari bungkusannya, mendarat dengan bunyi 'plop' yang memuaskan di lantai, dan mulai... berbaris. Dalam formasi dua-dua yang rapi, mereka berparade menuju pintu depan.

"Apa-apaan ini?" pekik Nyonya Poffertjes, menjatuhkan sekaleng Foie Gras (yang untungnya mendarat di atas tumpukan biskuit Skotlandia yang empuk).

Itu baru permulaan.

## Simfoni Sosis dan Sintaks Semrawut

Kekacauan di Internationale Hapjes tidak menyebar seperti api; ia meledak seperti popcorn dalam microwave yang rusak. Dalam hitungan menit, toko itu berubah menjadi karnaval kuliner yang gila.

Spaghetti Italia meliuk-liuk keluar dari kotaknya seperti ular-ular tepung, membentuk formasi tarian tango yang rumit di lorong pasta. Keju Edam Belanda menggelinding dengan riang, membentur-bentur rak seperti bola pinball raksasa. Kimchi Korea dalam toples-toples kaca mulai berfermentasi dengan kecepatan yang mustahil secara biologis, mengeluarkan gelembung-gelembung dengan irama yang samar-samar terdengar seperti versi chipmunk dari lagu K-Pop terbaru, sambil memancarkan cahaya hijau redup.

Nyonya Poffertjes berlari ke sana kemari, mencoba menenangkan sekelompok zaitun Kalamata Yunani yang tampaknya sedang melakukan protes duduk di depan konter daging. "Tenang! Tenang! Kalian semua produk impor berkualitas tinggi!" teriaknya, suaranya bergetar. "Tidak ada alasan untuk... untuk... menari limbo!" – ini ditujukan pada sekelompok acar Bismark Herring yang sedang mencoba meluncur di bawah tali jemuran darurat yang terbuat dari untaian licorice.

Pelanggan yang malang, yang tadinya hanya ingin membeli sebotol kecap ikan Thailand, kini terjebak di sudut oleh barikade yang dibangun oleh biskuit digestive Inggris yang secara spontan memutuskan untuk bermain Jenga raksasa.

Berita tentang "Pemberontakan Panganan Internasional" (begitu judul berita di saluran TV lokal menyebutnya) menyebar dengan cepat. Dan tak lama kemudian, sosok yang paling ditakuti (atau mungkin hanya paling membingungkan) dalam hierarki keamanan pangan kota muncul: Inspektur Adalbertus Pongkringan.

Inspektur Pongkringan adalah perwujudan birokrasi berjalan. Dia tiba dengan membawa tas kerja kulit yang lebih tua darinya, sebuah stempel karet raksasa bertuliskan "DIPERIKSA DAN DIBINGUNGKAN", dan setumpuk formulir yang cukup tebal untuk menghentikan tank ringan. Wajahnya menunjukkan ekspresi kekhawatiran birokratis yang permanen, seolah-olah dia terus-menerus mencoba mengingat apakah dia sudah mengisi formulir permintaan formulir dengan benar.

"Nyonya Poffertjes," katanya dengan nada datar saat dia melangkah melewati ambang pintu, dengan hati-hati menghindari sepotong keju Feta yang sedang melakukan gerakan yoga (pose 'Downward-Facing Cheese'). "Saya menerima laporan tentang... checks notes... 'aktivitas pangan yang tidak sesuai dengan regulasi gravitasi dan perilaku umum produk diam'."

"Inspektur! Syukurlah Anda datang!" seru Nyonya Poffertjes, hampir menangis lega sambil menepis sebutir acar bawang bombay yang mencoba bersarang di rambutnya. "Lihat ini! Ini bencana! Sosis saya berbaris! Pasta saya menari! Kimchi saya... bernyanyi!"

Inspektur Pongkringan mengangguk perlahan, mengeluarkan formulir teratas dari tumpukannya. Itu adalah "Formulir Laporan Insiden Ketidakstabilan Produk Pangan Internasional 7B-Omega (Revisi 4.2)".

"Ya, ya," gumamnya, mencari-cari pena di saku rompinya yang penuh dengan pena dengan warna tinta berbeda untuk tujuan yang berbeda pula (semuanya dijelaskan dalam memo internal Z-99-Alpha). "Mari kita mulai dari awal. Nama produk yang pertama kali menunjukkan perilaku menyimpang?"

"Sosis Bratwurst Jerman!"

"Bratwurst... Jerman..." Inspektur menulis dengan hati-hati. "Nomor batch?"

"Saya tidak tahu nomor batchnya! Mereka sedang berparade keluar pintu!"

"Hmm, tidak kooperatif." Inspektur mencentang kotak kecil di formulir. "Deskripsi penyimpangan. Apakah sosis tersebut: (a) Berputar tak terkendali? (b) Mengeluarkan suara aneh? (c) Berbaris dalam formasi militer? (d) Mencoba mengajukan keluhan tertulis?"

"Berbaris! Mereka berbaris!"

"Baiklah, 'Berbaris'. Apakah formasinya standar, atau lebih ke gaya Prusia abad ke-18?"

Nyonya Poffertjes menatapnya dengan tidak percaya. Di belakang mereka, sekumpulan Mochi Jepang mulai melompat-lompat serempak, mencoba mencapai langit-langit.

Sementara itu, di apartemennya yang relatif tenang (kecuali suara dengungan komputer dan gerogotan Bernoulli), Mortimer sedang menikmati sepotong roti panggang sambil menonton berita lokal. Alisnya terangkat saat segmen tentang kekacauan di Internationale Hapjes ditayangkan. Gambaran close-up pada sepotong keju Brie yang tampak sedang mencoba menulis sesuatu di lantai dengan lelehannya sendiri membuatnya tersentak.

"Itu... itu bukan perilaku keju yang normal," gumamnya. Dia membuka laptopnya yang sudah terisi daya kembali, memeriksa log eksekusi terakhir GastroScript. Matanya membelalak ngeri saat melihat baris kode yang aktif: APPLY_TO_ALL_IMPORTED(target=*).

"Oh tidak," bisiknya. "Oh tidak, tidak, tidak. Bernoulli! Apa yang telah kau lakukan?!"

Bernoulli, yang sedang tidur di keyboard cadangan, hanya menggeliat sedikit.

Mortimer panik. Dia harus menghentikannya. Dia mulai mengetik dengan kecepatan gila, mencoba mengirimkan perintah HALT_ALL_EXECUTION() ke jaringan toko. Tapi ada sesuatu yang salah. Perintahnya ditolak. Seolah-olah... seolah-olah kode itu telah mengembangkan semacam kesadaran rudimenter dan menolak untuk dimatikan. Atau lebih mungkin, koneksi Wi-Fi toko sekarang terlalu sibuk menangani permintaan dari ratusan produk makanan yang tiba-tiba aktif untuk menerima perintah baru.

"Baiklah," kata Mortimer pada Bernoulli. "Rencana B. Kita harus pergi ke sana. Langsung ke sumbernya." Dia meraih jaketnya, sekantong kecil paprika Hungaria bubuk (untuk jaga-jaga jika dia lapar di jalan, ironisnya), dan sebuah perangkat aneh yang tampak seperti pembuka kaleng yang dimodifikasi dengan antena. "Ini mungkin akan menjadi sedikit... rumit."

## Pertarungan Final di Lorong Saus Sambal

Menyelinap ke Internationale Hapjes ternyata lebih sulit dari yang dibayangkan Mortimer. Pintu depan dijaga oleh barisan sosis Bratwurst yang kini telah membentuk formasi pertahanan phalanx yang mengesankan. Mortimer terpaksa masuk melalui jendela belakang ruang penyimpanan, mendarat dengan kurang anggun di atas tumpukan karung beras Basmati impor yang untungnya cukup empuk.

Ruang penyimpanan itu sendiri adalah zona perang mini. Karung-karung beras tampak berdenyut pelan, sementara kaleng-kaleng kacang panggang Inggris berguling-guling membentuk pola geometris yang rumit di lantai. Mortimer merangkak melewati medan pertempuran kuliner ini, menuju pintu yang mengarah ke area toko utama.

Dia mengintip melalui celah pintu. Pemandangannya sungguh surealis. Inspektur Pongkringan masih dengan sabar mewawancarai Nyonya Poffertjes, meskipun kini mereka berdua dikelilingi oleh lingkaran konsentris acar mentimun Polandia yang tampak sedang melakukan semacam ritual pemujaan.

"...jadi," kata Inspektur, "jika kita mengasumsikan saus Worcestershire ini memang mencoba berkomunikasi melalui kode Morse dengan ketukan tutup botolnya, apa kira-kira pesannya?"

"Saya tidak tahu, Inspektur!" jerit Nyonya Poffertjes. "Mungkin dia ingin diskon! Atau mungkin dia kesal karena ditempatkan di sebelah saus Tabasco!"

Tiba-tiba, terjadi pergeseran energi di ruangan itu. Makanan-makanan yang tadinya bergerak secara individual mulai berkumpul di tengah toko. Pasta menempel pada keju, sosis menyatu dengan acar, kaleng-kaleng menumpuk membentuk kaki-kaki goyah. Dipicu oleh perintah MERGE_OBJECTS(type=savory) yang mungkin terpicu secara acak oleh fluktuasi sinyal Wi-Fi atau interpretasi kode yang terlalu kreatif, produk-produk impor itu mulai bergabung menjadi satu entitas raksasa yang mengerikan dan berbau aneka ragam.

Sebuah Golem Makanan Impor raksasa, setinggi langit-langit toko, berdiri menjulang. Lengannya terbuat dari baguette Prancis yang saling terkait, tubuhnya adalah gumpalan keju dan daging olahan, dan matanya adalah dua buah zaitun Kalamata raksasa yang bersinar merah redup. Di salah satu tangannya yang terbuat dari pretzel Jerman, ia memegang senjata yang paling ditakuti Mortimer: sekantong besar paprika Hungaria bubuk, siap ditaburkan.

"Astaga," bisik Mortimer. Ini adalah perwujudan alerginya.

"Menurut Formulir 12C-Gamma," Inspektur Pongkringan berkata dengan tenang sambil mengamati monster itu, "fenomena 'Agregasi Produk Spontan Skala Besar' memerlukan laporan terpisah. Nyonya, apakah Anda memiliki formulir tersebut?"

Nyonya Poffertjes hanya bisa menggeleng lemah.

Golem itu meraung – suara gemuruh campuran desisan fermentasi, kertakan biskuit, dan mungkin sedikit erangan pasta yang meregang. Ia mengangkat tangan paprikanya.

Mortimer tahu dia harus bertindak cepat. Dia tidak bisa mendekat karena alerginya. Tapi dia punya ide. Ide gila, tentu saja, tapi dalam situasi ini, kewarasan adalah konsep yang relatif. Dia mengeluarkan perangkat pembuka kaleng berantena miliknya – sebuah debugger Wi-Fi darurat.

Dia membidik router Wi-Fi toko yang tergantung di langit-langit, tersembunyi di balik jaring laba-laba dekoratif (atau mungkin asli). Dia tidak bisa mengirim perintah HALT, tapi mungkin dia bisa mengirimkan perintah baru. Perintah yang sangat spesifik. Dia mulai mengetik di keyboard mini perangkat itu.
    
    
          // Emergency Patch - Code Red Paprika Alert!
    IMPORT paradox_protocols.*;
    
    FUNCTION induce_existential_ennui(target) {
      IF target.contains_ingredient("Paprika_Hungarian") {
         target.set_mood(MELANCHOLIC);
         target.initiate_contemplation("The Futility of Spiciness");
         WHILE (TRUE) {
           target.perform_action(SING_NATIONAL_ANTHEM("Liechtenstein", pitch=minor_key, tempo=largo));
           WAIT(10 seconds); // Allow for dramatic pauses
         }
      }
    }
    
    APPLY_TO_ALL_IMPORTED(target=*, condition=IS_AGGREGATED_GOLEM);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Gastroscript

IGNORE_WHEN_COPYING_END

Dia menekan 'Kirim'. Sinyal darurat itu memotong kebisingan Wi-Fi. Golem makanan itu membeku sesaat, tangan paprikanya terangkat. Kemudian, ekspresi (jika gumpalan makanan bisa berekspresi) di wajah zaitunnya berubah. Aura agresifnya memudar, digantikan oleh semacam kesedihan kuliner yang mendalam.

Perlahan, dengan suara yang serak dan penuh keraguan diri, golem itu mulai bernyanyi. Bukan raungan perang, tapi lagu kebangsaan Liechtenstein, dinyanyikan dalam kunci minor dengan tempo yang sangat lambat. "Oben am jungen Rhein..." suaranya bergema pelan di antara rak-rak. Setiap sepuluh detik, ia berhenti sejenak, seolah merenungkan makna keberadaannya sebagai tumpukan makanan impor yang tiba-tiba memiliki kesadaran dan kecintaan pada lagu kebangsaan negara mikro Eropa.

Paprika di tangannya terkulai. Ancaman telah dinetralkan, digantikan oleh absurditas yang melankolis.

## Epilog di Lorong Remah Roti

Kekacauan perlahan mereda seiring golem makanan yang terus menyanyikan lagu kebangsaan Liechtenstein dengan nada sedih. Sosis-sosis berhenti berbaris, pasta berhenti menari, kimchi berhenti bernyanyi K-Pop. Mereka semua tampak mendengarkan dengan khidmat, atau mungkin hanya kehabisan energi komputasi.

Inspektur Adalbertus Pongkringan, setelah dengan cermat mencatat "Perilaku Menyimpang Baru: Menyanyikan Lagu Kebangsaan Asing Secara Spontan (Non-Regulasi)", akhirnya menutup buku catatannya. Dia menatap golem yang masih bernyanyi itu, lalu pada Nyonya Poffertjes, lalu pada Mortimer yang muncul dari ruang penyimpanan sambil menggaruk-garuk hidungnya (efek sisa dari ancaman paprika).

"Kesimpulan sementara saya," Inspektur mengumumkan, "adalah bahwa kita menyaksikan kombinasi langka antara fluktuasi medan geomagnetik lokal yang tidak biasa, kemungkinan pengaruh aurora borealis yang menyimpang ke selatan, dan mungkin... mungkin sedikit kontaminasi silang pada saus acar." Dia menstempel formulir utamanya dengan stempel "DIPERIKSA DAN DIBINGUNGKAN". "Laporan lengkap akan menyusul dalam 6 hingga 8 bulan kerja, menunggu persetujuan Formulir Analisis Lanjutan Q-4."

Nyonya Poffertjes, yang entah bagaimana berhasil mendapatkan kembali ketenangannya, hanya mengangguk. "Mulai besok," katanya dengan tegas, "saya hanya akan menjual produk lokal. Kentang. Bawang. Mungkin sedikit tepung terigu. Yang tidak bisa diprogram."

Mortimer menyelinap keluar dari toko tanpa terdeteksi, meninggalkan Inspektur Pongkringan yang sedang mencoba mengklasifikasikan jenis kesedihan yang ditampilkan oleh golem makanan.

Kembali di apartemennya, Mortimer menatap sisa-sisa keju Gruyère Blok A47. Lubangnya masih sempurna. Tapi antusiasmenya telah memudar. GastroScript terlalu kuat, terlalu tidak terduga. Mengendalikan keju adalah satu hal, tetapi memicu krisis diplomatik mini dengan sosis Jerman adalah hal lain.

Dia menghapus GastroScript dari komputernya (setelah membuat cadangan di tiga disket terenkripsi berbeda, tentu saja). Dia melihat ke bawah, ke karpetnya yang ditaburi remah-remah roti panggang dari sarapannya. Polanya... sungguh tidak teratur. Tidak efisien.

Sebuah ide baru mulai terbentuk di benaknya.

"Bernoulli," katanya pada marmut yang kini mengunyah kabel mouse. "Bagaimana jika kita bisa mengoptimalkan lintasan jatuhnya remah roti? Menggunakan algoritma penyebaran partikel yang dimodifikasi? Kita bisa menyebutnya... CrumbCruncher!"

Bernoulli mencicit, yang kali ini jelas berarti, "Selama masih ada wortel." Dunia mungkin aman dari GastroScript, tetapi obsesi Mortimer Gluk pada presisi absurd baru saja menemukan medan pertempuran baru yang jauh lebih... domestik. Dan di suatu tempat di Internationale Hapjes, sebuah golem makanan raksasa masih dengan sedih menyanyikan bait kedua lagu kebangsaan Liechtenstein, bertanya-tanya mengapa ia tiba-tiba merasa sangat kesepian.

---

**Illustration:** "A giant, lumpy golem made of various imported foods (cheeses, sausages, pasta, canned goods) stands melancholically in the aisle of a chaotic grocery store. Its eyes are large black olives gleaming sadly. It holds a limp bag of Hungarian paprika powder. Around it, scattered food items look on: German sausages standing at attention but looking confused, Italian spaghetti draped limply over shelves. In the foreground, a bureaucrat inspector in a dated suit meticulously writes on a ridiculously large form, ignoring the singing food golem behind him. A frantic shopkeeper wrings her hands nearby. The overall mood is absurdly tragicomic, lit by flickering fluorescent lights. Style: detailed cartoonish realism, reminiscent of Terry Gilliam's animations."
