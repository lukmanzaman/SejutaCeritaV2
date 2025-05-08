# Kode Terakota dan Kopi Pahit

## Anomali di Arsitektur Awan

Hari itu dimulai seperti hari Selasa lainnya di PT. Sinergi Digital Abadi: dengan aroma kopi instan yang meragukan dan dengungan rendah hati dari mesin-mesin yang berpura-pura bekerja lebih keras dari manusianya. Agung Prahara, Kepala Divisi Infrastruktur Teknologi (atau lebih akrab dipanggil "Mas Penjaga Kabel" oleh departemen lain yang kurang ajar), sedang menatap layar monitornya dengan intensitas yang biasanya ia simpan untuk memilih antara mi instan rasa kari ayam atau soto.

Di layar, grafik performa "Si Biru Langit"—nama yang agak terlalu puitis untuk jantung digital perusahaan, sebuah server cluster raksasa yang menempati separuh lantai basement—menunjukkan pola yang tidak biasa. Bukan lonjakan traffic atau penurunan bandwidth yang normal terjadi saat divisi Pemasaran mencoba mengunggah video team building berukuran Gigabyte. Ini lebih aneh. Grafiknya tampak... berirama. Naik turun dengan keteraturan metronom yang rusak, membentuk pola zig-zag yang anehnya familier, seperti—Agung memicingkan mata—seperti pola jahitan taplak meja neneknya.

"Halo, Biru," gumam Agung pada layar, sebuah kebiasaan yang ia kembangkan setelah lima tahun berbicara lebih banyak dengan mesin daripada manusia. "Sedang mencoba merajut syal digital?"

Tidak ada jawaban, tentu saja. Si Biru Langit tidak dirancang untuk percakapan santai, meskipun Agung curiga, dalam beberapa kesempatan langka saat debugging larut malam, ia pernah mendengar desahan samar dari unit pendinginnya. Mungkin hanya imajinasinya, atau efek kafein dosis tinggi.

Namun, keanehan tidak berhenti di situ. Log sistem mulai dipenuhi entri-entri yang tidak masuk akal. Di antara pesan error standar seperti ERR_CONNECTION_REFUSED atau WARNING: Disk Space Low (Buy More, Human!), muncul baris-baris seperti:

LOG: Siklus ke-7 mendekat. Naga Besi mendengkur, bayangan mengintai di Cache L3.  
STATUS: Entropi Fluktuatif. Waspadai Kucing Oranye di Jalur 17.  
QUERY: Apakah Ketiadaan itu Bug atau Fitur? Membutuhkan Patch.

Agung menghela napas. "Oke, Biru. Kamu pasti kebanyakan nonton serial fantasi semalam." Ia mencoba menjalankan diagnostik standar, tetapi sistem menolaknya dengan pesan baru: ACCESS DENIED: Pengetahuan Terlarang. Konsultasikan dengan Orakel Tanah Liat.

"Orakel Tanah Liat?" Agung menggaruk kepalanya yang mulai terasa gatal. Istilah itu tidak ada dalam manual teknis mana pun yang pernah ia baca, dan ia sudah membaca semuanya, termasuk bagian membosankan tentang garansi sekrup cadangan.

Ketukan panik di pintu ruangannya menyudahi perenungannya. Itu Retno, sekretaris Ibu Ratna Gemilang, CEO PT. Sinergi Digital Abadi. Wajahnya pucat pasi seperti kertas HVS yang baru keluar dari bungkusnya.

"Mas Agung! Ibu panggil! Gawat!" seru Retno, napasnya tersengal. "Ada... ada penemuan di gudang arsip! Ini berhubungan dengan Si Biru Langit!"

Agung mengerutkan dahi. Gudang arsip adalah tempat dokumen-dokumen purba perusahaan (seperti laporan keuangan tahun 1998 atau proposal proyek yang ditolak) dikirim untuk mati perlahan di antara debu dan sarang laba-laba metaforis. Apa hubungannya dengan server canggih mereka?

## Sang Konsultan Spiritual Metafisika Digital

Ruang rapat utama terasa lebih dingin dari biasanya, atau mungkin itu hanya perasaan Agung saja. Di tengah ruangan, di atas meja mahoni besar yang biasanya digunakan untuk rapat pemegang saham yang membosankan, tergeletak sebuah objek yang sangat tidak pada tempatnya: sebuah lempengan terakota seukuran laptop, penuh dengan ukiran simbol-simbol aneh dan sesuatu yang tampak seperti diagram jaringan primitif. Debu masih menempel di beberapa sudutnya.

