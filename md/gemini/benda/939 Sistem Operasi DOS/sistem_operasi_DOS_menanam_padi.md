# Perintah Fatal di Pembarisan Padi

Pak Ngadimin menatap layar hijau-hitam itu dengan tatapan yang sama seperti ia menatap kerbau tetangga yang memutuskan untuk mencoba yoga di atap rumahnya minggu lalu: campuran antara ketidakpercayaan, kebingungan, dan sedikit rasa kasihan. Di tengah hamparan sawah Desa Sukamundur yang subur nan membingungkan, berdiri sebuah tiang bambu reyot yang di puncaknya bertengger monitor CRT gemuk, terhubung dengan kabel-kabel awut-awutan ke sebuah kotak logam berkarat yang katanya adalah masa depan pertanian. Sistem Operasi Tanam Unggul, atau SOTU, demikianlah namanya disebut oleh pemuda berseragam dari Dinas Pertanian Digital Terpadu yang memasangnya tiga pekan lalu dengan senyum yang terlalu lebar dan penjelasan yang terlalu cepat. Bagi Pak Ngadimin, benda itu lebih mirip mesin teka-teki silang yang sengaja dirancang untuk membuatnya merasa bodoh.

## C:\> SAWAH SIAP?

"Jadi," kata Slamet Debugger, pemuda dari dinas itu, saat demonstrasi awal, "Untuk memulai, Bapak cukup ketik `DIR SAWAH`, lalu tekan Enter." Jemarinya menari di atas keyboard yang warnanya entah pudar atau memang sengaja dirancang menyerupai fosil.

Di layar muncul serangkaian teks kriptik:
```
VOLUME IN DRIVE C IS SAWAH_NGADIMIN
VOLUME SERIAL NUMBER IS 4E5A-B0CA

DIRECTORY OF C:\

PADI     <DIR>     04-17-24  8:15a
LUMPUR   <DIR>     04-17-24  8:15a
AIR      <DIR>     04-17-24  8:15a
GULMA    <DIR>     04-17-24  8:16a
HAMA     <DIR>     04-17-24  8:16a
BEBEK    <EXE>     17,888 01-01-80 12:00p
CANGKUL  <COM>        987 03-10-83  4:30p
TRAKTOR  <BAT>         45 11-22-91  1:01p
        8 FILE(S)       18,920 BYTES
        1,024,000 BYTES FREE
```

"Nah, itu dia, Pak," kata Slamet bangga. "Semua aset sawah Bapak sudah terdata."

Pak Ngadimin mengernyit. "Aset? Saya kira ini sawah, Mas. Bukan neraca keuangan perusahaan sabun colek." Ia menunjuk ke baris `BEBEK <EXE>`. "Dan kenapa bebek saya jadi file `.EXE`? Apa dia bisa dieksekusi?"

Slamet tertawa canggung. "Oh, itu hanya metafora sistem, Pak. Maksudnya, bebek adalah 'program' pembasmi hama alami. Bisa dijalankan."

"Dijalankan kemana?" tanya Bu Ngadimin dari belakang, tangannya berkacak pinggang. "Kemarin saya lihat mereka malah lari ke warung Bu Juju, minta diskon kerupuk."

Slamet hanya bisa tersenyum kaku. "Itu... anomali operasional minor, Bu. Mungkin perlu *patch* perilaku unggas."

Sejak saat itu, kehidupan Pak Ngadimin berubah menjadi serangkaian perintah DOS yang membingungkan. Ia harus mengetik `COPY BIBIT.EXE A:\AIR` untuk menyemai benih (yang secara ajaib membuat benih tersebar dari dispenser aneh di sudut sawah), atau `CHKDSK /F GULMA` untuk memerintahkan robot kecil berbentuk kepik mencabuti rumput liar (yang seringkali malah mencabuti padi muda karena bug pada sensor warna). Yang paling aneh adalah perintah `FORMAT C:/LUMPUR`, yang entah bagaimana melibatkan pemanggilan tiga traktor mini berbeda yang berdansa cha-cha di sawah sebelum menyatakan lahan siap tanam.

