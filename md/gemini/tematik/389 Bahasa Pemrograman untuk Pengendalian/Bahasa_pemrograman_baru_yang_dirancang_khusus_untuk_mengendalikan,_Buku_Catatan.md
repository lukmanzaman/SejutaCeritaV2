# Algoritma Aksara Analog

## Pagi yang Produktif (Secara Teoretis)

Pringgodani Sungsang bukanlah tipe orang yang Anda harapkan menemukan solusi elegan untuk masalah kompleks umat manusia. Sejujurnya, masalah kompleks umat manusia jarang sekali menyita perhatiannya, kecuali jika masalah itu secara spesifik menghalangi aksesnya ke kopi panas atau ketenangan relatif yang diperlukan untuk merenungkan mengapa pola awan hari itu sangat mirip dengan kentang tumbuk yang agak gagal. Pagi ini, masalahnya jauh lebih mendesak dan, menurut standarnya, jauh lebih fundamental.

Ia duduk di kursi goyang kesayangannya, sebuah relik peninggalan nenek buyut yang entah bagaimana selamat dari tiga kali pindahan apartemen dan satu insiden kecil melibatkan saus kacang dan teori konspirasi tentang burung merpati. Di tangan kanannya tergenggam cangkir keramik bergambar seekor tapir mengenakan kacamata baca – hadiah ulang tahun dari dirinya sendiri, karena siapa lagi yang cukup mengerti seleranya? Cangkir itu berisi kopi hitam pekat yang suhunya, menurut perhitungan Pringgodani yang selalu presisi dalam hal-hal sepele, berada tepat di ambang batas antara "nikmat menghangatkan jiwa" dan "melenyapkan lapisan lidah secara permanen".

Di pangkuannya tergeletak sebuah buku catatan bersampul kulit imitasi warna cokelat kusam. Buku ini berisi campuran catatan penting (daftar belanjaan yang mayoritas terdiri dari jenis biskuit berbeda), ide-ide brilian yang terlupakan (desain payung yang bisa melipat menjadi topi), dan coretan-coretan abstrak yang mungkin suatu hari nanti akan diakui sebagai karya seni pasca-strukturalis, atau lebih mungkin lagi, hanya akan membingungkan petugas kebersihan apartemennya.

Masalahnya muncul ketika Pringgodani, setelah menyesap kopinya dengan hati-hati, menyadari bahwa ia perlu membalik halaman buku catatan untuk melanjutkan renungannya tentang kemungkinan hubungan simbiosis antara lumut kerak dan gagang pintu. Tangan kanannya jelas sibuk menjaga keseimbangan termal kopi. Tangan kirinya? Nah, tangan kirinya saat itu sedang terlibat dalam perjuangan epik melawan remote AC universal yang baru dibelinya, yang tampaknya lebih tertarik untuk mengubah saluran TV tetangga sebelah daripada menyesuaikan suhu kamarnya sendiri. Remote itu berkedip-kedip dengan lampu LED biru yang menjengkelkan, seolah mengejek ketidakmampuannya menguasai teknologi sederhana.

Ini adalah dilema klasik Pringgodani: terlalu banyak tugas, terlalu sedikit tangan yang tersedia (atau setidaknya, tangan yang tidak sedang memegang cairan panas atau melawan perangkat elektronik yang membangkang). Ia bisa saja meletakkan kopinya, tapi risiko mendingin terlalu cepat sangatlah nyata. Ia bisa saja melepaskan remote AC, tapi itu berarti menyerah pada tirani suhu ruangan yang tidak optimal.

Di tengah pergulatan eksistensial (kata yang untungnya tidak pernah terpikirkan olehnya) inilah sebuah ide mulai terbentuk di benaknya. Ide itu tidak datang seperti kilat di siang bolong, melainkan lebih seperti lumut yang tumbuh perlahan di batu: awalnya samar, lalu semakin jelas, dan akhirnya tak terhindarkan. Bagaimana jika... bagaimana jika buku catatan itu sendiri bisa diperintah? Bagaimana jika ia bisa membalik halamannya sendiri sesuai keinginan Pringgodani, tanpa memerlukan intervensi manual yang merepotkan?

