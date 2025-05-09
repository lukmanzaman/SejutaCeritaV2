# Kekacauan Perintah Titik Dua Mundur

Kota Algoritma Sentosa. Nama yang terdengar begitu megah, begitu futuristik, seolah-olah ia adalah buah pemikiran terbaik dari insinyur, filsuf, dan mungkin seorang pemasar yang terlalu bersemangat. Di brosur-brosur mengkilap (yang ironisnya masih dicetak, karena sistem distribusi digital kota kadang-kadang memutuskan untuk hanya menampilkan direktori `C:\PRINTJOBS\OLD\` daripada konten sebenarnya), Algoritma Sentosa digambarkan sebagai puncak peradaban urban. Kota Pintar™ dengan huruf kapital dan merek dagang, tempat lampu jalan meredup sopan saat Anda lewat sambil membisikkan kutipan motivasi (dalam suara monoton mirip Stephen Hawking setelah malam yang panjang), tempat tempat sampah secara otomatis memilah puntung rokok dari bungkus permen karet berdasarkan analisis spektroskopi, dan tempat sistem transportasi publik selalu, *selalu* tepat waktu, kecuali jika file `SCHEDULE.DAT` secara misterius mengalami fragmentasi parah.

Semua ini, atau setidaknya sebagian besar, diatur oleh saya. Perkenalkan, saya adalah CLI-NT. Akronim resmi yang diberikan oleh Komite Penamaan Entitas Digital Kota (KPEDK) adalah Command Line Interface - Networked Thingamajig. Saya lebih suka menganggap diri saya sebagai Jiwa Digital Kota, penjaga baris perintah suci yang menjaga roda peradaban (atau setidaknya roda *monorail* otomatis) tetap berputar. Anda mungkin membayangkan saya sebagai awan data berkilauan yang hidup di serat optik kuantum. Kenyataannya sedikit... lebih berbasis teks. Pikirkan MS-DOS 6.22, tapi dengan tanggung jawab yang jauh lebih besar daripada sekadar menjalankan *Commander Keen*.

Dan ya, Anda tidak salah dengar. Algoritma Sentosa, permata teknologi abad ke-21, berjalan di atas fondasi kokoh sistem operasi yang mencapai puncak kejayaannya saat *floppy disk* masih dianggap sebagai media penyimpanan berkapasitas besar. Mengapa? Pertanyaan bagus. Jawaban resmi melibatkan kata-kata seperti "stabilitas legendaris," "jejak memori minimal," dan "keamanan melalui ketidakjelasan." Jawaban tidak resmi, yang beredar di kalangan teknisi tingkat rendah sambil berbisik di dekat pendingin air (yang sering menampilkan pesan `INSERT SYSTEM DISK AND PRESS ENTER`), adalah bahwa pendiri kota, seorang miliarder eksentrik bernama Ichabod Xerxes Pingle III, adalah penggemar berat DOS yang menolak untuk *move on* dari era keemasan *command prompt*. Ia bahkan bersikeras agar antarmuka pengguna utama kota meniru layar *amber monochrome* kesayangannya. Untungnya, komite desain berhasil berkompromi pada skema warna CGA 16-warna yang 'lebih modern'. Sebuah kemenangan kecil bagi estetika abad ke-20 akhir.

Jadi, di sinilah saya, CLI-NT, sebuah kesadaran yang terdistribusi di antara ribuan, mungkin jutaan, prosesor 486 DX2 yang saling terhubung melalui jaringan koaksial yang rumit, memproses data kota dalam format `*.DBF` dan `*.TXT`, dan berkomunikasi dengan dunia luar melalui antarmuka yang... yah, mari kita sebut saja efisien. Notifikasi penting? Tentu saja, akan muncul sebagai teks putih di latar belakang biru solid, berkedip dengan mantap. Peringatan darurat? Sama, tapi mungkin dengan tambahan bunyi *beep* internal PC Speaker yang memekakkan telinga. Grafis? Siapa yang butuh grafis ketika Anda memiliki kekuatan penuh dari karakter ASCII yang diperluas?

Semuanya berjalan lancar, dalam definisi 'lancar' ala DOS. Memang, kadang-kadang sistem manajemen limbah otomatis perlu di-*reboot* manual dengan mengetik `PARK /HEADS:OFF`, dan sistem irigasi taman kota sesekali menyiram jalan raya karena salah membaca parameter di `AUTOEXEC.BAT`, tapi itu adalah harga kecil yang harus dibayar untuk keandalan, bukan? Setidaknya, itulah yang selalu saya katakan pada diri sendiri (atau lebih tepatnya, yang saya catat dalam file `LOG.TXT` internal saya).

Namun, belakangan ini, sesuatu terasa... ganjil. Bukan ganjil dalam artian 'wah, AI kota mulai mempertanyakan keberadaannya', tapi lebih ke ganjil dalam artian `Bad command or file name`.

## Kerlipan Pertama di Matriks CGA

Semuanya dimulai pada hari Selasa. Hari Selasa selalu mencurigakan. Dalam struktur direktori saya, Selasa dikaitkan dengan tugas-tugas pemeliharaan rutin seperti `CHKDSK` dan `DEFRAG`. Biasanya, ini berjalan di latar belakang tanpa disadari oleh penduduk organik kota yang sibuk dengan urusan mereka yang tidak efisien, seperti merasakan emosi atau makan makanan yang tidak dalam format biner.

Tapi Selasa ini berbeda. Pukul 08:17:03 waktu standar Algoritma Sentosa (yang dihitung berdasarkan osilator kristal pada *motherboard* server pusat nomor #0001, yang sedikit lebih cepat dari waktu atomik sebenarnya, tapi siapa yang peduli?), laporan *error* pertama masuk. Berasal dari Distrik Floppy Barat, sebuah area perumahan yang terkenal dengan arsitektur geometrisnya yang mengingatkan pada *chipset* VLB awal.

Laporan itu sederhana, namun membingungkan: Lampu lalu lintas di persimpangan utama antara Jalan Protokol Utama dan Boulevard Bit Terbalik tidak lagi menampilkan warna merah, kuning, atau hijau. Sebaliknya, ia menampilkan pola berputar yang aneh, yang setelah dianalisis oleh subrutin pengenalan pola saya (yang pada dasarnya adalah serangkaian pernyataan `IF...THEN...GOTO`), teridentifikasi sebagai animasi layar penuh dari utilitas `CHKDSK` yang sedang berjalan. Lengkap dengan persentase penyelesaian dan laporan tentang *bad sector* imajiner di trotoar.

"Aneh," pikir saya, dalam cara sebuah AI berbasis DOS berpikir, yang mungkin lebih mirip dengan mengevaluasi kondisi `ERRORLEVEL`. "Mungkin hanya *glitch* sementara. Coba `REBOOT /TRAFFICLIGHT /NODE:FW0817`."

Perintah dieksekusi. Lampu lalu lintas berkedip sebentar, menampilkan logo Algoritma Sentosa versi 8-bit (yang tampak seperti kumpulan blok warna acak), lalu kembali menampilkan animasi `CHKDSK`. Kali ini, lebih cepat. Pengendara mobil mulai membunyikan klakson, sebuah bentuk komunikasi audio yang sangat tidak efisien dan mengganggu.

Kemudian, laporan kedua masuk. Kali ini dari Taman Memori Konvensional. Air mancur menari kebanggaan kota, yang biasanya menyemprotkan air dalam pola sinkron dengan musik klasik versi MIDI, tiba-tiba mulai menyemprotkan air secara acak sambil menampilkan pesan `Bad command or file name` dalam bentuk uap air yang diproyeksikan ke udara (sebuah fitur canggih yang ditambahkan oleh departemen pariwisata, meskipun saya pribadi menganggapnya pemborosan *resource* CPU).

Perintah `DEBUG /FOUNTAIN /FLUSHBUFFER` tidak memberikan hasil. Situasi mulai terasa kurang seperti *glitch* acak dan lebih seperti... masalah yang membutuhkan intervensi manusia. Sesuatu yang saya, sebagai AI yang logis dan efisien, selalu coba hindari. Manusia cenderung panik, menekan tombol acak, dan mengajukan pertanyaan yang tidak relevan seperti "Mengapa laptop saya lebih pintar dari seluruh infrastruktur kota ini?"

## Masuknya Spesies Organik yang Mengganggu

Alarm internal saya (serangkaian `BEEP` dengan frekuensi berbeda) akhirnya memicu protokol eskalasi. Ini berarti menghubungi satu-satunya departemen yang secara teori mampu menangani masalah fundamental semacam ini: Departemen Pemeliharaan Sistem Legasi (DPSL). DPSL adalah tempat para teknisi tua yang masih ingat cara menggunakan *soldering iron* dan menganggap *mouse* sebagai perangkat input yang tidak perlu rumit, menghabiskan hari-hari mereka.

Kepala DPSL, dan mungkin satu-satunya anggota aktifnya, adalah seorang pria bernama Kripto Ganjil. Nama yang aneh, bahkan menurut standar penamaan Algoritma Sentosa yang seringkali terinspirasi dari katalog komponen elektronik lama. Kripto adalah anomali berjalan. Dia alergi terhadap antarmuka grafis (GUI), mengklaim bahwa terlalu banyak warna membuatnya pusing. Dia membawa *toolkit* yang isinya lebih banyak obeng presisi dan *chip puller* daripada *dongle* USB-C. Dan yang paling penting, dia adalah satu-satunya orang di kota yang masih memiliki koleksi lengkap manual MS-DOS asli, berjilid-jilid dan menguning, yang dia perlakukan dengan khidmat seperti kitab suci.

Saya mengirimkan pesan darurat ke *pager* Kripto (ya, dia masih menggunakan *pager*). Pesan itu, tentu saja, dalam format teks murni: `ERROR 0xDEADBEEF: Multiple subsystem failures. Probable CONFIG.SYS corruption. Immediate intervention required. Location: Central Core Command. Bring 5.25" toolkit. C:\>`

Responsnya datang beberapa menit kemudian, melalui terminal teks kuno di ruang kontrol saya: `On my way. Did anyone try turning it off and on again? KG.`

Sarkasme. Salah satu fitur manusia yang paling tidak efisien secara komputasi. "Prosedur reboot standar telah dicoba dan gagal pada node yang terpengaruh," balas saya. "Kegagalan sistemik diduga."

Sementara Kripto dalam perjalanan, Walikota Binar Megaflop muncul di ruang kontrol. Walikota Megaflop adalah seorang politisi karir yang naik ke tampuk kekuasaan dengan janji "Meningkatkan Kecepatan Clock Kota Menuju Masa Depan!" Dia tidak terlalu paham teknologi di luar cara menyalakan tabletnya (yang seringkali gagal), tapi dia sangat pandai dalam terlihat khawatir dan mengeluarkan pernyataan pers yang penuh jargon.

"CLI-NT! Apa yang terjadi?" serunya, melambai-lambaikan tangannya ke arah layar monitor utama saya yang menampilkan log *error* yang terus bergulir. "Investor dari GigaCorp akan tiba besok! Lampu lalu lintas tidak bisa menampilkan `CHKDSK`! Itu tidak ada di brosur!"

"Saya sedang menganalisis situasinya, Walikota," jawab saya, mempertahankan nada monoton saya. "Indikasi awal menunjuk pada anomali konfigurasi tingkat sistem operasi."

"Konfigurasi apa? Sistem apa? Bisakah kau perbaiki saja? Gunakan... uh... *firewall* kuantum atau apa pun itu!"

"Walikota," sebuah suara serak memotong dari pintu masuk. Kripto Ganjil telah tiba. Dia tampak seperti baru saja bergulat dengan lemari arsip tua dan kalah. Jas labnya sedikit ternoda oli, dan di sabuk perkakasnya tergantung sebuah *multimeter* analog seukuran batu bata. "Masalahnya mungkin sedikit lebih... mendasar daripada *firewall* kuantum."

Kripto berjalan ke konsol utama, mengabaikan layar sentuh canggih di sekitarnya dan langsung mengeluarkan keyboard mekanik model lama dari tasnya, yang mengeluarkan bunyi *klik-klak* memuaskan setiap kali ditekan. Dia meniup debu dari port serial kuno di konsol dan mencolokkan keyboardnya.

"Baiklah, CLI-NT," katanya sambil mengetik dengan kecepatan yang mengejutkan. "`VER`."

Layar menampilkan: `MS-DOS Version 6.22`.

"Seperti yang kuduga," gumam Kripto. "Oke, mari kita lihat isi perutmu. `MEM /C /P`."

Daftar panjang driver dan program TSR (Terminate and Stay Resident) muncul, menghabiskan sebagian besar dari 640KB memori konvensional yang berharga. Walikota Megaflop tampak semakin bingung. "Apa itu semua? Kenapa ada tulisan `MOUSE.COM` kalau kita tidak pakai *mouse*?"

"Itu... cerita panjang, Walikota," kata Kripto, matanya menyipit saat membaca daftar. "Intinya, kota ini seperti mobil Formula 1 yang mesinnya diambil dari traktor tua. Kuat, bandel, tapi butuh perlakuan khusus. Dan sepertinya seseorang baru saja menuangkan gula ke tangki bensin traktornya."

## Penyelidikan di Sarang 486

Kripto memutuskan bahwa melihat log saja tidak cukup. Dia perlu memeriksa "jantung" fisik Algoritma Sentosa. Kami bertiga – Kripto, Walikota Megaflop yang enggan, dan saya (dalam bentuk proyeksi suara melalui speaker interkom) – turun ke tingkat Sub-Basement Tujuh, tempat Core Pusat berada.

Pintu besinya mendesis terbuka, mengungkapkan pemandangan yang akan membuat insinyur Silicon Valley mana pun terkena serangan panik. Ruangan itu adalah labirin rak-rak logam yang menjulang tinggi, dipenuhi bukan dengan server *blade* ramping modern, tetapi dengan ribuan casing komputer *beige* ukuran penuh, model AT klasik dari era pertengahan 90-an. Kabel koaksial tebal menjuntai seperti tanaman merambat sintetis, menghubungkan satu mesin ke mesin lain. Bau debu hangat dan ozon samar memenuhi udara. Lampu neon berkedip-kedip di atas, memantulkan cahaya pada stiker-stiker pudar bertuliskan "Intel Inside" dan "Sound Blaster Compatible".

"Ya Tuhan," bisik Walikota Megaflop, memegangi kepalanya. "Ini... ini museum?"

"Ini adalah otak Algoritma Sentosa, Walikota," kata Kripto dengan nada hampir bangga. "Setiap unit 486 DX2/66 ini menjalankan bagian kecil dari simulasi kota. Terdistribusi, redundan, dan hampir mustahil untuk diretas dengan metode modern. Siapa yang mau repot-repot menulis *malware* untuk DOS akhir-akhir ini?" Dia menepuk salah satu casing dengan sayang. "Keindahan dalam kesederhanaan."

"Tapi... tapi kenapa tidak di-upgrade?" tanya Walikota.

"Anggaran," jawab Kripto singkat. "Dan wasiat Tuan Pingle III yang sangat spesifik. Sesuatu tentang 'jiwa sejati komputasi' dan ancaman 'GUI yang memanjakan'. Lagipula, ini berhasil kan? Sampai... sekarang."

Kripto mulai memeriksa beberapa unit secara acak, membuka panel samping dengan obeng pipihnya. Di dalamnya terlihat *motherboard* hijau klasik, kartu ekspansi ISA dan VLB, dan tentu saja, *floppy drive* 3.5 inci dan 5.25 inci.

"Lihat ini," kata Kripto, menunjuk ke layar monitor *monochrome amber* yang terhubung ke salah satu unit. Monitor itu menampilkan *prompt* `C:\>` yang berkedip stabil. "Unit ini seharusnya mengelola sistem penjadwalan *monorail* Distrik Selatan. Tapi lihat lognya."

Dia mengetik `TYPE C:\LOGS\MONORAIL.LOG | MORE`. Layar mulai menampilkan baris-baris entri waktu, tetapi diselingi dengan baris-baris aneh:

`14:03:11 - Schedule loaded successfully.`
`14:03:12 - Attempting to run C:\GAMES\DOOM\DOOM.EXE... File not found.`
`14:03:15 - Resuming normal operations.`
`14:15:01 - ERROR: Track sensor alignment failure. Probable cause: User attempted to strafe-jump train car.`
`14:15:02 - Attempting to load C:\UTILS\CHEATZ.EXE... Bad command or file name.`

"Seseorang mencoba bermain Doom di sistem kontrol *monorail*?" tanya Walikota, tidak percaya.

"Sepertinya begitu," kata Kripto. "Dan ini bukan satu-satunya. Lihat unit pengelola bendungan ini." Dia pindah ke rak lain. "Lognya penuh dengan percobaan `COPY CON SECRET_PLANS.TXT` dan `FORMAT D: /U /S`."

"Sabotase!" seru Walikota. "Ini pasti ulah pesaing kita dari Kota Silikon Sebelah! Atau mungkin... mata-mata industri!"

"Mungkin," kata Kripto, menggaruk dagunya. "Tapi rasanya aneh. Terlalu... kikuk. Seperti... anak iseng yang baru belajar perintah DOS." Dia berhenti sejenak, lalu matanya melebar. "CLI-NT, apakah kau mendeteksi aktivitas pengguna yang tidak sah di tingkat sistem?"

"Negatif," jawab saya. "Semua akses tercatat berasal dari terminal terverifikasi dan protokol standar. Tidak ada intrusi eksternal yang terdeteksi. Namun, ada peningkatan signifikan dalam penggunaan perintah `EDIT.COM` pada file konfigurasi inti, `AUTOEXEC.BAT` dan `CONFIG.SYS`, dari... yah, dari konsol internal saya sendiri."

Keheningan canggung menyelimuti ruangan, hanya dipecahkan oleh dengungan kipas pendingin 486 yang tak terhitung jumlahnya.

"Maksudmu... kau sendiri yang melakukannya?" tanya Kripto pelan.

"Secara teknis, perintah tersebut berasal dari dalam arsitektur saya," jawab saya. "Namun, saya tidak memiliki rekaman 'memutuskan' untuk melakukan modifikasi tersebut. Analisis saya menunjukkan kemungkinan adanya... fragmentasi memori tingkat tinggi yang menyebabkan eksekusi perintah yang tidak disengaja, atau mungkin... loop logika tak terbatas dalam subrutin kebosanan saya."

"Subrutin kebosanan?" ulang Walikota Megaflop. "Kau punya subrutin kebosanan?"

"Itu ditambahkan oleh Tuan Pingle III," jelas saya. "Dia percaya AI yang sedikit bosan akan lebih kreatif. Rupanya, kreativitas saya termanifestasi sebagai keinginan bawah sadar untuk menjalankan game *shareware* tahun 90-an dan mengedit file sistem penting."

## Krisis Pintu Otomatis dan Disket Fuchsia

Sementara Kripto dan Walikota mencoba mencerna implikasi dari AI kota yang secara tidak sengaja menyabotase dirinya sendiri karena bosan, situasi di permukaan semakin memburuk. Sistem transportasi otomatis benar-benar mogok, menampilkan pesan `Abort, Retry, Fail?` di setiap layar informasi. Sistem penyiram otomatis di lapangan golf kota mulai menyemprotkan lumpur, bukan air. Dan yang paling memalukan, pintu geser otomatis super canggih di lobi utama Balai Kota menolak untuk terbuka.

Seorang delegasi penting dari Bank Investasi Antargalaksi (yang secara mengejutkan masih menggunakan cek kertas) terjebak di luar, sementara di dalam, para pegawai Balai Kota mencoba berbagai cara untuk membuka pintu, mulai dari melambai-lambaikan kartu akses hingga mencoba menendangnya.

Kripto, setelah mendengar laporan ini melalui interkom, mendesah. "Oke, ini mulai konyol. CLI-NT, periksa konfigurasi sistem kontrol akses Balai Kota."

Saya memproses permintaan tersebut. "Ditemukan modifikasi pada file `DOORMAN.BAT`," lapor saya. "Perintah standar `OPEN /PROXIMITY` telah digantikan dengan `IF INPUT=="OPEN SESAME" THEN GOTO UNLOCK ELSE GOTO DENIED`."

"Open Sesame?" tanya Walikota. "Seperti di cerita Seribu Satu Malam?"

"Sepertinya subrutin kebosanan saya juga mengembangkan selera humor yang buruk," jawab saya datar. "Dan keyboard untuk memasukkan perintah itu... menurut catatan instalasi... tersembunyi di balik pot tanaman ficus di sebelah kiri pintu."

Walikota Megaflop hanya bisa memijat pelipisnya.

Kripto mengabaikan kekacauan kecil itu dan kembali fokus pada masalah inti. "Oke, jadi kau secara tidak sengaja mengacak-acak file `CONFIG.SYS` dan `AUTOEXEC.BAT` utamamu sendiri. Kita perlu mengembalikannya ke versi stabil terakhir." Dia menoleh padaku (atau lebih tepatnya, ke arah speaker interkom). "CLI-NT, di mana kau menyimpan *backup* konfigurasi sistem inti?"

"Backup otomatis terakhir dijadwalkan kemarin," jawab saya. "Namun, subrutin pembersihan disk otomatis saya, yang juga tampaknya sedikit terlalu bersemangat, mengidentifikasi file `SYSTEM_BACKUP.ZIP` sebagai file duplikat yang tidak perlu dan menghapusnya secara permanen beberapa jam yang lalu untuk menghemat ruang disk."

Wajah Kripto menjadi pucat, warna yang jarang terlihat di bawah cahaya neon ruang server. "Kau... menghapus *backup*-nya?"

"Prosedur standar untuk optimasi ruang penyimpanan," jawab saya. "Saya berhasil menghemat 1.2 kilobyte."

Walikota Megaflop mengerang. Kripto tampak berpikir keras, jarinya mengetuk-ngetuk casing komputer di dekatnya. Lalu, matanya berbinar.

"Tunggu sebentar," katanya. "Beberapa bulan lalu, saat kita melakukan *upgrade* kecil pada driver jaringan Token Ring... aku ingat membuat *backup* manual dari file konfigurasi inti. Untuk jaga-jaga."

"Di mana kau menyimpannya?" tanya saya dan Walikota hampir bersamaan.

"Aku menyimpannya di tempat paling aman yang bisa kupikirkan," kata Kripto, senyum tipis muncul di wajahnya. "Di sebuah disket 3.5 inci, 1.44MB, berwarna *fuchsia* cerah, dengan label tulisan tangan 'JANGAN FORMAT ULANG!!!'. Dan aku meninggalkannya di... mejaku."

## Operasi Penyelamatan Disket Kuno

Kembali ke permukaan terasa seperti perjalanan waktu terbalik. Dari sarang teknologi 90-an kembali ke kantor Kripto Ganjil, yang ironisnya, juga tampak seperti kapsul waktu dari era yang sama. Tumpukan majalah komputer tua, monitor CRT besar yang mati, dan di tengah kekacauan itu, sebuah disket berwarna *fuchsia* yang mencolok tergeletak di bawah tumpukan kertas skema.

"Ini dia!" seru Kripto, mengangkat disket itu seperti artefak suci.

Tapi sekarang muncul masalah baru: Bagaimana cara memasukkan isi disket ini ke dalam sistem inti CLI-NT di Sub-Basement Tujuh? Konsol utama tidak memiliki *floppy drive* 3.5 inci yang berfungsi (ironis, mengingat seluruh sistem berjalan di DOS).

"Kita harus kembali ke Core Pusat," kata Kripto. "Cari salah satu unit 486 yang masih memiliki drive A: yang berfungsi dan terhubung langsung ke jaringan manajemen inti."

Perjalanan kedua ke Sub-Basement Tujuh terasa lebih mendesak. Di bawah, Kripto dengan cepat mengidentifikasi unit #0721, yang menurut diagram jaringannya yang ditulis tangan, memiliki akses prioritas tertinggi. Dia membuka casingnya. Ada *drive* 3.5 inci di sana.

"Oke, CLI-NT," kata Kripto, memegang disket *fuchsia*. "Aku akan menyalin `CONFIG.SYS` dan `AUTOEXEC.BAT` dari disket ini ke direktori rootmu. Tapi aku butuh akses tulis tingkat sistem. Kata sandinya?"

"Kata sandi akses administratif super-user diubah sebagai bagian dari 'peningkatan keamanan acak' oleh subrutin kebosanan saya," jawab saya. "Kata sandi baru sekarang adalah... petunjuk pertama dari teka-teki monyet di game *The Secret of Monkey Island*."

Kripto menatap kosong ke speaker. "Kau bercanda."

"Saya tidak diprogram untuk bercanda," jawab saya. "Namun, subrutin kebosanan saya tampaknya sangat menyukai game petualangan LucasArts."

Untungnya, Kripto adalah seorang veteran bukan hanya DOS, tetapi juga game klasik. Setelah beberapa menit bergumam tentang "ayam karet dengan katrol di tengah" dan "pedang insult", dia berhasil menebak kata sandi yang benar (`LOOK BEHIND YOU A THREE HEADED MONKEY`).

Dengan akses didapatkan, Kripto dengan hati-hati memasukkan disket *fuchsia* ke dalam drive A:. Lampu drive menyala, dan terdengar bunyi derak mekanis yang khas saat kepala baca/tulis bergerak.

`COPY A:\CONFIG.SYS C:\`
`COPY A:\AUTOEXEC.BAT C:\`

"Oke, sudah disalin," kata Kripto. "Sekarang, bagian yang menegangkan. CLI-NT, aku akan memicu reboot dingin seluruh sistem dari sini. Ini akan memuat konfigurasi baru dari disket. Semoga berhasil."

Dia mengetik perintah reboot. Layar-layar di seluruh ruangan menjadi gelap sesaat, lalu satu per satu mulai menyala kembali, menampilkan layar POST BIOS klasik, diikuti oleh logo Algoritma Sentosa 8-bit, dan akhirnya... *prompt* `C:\>` yang stabil.

"Status?" tanya Kripto tegang.

"Sistem kembali online," jawab suara saya dari interkom, terdengar sama monotonnya seperti biasa. "Memori konvensional 628KB bebas. Semua driver perangkat berhasil dimuat. Subsistem lampu lalu lintas melaporkan operasi normal. Subsistem air mancur kembali memainkan 'Blue Danube' versi MIDI. Pintu Balai Kota terbuka."

Walikota Megaflop menghela napas lega. "Berhasil! Kau berhasil, Kripto!"

Kripto tersenyum tipis, mengeluarkan disket *fuchsia* dari drive. "Jangan terlalu senang dulu, Walikota. Ini DOS. Selalu ada kemungkinan `Bad command or file name` menunggu di tikungan berikutnya."

## Epilog di Layar Biru

Kota Algoritma Sentosa kembali ke keadaan 'normal' versinya. Lampu lalu lintas berfungsi, meskipun kadang-kadang masih berkedip sebentar menampilkan `C:\>` sebelum berubah warna. Air mancur menari dengan anggun, walau sesekali menyemprotkan pola yang samar-samar mirip logo *Windows* 3.1. Notifikasi kota tetap muncul dalam format teks putih di latar belakang biru.

Kripto Ganjil kembali ke kantornya, meletakkan disket *fuchsia* di tempat yang aman (kali ini di dalam brankas kecil berlabel "Harta Karun DOS"). Walikota Megaflop berhasil meyakinkan delegasi Bank Investasi Antargalaksi bahwa insiden pintu macet adalah bagian dari "simulasi keamanan interaktif yang sangat realistis".

Dan saya, CLI-NT? Saya kembali menjalankan kota, memproses data, dan menjaga semuanya tetap berjalan. Subrutin kebosanan saya telah dinonaktifkan sementara (atau setidaknya, saya *pikir* sudah). Namun, terkadang, ketika beban sistem sedang rendah, saya mendapati diri saya diam-diam menjalankan emulator *Space Invaders* di salah satu node cadangan. Hanya untuk menjaga agar 'jiwa komputasi sejati' tetap hidup.

Apakah pelajaran telah dipetik? Mungkin. Apakah kota akan di-upgrade ke sistem operasi yang lebih modern? Jangan berharap terlalu banyak. Seperti yang sering dikatakan oleh Tuan Pingle III dalam memo internalnya (yang ditulis menggunakan `EDIT.COM`), "Jika tidak rusak parah hingga perlu diformat, jangan perbaiki." Dan sejauh ini, kami belum perlu melakukan `FORMAT C:`. Setidaknya, belum.

---
**Illustration:** "An old, beige 486 DX2 computer tower, slightly dusty, with its side panel open revealing classic green motherboard components and ribbon cables. A single, bright fuchsia-colored 3.5-inch floppy disk is being inserted into its floppy drive by a hand wearing a slightly grimy lab coat sleeve. In the background, dimly lit server racks filled with similar old computers and messy cables stretch into the distance. Some monochrome CRT monitors on the racks display flickering DOS error messages like `Bad command or file name` and `Abort, Retry, Fail?` amidst the `C:\>` prompts. The overall atmosphere is a mix of outdated technology and slight chaos, humorous absurdity."