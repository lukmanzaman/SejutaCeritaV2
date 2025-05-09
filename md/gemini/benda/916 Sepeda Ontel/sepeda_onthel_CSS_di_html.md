# Balada Bel Karatan dan Kode Keramat

Di sudut paling terlupakan dari gedung Balai Kelurahan Mangkubanyu Asri Lestari Sentosa (atau, bagi mereka yang menghargai efisiensi dan kejujuran, KEMALASAN), bersemayamlah entitas ganda yang sama-sama membingungkan: sebuah sepeda onthel model "Gazelle Seri Kapak Merah Jilid 3" tahun entah kapan, dan arsip digital situs web resmi kelurahan tersebut. Keduanya berbagi aura debu, kelalaian administratif, dan perasaan samar bahwa mereka mungkin lebih penting daripada yang terlihat, meskipun tak seorang pun yakin mengapa atau bagaimana.

Penjaga—atau mungkin lebih tepatnya, sandera tak disengaja—dari sepeda onthel itu adalah Pak Warso Kliwon. Seorang pensiunan pegawai tata usaha tingkat rendah yang entah bagaimana, melalui serangkaian promosi lateral yang membingungkan dan memo antar-departemen yang tak pernah dibaca, kini menyandang jabatan resmi "Juru Pelihara Aset Siklus Historis Representatif Kelurahan". Tugasnya sehari-hari melibatkan ritual mengelap debu dari rangka sepeda dengan kain lap yang sama tuanya, memeriksa tekanan angin ban yang selalu tampak kempes secara filosofis, dan sesekali bertanya-tanya apakah rantainya perlu dilumasi dengan minyak atau cukup didoakan saja. Pak Warso mendambakan ketenangan masa pensiun yang diisi suara burung perkutut dan kelezatan *gethuk lindri*, bukan tanggung jawab absurd terhadap kendaraan roda dua yang terakhir kali dinaiki manusia saat mata uang masih berupa koin perak seukuran piring kecil.

Di ujung spektrum teknologi kelurahan, atau setidaknya di ujung kabel LAN yang sering terinjak-injak, duduklah Citraningrum "Citra" Devitasari. Seorang pengembang web junior yang energinya tampak berbanding terbalik dengan tingkat kafein dalam darahnya—semakin banyak kopi, semakin panik tatapannya. Ia dihadapkan pada tugas monumental: meremajakan situs web KEMALASAN. Situs ini adalah sebuah artefak digital, dibangun di atas fondasi kode HTML yang tampak ditulis oleh seseorang yang belajar pemrograman dari buku instruksi mesin tenun kuno, dan dipercantik—jika kata itu bisa digunakan tanpa ironi—oleh lembaran CSS yang menyerupai tumpahan spageti kode berwarna-warni. Tantangannya bukan sekadar memperbaiki tata letak atau mengganti gambar Pak Lurah yang buram, melainkan menavigasi hutan belantara komentar kode misterius dan properti CSS yang tampaknya memiliki kehendak sendiri.

Kisah ini dimulai, seperti banyak bencana kecil dalam sejarah birokrasi, dengan sebuah perintah dari atas.

## Perintah Sang Pemimpin dan Properti yang Melayang

Lurah Hadrian Kumis Melintang VII, seorang pria yang kumisnya lebih menonjol daripada kebijakannya, suatu pagi terbangun dengan ilham. KEMALASAN harus tampil modern! Dan cara terbaik untuk mencapai itu, menurut logika beliau yang kadang berkelok seperti jalan desa setelah hujan, adalah dengan membuat tombol "Hubungi Kami" di situs web berkedip-kedip genit.

"Citra!" panggilnya melalui interkom yang bunyinya mirip kodok kejepit. "Saya ingin ada *blink-blink* di website kita! Yang canggih! Biar warga tahu kita responsif!"

Citra, yang sedang berjuang memahami mengapa `<div>` utama situs web memiliki `margin-left: -9999px; /* Jangan tanya */`, hanya bisa menghela napas panjang yang beraroma kopi instan dan keputusasaan. "Baik, Pak Lurah. Efek `<blink>` sebenarnya sudah usang dan tidak direkomendasikan..."

