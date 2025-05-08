# Deklarasi Perang Warna Korporat

Di lantai 17 gedung Menara Kencana Ungu yang menjulang seperti tusuk gigi raksasa yang lupa dicabut dari gusi kota, terletak kantor pusat PT. Gemilang Abadi Sejahtera Sentosa, atau yang lebih sering disingkat GAS Sentosa oleh para karyawannya yang memiliki apresiasi mendalam terhadap ironi. Hari itu, udara di kantor terasa lebih tegang dari senar biola yang dimainkan oleh kucing gugup. Sumber ketegangan, seperti biasa dalam sejarah peradaban modern, bukanlah ancaman invasi alien atau krisis ekonomi global, melainkan sesuatu yang jauh lebih fundamental dan eksistensial: pemilihan warna heksadesimal untuk tombol "Ajukan Cuti Lembur Darurat" di portal intranet karyawan.

Mas Gugun, seorang Pahlawan Baris Depan Kode (atau Frontend Developer, jika Anda lebih suka terminologi yang membosankan), mendapati dirinya terjepit di zona demiliterisasi antara dua kekuatan besar GAS Sentosa: Departemen Pemasaran Agresif Sekali (PAS) yang dipimpin oleh Pak Bronto, dan Divisi Desain Harmoni Universal (DHU) di bawah komando Ibu Seruni.

Konflik terbaru ini meletus pada Senin pagi yang cerah, ketika Pak Bronto, seorang pria yang keyakinan marketingnya sekeras beton cor dan seleranya secerah lampu sorot stadion, mendapati tombol "Ajukan Cuti Lembur Darurat" telah berubah dari warna #FF0000 (Merah Membara Penuh Urgensi, menurut manual internal PAS) menjadi #ADD8E6 (Biru Langit Pucat Menenangkan, interpretasi DHU).

"Gugun!" Suara Pak Bronto menggema melintasi kubikel-kubikel, memecah keheningan pagi yang hanya diisi suara ketikan keyboard dan desahan pasrah mesin kopi. "Apa-apaan ini? Tombol vital kita terlihat seperti baru saja menyerah pada kehidupan! Mana semangat juangnya? Mana daya tariknya? Ini harus merah menyala, seperti semangat kita mengejar target!"

Sebelum Gugun sempat merangkai kalimat pembelaan yang melibatkan kata-kata seperti cache, deployment, atau mungkin_memang_sudah_takdir, Ibu Seruni muncul dari arah berlawanan. Beliau adalah antitesis Pak Bronto; bergerak dengan keanggunan awan cumulus, berbicara dengan nada lembut yang bisa menidurkan bayi hiu, dan memuja whitespace seolah itu adalah artefak suci. Di tangannya tergenggam sebuah tablet yang menampilkan palet warna pastel dan sebuah mockup antarmuka yang begitu minimalis hingga nyaris transparan. Sebuah USB stick mungil berwarna perak dengan lampu LED biru yang berkedip-kedip ritmis tergantung di lanyard lehernya, memantulkan cahaya lampu neon kantor dengan cara yang sedikit... mengganggu. Benda itu selalu ada di sana, berkedip tanpa henti, seolah menyimpan kode peluncuran nuklir atau resep rahasia sambal terasi neneknya.

"Bronto, sayang," desah Ibu Seruni, suaranya setenang danau di pagi hari sebelum perahu nelayan merusaknya. "Merah itu terlalu... agresif. Terlalu berteriak. Kita ingin karyawan merasa tenang saat mengajukan lembur, bukan merasa seperti sedang menekan tombol panik di kapal selam yang bocor. Biru pucat ini memancarkan kedamaian, efisiensi yang hening, seperti..."

"Seperti menyerah pada deadline!" potong Pak Bronto, urat lehernya mulai menonjol membentuk peta topografi kemarahan. "Ini portal internal, Seruni, bukan spa! Kita butuh action! Butuh conversion! Karyawan harus merasa urgensinya saat mengklik!"

"Konversi apa yang kau harapkan dari tombol cuti lembur, Bronto?" tanya Ibu Seruni, menaikkan satu alisnya yang terpahat sempurna. "Konversi dari karyawan menjadi zombie kurang tidur?"

