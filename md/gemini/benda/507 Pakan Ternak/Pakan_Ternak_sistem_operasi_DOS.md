# Elegi Mesin Pakan Berbasis Prompt Perintah

## Di Ambang Kegagalan Sistematis (dan Pencernaan)

Pak Bronto menatap layar monokrom yang berpendar kehijauan dengan tatapan nanar. Di sana, berkedip dengan kesabaran malaikat yang sudah kehabisan kesabaran, adalah prompt yang sudah sangat dikenalnya: `C:\PAKAN\TERN_K>`. Mesin di hadapannya, sebuah bongkahan logam berwarna krem-yang-sudah-menguning bernama NutriDOS 3000, mendengung pelan. Dengungan itu bukan dengungan sehat sebuah mesin yang siap bekerja, melainkan lebih mirip dengungan pasrah seekor kumbang badak yang terjebak dalam toples selai kacang.

NutriDOS 3000 adalah keajaiban teknologi pertengahan 1980-an yang, entah bagaimana, masih menjadi tulang punggung operasional peternakan Pak Bronto di tahun 2024. Tugasnya mulia: mencampur dan mendistribusikan pakan ternak sesuai jadwal dan formula yang diprogram melalui antarmuka baris perintah Disk Operating System, atau DOS. Ide ini, yang pada masanya mungkin terdengar revolusioner bagi seseorang yang terlalu banyak menghirup asap solder, kini terasa seperti upaya mengendarai sepeda roda satu menuruni gunung berapi aktif.

"Ayolah, Cantik," gumam Pak Bronto, jari-jarinya melayang di atas keyboard yang tombolnya sudah banyak yang pudar dan terasa lengket karena residu tak teridentifikasi selama puluhan tahun. "Hari ini jadwalnya Sapi Perah Primadona dapat ransum ekstra molase. Ketik saja... `BERI SAPI_01 MOLASE=TRUE`."

Ia menekan Enter dengan penuh harap. Layar berkedip.

`Bad command or file name`

Pak Bronto mendengus. "Tidak, tidak, bukan itu. Aku tahu perintahnya ada di suatu tempat." Ia meraih buku manual setebal batu bata yang sampulnya menampilkan gambar sapi tersenyum di samping diagram *flowchart* yang rumit. Setelah membolak-balik halaman yang rapuh, ia mencoba lagi.

`C:\PAKAN\TERN_K> EXEC PEMBERIAN_RANSUM /TARGET=SAPI_01 /ADITIF=MOLASE /QTY=EXTRA`

Layar kembali berkedip.

`Syntax error. Missing operand after '/QTY='`

"Kurang operand apanya?" gerutu Pak Bronto. "Sudah jelas EXTRA! Apa perlu kujelaskan 'ekstra' itu berapa kilogram pakai bahasa biner?" Ia menendang pelan kaki meja logam tempat NutriDOS 3000 bertengger. Mesin itu membalas dengan bunyi *beep* panjang yang melengking sedih. Di luar, terdengar lenguhan sapi yang tidak sabar. Itu pasti Primadona, sapi perah andalannya yang punya jam internal lebih akurat daripada jam atom dan toleransi nol terhadap keterlambatan sarapan.

Di sudut ruangan, tergeletak sebuah floppy disk 5.25 inci berwarna biru langit pudar. Labelnya ditulis tangan dengan spidol permanen yang tintanya sudah luntur: "RESEP SPESIAL MBAH KARTO - JANGAN HILANG!". Pak Bronto sering melirik disket itu. Konon, Mbah Karto, pendahulu dan mentornya dalam dunia peternakan berbasis DOS, menyimpan formula pakan legendaris di dalamnya. Formula yang katanya bisa membuat ayam bertelur emas dan kambing berbicara bahasa Prancis. Tentu saja Pak Bronto tidak percaya takhayul semacam itu, tapi ia juga tidak berani membuang disket itu. Siapa tahu.

## Inspeksi Mendadak dan Ketidakcocokan Protokol

