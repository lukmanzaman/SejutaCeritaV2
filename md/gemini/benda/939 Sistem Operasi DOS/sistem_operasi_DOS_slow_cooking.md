# Algoritma Daging Sapi dan Kegagalan Sistemik

Wiryo Kuncoro adalah seorang pria yang hidup di era yang salah, atau mungkin, dia hidup di era yang tepat tetapi bersikeras menyeret sebagian besar era yang salah bersamanya, terutama bagian yang berbunyi *beep* dan menampilkan teks hijau monokrom di layar hitam. Pensiunan programmer COBOL dengan kecintaan membara pada segala sesuatu yang berbau *command line*, Wiryo menganggap antarmuka grafis modern sebagai penghinaan terhadap efisiensi dan kejelasan. Mouse adalah alat iblis, layar sentuh adalah kutukan bagi jari-jari yang terhormat, dan *cloud computing*? Jangan mulai bicara soal itu. Baginya, puncak peradaban teknologi tercapai sekitar tahun 1989 dengan dirilisnya MS-DOS 4.01, meskipun dia secara pribadi masih lebih menyukai stabilitas versi 3.3.

Obsesinya ini merembes ke setiap aspek kehidupannya, termasuk, yang paling aneh, ke dapur. Sementara tetangganya, Ibu Juminten, seorang maestro gado-gado dengan kecepatan ulek secepat kilat dan wajan yang telah melihat lebih banyak pertempuran kuliner daripada jenderal bintang lima, mengandalkan insting dan pengalaman, Wiryo mendekati memasak dengan presisi seorang insinyur sistem. Dapur Wiryo bukanlah dapur biasa. Itu adalah laboratorium. Kabel-kabel menjalar seperti tanaman rambat sintetik, menghubungkan sebuah PC IBM 386 berwarna krem yang menguning ke sebuah… *slow cooker*. Bukan *slow cooker* pintar modern dengan aplikasi *smartphone* dan koneksi WiFi. Oh, tidak. Ini adalah *slow cooker* standar, model paling dasar, yang telah dimodifikasi secara brutal oleh Wiryo. Port paralel nongol canggung dari sampingnya, terhubung ke PC melalui kabel printer tebal. Di atas PC, sebuah monitor CRT Hercules monokrom berkedip-kedip menampilkan prompt `C:\>`.

"Memasak itu proses logis," Wiryo sering berkata kepada siapa saja yang cukup malang untuk terjebak dalam jangkauan pendengarannya, biasanya kucing liar belang tiga yang suka mencuri ikan asin dari jemurannya. "Input: bahan mentah. Proses: aplikasi panas terkontrol secara algoritmik. Output: hidangan matang sempurna. Tidak ada ruang untuk 'perasaan' atau 'kira-kira'. Semuanya harus terdefinisi, terkompilasi, dan dieksekusi."

Dan alat eksekusi andalannya adalah "Si Lamban", nama yang diberikannya untuk *slow cooker* yang telah dijajah DOS itu. Untuk memasak, Wiryo tidak memutar kenop. Dia mengetik perintah. Sesuatu seperti: `COOK /T:8h /M:RENDANG /HEAT:LOW /STIR:AUTO /CHECKSUM:BUMBU.CRC C:\RECIPES\RNDG_V4.BAT`. Resepnya sendiri adalah file *batch* yang berisi serangkaian perintah `SET TEMP`, `WAITFOR`, dan mungkin beberapa `GOTO` jika resepnya kompleks.

Hari itu, ambisi Wiryo mencapai puncaknya. Lomba Masak Tahunan Tingkat RT akan segera digelar, dan Wiryo bertekad membuktikan supremasi metode memasak terkompilasinya. Hadiah utamanya adalah voucher belanja satu juta rupiah di toko elektronik lokal dan, yang lebih penting bagi Wiryo, hak untuk menyombong selama setahun penuh. Senjatanya: Rendang Daging Sapi Spesial Edisi DOS 5.0.

## Inisialisasi Bumbu dan Dialog Antarmuka Tetangga