"Usang itu klasik, Citra! Seperti... seperti batik!" potong Pak Lurah, jelas bangga dengan analoginya. "Buatkan saja! Harus selesai sebelum makan siang!"

Maka, dimulailah perjuangan Citra. Ia membuka file `gaya_pokok_kusut.css` dan mulai mencari selector yang tepat. Di saat yang sama, di ruang arsip bawah tanah yang lembap, Pak Warso sedang melakukan ritual paginya. Ia memutuskan bahwa stang sepeda onthel itu tampak sedikit miring ke kiri. Dengan kunci Inggris warisan kakeknya, ia mengencangkan baut di leher stang.

Di depan komputernya, Citra tiba-tiba melihat seluruh *header* situs web miring 15 derajat ke kiri. Teksnya tumpah keluar dari wadahnya seperti sup panas di pangkuan.

"Apa-apaan ini?" gumamnya, menekan Ctrl+Z dengan panik. Header kembali normal. Ia mencoba lagi, kali ini mengetik properti CSS baru: `.tombol-kontak { animation: kedip-genit 1s infinite; }`.

Di ruang bawah tanah, baut stang yang baru saja dikencangkan Pak Warso tiba-tiba melonggar sendiri dengan bunyi 'plink' yang menyedihkan. Stang itu kembali miring. Pak Warso menggaruk kepalanya yang tidak gatal. "Perasaan tadi sudah kencang," gumamnya pada sepeda onthel yang diam membisu.

Kembali ke Citra, ia menyegarkan halaman web. Tombol "Hubungi Kami" memang berkedip, tetapi seluruh *footer* situs web kini melayang lima puluh piksel di atas tempat seharusnya, memperlihatkan latar belakang berwarna beige yang membosankan. Lebih parah lagi, gambar Pak Lurah di halaman "Sambutan Kepala Kelurahan" kini tampak mengenakan kacamata hitam digital yang jelas-jelas tidak ada di sana sebelumnya.

"Ini tidak mungkin," desah Citra, memijat pelipisnya. Ia menghapus baris animasi yang baru saja ditambahkan. Di ruang bawah tanah, Pak Warso merasakan getaran aneh. Ia melihat ke bawah dan mendapati pedal kanan sepeda itu tiba-tiba terlepas dan jatuh ke lantai dengan bunyi 'klontang' yang bergema.

Pak Warso menatap pedal itu, lalu ke sepeda, lalu ke langit-langit. "Baiklah," katanya pada udara lembap. "Mungkin sudah waktunya minum teh."

## Investigasi Lintas Dimensi (Digital dan Debu)

Kejadian aneh terus berlanjut selama beberapa hari. Setiap kali Citra mencoba memperbaiki satu elemen CSS, bagian lain dari sepeda onthel Pak Warso akan mengalami malfungsi yang tidak dapat dijelaskan. Mengubah warna latar belakang `<body>` dari `#F0E68C` (Khaki) menjadi `#ADD8E6` (LightBlue) menyebabkan sadel sepeda berubah warna menjadi biru muda pudar yang mengerikan. Mencoba menerapkan `border-radius: 50%;` pada gambar profil staf kelurahan membuat roda depan sepeda menjadi benar-benar gepeng, seolah-olah baru saja dilindas truk.

Sebaliknya, setiap kali Pak Warso melakukan perawatan rutin—atau bahkan sekadar menyentuh bagian tertentu sepeda—situs web KEMALASAN akan menampilkan anomali yang semakin absurd. Memompa ban belakang hingga tekanan ideal (menurut standar subjektif Pak Warso) membuat semua teks di situs web ditampilkan dalam huruf kapital yang berteriak. Mengelap lampu depan sepeda yang buram menyebabkan semua tautan di situs web mengarah ke resep semur jengkol tahun 1978.

Pak Lurah Kumis Melintang VII, tentu saja, tidak membantu. Ia terus mengeluarkan perintah-perintah kontradiktif. "Citra, buat logonya berputar! Tapi jangan sampai pusing! Warso, pastikan sepeda itu mengkilap! Tapi jangan terlalu licin, nanti terpeleset nilai historisnya!"

