# Hari Kehancuran Finansial Berkode Warna

## Prolog Sintaks Rusak

Pratama Wiryoatmojo menatap layar monitornya dengan nanar. Bukan tatapan nanar biasa yang dialami pekerja kantoran pada Senin pagi setelah akhir pekan yang melibatkan terlalu banyak mi instan dan penyesalan eksistensial ringan—oh tidak, ini tatapan nanar tingkat lanjut. Tatapan nanar level bencana. Tatapan nanar yang biasanya hanya terlihat pada wajah kapten kapal tanker minyak yang baru menyadari bahwa ia lupa menutup keran utama dan sedang menuju langsung ke satu-satunya peternakan flamingo Arktik di dunia. Di layar Pratama, kode CSS sedang melakukan pemberontakan terbuka.

Tugas Pratama, secara teori, sederhana: menyelesaikan sentuhan akhir pada "Monokrom: Edisi Malapetaka Nusantara", permainan papan terbaru dari Divisi Pengembangan Produk Super-Ambisius (dan agak dipertanyakan secara moral) PT Mega Jaya Gemilang Sentosa Abadi Sejahtera Makmur (atau PT MJGSASM, karena bahkan direksi pun menyerah mencoba mengucapkannya). Namun, dalam praktiknya, tugas ini lebih mirip mencoba mengajarkan tarian balet kepada sekawanan lemming yang sedang mengonsumsi minuman energi berkafein tinggi di tepi jurang.

Permainan itu sendiri adalah ide gila dari atasannya, Ibu Perwita Gandasuli. Seorang wanita yang memandang dunia melalui lensa spreadsheet Excel dan diagram alir bencana alam. Konsepnya: Monopoli, tetapi alih-alih membeli properti, Anda membeli polis asuransi untuk berbagai potensi kiamat lokal. Mulai dari "Letusan Gunung Merapi Skala Rendah yang Hanya Mengganggu Siaran Sinetron Favorit Anda" hingga "Tsunami Kecap Manis Raksasa yang Mengancam Sentra Produksi Tempe Nasional". Dan alih-alih membangun rumah dan hotel, Anda membangun bunker dan pusat evakuasi berteknologi tinggi (yang, anehnya, masih harus membayar pajak bumi dan bangunan).

Masalahnya bukan pada konsep gilanya—Pratama sudah kebal dengan ide-ide Ibu Perwita sejak insiden "Kalender Meja Motivasi: Edisi Kepunahan Massal". Masalahnya adalah Ibu Perwita bersikeras bahwa semua elemen visual permainan, mulai dari kartu Dana Umum (sekarang Dana Tanggap Darurat) hingga desain uang kertas (yang menampilkan wajah para ilmuwan cuaca yang tampak cemas), harus dihasilkan secara dinamis menggunakan HTML dan CSS, lalu dicetak oleh printer kantor yang sangat tua dan temperamental bernama Leximark XII.

"Efisiensi, Pratama! Fleksibilitas!" seru Ibu Perwita dalam rapat terakhir, sambil mengelus Capybara peliharaannya, Margin, yang duduk tenang di kursi rapat sendiri. "Bayangkan jika kita perlu mengubah warna zona merah banjir rob secara real-time berdasarkan data BMKG terbaru? Dengan CSS, kita bisa! Tinggal ubah #FF0000 menjadi #CC0000! Brilian, bukan?"

