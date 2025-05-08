# Balada Sinyal Analog di Pulau Digital Ganjil

Pak Joko Purnomo percaya bahwa dunia berjalan di atas baris perintah. Baginya, matahari terbit adalah eksekusi `AUTOEXEC.BAT` alam semesta, dan secangkir kopi paginya adalah hasil dari `KOPI.BAT` yang ia jalankan dengan presisi. Ia adalah penjaga tunggal Mercusuar Tua di Pulau Komputer Tua, sebuah bongkahan karang terpencil yang namanya lebih mirip toko reparasi elektronik daripada fitur geografis. Mercusuar itu sendiri, yang ia panggil Si Mercusuar, bukanlah bangunan biasa. Ia beroperasi menggunakan sistem kustom berbasis DOS, lengkap dengan bunyi *beep* khas saat dinyalakan dan layar monitor CRT raksasa di ruang kontrol yang menampilkan prompt `C:\>` berkedip hijau stabil.

## ## Inisialisasi Rutinitas Harian

Pagi di Pulau Komputer Tua dimulai bukan dengan kokok ayam, melainkan dengan serangkaian bunyi *klik* dan *whirr* dari dalam perut Si Mercusuar saat Pak Joko memulai prosedur `STARTUP.SYS`. Ia duduk di depan konsol utama, sebuah mahakarya improvisasi yang keyboardnya terbuat dari cangkang kerang yang dipoles dan dihubungkan dengan kabel serat optik yang tampak mencurigakan.

"Baiklah, Si Mercusuar," gumam Pak Joko sambil mengetik dengan sepuluh jari yang lincah di atas kerang-kerang itu. "`CHKDSK /F`, mari kita lihat kondisi sektor semalam."

Layar CRT hijau berkedip, menampilkan serangkaian teks yang bergulir cepat. *Memeriksa struktur disk... Volume OK.* Pak Joko mengangguk puas. Tidak ada *bad sector* di memori inti Si Mercusuar pagi ini. Ini pertanda hari yang baik.

Ia lalu menjalankan `LOG_HARIAN.EXE`, sebuah program sederhana yang ia tulis sendiri dalam QBasic bertahun-tahun lalu. Program ini memintanya memasukkan data cuaca, kondisi laut, dan penampakan kapal (jika ada).

`Masukkan kondisi cuaca (CERAH/BERAWAN/HUJAN/BADAI):`
Pak Joko melirik ke luar jendela. Langit biru cerah tanpa awan. Ia mengetik `CERAH`.
`Masukkan kondisi laut (TENANG/BERGELOMBANG/GANAS):`
`TENANG`.
`Jumlah kapal terlihat (0 jika tidak ada):`
`0`.

Program mengeluarkan bunyi *bloop* kecil dan menampilkan pesan: `Data tersimpan ke C:\LOGS\2024\DATA_%DATE%.TXT`. Pak Joko tersenyum. Efisiensi. Itulah kunci menjaga mercusuar, atau setidaknya, mercusuar yang berjalan di atas DOS.

Tugas berikutnya adalah memeriksa lampu utama. Ini bukan sekadar menyalakan saklar. Pak Joko harus menjalankan `LAMPU_DIAG.COM`. Program ini akan memutar lampu 360 derajat, menguji intensitas cahaya, dan memastikan interval kedipan sesuai standar navigasi maritim internasional yang entah bagaimana berhasil diterjemahkan ke dalam logika *interrupt* prosesor 8088 antik di jantung Si Mercusuar.

"Oke, Si Mercusuar, `LAMPU_DIAG.COM /TEST_ROTASI /TEST_KEDIP:INTERVAL=5S`," perintahnya.

Lampu raksasa di puncak menara mulai berputar pelan dengan bunyi *grrrkkk* mekanis yang khas, diselingi kedipan cahaya putih terang. Pak Joko mengamati dari monitor kecil yang menampilkan output video dari kamera yang terpasang di dekat lampu. Semuanya tampak normal. Atau setidaknya, normal menurut standar Pulau Komputer Tua. Kadang-kadang, jika ada sedikit fluktuasi daya, kedipan lampu bisa menampilkan artefak aneh – sekali waktu pernah terlihat pola titik-titik yang mirip logo permainan video klasik era 8-bit. Pak Joko hanya mencatatnya di log sebagai "Anomali Visual Minor, kemungkinan terkait alokasi memori grafis".

