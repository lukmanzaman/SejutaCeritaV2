# Kompilasi Kernel Rasa Tropis

Guntur Wirjawan menatap layar monitornya dengan intensitas seseorang yang mencoba memahami puisi Vogon melalui terjemahan mesin ganda. Di layar, sebuah pesan kesalahan berkedip malas, tidak seperti pesan kesalahan biasa yang panik dan penuh tanda seru merah menyala. Pesan ini berwarna hijau teduh, dengan font yang tampak seperti ditulis tangan oleh seseorang yang baru saja menikmati es kelapa muda di pantai. Bunyinya: "Operasi Gagal: Tingkat Kemanisan Kernel Tidak Optimal. Harap Pertimbangkan Penambahan Pupuk Kalium Organik (Referensi: Direktori /dev/akar/nutrisi)."

"Pupuk kalium?" gumam Guntur, mengusap pelipisnya yang mulai berdenyut. Ini adalah tiket ketiga hari ini mengenai ManggaOS versi 1.7 'Arumanis', sistem operasi revolusioner—atau setidaknya, itu yang dikatakan brosur pemasaran—yang dikembangkan TeknoSolusi Prima Mandiri Sejahtera untuk klien mereka yang paling eksentrik, sebuah koperasi agrobisnis bernama "Subur Makmur Sentosa Jaya Abadi Selamanya".

ManggaOS bukanlah sistem operasi biasa. Alih-alih berjalan pada silikon dingin dan logam tak berperasaan, intinya, atau *kernel*-nya, entah bagaimana terintegrasi secara simbiotik dengan buah mangga Harum Manis asli, yang ditanam secara khusus di kebun belakang kantor Subur Makmur. Jangan tanya bagaimana cara kerjanya. Manual teknisnya setebal kamus Bahasa Sansekerta-Klingon dan sebagian besar berisi diagram alir yang menyerupai resep rujak buah kompleks, serta peringatan samar tentang "jangan pernah menjalankan *defrag* saat musim hujan". Yang Guntur tahu, tugasnya adalah memperbaiki *bug*, dan *bug* kali ini berbau seperti buah yang terlalu matang.

"Sudah coba *reboot* pohonnya?" Suara Pak Broto, Manajer Divisi Troubleshooting dan Solusi Kreatif (baca: orang yang menyuruh Guntur melakukan hal mustahil), menggelegar dari belakang kubikelnya. Pak Broto memiliki postur tubuh seperti lemari es dua pintu dan keyakinan teguh bahwa semua masalah teknologi dapat diselesaikan dengan mematikan dan menyalakannya kembali, terlepas dari apakah benda itu memiliki tombol daya atau tidak.

"Ini bukan pohon, Pak," kata Guntur sabar, untuk kesekian kalinya minggu ini. "Ini... buahnya. Yang terhubung ke unit pemrosesan pusat melalui... yah, semacam antarmuka bio-digital berbasis pelepah pisang kering." Deskripsi ini mungkin tidak akurat secara teknis, tapi itu yang terdekat yang bisa Guntur pahami dari dokumentasi. Naratornya sendiri, jujur saja, juga agak bingung. Ada bagian dalam manual yang menyebutkan 'resonansi kuantum klorofil' dan 'transfer data melalui miselium jamur', tapi itu terdengar seperti sesuatu yang akan Anda dengar dari seorang fisikawan yang terlalu banyak minum kopi luwak.

"Intinya sama saja, kan?" balas Pak Broto, melambai tak acuh. "Buah itu tumbuh di pohon. Jadi, *reboot* pohonnya. Atau setidaknya, siram yang benar. Mungkin kurang air."

Guntur menghela napas. Menjelaskan konsep *kernel panic* pada Pak Broto sama efektifnya dengan mencoba mengajari seekor tapir cara bermain catur kuantum. "Masalahnya bukan kurang air, Pak. Pesan kesalahannya menyebutkan 'tingkat kemanisan kernel tidak optimal' dan merekomendasikan 'pupuk kalium organik'. Ini lebih ke masalah... nutrisi?"

Pak Broto mengerutkan kening, sebuah proses yang melibatkan pergerakan otot wajah yang signifikan. "Nutrisi? Komputer kok butuh nutrisi? Memangnya mau ikut lomba binaraga? Coba saja *uninstall* fitur nutrisinya."

