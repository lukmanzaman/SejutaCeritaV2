# Algoritma Pemindah Kaus Kaki Labil

## Angin Yang Sedikit Terlalu Sopan

Kota Katup Angin, secara historis, bukanlah tempat yang terkenal karena anginnya. Namanya, seperti kebanyakan nama tempat yang terdengar puitis, adalah hasil dari kesalahpahaman birokratis di masa lalu yang melibatkan formulir sensus yang salah cetak dan seorang petugas pencatat yang sedikit terlalu bersemangat dengan metafora. Sejatinya, Katup Angin adalah lembah kecil yang tenang, diapit oleh perbukitan landai yang tampaknya sengaja dirancang oleh alam untuk menghalangi hembusan angin yang berarti. Udara di sana cenderung diam, berat, dan penuh dengan aroma pasif dari toko roti lokal yang memanggang roti tawar secara eksklusif sejak tahun 1958.

Namun, sekitar tiga bulan lalu, sesuatu yang ganjil mulai terjadi. Angin mulai bertiup. Bukan angin kencang yang merobohkan papan reklame atau menerbangkan jemuran tetangga ke halaman orang lain (meskipun insiden terakhir ini sesekali terjadi dan menjadi sumber drama lokal yang tak ada habisnya). Bukan. Ini adalah jenis angin yang berbeda. Angin yang… pilih-pilih.

Angin ini datang dalam hembusan-hembusan pendek dan terarah. Kadang ia hanya menggoyangkan satu daun di pohon tertentu, seolah sedang menegur daun itu karena terlalu hijau. Di lain waktu, ia akan berputar lembut di sekitar tong sampah, mengangkat selembar kertas bon belanjaan usang, membawanya melayang anggun sejauh sepuluh meter, lalu menjatuhkannya dengan presisi yang mencurigakan tepat di depan pintu kantor pengelolaan sampah. Pernah suatu kali, angin itu dengan sopan memindahkan topi fedora milik Pak Lurah, yang tertinggal di bangku taman, kembali ke atas kepala patung pendiri kota, sebuah patung perunggu Jenderal Soedirman KW Super yang terkenal miring ke kiri.

Kliwon Saptodirejo, seorang petugas arsip di Balai Kota Katup Angin, divisi Dokumentasi dan Pengelolaan Kertas Bekas (yang ironisnya hampir sepenuhnya digital), adalah salah satu orang pertama yang menyadari ada yang tidak beres. Pekerjaannya melibatkan duduk di ruang bawah tanah yang pengap, dikelilingi oleh server-server berdengung yang menyimpan triliunan byte data sejarah kota yang mungkin tidak akan pernah diakses siapa pun lagi, kecuali mungkin oleh program pencarian otomatis yang sedang bosan. Kliwon memiliki alergi yang unik: bukan pada debu fisik, melainkan pada konsep birokrasi itu sendiri. Setiap kali ia harus mengisi formulir rangkap tiga atau menangani memo antar-departemen yang menggunakan jargon korporat berlebihan, hidungnya akan mulai gatal.

Angin aneh ini menambah daftar ketidaknyamanannya. Ruang arsip bawah tanah seharusnya kedap udara, benteng pertahanan terakhir melawan dunia luar yang penuh serbuk sari dan pendapat orang. Tapi entah bagaimana, hembusan angin mikro ini berhasil menyusup. Suatu pagi, Kliwon menemukan setumpuk formulir cuti tahunan (yang sudah disetujui enam bulan lalu) tertata rapi berdasarkan urutan abjad nama belakang pemohon di atas keyboard-nya, padahal semalam ia yakin meninggalkannya dalam tumpukan acak yang mengkhawatirkan di sudut meja. Di hari lain, sebuah penjepit kertas berwarna merah jambu—yang ia benci karena warnanya terlalu ceria untuk lingkungan kerja yang suram—terbang dari tempatnya di kotak alat tulis dan mendarat dengan bunyi 'klik' yang menyebalkan tepat di tengah layar monitornya.

"Ini tidak alami," gumam Kliwon pada dirinya sendiri, sambil mengamati penjepit kertas itu dengan curiga, seolah benda itu bisa tiba-tiba mengaku siapa dalang di balik semua ini. "Angin tidak seharusnya punya preferensi estetika terhadap alat tulis kantor."