Di tengah kekacauan digital ini, ada satu hal yang terus mengganggu pikiran Pak Ngadimin. Di laci meja kerjanya, terselip sebuah disket 5.25 inci yang diberikan Mbah Rekso, dukun desa yang memandang SOTU dengan skeptis. Disket itu diberi label tulisan tangan gemetar: `RESEP_RAHASIA_MBAH_REKSO.BAT`. Mbah Rekso hanya berkata, "Kalau mesin kotakmu itu mulai bertingkah seperti kerbau mabuk tuak, coba ini. Tapi jangan tanya isinya apa." Pak Ngadimin belum berani mencobanya. Memikirkan apa yang mungkin dianggap Mbah Rekso sebagai "resep rahasia" dalam format `.BAT` saja sudah cukup membuatnya merinding.

## Kegagalan Eksekusi CANGKUL.COM

Masalah serius pertama muncul saat musim tanam kedua. Pak Ngadimin, setelah berhasil melewati ritual `FORMAT C:/LUMPUR` (yang kali ini traktornya malah melakukan tarian poco-poco), mencoba menyiapkan petak kecil untuk tanaman cabai. Secara naluriah, ia meraih cangkul kesayangannya, Si Blorok, yang telah menemaninya selama tiga dekade.

Namun, sebuah alarm melengking dari speaker SOTU. Di layar tertera: `ACCESS DENIED: Manual override detected. Please use authorized command.`

Pak Ngadimin menghela napas. Ia meletakkan Si Blorok dan kembali ke keyboard. Dengan enggan, ia mengetik: `C:\>CANGKUL`

Layar berkedip sejenak, lalu muncul pesan yang paling ditakutinya:
`Bad command or file name`

Ia mencoba lagi: `C:\>CANGKUL.COM`
Hasilnya sama. Ia mencoba `C:\>RUN CANGKUL`, `C:\>DO CANGKUL`, bahkan `C:\>TOLONG_CANGKUL_DONG.PLIS`. Semuanya gagal. Seolah-olah konsep mencangkul secara digital telah dihapus dari alam semesta SOTU.

"Slamet!" teriak Pak Ngadimin ke interkom darurat yang terpasang di tiang bambu (sebuah inovasi lain dari Dinas Pertanian Digital Terpadu, yang lebih sering digunakan Bu Ngadimin untuk memesan gorengan dari seberang desa).

Setengah jam kemudian, Slamet Debugger tiba dengan sepeda motor bebeknya yang suaranya mirip modem dial-up sekarat. Wajahnya tampak lebih kusut dari biasanya.

"Ada apa, Pak?" tanyanya sambil menyeka keringat dengan sapu tangan bergambar logo Windows 95.

"Ini lho, Mas," keluh Pak Ngadimin. "`CANGKUL.COM`-nya nggak ketemu. Saya mau nyangkul buat nanem cabai, kok malah dibilang `Bad command`?"

Slamet mendekati monitor, matanya menyipit. Ia mengetik beberapa perintah diagnostik yang terlihat seperti mantra dari kitab teknologi kuno. `MEM /C`, `CHKDSK C:`, `ATTRIB -R -H -S CANGKUL.COM`.

"Aneh," gumam Slamet. "File-nya ada, Pak. Ukurannya 987 byte. Tapi sepertinya... korup? Atau mungkin ada konflik *interrupt request* dengan program `BEBEK.EXE`?"

"Konflik sama bebek?" tanya Pak Ngadimin tak percaya. "Memangnya bebek saya minta giliran nyangkul juga?"

"Bukan begitu, Pak," kata Slamet sabar. "Maksud saya, mungkin ada perebutan sumber daya sistem. Bebek kan berjalan di latar belakang untuk memakan keong, mungkin alokasi memorinya bentrok dengan eksekusi `CANGKUL.COM`."

Pak Ngadimin memijat pelipisnya. "Jadi, saya tidak bisa nyangkul karena bebek saya lagi sibuk makan keong di level sistem?"

"Kemungkinan begitu, Pak," jawab Slamet dengan nada serius. "Solusinya, kita bisa coba `Terminate and Stay Resident` program bebeknya sementara, atau... kita bisa coba pakai *driver* cangkul alternatif."