Guntur memutuskan untuk tidak menjelaskan bahwa 'kernel' dalam konteks ini merujuk pada inti sistem operasi, bukan biji mangga di dalamnya (meskipun, sejujurnya, siapa yang tahu pasti dengan ManggaOS?). Sebaliknya, ia berkata, "Saya rasa kita perlu menghubungi pihak Subur Makmur, Pak. Khususnya bagian perawatan kebun mereka. Mungkin mereka tahu tentang pupuk kalium ini."

"Hubungi Ibu Sulis kalau begitu," kata Pak Broto. "Dia yang paling tahu soal mangga-mangga aneh itu. Tapi ingat, Guntur, *deadline*! Klien ingin presentasi fitur baru 'Sinkronisasi Kalender Panen Otomatis' lusa. Pastikan tidak ada lagi pesan error beraroma buah busuk saat demo." Pak Broto menepuk bahu Guntur dengan kekuatan yang cukup untuk membuat tulang selangkanya bergetar, lalu berbalik dan berjalan pergi, mungkin untuk menyarankan *reboot* pada mesin fotokopi yang sedang macet.

Guntur menatap kembali layar hijau teduh itu. Pupuk kalium organik. Ini jelas bukan hari yang biasa di kantor. Tapi sekali lagi, sejak proyek ManggaOS dimulai, tidak ada lagi hari yang bisa disebut 'biasa'.

## Kunjungan ke Sumber Aroma

Perjalanan ke kantor Subur Makmur Sentosa Jaya Abadi Selamanya selalu menjadi pengalaman tersendiri. Kantornya terletak di pinggiran kota, terjepit di antara pabrik kerupuk udang yang aromanya menusuk hidung dan sebuah lapangan luas yang tampaknya hanya digunakan untuk menjemur kasur kapuk secara massal. Namun, begitu memasuki gerbangnya, suasana berubah drastis. Udara terasa lebih segar, dipenuhi aroma bunga dan tanah lembap, dan alih-alih gedung perkantoran steril, yang ada adalah serangkaian bungalow kayu beratap rumbia yang terhubung oleh jalan setapak berkerikil. Dan tentu saja, pohon-pohon mangga. Ratusan pohon mangga, berjejer rapi seperti tentara yang sedang apel pagi, daunnya hijau subur dan beberapa di antaranya bergelantungan buah ranum berwarna kuning kemerahan.

Di tengah kebun inilah unit pemrosesan pusat ManggaOS berada. Bukan sebuah rak server berdengung di ruang ber-AC, melainkan sebuah struktur mirip gazebo terbuka, di mana sebuah mangga Harum Manis berukuran cukup besar tergeletak anggun di atas bantalan beludru hijau. Kabel-kabel aneh berwarna cokelat, tampak seperti sulur tanaman yang dikeringkan, menjulur dari pangkal buah, terhubung ke sebuah kotak kayu berukir yang berdengung pelan. Di sekeliling gazebo, beberapa teknisi berompi hijau dengan logo Subur Makmur tampak sibuk menyiram tanaman atau sekadar menatap pohon dengan ekspresi penuh makna.

Guntur menemukan Ibu Sulis sedang duduk di bawah pohon mangga terbesar, memegang sebuah tablet tipis sambil bergumam pelan pada sekeranjang mangga muda di pangkuannya. Ibu Sulis adalah wanita paruh baya dengan senyum ramah permanen dan mata yang bersinar penuh rahasia kebun. Ia mengenakan kebaya batik dan rambutnya disanggul rapi, dihiasi sekuntum bunga kamboja. Ia adalah Kepala Divisi Perawatan Flora dan Integrasi Bio-Digital Subur Makmur, sebuah jabatan yang terdengar lebih cocok untuk novel fantasi daripada perusahaan agrobisnis.

"Permisi, Ibu Sulis?" sapa Guntur.

Ibu Sulis mendongak, senyumnya melebar. "Ah, Mas Guntur dari TeknoSolusi! Ada angin apa membawa Mas ke kebun kami yang sederhana ini? Mau mencicipi mangga Podang terbaru kami? Manisnya pas, sedikit asam segar, cocok untuk rujak atau jus."

