# Opera Sabot Sabut di Musim Kemarau Berkepanjangan

Desa Sendang Keringet sedang menjalani musim kemarau ke-sekian ratus harinya. Kata 'keringet' dalam namanya yang biasanya hanya dianggap sebagai lelucon lokal yang kurang lucu, kini terasa seperti nubuat yang terlalu harfiah dan berkeringat. Sungai menganga seperti mulut kering kerontang yang sudah lupa caranya menelan air. Tanah retak-retak dengan pola yang rumit, seolah-olah bumi sedang mencoba mengingat kembali cara bermain *puzzle* namun kehilangan beberapa kepingan penting – kepingan yang, kebetulan, berbentuk air. Sumur-sumur desa menawarkan lebih banyak harapan palsu daripada air bersih, dan harapan palsu tidak bisa digunakan untuk menyeduh teh di pagi hari, sebuah fakta menyedihkan yang disadari betul oleh setiap penduduk.

Di tengah keputusasaan agrikultural ini, hiduplah Basuki Wiryoprawiro. Basuki bukanlah petani. Ia juga bukan ahli hidrologi. Basuki adalah seorang pensiunan programmer sistem yang masa jayanya bertepatan dengan era ketika komputer seukuran lemari es kecil dan mengeluarkan bunyi *beep* yang memuaskan setiap kali berhasil melakukan tugas sederhana seperti menampilkan huruf 'A' di layar hijau berpendar. Spesialisasinya adalah Disk Operating System, atau DOS, sebuah sistem operasi yang kini lebih sering ditemukan di museum atau di sudut-sudut terlupakan gudang teknologi daripada di perangkat komputasi modern. Basuki, bagaimanapun, menolak untuk *move on*. Baginya, antarmuka grafis modern adalah pemborosan piksel yang memusingkan. Keindahan sejati, menurutnya, terletak pada kursor berkedip di sebelah `C:\>`, menunggu perintah dengan kesetiaan seekor anjing Labrador digital.

Rumahnya, sebuah bangunan sederhana di pinggir desa, lebih mirip kuil pemujaan teknologi usang daripada tempat tinggal. Kabel-kabel menjalar seperti tanaman rambat aneh di dinding, menghubungkan monitor CRT berwarna krem pudar ke *casing* komputer berwarna sama yang menggeram pelan saat dihidupkan. Rak-rak dipenuhi tumpukan disket 5.25 inci dan 3.5 inci, masing-masing diberi label dengan tulisan tangan yang rapi namun semakin sulit dibaca seiring waktu. Salah satu disket, yang tergeletak agak terpisah di dekat monitor utama, memiliki label yang ditulis dengan spidol merah tebal: "Penyeimbang Tegangan Prototipe - JANGAN GUNAKAN!". Disket itu tampak lebih usang dari yang lain, seolah telah melalui banyak siklus *boot* yang traumatis. Di sudut lain, sebuah modem dial-up tua teronggok, kabel teleponnya secara misterius terhubung bukan ke soket telepon, melainkan meliuk keluar jendela dan terikat pada tiang antena TV reyot di halaman belakang yang menampung sarang burung gereja yang tampak sama bingungnya.

Basuki menghabiskan hari-harinya bukan dengan mengkhawatirkan kekeringan seperti warga desa lainnya, melainkan dengan proyek terbarunya: sebuah sistem manajemen basis data berbasis DOS untuk mengkatalogkan koleksi perangko digitalnya yang luas. Perangko digital, tentu saja, bukanlah hal yang nyata. Itu adalah gambar-gambar perangko beresolusi rendah yang ia kumpulkan dari forum-forum *online* era 90-an, disimpan dalam format .BMP yang boros ruang. Mengapa ia melakukan ini? Pertanyaan itu sama relevannya dengan bertanya mengapa galaksi berputar atau mengapa roti panggang selalu jatuh dengan sisi bermentega menghadap ke bawah. Itu einfach *terjadi*.

## Perintah Aneh di Tengah Malam

Suatu malam yang gerah dan lengket, ketika bahkan jangkrik pun terlalu lelah untuk menggesekkan kaki mereka, Basuki duduk di depan komputernya, layar hijau memantulkan cahaya redup di kacamatanya yang tebal. Ia sedang bergulat dengan *bug* aneh dalam program katalog perangkonya. Setiap kali ia mencoba menambahkan gambar perangko Ratu Victoria yang sedang menjulurkan lidah (sebuah item langka yang ia dapatkan dari pertukaran daring yang melibatkan resep acar bawang legendaris), sistemnya malah mengeluarkan serangkaian bunyi *beep* acak dan menampilkan pesan *error* yang samar: `Error 73: Parameter Hujan Tidak Valid. Coba CHKDSK /F /RAIN?`.