Sebuah senyum tipis – jenis senyum yang biasanya muncul tepat sebelum seseorang menciptakan sesuatu yang sangat brilian atau sangat, sangat bodoh – mulai merekah di wajah Pringgodani Sungsang. Buku Catatan. Dikendalikan oleh Kode. Ya, ini terdengar seperti solusi yang masuk akal. Sangat masuk akal, malah. Jauh lebih masuk akal daripada mencoba bernegosiasi dengan remote AC sialan itu.

## Kelahiran PapyrusScript

Menciptakan bahasa pemrograman dari nol bukanlah tugas yang mudah, terutama jika targetnya adalah objek seanalog buku catatan. Pringgodani, bagaimanapun, bukanlah orang yang mudah menyerah pada tantangan yang ia ciptakan sendiri. Ia mengunci diri di apartemennya, yang kini lebih mirip laboratorium alkemis gila daripada tempat tinggal. Tumpukan buku catatan berbagai ukuran dan warna menjulang seperti pegunungan mini di setiap sudut. Kabel-kabel menjalar seperti tanaman rambat logam, menghubungkan laptop tuanya ke serangkaian sensor aneh yang ditempelkan pada buku catatan uji coba dengan selotip dan harapan.

Ia menamai proyek ambisiusnya: PapyrusScript. Nama itu terdengar cukup kuno dan cukup canggih untuk memuaskan selera ironinya. Proses pengembangannya adalah sebuah simfoni kekacauan teratur. Pringgodani begadang berhari-hari, hanya ditemani sisa-sisa kopi kemarin yang dipanaskan ulang (proses yang ia sebut "ekstraksi kafein sekunder") dan suara dengungan samar dari komputernya. Sintaks PapyrusScript tidak didasarkan pada logika biner atau struktur data konvensional. Sebaliknya, ia terinspirasi oleh pola serat pada halaman kertas, aroma khas lem penjilid buku, dan bahkan cara halaman berkerut saat terkena kelembapan.

Hasilnya adalah bahasa yang aneh namun, secara ajaib, berfungsi. Perintah-perintahnya terdengar seperti puisi surealis yang ditulis oleh seorang pustakawan yang terlalu banyak minum teh kamomil:
    
    
          DECLARE Notebook 'Lembrança Senja' AS Entity_Bound_By_Glue_And_Regret;
    IDENTIFY Notebook.'Lembrança Senja'.Cover.Material WITH Texture: faux_leather_slightly_peeling;
    BIND Notebook.'Lembrança Senja'.Page[current] TO Variable: lembaran_ini;
    
    FUNCTION TurnPage (PageObject page, Direction dir, Speed spd, SoundEffect sfx) {
        IF dir == next THEN
            APPLY_FORCE(page.corner.top_right, vector: diagonal_up_gentle);
            WAIT UNTIL page.angle > 45_degrees;
            APPLY_FORCE(page.spine_proximity_zone, vector: smooth_arc_left);
            PLAY_SOUND(sfx.crisp_yet_gentle);
        ELSE IF dir == previous THEN
            // Logika serupa tapi lebih rumit karena melibatkan gravitasi dan sedikit keberuntungan
            // ... kode ini masih dalam tahap beta, kadang halamannya malah sobek ...
        END IF
    }
    
    EXECUTE TurnPage(lembaran_ini, direction: next, speed: leisurely, sound_effect: crisp_yet_gentle);
    
    FUNCTION WriteText (String text, Style stl, InkColor clr) {
        // Membutuhkan pena khusus yang terhubung via Bluetooth dan sedikit sihir
        FOR EACH character IN text DO
            MOVE_PEN_TO(character.start_position, style: stl);
            DRAW_STROKES(character.shape, ink_flow: clr.intensity);
        END FOR
    }
    
    // Contoh penggunaan:
    // EXECUTE WriteText("Jangan lupa beli biskuit jahe!", style: slightly_panicked_scrawl, color: blue_faded);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Papyrus

IGNORE_WHEN_COPYING_END

