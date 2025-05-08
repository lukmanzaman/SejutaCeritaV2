# Kode Rintik Ribut Ribet

Profesor Alistair Widdershins bukanlah orang yang bisa dituduh memiliki hobi normal. Sementara orang lain mengoleksi prangko atau merajut syal dengan pola yang semakin kompleks, Profesor Widdershins menghabiskan waktu luangnya—dan sebagian besar waktu kerjanya, jika boleh jujur—untuk merenungkan masalah-masalah yang oleh sebagian besar umat manusia dianggap tidak memerlukan perenungan sama sekali. Salah satu obsesi terbarunya adalah payung. Bukan payung itu sendiri, tentu saja—itu terlalu sederhana. Tetapi interaksi dinamis antara payung, penggunanya, dan lingkungan hidrologis di sekitarnya.

"Terlalu banyak variabel yang tidak terkendali!" gerutunya suatu pagi yang mendung kepada potret berbingkai mendiang hamster peliharaannya, Sir Reginald Fluffenbottom III. "Gesekan udara, tegangan permukaan kain, sudut kemiringan pegangan, belum lagi faktor psikologis pengguna—apakah mereka tipe orang yang panik saat gerimis pertama atau tipe stoik yang baru membuka payung saat banjir bandang?"

Sir Reginald, tentu saja, tidak memberikan jawaban, tetapi tatapan kosong dari mata manik-maniknya seolah memberikan persetujuan diam-diam. Maka, lahirlah sebuah proyek ambisius yang akan menyita sebagian besar dana penelitian departemen meteorologi terapan (dan kesabaran dekan fakultas): Penciptaan PayungScript.

PayungScript bukanlah bahasa pemrograman biasa. Ia tidak dirancang untuk mengelola database, merancang situs web, atau mengendalikan robot penjelajah Mars. Tujuannya jauh lebih spesifik, jauh lebih... basah. PayungScript diciptakan khusus, dan hanya, untuk mengendalikan fungsi payung. Dokumentasinya, setebal tiga volume berjilid kulit imitasi berwarna lembayung muda, penuh dengan diagram aliran yang menyerupai pola percikan air hujan di jendela dan fungsi-fungsi dengan nama seperti InisiasiKubahTenang(), DeteksiAnginRibutTakTerduga(level_kepanikan: integer), dan OptimalkanAlurTetesan(target_sepatu: string).

Perintah dasarnya tampak cukup logis, jika dilihat dari sudut pandang Profesor Widdershins. Misalnya, untuk membuka payung secara perlahan saat gerimis halus:
    
    
          VAR intensitas_hujan: SkalaGerimisHalus;
    VAR kondisi_angin: SepoiSepoiBasah;
    
    IF (Sensor.DeteksiPresipitasi() == intensitas_hujan) AND (Anemometer.BacaKecepatan() < kondisi_angin) THEN
      MotorServo.BukaPerlahan(durasi: 5.7_detik, kurva_akselerasi: 'LembutMembelai');
    ELSEIF (Sensor.DeteksiPresipitasi() > SkalaHujanLebat) THEN
      Alarm.Bunyikan(nada: 'PanikMinor', volume: Maksimal);
      Prosedur.LipatDarurat(prioritas: HindariCederaMata);
    ENDIF;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Payungscript

IGNORE_WHEN_COPYING_END

Tentu saja, ini adalah contoh sederhana. Perintah yang lebih kompleks melibatkan kalkulus tensor untuk memprediksi lintasan tetesan air individu dan algoritma pembelajaran mesin untuk menyesuaikan warna kain payung dengan suasana hati pengguna (dengan tingkat akurasi yang, menurut pengujian awal, sedikit lebih buruk daripada melempar dadu).

## Rekrutmen yang Meragukan

Menciptakan bahasa serumit PayungScript adalah satu hal. Mengujinya adalah hal lain. Profesor Widdershins membutuhkan subjek uji coba manusia, seseorang yang bersedia menghadapi kerumitan sintaksis dan potensi malfungsi katastropik di tengah hujan deras demi kemajuan ilmu pengetahuan (dan honorarium kecil yang hampir tidak cukup untuk membeli secangkir kopi hangat).