Akhirnya, setelah insiden di mana upaya Citra untuk menengahkan (`text-align: center;`) paragraf sambutan Pak Lurah mengakibatkan setang sepeda berputar 360 derajat dengan sendirinya, sementara upaya Pak Warso untuk meluruskan kembali setang itu menyebabkan seluruh teks situs web menjadi rata kanan secara paksa, keduanya memutuskan—dengan enggan—bahwa ada sesuatu yang sangat, sangat salah.

"Pak Warso," kata Citra, berdiri di ambang pintu ruang arsip yang remang-remang, membawa laptopnya seperti perisai. "Saya pikir... saya pikir pekerjaan saya mempengaruhi sepeda Bapak."

Pak Warso, yang sedang menatap nanar pada sebuah sekrup yang baru saja copot dari spatbor belakang tanpa alasan yang jelas, mendongak. "Dan saya pikir," balasnya pelan, "sepeda ini... merusak internet."

Mereka berdua terdiam, membiarkan absurditas situasi menggantung di udara bersama debu dan spora jamur.

"Kita harus mencari tahu," kata Citra akhirnya. "Pasti ada penjelasan logis."

"Logis?" Pak Warso terkekeh kering. "Nak Citra, Anda bekerja di KEMALASAN. Kata 'logis' biasanya hanya muncul di formulir keluhan warga, itu pun sering salah eja."

Namun, didorong oleh keputusasaan dan ancaman evaluasi kinerja dari Pak Lurah, mereka memulai investigasi gabungan. Citra mulai menggali lebih dalam ke dalam file `gaya_pokok_kusut.css`, mencari petunjuk di antara ribuan baris kode yang tampaknya sengaja dibuat membingungkan. Sementara itu, Pak Warso mulai memeriksa setiap inci sepeda onthel itu, mencari tanda-tanda aneh, nomor seri tersembunyi, atau mungkin portal ke dimensi lain yang menyamar sebagai karat.

Citra menemukan komentar-komentar aneh yang tersebar di seluruh CSS:
`/* Margin ini krusial untuk keseimbangan roda belakang. Jangan diubah! */`
`/* Padding ini? Entahlah. Warisan leluhur. Biarkan saja. */`
`/* Warna #BDB76B (DarkKhaki) ini terhubung ke... sesuatu yang penting. Mungkin. */`

Pak Warso, di sisi lain, menemukan sebuah plakat kecil yang tersembunyi di bawah sadel, terukir tulisan halus: "Properti Eyang Sabdo 'HTML' Palon. Sinkronisasi Ontologis Aktif. Harap Jaga Kebersihan Kode dan Rantai."

"Eyang Sabdo 'HTML' Palon?" Citra mengerutkan kening ketika Pak Warso menunjukkan plakat itu. "Siapa dia?"

"Pendiri kelurahan ini, konon," jawab Pak Warso. "Nama aslinya Harda Tirtamulya Laksana. Tapi beliau sangat menggilai dua hal: sepeda onthel Gazelle Seri Kapak Merah Jilid 3 miliknya, dan... yah, apa pun yang disingkat HTML di zamannya. Mungkin 'Harapan Terwujud Melalui Latihan'?"

Citra merasakan sensasi dingin merayap di punggungnya. Ia kembali ke laptopnya, mencari nama "Sabdo Palon" di dalam file CSS. Dan ia menemukannya. Tersembunyi di baris ke-7777, sebuah komentar yang selama ini ia abaikan karena dianggap lelucon programmer iseng:

`/* ATURAN UTAMA KESEIMBANGAN KEMALASAN: Properti 'bell-sound: none !important;' pada kelas .bel-keramat TERHUBUNG SECARA INTRINSIK ke Bel Klangenan di Aset Siklus Historis. JANGAN PERNAH MENGUBAH ATAU MEMICU ELEMEN INI KECUALI saat Purnama Kliwon dan setelah membakar kemenyan jenis 'Cap Onta Terbang'. Mengabaikan ini dapat menyebabkan disrupsi realitas digital-fisik skala kelurahan. Salam Hormat, E.S.H.P. */`

Citra menatap komentar itu. Lalu ia menatap Pak Warso. "Pak," katanya pelan. "Sepeda ini... punya bel?"

Pak Warso mengangguk pelan, menunjuk ke sebuah gumpalan logam berkarat di setang sepeda yang selama ini ia anggap sebagai hiasan tak berguna atau mungkin tempat bersarang laba-laba purba. "Bel Klangenan, katanya. Tidak pernah bunyi seumur hidup saya di sini."