Gugun menelan ludah. Ini baru ronde pertama. Perang CSS GAS Sentosa edisi ke-173 telah resmi dimulai.

## Babak Barbarisme Digital

Dalam beberapa jam, medan perang digital meluas. Konflik tidak lagi terbatas pada satu tombol sialan. Perang merembet ke ukuran font header pengumuman internal (PAS menginginkan Impact 72pt Bold, DHU bersikeras pada Helvetica Neue Light 18pt), tata letak kolom berita perusahaan (PAS: Tiga kolom penuh gambar stok orang tersenyum palsu; DHU: Satu kolom elegan dengan banyak ruang negatif), hingga animasi loading spinner (PAS: Roket menyala-nyala; DHU: Lingkaran berputar halus berwarna gradasi abu-abu).

Gugun, sebagai penjaga gerbang kode main_style.css, menjadi bulan-bulanan. Setiap lima belas menit, telepon atau email datang silih berganti.

Dari Bronto: "GUGUN! Kenapa logo GAS Sentosa di pojok kiri atas jadi mengecil SEPERTI NYALI PECUNDANG? Besarkan! Tambahkan efek drop shadow biar MANTAP!"

Dari Seruni: "Gugun, tolong kembalikan ukuran logo ke spesifikasi awal. Dan bisakah kita hilangkan border di tabel laporan bulanan? Terlihat sangat... kasar. Gunakan garis pemisah 1px warna #EEEEEE saja."

Keadaan memburuk ketika kedua departemen mulai melakukan manuver gerilya digital. Seseorang dari PAS (diduga kuat bernama Riko, seorang Marketing Executive junior yang ambisius dan baru belajar inspect element) berhasil menyusupkan kode CSS inline langsung ke dalam HTML beberapa halaman penting, menimpa main_style.css dengan deklarasi !important yang barbar. Tombol-tombol berubah menjadi hijau neon, teks mulai berkedip-kedip seperti lampu diskotek murahan.