Di tengah euforia penemuan ini, Pringgodani menambahkan beberapa fitur eksperimental. Salah satunya adalah sensitivitas PapyrusScript terhadap jenis kertas. Kertas berkualitas tinggi merespons dengan patuh, sementara kertas daur ulang murahan, terutama yang memiliki kandungan lignin tinggi, cenderung menunjukkan apa yang Pringgodani sebut sebagai "keengganan struktural" – kadang-kadang menolak perintah atau bahkan melakukan hal-hal aneh seperti melipat sudutnya sendiri tanpa instruksi. Detail ini ia catat di halaman 237 buku catatannya sendiri (yang untungnya berkualitas baik), di bawah judul "Anomali Serat Pemberontak", lalu segera melupakannya karena teralihkan oleh ide untuk membuat perintah yang bisa melipat halaman menjadi bentuk origami.

Ia berhasil membuat perintah FOLD_INTO_SHAPE, meskipun hasilnya masih jauh dari sempurna. Perintah FOLD_INTO_SHAPE(target: paper_crane, mood: calm_and_centered); biasanya menghasilkan sesuatu yang lebih mirip kepiting yang sedang sakit perut. Versi lain, FOLD_INTO_SHAPE(target: paper_crane, mood: slightly_irritated);, yang ia buat saat frustrasi karena kopinya habis, cenderung menghasilkan lipatan yang lebih tajam dan agresif. Ia menandainya sebagai bug yang perlu diperbaiki nanti, lalu kembali fokus pada fungsi intinya: membalik halaman tanpa menggunakan tangan. Bagaimanapun, itu adalah tujuan awalnya.

## Investor dari Negeri Antah Berantah (atau Hanya Kebosanan)

Kabar tentang penemuan Pringgodani menyebar bukan melalui jurnal ilmiah atau konferensi teknologi, melainkan melalui jalur gosip yang berkelok-kelok dan tidak dapat diandalkan, yang entah bagaimana berakhir di telinga Nyonya Renjana Keluk. Nyonya Renjana adalah tipe sosialita yang kekayaannya begitu besar hingga ia telah mencoba semua hobi konvensional – mulai dari mengoleksi sendok teh perak dari era Victoria hingga membiayai ekspedisi mencari ubur-ubur bernyanyi di Palung Mariana. Kini, ia sedang dalam fase mencari "sesuatu yang benar-benar baru, yang menggetarkan jiwa analog dalam dunia digital yang membosankan ini."

Ketika agen pencari bakat anehnya (seorang pria bernama Guntur Gemetar yang spesialisasinya adalah menemukan orang-orang dengan obsesi ganjil) menyebutkan tentang seorang pria yang menciptakan bahasa pemrograman untuk mengendalikan buku catatan, Nyonya Renjana langsung tertarik. Ini terdengar persis seperti jenis keanehan eksklusif yang ia cari.

Kunjungannya ke apartemen Pringgodani adalah benturan dua alam semesta. Nyonya Renjana, dengan gaun sutra berwarna matahari terbenam dan perhiasan yang berkilauan samar di bawah cahaya lampu neon Pringgodani yang berkedip-kedip, tampak seperti makhluk dari dimensi lain di tengah tumpukan buku dan kabel.

"Tuan Sungsang," sapanya dengan suara merdu yang terdengar seperti lonceng angin perak, "Saya dengar Anda sedang merevolusi... eh... interaksi kertas?"

Pringgodani, yang sedang mencoba menjelaskan kepada sensor geraknya mengapa menganggap lalat buah sebagai input perintah adalah ide buruk, hanya mengangguk bingung. "PapyrusScript," gumamnya. "Untuk efisiensi manual personal."

"Luar biasa! Puitis sekali!" seru Nyonya Renjana, matanya berkeliling ruangan, lebih tertarik pada estetika kekacauan daripada penjelasan teknis Pringgodani tentang loop kontrol PID untuk torsi pembalik halaman. "Saya melihat potensi besar di sini. Bukan sebagai produk massal, tentu saja, tapi sebagai... seni performa! Bayangkan, Tuan Sungsang, sebuah instalasi di galeri ternama! Buku-buku catatan menari mengikuti irama algoritma Anda! Sebuah simfoni selulosa siber!"

Pringgodani tidak begitu mengerti apa itu simfoni selulosa siber, tapi kata "dana" yang diselipkan Nyonya Renjana di antara deskripsi antusiasnya tentang "dialog antara kode dan serat" menarik perhatiannya. Ia selalu membutuhkan lebih banyak dana untuk membeli jenis kertas yang lebih baik dan mungkin kopi yang tidak perlu diekstraksi sekunder.