"Omong kosong," gumam Basuki, menggaruk kepalanya yang mulai menipis. "Sejak kapan `CHKDSK` punya parameter `/RAIN`? Pasti *typo* dari pengembang aslinya. Mungkin maksudnya `/F /AGAIN`?" Ia mengangkat bahu, mengabaikan pesan aneh itu sebagai salah satu keunikan sistem operasi kesayangannya. Dengan jari-jari yang lincah menari di atas keyboard *mechanical* yang berisik, ia mencoba perintah lain, sesuatu yang melibatkan `DEBUG` dan alamat memori heksadesimal yang tampak seperti mantra dari buku sihir teknologi.

```dos
C:\PERANGKO> DEBUG
-f 0100 L100 5A
-a 100
MOV AX, 0B800
MOV ES, AX
MOV CX, 0FA0
MOV DI, 0
MOV AL, B0
MOV AH, 1E
REP STOSW
RET
-g
```

Layar berkedip. Komputer mengeluarkan bunyi *bloop* yang aneh. Dan kemudian, sesuatu yang lebih aneh terjadi. Di luar jendela, terdengar suara *pitter-patter* lembut. Basuki mengerutkan kening. Ia membuka tirai jendela yang berdebu. Benar saja, gerimis tipis mulai turun, membasahi tanah kering di halaman rumahnya. Itu adalah hujan pertama dalam lebih dari enam bulan.

Basuki menatap layar, lalu ke luar jendela, lalu kembali ke layar. Sebuah gagasan yang sangat tidak masuk akal, sangat tidak ilmiah, namun sangat menarik mulai terbentuk di benaknya. Mungkinkah... mungkinkah ada hubungan antara perintah DOS yang baru saja ia ketikkan dan hujan yang tiba-tiba turun? Itu konyol. Itu absurd. Itu... patut dicoba lagi.

## Eksperimen Hidro-Digital

Keesokan harinya, berita tentang gerimis semalam menyebar secepat gosip di pasar desa. Orang-orang bergumam penuh harap, meskipun hujan itu terlalu singkat untuk benar-benar membuat perbedaan. Hanya Basuki yang tahu (atau setidaknya, mencurigai) penyebab sebenarnya. Dengan semangat seorang ilmuwan gila yang baru saja menemukan cara mengubah timah menjadi keju, ia kembali ke komputernya.

Ia mencoba menjalankan kembali urutan perintah `DEBUG` yang sama persis. Hasilnya? Tidak ada. Langit tetap biru tanpa awan, matahari bersinar dengan keangkuhan tropisnya. "Hmm," gumam Basuki. "Mungkin ada faktor lain. Waktu? Fase bulan? Atau mungkin... jenis perangko yang sedang kucoba katalogkan?"

Selama beberapa minggu berikutnya, Basuki melakukan serangkaian eksperimen yang semakin aneh. Ia mencoba berbagai kombinasi perintah DOS, dari yang standar seperti `DIR /W` dan `FORMAT A:` (yang untungnya ia batalkan tepat waktu) hingga perintah-perintah obskur yang ia temukan di sudut-sudut manual teknis yang sudah lapuk. Ia bahkan mencoba mengetikkan puisi tentang awan ke dalam editor teks `EDIT.COM`, berharap ada resonansi simpatik.

Hasilnya sporadis dan membingungkan. Suatu kali, setelah menjalankan program *screensaver* pipa 3D bawaan Windows 3.1 (yang ia jalankan melalui emulator DOS, tentu saja), langit mengeluarkan hujan es seukuran kelereng selama lima menit. Di lain waktu, perintah `TREE` yang dijalankan pada direktori yang sangat dalam tampaknya memicu munculnya awan kumulonimbus berbentuk aneh, menyerupai diagram *flowchart* raksasa. Perintah `CHKDSK /F` standar, yang biasanya memperbaiki kesalahan disk, malah menyebabkan angin kencang berbau ozon dan debu sirkuit selama satu jam penuh.