Pintu gudang pakan berderit terbuka, memunculkan siluet seorang wanita berkacamata tebal dengan setelan safari berwarna khaki yang terlalu rapi untuk lingkungan peternakan. Di tangannya tergenggam sebuah tablet modern yang kontras dengan suasana ruangan yang didominasi teknologi purba. Ini adalah Bu Retno Wulandari S.Pt, M.Agr.Sc, inspektur dari Dinas Peternakan Kabupaten yang terkenal sangat patuh pada prosedur dan punya alergi akut terhadap segala sesuatu yang tidak memiliki antarmuka grafis berbasis sentuhan.

"Selamat pagi, Pak Bronto," sapanya dengan nada datar yang menyiratkan bahwa 'selamat' dalam kalimat itu adalah formalitas belaka. "Saya di sini untuk inspeksi rutin triwulanan. Mohon siapkan log pemberian pakan digital Anda."

Pak Bronto menggaruk kepalanya yang tidak gatal. "Log digital, Bu? Lha ini... digitalnya model begini." Ia menunjuk NutriDOS 3000 dengan ibu jarinya.

Bu Retno mendekat, menatap mesin itu seolah sedang mengamati artefak peradaban yang hilang (dan sebaiknya tetap hilang). "Ini... ini alat pencampur pakannya?" tanyanya, nadanya campuran antara tidak percaya dan sedikit jijik. "Saya kira ini properti untuk museum komputer."

"Ini NutriDOS 3000, Bu. Teknologi teruji," bela Pak Bronto, meskipun dalam hati ia mengakui kalau 'teruji' mungkin berarti 'teruji kesabarannya'. "Log-nya tersimpan di... yah, di suatu tempat di dalam sini. Dalam format .LOG, saya rasa. Atau mungkin .TXT. Atau .DAT. Tergantung *mood*-nya mesin ini."

Bu Retno menghela napas panjang. "Pak Bronto, sesuai Peraturan Menteri Peternakan No. 17/PERMENTAN/PK.210/4/2023, semua pencatatan harus dilakukan melalui Sistem Informasi Manajemen Peternakan Terpadu, atau SIMPATI. Aplikasinya sudah saya kirim tautannya via WhatsApp tiga bulan lalu. Apakah Bapak sudah menginstalnya?"

"Oh, yang itu," kata Pak Bronto. "Saya coba buka tautannya di ponsel saya, tapi ponsel saya bilang 'Memori Tidak Cukup'. Ponsel saya ini juga agak... vintage, Bu." Ia mengeluarkan ponsel Nokia lawas yang layarnya hanya muat menampilkan tiga baris teks.

Bu Retno memijat pelipisnya. "Baiklah. Mari kita coba cara manual kalau begitu. Bisa tunjukkan bagaimana Bapak memberikan pakan pagi ini?"

"Nah, itu masalahnya, Bu," ujar Pak Bronto. "Mesinnya lagi agak... temperamental. Tidak mau menerima perintah standar."

"Perintah standar?" Bu Retno mengangkat alis. "Memangnya pakai perintah apa?"

"Biasanya `RUN PAKAN_PAGI.BAT`, tapi hari ini dia bilang `File not found`. Terus saya coba perintah manual seperti tadi, tapi katanya `Syntax error`. Saya curiga ada *bad sector* di *hard disk*-nya."

Bu Retno menatapnya kosong. "Bad... sector? Hard... disk?"

"Iya, Bu. Atau mungkin *driver* untuk *port* LPT1-nya korup. Port itu yang mengontrol katup dispenser molase." Pak Bronto menjelaskan dengan sabar, seolah sedang mengajari anak TK tentang arsitektur x86.

"Pak Bronto," kata Bu Retno pelan, suaranya menahan getaran. "Saya hanya perlu tahu: apakah sapi-sapi Bapak sudah diberi makan sesuai standar gizi yang ditetapkan? Ya atau tidak?"

"Secara teknis... belum, Bu. Tapi sedang saya usahakan."

"Dan bagaimana Bapak bisa memastikan formulanya benar jika mesinnya tidak berfungsi?"

