# Perintah Memformat Tumpukan Arang

## Prolog Digital di Pedalaman Analog

Di sudut paling terpencil dari sebuah lembah yang namanya bahkan tidak tercantum di peta paling detail sekalipun—karena petugas pemetaannya menyerah setelah tersesat tiga kali dan memutuskan lembah itu mungkin hanya ilusi optik atau kesalahan birokrasi—tinggallah seorang pria bernama Barnabas "Bar" Kayu. Bar bukanlah pria biasa, setidaknya tidak menurut standar lembah itu, yang umumnya dihuni oleh orang-orang yang menganggap percakapan paling menarik adalah tentang pola cuaca atau konspirasi terbaru mengenai harga pupuk kandang. Bar, sebaliknya, adalah mantan programmer COBOL era mainframe yang pensiun dini setelah insiden Y2K yang melibatkan kalender Aztek digital dan server pizza pesan-antar yang secara keliru mengirimkan 65.536 nanas ke alamatnya.

Pensiun tidak membuat otaknya berhenti bekerja; ia hanya mengalihkannya ke domain yang sama sekali berbeda: kayu bakar. Bukan sekadar mengumpulkan atau membakarnya, oh tidak. Bar mendekati kayu bakar dengan presisi dan metodologi yang sama seperti saat ia men-debug ribuan baris kode COBOL yang ditulis dengan buruk. Baginya, tumpukan kayu di belakang rumahnya bukanlah sekadar tumpukan kayu. Itu adalah *filesystem*. Dan sistem operasi pilihannya? MS-DOS versi 3.3, berjalan di sebuah IBM PC XT antik yang berderit dan memancarkan cahaya hijau fosfor yang menenangkan di sudut gubuknya yang remang-remang.

Setiap pagi, ritualnya dimulai bukan dengan kopi, tetapi dengan mengetik `C:\>CHKDSK /F` di keyboard mekanisnya yang berbunyi seperti hujan batu kecil di atap seng. Tentu saja, perintah itu tidak memeriksa integritas hard drive komputernya (yang kapasitasnya mungkin lebih kecil dari ukuran file *thumbnail* modern), melainkan, menurut logika Bar yang bengkok, memeriksa "integritas struktural" tumpukan kayu bakarnya. Jika ada kayu yang lapuk atau tidak sesuai ukuran, ia akan bergumam tentang "bad sectors" dan menandainya untuk "dihapus" (yang berarti dilempar ke sudut lain halaman).

"Pagi, Bar!" sapa Seruni Serbukgergaji, tetangganya yang namanya didapat bukan karena profesi, melainkan karena kecenderungannya meninggalkan jejak serbuk gergaji halus ke mana pun dia pergi, hasil dari hobi ukiran kayunya yang obsesif (saat ini ia sedang mengerjakan replika skala 1:1 traktor tetangga lainnya, lengkap dengan mesin yang bisa bersuara *'vroom'* jika ditiup dengan benar). "Sudah `DEFRAG` tumpukan pinusmu hari ini?"

Seruni adalah satu-satunya orang di lembah yang mencoba memahami—atau setidaknya mentolerir—keganjilan Bar. Dia telah belajar sedikit terminologi aneh Bar untuk menjaga percakapan tetap mengalir, meskipun sering kali dia merasa seperti mencoba menerjemahkan resep kue dari bahasa alien.

"Belum, Seruni," jawab Bar, matanya masih terpaku pada layar hijau. "Masih menjalankan `SCANDISK` pada sektor Birch. Semalam ada bunyi *'krotok'* mencurigakan. Khawatir ada *cross-linked files* antara cabang utama dan ranting sekunder."

Seruni menghela napas. "Bar, itu mungkin cuma tupai."

"Tupai? Tidak mungkin," bantah Bar. "Tupai tidak menyebabkan fragmentasi data tingkat sektor. Ini pasti *bug* inheren dalam algoritma penumpukan `KAYU_STACKER.BAT` yang ku-modifikasi minggu lalu. Mungkin perlu kembali ke versi sebelumnya." Dia mulai mengetik dengan hiruk pikuk, jemarinya menari di atas tombol-tombol berwarna krem kusam. Di samping monitor, tergeletak sebuah disket floppy 5.25 inci yang sudah usang, labelnya memudar tapi masih terbaca: "RAHASIA_UNGGUL.DAT". Benda itu sudah ada di sana selama bertahun-tahun, sebuah artefak dari masa lalu Bar yang ia anggap sebagai cadangan resep acar neneknya atau semacamnya, tidak pernah benar-benar diperiksa.