"Pagi, Pak Wir!" sapa Ibu Juminten dari balik pagar bambu reyot yang memisahkan halaman mereka. Asap tipis beraroma kacang goreng mengepul dari dapurnya. "Sibuk betul tampaknya? Mau bikin apa hari ini? Bom waktu?"

Wiryo, yang sedang berjuang memasukkan disket 5.25 inci berlabel "BUMBU_RAHASIA_FINAL_REVISI_3_OKFIX.DAT" ke dalam *drive* A: PC 386-nya, mendengus. *Drive* itu mengeluarkan suara geraman protes yang mirip kucing tersedak. "Ini bukan bom waktu, Bu Jum. Ini adalah simfoni presisi kuliner. Saya sedang menginisialisasi parameter bumbu untuk rendang kompetisi."

"Parameter bumbu?" Ibu Juminten mengernyit, mengelap tangannya yang berlumuran bumbu kacang di celemeknya. "Memangnya bumbu pakai parameter, Pak? Bukannya tinggal cemplung, aduk, cicip, tambah garam kalau kurang?"

"Itu metode primitif, Bu Jum," balas Wiryo, matanya terpaku pada layar. `Bad command or file name`. Sialan. Dia menekan tombol `F3` lalu `Enter` dengan kesal. "Metode saya memastikan konsistensi absolut. Setiap molekul cabai, setiap gram lengkuas, diperhitungkan dalam algoritma pemanasan. Tidak ada 'kira-kira'." Dia melirik disket yang tadi dimasukkannya. Ada sedikit penyok di sudutnya, kenang-kenangan saat dia tak sengaja menjatuhkannya minggu lalu ketika mencoba menyeimbangkan secangkir kopi dan manual *troubleshooting* printer dot matrix. Ah, mungkin tidak apa-apa.

"Tapi kan rasa enak itu soal 'rasa', Pak Wir," ujar Ibu Juminten, nadanya campuran antara geli dan prihatin. "Soal hati. Bukan soal *command prompt*."

"Hati tidak bisa dikuantifikasi, Bu Jum," kata Wiryo tegas. "Tapi waktu pemasakan dan suhu bisa. `LOADHIGH C:\DRIVERS\SPICE_MIXER.SYS`," gumamnya pada layar. `Success.` Ah, akhirnya. "Lihat? Sistem mengerti."

Ibu Juminten hanya menggelengkan kepala sambil tersenyum tipis. "Ya sudah, Pak Wir. Semoga sukses dengan 'kompilasi' rendangnya. Jangan sampai *hang* ya pas dicicipi juri." Dia kembali ke wajannya, meninggalkan Wiryo dalam dunianya yang penuh *beep* dan *byte*.

Wiryo mengabaikan sindiran itu. Dia sibuk menyalin file resep ke *hard drive* kecil PC (kapasitasnya mungkin lebih kecil dari ukuran *cache* sebuah *browser* modern). Setelah beberapa kali mencoba (`Abort, Retry, Fail?`), akhirnya file `RNDG_V4.BAT` berhasil tersalin. Dia menarik napas dalam-dalam, jemarinya melayang di atas keyboard yang menguning. Ini saatnya.

`C:\COOKING> EXECUTE RNDG_V4.BAT /TARGET:COMPETITION /FLAVOR:MAXIMUM_IMPACT /ERRORLEVEL:IGNORE_ALL`

Dia menekan `Enter` dengan mantap. PC berderak sejenak, lalu lampu indikator pada *slow cooker* "Si Lamban" menyala redup. Di layar LCD kecil yang entah bagaimana berhasil dipasang Wiryo di badan *slow cooker* itu, muncul teks hijau: `Initializing Heat Cycle... Parameter Set: 12 Hours, Low Heat. Spice Matrix Loaded.`