"Driver cangkul?" ulang Pak Ngadimin, merasa kepalanya mulai berasap.

"Iya, Pak. Mungkin *driver* bawaan SOTU tidak kompatibel dengan kondisi tanah Bapak yang unik. Saya ada bawa beberapa *driver* beta di disket," kata Slamet sambil merogoh tasnya dan mengeluarkan sekumpulan disket berwarna-warni. "Ada driver untuk tanah liat, tanah berpasir, tanah yang habis dipakai poco-poco sama traktor..."

Hari itu dihabiskan dengan mencoba berbagai *driver* cangkul. Ada yang membuat tanah malah melompat-lompat kecil, ada yang mengeluarkan suara gamelan setiap kali "mencangkul" udara, dan satu *driver* bahkan menampilkan puisi acak tentang kesepian gagang cangkul di layar. Tidak ada satupun yang benar-benar berhasil membalik tanah.

Bu Ngadimin yang datang membawa makan siang hanya bisa geleng-geleng kepala. "Sudah kubilang, Dimin," katanya sambil meletakkan rantang. "Mending pakai Si Blorok saja. Dia tidak perlu *driver*, cukup dipegang dengan benar."

"Tapi sistemnya melarang, Bu," sahut Slamet. "Bisa kena penalti pengurangan alokasi pupuk digital."

Pak Ngadimin menatap Si Blorok yang bersandar di gubuk dengan sedih, lalu kembali menatap layar SOTU yang kini menampilkan pesan: `Cangkul Driver Not Found. Insert Cangkul Driver Disk and press ANY key.` Rasanya lebih mudah bernegosiasi dengan kerbau yoga daripada dengan mesin ini.

## Bad Sector di Zona Benih

Setelah kegagalan episode cangkul, Pak Ngadimin memutuskan untuk fokus pada tugas utama: menanam padi. Ia memasukkan disket berlabel "BIBIT_UNGGUL_VARIETAS_ROJOLELE_MK_II" ke dalam drive A: yang berbunyi seperti sedang mengunyah kerikil.

Ia mengetik perintah sakral: `COPY BIBIT.EXE A:\AIR`

Biasanya, ini akan memicu dispenser benih di sudut sawah untuk menyebarkan benih secara merata. Namun kali ini, layar hanya menampilkan pesan:

`Error reading drive A:`
`Abort, Retry, Fail?`

Pak Ngadimin menekan 'R' untuk Retry. Bunyi gerusan dari drive A: semakin keras, seperti ada hamster marah yang terjebak di dalamnya. Pesan error yang sama muncul lagi. Ia mencoba 'A' untuk Abort, lalu mencoba mengeluarkan disket. Tapi disket itu macet.

"Nah, kan!" seru Bu Ngadimin dari dapur darurat di pinggir sawah. "Mesinmu makan disket lagi! Itu sudah disket ketiga minggu ini. Lama-lama bangkrut kita beli disket terus!"

Pak Ngadimin mencoba mencongkel disket dengan ujung sabit kecil, sebuah tindakan yang mungkin akan membuat Slamet Debugger terkena serangan jantung jika melihatnya. Tiba-tiba, layar SOTU berkedip liar, menampilkan serangkaian karakter acak sebelum akhirnya stabil pada pesan baru:

`WARNING: Bad Sector Detected in C:\AIR\ZONE_7. Data integrity compromised. Proceed with caution, or run SCANDISK /SURFACE /FIX /PRAY.`

"Bad sector?" gumam Pak Ngadimin. "Di zona benih? Maksudnya apa?"

Ia mencoba menjalankan `SCANDISK` seperti yang disarankan (minus opsi `/PRAY` karena ia tidak yakin sintaksnya benar). Prosesnya berjalan sangat lambat, diiringi bunyi 'bip' menyedihkan setiap beberapa detik. Setelah hampir satu jam, hasilnya muncul:

`ScanDisk found irreparable damage in cluster 666 containing critical planting data. Recommendation: Reformat C:\AIR and start over.`