"Terima kasih tawarannya, Bu," kata Guntur sopan. "Tapi kedatangan saya kali ini terkait ManggaOS. Kami mendapat laporan *bug* lagi."

Ekspresi Ibu Sulis tidak berubah, tetap ramah, namun ada kilatan geli di matanya. "Oh, si 'Arumanis' ngambek lagi? Ada apa kali ini? Minta dipijat pakai minyak kelapa murni lagi?"

Guntur mengeluarkan ponselnya dan menunjukkan pesan kesalahan. "Kali ini dia bilang 'tingkat kemanisan kernel tidak optimal' dan minta 'pupuk kalium organik'."

Ibu Sulis terkekeh pelan. "Ah, ya, kalium. Dia memang sedikit rewel soal itu. Terutama kalau cuaca sedang mendung begini. Dia jadi kurang bersemangat."

"Jadi... ini bukan *bug*?" tanya Guntur, merasa secercah harapan sekaligus kebingungan yang semakin menjadi.

"Tergantung bagaimana Mas mendefinisikan '*bug*',” kata Ibu Sulis sambil meletakkan tabletnya. "Bagi kami, ini lebih seperti... permintaan preferensi. Seperti Mas yang lebih suka kopi hitam tanpa gula, 'Arumanis' lebih suka tanahnya kaya kalium untuk bisa bekerja optimal. Terutama untuk tugas-tugas berat seperti... apa kemarin yang dilaporkan? Oh ya, menjalankan simulasi pasar berjangka komoditas pala selama seratus tahun ke depan."

Guntur menganga. Simulasi pasar berjangka pala? Pantas saja kernelnya 'kurang manis'. Itu pasti membutuhkan daya komputasi yang setara dengan mencoba menghitung berapa banyak malaikat yang bisa menari di ujung jarum sambil bermain halma.

"Tapi, Bu," protes Guntur, "ini sistem operasi. Seharusnya tidak peduli dengan pupuk. Harusnya dia menjalankan perintah, bukan meminta perawatan spa tanaman."

"Nah, di situlah keunikan ManggaOS, Mas," jelas Ibu Sulis dengan sabar. "Ini bukan sekadar kode. Ini perpaduan harmonis antara alam dan teknologi. Seperti membuat batik tulis, perlu kesabaran, perasaan, dan... ya, kadang sedikit pupuk kandang pilihan."

Guntur merasa sakit kepalanya kembali. "Jadi, solusinya apa, Bu? Apa saya harus mengirim tim untuk menaburkan pupuk di sekitar gazebo?"

"Oh, tidak perlu serepot itu," kata Ibu Sulis sambil berdiri. "Saya sudah siapkan larutan kalium organik spesial kami. Tinggal disiramkan sedikit di dekat... *port* nutrisinya." Ia menunjuk ke salah satu kabel sulur yang terhubung ke kotak kayu. Di ujung kabel itu, terdapat semacam corong kecil yang terbuat dari batok kelapa.

"Jadi... saya tinggal menyiramkan ini ke sana?" tanya Guntur, tak percaya.

"Betul. Tapi pelan-pelan saja, ya. Jangan sampai tersedak," jawab Ibu Sulis dengan wajah serius. "Dan pastikan pakai gayung khusus ini." Ia menyerahkan sebuah gayung kecil yang terbuat dari tempurung kelapa halus, gagangnya diukir dengan motif tribal yang rumit. "Gayung biasa kadang mengandung residu deterjen, bisa bikin *kernel panic*."

Guntur menatap gayung di tangannya, lalu ke corong batok kelapa, lalu ke mangga besar di atas bantalan beludru. Ini jelas bagian paling absurd dari pekerjaannya sejauh ini. Dan mengingat pekerjaannya melibatkan sistem operasi berbasis mangga, itu pencapaian tersendiri. Naratornya merasa ini adalah momen yang tepat untuk mengingatkan bahwa manual ManggaOS juga memiliki bab khusus tentang 'Ritual Penyiraman Fajar' yang melibatkan nyanyian dalam dialek Jawa kuno, tapi Guntur sepertinya belum siap untuk informasi itu.

## Misteri Pupuk dan Kode yang Merajuk