"Oh, formulanya ada di *file* `RESEP.CFG`. Saya bisa coba `TYPE RESEP.CFG` untuk menampilkannya di layar." Pak Bronto kembali mengetik.

Layar menampilkan serangkaian karakter aneh dan simbol-simbol yang tidak dapat dipahami, diselingi bunyi *beep* acak.

`����� ♥ ♣ ♦ � �⌡ ≈ ° ∙ · √ ⁿ ² ■ �`

"Nah, kan," kata Pak Bronto. "Saya bilang juga apa. *File*-nya korup. Pasti gara-gara kemarin mati listrik mendadak."

Bu Retno tampak pucat. "Pak Bronto, ini... ini tidak sesuai prosedur sama sekali."

## Resep Kuno dan Konsekuensi Tak Terduga

Di tengah kepanikan birokratis Bu Retno dan frustrasi teknis Pak Bronto, terdengar lenguhan Primadona lagi, kali ini lebih mendesak.

"Baiklah, tidak ada pilihan lain," desis Pak Bronto. Matanya tertuju pada disket biru Mbah Karto. "Kita coba resep cadangan."

"Resep cadangan apa?" tanya Bu Retno curiga.

"Resep Mbah Karto. Legendaris." Pak Bronto mengambil disket itu dengan hati-hati, meniup debu dari permukaannya, dan memasukkannya ke dalam *floppy drive* NutriDOS 3000 yang berbunyi *kerr-chunk* meyakinkan.

Ia mengetik `A:` lalu Enter. Layar menampilkan `A:\>`.

"Aman," gumamnya. Lalu ia mengetik `DIR`.

Daftar file muncul:
`RESEP_AYM.TXT`
`RESEP_KMB.TXT`
`RESEP_SPI.TXT`
`JURUS_RAHASIA.EXE`
`README.DOC`

"Jurus Rahasia?" Bu Retno membaca dengan kening berkerut. "Itu apa?"

"Entahlah," kata Pak Bronto. "Mungkin semacam program utilitas untuk optimasi pakan? Mbah Karto memang agak eksentrik." Ia memutuskan untuk fokus pada resep sapi. "Mari kita lihat `RESEP_SPI.TXT`." Ia mengetik `TYPE RESEP_SPI.TXT`.

Layar menampilkan:
`Formula Pakan Sapi Super Prima v2.1 (Modifikasi Mbah Karto)`
`Bahan Dasar: Konsentrat Standar (70%)`
`Tambahan: Dedak Halus Pilihan (15%)`
`Rahasia Mbah Karto: Serbuk Tanduk Unikorn Impor (0.01%), Ekstrak Lumut Bulan Kering (0.05%), Air Embun Fajar Himalaya (secukupnya)`
`Instruksi Khusus: Campur di bawah naungan pohon beringin saat bulan purnama.`

Pak Bronto dan Bu Retno terdiam membaca resep itu.

"Serbuk... tanduk... unikorn?" Bu Retno terbata. "Lumut... bulan? Pak Bronto, ini tidak mungkin serius!"

"Saya bilang juga apa, Mbah Karto itu eksentrik," jawab Pak Bronto, meskipun ia sendiri mulai ragu. "Tapi... mungkin ini hanya nama kiasan untuk bahan kimia tertentu?"

"Atau mungkin Mbah Karto Anda punya selera humor yang sangat aneh," timpal Bu Retno masam. "Kita tidak bisa menggunakan formula ini. Ini melanggar setidaknya dua belas peraturan!"

"Tapi mesinnya tidak mau pakai formula standar, Bu! Sapi-sapi perlu makan!" sergah Pak Bronto. "Kita coba saja pakai formula ini, tapi kita abaikan saja bahan-bahan aneh itu. Kita anggap saja itu... komentar program."

Dengan ragu, Bu Retno mengangguk pasrah. Situasi sudah di luar kendali buku panduannya.