## Perintah dari Pusat Pemrosesan Kayu

Kehidupan Bar yang terstruktur secara digital dan analog ini berjalan relatif lancar—jika "lancar" berarti menghabiskan tiga jam untuk memutuskan apakah sepotong kayu Oak lebih cocok diklasifikasikan sebagai `*.LOG` atau `*.WD`—sampai datangnya Surat Edaran Resmi dari Entitas Birokratis Kayu Bakar (EBKB). EBKB adalah lembaga yang keberadaannya selalu diperdebatkan; beberapa orang menganggapnya nyata, yang lain menganggapnya sebagai lelucon rumit yang dibuat oleh petugas pos yang bosan. Namun, surat edaran itu, dicetak pada kertas berwarna kuning pucat yang berbau seperti ozon dan birokrasi, tampak sangat nyata.

Surat itu, ditulis dalam bahasa yang merupakan campuran membingungkan antara jargon hukum, terminologi kehutanan, dan—anehnya—sintaks perintah DOS, menyatakan:

**PERHATIAN WARGA SEKTOR LEMBAH TERLUPAKAN!**
**PERIHAL: Implementasi Mandatori Standar Kayu Bakar KBR-88**

Berdasarkan Dekrit Sub-rutin 7 Ayat 3(b) revisi 4.01a, dengan ini diumumkan bahwa seluruh persediaan kayu bakar domestik (`C:\HOME\*\*.KB`) HARUS diformat ulang ke Standar KBR-88 sebelum siklus musim dingin (`WINTER.EXE`) dimulai.

**Prosedur:**
1.  Akses direktori kayu bakar primer Anda.
2.  Jalankan perintah: `FORMAT C:\KAYU_BAKAR /S:KBR-88 /V:NAMA_WARGA /Q`
3.  Pastikan tidak ada *errorlevel* yang dikembalikan. Kegagalan mematuhi akan mengakibatkan penalti berupa Denda Fragmentasi Spasial dan/atau realokasi *cluster* kayu bakar ke fasilitas penyimpanan pusat.
4.  Inspeksi acak akan dilakukan oleh Unit Verifikasi Lapangan (UVL) EBKB setelah batas waktu.

Tertanda,
**Direktorat Jenderal Optimalisasi Sumber Daya Termal**
*(Sebuah Divisi dari EBKB - Membuat Hidup Lebih Hangat, Secara Prosedural)*

Bar membaca surat itu tiga kali. Matanya melebar karena panik. "Format? Format kayu bakar? Dengan parameter `/S:KBR-88`? Ini... ini belum pernah ada di *manual* DOS mana pun!"

Dia berlari ke komputernya, jari-jarinya gemetar saat mengetik `HELP FORMAT`. Tentu saja, tidak ada opsi `/S:KBR-88`. Dia mencoba mengetikkan perintah persis seperti di surat, mengarahkan *path* ke direktori virtual yang mewakili tumpukan kayunya di halaman belakang.

`C:\KAYU\BIRCH>FORMAT C:\KAYU_BAKAR /S:KBR-88 /V:BAR_KAYU /Q`

Komputer mengeluarkan bunyi *beep* protes yang melengking. Pesan kesalahan muncul di layar hijau: `Bad command or file name`.

"Tentu saja!" seru Bar. "Aku bodoh! Perintah `FORMAT` itu untuk disk, bukan direktori fisik kayu! EBKB ini pasti menggunakan utilitas *proprietary*! Atau mungkin... mungkin ini metafora?"

Seruni, yang datang untuk meminjam gula (dan secara diam-diam memeriksa apakah Bar sudah benar-benar mencoba memformat pohon hidup), menemukan Bar sedang mondar-mandir di depan tumpukan kayunya, memegang disket pembersih *head drive* seolah itu adalah semacam alat diagnostik kayu.

"Ada masalah, Bar?" tanya Seruni hati-hati.

"Masalah besar, Seruni! EBKB ingin aku memformat kayu bakarku ke standar KBR-88! Tapi perintahnya tidak valid! Bagaimana aku bisa memformat sesuatu yang... analog?" Bar menunjuk tumpukan kayu dengan putus asa. "Ini bukan FAT16 atau FAT32! Ini mungkin... FAT-KAYU! Atau NTFS – *New Timber File System*!"

"Bar," kata Seruni pelan, "mungkin 'format' itu maksudnya... menata ulang? Merapikan? Memastikan ukurannya seragam?"