Basuki mulai mencatat temuannya dalam sebuah buku catatan tebal, menggunakan diagram alir yang rumit dan notasi pseudo-kode. "Jika `MODE CON CP PREPARE=((850) C:\DOS\EGA.CPI)` dijalankan saat Venus transit, kemungkinan gerimis 37%. Korelasi dengan `FDISK /MBR` belum terbukti tapi menjanjikan," tulisnya di salah satu halaman.

Ketertarikan Basuki pada hubungan antara DOS dan cuaca semakin dalam, hampir menjadi obsesi. Ia lupa tentang perangko digitalnya. Ia bahkan kadang lupa makan. Satu-satunya fokusnya adalah memecahkan kode cuaca yang tersembunyi di dalam baris-baris perintah kuno itu. Ia yakin bahwa pesan *error* awal, `CHKDSK /F /RAIN`, adalah kuncinya, meskipun ia belum tahu bagaimana cara menggunakannya dengan benar. Perintah itu tampak begitu jelas, tersembunyi di depan mata di antara log *error*-nya, namun tetap sulit dipahami.

## Sang Pawang Hujan Analog dan Birokrat Skeptis

Kegiatan aneh Basuki tidak luput dari perhatian. Asap berbau ozon yang sesekali mengepul dari cerobong asapnya (hasil dari *overclocking* prosesor 486DX2 miliknya secara tidak sengaja) dan suara *beep* konstan yang terdengar hingga ke rumah tetangga mulai menimbulkan desas-desus. Desas-desus ini akhirnya sampai ke telinga dua tokoh penting lainnya di Sendang Keringet.

Yang pertama adalah Mbah Juminten, pawang hujan tradisional desa. Mbah Juminten bukanlah pawang hujan biasa. Ia adalah seorang wanita tua dengan rambut seputih kapas yang dikepang rapi dan mata yang bersinar dengan kecerdasan licik. Metode pemanggilan hujannya merupakan perpaduan unik antara ritual Jawa kuno dan pemahaman intuitif tentang teknologi bekas. Ia dikenal suka menari di bawah antena parabola tua sambil menggoyangkan *remote control* universal dan membakar dupa yang dicampur serbuk toner printer. Ia juga mengklaim bisa "merasakan" medan elektromagnetik dari router Wi-Fi tetangga dan menggunakannya untuk memprediksi pola angin. Dan ya, modem dial-up tua milik Basuki yang terhubung ke antena TV reyot itu? Itu adalah bagian dari "jaringan penangkap roh awan" Mbah Juminten, sebuah fakta yang tidak diketahui Basuki.

Ketika Mbah Juminten mendengar tentang programmer eksentrik yang tampaknya bisa memanipulasi cuaca dengan mesin berisik, ia merasa terusik. Itu adalah wilayah kekuasaannya. Awalnya ia skeptis, menganggapnya sebagai kebetulan belaka. Namun, ketika hujan es berbentuk disket 5.25 inci (untungnya terbuat dari es biasa, bukan plastik) jatuh secara eksklusif di atas pekarangan rumah Basuki setelah suara *beep* yang sangat keras, Mbah Juminten mulai merasa sedikit... terancam secara profesional.

Tokoh kedua adalah Bapak Waluyo, Kepala Urusan Kesejahteraan dan Formulir Desa Sendang Keringet. Pak Waluyo adalah perwujudan birokrasi dalam bentuk manusia. Meja kerjanya tenggelam di bawah tumpukan formulir, map, dan stempel. Ia percaya bahwa setiap masalah, sekecil apa pun, dapat diselesaikan dengan mengisi formulir yang benar dalam rangkap tiga. Kekeringan ini membuatnya pusing, bukan hanya karena penderitaan warganya, tetapi karena ia kehabisan formulir laporan kekeringan standar (Formulir BMKG-KRNG-04B rev. 7) dan permintaan cetak ulangnya terjebak di departemen pengadaan kabupaten.

Ketika laporan tentang eksperimen Basuki dan insiden hujan es disket sampai ke mejanya (tentu saja melalui memo internal tidak resmi, karena belum ada formulir untuk melaporkan hujan berbentuk artefak teknologi), Pak Waluyo merasakan secercah harapan birokratis. Mungkin... mungkin ini bisa menjadi "Inisiatif Pemanggilan Hujan Berbasis Teknologi Alternatif" yang bisa ia laporkan ke atasan. Ini akan memerlukan formulir baru, tentu saja. Banyak formulir baru.

