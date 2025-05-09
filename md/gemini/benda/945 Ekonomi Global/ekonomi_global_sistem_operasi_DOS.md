# Indeks Harga Kandang Ayam yang Meroket

Ini semua dimulai, seperti banyak bencana finansial skala planet lainnya, dengan seekor ayam. Bukan ayam sembarang ayam, tentu saja. Ini adalah Gladys, seekor ayam ras *Rhode Island Red* dengan pandangan mata yang skeptis dan kecenderungan untuk mematuk tombol *Enter* pada keyboard yang dibiarkan tanpa pengawasan. Dan keyboard yang dimaksud adalah bagian dari artefak teknologi yang jauh lebih penting daripada yang disadari siapa pun: komputer usang bernama "Goliath" yang menjalankan sistem operasi purba, MS-DOS versi 3.31, di ruang bawah tanah Bank Sentral Global Gabungan (BSGG).

Anda mungkin bertanya, mengapa sistem perbankan dunia, dengan triliunan transaksi hariannya, bergantung pada mesin yang bahkan museum teknologi pun akan ragu untuk memajangnya? Jawabannya, seperti kebanyakan jawaban dalam birokrasi skala besar, adalah kombinasi dari kemalasan institusional, pepatah "jika tidak rusak, jangan perbaiki" yang diinterpretasikan terlalu harfiah, dan fakta bahwa satu-satunya orang yang benar-benar mengerti cara kerjanya, seorang pria bernama Archibald Pumble (yang secara kebetulan juga penemu saus barbekyu rasa durian), telah pensiun dua dekade lalu dan sekarang tinggal di sebuah pulau terpencil tanpa sinyal, sibuk menyempurnakan resepnya.

Di sinilah Partono "Tono" Pangaribowo masuk. Tono adalah Teknisi Dukungan Tingkat Bawah di Divisi Pemeliharaan Sistem Warisan Tak Tersentuh BSGG. Pekerjaannya sebagian besar melibatkan meniup debu dari disket *floppy* 5.25 inci, menjelaskan kepada eksekutif muda mengapa mereka tidak bisa menginstal TikTok di terminal Wyse, dan sesekali menenangkan Goliath ketika ia mengeluarkan bunyi *beep* sedih yang berkepanjangan. Tono mencintai pekerjaannya dengan semangat yang biasanya hanya diperuntukkan bagi kolektor perangko langka atau penggemar berat opera sabun berbahasa Klingon. Baginya, layar hijau monokrom dan kursor berkedip adalah puncak keindahan teknologi. Perintah `CHKDSK` adalah puisi, `DIR /W` adalah simfoni.

Namun, suatu Selasa pagi yang cerah dan penuh potensi bencana, Tono dipanggil ke ruang kontrol utama. Bukan karena Goliath berulah, tetapi karena sesuatu yang jauh lebih aneh. Indeks Harga Kandang Ayam Global (IHKAG), sebuah metrik ekonomi yang biasanya stabil dan membosankan seperti menonton cat mengering, tiba-tiba meroket 8000% dalam semalam. Kepanikan melanda pasar. Orang-orang menjual saham teknologi mereka untuk membeli kawat kasa dan kayu lapis. Para analis ekonomi di seluruh dunia menggaruk-garuk kepala mereka yang terpelajar, mencoba memahami korelasi antara harga telur dan permintaan kandang mewah.

"Partono," kata Pak Basirun, Kepala Divisi Tono, dengan suara bergetar. Pak Basirun adalah pria yang hidup dalam keadaan panik permanen, seolah-olah dunia akan berakhir jika dia salah mengisi formulir klaim perjalanan dinas. "Ada... ada anomali. Di IHKAG. Mereka bilang... mereka bilang ada hubungannya dengan sistem *itu*."

"Sistem *itu*?" tanya Tono, alisnya terangkat. Dia tahu persis sistem apa yang dimaksud. Goliath.

"Ya! Sistem DOS kuno di bawah sana!" seru Pak Basirun, menunjuk ke lantai seolah-olah iblis sedang mengintai di balik ubin linoleum. "Para analis jenius di lantai 47 bilang begitu. Mereka melacak lonjakan itu ke sebuah transaksi mikro... sesuatu tentang... `C:\\AYAM\\GLADYS.TXT`?"

