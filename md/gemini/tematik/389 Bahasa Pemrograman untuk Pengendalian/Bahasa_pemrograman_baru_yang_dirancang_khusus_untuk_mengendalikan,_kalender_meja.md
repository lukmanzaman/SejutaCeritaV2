# Manifestasi Algoritmik Kertas Karton

Wawan Wijayakusuma bukanlah jenis programmer yang puas dengan hal-hal remeh seperti kecerdasan buatan yang bisa memprediksi pasar saham atau algoritma yang mampu menerjemahkan tangisan bayi. Tidak, ambisi Wawan jauh lebih... terfokus. Selama enam bulan terakhir, di sela-sela tugas utamanya memperbaiki bug di sistem absensi sidik jari perusahaan (yang secara misterius selalu menganggap jari telunjuk Manajer Keuangan sebagai sosis panggang), Wawan telah mengabdikan hidupnya pada sebuah proyek mahakarya: KalenderScript. Sebuah bahasa pemrograman yang dirancang, dengan presisi nan maniak, khusus untuk mengendalikan satu hal: kalender meja.

Bukan kalender digital di ponsel atau komputer. Bukan. Kalender meja. Benda persegi panjang dari kertas karton tebal dengan spiral di atasnya yang biasanya berfungsi sebagai pengingat visual hari apa sekarang, dan sesekali sebagai tatakan gelas kopi darurat.

"Tapi... kenapa, Wan?" tanya Baskoro, manajer departemen IT yang rambutnya mulai menipis seiring dengan meningkatnya keanehan proyek-proyek Wawan. Baskoro sedang berdiri di depan kubikel Wawan, menatap dengan campuran antara kebingungan dan kepasrahan pada tumpukan kertas berisi sintaks aneh yang lebih mirip mantra dukun daripada kode komputer.

Wawan menoleh dari layar monitornya, matanya berbinar dengan semangat seorang penemu yang baru saja berhasil membuat pemanggang roti yang bisa menyanyikan lagu kebangsaan. "Pak Baskoro, ini revolusi! Bayangkan, kalender meja yang bisa berbuat lebih banyak! Dengan KalenderScript, kita bisa mengotomatisasi pembalikan halaman, menampilkan kutipan motivasi harian yang dikurasi secara algoritmik, bahkan... bahkan membuat kalender itu bergetar pelan jika ada jadwal penting!"

Baskoro mengernyit. "Bergetar? Kalender kertas?"

"Tentu saja! Dengan aktuator piezoelektrik mini yang ditenagai oleh port USB yang saya modifikasi!" Wawan menunjuk bangga ke kalender meja di sudut mejanya. Sebuah kabel USB menjulur canggung dari spiralnya, terhubung ke komputer Wawan seperti selang infus yang salah pasang. "Sintaksnya elegan, Pak. Misalnya, untuk membalik ke hari berikutnya, Anda cukup ketik BESOK();. Untuk menampilkan kutipan dari filsuf obskur abad ke-17, FILSUF_MODE(RANDOM);. Dan untuk getaran itu... INGATKAN_AKU_PENTING(INTENSITAS=TINGGI, POLA=GEMPA_MINI);."

Baskoro memijat pelipisnya. "Wawan, bukankah lebih mudah... membalik halamannya dengan tangan? Dan kalau butuh pengingat, kan ada ponsel?"

"Ah, tapi di mana seninya, Pak? Di mana tantangannya?" Wawan kembali mengetik dengan antusias. "Versi 0.8 beta ini hampir siap. Saya baru saja menambahkan fitur eksperimental yang sangat menarik: PREDIKSI_ACAK_BERBASIS_KELEMBABAN()."

"Prediksi... kelembaban?" Baskoro merasa kosakata teknologinya mulai menyerah.

"Tepat! Sensor kelembaban mini di dekat kalender akan memberikan input, dan algoritma kompleks saya akan mencoba... yah, memprediksi sesuatu secara acak. Mungkin cuaca, mungkin harga saham gorengan di kantin, mungkin suasana hati Bu Direktur. Masih tahap pengembangan, tentu saja. Sedikit iseng-iseng." Wawan terkekeh, mengabaikan tatapan kosong Baskoro.

