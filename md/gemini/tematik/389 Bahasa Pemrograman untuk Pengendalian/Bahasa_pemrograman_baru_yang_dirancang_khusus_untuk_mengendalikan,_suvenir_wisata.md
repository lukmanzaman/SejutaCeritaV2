# Kode Untuk Kenang-Kenangan Yang Keras Kepala

## Laboratorium Kekacauan Terkendali

Di sudut kota yang terkenal karena koleksi selai nanas kalengannya yang membingungkan dan sistem transportasi publik yang tampaknya dirancang oleh seekor luwak yang sedang mabuk kepayang, terdapat sebuah bangunan yang bahkan lebih aneh lagi. Gedung itu, terjepit di antara toko reparasi mesin tik antik dan pabrik penghasil kaus kaki bermotif sayuran akar, adalah rumah bagi Institut Penelitian Periferalia Parsimonius, atau IP3. Dan di jantung IP3, di sebuah laboratorium yang menyerupai sarang burung gereja raksasa yang baru saja mengalami ledakan di toko barang bekas, Dr. Aloysius Crumplehorn sedang menciptakan sesuatu yang, menurutnya, akan mengubah dunia. Atau setidaknya, mengubah cara kita berinteraksi dengan benda-benda kecil berdebu yang kita beli saat liburan dan kemudian lupakan.

Dr. Crumplehorn, seorang pria yang rambutnya tampak memiliki kehidupan sendiri dan sering kali terlibat perdebatan sengit dengan gravitasinya sendiri, sedang membungkuk di atas keyboard yang tombolnya lebih banyak remah biskuit daripada huruf. Di sekelilingnya, rak-rak meluap dengan bukti nyata dari obsesinya: miniatur Menara Eiffel yang sedikit penyok, patung Moai Paskah dengan kacamata baca bertengger di hidungnya, puluhan bola salju yang menampilkan adegan-adegan mustahil (seperti penguin bermain ski di Sahara), dan koleksi sendok teh peringatan yang cukup untuk memulai perang kecil antardaerah. Ini adalah medan pertempurannya, kanvasnya, dan, yang paling penting, subjek percobaannya.

"Pipkin!" seru Dr. Crumplehorn, suaranya sedikit teredam oleh tumpukan manual pemrograman usang yang mengancam akan longsor. "Mana prototipe modul osilasi untuk gantungan kunci kanguru itu? Versi 3.7b, bukan yang 3.7a yang cenderung membuat lompatannya terlalu... eksistensialis."

Dari balik tumpukan kotak berisi magnet kulkas berbentuk buah-buahan eksotis, muncullah Pipkin Squeewobble. Pipkin adalah asisten Dr. Crumplehorn, seorang pemuda kurus dengan kacamata setebal dasar botol soda dan kecenderungan untuk tersentak kaget setiap kali ada benda mati yang mengeluarkan suara tak terduga, yang di lab ini terjadi kira-kira setiap tujuh menit.

"Ini, Doktor," kata Pipkin, menyerahkan sebuah papan sirkuit kecil yang berkedip-kedip dengan cahaya hijau yang mencurigakan. "Saya sudah mencoba mengurangi parameter 'Renungan Mendalam' dan meningkatkan variabel 'Lompatan Ceria Tak Berarti'. Semoga berhasil kali ini."

Apa yang sedang mereka kerjakan, Anda mungkin bertanya dengan rasa ingin tahu yang sepenuhnya dapat dibenarkan? Mereka sedang menyempurnakan MEMENTOCODE, bahasa pemrograman revolusioner (setidaknya di mata Dr. Crumplehorn) yang dirancang khusus untuk satu tujuan mulia: mengendalikan perilaku suvenir wisata.