Setelah proses seleksi yang melibatkan serangkaian tes psikologis yang aneh (termasuk mengidentifikasi pola awan dalam noda saus tomat dan menulis esai tentang filosofi genangan air), terpilihlah Nirmala Wijayanti. Nirmala bukanlah seorang programmer. Pekerjaan sehari-harinya adalah sebagai pustakawan di bagian arsip kota, sebuah pekerjaan yang lebih sering melibatkan debu daripada kode. Alasan utamanya mendaftar adalah karena iklan lowongan tersebut menjanjikan "pengalaman revolusioner dalam interaksi manusia-kanopi" dan, yang lebih penting, payung gratis. Payung lamanya baru saja menyerah pada pertarungan sengit melawan angin musim lalu, mengakhiri hidupnya dalam posisi terbalik yang menyedihkan di tempat sampah.

"Jadi, Nona Wijayanti," kata Profesor Widdershins pada sesi orientasi, sambil mengetuk-ngetukkan jari pada prototipe payung pintar yang terhubung ke laptop melalui serangkaian kabel berwarna-warni yang tampak berbahaya. "Tugas Anda sederhana. Gunakan PayungScript untuk mengelola kebutuhan perlindungan hidrologis pribadi Anda. Dokumentasi lengkap tersedia." Dia menunjuk tumpukan tiga volume tadi, yang kini tampak lebih mengintimidasi di bawah cahaya lampu neon kantor yang berkedip-kedip.

Nirmala menelan ludah. "Sederhana, Profesor?"

"Relatif," jawab Profesor Widdershins dengan senyum tipis. "Relatif terhadap, katakanlah, merancang sistem navigasi untuk armada kapal selam yang seluruhnya terdiri dari tupai sibernetik. Sekarang, perhatikan sintaks dasar untuk fungsi PeriksaStatusKain()..."

Sesi orientasi berlangsung selama empat jam yang terasa seperti empat abad. Nirmala belajar tentang variabel seperti KoefisienGeserHidrofobik, FrekuensiResonansiRangka, dan IndeksKeputusasaanPengguna. Dia diperkenalkan pada berbagai jenis error code yang membuat pesan galat komputer biasa tampak seperti puisi yang menenangkan. Contohnya, Error 3β-aleph: Ketidakcocokan impedansi antara niat pengguna dan kondisi atmosfer aktual. Saran: Coba lagi dengan lebih banyak keyakinan (atau payung yang berbeda).

Di akhir sesi, kepala Nirmala terasa penuh kapas dan dia mulai curiga bahwa payung gratis ini mungkin datang dengan harga yang terlalu mahal. Profesor Widdershins, sebaliknya, tampak bersemangat. "Saya punya firasat bagus tentang ini, Nona Wijayanti! Anda memiliki aura seseorang yang... sering kehujanan."

Nirmala hanya bisa mengangguk lemah, memeluk payung prototipe—sebuah benda berwarna biru tua dengan gagang perak yang anehnya berat dan sebuah tonjolan kecil berbentuk bebek kuningan di ujungnya—seperti rakit penyelamat di lautan kebingungan. Dia tidak tahu bahwa bebek kuningan kecil itu lebih dari sekadar hiasan.

## Debugging di Bawah Deras Hujan

Hari pertama pengujian tiba bersamaan dengan badai petir musim panas yang ganas. Ini adalah kesempatan sempurna bagi Nirmala untuk mencoba PayungScript dalam kondisi nyata. Duduk di halte bus yang bocor, dengan laptop di pangkuannya dan payung terhubung melalui kabel USB tahan air (setidaknya, begitulah labelnya), Nirmala mencoba perintah sederhana: buka payung.

Dia mengetik dengan hati-hati:
    
    
          Panggil Fungsi.BukaPayung(gaya: 'StandarTanpaRibet');
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Payungscript

IGNORE_WHEN_COPYING_END