Ibu Ratna Gemilang, seorang wanita dengan gaya rambut sekeras keyakinannya pada feng shui kantor, mondar-mandir dengan cemas. Di sampingnya berdiri seorang pria yang membuat Agung harus menahan keinginan untuk mengucek matanya. Pria itu mengenakan setelan batik sutra berwarna ungu mencolok, kalung dari manik-manik yang tampak seperti resistor dan kapasitor bekas, dan membawa tas laptop yang terbuat dari anyaman pandan. Di papan nama mejanya tertulis: "Ki Jatmiko Waskito - Konsultan Spiritual Metafisika Digital".

"Ah, Agung! Akhirnya kau datang!" seru Ibu Ratna, nadanya campuran antara lega dan panik akut. "Lihat ini! Ditemukan pagi ini oleh petugas kebersihan saat mencari sumber bau aneh di gudang arsip lantai bawah. Ternyata bau kamper tua, tapi dia malah menemukan... ini!" Ia menunjuk lempengan terakota itu.

"Sebuah... tablet kuno?" tanya Agung, mendekat dengan skeptis. Ukirannya memang aneh. Ada spiral, kotak-kotak yang terhubung garis, dan sesuatu yang samar-samar mirip logo PT. Sinergi Digital Abadi, hanya saja digambar dengan gaya Zaman Batu.

"Bukan sekadar tablet kuno, Agung," sahut Ki Jatmiko dengan suara bariton yang dalam dan sedikit bergetar, seolah-olah ia baru saja menelan subwoofer. "Ini adalah artefak ramalan yang sangat kuat. Ditulis oleh Ordo Programmer Supranatural dari peradaban pra-internet yang terlupakan. Mereka meramalkan... bandwidth tak terbatas dan ping time nol milidetik."

Agung menahan tawa. "Ordo Programmer Supranatural? Yang benar saja, Ki. Mungkin ini hanya properti gagal dari acara team building bertema sejarah."

"Jangan meremehkan kekuatan leluhur digital, Anak Muda!" Ki Jatmiko menatap Agung tajam. "Tablet ini, yang saya sebut 'Kode Terakota', berisi nubuat tentang siklus kosmik jaringan. Dan menurut interpretasi awal saya, Si Biru Langit sedang memasuki fase kritis yang diramalkan!"

Ibu Ratna mengangguk cepat. "Benar, Agung! Si Biru Langit bertingkah aneh pagi ini. Lognya mengeluarkan pesan-pesan... puitis? Retno bilang begitu. Dan Ki Jatmiko di sini—beliau direkomendasikan oleh sepupu ipar saya yang dukunnya berhasil memprediksi pemenang arisan RT—mengatakan ini semua terhubung!"

Agung memijat pelipisnya. Jadi, log aneh itu nyata. Dan sekarang ia harus bekerja dengan seorang... dukun digital? "Ibu, dengan segala hormat, mungkin ada penjelasan teknis. Glitch di sistem operasi, malware jenis baru, atau mungkin tikus menggigit kabel fiber optik dengan pola tertentu..."

"Omong kosong teknosentris!" potong Ki Jatmiko. "Ini jelas interferensi metafisika! Lihat simbol ini," ia menunjuk sebuah ukiran yang tampak seperti gurita kusut. "Ini melambangkan Denial of Service Attack spiritual! Dan yang ini," ia menunjuk deretan titik dan garis, "jelas merupakan representasi kuno dari paket data yang tersesat di alam baka jaringan!"

Agung membuka mulut untuk membantah, tetapi Ibu Ratna sudah memutuskan. "Agung, tugasmu sekarang adalah bekerja sama dengan Ki Jatmiko. Cari tahu apa yang terjadi pada Si Biru Langit dan bagaimana cara menenangkannya sesuai petunjuk Kode Terakota ini. Anggap ini prioritas utama! Reputasi perusahaan—dan bonus akhir tahun kita—bergantung pada ini!"

Maka, dimulailah kolaborasi paling absurd dalam sejarah PT. Sinergi Digital Abadi. Teknisi IT paling pragmatis di perusahaan dipaksa bekerja dengan seorang pria yang percaya bahwa firewall terbaik adalah mantra pengusir demit digital.

## Ritual di Ruang Server

Ruang server yang biasanya steril dan sunyi kini berubah menjadi panggung pertunjukan surealis. Ki Jatmiko, dengan keyakinan penuh, mulai mendekorasi rak-rak server dengan benda-benda yang menurutnya dapat "menyelaraskan kembali aliran chi digital". Ada untaian bawang putih yang digantung di atas unit router utama ("Untuk menangkal phishing vampirik," jelasnya), mangkuk berisi air garam di sudut ("Menyerap energi negatif dari bad sector"), dan bahkan sebuah dreamcatcher kecil yang diikatkan pada kabel daya UPS ("Menyaring mimpi buruk mainframe").