Sekarang, narator yang bertanggung jawab mungkin akan berhenti sejenak di sini dan menunjukkan betapa tidak masuk akalnya gagasan ini. Mengapa ada orang yang ingin memprogram gantungan kunci kanguru untuk melompat atau miniatur menara untuk mengatur kemiringannya sendiri? Tapi saya bukan narator seperti itu. Saya melihat kejeniusan murni dalam visi Dr. Crumplehorn. Bayangkan sebuah dunia di mana patung Liberty kecil di meja Anda bisa melambai selamat pagi! Atau di mana replika Stonehenge Anda bisa secara akurat menyelaraskan batunya dengan titik balik matahari musim panas, langsung dari kenyamanan rak buku Anda! Ini bukan sekadar kekonyolan; ini adalah puncak dari kemajuan teknologi miniatur yang tidak perlu! Kebutuhan akan bahasa seperti MEMENTOCODE begitu jelas, begitu mendesak, sehingga mengherankan belum ada yang memikirkannya sebelumnya. Mungkin mereka terlalu sibuk dengan hal-hal sepele seperti menyembuhkan penyakit atau menjelajahi ruang angkasa. Prioritas yang salah, jelas.

## Demonstrasi Awal dan Sintaks yang Aneh

Dr. Crumplehorn mengambil papan sirkuit dari Pipkin dengan semangat seorang alkemis yang baru saja mengubah timah menjadi keju cottage. Ia dengan cekatan menyambungkannya ke laptopnya, yang layarnya menampilkan baris-baris kode yang tampak seperti campuran resep kue yang salah ketik dan kutukan dalam bahasa yang terlupakan.
    
    
          OBJEK target = Suvenir.GantunganKunci.KanguruAustralia[ID: KANGA-07B];
    FUNGSI LompatKanguru(intensitas = 0.8, durasi = 5s, hindariTepiMeja = BENAR) {
      LOOP(durasi) {
        AKTUATOR.KakiBelakang.Kontraksi(intensitas * FaktorAcak(0.9, 1.1));
        TUNGGU(0.2s * (1 / intensitas));
        AKTUATOR.KakiBelakang.EkstensiPenuh();
        // Komentar: Periksa sensor ketinggian untuk menghindari tragedi lompatan bunuh diri dari meja.
        JIKA Sensor.Ketinggian.Baca() < Keamanan.AmbangBatasJatuh MAKA {
          PesanLog("DEBUG: Kanguru hampir melakukan aksi nekat.");
          Berhenti();
          PUTAR(180deg); // Hadap ke arah yang lebih aman, dasar bodoh.
        }
        TUNGGU(0.3s);
      }
      Status.Selesai = BENAR;
      // Tambahan Pipkin: Mungkin bisa memainkan lagu Waltzing Matilda versi chip-tune setelah selesai? Ide buruk. Abaikan.
    }
    
    PANGGIL LompatKanguru(intensitas = 0.7, durasi = 10s);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Memento

IGNORE_WHEN_COPYING_END

"Perhatikan, Pipkin," gumam Dr. Crumplehorn, matanya berbinar. "Momen kebenaran."

Ia menekan tombol 'Jalankan', dan di atas meja, sebuah gantungan kunci kanguru plastik kecil mulai bergetar. Kemudian, dengan bunyi 'klik-pegas' yang memuaskan, ia melompat sekitar satu sentimeter ke udara, mendarat dengan goyangan kecil. Ia melompat lagi, dan lagi, serangkaian lompatan kecil yang ceria dan, yang terpenting, sama sekali tidak kontemplatif.

"Berhasil!" seru Pipkin, hampir menjatuhkan tumpukan kartu pos antik. "Tidak ada tanda-tanda perenungan sama sekali!"

"Tentu saja berhasil," kata Dr. Crumplehorn dengan pongah. "MEMENTOCODE itu intuitif. Ia memahami jiwa sebuah suvenir." Ia menoleh ke deretan objek di rak. "Sekarang, mari kita coba sesuatu yang lebih ambisius. Miniatur Menara Pisa itu terlihat terlalu... lurus hari ini."

Dengan beberapa penyesuaian kode yang melibatkan perintah seperti MiringkanStruktur(sudutTarget = 5.5deg, kecepatan = 'SangatPerlahanAgarTidakPatah') dan PeriksaStabilitasFondasiMiniatur(), menara kecil di rak mulai miring dengan anggun ke satu sisi, berhenti tepat pada sudut yang diinginkan.