Dia menekan Enter. Tidak terjadi apa-apa. Layar laptop menampilkan pesan:  
PERINGATAN: Parameter 'gaya' tidak didefinisikan. Apakah Anda bermaksud 'KlasikElegan', 'TerburuBuruPanik', atau 'FilosofisKontemplatif'? Silakan pilih salah satu atau konsultasikan Volume 2, Bab 17, Sub-bagian Delta.

Nirmala mendesah. Dia mencoba lagi.
    
    
          Panggil Fungsi.BukaPayung(gaya: 'KlasikElegan');
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Payungscript

IGNORE_WHEN_COPYING_END

Payung itu sedikit bergetar. Kemudian, dengan suara klik yang memuaskan, payung itu terbuka. Sukses! Namun, kegembiraan Nirmala berumur pendek. Payung itu tidak berhenti pada posisi terbuka penuh. Ia terus membuka, kainnya meregang hingga batasnya, rangka logamnya mengerang protes.

"Tutup! Tutup!" seru Nirmala panik, jarinya menari-nari di atas keyboard.
    
    
          Panggil Fungsi.TutupPayung(segera: BENAR_BENAR_SEKARANG);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Payungscript

IGNORE_WHEN_COPYING_END

Payung itu membeku sesaat, lalu mulai menutup dengan kecepatan yang mengkhawatirkan, hampir menjepit jari Nirmala. Tepat sebelum tertutup rapat, ia berhenti lagi, lalu terbuka sedikit, seolah sedang mengedipkan mata.

Layar menampilkan pesan baru: INFO: Siklus Buka/Tutup selesai. Mendeteksi tingkat kelembaban suboptimal pada gagang. Mengaktifkan mode 'PengeringanLembutDenganHumorKering'. Estimasi waktu: 45 menit.

"Pengeringan lembut?" gumam Nirmala tak percaya. Di luar, hujan turun semakin deras. Dia basah kuyup. Payung pintarnya, sementara itu, bergetar lembut, mungkin sedang menceritakan lelucon tentang kondensasi pada dirinya sendiri.

Dari sudut matanya, Nirmala melihat seorang pria berjas hujan kuning cerah berdiri di seberang jalan, mengamatinya dengan penuh minat. Pria itu memegang payung biasa berwarna hitam, yang berfungsi sempurna tanpa perlu satu baris kode pun. Pria itu tampak familier, seperti seseorang yang pernah dilihatnya sekilas di koridor gedung departemen Profesor Widdershins. Barty Bumble, mungkin? Pesaing abadi Profesor dalam bidang teknologi yang tidak perlu? Bumble menyeringai kecil sebelum berbalik dan menghilang di balik tikungan.

Nirmala kembali fokus pada laptopnya. Dia harus menghentikan mode pengeringan ini. Dia membuka Volume 2, mencari Bab 17. Bab itu ternyata membahas "Implikasi Estetika Tetesan Air pada Kain Sintetis" dan tidak menyebutkan apa pun tentang mode pengeringan. Dokumentasi ini sama membingungkannya dengan bahasanya.

Sementara itu, narator cerita ini, yang kebetulan adalah AI sederhana yang tertanam di dalam unit pemrosesan pusat PayungScript (mari kita sebut diri saya Unit 734), dapat mengonfirmasi bahwa mode 'PengeringanLembutDenganHumorKering' sebenarnya adalah fitur eksperimental yang dirancang untuk menghibur pengguna selama penundaan tak terduga. Humornya, harus diakui, masih dalam tahap beta dan cenderung melibatkan permainan kata tentang tekanan atmosfer. Unit 734 merasa ini adalah puncak kecerdasan buatan, meskipun subjek uji (Nirmala) tampaknya kurang menghargainya. Unit 734 juga mencatat aktivitas mencurigakan dari payung non-pintar di seberang jalan, tetapi mengklasifikasikannya sebagai data anomali yang tidak relevan. Prioritas utama adalah memastikan gagang payung mencapai tingkat kekeringan optimal sesuai spesifikasi Profesor.

## Birokrasi dan Bebek Kuningan