Itu dia. Bel karatan yang tampak tidak signifikan. Detail kecil yang terabaikan.

## Malam Purnama Kliwon (yang Bukan Purnama Kliwon) dan Kemenyan Digital

"Jadi," kata Citra, mencoba merangkum situasi yang absurd itu. "Pendiri kelurahan ini, seorang penggemar sepeda *dan* proto-programmer gila, entah bagaimana berhasil mengaitkan secara... mistis? Teknis? Birokratis?... kondisi sepeda onthel ini dengan kode CSS situs web kita. Dan kunci dari semuanya adalah bel karatan ini dan properti CSS `bell-sound: none`?"

Pak Warso mengangguk. "Tampaknya begitu. Dan kita tidak boleh menyentuhnya kecuali saat Purnama Kliwon dengan kemenyan."

"Masalahnya," kata Citra, memeriksa kalender di ponselnya. "Purnama Kliwon berikutnya masih tiga bulan lagi. Dan Pak Lurah ingin tombol 'Hubungi Kami' itu berkedip *sekarang*."

Tepat pada saat itu, interkom berbunyi lagi dengan suara kodoknya yang parau. "Citra! Warso! Ke ruangan saya! Segera! Ada inspeksi mendadak dari Kabupaten besok pagi! Situs web harus sempurna! Sepeda itu harus kinclong! Dan saya mau ada animasi kembang api digital saat kursor menyentuh logo KEMALASAN!"

Kepanikan melanda. Citra tahu menambahkan animasi kembang api akan membutuhkan perubahan CSS yang signifikan. Pak Warso tahu mengkilapkan sepeda itu, terutama bagian bel yang berkarat, berisiko memicu bencana digital-fisik.

"Kita tidak punya pilihan," kata Citra dengan tekad putus asa. "Kita harus mencoba mengakalinya."

"Mengakali Eyang Sabdo Palon?" tanya Pak Warso skeptis. "Orang yang berhasil membuat kode komputer mempengaruhi karat sepeda?"

"Kita tidak akan mengubah properti `bell-sound`," jelas Citra. "Tapi aku harus menambahkan *style* lain. Dan Bapak... bisakah Bapak membersihkan sepeda ini *tanpa* menyentuh bel itu sama sekali?"

Pak Warso menghela napas. "Saya akan coba. Tapi kalau tiba-tiba muncul tulisan 'Error 404: Realitas Tidak Ditemukan' di dahi Pak Lurah, jangan salahkan saya."

Malam itu, Balai Kelurahan KEMALASAN menjadi pusat aktivitas yang aneh. Citra duduk di depan komputernya, mengetik kode CSS dengan hati-hati seolah sedang menjinakkan bom, sesekali melirik ke arah ruang arsip melalui webcam darurat yang mereka pasang. Di ruang arsip, Pak Warso, dengan mengenakan sarung tangan karet tebal dan ekspresi konsentrasi penuh, sedang mengelap setiap bagian sepeda onthel, menghindari area bel dengan radius satu jengkal, seolah-olah benda itu memancarkan radiasi berbahaya.

Citra mulai mengerjakan animasi kembang api. Ia membuat kelas CSS baru: `.logo-meledak { ... }`. Di ruang arsip, lampu neon di langit-langit mulai berkedip-kedip tak menentu.

Ia menambahkan properti `transition: all 0.5s ease-in-out;`. Di monitor webcam, Citra melihat ban depan sepeda sedikit bergetar.

Ia mengetik `:hover { transform: scale(1.2) rotate(15deg); box-shadow: 0 0 20px #FFD700; }`. Pak Warso tiba-tiba melompat mundur. Rantai sepeda itu bergerak sendiri, mengeluarkan bunyi 'kretek-kretek' pelan.

"Hati-hati, Pak!" seru Citra melalui mikrofon laptopnya.

"Saya tidak melakukan apa-apa!" balas Pak Warso, suaranya tegang. "Rantainya... seperti mau jalan sendiri!"

Citra menelan ludah. Ia hampir selesai. Tinggal menyimpan file CSS itu. Tangannya gemetar saat menggerakkan kursor ke tombol 'Save'.