"Jadi, Anda ingin mendanai demo?" tanya Pringgodani, mencoba terdengar profesional meskipun kemejanya ternoda sesuatu yang mungkin bekas tinta atau selai.

"Tentu saja, Sayang!" jawab Nyonya Renjana, menepuk lengan Pringgodani dengan jemari lentiknya yang berhias cincin zamrud seukuran buah zaitun. "Kita akan buat pertunjukan yang spektakuler! Seluruh kota akan membicarakannya!"

Fokus pembicaraan pun bergeser. Pringgodani mulai membayangkan laboratorium yang lebih baik, mungkin dengan kursi yang tidak berderit. Nyonya Renjana membayangkan pesta pembukaan galeri yang megah. Tak satu pun dari mereka menyadari bahwa ketertarikan Nyonya Renjana mungkin bukan hanya soal kebosanan atau apresiasi seni yang eksentrik. Di suatu tempat, di balik layar kemewahan dan antusiasme palsu, sebuah agenda lain mungkin sedang berjalan.

## Hantu dari Menara Gading Kertas

Tidak semua orang terkesan dengan prospek buku catatan yang bisa membalik halaman sendiri. Di koridor berkarpet tebal dan berbau desinfektan di Institut Teknologi Tulis Ulang (ITTA), Doktor Klembak Menyan mendengus jijik saat membaca artikel daring samar tentang "Inovator Lokal Ciptakan Antarmuka Analog-Digital Revolusioner". Doktor Klembak adalah perwujudan akademisi kaku: berkacamata tebal, selalu membawa setumpuk jurnal peer-review, dan memandang rendah apa pun yang tidak melibatkan setidaknya tiga akronim teknis dan satu persamaan diferensial parsial.

Ia sudah lama menganggap Pringgodani Sungsang sebagai rival tidak resmi – seorang amatir eksentrik yang ide-ide liarnya entah bagaimana selalu berhasil mendapatkan perhatian media lokal yang haus akan berita aneh. PapyrusScript, bagi Doktor Klembak, adalah puncak dari penghinaan.

"Mengendalikan buku catatan?" cibirnya pada Dr. Larasati Pualam, kolega di departemen Sejarah Antarmuka Haptik. "Ini kemunduran! Kita berjuang untuk masa depan digital murni, tanpa kertas, tanpa noda tinta, tanpa risiko terpotong kertas! Dan dia malah membuat buku catatan lebih... merepotkan?"

Dr. Larasati hanya mengangkat bahu. "Mungkin ada pasarnya, Klembak. Nostalgia, atau... orang yang tangannya penuh kopi?"

"Omong kosong!" bentak Klembak. "Ini penghinaan terhadap kemajuan! Pemborosan sumber daya kertas yang berharga! Saya tidak akan membiarkan kebodohan ini dipamerkan sebagai inovasi. Terutama tidak dengan dana dari sosialita yang jelas-jelas tidak mengerti bedanya bit dan bubur kertas!"

Pertemuan tak sengaja antara Klembak dan Pringgodani di sebuah kafe beberapa hari kemudian berlangsung dingin. Pringgodani sedang asyik mengetik di laptopnya, mencoba men-debug perintah WRITE agar bisa memesan "Kopi Hitam, tanpa gula, jangan terlalu panas, cangkirnya yang gambar tapir kalau ada" langsung ke sistem kasir melalui PapyrusScript yang ia hubungkan (dengan sangat tidak aman) ke Wi-Fi kafe.

"Sungsang," sapa Klembak dengan nada yang bisa membekukan espresso. "Saya dengar Anda bermain-main dengan alat tulis lagi."

"Doktor Menyan," balas Pringgodani tanpa mengalihkan pandangan dari layar. "Sedang berusaha membuat pemesanan kopi lebih efisien. Perintah REQUEST_TAPIR_MUG sepertinya menyebabkan buffer overflow di sistem inventaris mereka."