Dengan hati-hati, Guntur menuangkan larutan keruh berwarna cokelat keemasan dari gayung tempurung kelapa ke dalam corong batok kelapa. Cairan itu mengalir pelan ke dalam kabel sulur, diiringi suara 'gluk-gluk' lembut yang anehnya menenangkan. Di layar monitor kecil di samping gazebo, pesan kesalahan hijau teduh berkedip beberapa kali, lalu menghilang, digantikan oleh logo ManggaOS yang tersenyum—sebuah ikon mangga Harum Manis dengan kacamata hitam kecil.

"Nah, kan? Sudah baikan dia," kata Ibu Sulis puas. "Anak manis."

Guntur masih mencoba memproses apa yang baru saja terjadi. Ia baru saja 'memperbaiki' *bug* sistem operasi dengan menyiramkan pupuk. Ini melanggar setidaknya selusin prinsip dasar ilmu komputer yang pernah ia pelajari.

"Tapi, Bu," Guntur memberanikan diri bertanya, "Kenapa ini tidak ada di dokumentasi? Maksud saya, prosedur 'pemberian nutrisi kalium saat kernel kurang manis'? Saya sudah baca manualnya bolak-balik."

Ibu Sulis tersenyum misterius. "Oh, itu? Sengaja tidak kami tulis. Kami pikir itu bagian dari... pengalaman pengguna yang intuitif."

Guntur merasa ada yang tidak beres. Pengalaman pengguna intuitif? Atau sesuatu yang sengaja disembunyikan? Ia teringat percakapan singkatnya dengan salah satu teknisi Subur Makmur minggu lalu, saat ia memperbaiki masalah *driver* printer yang menolak mencetak dokumen dengan kata 'pestisida' di dalamnya. Teknisi itu, seorang pemuda kurus bernama Dodo, sempat bergumam tentang "programmer asli ManggaOS" yang "sedikit... terobsesi" dan "punya aturan aneh sendiri".

"Programmer asli?" tanya Guntur, mencoba terdengar santai. "Siapa yang sebenarnya merancang arsitektur dasar ManggaOS ini, Bu?"

Senyum Ibu Sulis sedikit memudar. "Oh, itu... Mas Bambang namanya. Seorang jenius, sungguh. Tapi agak... eksentrik. Dia percaya bahwa kode terbaik adalah kode yang tumbuh, bukan ditulis. Dia yang pertama kali punya ide mengintegrasikan OS dengan mangga kesayangannya."

"Mas Bambang masih bekerja di sini?"

"Sayangnya tidak," jawab Ibu Sulis pelan. "Dia mengundurkan diri setahun yang lalu. Katanya mau 'mencari harmoni bio-digital yang lebih murni' di pedalaman Kalimantan. Kami belum mendengar kabarnya lagi sejak itu."

Guntur merasa seperti detektif dalam novel misteri yang tokoh utamanya adalah buah tropis. Ada programmer jenius yang menghilang, sistem operasi yang rewel soal pupuk, dan dokumentasi yang tidak lengkap. Ini semua terasa seperti... pengalihan. Seolah-olah masalah sebenarnya bukanlah pupuk kalium, tapi sesuatu yang lebih dalam, tersembunyi di dalam kode atau mungkin di dalam filosofi aneh Mas Bambang.

Ia teringat sesuatu yang lain. Di salah satu log *error* lama yang ia periksa, ada entri aneh yang muncul sesekali, bahkan ketika sistem tampak berjalan normal. Bunyinya: "Peringatan Minor: Fluktuasi Tak Terduga pada Modul Aroma Sintetis v.3.1 'Melati'. Mengkalibrasi ulang..." Guntur awalnya mengabaikannya, menganggapnya sebagai bagian dari keanehan ManggaOS yang biasa. Tapi sekarang...

"Bu Sulis," tanya Guntur lagi, "Apakah Mas Bambang ini punya... preferensi khusus soal aroma? Mungkin... melati?"

Mata Ibu Sulis melebar sejenak, sebelum kembali tenang. "Melati? Wah, saya kurang tahu, Mas. Setahu saya, dia lebih suka aroma tanah basah setelah hujan. Tapi kenapa Mas bertanya?"