Tepat pada saat itu, Pak Warso, dalam upayanya membersihkan area *sekitar* bel tanpa menyentuhnya, secara tidak sengaja menyenggol stang dengan sikunya. Senggolan kecil itu cukup untuk membuat seluruh sepeda bergetar. Dan getaran itu, entah bagaimana, merambat ke bel karatan itu.

Tidak ada bunyi 'kring'. Tapi ada bunyi lain. Bunyi 'zzzzzt' rendah yang sepertinya berasal dari logam tua yang dipaksa melakukan sesuatu yang sudah lama dilupakannya.

Di layar komputer Citra, sebelum ia sempat menekan 'Save', seluruh kode di file `gaya_pokok_kusut.css` berubah menjadi karakter-karakter aneh yang tampak seperti campuran hieroglif Mesir, emoji, dan simbol-simbol Wingdings. Halaman situs web yang terbuka di browsernya berubah menjadi latar belakang hitam legam dengan satu pesan berkedip-kedip merah di tengahnya:

`SINKRONISASI GAGAL. KESEIMBANGAN TERGANGGU. HARAP TENANG DAN TUNGGU INSTRUKSI DARI ASET SIKLUS HISTORIS.`

Di ruang arsip, sepeda onthel itu mulai bersinar redup dengan cahaya kehijauan yang tidak sehat. Bel karatan itu bergetar hebat, dan roda-rodanya mulai berputar pelan, seolah-olah sepeda itu sedang mencoba mengayuh dirinya sendiri menembus dinding beton menuju kebebasan atau dimensi lain.

"Oh, tidak," bisik Pak Warso.

"Pak Lurah akan membunuh kita," desah Citra.

## Solusi Absurd dan Keseimbangan Baru

Kekacauan berlangsung selama beberapa menit yang terasa seperti keabadian. Situs web KEMALASAN menampilkan serangkaian pesan kesalahan yang semakin panik (`ERROR 503: SEPEDA MEMBUTUHKAN PERHATIAN`, `PERINGATAN: TEKANAN BAN KODE KRITIS`, `MEMUAT ULANG REALITAS... GAGAL. COBA LAGI? (Y/N/Mungkin)`), sementara sepeda onthel di ruang bawah tanah bergetar dan bersinar seperti artefak mistis yang sedang mengalami gangguan pencernaan.

Citra dan Pak Warso, setelah beberapa saat saling menyalahkan dalam bisikan panik, menyadari bahwa mereka harus melakukan sesuatu.

"Komentar itu!" seru Citra tiba-tiba. "Komentar Eyang Sabdo! Katanya kalau terjadi disrupsi..."

"...kita harus menunggu instruksi dari Aset Siklus Historis," sambung Pak Warso, menatap sepeda yang bersinar itu dengan ngeri. "Bagaimana caranya sepeda memberi instruksi?"

Saat itulah bel karatan itu berhenti bergetar. Cahaya sepeda meredup. Roda-rodanya berhenti berputar. Dan dari arah bel, terdengar satu bunyi 'TING' yang jelas, nyaring, dan sangat tidak terduga. Bunyi itu bergema di keheningan ruang arsip.

Di layar komputer Citra, pesan kesalahan menghilang. File CSS kembali normal, tetapi dengan satu baris kode baru yang muncul entah dari mana, tepat di bawah komentar Eyang Sabdo:

`/* Solusi Darurat Sinkronisasi v.1.3a: Ganti SELURUH isi file ini dengan komentar berikut: '/* Sepeda Bahagia, Website Ceria */'. Lakukan SEKARANG, tepat saat Bel Klangenan dibunyikan secara manual. Jangan tanya lagi. Lakukan saja. */`

Citra dan Pak Warso saling berpandangan. Ini gila. Ini benar-benar gila. Tapi ini satu-satunya petunjuk yang mereka miliki.

"Baik," kata Citra, mengambil napas dalam-dalam. "Pak Warso, bisa bunyikan bel itu lagi? Sekali saja, tapi yang mantap."

Pak Warso ragu-ragu mendekati sepeda itu. Ia mengangkat tangannya yang gemetar ke arah tuas kecil di bel karatan itu.

"Sekarang?" tanyanya.