## ## Diskursus Diskette dan Kopi Pagi

Setelah rutinitas pagi selesai, tiba waktunya untuk ritual pribadi Pak Joko: membuat kopi. Tentu saja, proses ini pun tidak lepas dari pengaruh DOS. Di dinding dapur kecilnya, tergantung sebuah diagram alir berjudul `KOPI.BAT v2.1 (Optimized)`. Diagram itu merinci setiap langkah, mulai dari `SET KOPI=HITAM`, `SET GULA=1SDK`, hingga `POUR AIR_PANAS TO CANGKIR`.

Sambil menunggu air mendidih di atas kompor gas portabel (satu-satunya teknologi non-DOS di pulau itu, yang sering ia curigai sebagai sumber potensi *system instability*), Pak Joko membersihkan koleksi *floppy disk* 5.25 inci miliknya. Disk-disk ini tersimpan rapi dalam kotak kayu berukir bertuliskan "Arsip Data Kritis". Salah satu disket memiliki label yang ditulis tangan dengan spidol permanen yang hampir luntur: "PROGRAM CADANGAN UTAMA - JANGAN DIFORMAT!". Disket ini terasa lebih berat dan lebih tebal dari yang lain, seolah-olah menyimpan data yang benar-benar padat. Pak Joko meniup debu dari *sleeve*-nya dengan hati-hati. Ini adalah polis asuransinya, cadangan terakhir jika sistem operasi Si Mercusuar mengalami kegagalan katastrofik.

Ia ingat hari ketika ia pertama kali membuat cadangan itu, bertahun-tahun yang lalu, menggunakan perintah `BACKUP C:\*.* A: /S /L:BACKUP.LOG`. Prosesnya memakan waktu hampir delapan jam dan menghasilkan suara *clunk-chunk* yang konstan dari *floppy drive* raksasa yang sekarang sudah menjadi artefak museum di sudut ruang kontrol.

Air mendidih. Pak Joko mengikuti diagram `KOPI.BAT` dengan saksama. Ia menuang air panas ke cangkir berisi bubuk kopi dan gula, mengaduknya tepat 16 kali (sesuai parameter `ADUK_COUNT=16`). Ia menyesap kopinya. `RETURN CODE 0: Success`. Kopi berhasil dieksekusi.

Ia kembali ke ruang kontrol, cangkir di tangan, dan duduk memandangi layar `C:\>_` yang berkedip tenang. Keheningan pulau hanya dipecah oleh debur ombak lembut dan sesekali bunyi *beep* internal dari Si Mercusuar yang sedang melakukan *housekeeping* memorinya sendiri. Ini adalah kehidupan yang ia pilih, sebuah simbiosis aneh antara manusia, mesin kuno, dan isolasi geografis.

Tiba-tiba, seekor burung camar mendarat di jendela ruang kontrol, mematuk-matuk kaca. Pak Joko menoleh.

"Ada apa, `KAMERA_EKSTERNAL_01`?" tanyanya pada burung itu. Burung camar itu memiringkan kepalanya, tampak bingung. "Ah, maaf. Maksudku, ada perlu apa, wahai unggas maritim?"

Burung itu berkoak keras, lalu terbang menjauh.

"Hmm," gumam Pak Joko. "`REQUEST INTERRUPT` yang tidak terduga. Mungkin hanya `NOISE` acak dalam sistem." Ia kembali menatap monitornya, pikirannya sudah kembali ke baris perintah dan struktur direktori.

## ## Awan Menggumpal dan File yang Hilang

Menjelang sore, langit yang tadinya cerah mulai menunjukkan tanda-tanda perubahan. Awan kelabu tebal berkumpul di ufuk barat, bergerak cepat menuju Pulau Komputer Tua. Angin mulai bertiup lebih kencang, membawa aroma garam dan pertanda buruk. Pak Joko memeriksa barometer antik di dinding – jarumnya menukik tajam.

"Sepertinya kita akan kedatangan `BAD_SECTOR.ATMOSFER`," gumamnya pada Si Mercusuar. Ia mengetik `CUACA_UPDATE.EXE`. Program menampilkan peringatan: `ALERT: Tekanan udara turun drastis. Potensi BADAI level 3. Estimasi tiba: 1800 Zulu.`