Wiryo tersenyum puas. "Sempurna," bisiknya. "Sekarang tinggal menunggu proses kompilasi selesai." Dia tidak menyadari kedipan aneh sesaat pada layar LCD itu, sebuah artefak visual yang tampak seperti karakter `§` sebelum kembali normal. Mungkin hanya *glitch* grafis minor. DOS memang punya keterbatasan dalam hal itu.

## Proses Kompilasi Daging dan Anomali Sistem

Jam-jam berikutnya berlalu dengan lambat, seperti kecepatan *clock* prosesor 386 itu sendiri. Aroma rendang yang kaya mulai memenuhi udara, bercampur dengan bau ozon khas monitor CRT tua dan plastik panas dari casing PC. Wiryo sesekali memeriksa monitor, memastikan tidak ada pesan error kritis. Sejauh ini, semua tampak normal, setidaknya dalam definisi 'normal' menurut Wiryo.

Sekitar jam kelima, keanehan mulai muncul. Biasanya, "Si Lamban" hanya diam membisu saat memasak. Tapi kali ini, terdengar suara *beep* lirih dari dalam panci. Bukan *beep* keras tanda error, tapi *beep* pendek dan teratur, seperti kode Morse yang ragu-ragu.

`Beep... beep... beep...`

Wiryo mendekat, telinganya menempel di tutup kaca *slow cooker*. "Aneh," gumamnya. "Tidak ada perintah `SOUND` dalam *batch file* rendang." Dia memeriksa layar PC. Tidak ada indikasi masalah. `Process Running: 45% Complete.`

Kemudian, layar LCD di "Si Lamban" mulai berkedip lagi. Kali ini lebih lama. Teks `Initializing Heat Cycle...` menghilang, digantikan serangkaian karakter acak: `■□♪§☺☻♥♦♣♠•◘○`. Lalu, muncul pesan yang lebih koheren, meskipun sama sekali tidak relevan:

`Non-System disk or disk error`
`Replace and strike any key when ready`

"Apa-apaan ini?" Wiryo menggaruk kepalanya yang mulai menipis. Dia tidak memasukkan disket apa pun ke *slow cooker*. Bagaimana bisa ada *disk error*? Dia mencoba mengetik perintah `CHKDSK` di PC, tapi tidak ada masalah terdeteksi pada *hard drive* C:.

Kecurigaan mulai merayapinya. Mungkinkah ini sabotase? Ibu Juminten tadi pagi terlihat sedikit... mencurigakan? Tidak, tidak mungkin. Ibu Juminten mungkin menganggapnya aneh, tapi dia orang baik. Virus komputer? Mungkin saja. Dia ingat pernah mengunduh *game* Tetris versi shareware dari BBS lokal bertahun-tahun lalu. Mungkinkah ada *dormant malware* yang aktif karena kombinasi panas dan file `.BAT` rendang?

Dia mulai panik mencari koleksi disket antivirusnya: Norton Antivirus for DOS, McAfee VirusScan, bahkan beberapa utilitas obskur yang namanya sudah dia lupakan. Satu per satu dia coba jalankan di PC 386 itu. Hasilnya nihil. `No Viruses Detected.`

Sementara Wiryo sibuk berjibaku dengan antivirus kuno, "Si Lamban" terus menampilkan pesan-pesan aneh. `Bad sector reading drive MEAT:`, `File allocation table corrupted: SPICES.DAT`, dan yang paling mengganggu: `Abort, Retry, Fail?` muncul setiap kali gelembung santan meletup di permukaan rendang.

Frustrasi, Wiryo memutuskan memanggil bantuan. Dia menelepon satu-satunya toko reparasi komputer di kota yang masih mau melayani "barang antik". Seorang teknisi muda bernama Dito datang, membawa tas laptop ramping dan tatapan bingung.