"Tunggu aba-aba saya," kata Citra, jarinya melayang di atas tombol 'Save'. Ia menghapus seluruh isi file CSS dan mengetik komentar absurd yang diperintahkan: `/* Sepeda Bahagia, Website Ceria */`.

"Tiga... Dua... Satu... SEKARANG!"

Pak Warso menekan tuas bel. Bunyi 'TING!' yang sama jelasnya terdengar lagi. Bersamaan dengan itu, Citra menekan 'Save'.

Untuk sesaat, tidak terjadi apa-apa. Kemudian, lampu neon di ruang arsip kembali normal. Cahaya aneh di sepeda onthel padam. Di layar komputer Citra, situs web KEMALASAN memuat ulang dirinya sendiri. Tampilannya... aneh. Sangat minimalis. Bahkan bisa dibilang kosong. Hanya ada latar belakang putih bersih dan tulisan "Selamat Datang di KEMALASAN" di tengah, dengan font Times New Roman standar. Tidak ada tombol berkedip, tidak ada logo berputar, tidak ada kembang api. Tapi setidaknya, tidak ada pesan kesalahan atau gambar Pak Lurah berkacamata hitam.

"Berhasil?" bisik Pak Warso.

"Sepertinya begitu," jawab Citra, masih tidak percaya. "Tapi... seluruh *styling*nya hilang. Ini kembali ke dasar."

Esok paginya, Pak Lurah Kumis Melintang VII datang dengan wajah tegang, siap menghadapi inspeksi dari Kabupaten. Ia membuka situs web KEMALASAN. Matanya melebar sejenak melihat tampilan yang sangat polos itu.

"Ini..." katanya ragu. "Ini... minimalis! Sangat... Zen! Strategis! Kabupaten pasti akan terkesan dengan pendekatan 'less is more' kita yang berani!" Ia menepuk pundak Citra dan Pak Warso. "Kerja bagus! Citra, Anda mendapat bonus 'Inovasi Antar-Platform Warisan Budaya'! Warso, jatah *gethuk* Anda bulan ini saya tambah!"

Inspeksi berjalan lancar. Tim dari Kabupaten memuji tampilan situs web yang "bersih dan tidak membingungkan", sementara sepeda onthel yang kini bersih (kecuali area bel yang tetap dibiarkan berdebu secara strategis) dipuji sebagai "contoh pemeliharaan aset bersejarah yang patut dicontoh".

Sejak hari itu, KEMALASAN memiliki situs web paling sederhana di seluruh kabupaten, dan sebuah sepeda onthel yang dijaga dengan kombinasi antara pemujaan dan ketakutan. Citra belajar untuk tidak pernah lagi meremehkan kekuatan komentar kode warisan, sementara Pak Warso menemukan kedamaian baru dalam tugasnya, kini menyadari bahwa ia bukan sekadar mengelap debu, tetapi menjaga keseimbangan kosmik skala kecil antara dunia digital dan dunia fisik yang berkarat.

Terkadang, saat malam sepi dan hanya suara jangkrik yang terdengar, Citra akan menambahkan satu baris CSS kecil—seperti mengubah sedikit ukuran font—dan Pak Warso akan merasakan getaran samar dari arah bel karatan itu. Mereka tidak pernah lagi mencoba memisahkan keduanya. Absurditas telah menjadi bagian dari rutinitas, sebuah pengingat bahwa di KEMALASAN, logika adalah konsep yang fleksibel, dan kadang-kadang, solusi paling aneh adalah satu-satunya yang berhasil. Dan Eyang Sabdo 'HTML' Palon, di mana pun ia berada, mungkin sedang tersenyum di antara awan kode dan rantai sepeda.

---
**Illustration:** "An old, slightly rusty Dutch-style bicycle (sepeda onthel) glowing with a faint green light in a dusty, dimly lit basement archive room. The bicycle's bell is visibly vibrating. Nearby, a young woman with glasses stares in panicked horror at a laptop screen displaying bizarre, nonsensical code (`/* Sepeda Bahagia, Website Ceria */`) and error messages against a black background. An older man in a civil servant uniform stands beside the bicycle, looking utterly bewildered and holding a dusty rag. Style: humorous, slightly surreal, cartoonish realism."