"Reformat?!" pekik Pak Ngadimin. "Itu kan berarti semua data persiapan air dan nutrisi hilang? Harus mulai dari nol lagi?"

Bu Ngadimin mendekat, membawa segelas teh hangat. "Sudahlah, Pak," katanya menenangkan. "Mungkin ini pertanda. Pertanda kalau kita harus kembali ke cara lama. Pakai perasaan, pakai pengalaman. Bukan pakai kotak berisik ini."

Pak Ngadimin menatap sawahnya yang sebagian sudah tergenang air, siap menerima benih. Lalu ia menatap layar SOTU yang menyarankan pemformatan ulang zona air. Ada rasa lelah yang mendalam merayapinya. Teknologi ini seharusnya mempermudah, bukan menambah keruwetan baru yang bahkan lebih absurd dari masalah pertanian biasa. Ia mulai curiga, jangan-jangan SOTU ini sengaja dirancang oleh pesaingnya di desa sebelah untuk menyabotase panennya. Atau mungkin, ini adalah bentuk humor kosmik yang sangat spesifik dan tidak lucu sama sekali.

## Serangan Bertubi-tubi dari VOLUME GULMA

Masalah tak berhenti sampai di situ. Setelah dengan susah payah berhasil menanam benih (dengan mengakali SOTU menggunakan kombinasi perintah `XCOPY`, `ATTRIB +H`, dan doa tulus yang tidak terdokumentasi), tantangan berikutnya muncul dalam bentuk invasi gulma yang belum pernah terjadi sebelumnya.

Direktori `C:\GULMA` yang biasanya hanya berisi beberapa file `.WEED` minor, kini membengkak ukurannya secara eksponensial setiap hari. Robot kepik pembersih gulma tampak kewalahan. Mereka bergerak panik kesana kemari, seringkali bertabrakan satu sama lain atau terjebak di lumpur, seolah sedang mengalami *kernel panic* massal.

Perintah `CHKDSK /F GULMA` yang biasanya cukup efektif, kini hanya menghasilkan laporan: `Errors found, F parameter not specified. Corrections will not be written to disk.` Padahal Pak Ngadimin yakin sekali sudah mengetik `/F`. Ia bahkan mencoba `/FIX` dan `/RECOVER`, tapi hasilnya nihil. Gulma-gulma itu, yang jenisnya pun tampak asing dan agresif, terus tumbuh subur seolah diberi pupuk langsung dari neraka digital.

"Ini tidak wajar, Dimin," kata Bu Ngadimin suatu sore, menunjuk rumpun gulma ungu berduri yang tumbuh mengelilingi tiang SOTU. "Gulma biasa tidak seperti ini. Warnanya aneh, tumbuhnya cepat sekali, dan baunya... seperti kaos kaki basah yang lupa dicuci."

Pak Ngadimin hanya bisa mengangguk lesu. Ia merasa kalah. SOTU yang seharusnya menjadi solusi, malah terasa seperti sumber masalah baru yang lebih rumit. Ia mencoba mencari solusi di manual SOTU (sebuah buku setebal kamus yang dicetak dengan font Courier New ukuran 8), tapi hanya menemukan bab tentang "Troubleshooting Printer Dot Matrix untuk Laporan Panen" dan "Mengoptimalkan Penggunaan Mouse Serial pada Traktor".

Di tengah keputusasaan itulah, Mbah Rekso muncul kembali. Ia berjalan perlahan di pematang sawah, jubah hitamnya berkibar sedikit tertiup angin sore, kontras dengan layar hijau SOTU yang berkedip-kedip menampilkan pesan error.

"Kudengar," kata Mbah Rekso dengan suara seraknya yang khas, "Mesin pintar itu sedang ngambek?"

Pak Ngadimin menghela napas. "Lebih dari ngambek, Mbah. Ini sudah mirip pemberontakan. Gulmanya sudah seperti mau mengambil alih dunia."

Mbah Rekso tersenyum tipis. Ia melirik ke arah rumpun gulma ungu. "Ah, *Cyperus Erroria*. Gulma jenis baru. Muncul kalau ada ketidakseimbangan energi digital dan energi tanah."