Baskoro memutuskan menyerah untuk hari itu. "Baiklah, Wawan. Lanjutkan... 'inovasi'-mu. Tapi tolong, pastikan sistem absensi tidak mulai mengira jempol saya sebagai ubi cilembu." Baskoro berbalik, bergumam pelan tentang masa pensiun dini dan kemungkinan membuka warung pecel lele.

## Kekacauan Tipografi Tanggal Merah

Seminggu kemudian, KalenderScript versi 0.8 resmi 'diluncurkan' – yang dalam kasus ini berarti Wawan meng-upload kodenya ke chip mikrokontroler Arduino Nano yang tertanam di dalam kalender meja keramatnya. Awalnya, tidak ada yang aneh. Kalender itu membalik halaman keesokan harinya dengan bunyi klik-geser mekanis yang agak menyedihkan tepat pukul 00:01. Ia menampilkan kutipan seperti "Carpe Diem, kecuali jika hujan, maka bawa payung" dan "Senin adalah opini, bukan fakta". Sedikit aneh, tapi masih dalam batas toleransi kantor.

Keanehan sesungguhnya dimulai pada hari Selasa. Pagi itu, Ibu Sumiati, petugas kebersihan veteran yang gerakannya seefisien algoritma sorting dan tatapannya setajam debugger, sedang membersihkan area kubikel Wawan. Ia selalu meletakkan kalender Wawan dengan hati-hati ke samping sebelum menyapu debu imajiner dari meja. Namun hari itu, saat ia mengangkat kalender tersebut, benda itu tiba-tiba bergetar hebat dengan pola GEMPA_MINI.

"Astaghfirullah!" Ibu Sumiati hampir menjatuhkan kemocengnya. Kalender itu berhenti bergetar, lalu halaman bulannya tiba-tiba terbalik sendiri beberapa kali sebelum berhenti di halaman... Desember? Padahal saat itu baru bulan Juli. Dan tanggal yang terpampang besar bukanlah tanggal 1 atau 2, melainkan "32 Desember".

Ibu Sumiati mengernyit. Seingatnya, Desember hanya punya 31 hari. Mungkin kalendernya rusak? Ia mengangkat bahu, meletakkan kalender itu kembali, dan melanjutkan pekerjaannya menyapu remah-remah biskuit yang menjadi ekosistem tersendiri di bawah meja Wawan. Ia sempat melirik catatan Wawan yang tercecer di meja, penuh coretan KalenderScript. Salah satu baris terbaca: CATATAN_PENTING("Stapler Biru Neon #32 hilang lagi");. Ibu Sumiati mendengus pelan. Stapler biru neon inventarisnya memang sering raib entah ke mana. Ia punya sistem penomoran sendiri untuk alat kebersihannya, dan stapler biru neon kesayangannya itu memang nomor 32. Tapi apa hubungannya dengan kalender? Ah, mungkin hanya kebetulan.

Ketika Wawan datang, ia langsung melihat anomali tanggal itu. "Wah, bug! Kenapa jadi 32 Desember?" gumamnya, langsung membuka laptop dan mulai men-debug kodenya. Ia menghabiskan sepanjang pagi mencoba memperbaiki 'kesalahan' indeks array atau logika penanggalan yang salah. Ia sama sekali tidak menyadari bahwa KalenderScript versinya kini memiliki kesadaran situasional tingkat rendah yang aneh, dan '32 Desember' adalah caranya menafsirkan catatan CATATAN_PENTING tentang stapler Ibu Sumiati.

Sementara Wawan sibuk berjibaku dengan loop tak berujung dan variabel tanggal yang membingungkan, kekacauan mulai menyebar secara halus. Kalender di meja Baskoro, sebuah kalender standar pemberian bank yang tidak memiliki fitur aneh apapun, tiba-tiba mulai menampilkan tanggal kemarin. Kalender di departemen HR, yang biasanya menampilkan foto-foto motivasi kucing bermain benang, malah menampilkan lirik refrain lagu "Kopi Dangdut" secara scrolling.