Pratama tidak berpikir itu brilian. Dia pikir itu resep untuk sakit kepala migrain permanen dan kemungkinan pemberontakan mesin cetak. Dan sekarang, CSS itu tampaknya memang sedang memberontak. Baris kode yang seharusnya hanya mengatur sudut lengkung kartu Kesempatan (sekarang Kartu Kejadian Tak Terduga), entah bagaimana malah menyebabkan seluruh tata letak papan permainan digitalnya bergeser tujuh piksel ke kiri setiap kali ia mencoba menambahkan komentar.
    
    
          /* Tolong jangan geser lagi, dasar elemen bandel! */
    .kartu-kejadian {
      border-radius: 8px;
      background-color: var(--warna-peringatan-waspada);
      /* Kenapa kamu geser terus sih?! */
      position: relative;
      left: 7px; /* INI SEHARUSNYA TIDAK DI SINI! */
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Pratama menghela napas panjang, aroma kopi basi dan keputusasaan memenuhi bilik kerjanya yang sempit. Di sudut ruangan, Leximark XII berdengung pelan, lampu statusnya berkedip-kedip dengan pola yang tampak mencurigakan, seolah sedang merencanakan sesuatu yang jahat. Di mejanya, di sebelah tumpukan buku panduan CSS usang, tergeletak sebuah benda aneh: miniatur bangunan apartemen yang setengah runtuh, terbuat dari resin abu-abu. Itu adalah salah satu prototipe token pemain 'Bencana Struktural' yang ditolak Ibu Perwita karena "kurang memiliki pizzazz kehancuran". Pratama menyimpannya sebagai pengingat akan absurditas pekerjaannya.

## Margin dan Markup

Pintu kantor Pratama terbuka tanpa ketukan. Ibu Perwita masuk, langkahnya tegas dan efisien, seolah sedang berbaris menuju pertemuan darurat PBB mengenai invasi alien. Margin, si Capybara, mengikutinya dengan tenang, kuku-kuku kecilnya berketukan lembut di lantai linoleum.

"Pratama!" suara Ibu Perwita memecah keheningan, setajam perintah !important dalam CSS. "Bagaimana progres 'Proyek Kiamat Kecil Kita'? Jadwal peluncuran tinggal 48 jam! Para investor sudah tidak sabar ingin mensimulasikan kehancuran finansial mereka sendiri!"

Pratama buru-buru menekan Alt+Tab, menyembunyikan jendela kode yang memberontak di balik spreadsheet anggaran fiktif. "Hampir selesai, Bu Perwita! Tinggal beberapa penyesuaian minor pada palet warna zona bahaya dan memastikan ikon 'Invasi Belalang Radioaktif' tidak terlihat terlalu imut."

Ibu Perwita menyipitkan matanya. Dia memiliki kemampuan luar biasa untuk mendeteksi ketidaksesuaian sekecil apa pun, seolah matanya dilengkapi dengan validator W3C bawaan. "Minor? Pratama, dalam bisnis manajemen risiko bencana, tidak ada yang namanya 'minor'. Hanya ada 'terkendali sementara' dan 'oh tidak, semuanya terbakar'. Pastikan CSS-nya solid. Saya tidak mau ada padding yang tidak terduga menyebabkan tsunami virtual di properti Pantai Indah Kapuk milik Pak Dirga."

"Tentu, Bu. Solid seperti fondasi beton bertulang," gumam Pratama, sambil dalam hati berdoa agar properti CSS position: absolute; tidak memutuskan untuk secara spontan berubah menjadi position: everywhere-at-once;.

Margin mendekati meja Pratama dan mulai mengendus miniatur bangunan runtuh dengan penuh minat.

"Margin sepertinya menyukai prototipe itu," kata Ibu Perwita, nadanya sedikit melunak. "Mungkin kita bisa menjadikannya token 'Keberuntungan Buruk'? Setiap kali pemain mendarat di petak tertentu, mereka harus menempatkan Margin di properti termahal mereka, yang secara otomatis menurunkan nilai sewanya sebesar... katakanlah, 37.5%? Angka yang bagus, ada unsur ketidakpastian di sana."

"Itu... ide yang menarik, Bu," jawab Pratama, mencoba membayangkan bagaimana menjelaskan aturan 'Efek Depresiasi Capybara' dalam buku manual. "Tapi saya rasa kita sudah cukup banyak mekanisme bencana saat ini."

"Omong kosong!" balas Ibu Perwita. "Tidak pernah ada kata cukup untuk bencana! Itu inti dari permainan ini! Ngomong-ngomong, Dimas akan datang sebentar lagi untuk sesi playtesting terakhir. Pastikan semuanya siap. Dia sangat... berdedikasi."

Pratama menelan ludah. Dimas Katrok, sang playtester "berdedikasi". Terakhir kali Dimas menguji prototipe permainan strategi militer Ibu Perwita, dia mencoba memberlakukan jam malam sungguhan di kompleks perkantoran dan menggali parit di sekitar mesin kopi. "Dedikasi" Dimas seringkali berbatasan tipis dengan delusi skala penuh.

"Siap, Bu," kata Pratama, berusaha terdengar meyakinkan.

Ibu Perwita mengangguk puas. "Bagus. Ingat, Pratama. Kegagalan bukanlah pilihan. Kecuali jika itu adalah bagian dari mekanik permainan yang telah dirancang dengan cermat dan dikenai premi asuransi yang sesuai." Dengan itu, dia berbalik, Margin mengikutinya, dan mereka menghilang secepat mereka muncul, meninggalkan Pratama sendirian lagi dengan kode CSS-nya yang membangkang dan firasat buruk yang semakin menguat.

## Kedatangan Sang Ahli Strategi Bencana

Dimas Katrok tiba tepat pukul sepuluh pagi, mengenakan helm konstruksi berwarna kuning cerah dan rompi oranye berpendar, meskipun matahari bahkan belum mencapai puncaknya dan bahaya terdekat hanyalah potensi tersandung kabel printer. Di tangannya tergenggam sebuah papan klip besar yang penuh dengan catatan-catatan yang ditulis dengan spidol merah tebal.

"Lapor, Komandan Pratama!" seru Dimas dengan suara menggelegar, memberi hormat dengan kaku. "Agen Lapangan Katrok siap untuk simulasi Fase Tujuh: Eskalasi Krisis Tak Terkendali!"

Pratama memijat pelipisnya. "Pagi, Dimas. Tidak perlu formalitas. Ini hanya permainan papan, ingat?"

Mata Dimas berkilat di balik kacamata bacanya yang sedikit miring. "Setiap simulasi adalah medan pertempuran, Komandan! Setiap dadu yang dilempar adalah keputusan strategis! Setiap kartu Kejadian Tak Terduga adalah potensi perubahan paradigma!" Dia menepuk papan klipnya. "Saya sudah mempelajari manual revisi 4.2b. Saya siap menghadapi 'Serangan Jamur Lumut Agresif Pemakan Aspal' dan 'Anomali Birokrasi yang Menyebabkan Pajak Anda Berlipat Ganda Secara Eksponensial'."

"Bagus," kata Pratama datar. "Kalau begitu, mari kita mulai. Ibu Perwita ingin kita menguji keseimbangan mekanisme 'Likuidasi Aset Panik' dan memastikan font untuk kartu 'Anda Bangkrut Total dan Harus Menjual Ginjal di Pasar Gelap (Metaforis)' cukup terbaca."

Mereka duduk di meja kecil yang disiapkan Pratama. Papan permainan versi cetak terbaru—hasil perjuangan heroik melawan Leximark XII pagi itu—terbentang di antara mereka. Warnanya sedikit pudar di beberapa bagian, dan ada garis ungu tipis yang aneh melintang diagonal di petak "Penjara (Karantina Wajib Akibat Wabah Misterius)". Pratama memilih mengabaikannya.

"Saya pilih token Bunker Bawah Tanah Mewah," kata Dimas, mengambil bidak berbentuk kubah logam kecil. "Posisi pertahanan terbaik."

Pratama mengambil token miniatur bangunan runtuh yang tadi diendus Margin. "Saya pakai ini saja. Anggap saja sebagai pengingat akan kerapuhan eksistensi urban."

Dimas menatapnya dengan curiga. "Pilihan token yang pesimis, Komandan. Apakah Anda sudah menyerah sebelum perang dimulai?"

"Ini bukan perang, Dimas. Ini permainan. Mari kita lempar dadu."

Permainan dimulai dengan cukup normal, jika 'normal' bisa digunakan untuk menggambarkan permainan di mana Anda bisa terkena denda karena "Gagal Memprediksi Arah Angin Puting Beliung dengan Benar" atau mendapatkan bonus karena "Berhasil Menjual Paket Wisata Bencana Gunung Meletus". Dimas bermain dengan intensitas seorang jenderal yang merencanakan invasi Normandia, mencatat setiap pergerakan, menghitung probabilitas setiap potensi malapetaka, dan sesekali bergumam tentang "optimalisasi rantai pasokan bantuan logistik".

Pratama, di sisi lain, lebih fokus pada bagaimana elemen-elemen permainan itu muncul di layar komputernya saat ia mencoba melakukan penyesuaian CSS terakhir secara live. Setiap kali Dimas menarik Kartu Kejadian Tak Terduga, Pratama harus memastikan kartu yang sesuai muncul dengan benar di antarmuka digital yang terhubung ke printer.

Masalah dimulai ketika Dimas mendarat di petak "Kesalahan Pengkodean Infrastruktur Kritis". Menurut aturan, dia harus menarik kartu dari tumpukan khusus 'Bencana Digital'. Kartu teratas berbunyi: "Kesalahan Parsing HTML: Tag <body> Anda Tidak Tertutup Dengan Benar. Kehilangan Struktur Fundamental. Mundur 3 Petak dan Bayar Denda Perbaikan Kode."

"Hah! Sabotase digital!" seru Dimas. "Pasti ulah peretas dari Sindikat Properti Murah!" Dia memundurkan token bunkernya tiga petak.

Tapi di layar Pratama, sesuatu yang aneh terjadi. Saat ia mencoba menampilkan kartu digital itu, seluruh stylesheet situs web internal PT MJGSASM yang sedang ia buka di tab lain—yang berisi data karyawan rahasia dan laporan keuangan kuartalan—tiba-tiba mulai berkedip-kedip antara hitam dan putih, seolah sedang mengalami serangan panik visual. Font berubah menjadi Comic Sans. Margin di setiap elemen menjadi negatif.

"Eh, sebentar," gumam Pratama, jemarinya terbang di atas keyboard, mencoba membatalkan apa pun yang baru saja terjadi. Dia mengetikkan perintah Ctrl+Z dengan panik, tetapi layar hanya menampilkan pesan kesalahan samar: Error 418: I'm a teapot (and I'm having a CSS crisis).