"Jadi, masalahnya apa, Pak?" tanya Dito, melihat setup aneh di dapur Wiryo.
"Sistem saya... *slow cooker* saya... menampilkan pesan error DOS yang tidak masuk akal!" jelas Wiryo gusar.
Dito mengernyit. "*Slow cooker* pakai DOS? Pak, ini tahun berapa?"
"Jangan meremehkan kekuatan DOS!" bentak Wiryo. "Sekarang, bisakah kamu perbaiki?"
Dito memeriksa PC 386 itu dengan enggan. "Pak, ini... ini museum. Mungkin sebaiknya Bapak beli *smart cooker* baru? Ada aplikasinya di HP, bisa atur suhu dari mana saja."
"Aplikasi? HP?" Wiryo mendengus jijik. "Saya butuh kontrol presisi, bukan mainan! Perbaiki saja ini!"
Setelah setengah jam mencoba memahami logika kabel paralel ke *slow cooker* dan melihat pesan `Divide overflow error` muncul di layar panci, Dito menyerah. "Maaf, Pak. Ini di luar keahlian saya. Mungkin Bapak coba... *reboot* rendangnya?"
Wiryo mengusir Dito dengan gerutuan. Dia sendirian lagi dengan mesinnya yang semakin aneh. Dia melirik disket "BUMBU_RAHASIA_FINAL_REVISI_3_OKFIX.DAT" yang penyok itu. Mungkinkah *file* bumbunya yang rusak? Atau jangan-jangan... kabel daya ke "Si Lamban"? Dia ingat kabel itu sering agak longgar kalau tersenggol. Dia memeriksanya, tampak terpasang kencang. Ah, mungkin hanya paranoia.

## Hari Penghakiman dan Kesalahan Fatal Direktori Akar

Hari kompetisi tiba. Langit cerah, kontras dengan suasana hati Wiryo yang mendung. Dia membawa "Si Lamban" dengan hati-hati ke lapangan RT, lengkap dengan PC 386 dan monitor CRT-nya, menggunakan gerobak dorong. Para peserta lain, dengan panci-panci normal mereka, menatapnya dengan campuran kasihan dan geli. Ibu Juminten memberinya anggukan kecil yang sulit diartikan.

Meja Wiryo tampak seperti pos komando era Perang Dingin di tengah pesta kebun. Kabel-kabel terpasang, PC dinyalakan (setelah beberapa kali percobaan), dan "Si Lamban" kembali menampilkan pesan `Process Running: 98% Complete.` Aroma rendang yang dihasilkan, harus diakui, luar biasa. Kaya, kompleks, dengan sedikit... bau ozon yang samar?

Para juri, dipimpin oleh Pak RT sendiri, seorang pria berperut buncit dengan selera makan legendaris, mulai berkeliling. Mereka mencicipi soto, gulai, opor, dan akhirnya tiba di meja Wiryo.

"Ah, Pak Wiryo! Selalu inovatif," kata Pak RT, matanya menatap curiga pada monitor CRT. "Ini rendang apa... program?"
"Ini adalah puncak sintesis kuliner dan teknologi, Pak RT," jawab Wiryo bangga, meskipun sedikit gugup melihat layar "Si Lamban" mulai berkedip lagi. `WARNING: Low Disk Space on Drive D: (DAGING)`

"Baiklah, mari kita cicipi 'output'-nya," kata salah satu juri, seorang ibu guru yang terkenal kritis.

Saat juri hendak menyendok rendang, Wiryo memutuskan untuk melakukan satu penyesuaian terakhir. Dia ingin memastikan suhu penyajiannya tepat. Dia mengetik perintah cepat di keyboard: `SET TEMP=WARM /FINAL`

Namun, saat dia menekan `Enter`, sikunya tak sengaja menyenggol kabel daya "Si Lamban" yang terhubung ke stop kontak darurat. Kabel itu sedikit kendor. Hanya sepersekian detik, tapi cukup untuk membuat aliran listrik terputus sesaat.

Layar LCD "Si Lamban" mati total. Lalu menyala lagi. Tapi kali ini, pesannya berbeda. Bukan pesan error DOS biasa. Yang muncul adalah:

`KERNEL PANIC: Cannot Compute Hooman Taste Preferences.`
`Attempting to Format Drive C:\COOKING...`
`FORMATTING...`