DHU membalas. Seseorang (kemungkinan besar Laras, UI Designer perfeksionis yang menganggap !important sebagai dosa kardinal) melakukan commit langsung ke repository tanpa melalui Gugun, menambahkan selektor CSS yang sangat spesifik (body > div.main-container > section#announcements > article:nth-child(3) > p::first-letter) hanya untuk memastikan huruf pertama paragraf ketiga di pengumuman ketiga memiliki font-family Papyrus.

Gugun merasa seperti wasit dalam pertandingan gulat lumpur antara badak dan flamingo, di mana kedua kontestan terus-menerus mengubah aturan dan melemparkan lumpur ke arahnya. Produktivitasnya anjlok. Dia menghabiskan sebagian besar waktunya membatalkan perubahan satu sama lain, menulis komentar marah dalam kode (/* SERIUS, SIAPA YANG MENAMBAHKAN MARGIN NEGATIF DI SINI?! APAKAH KAU MEMBENCI RUANG?! */), dan menatap nanar pada secangkir kopi dingin di mejanya yang memiliki noda aneh berbentuk seperti kode QR yang rusak. Noda itu sudah ada di sana sejak kemarin pagi, setelah Pak Minto, petugas kebersihan senior yang bijaksana dan pendiam, membersihkan mejanya. Gugun tidak terlalu memikirkannya saat itu, terlalu sibuk memikirkan perbedaan antara rem dan em.

## Intervensi Departemen Tetangga yang Bingung

Kekacauan CSS mulai berdampak pada departemen lain yang kurang peduli pada estetika digital namun sangat peduli pada fungsionalitas dasar. Departemen Akunting Keabadian (AK), yang terkenal dengan ketelitian mereka yang mendekati obsesif-kompulsif, mengirim memo resmi (dicetak di kertas berwarna krem pucat, tentu saja) yang mengeluhkan formulir klaim reimbursement online.

"Dengan hormat," tulis Kepala AK, Bapak Wijaya, seorang pria yang senyumnya sekaku neraca keuangan, "kami melaporkan bahwa kolom 'Jumlah Pengeluaran' pada formulir ER-007/B kini menampilkan input field dengan latar belakang gradasi pelangi dan border putus-putus berwarna magenta. Hal ini, meskipun secara visual... meriah, menyulitkan staf kami untuk fokus pada integritas data numerik. Selain itu, tombol 'Kirim' kini melayang secara acak di sekitar layar, membutuhkan refleks setingkat pilot jet tempur untuk berhasil diklik. Mohon segera dikembalikan ke kondisi semula yang membosankan namun fungsional."

Bahkan Divisi Pengadaan Barang Absurd (PBA), yang tugas utamanya adalah memesan barang-barang seperti "Penghapus Kertas Beraroma Durian" atau "Stapler Anti-Gravitasi (Edisi Beta)", ikut protes. Ibu Ratna, Kepala PBA yang eksentrik, mengeluh bahwa katalog supplier internal kini menampilkan semua gambar produk dalam skala abu-abu dan terbalik secara vertikal. "Bagaimana saya bisa yakin memesan 500 unit 'Bantalan Kursi Pijat Shiatsu Bentuk Alpukat' jika yang terlihat hanya siluet abu-abu terbalik?" tulisnya dalam email darurat yang subjeknya hanya berisi emoji alpukat.

Situasi menjadi tidak terkendali. GAS Sentosa terancam lumpuh bukan oleh serangan siber canggih atau krisis pasar, tapi oleh perang saudara digital tentang apakah padding sebaiknya 10px atau 12px.

## Penyelidikan di Tengah Reruntuhan Digital

Gugun mencapai titik puncaknya. Setelah menemukan bahwa footer website internal kini menampilkan lirik lagu "Baby Shark" dalam font Wingdings berwarna kuning cerah dengan latar belakang biru tua (sebuah tindakan sabotase yang begitu absurd hingga melampaui batas pemahaman manusiawi), dia memutuskan untuk bertindak. Dia mengunci diri di ruang server kecil di ujung koridor, tempat yang berbau debu elektronik dan keputusasaan samar.

Dia mulai menggali log commit Git, melacak setiap perubahan pada main_style.css dan file-file terkait lainnya. Dia melihat jejak digital Riko dari PAS dan Laras dari DHU, jelas terlihat seperti jejak kaki gajah di taman bunga. Tapi ada sesuatu yang aneh. Ada beberapa perubahan minor, anomali halus, yang tidak cocok dengan pola serangan kedua departemen. Perubahan-perubahan ini terjadi pada jam-jam ganjil, seringkali hanya memodifikasi satu atau dua baris kode, menambahkan spasi ekstra, atau mengubah nilai heksadesimal warna sebesar satu digit. Tampak seperti kesalahan ketik acak, tetapi terjadi terlalu sering dan terlalu... terarah.

Dia memeriksa log akses server. Tidak ada yang mencurigakan, kecuali... lonjakan aktivitas jaringan singkat dari alamat IP internal yang terdaftar atas nama... Dimas Wicaksono. Dimas adalah anak magang baru di Departemen IT, seorang pemuda pendiam yang menghabiskan waktunya membaca forum-forum pemrograman kuno dan bereksperimen dengan teknologi usang. Gugun awalnya mengabaikannya; Dimas seharusnya tidak punya akses write ke repository utama.

Kemudian, mata Gugun tertuju pada sesuatu yang lain di log server: serangkaian pesan error aneh yang muncul sporadis dari daemon penjadwalan tugas (cron job) yang tidak dia kenali. Pesan itu berbunyi: StyleOverride Task: Applying 'Enhancements' from /var/temp/legacy_styles.css. Error: File signature mismatch. Applying partial fallback rules.

/var/temp/legacy_styles.css? File apa itu? Gugun mencoba mencarinya, tapi file itu tidak ada. Seolah-olah file itu muncul sebentar, digunakan oleh cron job misterius, lalu menghilang.

Pikiran Gugun kembali ke noda kopi berbentuk kode QR rusak di cangkirnya. Mungkinkah? Tidak, itu terlalu konyol. Tapi di GAS Sentosa, batas antara konyol dan mungkin seringkali setipis selembar kertas CSS. Dia juga teringat pada USB stick Ibu Seruni yang terus berkedip. Apa isinya? Dan bagaimana bisa Dimas si anak magang terlibat? Fokusnya terpecah. Dia curiga pada Ibu Seruni, curiga pada Dimas, bahkan curiga pada Pak Minto dan larutan pembersihnya.

## Klimaks Comic Sans

Konflik mencapai puncaknya saat presentasi kuartalan di hadapan dewan direksi. Pak Bronto sedang menampilkan slide berisi grafik penjualan yang meroket (berkat strategi marketingnya yang "berani"), ketika layar proyektor tiba-tiba berkedip. Grafik yang tadinya berwarna biru korporat yang solid berubah menjadi diagram batang berwarna merah muda dan kuning pastel. Judul slide, yang seharusnya "Pertumbuhan Eksponensial Kuartal 3", kini tertulis dalam font Comic Sans ukuran 96pt berwarna hijau limau.

Ruangan hening seketika. Para direksi menatap layar dengan ekspresi campuran antara bingung dan ngeri. Pak Bronto membeku, mulutnya ternganga. Ibu Seruni, yang duduk di barisan depan, tampak sama terkejutnya, namun ada kilatan aneh di matanya saat melihat USB stick-nya berkedip lebih cepat dari biasanya.

"Ini pasti ulah Divisi Desain!" raung Pak Bronto, menunjuk jari gemetar ke arah Ibu Seruni. "Mereka menyabotase presentasi saya dengan font terkutuk itu!"

"Jangan menuduh sembarangan, Bronto!" balas Ibu Seruni, nadanya dingin. "Mungkin sistemmu yang tidak kompatibel dengan keindahan sejati!"

Perdebatan sengit meletus, mengabaikan tatapan bingung para direksi. Gugun, yang berdiri di belakang ruangan dekat proyektor, merasa pusing. Comic Sans? Ini sudah melampaui sabotase biasa. Ini adalah deklarasi perang nuklir estetika.

Tiba-tiba, Dimas si anak magang, yang bertugas mengoperasikan laptop presentasi, mengangkat tangan dengan ragu. Semua mata tertuju padanya.

"Maaf, Pak, Bu," katanya pelan, wajahnya pucat. "Sepertinya... sepertinya saya yang salah."

## Pengakuan dan Ketidakjelasan Absolut

Semua terdiam. Dimas menjelaskan dengan suara bergetar. Ternyata, beberapa minggu lalu, dalam upaya untuk "mengoptimalkan pengalaman pengguna portal internal" (sebuah inisiatif pribadi yang tidak diminta siapa pun), dia menemukan sebuah script tua di forum pemrograman Geocities yang diarsipkan. Script itu menjanjikan "peningkatan gaya otomatis berbasis AI primitif". Tanpa memahami sepenuhnya cara kerjanya, Dimas mengadaptasi script itu dan menjalankannya sebagai cron job terjadwal di server, berpikir itu hanya akan menambahkan beberapa "sentuhan modern".

Script itu, yang ternyata ditulis oleh seorang programmer eksentrik di akhir tahun 90-an, dirancang untuk secara acak "memperbaiki" CSS berdasarkan interpretasinya yang sangat aneh tentang tren desain saat itu. Ia akan mengambil inspirasi dari berbagai sumber, termasuk file temporary yang mungkin tertinggal di sistem. Ia juga memiliki kecenderungan untuk kembali ke default font Comic Sans jika mengalami kebingungan.

Dan sumber inspirasi acak itu? Ternyata adalah USB stick Ibu Seruni. Bukan karena isinya dibaca langsung oleh script, tapi karena USB stick itu, yang merupakan prototipe eksperimental "Mood Stick" buatan DHU (dirancang untuk mengubah warna lampu LED berdasarkan "vibe" ruangan, sebuah proyek sampingan yang absurd), mengeluarkan interferensi elektromagnetik minor setiap kali berkedip. Interferensi ini, secara kebetulan yang hanya mungkin terjadi di alam semesta GAS Sentosa, kadang-kadang merusak file temporary yang digunakan script Dimas, menyebabkan perubahan CSS yang aneh dan tidak terduga. Noda kopi Pak Minto? Hanya noda kopi biasa, kebetulan saja bentuknya aneh. Pak Minto sendiri tidak tahu apa-apa soal CSS, dia lebih pusing memikirkan noda permen karet di karpet lobi.

Jadi, dalangnya adalah kombinasi dari anak magang yang terlalu bersemangat, script kuno yang sinting, dan USB stick eksperimental yang rewel. Pak Bronto dan Ibu Seruni, yang selama ini saling tuduh dan menyabotase, ternyata hanya memperparah kekacauan yang disebabkan oleh faktor-faktor yang sama sekali tidak mereka duga.

Para direksi saling pandang, lalu salah satu dari mereka, Pak Agung, Direktur Utama yang biasanya hanya terlihat saat pembagian dividen atau skandal besar, angkat bicara.

"Jadi," katanya perlahan, memijat pelipisnya. "Semua kekacauan ini... tombol pelangi, logo menyusut, Baby Shark di footer, dan... Comic Sans... disebabkan oleh anak magang, script dari zaman batu, dan... USB stick yang bisa merasakan vibe?"

Dimas mengangguk pasrah. Ibu Seruni tampak malu sekaligus sedikit bangga dengan kemampuan Mood Stick-nya. Pak Bronto hanya bisa menatap kosong ke layar proyektor yang masih menampilkan Comic Sans hijau limau.

## Gencatan Senjata Sementara Beraroma Kopi Dingin

Resolusi datang dengan cara yang sama absurdnya. Pak Agung, alih-alih memecat siapa pun, justru tertawa terbahak-bahak. "Ini adalah studi kasus manajemen perubahan yang paling... unik yang pernah saya lihat," katanya di sela tawa.

Dia kemudian mengeluarkan dekrit:

  1. Script Dimas segera dinonaktifkan dan dihapus dari muka bumi digital GAS Sentosa.

  2. USB Mood Stick Ibu Seruni disita sementara "untuk penelitian lebih lanjut" (kemungkinan besar akan berakhir sebagai pemberat kertas di meja Pak Agung).

  3. Semua deklarasi !important dan CSS inline yang ditanam selama perang harus dibersihkan oleh Gugun (dengan bayaran lembur yang layak, tentu saja).

  4. Untuk sementara waktu, hingga pedoman gaya baru yang disetujui bersama (oleh komite yang terdiri dari perwakilan semua departemen, termasuk Pak Minto dari Kebersihan) dirumuskan, portal internal akan menggunakan stylesheet default bawaan sistem. Yang mana, ironisnya, terlihat sangat mirip dengan desain awal sebelum perang dimulai.




Perang CSS GAS Sentosa edisi ke-173 berakhir bukan dengan kemenangan gemilang atau kekalahan telak, melainkan dengan semacam kelelahan kolektif dan penerimaan absurditas situasi. Pak Bronto dan Ibu Seruni masih saling melempar pandangan curiga di pantry, tapi setidaknya mereka tidak lagi menyabotase kode satu sama lain (untuk saat ini).

Gugun akhirnya bisa menikmati kopinya, meskipun masih dingin. Dia menghapus noda berbentuk kode QR rusak itu dari cangkirnya, merasa sedikit lega namun juga waspada. Dia tahu ini hanyalah gencatan senjata. Di suatu tempat di kedalaman sistem GAS Sentosa, mungkin masih ada script aneh lain yang menunggu untuk diaktifkan, atau mungkin konflik berikutnya akan berkisar pada Javascript. Dunia korporat memang penuh misteri yang tak terduga. Dan di GAS Sentosa, misteri itu cenderung datang dengan font yang buruk dan warna yang terlalu cerah.

---

**Illustration:** "A chaotic office scene. In the center, a panicked young intern (Dimas) confesses in front of a projector screen displaying a corporate sales chart ruined by giant green Comic Sans font. On one side, a furious marketing executive (Pak Bronto) points accusingly. On the other side, an elegant design head (Ibu Seruni) looks shocked, clutching a weirdly blinking USB stick necklace. Other employees look on in horror or confusion. The office decor is a bizarre mix of aggressive corporate branding and minimalist design clashing everywhere. Papers fly, coffee spills."