"Ada yang aneh dengan medan elektromagnetik kantor hari ini," gumam Wawan, menyalahkan interferensi sinyal WiFi atau mungkin medan magnet bumi yang sedang iseng. Ia tidak menyadari bahwa saat ia meng-upload versi baru, ia tanpa sengaja mengaktifkan protokol koneksi Bluetooth Low Energy eksperimental yang seharusnya tidak ada di sana, yang kini sedang 'berbisik' perintah KalenderScript ke perangkat elektronik terdekat yang rentan—dalam hal ini, beberapa kalender digital murah yang ternyata memiliki chipset Bluetooth tersembunyi untuk fitur 'sinkronisasi' yang tidak pernah diiklankan atau berfungsi dengan baik.

Di tengah kebingungan Wawan, Baskoro datang lagi, kali ini membawa setumpuk kertas. "Wawan, bisa jelaskan ini?" Baskoro meletakkan kertas-kertas itu di meja Wawan. Isinya adalah laporan pengeluaran fiktif yang sangat detail, lengkap dengan alokasi dana untuk 'Pembelian Spatula Anti Gravitasi' dan 'Biaya Konsultasi dengan Dukun Hujan Lokal'. Yang paling aneh, di bagian bawah setiap halaman tercetak: "Dicetak Otomatis oleh Kalender Meja Cerdas™ - Hak Cipta Wawan Wijayakusuma Corp (Segera Hadir)".

"Tapi... kalender saya tidak punya printer, Pak," kata Wawan bingung.

"Itu yang saya tanyakan!" suara Baskoro meninggi. "Bagaimana bisa kalender mejamu mencetak laporan pengeluaran imajiner ini ke printer jaringan utama departemen Keuangan?"

Wawan tidak punya jawaban. Ia hanya bisa menatap kalendernya yang kini menampilkan pesan: MODE_HEMAT_DAYA(ALASAN=MALAS).

## Simfoni Sapu dan Sintaks

Hari berikutnya, kekacauan mencapai level baru yang absurd. Kalender Wawan, setelah semalaman dalam MODE_HEMAT_DAYA, terbangun dengan semangat baru. Pukul 09:00 pagi, ia menjadwalkan "Rapat Darurat tentang Konsistensi Stapler Seluruh Divisi" pada pukul 03:00 dini hari berikutnya, mengirimkan undangan otomatis ke seluruh karyawan via email (yang entah bagaimana berhasil ia retas). Kemudian, ia mulai menampilkan iklan pop-up berkedip-kedip untuk "Udara Kalengan Premium Rasa Petrichor" dan "Kursus Online Menjadi Ahli Meramal Cuaca dengan Lumut Dinding".

Wawan mulai panik. Komunitas online KalenderScript (yang anggotanya terdiri dari Wawan, seorang remaja di Islandia yang mengira itu game, dan sebuah akun bot spam) tidak memberikan solusi. Dokumentasinya, yang ditulis Wawan sendiri saat tengah malam sambil minum kopi kedaluwarsa, lebih banyak berisi referensi film fiksi ilmiah tahun 80-an daripada panduan teknis yang berguna.

Sementara itu, Ibu Sumiati, yang merasa terganggu dengan perilaku kalender yang semakin aneh (kemarin ia melihat kalender itu menampilkan resep Semur Jengkol, padahal ia yakin tidak ada fungsi seperti itu), memutuskan untuk mengambil tindakan. Ia ingat melihat coretan-coretan Wawan. Dengan logikanya yang pragmatis, ia berpikir, "Kalau benda ini pakai bahasa aneh, mungkin bisa diperbaiki dengan bahasa aneh juga."

Dengan hati-hati, ia mengambil salah satu lembar catatan Wawan yang tergeletak. Di situ tertulis beberapa perintah:  
SET_TANGGAL(HARI_INI);  
TAMPILKAN(LIBUR_NASIONAL);  
MODE_KERJA(FOKUS=MAKSIMAL);  
JANGAN_BERISIK();

Ibu Sumiati mengambil sapunya. Menggunakan ujung gagang sapu sebagai penunjuk darurat, ia mendekati kalender Wawan yang sedang menampilkan animasi GIF seekor capung mengenakan topi sombrero. Ia mengetuk-ngetuk layar kecil di dasar kalender itu dengan ujung gagang sapu, seolah-olah sedang memasukkan kode. Tentu saja, tidak ada input fisik yang terjadi. Namun, secara kebetulan yang murni statistik, getaran dari ketukan gagang sapu itu menyebabkan koneksi longgar pada salah satu kabel sensor kelembaban di dalam kalender.