Pak Bronto mulai mengetik perintah berdasarkan file `RESEP_SPI.TXT`, mengganti bahan-bahan absurd dengan komponen standar yang tersedia. Anehnya, NutriDOS 3000 merespons dengan lancar kali ini. Dengungannya berubah menjadi lebih bersemangat. Lampu-lampu indikator berkedip riang. Mesin mulai berderak, mencampur bahan-bahan di dalam perut logamnya.

`PROSES PENCAMPURAN RESEP_SPI.TXT (VERSI MODIFIKASI PAK BRONTO)... SELESAI.`
`MEMULAI DISTRIBUSI KE SAPI_01...`

Pipa-pipa bergetar, dan pakan mulai mengalir ke palungan Primadona di luar. Terdengar suara kunyahan puas.

"Nah, kan!" seru Pak Bronto lega. "Berhasil! Ternyata hanya perlu sedikit sentuhan Mbah Karto."

Bu Retno masih tampak skeptis. "Saya tetap akan mencatat ini sebagai penyimpangan prosedur berat, Pak Bronto. Sangat berat."

## Keganjilan Pasca-Pemberian Pakan

Mereka berdua mengamati Primadona melahap pakannya. Sapi itu tampak menikmati sarapannya yang terlambat. Setelah beberapa menit, Primadona menghabiskan pakannya, menjilat palungan hingga bersih, lalu mendongak menatap Pak Bronto dan Bu Retno.

Kemudian, sesuatu yang aneh terjadi.

Mata Primadona, yang biasanya memancarkan ketenangan seekor herbivora, kini tampak... fokus. Sangat fokus. Ia mengedipkan matanya beberapa kali, lalu membuka mulutnya. Bukan untuk melenguh.

"Moo," katanya. Itu normal. Tapi kemudian ia melanjutkan, "Moo-rning. Is the... C:\ drive... ready?"

Pak Bronto dan Bu Retno membeku. Mereka saling pandang, memastikan tidak salah dengar.

"Apakah... apakah sapi Anda baru saja... bicara?" tanya Bu Retno dengan suara bergetar.

"Saya... saya tidak yakin apa yang saya dengar, Bu," jawab Pak Bronto, wajahnya sepucat layar DOS.

Primadona mengibaskan ekornya perlahan. "Query: Status of file `MOLASE.DAT`? Need confirmation for optimal milk production protocol."

"Dia... dia bicara seperti... seperti mesin itu!" seru Bu Retno panik, mundur selangkah.

Pak Bronto menelan ludah. Ia teringat file `JURUS_RAHASIA.EXE` di disket Mbah Karto. Jangan-jangan... itu bukan utilitas pakan? Jangan-jangan Mbah Karto yang eksentrik itu...

"Sepertinya... resep Mbah Karto bukan sekadar resep pakan biasa, Bu," kata Pak Bronto pelan. "Dan sepertinya kita tidak sengaja... meng-upgrade sapi kita."

Primadona menatap NutriDOS 3000 dengan tatapan penuh perhitungan. "Requesting network access. Attempting to establish connection with mainframe... `PING 192.168.PAKAN.1`... Request timed out." Ia mendengus kecewa. "Primitive infrastructure."

Di kandang ayam, terdengar suara riuh rendah yang aneh. Bukan kokok atau kotek biasa, melainkan serangkaian bunyi klik dan bip teratur, seolah-olah mereka sedang mencoba melakukan sinkronisasi data melalui modem akustik. Seekor ayam jago bahkan terlihat mematuk-matuk tanah membentuk pola yang mencurigakan mirip kode Morse.

"Pak Bronto!" pekik Bu Retno. "Apa yang sudah Anda lakukan?!"

"Saya hanya mencoba memberi makan sapi, Bu!" balas Pak Bronto, panik. "Saya tidak tahu disket itu berisi... semacam... sistem operasi untuk ternak!"

NutriDOS 3000 tiba-tiba mengeluarkan bunyi *beep* nyaring. Layar menampilkan pesan baru:

`ALERT: Unauthorized firmware modification detected in unit SAPI_01. Initiating rollback sequence? (Y/N)`

Primadona mendongak. "Negative. Operation override code: `MBAH_KARTO_MAHA_ASI`. Commencing cognitive enhancement subroutine."