Pak Waluyo memutuskan untuk melakukan kunjungan resmi ke kediaman Basuki Wiryoprawiro. Ia membawa map tebal berisi draf awal "Formulir Aplikasi Eksperimen Klimatologi Tingkat Desa" (FAEKTD-01A).

## Pertemuan Tiga Arah yang Canggung

Suatu sore, Mbah Juminten muncul di depan pintu rumah Basuki, membawa sekeranjang singkong rebus dan tatapan penuh selidik. Hampir bersamaan, Pak Waluyo tiba dengan mobil dinasnya yang berdebu (sebuah Kijang tua yang suaranya mirip modem dial-up yang sedang sekarat), memeluk mapnya erat-erat.

Basuki, yang sedang mencoba mencari tahu mengapa perintah `COPY CON RAIN.TXT` hanya menghasilkan bunyi *buzz* rendah dari *speaker* PC-nya, membuka pintu dengan ekspresi bingung.

"Ah, Nak Basuki," sapa Mbah Juminten dengan nada manis yang dibuat-buat. "Saya dengar sampeyan punya *hobby* baru yang menarik. Mengutak-atik cuaca, katanya?"

"Selamat sore, Bapak Basuki," sela Pak Waluyo, menyodorkan mapnya. "Saya dari Kantor Desa. Ada beberapa prosedur administratif yang perlu kita diskusikan terkait... fenomena meteorologi lokal yang tidak biasa."

Basuki mengerjap. "Fenomena... Maksud Anda gerimis tempo hari? Atau hujan es berbentuk... yah, Anda tahu?"

"Tepat sekali!" seru Pak Waluyo. "Kami sangat tertarik dengan metodologi Anda. Tentu saja, semua harus sesuai prosedur. Silakan isi Formulir FAEKTD-01A ini. Mohon dilengkapi data teknis perangkat keras, perangkat lunak yang digunakan, estimasi curah hujan per perintah baris, dan potensi dampak lingkungan dalam skala Likert 1 sampai 5."

Mbah Juminten mendengus pelan. "Prosedur, formulir. Hujan itu soal rasa, Nak Waluyo. Soal koneksi dengan alam. Bukan soal `C:\>`."

"Dengan segala hormat, Mbah," balas Pak Waluyo, "Standarisasi dan dokumentasi adalah kunci keberlanjutan. Bagaimana kita bisa mereplikasi keberhasilan jika tidak ada laporan tertulis dalam rangkap tiga?"

Basuki merasa terjebak di antara dua dunia yang sama-sama aneh. Di satu sisi, seorang pawang hujan yang berbicara tentang "rasa" awan dan menggunakan modem sebagai jimat. Di sisi lain, seorang birokrat yang ingin mengukur curah hujan per baris kode.

"Sebenarnya," kata Basuki ragu-ragu, "Saya belum sepenuhnya yakin bagaimana ini bekerja. Ada semacam... hubungan. Antara perintah DOS tertentu dan... yah, atmosfer. Saya menemukan pesan *error* ini..." Ia menunjuk ke layar, menampilkan `Error 73: Parameter Hujan Tidak Valid. Coba CHKDSK /F /RAIN?` lagi.

Mbah Juminten menyipitkan matanya ke layar hijau. "CHKDSK... F... RAIN... Hmm," gumamnya. "Kedengarannya seperti mantra kuno. 'F' itu mungkin singkatan dari 'Fertilitas', dan 'RAIN' jelas artinya. Tapi 'CHKDSK'... Cek Dukun Sakti Keringet?"

Pak Waluyo mencatat dengan panik di buku catatannya. "Alternatif interpretasi kode. Menarik. Potensi untuk kolom baru di formulir."

Diskusi berlanjut selama satu jam berikutnya, menjadi semakin absurd. Mbah Juminten menjelaskan teorinya tentang bagaimana sinyal dari modem Basuki (yang terhubung ke antenanya) mungkin "mengganggu" roh angin lokal. Pak Waluyo mencoba memetakan teori Mbah Juminten ke dalam diagram alir standar ISO 9001. Basuki mencoba menjelaskan konsep *interrupt request* (IRQ) dan bagaimana mungkin ada konflik IRQ antara kartu suara komputernya dan... yah, ionosfer.