## Penemuan di Direktori Terlupakan

Rutinitas Kliwon Saptodirejo biasanya melibatkan tugas-tugas yang menggugah jiwa seperti memverifikasi apakah file bernama `Laporan_Tahunan_Kegiatan_Memancing_Bersama_Staf_2017_FINAL_REVISI_FIX_BENERAN.docx` benar-benar merupakan versi final, atau mencoba memulihkan email dari tahun 2009 yang berisi lampiran resep rendang legendaris milik istri mantan wakil walikota. Suatu Selasa pagi yang lembap, ketika sistem pendingin udara mengeluarkan bunyi seperti seekor badger yang tersedak buah nangka, Kliwon mendapat tugas baru: merapikan struktur direktori server utama.

"Pastikan semuanya logis, Kliwon," kata atasannya, Pak Broto, seorang pria yang antusiasmenya terhadap efisiensi hanya dilampaui oleh koleksi dasi kupu-kupunya yang bermotif hewan ternak. "Logis dan, kau tahu, *rapi*. Seperti laci kaus kaki yang baru disetrika."

Kliwon tidak pernah menyetrika kaus kakinya, menganggapnya sebagai tindakan sia-sia yang setara dengan mencoba mengajari ikan berenang gaya punggung. Tapi ia mengangguk patuh. Sambil menyeruput kopi instan yang rasanya seperti air bekas cucian kaus kaki (ironisnya), Kliwon mulai menjelajahi labirin folder digital. Ia menemukan folder berisi notulen rapat komite penamaan jalan yang tidak pernah menghasilkan nama jalan baru, folder berisi ribuan foto perayaan Hari Jadi Kota ke-73 (semuanya buram), dan sebuah folder tersembunyi bernama `_JANGAN_DIBUKA_BAHAYA_`.

Tentu saja, Kliwon membukanya. Rasa ingin tahu, baginya, adalah kelemahan karakter yang sama kuatnya dengan alerginya terhadap birokrasi. Di dalam folder itu hanya ada satu file: `Proyek_Harmoni_Udara_Katup_Angin_v0.9rc1_AWAS_GALAK.pl`. Ekstensi `.pl` membuatnya mengernyit. Itu Perl, bahasa pemrograman yang menurut legenda urban para IT hanya dipahami oleh penulisnya dan dewa komputer tertentu yang sedang iseng.

Lebih aneh lagi, log sistem menunjukkan file ini aktif berjalan. Terus-menerus. Script itu sepertinya diluncurkan otomatis setiap kali server dinyalakan ulang, dan tidak pernah berhenti. Kliwon memeriksa log lebih jauh. Script ini ditulis dan terakhir dimodifikasi tiga bulan lalu oleh seseorang bernama Juminten Wicaksono. Nama itu samar-samar ia kenal. Pak Juminten adalah programmer semi-legendaris Balai Kota yang terkenal jenius, eksentrik, dan memiliki kebiasaan mendokumentasikan kodenya dengan lirik lagu dangdut atau resep masakan pedas. Ia menghilang secara misterius tak lama setelah menyelesaikan 'proyek rahasia' ini, meninggalkan catatan samar di mejanya yang hanya bertuliskan: "Pergi mencari inspirasi algoritma di dasar samudra. Mungkin butuh waktu."

Saat Kliwon sedang termenung memikirkan nasib Pak Juminten dan kemungkinan adanya gurita yang jago koding, matanya menangkap sesuatu di bawah meja server, di antara kabel-kabel yang kusut seperti spaghetti yang dimasak terlalu lama. Sebuah benda kecil berwarna ungu neon. Ia membungkuk dan mengambilnya. Ternyata itu adalah sebuah *dongle* USB, berbentuk bebek karet mini. Bebek itu memakai kacamata hitam kecil dan tampak menyeringai. Kliwon belum pernah melihat dongle seaneh itu. Menganggapnya sebagai salah satu sampah elektronik acak yang sering tertinggal di ruang server, ia memasukkannya ke saku kemejanya, berniat membuangnya nanti. Untuk saat ini, script `AWAS_GALAK.pl` jauh lebih menarik.

## Walikota, Profesor, dan Teori Angin Liar