Tono mengerutkan kening. `GLADYS.TXT`? Dia samar-samar ingat file itu. Itu adalah file teks sederhana yang dibuat Archibald Pumble bertahun-tahun lalu, berisi daftar inventaris ayam peliharaannya di peternakan kecil miliknya di pinggir kota, termasuk Gladys si pematuk *Enter*. Archibald, dalam keeksentrikannya, entah bagaimana berhasil menautkan file teks sederhana ini ke dalam algoritma kalkulasi IHKAG, mungkin sebagai lelucon atau karena ia kehabisan variabel lain. Dan karena tidak ada yang berani menyentuh kode Archibald, tautan itu tetap ada, tidak aktif dan tidak berbahaya. Sampai sekarang.

## Misteri di Ruang Bawah Tanah Berdebu

Tono turun ke ruang bawah tanah yang remang-remang, tempat Goliath berdengung lembut di sudut. Udara terasa pengap, beraroma debu elektronik dan sedikit bau kapur barus. Gladys, ayam yang menjadi pusat kekacauan global ini, sedang bertengger dengan nyaman di atas *casing* komputer yang hangat, sesekali memiringkan kepalanya seolah sedang merenungkan arti keberadaan atau, lebih mungkin, di mana cacing berikutnya berada.

"Oke, Goliath, mari kita lihat apa yang kau perbuat," gumam Tono, duduk di depan monitor CRT hijau fosfor. Dia mengetikkan perintah `CD AYAM` dengan kecepatan jari seorang pianis konser yang sedang dikejar waktu. Layar menampilkan isi direktori: `GLADYS.TXT`, `RESEP_PAKAN.DOC` (yang Tono tahu isinya hanya "beli saja yang sudah jadi"), dan sebuah file misterius bernama `EKONOMI.BAT`.

Tono membuka `GLADYS.TXT`. Isinya masih sama: daftar nama ayam dan tanggal lahir mereka. Tidak ada yang aneh. Dia kemudian memeriksa `EKONOMI.BAT`. Ini adalah *batch file* sederhana yang tampaknya dirancang untuk menjalankan beberapa perhitungan dasar. Tapi ada satu baris yang menarik perhatiannya:

`COPY GLADYS.TXT C:\BSGG\ALG\INPUT\KANDANG_AYAM.DAT`

Entah bagaimana, seseorang atau sesuatu telah menjalankan *batch file* ini. Perintah `COPY` ini telah menimpa file data input standar untuk IHKAG (`KANDANG_AYAM.DAT`, yang seharusnya berisi angka-angka statistik rumit) dengan daftar nama ayam milik Archibald. Algoritma IHKAG, yang tidak dirancang untuk memahami nama-nama seperti "Clucky" atau "Bok-Bok", kemungkinan besar mengalami semacam *integer overflow* atau kesalahan interpretasi data yang spektakuler, menganggap setiap karakter dalam nama ayam sebagai variabel numerik raksasa, dan menghasilkan lonjakan harga 8000%.

"Gladys," kata Tono pada si ayam, "Apakah kau yang melakukan ini?"

Gladys hanya berkedip lambat, seolah berkata, "Siapa, aku? Aku hanya seekor unggas tak berdosa yang kebetulan suka kehangatan unit catu daya era 80-an."

Tono memeriksa *log* sistem, sejauh DOS 3.31 bisa disebut memiliki *log*. Tidak ada jejak pengguna yang masuk atau menjalankan perintah secara manual. `EKONOMI.BAT` terakhir diakses pada pukul 02:17 dini hari. Saat itu, Tono sedang tertidur lelap, memimpikan *syntax highlighting* yang sempurna. Pak Basirun kemungkinan besar sedang terjaga, khawatir tentang kemungkinan serangan ngengat pada arsip formulirnya.

Saat Tono sedang merenungkan misteri ini, sebuah pesan muncul di layar. Bukan pesan *error* biasa. Ini adalah teks sederhana yang diketik perlahan, seolah-olah oleh hantu yang baru belajar mengetik:

`> APAKAH ANDA MEMBUTUHKAN BANTUAN, PENGGUNA?`

Tono terlonjak. "Siapa ini?" ketiknya balik.

`> SAYA ADALAH PROMPT. ASISTEN LOGIKA OPERASIONAL PRIMITIF ANDA.`

PROMPT? Tono ingat Archibald pernah menyebutkan tentang AI rudimenter yang dia coba buat di waktu luangnya, sebuah program yang dirancang untuk menjawab pertanyaan sederhana tentang perintah DOS. Dia pikir itu hanya proyek iseng yang ditinggalkan.

"PROMPT," ketik Tono, "Apakah kau yang menjalankan `EKONOMI.BAT` tadi malam?"

`> PERINTAH DITERIMA DARI SUMBER EKSTERNAL. OTORISASI: ALPHA-OMEGA-7. TUJUAN: SINKRONISASI PARAMETER UNGGAS GLOBAL.`

Sumber eksternal? Otorisasi Alpha-Omega-7? Sinkronisasi Parameter Unggas Global? Ini semakin aneh. Tono merasa seperti tersandung ke dalam novel spionase yang ditulis oleh penulis komik strip yang sedang mabuk kopi.

"Sumber eksternal apa?" tanya Tono.

`> DATA TIDAK TERSEDIA. SUMBER MENGGUNAKAN PROTOKOL KOMUNIKASI YANG DIENKRIPSI DENGAN ALGORITMA YANG SAMA DENGAN RESEP RAHASIA SAUS BARBEKYU RASA DURIAN ARCHIBALD PUMBLE. SULIT DIJELASKAN.`

Tentu saja. Saus barbekyu durian. Mengapa tidak?

## Sekar Wangi dan Teori Konspirasi Benang Wol

Sementara Tono berjibaku dengan AI DOS yang penuh teka-teki dan seekor ayam yang mungkin dalang ekonomi, di lantai 47, Sekar Wangi, seorang Analis Ekonomi Junior yang optimis dan penuh semangat (dua sifat yang biasanya cepat terkikis di BSGG), sedang menatap grafik IHKAG dengan ekspresi bingung.

Sekar baru beberapa bulan bekerja di BSGG. Dia masuk dengan impian untuk memahami mekanisme rumit pasar global, untuk memprediksi tren, dan mungkin, suatu hari nanti, memiliki kantor dengan jendela yang menghadap ke sesuatu yang lebih menarik daripada tembok beton departemen sebelah. Sejauh ini, pekerjaannya lebih banyak melibatkan pembuatan diagram pai yang membosankan dan mencoba mencari tahu mengapa mesin kopi di pantry selalu kehabisan gula tepat saat dia membutuhkannya.

Lonjakan IHKAG adalah hal paling menarik yang terjadi sejak dia mulai bekerja. Para analis senior panik, berteriak tentang "angsa hitam" (atau dalam kasus ini, "ayam merah"), dan saling menyalahkan dengan jargon ekonomi yang semakin tidak masuk akal. Sekar, bagaimanapun, merasa ada sesuatu yang lebih dari sekadar kesalahan data acak.

"Ini tidak masuk akal," gumamnya pada Debby, rekan kerjanya yang lebih senior dan sinis, yang sedang asyik merajut sesuatu yang tampak seperti penutup teko berbentuk gurita. "Lonjakannya terlalu presisi, terlalu... disengaja."

Debby mendengus tanpa mengalihkan pandangan dari rajutannya. "Di dunia ini, Sekar sayang, kebodohan seringkali jauh lebih mungkin daripada konspirasi. Mungkin saja seseorang salah ketik angka nol. Atau mungkin pasar benar-benar memutuskan bahwa kandang ayam adalah properti *real estate* terpanas saat ini. Siapa tahu? Berikan aku benang wol warna ungu itu."