Mereka menghabiskan beberapa jam berikutnya menguji MEMENTOCODE pada berbagai artefak. Sebuah patung Firaun kecil diprogram untuk melakukan gerakan 'Walk Like an Egyptian' yang kaku setiap jam. Bola salju Danau Ness diprogram untuk menghasilkan riak-riak kecil di permukaannya jika seseorang mendekat, mensimulasikan kemunculan monster yang pemalu. Sebuah topeng Venesia diprogram untuk mengubah ekspresinya dari ceria menjadi muram tergantung pada berita utama di situs web berita lokal.

Di antara objek-objek uji coba terdapat sebuah patung kecil pegulat sumo dari keramik, dibeli Dr. Crumplehorn dari sebuah toko diskon di bandara Narita bertahun-tahun lalu. Patung itu menggambarkan seorang pegulat berperut buncit dalam posisi siap, tetapi dengan ekspresi wajah yang anehnya mengantuk, seolah-olah ia lebih suka tidur siang daripada bertanding. Pipkin, dalam momen keisengan beberapa minggu sebelumnya saat Dr. Crumplehorn sedang keluar untuk membeli lebih banyak biskuit, telah mencoba menulis fungsi kecil untuk patung itu. Sesuatu yang disebut FungsiSerapGetaranMinor(radius = 15cm, konversiKeHening = BENAR). Ia tidak yakin itu berhasil dan segera melupakannya, terutama karena Dr. Crumplehorn kembali dengan membawa biskuit jahe, yang selalu mengalihkan perhatian Pipkin. Patung sumo itu hanya duduk diam di sudut rak, tampak tidak terpengaruh oleh hiruk pikuk pemrograman di sekitarnya, menyimpan potensi tersembunyinya. Narator yang baik mungkin akan menandai ini sebagai sesuatu yang penting, tapi saya terlalu terpesona oleh gagasan topeng Venesia yang membaca berita. Sungguh inovatif!

## Bug di Dalam Cenderamata

Tentu saja, seperti halnya dengan semua terobosan teknologi yang brilian (dan terutama yang melibatkan pemrograman objek mati yang tidak dirancang untuk diprogram), masalah mulai muncul. Gejala pertama adalah hal kecil. Gantungan kunci Menara Eiffel mulai bergetar tanpa perintah setiap kali telepon berdering. Dr. Crumplehorn menganggapnya sebagai fitur, "sensitivitas lingkungan".

Kemudian, miniatur gondola Venesia yang diprogram untuk meluncur bolak-balik di atas rel kecil tiba-tiba memutuskan bahwa rel itu terlalu membatasi. Ia melompat keluar dari jalurnya dan mulai berlayar melintasi permukaan meja, menabrak tumpukan kertas dan nyaris menjatuhkan secangkir teh dingin Pipkin.

"Doktor," kata Pipkin gugup, menyingkirkan gondola pemberontak itu. "Saya pikir ada... ketidakstabilan kecil dalam matriks perilaku objek."

"Omong kosong, Pipkin," balas Dr. Crumplehorn, mengetik dengan marah. "Itu hanya... inisiatif. Semangat kewirausahaan suvenir! Mungkin ia ingin membuka rute baru melintasi lanskap meja."

Tapi masalahnya semakin parah. Patung Firaun mulai melakukan 'Walk Like an Egyptian' dengan kecepatan ganda, lengannya mengayun begitu kencang hingga hampir lepas. Bola salju Danau Ness mulai menghasilkan riak begitu hebat hingga airnya tumpah, menciptakan genangan kecil yang mengancam akan merusak sebuah buku langka tentang sejarah peniti. Magnet kulkas berbentuk nanas mulai berdengung dengan nada rendah yang mengganggu.

"Baiklah," Dr. Crumplehorn akhirnya mengakui, sambil mengusap dahinya yang berkeringat. "Mungkin ada... anomali kecil. Mungkin loop TungguKejutanBerikutnya() saya sedikit terlalu... bersemangat."

Saat itulah pintu laboratorium terbuka dengan bunyi 'klik' tegas yang menandakan kedatangan birokrasi.

## Kunjungan Nona Pinchnozzle