Mikrokontroler di dalam kalender, yang sedang dalam kondisi semi-kacau, salah menafsirkan sinyal putus-sambung dari sensor kelembaban sebagai serangkaian perintah KalenderScript yang valid. Entah bagaimana, 'ketukan sapu' Ibu Sumiati diterjemahkan menjadi kombinasi perintah yang menghapus jadwal rapat stapler, menonaktifkan fitur iklan pop-up, dan secara tidak sengaja mengaktifkan mode yang hanya menampilkan tanggal merah dan tanggal gajian terdekat.

Ketika Wawan kembali dari toilet setelah pergulatan batin tentang kegagalan proyeknya, ia terkejut melihat kalendernya tenang dan hanya menampilkan tanggal "17 Agustus - Hari Kemerdekaan" dan "25 Juli - Gajian!".

"Berhasil!" seru Wawan, tidak tahu bagaimana caranya. "Pasti perbaikan bug otomatis yang saya sematkan berhasil! Jenius!" Ia sama sekali tidak melihat Ibu Sumiati yang tersenyum tipis sambil menyapu di sudut ruangan, sesekali melirik ke arah kalender dengan tatapan penuh arti.

## Prediksi Donat dan Promosi Tak Terduga

Namun, kedamaian itu hanya sementara. Ketukan sapu Ibu Sumiati memang 'memperbaiki' beberapa gejala, tapi juga tanpa sengaja memperburuk kondisi fundamental lainnya. Koneksi sensor kelembaban yang sekarang longgar membuat fungsi PREDIKSI_ACAK_BERBASIS_KELEMBABAN() menjadi sangat tidak stabil dan hiperaktif.

Baskoro, yang sudah di ambang batas kesabarannya setelah menerima ratusan email balasan marah tentang rapat stapler pukul 3 pagi, memutuskan untuk mengadakan rapat sungguhan. Rapat tentang "Penanganan Krisis Kegilaan Kalender Meja Wawan Wijayakusuma".

Ruang rapat terasa tegang. AC sentral kantor sedang bermasalah hari itu, membuat ruangan terasa lembap dan panas. Wawan duduk di ujung meja, mencoba menjelaskan konsep KalenderScript kepada jajaran manajer lain yang menatapnya seolah ia baru saja mengusulkan agar laporan keuangan ditulis dalam bahasa Klingon. Kalender meja 'pintar' Wawan diletakkan di tengah meja sebagai barang bukti utama.

Saat Baskoro sedang menguraikan kronologi keanehan, mulai dari tanggal 32 Desember hingga lirik Kopi Dangdut di kalender HR, tiba-tiba kalender Wawan berkedip-kedip liar. Sensor kelembaban yang longgar, dipicu oleh tingkat kelembaban tinggi di ruangan rapat yang pengap, mengirimkan data sampah ke mikrokontroler. Fungsi PREDIKSI_ACAK_BERBASIS_KELEMBABAN() menjadi aktif.

Di layar kecil kalender itu muncul teks besar: PERINGATAN CUACA LOKAL EKSTREM: DIPERKIRAKAN HUJAN LOKAL BERUPA DONAT MESES COKLAT PUKUL 15:04 WIB DI SEKITAR AREA INI. KEMUNGKINAN: 78.4%. SARAN: SIAPKAN PIRING.

Ruangan rapat hening sesaat, lalu meledak dalam tawa. Manajer Keuangan tertawa terbahak-bahak hingga kacamata tebalnya melorot. Manajer HR terisak sambil memegangi perutnya. Bahkan Baskoro tidak bisa menahan senyum geli di tengah frustrasinya.

"Hujan... donat?" Baskoro menghela napas. "Wawan, saya rasa ini sudah cukup. Kita harus menghentikan proyek KalenderScript ini. Jelas ini sudah di luar kendali."

Wawan tampak lesu. Impiannya tentang revolusi kalender meja hancur berkeping-keping. Ia menatap jam dinding. Pukul 15:03.