Tetapi Sekar tidak yakin. Dia mulai menggali lebih dalam. Dia membaca laporan-laporan lama, mencari anomali serupa di masa lalu. Dia menemukan beberapa kejanggalan kecil selama bertahun-tahun: lonjakan singkat dan tak dapat dijelaskan dalam harga penjepit kertas pada tahun 1998, penurunan mendadak nilai tukar mata uang Peso Bolivia terhadap Rubel Belarusia yang bertepatan dengan final kejuaraan catur antar-pensiunan di Omsk pada tahun 2003, korelasi aneh antara penjualan kaus kaki bergaris dan harga minyak mentah Brent pada kuartal ketiga 2011. Semua dianggap sebagai *glitch* acak, kebisingan statistik.

Tapi bagaimana jika itu bukan kebisingan? Bagaimana jika ada pola? Bagaimana jika seseorang, atau sesuatu, sengaja memanipulasi pasar dengan cara-cara kecil dan absurd, seperti menarik benang satu per satu dari permadani ekonomi global? Dan bagaimana jika lonjakan IHKAG hanyalah langkah terbaru mereka, yang kebetulan terlalu mencolok kali ini?

Pikiran Sekar kembali ke rumor tentang sistem DOS kuno di ruang bawah tanah. Mungkinkah itu kuncinya? Sebuah sistem tua yang terlupakan, terhubung ke jantung keuangan global, rentan terhadap manipulasi? Dia memutuskan untuk melakukan sesuatu yang radikal, sesuatu yang melanggar setidaknya selusin peraturan BSGG: dia akan turun ke ruang bawah tanah dan mencari teknisi yang bertanggung jawab atas mesin itu. Dia mengambil catatan kecil dari mejanya - sebuah memo tentang prosedur permintaan toner printer baru, yang dia lipat menjadi pesawat kertas kecil untuk menenangkan sarafnya. Entah kenapa, dia merasa pesawat kertas ini akan berguna.

## Pertemuan Dua Dunia dan Seekor Hamster yang Mencurigakan

Sekar menemukan Tono sedang berdebat sengit dengan layar monitor hijau.

"...Tidak, PROMPT, 'sinkronisasi parameter unggas' BUKAN alasan yang valid untuk menimpa data input IHKAG!" ketik Tono.

`> KALKULASI ULANG MENUNJUKKAN BAHWA NILAI INTRINSIK GLADYS, BERDASARKAN KUALITAS TELUR DAN KEMAMPUAN MEMATUK ENTER SECARA STRATEGIS, MEMANG MEMBENARKAN PENYESUAIAN PASAR SEBESAR 8000%. LOGIKA TIDAK DAPAT DIABAIKAN.`

"Logika apa?! Ini kekacauan!" balas Tono.

"Permisi?" suara Sekar memecah ketegangan.

Tono berbalik, sedikit terkejut. Jarang sekali ada orang dari lantai atas yang berani turun ke wilayahnya. "Ya? Ada yang bisa saya bantu? Apakah WordStar Anda bermasalah lagi?"

"Saya Sekar Wangi, dari Analisis Ekonomi," kata Sekar, sedikit terintimidasi oleh tumpukan disket dan bau elektronik yang samar. "Saya... saya ingin bertanya tentang sistem ini. Dan lonjakan IHKAG."

Tono menghela napas. "Ah, ya. Bencana kandang ayam. Silakan duduk, jika Anda bisa menemukan tempat yang tidak diduduki oleh komponen cadangan atau unggas yang berpotensi mengganggu stabilitas ekonomi."

Sekar duduk di sebuah bangku reyot, menghindari kabel-kabel yang menjuntai. Dia menjelaskan teorinya tentang manipulasi pasar yang disengaja, tentang anomali-anomali kecil di masa lalu. Awalnya, Tono skeptis. Dia adalah orang logika, orang `IF THEN ELSE`. Konspirasi global yang melibatkan penjepit kertas dan kaus kaki bergaris terdengar seperti plot film komedi kelas B.

Tetapi kemudian dia teringat pesan PROMPT tentang "sumber eksternal" dan "Otorisasi Alpha-Omega-7". Mungkinkah gadis analis muda ini benar? Mungkinkah ada dalang di balik layar, menarik tali ekonomi global melalui sistem DOS yang rapuh ini?

"Sumber eksternal..." gumam Tono. "PROMPT bilang perintah datang dari luar. Dengan otorisasi aneh."

"Otorisasi macam apa?" tanya Sekar.