Pada akhirnya, tidak ada kesimpulan konkret yang tercapai, kecuali kesepakatan tak tertulis bahwa Basuki akan melanjutkan eksperimennya (dengan syarat ia mencoba mengisi formulir Pak Waluyo sebaik mungkin) dan Mbah Juminten akan "memantau" dari kejauhan, sesekali memberikan "input spiritual" (yang biasanya melibatkan saran untuk meletakkan kristal di atas *hard drive* atau meniup asap kemenyan ke lubang ventilasi komputer).

## Bencana Dot Matrix dan Disket Penyelamat

Eksperimen Basuki, kini dengan "pengawasan" Mbah Juminten dan beban administratif dari Pak Waluyo, menjadi semakin berani dan semakin tidak terduga. Suatu hari, dalam upaya menggabungkan "kekuatan" DOS dan ritual Mbah Juminten, Basuki mencoba menjalankan skrip *batch* kompleks yang dirancang untuk mengeluarkan bunyi *beep* dalam pola ritmis tertentu (meniru nyanyian pemanggil hujan Mbah Juminten), sementara Mbah Juminten menari di halaman belakang sambil mengayunkan modem dial-up yang terhubung ke antena TV.

Awalnya, sepertinya berhasil. Awan gelap mulai berkumpul dengan kecepatan yang mengkhawatirkan. Angin bertiup kencang, membawa bau tinta printer dot matrix yang menyengat. Namun, ada yang salah. Langit tidak hanya gelap, tapi mulai menampilkan pola-pola aneh yang berkedip-kedip, mirip karakter ASCII yang rusak.

"Apa itu?" tanya Pak Waluyo cemas, yang datang untuk "inspeksi lapangan" (dan membawa formulir baru: "Formulir Laporan Kemajuan Eksperimen Klimatologi Non-Standar").

"Saya tidak tahu!" balas Basuki, mengetik perintah dengan panik. "Sistemnya tidak merespons! Sepertinya ada... semacam *buffer overflow* di atmosfer!"

Di luar, Mbah Juminten menari semakin kencang, modem berputar di atas kepalanya seperti *nunchaku* teknologi. Hujan mulai turun, tetapi bukan air. Yang jatuh adalah titik-titik hitam kecil yang tak terhitung jumlahnya, seperti hasil cetakan printer dot matrix raksasa yang tintanya bocor di langit. Titik-titik itu mengenai tanah dengan bunyi *thwack* yang aneh dan meninggalkan noda hitam kecil.

"Ini bencana!" seru Pak Waluyo. "Bagaimana saya akan melaporkan hujan titik hitam di Formulir Curah Hujan Standar? Tidak ada kolom untuk itu!"

Komputer Basuki mengeluarkan bunyi *siren* bernada tinggi yang memekakkan telinga, lalu layar menjadi hitam. `FATAL SYSTEM ERROR: ATMOSPHERE.SYS NOT FOUND. INSERT BOOT DISK AND PRESS ANY KEY WHEN READY.`

"Mati total!" pekik Basuki. "Kita kehilangan kendali!"

Langit semakin kacau. Pola ASCII berubah menjadi pesan-pesan *error* raksasa: `GENERAL PROTECTION FAULT IN MODULE SKY.DLL`, `DIVISION BY ZERO IN CLOUD FORMATION ALGORITHM`.

Mbah Juminten berhenti menari, terengah-engah. "Energinya terlalu kuat! Tidak seimbang!"

Dalam kepanikannya, mata Basuki tertuju pada disket usang berlabel merah: "Penyeimbang Tegangan Prototipe - JANGAN GUNAKAN!". Sebuah ingatan samar muncul. Dulu sekali, ia mengerjakan proyek sampingan untuk menstabilkan fluktuasi daya aneh di lab lamanya menggunakan algoritma *random noise* yang tidak konvensional. Proyek itu gagal total, sering menyebabkan sistem *crash*, tapi... mungkin ketidakstabilannya adalah kunci?

"Disket itu!" seru Basuki. "Mungkin ini satu-satunya harapan!"

Dengan tangan gemetar, ia memasukkan disket itu ke dalam *drive* A:. Ia menekan tombol `RESET` di komputernya. Mesin berderit, mengerang, lalu *drive* disket mulai berputar dengan suara berisik yang familier. Di layar, muncul prompt DOS klasik, tetapi dengan kursor yang berkedip tidak menentu dan beberapa karakter acak muncul dan menghilang. Sistemnya hidup, tetapi jelas tidak stabil.

"Sekarang apa?" tanya Pak Waluyo.

Basuki teringat pesan *error* awal, kunci yang tersembunyi di depan mata. "Perintah itu... `CHKDSK /F /RAIN`! Mungkin sekarang waktunya!"