Bar menatap Seruni seolah dia baru saja menyarankan untuk menggunakan mouse sebagai palu. "Seruni, ini EBKB. Mereka tidak menggunakan bahasa kiasan. Mereka menggunakan perintah literal. Jika mereka bilang `FORMAT`, mereka maksud `FORMAT`. Mungkin aku perlu *driver* khusus? `KAYU_FORMAT.SYS`? Atau mungkin firmware tungku ku perlu di-flash?"

Seruni memutuskan lebih mudah meminjam gula dari beruang grizzly daripada melanjutkan percakapan ini. Dia mundur perlahan, meninggalkan Bar dalam pergulatannya dengan krisis birokrasi digital-analog.

## Debugging Dunia Nyata

Hari-hari berikutnya adalah kaleidoskop keputusasaan dan eksperimen absurd. Bar mencoba segala cara untuk "memformat" kayu bakarnya sesuai perintah EBKB. Fokus utamanya adalah pada komputernya, yakin bahwa masalahnya terletak pada ketidakmampuan sistem operasinya untuk berinteraksi dengan dunia fisik kayu bakar.

Pertama, ia mencoba `COPY CON KAYU_BAKAR.FMT`. Dia kemudian membacakan seluruh isi Surat Edaran EBKB ke mikrofon kuno yang terhubung ke *sound card* AdLib komputernya, berharap itu akan menghasilkan file format yang benar. Hasilnya adalah file `.WAV` yang berisi suaranya sendiri yang terdengar panik, diselingi bunyi statik.

Kemudian, ia mencoba pendekatan yang lebih fisik. Dia mengambil spidol permanen dan mulai menulis `0` dan `1` pada setiap potongan kayu, mencoba membuat representasi biner dari struktur direktori yang diinginkannya. Ini memakan waktu dua hari dan menghabiskan tiga spidol sebelum dia menyadari bahwa hujan akan menghapus "data"-nya.

Dia bahkan mencoba menjalankan `CHKDSK /F` langsung pada tumpukan kayu, memegang keyboard di depan tumpukan dan menekan Enter dengan keras. Tidak terjadi apa-apa, kecuali seekor burung pipit yang terkejut menjatuhkan ranting kecil di kepalanya. Bar menganggap ini sebagai pesan kesalahan `Error 23: Data Read Fault`.

Frustrasinya memuncak. Dia mulai menyalahkan virus. "Pasti ada *worm* kayu!" serunya pada Seruni suatu sore. "Sesuatu seperti `TERMITE.EXE` atau `DRYROT.COM` telah mengkorupsi struktur file kayu bakarku! Aku perlu antivirus!" Dia menghabiskan satu hari penuh mencoba mengunduh versi shareware McAfee dari BBS kuno menggunakan modem 2400 baud-nya, sebuah proses yang melibatkan banyak bunyi derit, siulan, dan akhirnya, pesan `NO CARRIER`.

Sementara itu, fokusnya pada solusi berbasis DOS membuatnya benar-benar mengabaikan petunjuk paling jelas: sifat absurd dari perintah EBKB itu sendiri. Dia begitu terjebak dalam mencoba membuat perintah `FORMAT` bekerja sehingga dia tidak pernah mempertanyakan apakah perintah itu memang dimaksudkan secara literal atau apakah EBKB itu sendiri waras. Seruni mencoba beberapa kali lagi untuk menyarankan pendekatan praktis—memotong kayu dengan ukuran sama, menumpuknya dengan rapi—tetapi Bar selalu menepisnya. "Itu hanya menata ulang *cluster*, Seruni! Bukan memformat *filesystem*! Kamu tidak mengerti kompleksitas manajemen data termal!"

Musim dingin semakin dekat. Udara mulai menggigit. Daun-daun berubah warna dari hijau optimis menjadi kuning kecemasan dan akhirnya merah keputusasaan. Bar mulai mempertimbangkan opsi drastis: `FDISK` seluruh halaman belakang rumahnya.

## Pemulihan Data dari Masa Lalu

Tinggal satu minggu sebelum batas waktu EBKB. Bar duduk di depan komputernya, dikelilingi oleh manual DOS, diagram alir flowchart yang digambar tangan tentang struktur kayu bakar, dan cangkir kopi dingin yang isinya sudah mulai menumbuhkan ekosistemnya sendiri. Dia kelelahan, kalah, dan kedinginan. Tumpukan kayu bakarnya masih dalam kondisi "belum terformat", sebuah monumen analog untuk kegagalan digitalnya.

Komputernya, seolah merasakan keputusasaan tuannya, mengeluarkan serangkaian bunyi *beep* aneh—bukan *beep* kesalahan biasa, tapi semacam melodi singkat yang disonan, seperti robot yang mencoba bersenandung lagu sedih. Bar menatap layar hijau. Kursor berkedip-kedip mengejek.