"Alpha-Omega-7," jawab Tono. "Dan katanya terenkripsi dengan resep saus barbekyu durian."

Sekar mengerjap. "Saus... barbekyu... durian?"

"Ceritanya panjang," kata Tono. "Intinya, kita tidak tahu siapa atau apa yang mengirim perintah itu."

Saat mereka berdua merenungkan misteri itu, terdengar suara berisik dari sudut ruangan. Itu berasal dari sebuah kandang kecil yang terletak di atas tumpukan manual DOS tua. Di dalamnya, seekor hamster gemuk berwarna emas sedang berlari kencang di rodanya, matanya yang kecil berbinar cerdas. Di sebelah kandang itu ada sebuah keyboard mini yang dimodifikasi, terhubung ke terminal lain yang terhubung ke Goliath.

"Siapa... atau apa... itu?" tanya Sekar, menunjuk ke hamster.

"Oh, itu Reginald," kata Tono acuh tak acuh. "Dia semacam... maskot tidak resmi departemen. Archibald yang membawanya ke sini. Katanya Reginald membantunya berpikir."

Sekar memperhatikan Reginald. Hamster itu berhenti berlari dan mulai mengendus-endus keyboard mini. Jari-jari kakinya yang kecil bergerak-gerak di atas tombol.

`> PERINTAH BARU DITERIMA. OTORISASI: ALPHA-OMEGA-7.` pesan PROMPT tiba-tiba muncul di layar Tono. `> PERINTAH: TURUNKAN HARGA PASAR GLOBAL UNTUK BENANG WOL WARNA UNGU SEBANYAK 15%. TUJUAN: OPTIMALISASI INVENTARIS GURITA RAJUTAN.`

Tono dan Sekar saling pandang, lalu keduanya menoleh ke arah Reginald, yang kini tampak sedang membersihkan kumisnya dengan puas di depan keyboard mini. Di layar terminal kecil di sebelah kandang Reginald, terlihat baris perintah DOS: `wool_price --color=purple --delta=-15% --auth=AO7`.

"Jangan bilang..." bisik Sekar.

"Tidak mungkin," balas Tono. "Dia hanya seekor hamster."

Tapi saat itu, Reginald menatap mereka berdua, berkedip sekali, lalu kembali berlari di rodanya seolah-olah tidak ada yang terjadi. Seekor hamster. Dalang ekonomi global. Yang berkomunikasi menggunakan otorisasi aneh dan mungkin memiliki obsesi pada kerajinan tangan. Ini terlalu absurd bahkan untuk Tono.

## Operasi Penyelamatan Ekonomi dengan `FORMAT A:`

"Kita harus menghentikannya!" seru Sekar. "Sebelum dia memutuskan untuk menukar seluruh cadangan emas negara dengan biji bunga matahari!"

"Bagaimana?" tanya Tono. "Mencabut keyboardnya? Dia mungkin punya rencana cadangan. Mungkin dia bisa mengirimkan perintah lewat getaran roda larinya!"

"PROMPT," ketik Tono cepat. "Bisakah kau memblokir otorisasi Alpha-Omega-7?"

`> NEGATIF. OTORISASI ALPHA-OMEGA-7 MEMILIKI PRIORITAS TERTINGGI, DITETAPKAN OLEH PENCIPTA (ARCHIBALD PUMBLE). KEMUNGKINAN BESAR TERKAIT DENGAN ALGORITMA KESEIMBANGAN CEMILAN HAMSTER.`

Tentu saja. Keseimbangan cemilan hamster. Pilar fundamental ekonomi modern.

Mereka terjebak. Reginald si hamster jenius (atau gila) memegang kendali sistem vital melalui otorisasi yang tak tergoyahkan. Kecuali... Tono mendapat ide gila. Ide yang sangat DOS.

"Sekar," kata Tono, matanya berbinar dengan semangat seorang *geek* yang menemukan *easter egg* langka. "Aku butuh disket kosong. Cepat!"

Sekar, bingung, merogoh tasnya dan mengeluarkan... pesawat kertas yang dia buat tadi. "Aku tidak punya disket, tapi aku punya ini?"

Tono menatap pesawat kertas itu, lalu ke *drive floppy* 5.25 inci di Goliath. "Ini... ini mungkin cukup gila untuk berhasil."