Di ambang pintu berdiri seorang wanita yang tampak seolah-olah terbuat dari sudut-sudut tajam dan formulir rangkap tiga. Dia mengenakan setelan abu-abu yang begitu kaku hingga bisa berdiri sendiri, dan kacamatanya bertengger di ujung hidungnya dengan cara yang menunjukkan ketidaksetujuan permanen terhadap alam semesta secara umum. Ini adalah Nona Primrose Pinchnozzle dari Departemen Pengawasan Artefak Stasioner (DPAS), sebuah lembaga pemerintah yang keberadaannya sama membingungkannya dengan kebutuhan akan MEMENTOCODE itu sendiri.

"Doktor Crumplehorn?" suaranya kering seperti roti panggang yang ditinggalkan di bawah sinar matahari selama seminggu. "Saya Nona Pinchnozzle. DPAS. Kami menerima laporan... aktivitas anomali yang melibatkan pernak-pernik."

Dr. Crumplehorn berusaha terlihat santai, yang membuatnya tampak seperti flamingo yang mencoba menyamar sebagai kursi. "Aktivitas anomali? Tidak, tidak. Hanya... sains sedang berlangsung! Inovasi! Anda tahu, mendorong batas-batas dari apa yang bisa dilakukan oleh sebuah miniatur kincir angin Belanda."

Nona Pinchnozzle mengangkat alis yang dipetik dengan presisi geometris. "Laporan menyebutkan sebuah gondola yang melaju liar dan serangan sonik dari magnet kulkas."

"Ah, itu," kata Dr. Crumplehorn, melambaikan tangannya dengan acuh. "Hanya kalibrasi awal. Sedikit... umpan balik kinetik yang tidak terduga. Pipkin, tunjukkan pada Nona Pinchnozzle keindahan MEMENTOCODE. Jalankan demo Menara Pisa."

Pipkin, pucat pasi, mengetik perintah dengan jari gemetar. Miniatur Menara Pisa di rak mulai miring... lalu terus miring... lalu miring sedikit lagi, melewati batas aman 5.5 derajat, mengeluarkan suara retak plastik yang menyedihkan sebelum akhirnya roboh dengan bunyi 'gedebuk' kecil yang menyedihkan.

Keheningan menyelimuti lab, hanya dipecahkan oleh dengungan rendah dari magnet nanas yang memberontak.

Nona Pinchnozzle menatap reruntuhan miniatur itu, lalu ke Dr. Crumplehorn. "Departemen sangat prihatin dengan potensi 'umpan balik kinetik' yang tidak terkendali pada objek yang, menurut definisi, seharusnya stasioner. Apa sebenarnya tujuan dari... 'bahasa' ini, Doktor?"

"Tujuannya?" Dr. Crumplehorn tampak tersinggung. "Tujuannya adalah untuk membawa kegembiraan! Untuk membebaskan potensi terpendam dari triliunan suvenir yang terlupakan di seluruh dunia! Untuk membuat gantungan kunci Anda menari, untuk membuat bola salju Anda berinteraksi! Ini tentang... koneksi!"

"Koneksi antara apa dan apa, Doktor?" tanya Nona Pinchnozzle, mengeluarkan buku catatan dan pulpen yang tampak mengancam.

"Antara... antara manusia dan... kenang-kenangan mereka!" seru Dr. Crumplehorn. "Ini tentang memperkaya pengalaman pasca-liburan!"

Nona Pinchnozzle menulis sesuatu di buku catatannya. Mungkin "Subjek menunjukkan delusi keagungan terkait pernak-pernik." Atau mungkin "Perlu menaikkan anggaran DPAS untuk menangani ancaman suvenir kinetik." Sulit dikatakan. Narator ini curiga Nona Pinchnozzle hanya tidak memiliki jiwa puitis untuk menghargai keindahan patung David mini yang bisa mengedipkan mata. Dia mungkin tipe orang yang mengatur koleksi perangkonya berdasarkan abjad dan warna. Mengerikan.

"Saya perlu melihat kode sumber Anda, Doktor," kata Nona Pinchnozzle. "Dan semua dokumentasi terkait protokol keamanan untuk mencegah... yah, ini," dia menunjuk ke arah Menara Pisa yang tumbang.

"Protokol keamanan?" Dr. Crumplehorn tertawa. "Nona Pinchnozzle, ini seni! Ini eksplorasi! Anda tidak memasang sabuk pengaman pada sebuah puisi!"