"Betapa... berguna," sindir Klembak. "Sementara dunia bergerak menuju komputasi kuantum dan antarmuka neural, Anda terjebak di era Gutenberg, tapi dengan bug." Ia mencondongkan tubuhnya. "Saya dengar Anda akan melakukan demo besar? Dengan Nyonya Keluk? Jangan mempermalukan komunitas ilmiah lokal, Sungsang. Pastikan mainan kertas Anda itu setidaknya tidak terbakar."

"PapyrusScript stabil," kata Pringgodani defensif, meskipun ia baru saja melihat pesan error Error 503: Caffeine Request Timeout. "Dan ini bukan mainan. Ini... eksplorasi interaksi."

"Eksplorasi menuju jalan buntu," desis Klembak sebelum berbalik dan pergi, meninggalkan Pringgodani dengan kopinya yang (akhirnya muncul, di cangkir polos) dan perasaan tidak enak yang samar. Doktor Klembak jelas tidak akan tinggal diam.

## Persiapan Menuju Kekacauan Terstruktur

Hari-hari menjelang demo "Simfoni Selulosa Siber" adalah pusaran aktivitas yang aneh. Pringgodani, didorong oleh aliran dana awal dari Nyonya Renjana (yang cukup untuk membeli beberapa rim kertas berkualitas tinggi dan sekotak donat), bekerja tanpa lelah di apartemennya. Ia menghabiskan waktu berjam-jam untuk memilih buku catatan yang 'tepat' untuk demo utama. Ia ingat catatannya tentang "Anomali Serat Pemberontak" dan dengan hati-hati menyingkirkan semua buku catatan berbahan kertas daur ulang murahan yang mungkin ia miliki. Ia memilih sebuah buku catatan bersampul linen biru tua yang elegan, dengan halaman berwarna krem lembut yang terasa 'kooperatif' saat disentuh.

Ia juga mencoba menyempurnakan perintah FOLD_INTO_SHAPE. Setelah beberapa kali gagal (termasuk satu insiden di mana halaman melipat dirinya menjadi sesuatu yang mirip topi ulang tahun penyok), ia berhasil membuat origami bangau yang setidaknya bisa dikenali sebagai burung, meskipun sayapnya sedikit tidak simetris. Perintah FOLD_INTO_SHAPE(target: paper_crane, mood: slightly_irritated); tetap ada di kode, ditandai dengan komentar // TODO: Hapus ini sebelum demo? Atau mungkin berguna untuk efek dramatis?. Pringgodani, dalam kelelahannya, memutuskan untuk membiarkannya saja untuk saat ini.

Sementara itu, Nyonya Renjana sibuk dengan aspek 'penting' lainnya: merancang undangan berlapis emas tipis, memilih katering yang menyajikan canapé berbentuk buku mini, dan memastikan pencahayaan galeri seni yang disewanya cukup dramatis untuk menonjolkan "dialog puitis antara silikon dan selulosa". Galeri yang dipilih adalah ruang putih minimalis yang luas, jenis tempat di mana satu titik debu saja bisa dianggap sebagai pernyataan artistik.

Di sisi lain kota, Doktor Klembak Menyan tidak tinggal diam. Ia terlihat oleh seorang mahasiswa pascasarjana yang kebetulan sedang membeli spidol permanen, sedang berada di sebuah toko alat tulis diskon di pinggiran kota. Saksi mata tersebut melaporkan (dengan sedikit kebingungan) bahwa Doktor Klembak, seorang yang biasanya hanya terlihat di lingkungan kampus atau konferensi ilmiah, tampak sedang membeli setumpuk buku catatan murah dengan sampul karton bergambar karakter kartun yang kualitas cetaknya meragukan – salah satunya menampilkan gambar anak itik yang terlihat sangat, sangat marah. Apa yang direncanakan oleh sang akademisi kaku dengan alat tulis berkualitas rendah itu masih menjadi misteri.

## Simfoni Selulosa Siber: Babak Pertama

Malam demo tiba. Galeri seni itu penuh sesak, bukan dengan penggemar teknologi atau pustakawan, melainkan dengan kerumunan sosialita yang sama bingungnya dengan Pringgodani, beberapa kritikus seni yang tampak skeptis, dan segelintir akademisi dari ITTA yang jelas-jelas datang karena diundang (atau mungkin diperintahkan) oleh Doktor Klembak, yang berdiri di sudut ruangan dengan ekspresi masam seperti baru saja dipaksa menelan kamus.