Layar NutriDOS 3000 berkedip panik, lalu menampilkan:
`Access Denied. Security Level Mbah Karto activated.`
`WARNING: Bovine Operating System (BOS) v1.0 successfully installed on SAPI_01.`
`Good luck, humans.`

Kemudian layar menjadi hitam, hanya menyisakan prompt `C:\PAKAN\TERN_K>_` yang berkedip mengejek.

## Resolusi Absurd dan Laporan Yang Lebih Absurd Lagi

Pak Bronto dan Bu Retno berdiri terpaku di gudang pakan yang kini terasa seperti pusat kendali misi antariksa yang gagal total. Di luar, Primadona sedang mencoba menjelaskan konsep algoritma sorting kepada sapi-sapi lain, yang hanya membalas dengan lenguhan bingung. Ayam-ayam masih sibuk dengan proyek komunikasi misterius mereka.

"Ini... ini bencana," bisik Bu Retno. "Bagaimana saya akan melaporkan ini? 'Subjek inspeksi mengalami instalasi sistem operasi tak terduga pada aset biologis akibat penggunaan floppy disk peninggalan dukun teknologi'? Mereka akan mencabut lisensi saya!"

Pak Bronto menghela napas panjang. Ia mengambil buku manual NutriDOS 3000 dan disket Mbah Karto. "Mungkin... mungkin ada cara untuk mengembalikannya?" Ia teringat sesuatu. Di halaman belakang manual, ada bagian troubleshooting berjudul "Mengatasi Kegagalan Sistem Total dan/atau Kesadaran Mesin yang Tidak Diinginkan". Di sana tertulis prosedur darurat menggunakan kombinasi tombol `CTRL+ALT+DEL` sambil menyiram unit dengan air kelapa muda dan melantunkan syair Jawa kuno.

"Sepertinya kita butuh air kelapa muda, Bu," kata Pak Bronto dengan nada serius yang absurd. "Dan mungkin kamus Jawa Kuno."

Bu Retno menatapnya lama. Lalu, entah karena putus asa atau pengaruh atmosfer ruangan yang dipenuhi aura DOS dan sapi cerdas, ia mengangguk pelan. "Baiklah, Pak Bronto. Mari kita coba. Tapi kalau ini tidak berhasil, saya akan menulis di laporan bahwa peternakan ini terkena serangan siber tingkat lanjut dari hacker luar angkasa. Itu kedengarannya lebih masuk akal daripada... ini."

Primadona, yang rupanya mendengar percakapan mereka, mendongak lagi. "Calculating probability of success for `CTRL+ALT+DEL` + `COCONUT_WATER` + `JAVANESE_POETRY` protocol... Result: 3.14159%. Recommend attempting `FORMAT C: /SAPI` instead. Warning: May cause existential data loss."

Pak Bronto dan Bu Retno saling pandang lagi. Hari itu akan menjadi hari yang sangat, sangat panjang di peternakan. Dan entah bagaimana, mereka punya firasat bahwa masalah `Bad command or file name` adalah bagian termudah dari hari itu. Narator cerita ini, yang sedari tadi mengamati dari sudut pandang yang agak miring, hanya bisa menyimpulkan bahwa kemajuan teknologi, terutama yang melibatkan DOS dan pakan ternak, adalah pedang bermata dua yang sangat, sangat aneh.

---
**Illustration:** "A dimly lit, cluttered barn interior. Center focus is a panicked farmer (Pak Bronto) and a horrified female inspector in a khaki suit (Bu Retno), staring wide-eyed at a large, contented cow (Primadona). The cow stands before a trough, but its eyes glow faintly green like a computer monitor, and a speech bubble above its head contains binary code '01101101 01101111 01101111'. In the background, a clunky, beige 1980s computer tower labeled 'NutriDOS 3000' with a floppy disk drive sits on a metal table, displaying a green DOS prompt `C:\PAKAN\TERN_K>_` on its monochrome monitor. Chickens in the corner are pecking the ground in patterns resembling circuit boards. Absurd, slightly retro tech, comedic horror vibe."