"Energi digital?" ulang Pak Ngadimin bingung.

"Mesinmu itu," Mbah Rekso menunjuk SOTU. "Dia menarik terlalu banyak energi dari tanah, tapi tidak mengembalikannya dengan benar. Keseimbangan terganggu, maka muncullah manifestasi seperti *Cyperus Erroria* ini."

Pak Ngadimin tidak yakin harus percaya atau tidak. Penjelasan Mbah Rekso terdengar sama absurdnya dengan pesan error SOTU.

"Tapi ada cara untuk menyeimbangkannya kembali," lanjut Mbah Rekso. Ia merogoh sakunya dan mengeluarkan disket 5.25 inci yang sudah familiar itu. `RESEP_RAHASIA_MBAH_REKSO.BAT`. "Mungkin sudah saatnya kau mencoba ini, Ngadimin."

Pak Ngadimin ragu. "Tapi... apa isinya, Mbah? Jangan-jangan ini virus yang lebih parah?"

Mbah Rekso terkekeh. "Virus? Tidak, ini lebih kuno dari itu. Anggap saja ini... *patch* spiritual untuk sistem operasimu." Ia meletakkan disket itu di tangan Pak Ngadimin. "Jalankan saja dari prompt A:. Ketik `RESEP`. Selebihnya, biarkan alam yang bekerja."

Dengan penuh keraguan, Pak Ngadimin memegang disket itu. Di satu sisi, ada sistem teknologi canggih (yang gagal total). Di sisi lain, ada disket misterius dari seorang dukun. Pilihannya terasa seperti harus memilih antara tersesat di hutan atau tersesat di labirin kode komputer.

## Misteri Prompt A:\>

Malam itu, di bawah cahaya bulan sabit dan kerlipan ritmis layar SOTU, Pak Ngadimin berdiri sendirian di tengah sawahnya. Suara jangkrik dan katak bercampur dengan dengung samar dari kotak logam SOTU. Ia memegang disket Mbah Rekso di tangannya, terasa ringan namun sarat beban ketidakpastian.

Setelah perdebatan internal yang sengit (yang sebagian besar berisi argumen tentang apakah Mbah Rekso benar-benar tahu cara memformat disket atau hanya menggambarinya dengan spidol), Pak Ngadimin akhirnya membuat keputusan. Toh, situasinya sudah cukup buruk. Apa lagi yang bisa lebih buruk? (Sebuah pertanyaan retoris yang seringkali dijawab alam semesta dengan cara yang paling tidak diharapkan).

Dengan tangan sedikit gemetar, ia memasukkan disket Mbah Rekso ke dalam drive A:. Kali ini, drive itu berputar dengan suara yang anehnya tenang, nyaris tanpa gerusan. Di layar, prompt `C:\>` berkedip menunggu.

Pak Ngadimin mengetik `A:` dan menekan Enter.
Prompt berubah menjadi `A:\>`. Jantungnya berdegup sedikit lebih kencang.

Ia menarik napas dalam-dalam, lalu mengetik perintah seperti yang diinstruksikan Mbah Rekso: `RESEP`
Dan menekan Enter.

Tidak ada yang terjadi selama beberapa detik. Layar tetap menampilkan `A:\>`. Pak Ngadimin mulai berpikir Mbah Rekso hanya mengerjainya. Mungkin disket itu kosong, atau berisi file teks berisi resep gulai bebek Mbah Rekso yang terkenal itu.

Lalu, tiba-tiba, layar menjadi gelap gulita. Hanya kursor putih yang berkedip di sudut kiri atas. Dengung dari kotak SOTU berhenti. Lampu indikator power padam. Seluruh sistem mati total.

"Waduh!" gumam Pak Ngadimin panik. "Malah mati sekarang! Jangan-jangan ini isinya perintah `FORMAT C:` yang disamarkan!"

Ia mencoba menekan beberapa tombol: Ctrl+Alt+Del, Esc, tombol power. Tidak ada respon. SOTU benar-benar mati suri. Di kejauhan, ia bisa mendengar Bu Ngadimin berteriak, "Dimin! Listrik rumah kok ikut mati?!"