Di tengah ruangan, di atas sebuah podium putih steril, Pringgodani berdiri di depan laptopnya. Di sampingnya, diletakkan dengan hati-hati, adalah buku catatan bersampul linen biru tua yang telah ia pilih. Sensor-sensor kecil terhubung ke sampul dan beberapa halaman pertama, kabel-kabel tipis mengular ke laptopnya.

Nyonya Renjana memberikan kata sambutan yang berbunga-bunga tentang "perkawinan antara tradisi dan teknologi" dan "tarian halus algoritma di atas kanvas kertas", yang sebagian besar disambut dengan tatapan kosong oleh penonton, kecuali tepuk tangan sopan di akhir.

Lalu, Pringgodani memulai. Dengan sedikit gugup, ia mengetikkan perintah pertama.

EXECUTE TurnPage(lembaran_ini, direction: next, speed: leisurely, sound_effect: crisp_yet_gentle);

Keheningan melanda ruangan saat halaman pertama buku catatan itu terangkat perlahan, melengkung anggun di udara, lalu jatuh dengan lembut ke sisi kiri, mengeluarkan suara gemerisik halus yang persis seperti yang diinginkan. Ada helaan napas kolektif dari penonton, campuran antara kekaguman dan kebingungan.

Pringgodani sedikit lebih percaya diri. Ia mengetik lagi.

EXECUTE WriteText("Halo Dunia Kertas!", style: elegant_script, color: deep_indigo);

Sebuah pena khusus yang terpasang pada lengan robotik kecil di samping buku catatan mulai bergerak, menari di atas halaman, menuliskan kalimat itu dengan gaya tulisan tangan yang indah.

Semuanya berjalan lancar. Nyonya Renjana bertepuk tangan dengan anggun dari barisan depan. Bahkan beberapa akademisi tampak sedikit terkesan, atau setidaknya kurang masam dari sebelumnya. Hanya Doktor Klembak yang masih mencibir di sudut, seolah menunggu sesuatu yang tak terhindarkan terjadi. Pringgodani mulai merasa sedikit lega. Mungkin ini akan berhasil.

## Intermezzo: Sebuah Bisikan dari Serat Kayu

Pada titik ini, penting untuk berhenti sejenak dan mempertimbangkan perspektif buku catatan itu sendiri. Bukan berarti buku catatan memiliki kesadaran seperti Anda atau saya (meskipun siapa yang benar-benar tahu apa yang terjadi di tingkat selulosa ketika tidak ada yang melihat?), tetapi lebih pada gagasan bahwa objek yang telah menyerap begitu banyak pemikiran, rahasia, daftar belanjaan, dan coretan eksistensial selama berabad-abad mungkin memiliki semacam... resonansi.

Sejarah buku catatan adalah sejarah peradaban dalam bentuk mini. Dari loh tanah liat Sumeria hingga gulungan papirus Mesir, dari kodeks perkamen abad pertengahan hingga Moleskine hipster modern, mereka adalah wadah diam bagi ide, mimpi, dan pengingat untuk membeli susu. Mereka telah menyaksikan perang, revolusi, penemuan besar, dan resep kue yang gagal total.

Dan sekarang, datanglah PapyrusScript, sebuah upaya untuk mendikte perilaku mereka, untuk mengubah tindakan membalik halaman yang khusyuk menjadi sekadar eksekusi baris kode. Mungkin, hanya mungkin, ada semacam kesadaran kolektif yang samar di antara serat-serat kayu dan benang jahit di seluruh dunia, sebuah gumaman ketidaksenangan yang halus terhadap intervensi digital ini. Mungkin buku catatan tidak ingin 'dioptimalkan'. Mungkin mereka hanya ingin dibiarkan sendiri, untuk diisi dengan tinta dan waktu, bukan bit dan byte. Atau mungkin ini hanya proyeksi antropomorfik dari seorang narator yang terlalu banyak membaca fiksi spekulatif. Sulit dikatakan. Yang jelas, sesuatu yang aneh akan segera terjadi di galeri itu.

## Babak Kedua: Kode Kritis dan Kertas Klandestin