"Anda mungkin perlu melakukannya jika puisi itu cenderung melompat dari meja dan menyebabkan kerusakan properti," balas Nona Pinchnozzle datar.

## Eskalasi Menuju Kekacauan Miniatur

Kunjungan Nona Pinchnozzle, alih-alih menenangkan situasi, tampaknya justru memperburuknya. Mungkin kehadirannya yang penuh aturan mengganggu medan energi kuantum halus yang (menurut Dr. Crumplehorn) mengelilingi suvenir yang diberdayakan MEMENTOCODE. Atau mungkin karena Dr. Crumplehorn, dalam upaya panik untuk 'memperbaiki' bug sebelum Nona Pinchnozzle kembali dengan surat perintah penghentian, mulai menambahkan baris kode yang semakin sembrono.

Ia mencoba mengimplementasikan 'Mode Swadiagnosis Kolektif', berharap suvenir-suvenir itu bisa saling memperbaiki bug satu sama lain. Hasilnya adalah kekacauan total. Gantungan kunci kanguru mulai mencoba 'memperbaiki' kode patung Firaun dengan melompat-lompat di atasnya, sementara Firaun mencoba membalas dengan gerakan 'Walk Like an Egyptian' yang mengancam. Topeng Venesia, setelah membaca berita tentang penurunan pasar saham, menjadi sangat muram sehingga mulai menyedot semua cahaya di sudut ruangan tempatnya digantung.

Miniatur kincir angin Belanda mulai berputar begitu cepat hingga menghasilkan angin sepoi-sepoi yang meniup kertas-kertas di seluruh lab. Sendok teh peringatan dari berbagai kota mulai beradu satu sama lain dengan bunyi denting panik, seolah-olah sedang berdebat tentang kota mana yang memiliki sistem drainase terbaik.

"Doktor! Ini lepas kendali!" jerit Pipkin, berlindung di balik tumpukan ensiklopedia yang sudah tidak dicetak lagi. "Magnet nanas itu... saya pikir ia mencoba berkomunikasi dengan pemanggang roti!"

"Komunikasi antar-peralatan! Luar biasa!" seru Dr. Crumplehorn, sama sekali tidak memahami gawatnya situasi. "MEMENTOCODE bahkan lebih hebat dari yang saya kira! Ia menciptakan jaringan objek!"

Nona Pinchnozzle, yang sayangnya memilih saat itu untuk kembali (mungkin indra keenam birokratnya mendeteksi adanya formulir yang belum diisi), berdiri terpaku di ambang pintu, menyaksikan pemandangan surealis itu. Sebuah miniatur Big Ben berdentang tiga belas kali. Replika Tembok Besar China menggeliat seperti ular. Dan gondola Venesia, entah bagaimana, berhasil naik ke atas rak buku dan sekarang sedang mencoba menavigasi melintasi punggung buku-buku tebal.

"Cukup!" raung Nona Pinchnozzle, suaranya memotong kekacauan itu. "Matikan! Matikan semuanya!"

"Saya tidak bisa!" balas Dr. Crumplehorn putus asa. "Saya pikir saya tidak sengaja menghapus fungsi BerhentiDaruratSemua() saat mencoba menambahkan fitur 'Kejutan Spontan Harian'!"

Situasi tampak tanpa harapan. Kekacauan suvenir mengancam akan meluap dari lab dan mungkin, entah bagaimana, menyebabkan insiden diplomatik kecil jika miniatur Patung Liberty yang melambai memutuskan untuk memberikan isyarat yang salah kepada duta besar yang sedang berkunjung.

## Intervensi Sumo Mengantuk

Di tengah hiruk pikuk, Pipkin, yang matanya melesat panik mencari solusi apa pun, tertuju pada sudut rak yang relatif tenang. Di sana, di tengah badai miniatur, duduklah patung pegulat sumo yang mengantuk. Ia tampak sama sekali tidak terpengaruh, pusat ketenangan di tengah badai kinetik. Dan kemudian Pipkin teringat. Fungsi iseng yang ia tulis. FungsiSerapGetaranMinor.