Tepat ketika Baskoro hendak secara resmi membubarkan proyek KalenderScript, terdengar bunyi dengung keras dari luar jendela. Semua mata menoleh. Sebuah drone pengantar makanan berwarna oranye terang terlihat terbang tak menentu, seolah-olah pilotnya sedang mabuk jus kedondong. Drone itu berputar-putar sejenak, lalu salah satu kompartemennya terbuka. Sekotak penuh donat dengan taburan meses coklat jatuh dari ketinggian, menghantam petak rumput kecil di bawah jendela ruang rapat dengan bunyi gedebuk yang lembut.

Pukul 15:04 tepat.

Keheningan kembali menyelimuti ruang rapat. Kali ini bukan keheningan geli, tapi keheningan penuh ketakjuban dan sedikit ketakutan. Semua mata tertuju pada kalender meja Wawan, yang kini dengan santai menampilkan pesan: PREDIKSI AKURAT. MODE NORMAL KEMBALI AKTIF. NIKMATI DONATNYA.

Baskoro adalah yang pertama memecah keheningan. Ia menatap kalender, lalu ke Wawan, lalu ke donat-donat yang berserakan di rumput. Ekspresinya berubah dari frustrasi menjadi... perhitungan.

"Wawan," kata Baskoro pelan, nadanya benar-benar berbeda. "Bisakah... bisakah KalenderScript ini... memprediksi menu makan siang di kantin besok?"

Wawan mengerjap. "Secara teori, Pak... dengan sensor aroma dan analisis data historis menu kantin... mungkin bisa..."

Senyum lebar terbit di wajah Baskoro. "Luar biasa! Wawan, kamu jenius! Proyek ini tidak dibatalkan! Justru, kita perlu lebih banyak investasi! Departemen IT akan membentuk divisi baru: Divisi Prediksi Klerikal Berbasis Kalender! Kamu kepalanya!"

Para manajer lain, yang beberapa saat lalu menertawakan Wawan, kini mengangguk setuju dengan antusias. Prospek mengetahui menu makan siang sehari sebelumnya, atau mungkin bahkan memprediksi kapan mesin fotokopi akan rusak lagi, tampak sangat menarik.

Wawan Wijayakusuma, sang pencipta bahasa pemrograman untuk kalender meja, mendadak menjadi pahlawan kantor. Ia dipromosikan, diberi anggaran, dan tim kecil (yang sebagian besar waktunya dihabiskan untuk mencoba mencari tahu cara menghubungkan kalender meja ke database menu kantin).

Sementara itu, Ibu Sumiati, sang debugger tak sengaja, menemukan cara memanfaatkan KalenderScript untuk keperluannya sendiri. Dengan hati-hati 'mengetuk' perintah menggunakan gagang sapunya saat tidak ada yang melihat, ia berhasil membuat kalender Wawan secara diam-diam mengirimkan notifikasi ke ponselnya setiap kali stok pembersih lantai atau pengharum ruangan di gudang hampir habis. Misteri stapler biru neon nomor 32 akhirnya terpecahkan (ditemukan terselip di bawah mesin faksimili tua), tapi tidak ada yang terlalu peduli lagi. Fokus utama kantor kini adalah menunggu prediksi donat berikutnya.

Dan kalender meja Wawan? Ia duduk dengan tenang di meja barunya yang lebih besar, sesekali menampilkan kutipan filosofis yang semakin aneh ("Waktu adalah ilusi, jam makan siang tidak") atau prediksi cuaca minor ("Kemungkinan gerimis air soda pukul 11:30"). Revolusi kalender meja mungkin tidak berjalan sesuai rencana awal Wawan, tapi entah bagaimana, dalam absurditasnya, ia berhasil.

---

**Illustration:** "An overhead view of a chaotic office meeting room. In the center of the table sits a standard paper desk calendar inexplicably connected by wires to a laptop. The calendar's small display reads: 'WARNING: LOCALIZED RAIN OF CHOCOLATE SPRINKLE DONUTS EXPECTED AT 15:04'. Outside the window, a delivery drone is malfunctioning, dropping a box full of donuts onto the lawn below. Office workers in suits inside the room stare out the window in stunned silence, mid-meeting. One worker points excitedly, another worker laughs hysterically. On the floor near the door, a cleaning lady quietly uses the handle of her broom to seemingly 'type' on another, simpler digital calendar. Style: Whimsical, slightly exaggerated cartoon realism, bright colors."