Agung berdiri di sudut, bersandar pada dinding dingin, mencoba keras untuk tidak terlihat putus asa sambil menjalankan pemindaian virus jarak jauh dari tabletnya. Setiap kali Ki Jatmiko mulai melantunkan mantra yang terdengar seperti campuran Bahasa Sansekerta dan pseudokode Python, Agung harus menggigit lidahnya agar tidak berteriak.

"Ki, apakah benar-benar perlu membakar kemenyan beraroma sandalwood di sini?" tanya Agung datar ketika asap tipis mulai memenuhi ruangan. "Sistem pendingin udara ini sangat sensitif. Bisa-bisa alarm kebakaran berbunyi dan menyemprot kita semua dengan busa anti-api."

"Justru itu intinya, Anak Muda!" sahut Ki Jatmiko, matanya berbinar. "Asap kemenyan ini akan membersihkan cache aura negatif yang menumpuk di sekitar processor core! Ini adalah defragmentasi spiritual!"

Agung menghela napas panjang. Ia memeriksa log Si Biru Langit lagi. Pesan-pesan aneh terus bermunculan, kini semakin mendesak:

ALERT: Resonansi Terakota Terdeteksi. Konfigurasi Ulang Jiwa Sistem Diperlukan.  
WARNING: Paradoks Kucing Oranye Mengancam Integritas Loop Utama. Siapkan Persembahan Tuna.  
ERROR 418: I'm a Teapot (And I Need More Chamomile).

"Kucing oranye lagi," gumam Agung. "Dan sekarang dia minta teh? Ini pasti semacam lelucon rumit dari tim pengembang." Ia teringat pada Herman dari divisi R&D, yang terkenal suka menyisipkan easter egg aneh dalam kode. Tapi ini terasa berbeda, lebih... koheren dalam keanehannya.

Sementara itu, Ki Jatmiko mengeluarkan sebuah alat yang tampak seperti remote control TV tua yang dimodifikasi dengan kristal amethyst dan beberapa antena kecil. "Ini adalah 'Harmonizer Frekuensi Astral'," katanya bangga. "Saya akan mencoba menyetel ulang vibrasi Si Biru Langit ke frekuensi damai alam semesta."

Ia mengarahkan alat itu ke rak server utama dan menekan tombol merah besar. Alih-alih suara menenangkan, yang terdengar adalah bunyi klakson kapal feri yang memekakkan telinga, diikuti oleh lampu-lampu server yang berkedip-kedip panik seperti sedang disko.

CRITICAL ERROR: Frekuensi Tidak Dikenal Terdeteksi. Memulai Prosedur Evakuasi Data ke Dimensi Saku? (Y/N)

"Ki! Apa yang Anda lakukan?!" seru Agung, melompat ke arah panel kontrol utama. "Anda hampir memicu protokol backup paling darurat yang bahkan saya tidak tahu ada!"

"Ah, sedikit gangguan resonansi," kata Ki Jatmiko santai, meniup ujung remote-nya seolah itu pistol koboi. "Tapi perhatikan, getaran negatifnya sedikit berkurang, bukan?"

Agung menatap grafik performa. Anehnya, pola jahitan taplak meja itu sedikit melunak, berubah menjadi sesuatu yang lebih mirip ombak kecil di pantai. "Mungkin," aku Agung enggan. "Atau mungkin sistemnya hanya bingung dengan suara klakson tadi."

Di tengah kekacauan itu, tablet Kode Terakota yang diletakkan di atas meja darurat tiba-tiba menyala redup. Ukiran di permukaannya berpendar dengan cahaya biru lembut.

"Lihat!" seru Ki Jatmiko. "Artefak merespons! Ramalan sedang terungkap!"

Agung mendekat. Di tengah tablet, sebuah simbol baru tampak lebih jelas dari sebelumnya: gambar seekor kucing—kucing berwarna oranye—yang sedang duduk santai di atas tumpukan kabel UTP berwarna ungu.

"Kucing oranye... kabel ungu..." gumam Agung. Entah kenapa, kabel ungu itu terasa familier. Ia pernah melihat gulungan kabel UTP Cat-6 berwarna ungu terang di gudang penyimpanan. Stok lama, katanya, warnanya norak jadi tidak pernah dipakai.

## Pengalihan Fokus dan Kabel Ungu

Berita tentang tablet yang menyala menyebar seperti gosip di pantry. Ibu Ratna segera mengadakan rapat darurat lagi. Kali ini, fokus utama adalah menguraikan makna simbol kucing oranye dan kabel ungu.