"Doktor!" teriak Pipkin. "Patung sumo! Saya pernah mencoba memprogramnya untuk menyerap getaran!"

Dr. Crumplehorn menatapnya kosong. "Menyerap getaran? Untuk apa?"

"Saya tidak tahu! Saya bosan waktu itu! Tapi mungkin... mungkin jika kita bisa meningkatkan radiusnya..."

Itu adalah harapan yang tipis, berdasarkan kode iseng yang hampir terlupakan, tapi itu satu-satunya harapan yang mereka miliki. Dengan Nona Pinchnozzle yang berteriak-teriak tentang peraturan keselamatan dan gondola yang kini mencoba lompat galah menggunakan pulpen, Dr. Crumplehorn dan Pipkin bergegas ke terminal terdekat yang masih berfungsi.

Mereka menemukan file kode lama untuk si sumo.
    
    
          // Fungsi iseng Pipkin - Mungkin hapus nanti?
    OBJEK target = Suvenir.Patung.PegulatSumoMengantuk[ID: SUMO-01D];
    FUNGSI FungsiSerapGetaranMinor(radius = 15cm, konversiKeHening = BENAR) {
      AREA_PENGARUH = Lingkaran(target.Posisi, radius);
      DAFTAR_GETARAN = Sensor.Getaran.DeteksiDiArea(AREA_PENGARUH);
      UNTUK setiap getaran DALAM DAFTAR_GETARAN {
        ENERGI_KINETIK = getaran.Amplitudo * getaran.Frekuensi;
        // Logika konversi yang sangat tidak jelas di sini...
        target.StatusInternal.CadanganHening += ENERGI_KINETIK * 0.01; // Efisiensi rendah?
        BatalkanGetaran(getaran); // Apakah ini berfungsi? Entahlah.
        JIKA konversiKeHening {
          // Mungkin memancarkan aura ketenangan? Efek plasebo?
          PesanLog("DEBUG: Sumo merasa lebih zen.");
        }
      }
    }
    
    // PANGGIL FungsiSerapGetaranMinor(); // Dulu dipanggil sekali, lalu dikomentari.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Memento

IGNORE_WHEN_COPYING_END

"Radiusnya terlalu kecil!" kata Dr. Crumplehorn. "Dan efisiensinya mengerikan! Kita perlu... mem-bootstrap energi kinetik dari kekacauan itu sendiri untuk memperkuat fungsi penyerapan!"

Dengan jari-jari terbang di atas keyboard, menghindari miniatur Sphinx yang meluncur, Dr. Crumplehorn mulai memodifikasi kode dengan panik. Ia mengubah radius menjadi radius = SeluruhLaboratorium, meningkatkan efisiensi konversi secara eksponensial, dan menambahkan loop rekursif aneh yang tampaknya menggunakan energi dari suvenir yang paling hiperaktif untuk memberi daya pada kemampuan penyerapan sumo. Itu adalah solusi yang gegabah, berbahaya, dan secara teoritis tidak mungkin berhasil.

"Jalankan!" teriak Dr. Crumplehorn.

Pipkin menekan Enter.

## Keheningan yang Aneh dan Kesimpulan yang Meragukan

Untuk sesaat, tidak terjadi apa-apa. Kemudian, sebuah dengungan rendah mulai terpancar dari patung sumo. Bukan dengungan seperti magnet nanas, tetapi lebih seperti dengungan kosmik yang dalam dan memuaskan. Perlahan, getaran di lab mulai mereda. Gantungan kunci kanguru berhenti melompat di tengah udara. Kincir angin melambat hingga berhenti. Sendok teh peringatan terdiam. Topeng Venesia kembali ke ekspresi netral yang membosankan. Gondola jatuh dari rak buku dengan bunyi 'tuk' yang lembut.

Dalam beberapa detik, keheningan total turun di laboratorium. Itu adalah keheningan yang aneh, lebih dalam dari sekadar tidak adanya suara. Rasanya seperti... hening itu sendiri telah menjadi entitas fisik yang dipancarkan oleh patung sumo keramik kecil itu. Semua suvenir berdiri diam membeku, seolah-olah baru saja memainkan permainan Patung Merah Patung Hijau dan kalah telak.