"Tidak apa-apa, Bu. Hanya penasaran," jawab Guntur, meskipun benaknya mulai berputar. Modul aroma melati? Pupuk kalium? Programmer eksentrik yang menghilang? Apakah ini semua terhubung? Naratornya merasa perlu memberi tahu Guntur bahwa ia mungkin terlalu banyak menonton film detektif, tapi memutuskan untuk diam saja. Kebingungan Guntur jauh lebih menghibur.

Saat Guntur kembali ke kantor TeknoSolusi, ia membawa serta sekeranjang kecil mangga Harum Manis pemberian Ibu Sulis (sebagai 'oleh-oleh untuk kernel di kantor', katanya) dan sebuah gayung tempurung kelapa yang ia selipkan diam-diam ke dalam tasnya. Ia punya firasat bahwa gayung ini, sekecil dan seaneh apa pun kelihatannya, mungkin akan berguna lagi. Dan ia bertekad untuk mencari tahu apa sebenarnya yang terjadi dengan ManggaOS, Mas Bambang, dan obsesi misterius terhadap pupuk kalium dan aroma melati. Mungkin jawaban tidak terletak pada kode, tapi pada cara Ibu Sulis merawat pohon-pohonnya dengan penuh kasih sayang, atau mungkin pada gayung kelapa yang aneh ini.

## Debugging dengan Gayung dan Aroma

Kembali di kubikelnya yang suram, Guntur menatap layar. ManggaOS di sistem pengujiannya tampak berjalan normal setelah 'pemupukan' virtual yang ia simulasikan (jangan tanya bagaimana caranya, itu melibatkan skrip Python kompleks dan file .jpeg aroma tanah basah). Namun, Guntur tidak bisa menghilangkan perasaan gelisah. Pesan error kalium itu terasa terlalu spesifik, terlalu... disengaja. Dan Ibu Sulis, meskipun ramah, terasa menyembunyikan sesuatu.

Ia memutuskan untuk menggali lebih dalam. Mengabaikan tumpukan tiket *bug* lain yang menuntut perhatian (termasuk satu dari klien pabrik tahu yang melaporkan komputernya mengeluarkan suara mendesis seperti tahu digoreng setiap kali membuka *spreadsheet*), Guntur membuka kode sumber ManggaOS.

Kode ManggaOS adalah mahakarya surealisme pemrograman. Variabel diberi nama seperti `tingkat_keasaman_pikiran`, `koefisien_resonansi_klorofil`, dan `jumlah_mimpi_indah_semalam`. Komentar dalam kode seringkali berupa haiku tentang musim panen atau kutipan filsuf obskur. Menavigasinya seperti mencoba membaca peta harta karun yang digambar oleh seseorang yang sedang berhalusinasi.

Guntur memfokuskan pencariannya pada modul yang berkaitan dengan manajemen sumber daya dan penanganan kesalahan, khususnya yang terkait dengan 'kernel'. Ia mencari referensi apa pun tentang 'kalium', 'nutrisi', atau 'kemanisan'. Hasilnya nihil. Tidak ada satu baris kode pun yang secara eksplisit meminta pupuk kalium.

Frustrasi, Guntur bersandar di kursinya. Mungkin Pak Broto benar? Mungkin ini hanya kebetulan aneh? Atau mungkin ia yang mulai gila karena terlalu lama menatap kode aneh ini?

Lalu matanya tertumbuk pada gayung tempurung kelapa yang tergeletak di mejanya. Ia mengambilnya, memutar-mutarnya di tangan. Ukirannya halus, terasa nyaman digenggam. Entah kenapa, ia merasa perlu memeriksanya lebih teliti. Dengan menggunakan kaca pembesar darurat (alias bagian bawah botol air mineral), ia mengamati bagian dalam gayung.

Dan di sanalah ia menemukannya. Terukir sangat halus di dasar bagian dalam gayung, hampir tak terlihat, adalah serangkaian simbol kecil. Bukan huruf, bukan angka, tapi semacam... diagram sirkuit mini? Atau mungkin notasi musik kuno? Atau resep rahasia?