Pak Ngadimin menelan ludah. Apakah disket Mbah Rekso tidak hanya mematikan SOTU, tapi juga seluruh jaringan listrik desa? Ini jauh lebih buruk dari yang ia bayangkan. Ia baru saja akan lari tunggang langgang untuk meminta maaf kepada kepala desa (dan mungkin bersembunyi di kandang bebek), ketika sesuatu yang aneh mulai terjadi.

Perlahan, dari dalam tanah di sekitar tiang SOTU, muncul cahaya redup berwarna hijau lembut. Cahaya itu bukan berasal dari layar, tapi dari lumpur itu sendiri. Cahaya itu berdenyut pelan, seperti detak jantung. Dan bersamaan dengan cahaya itu, terdengar suara dengungan rendah yang aneh, bukan suara mesin, tapi lebih mirip paduan suara kuno yang dinyanyikan oleh serangga mikroskopis.

Rumpun-rumpun gulma *Cyperus Erroria* yang tadi berdiri angkuh, kini mulai layu dengan cepat. Duri-durinya melunak, warnanya memudar dari ungu pekat menjadi coklat kusam, dan dalam hitungan menit, mereka ambruk menjadi kompos yang tidak berbau.

Pak Ngadimin berdiri terpaku, mulutnya ternganga. Apa yang baru saja terjadi? Apa isi sebenarnya dari `RESEP_RAHASIA_MBAH_REKSO.BAT` itu?

## Panen yang Tak Terduga

Keesokan paginya, desa Sukamundur terbangun dalam keheningan yang tidak biasa. Tidak ada lagi suara dengung SOTU, tidak ada lagi alarm error yang melengking, bahkan traktor-traktor mini tampak tertidur pulas di garasi mereka. Listrik desa sudah kembali menyala beberapa jam setelah insiden semalam, tanpa penjelasan logis.

Pak Ngadimin, yang tidak tidur semalaman, memeriksa SOTU. Masih mati total. Layarnya hitam pekat. Namun, sawahnya... sawahnya terlihat berbeda. Gulma *Cyperus Erroria* lenyap tak berbekas. Tanaman padi muda tampak lebih hijau, lebih segar, seolah baru saja diberi serum vitamin super. Bahkan lumpurnya terasa lebih... hidup? Sulit dijelaskan.

Slamet Debugger datang tergopoh-gopoh setelah mendapat laporan SOTU mati. Ia mencoba segala cara untuk menghidupkannya kembali: mengganti kabel power, memeriksa sekring, bahkan mencoba melakukan *boot* dari disket darurat berisi MS-DOS 6.22. Nihil.

"Saya tidak mengerti, Pak," kata Slamet putus asa, duduk bersimpuh di sebelah kotak SOTU yang dingin. "Semua parameter normal kemarin. Tidak ada lonjakan listrik, tidak ada laporan *crash*. Sistem ini seolah... menguap begitu saja."

Saat itulah Mbah Rekso muncul lagi, kali ini membawa sekeranjang kecil berisi beberapa batang padi yang sudah menguning keemasan, jauh lebih cepat dari jadwal panen normal.

"Energinya sudah seimbang," kata Mbah Rekso tenang, menyerahkan sebatang padi kepada Pak Ngadimin. "Tanah sudah memproses 'resep' itu."

Pak Ngadimin mengamati bulir padi di tangannya. Terasa berat dan berisi. "Jadi... disket itu, Mbah? Apa isinya?"

Mbah Rekso tersenyum misterius. "Hanya beberapa baris perintah kuno, Ngadimin. Perintah untuk mengingatkan tanah pada ritmenya sendiri. `REM Matikan Mesin Berisik`, `REM Dengarkan Nafas Bumi`, `REM Tumbuh Sesuai Waktu`. Sesuatu seperti itu."

Slamet mengerutkan kening. "Perintah `REM`? Itu kan hanya komentar, Mbah! Tidak dieksekusi oleh sistem!"

"Sistem yang mana, Nak?" tanya Mbah Rekso lembut. "Sistem kotak besimu? Atau sistem alam semesta yang sudah ada jauh sebelum kabel dan disket ditemukan?"