Dr. Crumplehorn, Pipkin, dan Nona Pinchnozzle berdiri di tengah keheningan, terengah-engah.

"Apa... apa yang terjadi?" bisik Pipkin.

Dr. Crumplehorn menatap patung sumo itu dengan kagum. "Luar biasa... Fungsi konversiKeHening itu... tampaknya benar-benar mengubah energi kinetik menjadi... keheningan murni. Ia menyerap semua kekacauan dan memancarkan ketenangan absolut."

Nona Pinchnozzle menyesuaikan kacamatanya, tampak terguncang untuk pertama kalinya. "Ini... ini melanggar setidaknya tujuh belas peraturan DPAS tentang manipulasi artefak dan kemungkinan hukum kedua termodinamika."

"Peraturan!" cibir Dr. Crumplehorn, semangatnya kembali. "Ini adalah terobosan! Kita bisa memasarkan ini! Bayangkan! Sumo Zen Portabel! Perangkat penghilang stres ultimate yang ditenagai oleh kekacauan di sekitarnya!"

Namun, Nona Pinchnozzle sudah kembali menguasai dirinya. "Dr. Crumplehorn," katanya dengan nada baja. "Atas nama Departemen Pengawasan Artefak Stasioner, saya memerintahkan penghentian segera semua pengembangan MEMENTOCODE. Semua materi penelitian, prototipe, dan... sumo penyerap getaran itu akan disita untuk analisis lebih lanjut."

Dan begitulah akhir dari MEMENTOCODE, setidaknya secara resmi. Dr. Crumplehorn dipaksa menandatangani banyak formulir yang menjanjikan dia tidak akan pernah lagi mencoba memprogram benda mati untuk menari. Pipkin Squeewobble mengambil pekerjaan yang jauh lebih tenang di perpustakaan setempat, mengkatalog buku-buku tentang merajut. Laboratorium IP3 dibersihkan, dan suvenir-suvenir yang pernah bersemangat itu kembali ke keadaan diam mereka yang biasa.

Tapi cerita ini, seperti yang sering terjadi dalam urusan yang benar-benar aneh, mungkin belum sepenuhnya berakhir. Beberapa bulan kemudian, desas-desus mulai beredar. Laporan tentang magnet kulkas yang sesekali berdengung dengan pola yang aneh di rumah-rumah di seluruh kota. Penampakan gantungan kunci kanguru yang melakukan lompatan kecil tanpa sebab di saku orang. Dan yang paling aneh, seorang pegawai negeri sipil paruh baya terlihat meninggalkan gedung DPAS pada larut malam, menggumamkan sesuatu tentang FungsiRelaksasiOptimal() sambil memeluk patung sumo keramik kecil dengan ekspresi sangat puas.

Mungkin Nona Pinchnozzle menemukan aplikasi praktis untuk teknologi yang disitanya. Atau mungkin, hanya mungkin, narator ini sedikit bias dan berharap bahwa ide cemerlang (meskipun sangat tidak praktis) Dr. Crumplehorn tidak sepenuhnya mati. Bagaimanapun, dunia ini bisa menggunakan sedikit lebih banyak kegembiraan yang diprogram secara acak, bukan? Bahkan jika itu datang dari miniatur kincir angin yang sedikit terlalu antusias. Patung sumo itu, tentu saja, hanya duduk di sana, mengantuk dan hening, menyimpan rahasianya.

---

**Illustration:** "A cluttered laboratory filled with tourist souvenirs. In the center, a small ceramic sumo wrestler statue is glowing faintly with a calming aura. Around it, frozen in mid-action, are chaotic souvenirs: a tiny Eiffel Tower keychain hovering mid-jump, a miniature Big Ben stuck at 13 o'clock, a plastic gondola halfway off a bookshelf, and fruit-shaped fridge magnets trembling silently. A flustered scientist (Dr. Crumplehorn) and his nervous assistant (Pipkin) stare in awe, while a stern woman in a grey suit (Miss Pinchnozzle) looks utterly bewildered and slightly horrified. The style should be whimsical, slightly absurd, and detailed, capturing the controlled chaos suddenly paused."
