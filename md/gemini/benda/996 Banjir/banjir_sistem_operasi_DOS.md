# Protokol Pemulihan Darurat Partisi Basah

## Direktori Kesialan

Kota Megapolitan Entah Dimana sedang mengalami apa yang oleh para ahli meteorologi disebut sebagai "curah hujan di atas rata-rata yang signifikan secara statistik," yang oleh warga biasa diterjemahkan menjadi "rumahku jadi kolam renang dan ikan mas tetangga menyapaku di ruang tamu." Banjir kali ini bukan sekadar genangan manja; ini adalah jenis banjir yang membuat perahu karet tampak seperti pilihan transportasi yang masuk akal untuk membeli roti, dan membuat tikus-tikus got mulai mempertimbangkan karier di bidang real estate perbukitan.

Di tengah kekacauan basah ini, markas besar Kantor Penanganan Bencana Daerah (KPBD) berdiri—atau lebih tepatnya, tergenang sebagian—sebagai monumen ketidaksesuaian zaman. Gedungnya, sebuah peninggalan arsitektur Brutalisme yang tampaknya dirancang dengan asumsi bahwa beton bisa menahan amukan eksistensial, kini lebih mirip bunker yang kalah taruhan dengan pipa PAM raksasa. Air setinggi mata kaki menggenangi lobi, tempat sebuah poster motivasi bertuliskan "Tetap Kering, Tetap Tenang" kini terkelupas lembap dengan ironi yang menyakitkan.

Di jantung operasional bunker basah ini, di sebuah ruangan yang dulunya mungkin berfungsi sebagai pusat komando tapi kini lebih mirip laboratorium ilmuwan gila yang kehabisan dana penelitian, duduklah Parmin C:>. Nama aslinya mungkin Parmin bin Sastrodimulyo atau semacamnya, tapi tak seorang pun di KPBD yang berani memanggilnya selain "Pak C:>," atau cukup "C:>," sebuah anggukan (yang dipaksakan) pada kecintaannya yang mendalam, fanatik, dan agak mengkhawatirkan pada sistem operasi MS-DOS.

Parmin C:> adalah Kepala Bidang Kesiapsiagaan Bencana Daerah, sebuah jabatan yang menyiratkan kemampuan antisipasi dan perencanaan. Namun, bagi Parmin, kesiapsiagaan berarti memastikan setiap protokol, setiap formulir, setiap perintah, dapat dieksekusi melalui antarmuka baris perintah hitam-putih yang menusuk mata. Saat ini, ia sedang menatap layar monitor CRT hijau fosfor yang berkedip-kedip dengan intensitas seorang filsuf yang merenungkan makna karakter ASCII. Di layar itu terpampang:

`C:\KPBD\BENCANA\BANJIR\AKTUAL>`

Komputer di depannya, sebuah mesin beige kekuningan bernama "SiagaDOS," mengeluarkan suara dengungan rendah yang serak, seolah-olah sedang berjuang melawan radang paru-paru digital. Kabel-kabel menjalar seperti ular logam dari belakangnya, beberapa terendam genangan air keruh di lantai.

"Didit!" suara Parmin memecah keheningan yang hanya diselingi bunyi gemericik air dan dengungan SiagaDOS. "Status report! `DIR /P`!"

Didit Floppy, asisten Parmin yang tampak seperti baru saja diselamatkan dari mesin cuci yang sedang berputar, tergopoh-gopoh mendekat, memegang setumpuk kertas basah dan sebuah disket 5.25 inci berwarna krem kusam dengan label tulisan tangan yang hampir tak terbaca. Nama "Floppy" melekat padanya bukan karena postur tubuhnya yang agak lunglai, tapi karena kebiasaannya—di bawah instruksi Parmin—untuk selalu membawa beberapa disket, seolah-olah dunia digital masih berputar pada poros magnetik fleksibel itu. Disket yang satu ini tampak sangat kuno, bahkan untuk standar Didit.

"Sudah, Pak C:>," sahut Didit, suaranya sedikit bergetar, entah karena dingin atau karena prospek harus menerjemahkan situasi banjir katastrofik menjadi sintaks DOS. "Laporan dari lapangan... uh... banyak. Genangan di Sektor 7 sudah `OVERFLOW`. Tanggul di Sektor 4 memberikan `ERROR: INTEGRITY COMPROMISED`. Komunikasi... `TIMEOUT` di beberapa area."