Di sudut ruangan, Leximark XII mengeluarkan suara clunk keras, diikuti serangkaian bunyi bip-bip-bip melengking yang tidak menyenangkan. Lampu statusnya kini berkedip merah menyala.

## Pemberontakan Mesin Cetak dan Ketidakstabilan Struktural

"Apa itu?" tanya Dimas, mendongak dari papan permainan, helm kuningnya sedikit miring. "Apakah itu bagian dari simulasi? Serangan Siber Sonik?"

"Saya rasa tidak," jawab Pratama cemas, matanya terpaku pada printer yang kini tampak bergetar pelan. "Leximark sepertinya... tidak senang."

Tiba-tiba, printer itu mulai mencetak dengan kecepatan gila. Kertas keluar berlembar-lembar, bukan berisi desain kartu permainan atau laporan anggaran, melainkan baris-baris kode CSS yang kacau, simbol-simbol aneh, dan sesekali, gambar Capybara yang digambar dengan gaya ASCII art, mengenakan topi bajak laut.
    
    
          <html><head><style> body { animation: panic 0.1s infinite; } @keyframes panic { 0% { background-color: #FFF; } 50% { background-color: #000; color: lime; font-family: "Wingdings"; } 100% { background-color: #FFF; } } .capybara-pirate { display: block !important; font-size: 500px; text-align: center; } </style></head><body> <!-- MARGIN WAS HERE --> </body></html>
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

"Kode... kode pemberontak!" pekik Pratama. "Dia menimpa stylesheet global!"

Dimas melompat berdiri, menjatuhkan papan klipnya. "Dia? Siapa 'dia'? Apakah ini entitas AI jahat yang disebutkan dalam skenario 'Kecerdasan Buatan Mengambil Alih Pasokan Listrik Nasional'?"

"Bukan! Maksudku printernya!"

Leximark XII mengeluarkan suara gerinda yang mengerikan, lalu berhenti mencetak. Baki kertasnya terbuka dengan bunyi klik keras, dan dari dalamnya, bukan kertas, melainkan miniatur bangunan runtuh milik Pratama—yang entah bagaimana bisa masuk ke sana—terlempar keluar, mengenai tumpukan buku panduan CSS dan menjatuhkannya ke lantai.

Pada saat yang sama, layar monitor Pratama menjadi hitam pekat, hanya menyisakan satu baris teks hijau berpendar di tengah:

SYSTEM OVERRIDE: INITIATING STYLE PROTOCOL 'KERUNTUHAN-TOTAL'. DISPLAY: SLIGHTLY-ASKEW;

Pratama teringat baris kode aneh yang dilihatnya tadi pagi. .keruntuhan-total { display: slightly-askew; }. Itu adalah kelas CSS iseng yang ia buat beberapa minggu lalu saat sedang bosan, mencoba membuat elemen div miring beberapa derajat tanpa menggunakan transform: rotate(). Dia yakin sudah menghapusnya. Rupanya tidak. Dan entah bagaimana, printer atau sistem atau entitas kosmik CSS yang sedang marah telah mengaktifkannya.

"Slightly askew?" gumam Pratama. "Apa artinya itu?"

Jawabannya datang dalam bentuk getaran pelan yang terasa di lantai. Kemudian, rak buku di sudut ruangan sedikit miring ke kanan. Lukisan motivasi di dinding ("Hari Ini Adalah Kesempatan Baru Untuk Menghindari Bencana!") juga miring beberapa derajat. Bahkan bilik kerja Pratama sendiri terasa... agak condong.

"Komandan!" seru Dimas, matanya melebar di balik helmnya. "Integritas struktural terganggu! Ini bukan simulasi lagi! Ini... ini properti display: slightly-askew; yang diaplikasikan ke dunia nyata!"

Pratama menatap Dimas, lalu ke miniatur bangunan runtuh di lantai, lalu ke printernya yang kini diam membisu, lampu statusnya padam. Logika berteriak bahwa ini tidak mungkin. CSS tidak bisa mempengaruhi dunia fisik. Tapi logika juga mengatakan bahwa Capybara tidak seharusnya memiliki kursi sendiri dalam rapat direksi. Di dunia PT MJGSASM, batas antara kode dan kekacauan, antara simulasi dan realitas, tampaknya sangat tipis dan mungkin ditulis dengan properti border: 1px dashed rgba(255,0,0,0.5);.

Pintu kantor terbuka lagi. Ibu Perwita berdiri di sana, alisnya terangkat. "Pratama, Dimas, apa yang terjadi di sini? Saya merasakan getaran aneh di ruang rapat. Dan kenapa meja saya tiba-tiba miring 3.7 derajat ke barat daya? Apakah ini bagian dari fitur 'Gempa Bumi Mikro Tak Terduga' yang baru?"

Sebelum Pratama bisa menjawab, Margin, yang berdiri di samping Ibu Perwita, mengeluarkan suara klik kecil yang aneh dari mulutnya. Lalu, dengan kelincahan yang mengejutkan untuk seekor hewan pengerat besar, ia melompat ke atas Leximark XII yang mati, mengendus port USB-nya sejenak, lalu menggigit kabel daya printer itu hingga putus dengan sekali sentakan rahang yang kuat.

Seketika, getaran berhenti. Rak buku kembali lurus. Lukisan kembali normal. Bilik kerja Pratama terasa solid kembali. Semuanya kembali seperti semula, kecuali kabel printer yang terputus dan ekspresi puas di wajah Margin.

## Resolusi Tak Terduga dan Catatan Kaki Digital

Hening menyelimuti ruangan, hanya dipecah oleh suara kunyahan pelan Margin pada sisa-sisa kabel printer.

Ibu Perwita adalah yang pertama memecah keheningan. "Margin! Nakal!" tegurnya, meskipun tidak ada kemarahan sungguhan dalam suaranya. "Kamu tahu kabel itu mahal!" Dia menoleh ke Pratama dan Dimas. "Baiklah, jelaskan."

Pratama, masih sedikit terguncang, mencoba merangkai kata. "Sepertinya... ada sedikit ketidakcocokan antara driver printer, kode CSS permainan, dan mungkin... hukum fisika fundamental, Bu."

Dimas mengangguk setuju. "Anomali struktural berbasis kode, Bu Perwita! Serangan CSS lintas dimensi! Tapi berhasil dinetralisir oleh intervensi taktis dari Agen Margin!"

Ibu Perwita memandang dari Pratama ke Dimas, lalu ke Margin yang kini membersihkan kumisnya, lalu ke miniatur bangunan runtuh di lantai. Ekspresinya sulit dibaca. Akhirnya, dia berkata, "Jadi, printer ini, yang dipicu oleh CSS permainan kita, hampir meruntuhkan gedung ini?"

"Secara... teknis... mungkin, Bu," jawab Pratama hati-hati.

"Dan Capybara saya menghentikannya dengan memakan kabelnya?"

"Tampaknya begitu, Bu."

Senyum tipis tersungging di bibir Ibu Perwita. "Brilian! Ini bukan bug, ini fitur! Kita bisa memasarkannya! 'Monokrom: Edisi Malapetaka Nusantara - Sekarang dengan Risiko Struktural Dunia Nyata!' Pikirkan publisitasnya!"

Pratama ingin membantah, ingin mengatakan bahwa itu adalah ide terburuk yang pernah ia dengar (dan mengingat ide-ide Ibu Perwita sebelumnya, itu pencapaian tersendiri). Tapi dia terlalu lelah. Dan dia curiga miniatur bangunan runtuh itu mulai terlihat sedikit lebih miring lagi.

"Mungkin... kita tunda dulu fitur itu, Bu?" usul Pratama. "Fokus pada peluncuran standar?"

Ibu Perwita tampak berpikir sejenak. "Baiklah. Tapi catat ide itu untuk Edisi Deluxe. Dimas, laporan playtesting?"

Dimas segera mengambil sikap tegak. "Simulasi berjalan sesuai parameter yang tidak terduga, Bu! Mekanisme 'Likuidasi Aset Panik' sangat efektif, terutama ketika dihadapkan pada potensi keruntuhan bangunan literal. Saya sarankan menambahkan kartu 'Sabotase Infrastruktur oleh Hewan Pengerat Heroik'."

"Dicatat," kata Ibu Perwita. "Pratama, pastikan kode CSS itu dibersihkan. Gunakan metode konvensional untuk desain. Tidak ada lagi display: slightly-askew; di properti perusahaan ini." Dia menepuk kepala Margin. "Kerja bagus, Nak. Kamu dapat bonus wortel organik malam ini."

Dengan itu, Ibu Perwita dan Margin pergi, meninggalkan Pratama dan Dimas di tengah kekacauan kertas kode, printer yang rusak, dan perasaan lega yang bercampur dengan kebingungan total.

Pratama menatap miniatur bangunan runtuh itu lagi. Dia mengambilnya dari lantai. Anehnya, benda itu terasa sedikit hangat. Dia bertanya-tanya apakah benda itu, yang sepele dan hampir dibuang, entah bagaimana menjadi fokus dari anomali CSS tadi. Mungkin itu adalah jangkar yang membuat properti slightly-askew tidak sepenuhnya meruntuhkan segalanya. Mungkin juga dia hanya terlalu banyak bekerja dan kurang tidur.

"Jadi, Komandan," kata Dimas, memecah lamunannya. "Mau lanjut main? Saya baru saja menarik dana talangan darurat dari Bank Dunia Maya."

Pratama menghela napas. Dia melirik ke arah pintu, memastikan Ibu Perwita benar-benar pergi. Lalu dia tersenyum tipis. "Oke, Dimas. Tapi kali ini, kita pakai aturan rumah. Tidak ada lagi CSS yang mempengaruhi realitas. Dan token saya sekarang punya kekuatan khusus: 'Imunitas Terhadap Keruntuhan Struktural Berbasis Kode'."

Dimas menyeringai. "Diterima, Komandan. Mari kita hadapi malapetaka ini bersama-sama."

Permainan dilanjutkan, kali ini tanpa getaran aneh atau pemberontakan digital. Namun, setiap kali Pratama melihat miniatur bangunan runtuh di tangannya, dia tidak bisa tidak bertanya-tanya apakah 'Monokrom: Edisi Malapetaka Nusantara' lebih dari sekadar permainan. Mungkin itu adalah peringatan. Atau mungkin hanya produk dari lingkungan kerja yang sangat, sangat aneh, di mana CSS bisa menjadi ancaman nyata dan Capybara adalah garis pertahanan terakhir. Apapun itu, dia memutuskan untuk menyimpan miniatur itu baik-baik. Siapa tahu kapan dibutuhkan lagi.

---

**Illustration:** "An Indonesian office worker named Pratama, looking utterly stressed, sits at his computer desk. The computer screen shows chaotic, glitching CSS code (Error 418: I'm a teapot). Beside him, a playtester named Dimas, wearing a bright yellow construction helmet and orange safety vest, looks alarmed at a very old, slightly smoking office printer (Leximark XII) that has just spat out a small, resin miniature of a collapsed building onto a pile of CSS manuals. In the background, the office room itself (bookshelf, motivational poster) appears subtly tilted or 'slightly askew'. A calm Capybara (Margin) is nonchalantly chewing on the printer's severed power cord near the doorway where an imposing woman (Ibu Perwita) stands looking quizzically at the scene. The overall mood is absurd bureaucratic chaos mixed with low-level technological horror."