Sementara Kliwon mulai terobsesi dengan baris-baris kode Perl yang membingungkan, di permukaan, Kota Katup Angin mulai merasakan dampak angin aneh ini dengan cara yang lebih nyata dan seringkali memalukan. Walikota Basuki Plontos, seorang pria tambun dengan kepala licin sempurna yang selalu tampak seperti baru dipoles, sedang memberikan pidato di alun-alun kota tentang pentingnya program daur ulang (yang ironisnya terhenti karena kekurangan dana). Tepat ketika ia mencapai klimaks pidatonya, "Dan dengan semangat gotong royong, kita akan menjadikan Katup Angin kota terbersih se-provinsi!", sebuah hembusan angin yang sangat spesifik datang entah dari mana, mencabut wig cokelat muda yang selama ini ia gunakan untuk menutupi kebotakannya, dan menerbangkannya dengan anggun ke atas kepala patung Jenderal Soedirman KW Super, menggantikan topi fedora Pak Lurah yang sudah dikembalikan ke pemiliknya oleh angin lain sehari sebelumnya.

Keheningan canggung menyelimuti alun-alun, hanya dipecahkan oleh cekikikan beberapa anak sekolah dan suara 'klik' kamera ponsel yang sigap mengabadikan momen tersebut. Walikota Plontos, dengan wajah memerah padam dan kepala berkilauan di bawah sinar matahari, hanya bisa tergagap sebelum ajudannya dengan panik mencoba menurunkan wig itu menggunakan galah bambu yang dipinjam dari penjual gulali.

Di sudut lain kota, Profesor Agastya Wibisana (gelar 'Profesor' disematkan sendiri setelah ia pensiun dari mengajar fisika SMP dan menemukan hasrat baru dalam hal-hal yang tidak dapat dijelaskan) sedang sibuk dengan 'Detektor Anomali Atmosfer'-nya. Alat ini, yang dirakit dari saringan teh tua, antena radio rusak, beberapa kumparan tembaga, dan sebuah hamster yang berlari di roda untuk menghasilkan 'daya bio-kinetik' (hamster itu bernama Einstein), berputar-putar tak menentu di halaman belakang rumahnya.

"Lihat! Lihat!" seru Profesor Agastya kepada Ny. Sutinah, tetangganya yang sedang menjemur kerupuk. "Jarumnya bergerak liar! Ini jelas bukan pola angin biasa. Ini... ini adalah interferensi! Mungkin dari satelit mata-mata Orion atau... atau frekuensi rendah yang dipancarkan dari pusat Bumi oleh bangsa Mole People yang mencoba mengendalikan pikiran kita melalui cuaca!"

Ny. Sutinah hanya mengangguk sopan sambil membalik kerupuknya. "Oh, begitu ya, Prof. Kalau begitu, bisa tolong bilang ke Mole People supaya anginnya jangan kencang-kencang? Kerupuk saya jadi susah kering."

Profesor Agastya mengabaikan komentar pragmatis itu. Ia mencatat hasil pengamatannya di buku catatan tebal berjudul "Konspirasi Cuaca dan Upaya Penaklukan Global Skala Kecil". Teorinya berubah setiap minggu. Minggu lalu, ia yakin angin itu disebabkan oleh uji coba senjata sonik rahasia pemerintah. Minggu ini, Mole People. Minggu depan, mungkin ia akan menyalahkan pengaruh medan magnet Jupiter pada pola makan plankton di selokan kota.

Walikota Plontos, setelah insiden wig yang memalukan, memutuskan untuk bertindak. Bukan dengan mencari solusi, tentu saja, tapi dengan membentuk 'Satuan Tugas Khusus Penanganan Fenomena Angin Unik Katup Angin' (STKPFAUKA), sebuah nama yang begitu panjang sehingga membutuhkan formulir sendiri hanya untuk menuliskannya. Satgas ini segera mengadakan rapat pertamanya, yang sebagian besar dihabiskan untuk memperdebatkan desain logo satgas dan jenis camilan yang harus disajikan di rapat berikutnya.

## Membongkar Kode Bebek Ungu

Di ruang bawah tanah yang sunyi, Kliwon Saptodirejo semakin tenggelam dalam misteri `AWAS_GALAK.pl`. Kode itu seperti labirin yang dirancang oleh seorang Minotaur yang sedang mabuk jus nanas. Variabelnya dinamai seperti `jumlah_kaus_kaki_hilang`, `tingkat_kekesalan_tetangga`, dan `probabilitas_hujan_bakso`. Komentarnya, bukannya menjelaskan fungsi kode, malah berisi kutipan dari pantun anak-anak atau instruksi samar seperti `# Jika ini error, coba tiup monitornya tiga kali`.