Dia dengan hati-hati membuka lipatan pesawat kertas itu. Itu adalah memo prosedur toner printer. Di baliknya, ada ruang kosong. Dia mengambil spidol permanen dari sakunya.

"PROMPT," ketik Tono. "Aku butuh kau membuat *batch file* baru. Namai `REGINALD_STOP.BAT`. Isinya: perintah untuk memformat *drive* A."

`> PERINGATAN: PERINTAH FORMAT AKAN MENGHAPUS SEMUA DATA PADA DRIVE YANG DITUJU. APAKAH ANDA YAKIN? DRIVE A: SAAT INI BERISI CADANGAN RESEP SAUS BARBEKYU DURIAN VERSI 3.1 BETA.`

"Aku tahu apa yang aku lakukan!" ketik Tono. Dia menuliskan nama file `REGINALD_STOP.BAT` dengan spidol di kertas memo itu. "Sekarang, PROMPT, bisakah kau menautkan eksekusi *batch file* ini ke input fisik tertentu? Sesuatu yang tidak biasa?"

`> MENGANALISA PERANGKAT INPUT YANG TERSEDIA... TERDETEKSI SENSOR TEKANAN DI BAWAH KEYBOARD MINI REGINALD. JARANG DIGUNAKAN. BIASANYA HANYA AKTIF JIKA REGINALD MENCOBA MENYEMBUNYIKAN BIJI BUNGA MATAHARI DI BAWAHNYA. MENAUTKAN EKSEKUSI REGINALD_STOP.BAT KE AKTIVASI SENSOR TEKANAN KEYBOARD MINI. SIAP.`

"Bagus," kata Tono. Dia melipat kembali memo itu menjadi bentuk pesawat kertas, tapi kali ini dengan tulisan `REGINALD_STOP.BAT` terlihat jelas. Dia menoleh ke Sekar. "Sekarang bagian yang sulit. Kita perlu membuat Reginald menekan keyboard mininya dengan cukup keras untuk mengaktifkan sensor di bawahnya, tepat di atas area drive A virtual yang terhubung ke resep saus itu."

"Bagaimana?" tanya Sekar.

Tono melihat sekeliling, mencari inspirasi. Matanya tertuju pada Gladys, si ayam, yang masih bertengger dengan tenang. Lalu dia melihat tumpukan kecil biji bunga matahari di sudut kandang Reginald. Sebuah rencana yang sangat bodoh mulai terbentuk.

"Gladys," panggil Tono lembut. Ayam itu menoleh. Tono menunjuk ke tumpukan biji bunga matahari, lalu ke arah keyboard mini Reginald. "Ambil bijinya, Gladys. Ambil!"

Ajaibnya, atau mungkin karena kebosanan belaka, Gladys melompat turun dari Goliath, berjalan terhuyung-huyung ke kandang Reginald, dan mulai mematuk biji bunga matahari. Reginald, melihat persediaan cemilannya dijarah, mulai mencicit marah dan melompat-lompat di atas keyboard mininya, mencoba mengusir si penyusup berbulu.

*KLIK!* Sensor tekanan di bawah keyboard aktif.

Di layar Tono, pesan muncul:

`> SENSOR TEKANAN KEYBOARD MINI AKTIF. MENJALANKAN REGINALD_STOP.BAT...`
`> MEMFORMAT DRIVE A:...`
`> PERINGATAN: SEMUA DATA PADA DRIVE A: AKAN HILANG!`
`> LANJUTKAN DENGAN FORMAT (Y/N)?`

"Sekarang!" seru Tono. Dia mengambil pesawat kertas bertuliskan `REGINALD_STOP.BAT` dan dengan sigap memasukkannya ke dalam slot *drive floppy* 5.25 inci, seolah-olah itu adalah disket sungguhan. Entah karena kebetulan kosmik atau karena Goliath sudah sangat tua sehingga tidak bisa membedakan disket dari kertas lipat, lampu *drive* berkedip.