Parmin mengetukkan jari-jarinya di meja, mengabaikan fakta bahwa meja itu sendiri mulai menyerap air seperti spons raksasa. "Jangan gunakan terminologi awam, Didit! Gunakan kode status standar! `OVERFLOW` itu berapa? `ERROR CODE` tanggul apa? `TIMEOUT` itu `REQUEST TIMED OUT` atau `GENERAL FAILURE READING DRIVE C`?"

"Eh... iya, Pak. Maksud saya... airnya tinggi sekali di Sektor 7, Pak. Setinggi pinggang orang dewasa yang tidak terlalu tinggi. Tanggul Sektor 4... sepertinya mau jebol, Pak. Kode error... mungkin... `0xDEADBEEF`?" Didit mengarang.

Parmin mendengus. "Ngawur. Itu kode hexadesimal, bukan kode status tanggul. Pasti `USER ERROR`. Operator tanggulnya pasti salah ketik perintah `CLOSE_GATE`." Ia kembali menatap layar SiagaDOS. "Baiklah. Inisiasi Protokol Evakuasi Darurat. `COPY EVAC_PLAN.TXT PRN`."

Terdengar suara berderit mengerikan dari sudut ruangan, diikuti serangkaian bunyi `BEEP` marah. Printer dot matrix tua, yang tampak seperti artefak dari museum teknologi yang terlupakan, mencoba mencetak rencana evakuasi, namun kertasnya macet karena lembap.

"Hmm," gumam Parmin. "`PAPER JAM`. Biasa. Coba `MODE LPT1: RETRY=B`."

Didit hanya bisa menghela napas panjang, membayangkan warga Sektor 7 yang menunggu instruksi evakuasi sementara bosnya mencoba men-debug printer antik. Disket 5.25 inci di tangannya terasa semakin aneh. Labelnya, jika dilihat dari dekat, seperti ada gambar... bebek?

## Parameter Tak Terduga dan Saksi Mata yang Meragukan

Telepon di meja Parmin—sebuah model putar berwarna gading yang entah bagaimana masih berfungsi—berdering nyaring. Parmin mengangkatnya dengan gaya seorang operator telepon era Perang Dingin.

"KPBD Command Prompt, Parmin C:> `READY`. Masukkan perintah Anda."

Terdengar suara wanita panik bercampur suara gemericik air dari seberang. "Perintah?! Ini Bu Rumi dari Sektor 7! Rumah saya kemasukan air! Ada... ada benda aneh di luar! Besar sekali!"

Parmin mengernyit. "Deskripsikan 'benda aneh' tersebut dalam parameter yang terukur, Bu. `DIMENSION (L,W,H)`, `COLOR_CODE`, `MOVEMENT_VECTOR`. Apakah mengeluarkan `ERROR_SOUND`?"

"Parameter?! Warnanya... kuning! Besar seperti... seperti traktor tapi lebih... lebih gemuk! Dan bunyinya... Kwek! Kwek! Begitu!" seru Bu Rumi, suaranya naik satu oktaf. "Bergerak ke arah rumah saya! Tolong!"

Parmin terdiam sejenak, memproses informasi. "Kuning. Besar. Bunyi 'Kwek'. Bergerak." Ia menoleh ke Didit. "Didit, `CHKDSK /V` di direktori fauna lokal. Apakah ada entri untuk `BEBEK_RAKSASA_KUNING.EXE`?"

Didit menelan ludah. "Eh, tidak ada, Pak C:>. Database fauna kita terakhir di-update tahun '98. Mungkin... mungkin Bu Rumi salah lihat? Panik karena banjir?"

"Mungkin," Parmin setuju, kembali ke telepon. "Bu Rumi, kemungkinan besar Anda mengalami `VISUAL_GLITCH` akibat stres atau `BUFFER_UNDERRUN` pada sistem persepsi Anda. Menurut `FAUNA.DAT` kami, tidak ada entri untuk entitas yang Anda deskripsikan. Tetap tenang. Tim `RESCUE.BAT` sedang dalam proses `DEPLOYMENT`. Tunggu instruksi `FORMAT`... eh, maksud saya, instruksi evakuasi."

Parmin menutup telepon sebelum Bu Rumi sempat memprotes lebih lanjut tentang bebek kuning raksasa yang kini tampaknya sedang mencoba memakan pot geranimum kesayangannya.