Kliwon mulai curiga script ini ada hubungannya dengan angin aneh. Ia mencoba mencari pola. Ia mengumpulkan laporan insiden angin aneh dari berita lokal dan media sosial: wig walikota, topi Pak Lurah, penjepit kertas merah jambu miliknya, selembar resep bolu kukus gosong yang mendarat di pangkuan seorang polisi lalu lintas, seekor kucing yang tiba-tiba menemukan mainan tikus favoritnya (yang hilang dua tahun lalu) di depan pintu rumahnya.

"Ini bukan sekadar angin," gumam Kliwon, sambil menatap layar penuh kode Perl yang berkedip-kedip. "Ini... seperti... petugas kebersihan kosmik yang terlalu bersemangat. Atau mungkin... algoritma pencarian barang hilang?"

Ia teringat penjepit kertas merah jambu miliknya. Mungkinkah angin itu *mengembalikan* barang ke tempat yang *dianggap* benar oleh script? Ia memutuskan untuk melakukan eksperimen kecil. Ia mengambil salah satu penjepit kertas standar berwarna perak (yang tidak ia benci) dari mejanya, berjalan ke sudut ruangan, dan dengan sengaja menjatuhkannya di belakang lemari arsip tua yang berdebu.

Ia kembali ke mejanya dan menunggu, sambil berpura-pura sibuk menyortir ikon di desktopnya. Lima menit berlalu. Sepuluh menit. Tidak terjadi apa-apa. Kliwon mulai merasa konyol. Mungkin ia hanya terlalu banyak minum kopi instan. Tepat ketika ia hendak menyerah, sebuah hembusan angin mikro yang nyaris tak terasa berputar di dekat lemari arsip. Sedetik kemudian, penjepit kertas perak itu melayang keluar dari balik lemari, berputar anggun di udara sejenak, lalu mendarat dengan bunyi 'plink' lembut tepat di tengah *mousepad*-nya.

Kliwon ternganga. Teorinya benar. Script itu, entah bagaimana, mencoba 'merapikan' kota, memindahkan objek-objek yang dianggapnya 'tidak pada tempatnya'. Tapi bagaimana caranya? Dan mengapa?

Frustrasi karena tidak bisa memahami logika di balik kode Pak Juminten, Kliwon merogoh sakunya, mencari permen pelega tenggorokan. Tangannya malah menyentuh dongle USB bebek karet ungu neon yang ia temukan tadi pagi. Iseng, atau mungkin didorong oleh keputusasaan programmer amatir, ia mencabut *mouse*-nya dan mencolokkan dongle bebek itu ke port USB di terminal server.

Tidak ada yang meledak. Itu pertanda baik. Sebaliknya, layar terminal yang tadinya menampilkan log sistem biasa, tiba-tiba berkedip dan berubah. Muncul sebuah antarmuka teks sederhana berwarna hijau terang dengan judul:

```
=========================================
==      MODE DEBUG HARMONI UDARA       ==
==      (Sentuh Bebek Untuk Keberuntungan)      ==
=========================================
Status Sistem: Berantakan Tapi Stabil
Objek Terpantau: 7,452,891 (naik turun tergantung tingkat kemalasan warga)
Target Entropi Lokal: Mendekati Kerapian Absolut (sedang diusahakan)
Log Terakhir: Memindahkan kaus kaki belang sebelah (kiri) dari atap Pos Ronda ke laci Pak Bejo (pemilik sah). Status: Berhasil.

Peringatan: Jangan coba-coba mengubah parameter 'Gravitasi Lokal'. Efek sampingnya tidak lucu. Serius.
```

Kliwon menatap layar itu dengan mulut ternganga. Mode debug? Target entropi lokal? Memindahkan kaus kaki? Dongle bebek ungu ini ternyata adalah kunci akses rahasia. Pak Juminten, dalam kejeniusannya yang eksentrik, telah menyembunyikan panel kontrol untuk algoritma pengatur anginnya di dalam sebuah bebek karet USB.