Merasa di atas angin, Pringgodani memutuskan untuk menaikkan taruhannya. Ia ingin menunjukkan kemampuan PapyrusScript yang lebih kompleks.

"Sekarang," katanya ke mikrofon, suaranya sedikit bergetar, "Saya akan meminta PapyrusScript untuk membaca beberapa halaman terakhir, mengidentifikasi kata kunci utama, dan membuat ringkasan singkat di halaman baru."

Ia mulai mengetik perintah yang lebih panjang, melibatkan analisis teks sederhana dan manipulasi halaman yang lebih rumit. Saat ia menekan Enter, buku catatan itu mulai membalik halaman lebih cepat, seolah sedang 'membaca'. Pena robotik terangkat, siap menulis.

Namun, tiba-tiba, gerakan itu menjadi tidak menentu. Halaman-halaman mulai bergetar. Buku catatan itu tampak... gelisah. Halaman membalik terlalu cepat, beberapa hampir sobek. Pena robotik mulai mencoret-coret halaman dengan tinta indigo, membentuk pola zig-zag yang kacau.

"Ada apa ini?" gumam Pringgodani, dahinya berkerut panik saat ia melihat log debug di layar laptopnya. Warning: Unexpected Fiber Resistance Detected. Attempting Torque Compensation... Failed.

Matanya menyapu ke arah buku catatan di podium, dan jantungnya serasa jatuh ke perut. Itu BUKAN buku catatan bersampul linen biru tua yang telah ia siapkan dengan susah payah. Entah bagaimana, buku catatannya telah ditukar. Yang ada di podium sekarang adalah buku catatan murah dengan sampul karton kusam. Dan di sampulnya, tercetak dengan kualitas buruk, adalah gambar... seekor anak itik yang sedang melotot marah.

Kertas daur ulang murahan. Keengganan struktural. Anomali Serat Pemberontak.

Pringgodani melirik ke arah sudut ruangan. Doktor Klembak Menyan tidak lagi mencibir. Sebaliknya, sebuah senyum tipis dan penuh kemenangan tersungging di bibirnya. Dia pasti telah menukar buku catatan itu saat terjadi keributan kecil ketika seorang pelayan menjatuhkan nampan canapé beberapa saat sebelum demo dimulai.

## Crescendo: Amukan Bangau Kertas

Kepanikan mulai menguasai Pringgodani. Penonton bergumam. Nyonya Renjana mengerutkan kening untuk pertama kalinya malam itu. Buku catatan di podium sekarang bergetar hebat, seolah akan meledak. Dalam usahanya yang putus asa untuk menghentikan kekacauan, jarinya terpeleset di keyboard. Alih-alih mengetik perintah HALT_ALL_PROCESSES, ia secara tidak sengaja mengeksekusi baris kode yang telah ia lupakan:

EXECUTE FOLD_INTO_SHAPE(target: paper_crane, mood: slightly_irritated);

Reaksi buku catatan itu seketika dan mengerikan. Dengan serangkaian lipatan cepat dan kasar yang terdengar seperti tulang kering patah, buku catatan anak itik marah itu mulai mengubah dirinya sendiri. Tapi hasilnya bukanlah bangau kertas yang anggun. Karena 'mood' yang disetel ke 'slightly_irritated' dan sifat kertas yang membangkang, yang muncul adalah makhluk origami yang bengis dan bergerigi. Lipatannya tajam, sayapnya kaku seperti pisau, dan entah bagaimana, gambar anak itik marah di sampulnya kini tampak lebih hidup dan jauh lebih marah.

Makhluk kertas itu lepas dari podium. Dengan kepakan sayap yang mengeluarkan suara siulan tajam, ia terbang rendah, matanya (yang terbuat dari lubang bekas jilidan spiral) tertuju pada satu target: Doktor Klembak Menyan.

Kekacauan total meletus. Para sosialita menjerit dan berlarian mencari perlindungan di balik instalasi seni abstrak lainnya. Kritikus seni mencatat dengan panik. Bangau kertas yang marah itu mengejar Doktor Klembak yang panik mengelilingi galeri, merunduk di bawah patung dan melompati sofa minimalis.