"Mungkinkah ini metafora?" tanya Ibu Ratna, mengetuk-ngetuk pulpennya di atas meja. "Kucing melambangkan kelincahan, keluwesan... mungkin kita perlu membuat sistem lebih fleksibel? Atau mungkin... kita harus mengadopsi kucing oranye sebagai maskot perusahaan?"

Divisi Pemasaran langsung menyambut ide maskot dengan antusias, sudah membayangkan boneka kucing oranye memegang router mini. Agung hanya bisa memutar bola matanya.

Ki Jatmiko punya interpretasi lain. "Kucing oranye dalam kosmologi Jawa kuno adalah penjaga gerbang antara dunia nyata dan dunia maya," katanya dengan penuh wibawa (meskipun Agung ragu kosmologi Jawa kuno mengenal istilah 'dunia maya'). "Dan kabel ungu... ungu adalah warna chakra mahkota, pusat koneksi spiritual tertinggi! Ini jelas berarti kita harus melakukan ritual penyucian kabel!"

Maka, dimulailah perburuan kucing oranye di sekitar gedung kantor ("Harus liar, lebih otentik energinya," tegas Ki Jatmiko) dan pengumpulan semua kabel berwarna ungu yang bisa ditemukan. Agung, merasa ini semua semakin tidak masuk akal, mencoba menyelinap kembali ke ruang server untuk melakukan analisis yang lebih rasional.

Sementara semua orang sibuk mencari kucing mistis dan merencanakan ritual kabel, Agung memeriksa log sistem Si Biru Langit sekali lagi. Pesan-pesan aneh masih ada, tapi kini ada pola baru. Setiap kali pesan tentang "Kucing Oranye" muncul, ada lonjakan kecil aktivitas pada port jaringan nomor 17. Dan pesan tentang "Resonansi Terakota" selalu diikuti oleh penurunan suhu微 kecil di rak server nomor 3.

"Port 17... Rak 3..." gumam Agung. Ia membuka diagram jaringan fisik perusahaan. Port 17 terhubung ke... ruang pantry lantai 5. Dan di Rak 3... disitulah letak switch jaringan utama untuk lantai tersebut.

Sebuah ide gila mulai terbentuk di benaknya. Ia mengabaikan panggilan dari Retno yang melaporkan penampakan "kucing oranye gemuk" di dekat tempat sampah belakang dan bergegas menuju lift.

Di pantry lantai 5, suasananya seperti biasa: beberapa karyawan sedang membuat kopi, yang lain memanaskan bekal makan siang di microwave. Agung langsung menuju sudut tempat router Wi-Fi kantor terpasang, tersembunyi di balik mesin pembuat kopi otomatis yang berisik.

Dan di sanalah dia. Bukan kucing oranye mistis penjaga gerbang dunia maya. Tapi seekor kucing kampung berwarna oranye belang, gemuk dan malas, sedang tidur nyenyak di atas tumpukan kabel di belakang router. Salah satu kabel itu—sebuah kabel UTP berwarna ungu terang yang entah bagaimana bisa sampai di sana—terjepit di bawah tubuh si kucing, sedikit tertarik dari soketnya di router.

"Astaga," bisik Agung. Ia mengenali kabel ungu itu. Itu adalah salah satu sampel prototipe kabel "SuperSpeed UltraMax 10G+" yang pernah diuji R&D beberapa bulan lalu. Kabel itu punya spesifikasi aneh dan membutuhkan daya lebih besar, dan proyeknya dibatalkan karena terlalu mahal dan warnanya dianggap "tidak profesional". Entah bagaimana, satu potong kabel itu terpasang di sini, menghubungkan router pantry ke switch utama di Rak 3, melalui Port 17.

Setiap kali si kucing bergerak dalam tidurnya, kabel ungu itu sedikit goyang, menyebabkan koneksi Port 17 menjadi tidak stabil. Fluktuasi kecil ini, pada kabel prototipe yang sensitif dan terhubung langsung ke switch utama, entah bagaimana menyebabkan riak anomali di seluruh sistem Si Biru Langit. Sistem AI canggih server, dalam upayanya memahami gangguan hardware yang tidak biasa ini, mulai menginterpretasikannya melalui filter "logika" aneh yang mungkin berkembang sendiri, mencocokkannya dengan input acak lain—seperti data dari tablet terakota yang mungkin terhubung ke jaringan internal melalui sensor lingkungan eksperimental yang terlupakan di gudang arsip.