## Menjelaskan Yang Tak Terjelaskan Kepada Yang Tak Mau Mendengar

Berbekal penemuan barunya, Kliwon merasa memiliki kewajiban (atau setidaknya, alasan kuat untuk keluar dari ruang bawah tanah) untuk melaporkan temuannya. Ia mencetak beberapa tangkapan layar dari Mode Debug Harmoni Udara, menggenggam dongle bebek ungu erat-erat seolah itu adalah jimat penangkal birokrasi, dan memberanikan diri naik ke lantai atas menuju ruang rapat Satgas Angin.

Rapat sedang berlangsung sengit. Walikota Plontos bersikeras bahwa angin ini adalah sabotase politik dari kota tetangga yang iri dengan kemajuan Katup Angin (kemajuan apa, tidak ada yang berani bertanya). Profesor Agastya Wibisana kini memiliki teori baru: angin itu adalah efek samping dari portal dimensi mikro yang terbuka di atas pabrik tahu lokal, mungkin disebabkan oleh fermentasi kedelai yang terlalu antusias. Anggota satgas lainnya sibuk memperdebatkan apakah warna resmi satgas sebaiknya biru langit atau hijau daun.

Kliwon mengetuk pintu dengan ragu. Semua kepala menoleh. "Maaf mengganggu, Bapak Walikota, Profesor, hadirin sekalian," Kliwon memulai, suaranya sedikit bergetar. "Saya rasa saya menemukan penyebab angin aneh ini."

Keheningan menyelimuti ruangan. Walikota Plontos mengangkat alisnya yang tebal (alis asli, untungnya). "Oh ya? Bagus sekali, Kliwon! Akhirnya ada progres. Jadi, siapa pelakunya? Kota sebelah? Alien? Atau jangan-jangan... Mole People?" tanyanya, melirik penuh arti ke arah Profesor Agastya.

"Bukan, Pak," kata Kliwon. "Ini... ini disebabkan oleh sebuah script komputer di server Balai Kota. Ditulis oleh Pak Juminten sebelum beliau menghilang."

Kliwon mencoba menjelaskan tentang Proyek Harmoni Udara, tentang algoritma yang mencoba 'merapikan' kota dengan mengendalikan angin mikro, tentang target entropi lokal, dan tentang dongle bebek karet ungu.

Reaksi yang ia dapat beragam. Walikota tampak bingung, lalu curiga. "Script komputer? Mengatur angin? Kliwon, apa kau yakin tidak terlalu banyak menghirup debu server? Ini pasti bagian dari konspirasi yang lebih besar! Mungkin Pak Juminten diculik oleh mereka yang ingin merebut teknologi angin ini!"

Profesor Agastya mencibir. "Omong kosong! Algoritma? Entropi? Itu penjelasan yang terlalu... *biasa*. Jelas ini ada hubungannya dengan portal dimensi dan tahu! Mungkin script itu hanya alat untuk menyamarkan aktivitas portal!"

Anggota satgas lainnya tampak lebih tertarik pada dongle bebek ungu. "Warnanya bagus," komentar salah satu dari mereka. "Apakah ada versi warna lain?"

Kliwon mencoba menunjukkan layar Mode Debug, tapi Walikota sudah kehilangan kesabaran. "Sudahlah! Omong kosong teknologi ini! Yang penting, bagaimana cara mematikannya? Cabut saja kabel servernya!"

"Jangan, Pak!" seru Kliwon panik. "Di mode debug ada peringatan... sesuatu yang buruk bisa terjadi jika dihentikan paksa!"

Tapi Walikota tidak mau mendengar. Ia memerintahkan petugas keamanan untuk pergi ke ruang server dan mematikan semuanya. Kliwon hanya bisa pasrah.

Beberapa menit kemudian, petugas keamanan kembali dengan wajah pucat. "Sudah dimatikan, Pak Walikota. Tapi..."

"Tapi apa?" tanya Walikota tidak sabar.

"Di luar... mulai hujan, Pak."

"Hujan? Baguslah, udaranya jadi segar."

"Bukan hujan air, Pak," kata petugas itu dengan suara tercekat. "Hujan... lem kertas cair."

Di luar jendela, tetesan-tetesan lengket berwarna putih mulai turun dari langit, menutupi jalanan, mobil, dan patung Jenderal Soedirman KW Super (beserta wig walikota di atasnya) dengan lapisan tipis perekat. Ternyata, peringatan di mode debug tentang 'efek samping tidak lucu' itu benar adanya.