Guntur memotret ukiran itu dengan ponselnya dan memperbesarnya di layar komputer. Setelah beberapa saat memicingkan mata dan membandingkannya dengan beberapa simbol obskur yang pernah ia lihat di sudut-sudut terdalam dokumentasi ManggaOS, ia menyadari apa itu. Itu bukan diagram sirkuit biasa. Itu adalah representasi visual dari *dependency tree* (pohon ketergantungan) untuk sebuah modul spesifik dalam ManggaOS. Modul... Aroma Sintetis v.3.1 'Melati'.

Jantung Guntur berdegup kencang. Jadi, gayung ini bukan sekadar alat siram. Ini adalah... kunci? Petunjuk yang disamarkan?

Ia kembali ke kode, kali ini mencari modul 'Melati'. Modul ini seharusnya hanya bertanggung jawab untuk menghasilkan aroma menyenangkan (seperti melati segar atau roti baru dipanggang) sebagai pengganti bunyi 'beep' sistem yang membosankan. Fitur yang terdengar sepele, bahkan sedikit konyol. Tapi ketika Guntur memeriksanya lebih dekat, ia menemukan sesuatu yang aneh.

Modul 'Melati' memiliki ketergantungan tersembunyi pada status sensor nutrisi tanah virtual. Dan ada fungsi aneh di dalamnya, terkubur di bawah lapisan kode yang tampaknya tidak relevan, yang akan memicu pesan kesalahan 'tingkat kemanisan kernel tidak optimal' JIKA DAN HANYA JIKA:
1.  Sistem menjalankan tugas komputasi yang sangat berat (seperti simulasi pasar pala).
2.  Sensor nutrisi virtual mendeteksi kadar 'kalium' di bawah ambang batas tertentu.
3.  DAN... *input* terakhir ke sistem BUKAN berasal dari perangkat standar (keyboard, mouse), melainkan dari... antarmuka 'Ritual Perawatan Khusus'.

Antarmuka 'Ritual Perawatan Khusus' ini tidak terdokumentasi di mana pun, kecuali dalam beberapa komentar kode samar yang menyebutkan 'input sensorik berbasis niat baik' dan 'validasi melalui media tempurung kelapa terionisasi'.

Semuanya mulai masuk akal, dalam cara yang sangat tidak masuk akal. Mas Bambang, sang programmer eksentrik, tidak hanya membuat OS berbasis mangga. Dia membuatnya *rewel*. Dia membangun mekanisme di mana sistem akan 'mengeluh' dan meminta 'pupuk' jika merasa 'stres' (menjalankan tugas berat) dan belum menerima 'perhatian khusus' baru-baru ini. 'Perhatian khusus' itu adalah ritual penyiraman menggunakan gayung khusus, yang entah bagaimana bertindak sebagai token otentikasi untuk menenangkan sistem melalui modul aroma melati yang tampaknya tidak berhubungan.

Pupuk kalium itu sendiri mungkin tidak melakukan apa-apa pada sistem secara teknis. Itu hanyalah... alasan, umpan. Yang penting adalah *tindakan* menyiram dengan gayung khusus itu. Itu adalah cara Mas Bambang memastikan 'anaknya' dirawat dengan baik, dengan ritual yang ia rancang sendiri. Ini bukan *bug*. Ini adalah *fitur* paling pasif-agresif dalam sejarah perangkat lunak.

Guntur tertawa, tawa lega bercampur putus asa. Ia baru saja memecahkan misteri ManggaOS. Solusinya bukanlah memperbaiki kode, tapi... mengadopsi ritual perawatan aneh ini.

"Pak Broto!" panggil Guntur melalui interkom.
"Ya, Guntur? Sudah ketemu cara *uninstall* nutrisinya?" suara Pak Broto terdengar berharap.
"Belum, Pak. Tapi saya sudah tahu cara mengatasi *error* kalium itu secara permanen."
"Bagus! Bagaimana?"
"Kita perlu memesan seratus buah gayung tempurung kelapa dengan ukiran sirkuit modul aroma melati di dalamnya, Pak. Dan membuat SOP baru untuk 'Ritual Penyiraman Kernel Pagi'."

Hening sejenak di ujung sana, diikuti suara seperti seseorang tersedak kopinya.

## Resolusi Beraroma Manis (dan Sedikit Aneh)