"Saksi tidak bisa diandalkan," gumam Parmin. "Selalu melaporkan `BAD_SECTOR` padahal hanya `CLUSTER` yang hilang. Fokus pada masalah utama: `VOLUME` air yang tidak teralokasi ini."

Ia mengetik dengan cepat di keyboard SiagaDOS yang tombolnya terasa kenyal karena lembap.
`C:\KPBD\BENCANA\BANJIR\AKTUAL> PUMP_CONTROL.EXE /SECTOR:ALL /MODE:MAX_DRAIN /FORCE`

SiagaDOS berderit sejenak, lampu *hard drive*-nya berkedip-kedip lemah, lalu menampilkan pesan:
`Error: Insufficient Memory to perform operation. Required: 640K. Available: 638K.`

Parmin memukul meja (yang kini beriak kecil). "Memori! Selalu masalah memori! Kita butuh `EMM386.EXE` atau setidaknya `HIMEM.SYS` yang lebih baru! Didit, periksa `CONFIG.SYS` dan `AUTOEXEC.BAT`! Mungkin ada `TSR` yang memakan memori!"

Didit, yang lebih khawatir tentang potensi kejutan listrik dari kabel-kabel yang terendam daripada program *Terminate and Stay Resident*, dengan enggan berjongkok di dekat SiagaDOS. Air dingin merembes ke celananya. Saat itulah ia tak sengaja menyenggol tumpukan barang di bawah meja. Disket 5.25 inci berwarna krem itu terlepas dari tangannya dan, dengan presisi balistik yang hanya mungkin terjadi dalam komedi absurd, meluncur mulus masuk ke dalam *floppy drive* 5.25 inci SiagaDOS yang kebetulan terbuka.

Terdengar bunyi klik mekanis, diikuti suara putaran motorik yang aneh dari dalam drive. Layar SiagaDOS tiba-tiba berkedip liar, menampilkan serangkaian karakter acak sebelum akhirnya stabil pada prompt baru:

`A:\> _`

Parmin C:> dan Didit Floppy bertatapan. Drive A: seharusnya kosong.

"Apa yang terjadi?" tanya Parmin, nadanya campuran antara curiga dan sedikit bersemangat, seolah baru saja menemukan *easter egg* di sistem operasinya.

"Saya... saya tidak sengaja menjatuhkan disket tadi, Pak C:>," aku Didit gugup. "Yang labelnya... gambar bebek itu."

Parmin mendekat ke layar. "Disket bebek? `DIR A:`!"

Layar menampilkan isi direktori drive A:
```
 Volume in drive A has no label
 Directory of A:\

DUCKSIM   EXE    78,542 04-01-88  10:00a
QUACK     LIB    32,110 04-01-88  10:01a
POND      CFG     1,024 04-01-88  10:02a
README    TXT       512 04-01-88  10:03a
        4 file(s)    112,188 bytes
                     1,331,200 bytes free
A:\> _
```

"DuckSim?" Parmin membaca. "Simulasi Bebek? Program apa ini?" Ia menatap Didit. "Ini disket dari mana?"

Didit mengangkat bahu. "Saya menemukannya di laci arsip lama berlabel 'Proyek Hobi Dr. Arifin - SANGAT TIDAK RESMI'. Dr. Arifin kan kepala KPBD sebelum Bapak?"

Parmin mengangguk pelan. Dr. Arifin adalah sosok legendaris di KPBD, seorang ilmuwan eksentrik yang pensiun secara misterius setelah insiden "kebocoran data teh manis" tahun 1999. Konon, ia menghabiskan waktu luangnya mengembangkan program-program aneh.

"Simulasi bebek..." gumam Parmin. "Tidak berguna. Kita butuh memori untuk PUMP_CONTROL.EXE! Coba `MEM /C /P` lagi dari C:."

Tapi sebelum Didit bisa mengeluarkan disket itu, SiagaDOS mengeluarkan bunyi `BEEP` keras dan panjang. Di layar muncul pesan baru, kali ini dengan latar belakang kuning cerah yang menyilaukan:

`DUCKSIM.EXE Initializing... Loading QUACK.LIB... Pond Configuration: URBAN_FLOOD.cfg detected. Engaging Autonomous Water Fowl Protocol...`

"Protokol Unggas Air Otonom?" Parmin membaca dengan alis terangkat. "Ini pasti semacam lelucon dari Dr. Arifin."