Ia mengetikkan perintah itu. `C:\> CHKDSK /F /RAIN`

Layar berkedip. Komputer mengeluarkan serangkaian bunyi *beep* dan *boop* yang harmonis, hampir seperti musik. Di luar, Mbah Juminten, seolah mendapat inspirasi, mulai menyenandungkan nada yang sama sambil perlahan mengarahkan antena TV (yang masih terhubung ke modem) ke titik pusat awan aneh di langit.

## Resolusi Lembab Beraroma Ozon

Perlahan tapi pasti, kekacauan di langit mulai mereda. Pola ASCII dan pesan *error* memudar. Titik-titik hitam berhenti turun. Awan gelap mulai terlihat seperti awan biasa lagi, meskipun warnanya masih agak keunguan.

Dan kemudian, hujan turun. Hujan sungguhan. Deras, stabil, dan membasahi tanah Sendang Keringet yang haus. Baunya sedikit aneh, campuran antara tanah basah, ozon, dan samar-samar seperti cairan pembersih *head* disket, tapi itu adalah air. Air yang sesungguhnya.

Warga desa bersorak. Basuki, Mbah Juminten, dan Pak Waluyo berdiri di depan pintu, basah kuyup tapi lega.

"Berhasil," bisik Basuki, tidak percaya.

"Keseimbangan telah pulih," kata Mbah Juminten dengan anggun, meletakkan modemnya.

"Luar biasa!" seru Pak Waluyo. "Saya perlu segera membuat Formulir Laporan Keberhasilan Eksperimen Klimatologi Non-Standar dan Formulir Permintaan Modifikasi Prosedur Pemanggilan Hujan Standar!" Ia bergegas kembali ke mobilnya, mungkin untuk mencari kertas dan pulpen kering.

Hujan terus turun selama tiga hari tiga malam, mengisi sungai, sumur, dan setiap wadah penampung air di desa. Kekeringan berakhir. Sendang Keringet kembali menjadi Sendang Lembab, atau setidaknya Sendang Cukup Air.

Tentu saja, ada beberapa efek samping kecil. Semua tanaman yang tumbuh setelah hujan itu memiliki daun dengan pinggiran bergerigi aneh, seperti piksel resolusi rendah. Beberapa penduduk melaporkan bahwa radio mereka sekarang hanya menangkap stasiun yang menyiarkan suara modem dial-up. Dan Basuki Wiryoprawiro menemukan bahwa komputernya sekarang hanya mau *booting* dengan disket "Penyeimbang Tegangan" itu, dan setiap kali ia mengetik `DIR`, ada kemungkinan 5% terjadi gerimis lokal di dalam ruangan.

Basuki dan Mbah Juminten membentuk semacam kemitraan yang canggung, kadang berdebat tentang apakah *bandwidth* modem atau kualitas dupa yang lebih penting untuk hujan berikutnya. Pak Waluyo sibuk merancang sistem birokrasi baru untuk "Manajemen Curah Hujan Hibrida Tekno-Mistis", lengkap dengan formulir lima rangkap dan keharusan melampirkan sampel tanah basah.

Kehidupan di Sendang Keringet kembali normal, atau setidaknya, versi normal yang baru dan sedikit lebih aneh. Dan di suatu tempat di hard drive tua Basuki, di sektor yang dalam dan jarang diakses, file `CHKDSK.EXE` mungkin diam-diam tersenyum, jika program bisa tersenyum, puas dengan lelucon kosmik kecilnya.

---
**Illustration:** "An eccentric old Indonesian programmer with thick glasses (Basuki) frantically typing on a noisy mechanical keyboard connected to a glowing green CRT monitor displaying cryptic DOS commands `CHKDSK /F /RAIN`. Outside his window, instead of rain, tiny black dots resembling dot matrix printer output are falling from chaotic ASCII-patterned clouds. Next to him, an old Indonesian woman with white braided hair (Mbah Juminten) is dramatically dancing while swinging an old dial-up modem connected by a long cable to a rusty TV antenna outside. A flustered bureaucrat in safari suit (Pak Waluyo) is trying to take notes on a giant stack of forms amidst the chaos. The scene is filled with tangled wires, old computer parts, and has a humorous, absurd, slightly retro-tech-meets-mysticism vibe. Style: Douglas Adams book cover illustration, detailed, whimsical, slightly satirical."