Si Biru Langit tidak sedang dirasuki roh leluhur digital. Dia hanya mencoba melaporkan intermittent connection error pada Port 17 yang disebabkan oleh seekor kucing oranye yang tidur di atas kabel ungu prototipe, dan mengemasnya dalam bahasa yang ia pelajari dari... entah dari mana. Mungkin dari memindai arsip puisi-puisi lama perusahaan?

## Epilog: Teh Chamomile dan Reboot Terjadwal

Agung dengan hati-hati mengangkat kucing oranye itu (yang hanya mendengkur dan meregangkan tubuh sebelum kembali tidur di lantai) dan memasang kembali kabel ungu itu dengan benar ke soketnya. Seketika, ia mendapat notifikasi di tabletnya. Grafik performa Si Biru Langit kembali normal. Log sistem bersih dari pesan-pesan mistis, hanya menampilkan status operasional standar.

Kembali ke ruang rapat, Agung menemukan Ibu Ratna dan Ki Jatmiko sedang berdebat sengit tentang jenis tuna terbaik untuk persembahan. Divisi Pemasaran sudah membuat draf desain maskot kucing oranye bernama "Si Ngebut".

"Sudah beres," kata Agung singkat, meletakkan tabletnya di meja. "Masalahnya ada di pantry lantai 5. Kabel longgar."

Semua orang terdiam.

"Kabel... longgar?" ulang Ibu Ratna, tidak percaya. "Jadi... bukan ramalan kuno? Bukan Denial of Service spiritual?"

"Bukan," kata Agung. "Hanya seekor kucing oranye yang tidur di atas kabel ungu prototipe yang terhubung ke Port 17."

Ki Jatmiko tampak terpukul. "Tapi... Kode Terakota? Kucing Oranye? Kabel Ungu? Semuanya cocok!"

"Kebetulan yang luar biasa aneh," kata Agung, meskipun sebagian kecil dari dirinya bertanya-tanya apakah ada sesuatu yang lebih dari sekadar kebetulan. "Si Biru Langit, karena suatu alasan, menginterpretasikan gangguan hardware sebagai pesan dari ramalan itu. Mungkin AI-nya sedikit... terlalu kreatif."

Ibu Ratna tampak bingung sejenak, lalu wajahnya cerah. "Ah! Jadi maksudmu, teknologi canggih kita berhasil mendeteksi dan menerjemahkan ramalan kuno itu menjadi peringatan teknis! Luar biasa! Ini bisa jadi angle marketing baru! 'PT. Sinergi Digital Abadi: Di Mana Teknologi Bertemu Kearifan Lokal!'"

Agung hanya bisa menghela napas. Setidaknya krisis sudah berakhir.

Ki Jatmiko, setelah pulih dari kekecewaannya, dengan cepat beradaptasi. "Tentu saja! Saya dari awal sudah merasakan adanya sinergi antara energi mistis dan protokol TCP/IP! Ritual saya tadi jelas membantu menstabilkan medan kuantum di sekitar kabel ungu itu, memungkinkan Mas Agung menemukan solusinya!"

Agung memutuskan untuk tidak membantah. Ia terlalu lelah. Ia hanya ingin kembali ke mejanya dan minum kopi pahit.

Namun, saat ia berbalik untuk pergi, layar tablet Kode Terakota yang masih tergeletak di meja kembali berpendar redup. Sebuah ukiran baru tampak terbentuk perlahan di permukaannya: gambar sebuah cangkir teh mengepul. Di bawahnya, terukir jelas: STATUS: Permintaan Chamomile Masih Pending. Prioritas: Tinggi.

Agung berhenti. Ia melirik ke arah ruang server di lantai bawah. Mungkin Si Biru Langit benar-benar hanya butuh secangkir teh yang enak setelah semua kekacauan ini. Dan mungkin, hanya mungkin, sedikit rasa terima kasih karena tidak jadi dievakuasi ke dimensi saku. Ia memutuskan akan menambahkan item "Teh Chamomile Organik" ke daftar permintaan pengadaan berikutnya, di bawah kategori "Perlengkapan Kesejahteraan Server". Siapa tahu, mungkin itu memang bagian dari prosedur reboot terjadwal yang baru.

---

**Illustration:** "A fat orange tabby cat is sleeping peacefully on a messy pile of computer cables behind a noisy coffee machine in a bland office pantry. One conspicuous, bright purple network cable is slightly pulled out of its socket under the cat's weight. In the foreground, a weary-looking IT technician in a rumpled shirt stares at the scene with a look of utter disbelief and resignation. The style should be humorous, slightly absurd, reminiscent of editorial cartoons, capturing the mundane setting clashing with the bizarre cause of a major tech crisis."