Namun, di luar jendela KPBD yang berembun, sesuatu yang aneh mulai terjadi. Pompa-pompa air raksasa milik kota, yang biasanya diam seperti monolit logam, mulai bergerak. Pipa-pipa hisapnya yang besar mulai naik turun dengan ritme yang ganjil, sementara badan utamanya berputar perlahan. Dan dari pengeras suara darurat yang terpasang di beberapa pompa (untuk pengumuman, bukan untuk efek suara), terdengar bunyi... "Kwek! Kwek!" yang terdistorsi dan bergema.

## Operasi Bebek Air dan Pemulihan Tak Disengaja

Bu Rumi, yang masih berdiri di genangan air ruang tamunya sambil memegangi gagang telepon yang mati, terbelalak. Bebek kuning raksasa mekanik di luar jendelanya kini tidak hanya satu, tapi ada beberapa, bergerak serempak seperti sedang melakukan koreografi balet air yang canggung namun efisien. Mereka tidak lagi mencoba memakan geranimumnya, melainkan menyedot air banjir dengan kecepatan yang mengagumkan. Bunyi "Kwek! Kwek!" kini terdengar lebih teratur, hampir seperti... perintah?

Di dalam markas KPBD, Parmin C:> menatap layar SiagaDOS dengan campuran horor dan kekaguman.

"Ini... ini tidak mungkin," katanya. "Program simulasi bebek mengendalikan sistem pompa kota?"

Didit, yang kini basah kuyup sampai pinggang karena genangan di ruangan semakin tinggi, menunjuk ke layar. "Lihat, Pak C:>! Ada output log!"

Di layar, teks bergulir cepat:
```
Executing command: DRAIN_SECTOR_7 /AGGRESSIVE_MODE /SOUND:QUACK_LOUD
Water level decreasing at 5000 L/s. Target: DRY_STATE.
Executing command: REPEL_OBSTACLE (TYPE:GERANIUM_POT) /METHOD:AVOIDANCE_MANEUVER
Executing command: COORDINATE_FLOCK PUMP_UNIT_ALPHA to PUMP_UNIT_DELTA
Syncing QUACK sequence... OK.
ERROR: Tanggul Sector 4 Integrity at 5%. Initiating EMERGENCY_BUTTRESSING_SIMULATION... FAILED. Switching to PHYSICAL_REINFORCEMENT_REQUEST (Manual Intervention Required).
```

"Dia tahu tanggulnya mau jebol!" seru Didit. "Dan... dia mencoba meminta bantuan manual?"

Parmin tertegun. Sistem DOS tua yang menjalankan simulasi bebek dari disket tahun '88 kini secara efektif mengelola krisis banjir lebih baik darinya. Ada ironi yang begitu pahit di situ, seperti kopi basi yang diseduh dengan air aki.

"Bagaimana ini bisa terjadi?" gumam Parmin. "Sistem pompa bahkan tidak seharusnya kompatibel dengan..." Ia berhenti, mengingat sesuatu. "Dr. Arifin! Dia pernah merancang 'Adapter Universal Antarmuka Warisan' sebagai proyek sampingan. Katanya untuk menghubungkan pemanggang roti pintarnya ke mainframe... Jangan-jangan dia menghubungkannya ke sistem kontrol pompa sebagai lelucon?"

Tiba-tiba, SiagaDOS mengeluarkan bunyi `BEEP` peringatan yang lebih nyaring. Pesan baru muncul:
`WARNING: CORE_TEMP RISING. SYSTEM OVERLOAD IMMINENT. POSSIBLE MELTDOWN IN T-MINUS 5 MINUTES. ENTER ABORT SEQUENCE OR PREPARE FOR UNEXPECTED AQUATIC MIGRATION.`

"Migrasi akuatik tak terduga?!" pekik Didit. "Apa maksudnya itu?"

"Entahlah! Mungkin pompa-pompa itu akan lepas dan berenang ke laut?" Parmin panik. Ini di luar semua protokol `SYS`, `BAT`, atau `COM` yang pernah ia pelajari. Ia melihat label pada disket yang masih terpasang di drive A:. Selain gambar bebek kartun, ada tulisan tangan kecil di sudut: "`Jika semua gagal, coba: DUCK.EXE /QUACK /RETREAT`".