"Saya bilang juga apa!" teriak Klembak sambil berlari. "Teknologi analog tidak stabil! Terutama jika dikendalikan oleh orang gila!"

"Itu bukan salah kodenya! Itu kertasnya!" balas Pringgodani dari podium, sia-sia mencoba mengetik perintah untuk menonaktifkan ciptaannya yang lepas kendali.

## Tirai Turun (Atau Malah Terlipat?)

Di tengah hiruk-pikuk – bangau kertas yang mengamuk, akademisi yang berlarian, sosialita yang histeris – Nyonya Renjana Keluk berdiri diam. Tapi bukannya ngeri atau marah, ekspresinya malah... gembira. Matanya berbinar-binar.

"Luar biasa!" serunya di atas keriuhan, bertepuk tangan dengan antusias. "Ini dia! Seni performa yang sesungguhnya! Instalasinya hidup! Liar! Tak terduga! Tuan Sungsang, Anda jenius!"

Doktor Klembak akhirnya berhasil mengusir sang bangau kertas dengan menyiramnya menggunakan sebotol air mineral kemasan premium (merek "Aqua Pura Elysium," seharga mobil bekas kecil) yang entah bagaimana ia bawa-bawa. Kertas murah itu lepek seketika, jatuh ke lantai sebagai gumpalan basah yang menyedihkan.

Nyonya Renjana mendekati Pringgodani yang masih shock. "Saya akan menggandakan dana Anda!" katanya bersemangat. "Kita akan buat seri 'Instalasi Buku Catatan Interaktif yang Marah'. Ini akan jadi sensasi global!"

Pringgodani hanya bisa menatap kosong. Apakah ini sukses? Kegagalan? Apakah ia baru saja menciptakan bentuk seni baru yang berbahaya, atau hanya membuktikan bahwa beberapa ide sebaiknya tetap menjadi coretan di buku catatan?

Saat perhatian semua orang tertuju pada Pringgodani dan Nyonya Renjana, tidak ada yang memperhatikan seorang petugas kebersihan berseragam abu-abu, yang dengan cekatan mengumpulkan sisa-sisa buku catatan yang basah dan rusak itu. Di lencana namanya tertulis "Suprapto - Divisi Sanitasi", tetapi di bawahnya, dengan huruf yang sangat kecil, tertera logo perusahaan: sebuah pensil bersayap dengan slogan "Pabrik Pensil Abadi Jaya: Menulis Masa Depan, Menghapus Persaingan." Suprapto melirik sekilas ke arah Nyonya Renjana, yang memberinya anggukan kecil yang hampir tak terlihat, sebelum menghilang ke pintu servis membawa barang bukti. Misi Nyonya Renjana – yang mungkin didalangi oleh lobi industri alat tulis tradisional yang kuat untuk mendiskreditkan inovasi aneh seperti PapyrusScript dengan cara yang spektakuler – tampaknya telah berhasil. Fokus telah dialihkan dari potensi teknologi menjadi 'seni performa' yang kacau.

Malam itu, Pringgodani Sungsang duduk sendirian di apartemennya, dikelilingi oleh tumpukan buku catatannya yang sunyi. Ia menatap mereka dengan curiga baru. Apakah PapyrusScript benar-benar telah dinetralisir? Atau apakah kode itu, seperti ide buruk yang terus kembali, hanya sedang menunggu waktu yang tepat untuk dieksekusi lagi? Di sudut matanya, ia melihat salah satu buku catatan di tumpukan terdekat. Sudut halaman paling atas tampak sedikit... melengkung. Seolah-olah sedang mengawasinya balik. Atau mungkin ia hanya terlalu lelah dan butuh lebih banyak kopi. Sulit dikatakan di dunia Algoritma Aksara Analog.

---

**Illustration:** "A chaotic art gallery scene. In the center, a comically angry-looking origami paper crane made from a cheap notebook with a cartoon duck cover is aggressively chasing a panicked, bespectacled academic (Doktor Klembak) around minimalist sculptures. In the background, a bewildered programmer (Pringgodani) stares at his laptop on a podium, while a wealthy socialite (Nyonya Renjana) claps with delight amidst fleeing, elegantly dressed guests. The style should be absurd and humorous, reminiscent of quirky sci-fi comedy illustrations."