Dalam gerakan putus asa yang lebih didorong oleh kebosanan daripada inspirasi, tangannya tanpa sengaja menyenggol tumpukan barang di samping monitor. Disket floppy 5.25 inci yang berlabel "RAHASIA_UNGGUL.DAT" jatuh ke lantai dengan bunyi *'plop'* yang menyedihkan.

Bar memungutnya. Dia menatap label yang pudar itu. "Rahasia Unggul," gumamnya. "Mungkin... mungkin ini berisi *patch* untuk `FORMAT.COM`? Atau *driver* kayu bakar yang hilang?" Dengan harapan sekecil elektron, dia memasukkan disket itu ke dalam drive A: komputernya yang berderit.

Drive berputar dengan suara kertakan yang mengerikan, seperti penggiling kopi yang sedang memproses kerikil. Lampu drive berkedip-kedip tidak menentu. Selama beberapa saat yang terasa seperti keabadian digital, tidak terjadi apa-apa. Lalu, dengan bunyi *'clunk'* terakhir, teks muncul di layar hijau.

`A:\>TYPE RAHASIA_UNGGUL.DAT`

Di bawah perintah itu, muncul teks sederhana, ditulis dalam gaya yang jelas dan tidak ambigu:

*Halo Cucu Kesayanganku (atau siapa pun yang menemukan disket ini setelah aku lupa di mana menyimpannya),*

*Jika kamu membaca ini, mungkin kamu sedang pusing memikirkan cara menyimpan kayu bakar dengan benar. Entah kenapa, orang-orang zaman sekarang suka membuat hal sederhana jadi rumit. Ingat saja aturan Nenek Buyut Elvira:*

*1.  **Protokol KBR-88 (Kayu Bakar Rapi - versi 88, karena itu tahun aku menulis ini):**
*2.  Potong kayu dengan ukuran yang kurang lebih sama. Jangan terlalu besar, jangan terlalu kecil. Pikirkan ukuran roti tawar.*
*3.  Tumpuk dengan rapi di tempat yang kering dan terkena sinar matahari. Beri sedikit celah udara.*
*4.  Pastikan benar-benar kering sebelum dipakai. Kayu basah itu seperti politisi, banyak asap sedikit panas.*
*5.  Kalau ada petugas aneh datang bertanya (seperti Pak Lurah yang waktu itu terobsesi dengan 'standarisasi jemuran'), cukup tandai tumpukanmu dengan kapur tulis: 'OK'. Mereka suka hal-hal yang terlihat resmi.*

*Itu saja. Tidak perlu komputer canggih atau perintah aneh. Cukup akal sehat dan sedikit kerja keras.*

*Salam hangat,*
*Nenek Buyut Elvira*
*(Pensiunan Penebang Kayu, Programmer Paruh Waktu, dan Juara Lomba Acar Timun tingkat Kecamatan 1979-1985)*

Bar terdiam. Dia membaca teks itu lagi. Dan lagi. Nenek Buyut Elvira? Programmer paruh waktu? Standar KBR-88 adalah... instruksi menumpuk kayu yang normal? Ditulis oleh nenek buyutnya di tahun 1988?

Sebuah kesadaran yang lambat dan menyakitkan mulai merambat di benaknya. EBKB, dengan segala jargon DOS dan birokrasinya, kemungkinan besar hanyalah lembaga yang menemukan catatan lama Nenek Elvira (mungkin di arsip balai desa yang berdebu), salah mengartikannya sebagai dokumen teknis, dan kemudian mengubahnya menjadi peraturan resmi yang absurd tanpa memahami artinya sama sekali. Perintah `FORMAT C:\KAYU_BAKAR /S:KBR-88` hanyalah interpretasi birokratis yang kaku dari instruksi sederhana untuk "menata ulang sesuai standar KBR-88".

## Eksekusi Perintah Analog

Dengan perasaan campur aduk antara lega, malu, dan sedikit kesal karena nenek buyutnya ternyata lebih logis darinya, Bar bangkit. Dia berjalan ke halaman belakang, mengabaikan komputernya untuk pertama kali dalam seminggu. Dia mengambil kapak (yang tidak perlu `CHKDSK`), gergaji, dan sebatang kapur tulis yang ditemukannya di laci meja tua.

Dia mulai bekerja, mengikuti instruksi Nenek Elvira dari disket warisan itu. Dia memotong kayu dengan ukuran seragam. Dia menumpuknya dengan rapi, memberi celah udara. Dia memastikan tumpukan itu berada di tempat yang terkena sinar matahari sore. Prosesnya memakan waktu beberapa jam, tetapi terasa jauh lebih memuaskan daripada mengetik perintah yang sia-sia.