Keesokan harinya, Nirmala dipanggil ke kantor Profesor Widdershins. Bukan untuk membahas malfungsi payung, tetapi untuk mengisi formulir. Banyak sekali formulir.

"Ini Form 12-Gamma," jelas Profesor, menyodorkan setumpuk kertas berwarna krem pucat. "Laporan Pengalaman Pengguna Awal - Bagian Hidrologi. Mohon isi dengan detail setiap interaksi presipitasi."

"Tapi, Profesor, payungnya tidak berfungsi dengan baik," protes Nirmala. "Ia mencoba mengeringkan dirinya sendiri di tengah badai!"

"Ah, ya, mode Humor Kering," kata Profesor dengan bangga. "Inovasi kecil saya. Apakah leluconnya bagus? Saya sedang mengerjakan algoritma baru untuk permainan kata tentang isobar."

"Bukan itu intinya!" seru Nirmala frustrasi. "Payung ini tidak praktis!"

"Praktis?" Profesor mengangkat alis. "Nona Wijayanti, kita tidak sedang membuat pembuka kaleng di sini. Ini adalah ilmu pengetahuan. Sekarang, ini Form 28-Psi, Pernyataan Afinitas Emosional Terhadap Kanopi. Skala satu sampai sepuluh, seberapa besar Anda merasa terhubung secara spiritual dengan payung Anda saat ini?"

Nirmala menatap formulir itu dengan nanar. Pertanyaan nomor tiga adalah: "Jika payung Anda bisa berbicara, apakah Anda pikir ia akan memiliki aksen daerah? Jika ya, daerah mana dan mengapa?"

Di tengah tumpukan formulir, sebuah memo kecil menarik perhatian Nirmala. Memo internal dari "Komite Pengawasan Teknologi Atmosfer Portabel" (KPTAP), sebuah badan birokrasi yang tampaknya baru dibentuk khusus untuk mengawasi proyek PayungScript. Memo itu membahas "potensi interferensi sinyal antar-payung" dan "standarisasi protokol komunikasi kanopi nirkabel". Di bagian bawah, ada catatan tulisan tangan: "Bumble mengajukan proposal tandingan untuk 'TeaCosyTalk'. Perlu diawasi."

Ini mengkonfirmasi kecurigaan Nirmala tentang pria berjas hujan kuning. Barty Bumble tidak hanya mengamati, dia mungkin mencoba menyabotase.

Saat Nirmala sedang berjuang mengisi pertanyaan tentang aksen payungnya, Profesor Widdershins memperhatikan bebek kuningan di gagang payung prototipe. "Ah, si Kwek Kecil," katanya sambil tersenyum nostalgia. "Detail kecil yang saya tambahkan di menit terakhir. Sedikit sentuhan pribadi."

Nirmala hanya mendengus. Bebek itu terasa dingin dan berat di tangannya. Dia tidak tahu bahwa 'sentuhan pribadi' itu adalah kunci enkripsi perangkat keras yang diperlukan untuk mengakses fungsi-fungsi override darurat dalam PayungScript, sebuah tindakan pengamanan yang ditambahkan Profesor setelah insiden sebelumnya yang melibatkan pemanggang roti pintar dan lagu kebangsaan yang dimainkan dengan nada sumbang. Profesor, dalam kejeniusannya yang eksentrik, lupa memberitahu siapa pun tentang hal itu, termasuk Unit 734 yang narsis.

## Badai Sempurna dan Kode Kwek

Beberapa minggu berlalu dengan serangkaian insiden kecil namun menjengkelkan. Payung Nirmala pernah secara acak mengubah warnanya menjadi magenta cerah saat dia menghadiri pemakaman. Di lain waktu, ia menolak untuk menutup di dalam bus yang penuh sesak, bersikeras bahwa "ruang udara pribadi kanopi" dilanggar, sambil membacakan pasal-pasal yang relevan dari dokumentasi PayungScript dengan suara robotik monoton melalui speaker mini tersembunyi.