Mata Wiryo terbelalak ngeri. "TIDAAAAK!" teriaknya, panik mencabut kabel daya sepenuhnya. Tapi terlambat. Terdengar bunyi *klik* keras dari dalam "Si Lamban", diikuti keheningan total.

Para juri menatapnya bingung. Pak RT mencoba menyendok rendang. Teksturnya aneh. Kenyal di satu sisi, tapi lembek seperti bubur di sisi lain. Rasanya... tidak bisa dideskripsikan. Ada jejak rempah yang kuat, tapi juga rasa logam samar dan sesuatu yang mengingatkan pada debu sirkuit terbakar.

"Pak Wiryo," kata Pak RT pelan, meletakkan sendoknya. "Ini... unik. Tapi saya rasa... ada *bug*."

Wiryo terduduk lemas di kursinya. Gagal. Sistemnya gagal total di saat krusial. Bukan karena virus, bukan karena sabotase. Kabel longgar itu, detail kecil yang dia abaikan, menjadi pemicu bencana. Atau mungkin... mungkinkah sistem DOS itu benar-benar... protes? `Cannot Compute Hooman Taste Preferences.` Pesan itu terus terngiang di kepalanya.

Sementara para juri beringsut menjauh, Ibu Juminten mendekat. Dia membawa sepiring kecil gado-gado. "Coba ini, Pak Wir," katanya lembut. "Kadang, yang paling sederhana itu yang paling bisa diandalkan."

Wiryo menatap gado-gado itu, lalu ke "Si Lamban" yang kini bisu dan gelap. Dia mengambil sepotong lontong. Rasanya segar, gurih, familier. Tidak ada parameter, tidak ada algoritma, hanya bumbu kacang yang diulek dengan... hati?

Malam itu, di laboratorium dapurnya, Wiryo menatap bangkai "Si Lamban". Kompetisi dimenangkan oleh Ibu Juminten, tentu saja. Rendang DOS-nya menjadi legenda RT, tapi bukan karena rasanya.

Wiryo menghela napas. Mungkin DOS memang punya keterbatasan untuk urusan perut. Tapi dia belum menyerah. Dia melihat tumpukan disket instalasi Windows 3.1 di sudut mejanya.

"Mungkin," gumamnya pada diri sendiri, "mungkin antarmuka grafis bisa membantu memahami 'preferensi rasa hooman' itu."

Dia mulai membongkar "Si Lamban" lagi. Proyek berikutnya: *Slow Cooker* berbasis Windows, lengkap dengan *mouse ball* tahan panas dan suara startup `Tada.wav` setiap kali mencapai suhu optimal. Dunia kuliner mungkin belum siap, tapi Wiryo Kuncoro selalu selangkah (atau beberapa dekade) di belakang, yang entah bagaimana terasa seperti di depan. Dan narator cerita ini, yang mungkin adalah kucing belang tiga tadi atau mungkin hanya imajinasi Wiryo yang terlalu aktif, tidak yakin apakah ini kemajuan atau hanya jenis kegagalan sistemik yang berbeda. Yang jelas, disket penyok itu masih tergeletak di meja, menyimpan rahasia algoritma bumbu yang mungkin selamanya tak terpecahkan.

---
**Illustration:** "An absurdly complex kitchen scene. An old, beige IBM PC from the 1980s with a green monochrome CRT monitor displaying DOS prompts (`C:\> COOK /T:12h...`) is connected via thick parallel cables to a standard, cheap-looking slow cooker. The slow cooker has a tiny, jury-rigged green LCD screen on its side displaying nonsensical DOS error messages like `Bad command or file name` or `Abort, Retry, Fail?`. Wires are everywhere. Next to this setup, an elderly Indonesian man (Pak Wiryo) with glasses, looking frustrated, is holding a floppy disk labelled 'BUMBU_RAHASIA_V4.DAT'. In the background, visible through a window, a woman (Ibu Juminten) is casually cooking with a traditional wok, looking amused. The overall style is humorous, detailed, slightly chaotic, capturing the clash between ancient tech and cooking."