"Ini gila," gumam Parmin. "Tapi kita tidak punya pilihan." Tangannya gemetar saat mengetik perintah aneh itu di prompt `A:\>`.
`A:\> DUCK.EXE /QUACK /RETREAT`

Ia menekan Enter.

Untuk sesaat, tidak terjadi apa-apa. Kemudian, SiagaDOS mengeluarkan bunyi "Kwek" yang sangat keras dan definitif dari speaker internalnya yang kecil. Di layar, teks bergulir:
`RETREAT command received. Engaging MAXIMUM OVERDRIVE PUMPING sequence. Diverting all non-essential power (including life support simulation) to drainage pumps. Estimated time to SUBSTANTIAL WATER REDUCTION: 15 minutes. QUACK.`

Di seluruh Kota Megapolitan Entah Dimana, pompa-pompa air berbentuk bebek itu tiba-tiba berhenti berputar dan mengeluarkan bunyi "Kwek!" serempak yang memekakkan telinga. Kemudian, dengan raungan mekanis yang dahsyat, mereka mulai menyedot air dengan kekuatan sepuluh kali lipat. Pusaran air kecil terbentuk di sekitar pipa hisap mereka. Level air di jalanan, di rumah Bu Rumi, bahkan di dalam markas KPBD, mulai surut dengan kecepatan yang terlihat oleh mata.

Lima belas menit kemudian, banjir besar itu secara ajaib telah banyak berkurang. Genangan masih ada di sana-sini, tapi jalanan utama sudah bisa dilalui, dan ikan mas tetangga Bu Rumi dengan enggan telah kembali ke kolamnya sendiri. Pompa-pompa bebek kini diam, kembali ke posisi normal mereka, seolah tidak pernah terjadi apa-apa.

Di markas KPBD, air kini hanya setinggi mata kaki lagi. Parmin C:> berdiri tegak, mencoba mengembalikan wibawanya yang basah kuyup. Ia menatap layar SiagaDOS yang kini menampilkan prompt `C:\KPBD\BENCANA\BANJIR\AKTUAL>` lagi, seolah-olah insiden bebek itu hanyalah mimpi demam kolektif.

"Baiklah," kata Parmin, suaranya mantap meskipun sedikit serak. "Seperti yang saya katakan, semua berjalan sesuai `STRATEGY.BAT` yang telah saya siapkan. Fase `RAPID_DRAINAGE` berhasil dieksekusi."

Didit Floppy menatapnya tak percaya, lalu melirik ke disket krem yang masih teronggok di drive A:. Ia diam-diam mengeluarkannya dan menyimpannya di saku kemejanya yang basah. Mungkin program simulasi bebek ini masih punya kegunaan lain. Atau mungkin lebih baik dilupakan selamanya.

Bu Rumi, saat diwawancarai oleh reporter TV lokal beberapa jam kemudian, bersikeras bahwa ia melihat bebek mekanik raksasa menyelamatkan kota. Reporter itu tersenyum maklum, menuliskannya sebagai "efek psikologis pasca-trauma," dan lebih fokus pada pernyataan resmi dari Parmin C:> tentang keberhasilan "protokol respons bencana berbasis logika terstruktur" miliknya.

Tidak ada yang pernah tahu pasti bagaimana sebuah program simulasi bebek tahun 80-an dari disket 5.25 inci bisa mengendalikan infrastruktur kota modern dan menghentikan banjir besar. Mungkin itu bug, mungkin fitur tersembunyi, mungkin hanya kebetulan kosmik yang sangat, sangat aneh. Bagi Parmin C:>, itu adalah bukti lain keunggulan abadi sistem operasi DOS. Bagi Didit Floppy, itu adalah rahasia basah yang tersimpan di sakunya. Dan bagi Kota Megapolitan Entah Dimana, itu adalah hari ketika "Kwek!" menjadi suara harapan.

---
**Illustration:** "An absurdist scene inside a partially flooded, outdated command center. A stern-looking bureaucrat in a soggy uniform (Parmin C:>) is furiously typing on a vintage beige computer (SiagaDOS) with a glowing green screen displaying DOS commands. Cables snake into the murky water on the floor. Through the window, giant, bright yellow, duck-shaped water pumps are operating erratically in the flooded city streets outside, one appearing to 'quack' steam. A younger, bewildered assistant (Didit Floppy) stands nearby, dripping wet and holding a floppy disk with a crude drawing of a duck on its label. The overall mood is a blend of bureaucratic chaos and surreal technological malfunction."