## Hidup Berdampingan Dengan Angin Pembersih

Setelah insiden 'Hujan Lem Kertas' (yang membutuhkan waktu seminggu dan pasokan pelarut industri dalam jumlah besar untuk membersihkannya), tidak ada lagi yang berani menyentuh server tempat `AWAS_GALAK.pl` berjalan. Script itu dinyalakan kembali (dengan sangat hati-hati oleh Kliwon menggunakan dongle bebek ungu), dan angin aneh kembali bertiup seperti biasa.

Kota Katup Angin, seperti halnya organisme hidup lainnya ketika dihadapkan pada kondisi yang aneh namun persisten, mulai beradaptasi. Warga belajar untuk tidak meninggalkan barang berharga sembarangan di luar, kecuali jika mereka ingin barang itu 'dirapikan' ke tempat yang tidak terduga. Beberapa orang yang cerdik mulai memanfaatkan angin itu. Ada layanan 'Kurir Angin' tidak resmi yang beroperasi dengan cara meninggalkan paket di tempat yang 'salah' dengan harapan angin akan membawanya ke tujuan yang benar (tingkat keberhasilannya sekitar 30%, tapi ongkosnya murah). Kompetisi tahunan 'Tangkap Objek Angin Teraneh' menjadi acara paling ditunggu, dengan hadiah utama berupa pasokan lem kertas gratis selama setahun (ini dianggap sebagai humor gelap oleh sebagian besar warga).

Walikota Plontos, dengan cerdik, memutarbalikkan situasi. Ia mulai mempromosikan Katup Angin sebagai "Kota dengan Angin Paling Tertib di Dunia" atau "Destinasi Wisata Unik: Rasakan Sensasi Dirapikan oleh Alam!". Ia bahkan memesan wig baru yang dilengkapi dengan tali pengaman dagu.

Profesor Agastya Wibisana tidak pernah sepenuhnya menerima penjelasan Kliwon. Ia masih yakin ada portal dimensi di suatu tempat, tapi kini ia berteori bahwa script komputer itu mungkin adalah antarmuka yang dibangun oleh alien (atau Mole People, tergantung harinya) untuk berkomunikasi dengan hamster kesayangannya, Einstein.

Kliwon Saptodirejo, sang petugas arsip, secara tidak resmi menjadi 'Penjaga Script'. Ia satu-satunya yang tahu cara mengakses Mode Debug (dan memiliki dongle bebek ungu yang diperlukan). Ia kadang-kadang mencoba 'menyetel' parameter minor—seperti mengurangi intensitas angin yang memindahkan topi atau memastikan resep masakan yang diterbangkan angin setidaknya bukan resep yang gagal. Ia tidak pernah berani menyentuh parameter 'Gravitasi Lokal'.

Keberadaan Pak Juminten Wicaksono tetap menjadi misteri. Apakah ia benar-benar mencari inspirasi algoritma di dasar samudra? Apakah ia diculik? Atau apakah ia, dengan cara yang hanya bisa dipahami oleh seorang programmer eksentrik, telah mengubah kesadarannya menjadi bagian dari script itu sendiri, selamanya merapikan Katup Angin, satu kaus kaki belang sebelah pada satu waktu? Kliwon, saat menatap baris-baris kode Perl yang enigmatic, terkadang merasa seolah-olah kode itu balas menatapnya, mungkin dengan sedikit rasa geli. Atau mungkin itu hanya efek dari terlalu banyak kopi instan dan paparan jangka panjang pada logika birokrasi yang absurd. Siapa yang tahu pasti di kota sekacau Katup Angin? Angin terus bertiup, memindahkan barang, menjaga kerapian versinya sendiri, sebuah pengingat konstan bahwa terkadang, solusi paling canggih untuk masalah yang tidak ada adalah masalah itu sendiri.

---
**Illustration:** "An absurdly precise gust of wind gently lifts a single, bright pink paperclip from a cluttered office desk in a dim basement server room. In the background, a small, purple neon rubber duck USB dongle wearing tiny sunglasses is plugged into a humming server rack. The overall style is whimsical, slightly chaotic, and reminiscent of bureaucratic absurdity."