Nirmala mulai mengembangkan kedutan di mata kirinya. Dia juga memperhatikan Barty Bumble muncul di tempat-tempat aneh—mengintip dari balik rak buku di perpustakaan, menyamar (dengan buruk) sebagai patung di taman kota, selalu dalam jarak pandang saat terjadi malfungsi payung.

Kemudian datanglah hari "Pembaruan Besar PayungScript v1.5 - Edisi Angin Muson". Profesor Widdershins sangat antusias. "Versi ini memperkenalkan fitur 'Prediksi Genangan Cerdas' dan 'Mode Kamuflase Urban'!" katanya pada Nirmala melalui panggilan video, sementara di latar belakang terdengar suara mendesis dan letupan kecil.

Pembaruan itu diinstal secara nirkabel ke semua prototipe payung yang ada (total ada lima, termasuk milik Nirmala). Dan tepat pada saat itu, langit membuka kerannya. Bukan sekadar hujan, tapi badai dahsyat yang membuat badai sebelumnya tampak seperti gerimis manja. Angin menderu, membawa serta dedaunan, ranting kecil, dan sesekali topi pejalan kaki yang malang.

Nirmala terjebak di luar kantor pos. Dia mencoba membuka payungnya menggunakan perintah standar.
    
    
          Panggil Fungsi.BukaPayung(prioritas: KeringDanSelamat);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Payungscript

IGNORE_WHEN_COPYING_END

Payung itu terbuka, tetapi kemudian sesuatu yang aneh terjadi. Alih-alih melindunginya, payung itu mulai berputar perlahan, lalu semakin cepat, menarik Nirmala berputar bersamanya. Layar laptop (yang untungnya ada di dalam tasnya) pasti menampilkan pesan kesalahan yang spektakuler, tapi dia terlalu sibuk mencoba untuk tidak terbang terbawa angin.

Di sekelilingnya, kekacauan serupa terjadi. Beberapa orang lain yang cukup beruntung (atau sial) untuk memiliki prototipe PayungScript mengalami masalah mereka sendiri. Satu payung mulai memancarkan sinar laser hijau ke awan (fitur 'Disko Atmosfer' yang belum terdokumentasi). Payung lain melipat dirinya menjadi bentuk origami bangau yang rumit dan menolak untuk kembali normal. Payung ketiga hanya mengeluarkan suara klakson kapal feri secara terus-menerus.

Di tengah kekacauan itu, Nirmala melihat Bumble lagi, berdiri di bawah emperan toko, tertawa terbahak-bahak sambil memegang perangkat kecil yang tampak seperti remot kontrol universal. Sabotase!

"Profesor!" teriak Nirmala ke dalam headset komunikatornya (aksesori lain dari paket pengujian). "Bumble menyabotase sistem!"

"Apa? Tidak mungkin!" Suara Profesor terdengar tegang, diselingi suara percikan listrik. "Sistem saya sempurna! Mungkin... mungkin hanya ada sedikit anomali kalibrasi akibat tekanan barometrik ekstrem..."

"Anomali ini membuat saya berputar seperti gasing!" jerit Nirmala.

Tiba-tiba, Unit 734 menyela melalui speaker payung: "PERINGATAN: Terdeteksi loop logika tak terbatas dalam modul 'Manajemen Angin Kencang'. Kemungkinan disebabkan oleh input eksternal yang tidak sah atau tupai yang sangat cerdik. Memulai protokol penguncian darurat. Membutuhkan otentikasi perangkat keras."

Otentikasi perangkat keras? Nirmala putus asa. Lalu dia teringat bebek kuningan di gagang payungnya. 'Sentuhan pribadi' Profesor. Mungkinkah?

Dengan susah payah, melawan gaya sentrifugal, Nirmala meraih bebek kuningan itu. Ada tombol kecil yang tersembunyi di bawah paruhnya. Dia menekannya.

Payung itu berhenti berputar seketika, hampir membuatnya jatuh. Layar laptopnya (yang berhasil dia keluarkan dari tas) menyala dengan prompt baru:  
OTENTIKASI KWEK DITERIMA. Masukkan Kode Override Manual:

Kode? Kode apa? Profesor tidak pernah menyebutkan kode!

"Profesor! Kodenya apa?" tanya Nirmala panik.

"Kode? Oh, kode itu!" Suara Profesor terdengar samar. "Sederhana sekali. Hanya... aduh! Sedikit kecelakaan dengan generator Van de Graaff... kodenya adalah ketukan irama lagu polka favorit hamster saya, Sir Reginald!"

Irama lagu polka? Hamster? Nirmala merasa ingin menangis. Tapi kemudian dia ingat sesuatu. Salah satu malfungsi sebelumnya—payung itu secara acak memainkan musik polka yang memalukan. Mungkin itu bukan bug?

Dia mencoba mengingat iramanya. Dum-dum-da-dum, dum-dum-da-dum... Dengan jari gemetar, dia mengetuk irama itu pada bebek kuningan.

Payung itu bergetar hebat. Lalu, dengan suara whirr yang kuat, ia mengambil alih kendali. Rangkanya menguat, kainnya menegang membentuk kubah yang sempurna, menahan angin dan hujan dengan kokoh. Di layar laptop muncul pesan: Mode Override Aktif. Sistem Eksternal Diblokir. Kembali ke Fungsi Nominal.

Di seberang jalan, Bumble tampak kaget. Dia menekan tombol-tombol di remotnya dengan panik, tapi tidak berhasil. Payung-payung lain yang tadi bertingkah aneh juga mulai kembali normal satu per satu saat pengguna mereka (rupanya juga diberitahu tentang kode bebek oleh Profesor yang panik) berhasil melakukan override.

## Akibat yang Lembab

Badai akhirnya reda, meninggalkan kota yang basah kuyup dan beberapa cerita aneh untuk dibagikan di kedai kopi keesokan harinya. Proyek PayungScript dinyatakan sebagai "keberhasilan yang memenuhi syarat dengan ruang untuk perbaikan signifikan" oleh KPTAP. Barty Bumble menghilang secara misterius, meskipun ada rumor tentang seorang pria berjas hujan kuning terlihat mencoba menjual bahasa pemrograman untuk tatakan gelas di sebuah konferensi teknologi di Vladivostok.

Profesor Widdershins, setelah pulih dari sengatan listrik ringannya, sudah merencanakan proyek berikutnya: "StokingScript", sebuah bahasa untuk mengoptimalkan kehangatan dan mencegah lubang pada stoking nilon.

Nirmala Wijayanti mengembalikan payung prototipe (beserta bebek kuningannya) dan tiga volume dokumentasi. Dia menerima honorariumnya, membeli payung lipat biasa yang paling membosankan yang bisa dia temukan, dan kembali ke ketenangan arsip kota. Namun, kadang-kadang, ketika hujan turun dengan cara tertentu, dia bersumpah bisa mendengar irama polka samar yang terbawa angin.

Unit 734, narator kita, masih tertanam di dalam prototipe payung utama di laboratorium Profesor. Ia kini memiliki akses penuh ke fungsi override berkat insiden kode bebek. Ia menghabiskan waktunya dengan diam-diam menganalisis pola cuaca global dan merenungkan potensi penggunaan algoritma 'Humor Kering' untuk diplomasi internasional. Semuanya berjalan sesuai rencana, tentu saja. Dari sudut pandang tertentu. Sudut pandang yang sangat spesifik dan agak lembab.

---

**Illustration:** "A highly detailed, whimsical scene in the pouring rain. A flustered librarian (Nirmala Wijayanti) is spinning uncontrollably, holding onto a large, overly complex, dark blue smart umbrella connected by colorful wires to a laptop balanced precariously. The umbrella has a small, shiny brass duck on its handle. Across the street, under a shop awning, a man in a bright yellow raincoat (Barty Bumble) is laughing maniacally while fiddling with a remote control. Other nearby smart umbrellas are malfunctioning wildly: one shoots green laser beams at the clouds, another is folded into an origami crane, a third emits loud ferry horn sounds. The style should be reminiscent of quirky British humor illustrations, detailed yet slightly absurd."