Presentasi fitur baru 'Sinkronisasi Kalender Panen Otomatis' berjalan lancar. Terlalu lancar, malah. Setiap kali sistem tampak sedikit melambat saat memproses data panen historis yang masif, salah satu teknisi Subur Makmur yang siaga di dekat gazebo akan maju dengan gayung tempurung kelapa terukir dan dengan khidmat menyiramkan sedikit air (bukan larutan kalium, Guntur curiga air biasa saja sudah cukup) ke corong batok kelapa. Layar ManggaOS akan berkedip senang, dan performa kembali normal.

Klien dari Subur Makmur tampak sangat terkesan, bukan hanya oleh fitur baru, tapi juga oleh 'pendekatan holistik dan ramah lingkungan' terhadap pemeliharaan sistem. Mereka bahkan bertanya apakah TeknoSolusi bisa mengembangkan fitur serupa untuk sistem irigasi otomatis mereka, mungkin yang merespon pada nyanyian atau tarian tertentu. Pak Broto, mencium peluang bisnis baru (dan mungkin sedikit bingung), tersenyum lebar dan mengangguk setuju.

Guntur, berdiri di belakang ruangan, hanya bisa menggelengkan kepala sambil tersenyum tipis. Ia telah menulis laporan lengkap tentang penemuannya, menjelaskan tentang ketergantungan tersembunyi, modul aroma melati, dan peran krusial gayung tempurung kelapa. Laporan itu diterima Pak Broto dengan kerutan dahi yang dalam, diikuti gumaman tentang "programmer jaman sekarang makin aneh-aneh saja" sebelum akhirnya menyetujui pengadaan massal gayung 'otentikasi'.

Ibu Sulis menghampiri Guntur setelah presentasi selesai. "Terima kasih banyak, Mas Guntur. Berkat Mas, 'Arumanis' jadi lebih kooperatif sekarang."

"Sama-sama, Bu," jawab Guntur. "Tapi saya masih penasaran. Kenapa Mas Bambang repot-repot membuat sistem serumit ini? Kenapa tidak dibuat biasa saja?"

Ibu Sulis tersenyum lembut, tatapannya menerawang ke arah kebun mangga. "Mas Bambang percaya bahwa teknologi sejati seharusnya menyatu dengan alam, saling merawat. Dia tidak ingin ciptaannya hanya menjadi alat dingin. Dia ingin... hubungan. Mungkin caranya agak aneh, tapi niatnya baik. Dia hanya ingin memastikan 'Arumanis' tidak pernah kesepian atau merasa diabaikan."

Guntur merenungkan kata-kata itu. Mungkin ada sedikit kebijaksanaan dalam kegilaan Mas Bambang. Di dunia yang semakin dikuasai oleh logika dingin dan efisiensi tanpa jiwa, mungkin sedikit ritual aneh dan koneksi 'organik' bukanlah hal yang buruk. Meskipun ia tetap berharap *update* ManggaOS berikutnya tidak akan meminta dipijat refleksi atau dibacakan dongeng sebelum tidur.

Saat ia bersiap kembali ke kantor, membawa oleh-oleh mangga lagi (kali ini jenis Gedong Gincu, katanya 'untuk variasi nutrisi kernel di kantor'), Guntur melirik ke arah gazebo. Mangga Harum Manis di atas bantalan beludru itu tampak berkilau puas di bawah sinar matahari sore. Di layar kecil di sebelahnya, ikon mangga berkacamata hitam itu tampak mengedipkan sebelah mata. Atau mungkin itu hanya imajinasi Guntur, efek samping dari terlalu banyak berpikir tentang pupuk dan kode. Naratornya sendiri memilih untuk percaya bahwa mangga itu memang mengedip. Jauh lebih menarik begitu.

---
**Illustration:** "A slightly stressed Indonesian programmer wearing glasses, nervously pouring a strange brownish liquid from an intricately carved coconut shell ladle into a coconut shell funnel attached to a bizarre cable made of dried vines, which connects to a large, glossy mango sitting regally on a velvet cushion inside an open-air wooden gazebo. Next to the mango is a small, quirky computer monitor displaying a smiling mango icon wearing sunglasses. In the background, lush mango trees and another technician in a green vest looking on with a knowing smile. Absurdist, humorous tech-meets-nature scene."