"Baiklah, Si Mercusuar. Waktunya `PREPARE_STORM.BAT`."

Pak Joko mulai menjalankan serangkaian perintah untuk mengamankan pulau dan mercusuar. Menutup jendela badai (`EXEC SHUTTER_CLOSE`), memeriksa generator cadangan (`TEST GEN_BBM.COM`), dan yang terpenting, memastikan sistem lampu utama siap menghadapi kondisi ekstrem.

Saat itulah masalah dimulai. Ketika ia mencoba menjalankan diagnostik lampu sekali lagi (`LAMPU_DIAG.COM /STRESS_TEST`), layar menampilkan pesan yang paling ia takuti:

`Bad command or file name`

Pak Joko mengerutkan kening. "Tidak mungkin," bisiknya. Ia mencoba lagi. Hasilnya sama. Ia buru-buru mengetik `DIR C:\SYSTEM\`. Daftar file muncul, tapi `LAMPU_DIAG.COM` tidak ada di sana. Juga `LAMPU_CTRL.EXE`, program inti yang mengendalikan rotasi dan kedipan lampu. Hilang. Lenyap begitu saja.

"Bagaimana bisa?" Pak Joko merasakan sedikit kepanikan mulai menjalari perutnya. Ini bukan sekadar file hilang; ini adalah jantung operasional Si Mercusuar. Tanpa program itu, lampu tidak akan bisa berfungsi otomatis.

Ia mencoba mencari di direktori lain. `DIR C:\*.* /S | FIND "LAMPU_"`

`Searching...`

Setelah beberapa saat yang terasa seperti keabadian, hasilnya muncul: `File not found`.

Angin di luar semakin menderu. Tetesan hujan pertama mulai menghantam kaca jendela ruang kontrol. Badai datang lebih cepat dari perkiraan. Dan mercusuarnya lumpuh.

Pak Joko menarik napas dalam-dalam. Tenang. Seperti saat menghadapi *error* `Divide overflow`. Pikirkan langkah-langkahnya.

1.  Coba pulihkan dari *recycle bin*? Tidak, DOS tidak punya konsep itu. File yang dihapus, ya dihapus. Kecuali...
2.  `UNDELETE`? Pak Joko punya utilitas Norton Utilities versi purba di salah satu disketnya. Tapi itu berisiko. Bisa jadi malah merusak struktur disk lebih parah.
3.  Cadangan! Tentu saja. Disket "PROGRAM CADANGAN UTAMA - JANGAN DIFORMAT!". Itu adalah harapan terakhirnya.

Ia bergegas ke kotak kayu arsip, tangannya sedikit gemetar. Ia mengambil disket tebal itu. Debu menempel di permukaannya seperti fosil data. Ia meniupnya lagi, lebih keras kali ini.

Ia kembali ke konsol, membuka slot *drive* A: yang berukuran besar dan berdebu. Dengan hati-hati, ia memasukkan disket itu. Bunyi *klik* saat disket terkunci terasa begitu melegakan sekaligus menakutkan.

Ia mengetik `DIR A:`.

Layar berkedip. *Drive* A: mengeluarkan serangkaian bunyi *clunk... whirr... seek error... clunk*. Pak Joko menahan napas.

`Reading drive A:`
`Abort, Retry, Fail?`

Jantung Pak Joko serasa berhenti. Pesan klasik kegagalan membaca disket.

## ## Badai Perintah dan Pemulihan Sektor Nol

Di luar, badai mengamuk. Angin melolong seperti serigala digital yang marah, dan hujan menghantam mercusuar tanpa ampun. Gelombang besar pecah di bebatuan di bawah, getarannya terasa sampai ke ruang kontrol. Si Mercusuar berderit dan bergoyang sedikit, seolah-olah sedang mengalami *segmentation fault* struktural.

Layar masih menampilkan `Abort, Retry, Fail?`.

Pak Joko menekan 'R' untuk Retry.

*Clunk... whirr... clunk...*

`Abort, Retry, Fail?`

Ia menekan 'R' lagi. Dan lagi. Hasilnya sama. Disket cadangan utama, harapan terakhirnya, tampaknya tidak terbaca. Mungkin sektor boot-nya rusak, atau mungkin data di dalamnya telah terdegradasi selama bertahun-tahun di iklim lembab pulau itu.

"Tidak, tidak, tidak," gumam Pak Joko. Ia tidak bisa menyerah. Kapal-kapal di luar sana mungkin bergantung pada cahaya Si Mercusuar malam ini. Ia harus membuatnya bekerja.

Ia menekan 'F' untuk Fail. Prompt `C:\>` kembali muncul, seolah mengejeknya.

Pikir, Joko, pikir! Apa lagi yang bisa dilakukan? Manual? Tidak mungkin ia bisa memutar lampu seberat itu secara manual sepanjang malam di tengah badai. Ia butuh sistemnya kembali.

Ia teringat sesuatu. Sebuah utilitas tua, sangat tua, yang jarang sekali digunakan. `DEBUG.COM`. Alat *debugger* tingkat rendah yang bisa digunakan untuk memanipulasi sektor disk secara langsung. Berisiko tinggi, tapi mungkin satu-satunya cara.

Ia memuat `DEBUG.COM`. Layar menampilkan tanda hubung `-`, menunggu perintah heksadesimal. Ini adalah wilayah berbahaya, tempat satu kesalahan ketik bisa menghapus seluruh *hard drive*.

Pak Joko mulai mengetik perintah-perintah samar, berdasarkan ingatannya tentang struktur disket DOS dan sedikit keberuntungan.

`-L 100 0 0 1` (Load sector 0 dari drive A: ke memory address 100)

*Drive* A: berbunyi *clunk* sekali. Tidak ada pesan error. Itu pertanda baik.

`-D 100` (Dump memory address 100)

Layar menampilkan serangkaian angka heksadesimal dan karakter ASCII. Sebagian besar tampak seperti sampah data, tapi di antara kekacauan itu, Pak Joko melihat sesuatu yang dikenalnya: `MSDOS... SYS... IO... SYS... COMMAND... COM`. Ini adalah bagian dari *boot sector*! Masih ada di sana, mungkin hanya sedikit rusak.

Dengan jemari yang kini mantap karena adrenalin, Pak Joko mulai 'memperbaiki' *boot sector* secara manual, menggunakan perintah `E` (Enter) untuk mengubah byte-byte data di memori, berdasarkan pengetahuannya tentang bagaimana seharusnya *boot sector* DOS yang sehat terlihat. Ia bekerja seperti seorang ahli bedah mikro yang mengoperasi sirkuit kuno.

Setelah beberapa menit yang menegangkan, ia merasa cukup yakin.

`-W 100 0 0 1` (Write memory address 100 back to sector 0 of drive A:)

*Drive* A: berbunyi *clunk* lagi. Operasi tulis berhasil.

Sekarang saatnya pengujian. Ia keluar dari DEBUG (`-Q`).

Ia mengetik lagi: `DIR A:`

*Drive* A: mulai berputar. *Clunk... whirr... clunk...* Kali ini bunyinya terdengar lebih sehat, lebih teratur.

Dan kemudian... daftar file muncul di layar! `LAMPU_CTRL.EXE`, `LAMPU_DIAG.COM`, `SYSTEM.INI`, dan file-file sistem lainnya. Semuanya ada di sana!

Pak Joko hampir bersorak. Tapi belum waktunya merayakan. Ia harus menyalin file-file penting itu kembali ke *hard drive* C:.

`COPY A:\SYSTEM\*.* C:\SYSTEM\`

Layar menampilkan nama-nama file saat disalin.
`A:\SYSTEM\LAMPU_CTRL.EXE -> C:\SYSTEM\LAMPU_CTRL.EXE`
`A:\SYSTEM\LAMPU_DIAG.COM -> C:\SYSTEM\LAMPU_DIAG.COM`
...dan seterusnya.

`14 file(s) copied.`

Berhasil!

Ia segera menjalankan diagnostik lagi. `LAMPU_DIAG.COM /TEST_ROTASI /TEST_KEDIP:INTERVAL=5S`

Perintah diterima. Lampu raksasa di puncak menara, yang sempat padam total, mulai berputar dan berkedip lagi, cahayanya menembus tirai hujan dan kegelapan badai. Si Mercusuar kembali hidup.

Pak Joko bersandar di kursinya, kelelahan tapi lega. Di luar, badai masih mengamuk, tapi di dalam ruang kontrol, prompt `C:\>` berkedip dengan tenang, seolah tidak terjadi apa-apa. Bagi Si Mercusuar, itu hanyalah *error* yang berhasil diatasi. Bagi Pak Joko, itu adalah kemenangan kecil melawan entropi digital dan amukan alam.

## ## Reboot Sistem dan Secangkir Kopi Kemenangan

Badai akhirnya mereda menjelang fajar. Langit perlahan berubah dari kelabu pekat menjadi ungu pucat, lalu oranye lembut. Laut masih berombak, tetapi amukannya sudah jauh berkurang. Si Mercusuar terus berputar dan berkedip dengan setia sepanjang sisa malam, cahayanya menjadi suar harapan di tengah kegelapan.

Pak Joko tidak tidur sama sekali. Ia terus memantau sistem, sesekali menjalankan `CHKDSK` dan `MEM /C` untuk memastikan tidak ada masalah baru yang muncul. Semuanya stabil. Pemulihan dari disket cadangan tampaknya berhasil sepenuhnya.

Saat matahari pertama mulai mengintip di cakrawala (`EXEC SUNRISE.BAT`, pikir Pak Joko), ia memutuskan sudah waktunya untuk `REBOOT` sistem secara penuh, untuk memastikan semuanya bersih dan segar setelah trauma semalam.

Ia mengetik perintah `SHUTDOWN /R /T 0` (sebuah utilitas kecil yang ia tambahkan sendiri, meniru perintah Windows modern dengan gaya DOS). Layar menjadi gelap, dan Si Mercusuar mengeluarkan bunyi *beep* panjang yang menandakan proses mati. Keheningan total menyelimuti ruang kontrol untuk sesaat, hanya suara ombak yang tersisa.

Kemudian, Pak Joko menekan tombol power utama. Bunyi *beep* pendek khas BIOS terdengar, diikuti suara *whirr* dari *hard drive* yang mulai berputar. Teks putih muncul di layar CRT hijau:

`Starting MS-DOS...`
`HIMEM.SYS loaded.`
`EMM386.EXE loaded.`
`CONFIG.SYS processed.`
`Running AUTOEXEC.BAT...`
`PATH=C:\DOS;C:\SYSTEM;C:\UTILS`
`PROMPT $P$G`
`MOUSE.COM loaded.`
`CHKDSK C: /F`
*(Pemeriksaan disk berjalan cepat, tidak ada error)*
`System Ready.`

`C:\>`

Prompt yang familier itu kembali, stabil dan kokoh. Pak Joko menghela napas lega. Semuanya kembali normal, atau senormal mungkin di Pulau Komputer Tua.

Ia bangkit dan berjalan ke dapur. Kali ini, ia tidak mengikuti diagram `KOPI.BAT` di dinding. Ia hanya membuat kopi sesukanya, menambahkan sedikit lebih banyak gula dari biasanya. Kopi kemenangan.

Sambil menyesap minuman hangat itu, ia kembali ke ruang kontrol dan melihat ke luar jendela. Laut berkilauan di bawah sinar matahari pagi. Pulau itu tampak segar setelah dibasuh badai. Ia melirik ke arah disket cadangan utama yang tergeletak di atas konsol. Mungkin sudah waktunya membuat cadangan baru, pikirnya. Atau mungkin... mungkin sudah waktunya mempertimbangkan *upgrade*. DOS 6.22 menawarkan `DoubleSpace` dan `ScanDisk` yang lebih canggih. Itu bisa jadi proyek yang menarik.

Tapi untuk saat ini, ia puas. Si Mercusuar berfungsi, laut tenang, dan prompt `C:\>` menunggunya. Hari baru telah dimulai di Pulau Komputer Tua, satu baris perintah pada satu waktu.

---
**Illustration:** "A wide-angle shot inside a lighthouse control room. In the center, an old, bulky CRT monitor glows with a green `C:\>` prompt. The keyboard connected to it is absurdly made of polished seashells. An elderly Indonesian man (Pak Joko) in a simple uniform sips coffee, looking relieved but tired. Through the round window behind him, a fierce storm rages outside, waves crashing against the lighthouse base. On the console rests a single, oversized 5.25-inch floppy disk labeled 'PROGRAM CADANGAN UTAMA - JANGAN DIFORMAT!' in faded marker."