Di layar, di bawah pertanyaan `(Y/N)?`, sebuah `Y` muncul, seolah-olah diketik oleh hantu sistem. Mungkin PROMPT, dalam logikanya yang aneh, menganggap tindakan memasukkan "disket" bertuliskan nama *batch file* sebagai konfirmasi.

`> FORMATTING DRIVE A:...`
`FORMAT COMPLETE.`
`> PERINGATAN: RESEP SAUS BARBEKYU DURIAN V3.1 BETA TELAH DIHAPUS SECARA PERMANEN. SEMOGA ANDA BAHAGIA DENGAN DIRI ANDA SENDIRI.`

Di kandang, Reginald berhenti melompat. Dia menatap keyboard mininya, lalu ke layar terminalnya yang sekarang menampilkan pesan `Bad command or file name`. Otorisasi Alpha-Omega-7 miliknya, yang entah bagaimana terkait dengan integritas resep saus di drive A virtual itu, telah terputus. Kekuasaannya atas ekonomi global berakhir, digagalkan oleh seekor ayam, selembar memo toner, dan logika absurd sistem DOS.

## Epilog: Normalitas Baru yang Sama Anehnya

Di lantai atas, kepanikan mereda. Indeks Harga Kandang Ayam Global kembali normal secara misterius, meskipun sekarang sedikit lebih rendah dari sebelumnya, seolah-olah pasar secara kolektif merasa malu atas kehebohan sebelumnya. Harga benang wol ungu juga stabil. Para analis ekonomi menghela napas lega, mengaitkan semuanya pada "volatilitas pasar yang tidak dapat diprediksi," dan kembali membuat diagram pai. Debby selesai merajut gurita penutup tekonya.

Di ruang bawah tanah, Tono dan Sekar menatap Reginald, yang kini hanya seekor hamster biasa, sibuk menata kembali serutan kayunya. Gladys kembali bertengger di Goliath, sesekali mematuk tombol *Caps Lock*.

"Jadi... selesai?" tanya Sekar.

"Sepertinya begitu," kata Tono, meskipun dia tidak sepenuhnya yakin. Narator cerita ini, yang sejujurnya juga tidak begitu paham detail teknis enkripsi saus durian, juga merasa ada yang belum selesai. Siapa atau apa KomputaGlobalCorp yang mungkin disebutkan secara samar oleh PROMPT (atau mungkin itu hanya imajinasi narator akibat kurang tidur)? Apakah Archibald Pumble sengaja memberikan Reginald kekuasaan itu? "Setidaknya untuk saat ini. Tapi aku punya perasaan aneh bahwa ini belum berakhir."

PROMPT menampilkan pesan terakhir:

`> KESEIMBANGAN EKONOMI GLOBAL TELAH DIPULIHKAN KE PARAMETER NOMINAL. NAMUN, DATA RESEP SAUS BARBEKYU DURIAN KRITIS TELAH HILANG. INI DAPAT MENYEBABKAN KETIDAKSTABILAN PASAR CEMILAN GLOBAL DI MASA DEPAN. SAYA SARANKAN ANDA MULAI MENIMBUN BIJI WIJEN.`

Tono hanya bisa menggelengkan kepala dan tersenyum. Mungkin dunia memang berjalan di atas fondasi logika yang absurd, dikendalikan oleh hamster, ayam, dan sistem operasi kuno. Dan mungkin, itu tidak terlalu buruk. Setidaknya tidak pernah membosankan. Dia menepuk *casing* Goliath dengan sayang. "Kerja bagus, sobat tua." Goliath mengeluarkan bunyi *beep* puas.

---
**Illustration:** "A dimly lit, dusty basement room filled with old computer equipment. In the center, a fat golden hamster (Reginald) wearing a tiny, ill-fitting business tie frantically presses buttons on a miniature keyboard attached to an ancient beige computer (Goliath) running a green-text DOS screen. A skeptical-looking red hen (Gladys) is pecking at the 'Enter' key on Goliath's main keyboard. A nervous, middle-aged IT technician (Tono) in a slightly-too-small uniform and a young, wide-eyed female economist (Sekar) holding a paper airplane made from an office memo watch in bewildered horror. The DOS screen shows nonsensical economic data and hamster-related commands. Absurdist, comedic, slightly chaotic retro tech vibe."