Ketika tumpukan kayu itu berdiri tegak dan rapi, tampak kokoh dan siap menghadapi musim dingin, Bar mengambil kapur tulis. Dengan sedikit ragu, dia menulis besar-besar di kayu paling atas: "OK".

Tepat saat dia selesai, sebuah kendaraan listrik yang aneh, berbentuk seperti disket raksasa berwarna abu-abu, berhenti tanpa suara di depan rumahnya. Pintu sampingnya terbuka dengan desisan hidrolik, dan keluarlah sesosok makhluk—atau mungkin orang yang mengenakan seragam yang sangat kaku—berpakaian abu-abu dari kepala sampai kaki. Wajahnya tersembunyi di balik visor gelap, dan di tangannya ia membawa sebuah *clipboard* digital yang tebal.

"Inspeksi EBKB. Unit Verifikasi Lapangan 7," kata sosok itu dengan suara monoton yang terdengar seperti disintesis melalui speaker telepon rusak. "Verifikasi kepatuhan Standar KBR-88."

Sosok itu berjalan lurus ke tumpukan kayu bakar, tanpa melirik Bar. Ia mengarahkan *clipboard*-nya ke tumpukan kayu. *Clipboard* itu mengeluarkan serangkaian bunyi *bip* dan *boop*, diikuti suara melengking seperti modem *dial-up* yang sedang berjabat tangan digital.

Setelah beberapa saat, suara monoton itu berkata, "Verifikasi `CHKDSK` kayu bakar sukses. Integritas data: 100%. Tidak ada *bad sectors* terdeteksi. Atribut `READ-ONLY` tidak disetel. Status kepatuhan: `OK`."

Sosok itu mengetik sesuatu di *clipboard*-nya (yang kembali mengeluarkan suara modem), berbalik, masuk kembali ke kendaraan disketnya, dan melaju pergi tanpa sepatah kata pun.

Bar berdiri terpaku, menatap tumpukan kayu bertuliskan "OK". Di kejauhan, dia bisa mendengar Seruni tertawa terbahak-bahak dari balik pagarnya.

## Epilog: Menunggu GUI Kayu Bakar

Malam itu, Bar duduk di depan tungku apinya, menikmati kehangatan dari kayu bakar yang "terformat" dengan benar. Api berderak riang, sebuah kontras yang menyenangkan dari bunyi *beep* dan *kertak* komputernya.

Namun, kebiasaan lama sulit hilang. Sebelum tidur, dia kembali ke komputernya. Dia membuka editor teks sederhana dan mulai mengetik di file `LOG_KAYU.TXT`.

`LOG ENTRI 278: Siklus Musim Dingin Awal.`
`Status Sistem: Stabil.`
`Update KBR-88 berhasil diimplementasikan melalui protokol warisan berbasis floppy disk (Sumber: Nenek Buyut Elvira). Efisiensi termal meningkat secara signifikan.`
`Inspeksi EBKB: Lulus tanpa errorlevel.`
`Catatan: Perlu investigasi lebih lanjut mengenai asal-usul dan kompetensi teknis EBKB. Kemungkinan besar menjalankan kernel yang sudah usang atau salah konfigurasi PATH.`
`Rencana Masa Depan: Pertimbangkan migrasi dari antarmuka baris perintah (CLI) untuk manajemen kayu bakar. Mungkin mengeksplorasi potensi antarmuka pengguna grafis (GUI)? Windows 3.1 tampak menjanjikan untuk visualisasi tumpukan kayu. Perlu riset kompabilitas driver kapak.`

Dia menyimpan file itu, mematikan komputer dengan bunyi *'thunk'* yang memuaskan, dan menatap keluar jendela ke arah tumpukan kayu bakarnya yang kini damai dan teratur. Mungkin, pikirnya, ada sedikit kebijaksanaan dalam metode analog kuno. Tapi GUI untuk kayu bakar... itu pasti akan revolusioner.

---
**Illustration:** "An old, eccentric man in flannel shirt (Bar Kayu) stands confused in front of a large, neat pile of firewood. He is holding a dusty 5.25-inch floppy disk labeled 'RAHASIA_UNGGUL.DAT' and looking at it quizzically. Next to the firewood pile is an ancient, green-screen IBM PC XT computer displaying simple text instructions. In the background, a bizarre, grey, floppy-disk-shaped electric vehicle is silently driving away, leaving faint tire tracks. The scene has a slightly absurd, humorous, and rustic feel."