Slamet terdiam, tampak bingung antara logika pemrograman dan logika kosmik yang baru saja didengarnya.

Ternyata, masalah utama bukanlah SOTU yang error atau gulma yang aneh. Masalahnya adalah ketidakcocokan fundamental antara logika biner yang kaku dan ritme organik kehidupan sawah. Disket Mbah Rekso, entah bagaimana, tidak meretas SOTU, melainkan "meretas" realitas itu sendiri, mematikan gangguan digital dan membiarkan alam mengambil alih kembali. *Cyperus Erroria* bukanlah gulma biasa, melainkan manifestasi dari "error" sistemik yang lebih besar, semacam *blue screen of death* versi agrikultural.

Panen musim itu menjadi yang terbaik dalam sejarah Desa Sukamundur. Padinya tumbuh subur, bebas hama (bahkan bebek-bebek tampak lebih fokus makan keong daripada minta diskon kerupuk), dan rasanya luar biasa. Semua tanpa bantuan satu baris kode pun dari SOTU yang kini teronggok bisu di sudut sawah, menjadi monumen absurditas teknologi yang salah tempat.

## Reboot Siklus Tanam

Beberapa bulan kemudian, SOTU masih tetap mati. Dinas Pertanian Digital Terpadu akhirnya menyerah dan mengangkut kembali kotak logam dan monitor CRT itu, meninggalkan tiang bambu reyot sebagai satu-satunya saksi bisu era digital singkat di sawah Pak Ngadimin. Mereka menggumamkan sesuatu tentang "anomali lingkungan tak terduga yang menyebabkan kegagalan sistem total" dan berjanji akan kembali dengan SOTU versi 2.0 yang "lebih tahan terhadap energi tanah". Pak Ngadimin hanya tersenyum sopan dan berharap mereka tidak akan pernah kembali.

Ia kembali menggunakan Si Blorok, cangkul tuanya, yang terasa pas dan nyaman di tangannya. Ia menyemai benih dengan tangannya sendiri, merasakan tekstur tanah dan air. Ia mengamati pertumbuhan padi dengan matanya, bukan melalui direktori file. Bebek-bebeknya kembali menjadi bebek biasa, bukan file `.EXE`.

Namun, sesuatu telah berubah. Meskipun SOTU telah pergi, sawah Pak Ngadimin terasa sedikit berbeda. Kadang-kadang, di malam hari yang cerah, ia bersumpah melihat cahaya hijau lembut berdenyut samar dari dalam lumpur. Dan sesekali, saat angin bertiup melintasi pematang, ia seperti mendengar bisikan perintah-perintah aneh: `GROW /FAST`, `RIPEN /NOW`, `YIELD /MAX`.

Pak Ngadimin tidak tahu pasti apa yang ditinggalkan oleh intervensi Mbah Rekso dan disket misteriusnya. Apakah sawahnya kini memiliki sistem operasinya sendiri? Apakah `RESEP_RAHASIA_MBAH_REKSO.BAT` telah menginstal semacam *firmware* mistis ke dalam tanah? Ia tidak tahu, dan mungkin tidak ingin tahu.

Yang jelas, siklus tanam telah dimulai kembali, dengan perpaduan aneh antara tradisi kuno dan... sesuatu yang lain. Sesuatu yang digital namun organik, logis namun tak terjelaskan. Dan Pak Ngadimin, sang petani, hanya bisa tersenyum sambil terus mencangkul, menerima keabsurdan baru dalam hidupnya sebagai bagian dari rutinitas. Mungkin suatu hari nanti ia akan mencoba mengetik `HELP` di udara kosong di atas sawahnya. Siapa tahu ada yang menjawab.

---
**Illustration:** "An elderly Indonesian farmer in a conical hat, Pak Ngadimin, stands knee-deep in a muddy rice paddy, peering confusedly at a glowing green-on-black DOS command prompt screen mounted precariously on a bamboo pole. The screen displays the error message: 'Bad command or file name: CANGKUL.COM not found'. A curious duck nearby looks quizzically at the screen."