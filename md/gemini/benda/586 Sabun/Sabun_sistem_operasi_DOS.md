# Operasi Sabun Mandi Batangan Perintah Dasar

## Awal Mula Malapetaka Higienis

Bambang "Bengbeng" Sutisna menatap layar monitor CRT-nya yang berdengung pelan dengan tatapan nanar. Di layar itu, berkedip-kedip kursor hijau fosfor khas MS-DOS versi 3.3, sebuah relik teknologi yang seharusnya sudah lama menghuni museum atau, paling tidak, gudang barang bekas kantor ayahnya. Namun, di sini, di jantung perusahaan yang menamakan dirinya "Higienika Prima Solusi TeknoLogika Terpadu™"—sebuah nama yang terdengar seperti hasil lemparan dadu acak berisi kata-kata bisnis—DOS bukan sekadar kenangan, melainkan masa depan. Masa depan kebersihan pribadi, tepatnya.

"Jadi, biar saya luruskan," ujar Bambang, memijat pelipisnya yang mulai berdenyut. Ia sedang berada dalam rapat mendadak yang diadakan oleh Pak Galih Gumilar, CEO sekaligus Visioner Utama (gelar yang ia ciptakan sendiri) perusahaan tersebut. Ruangan rapat itu sendiri adalah sebuah studi kasus dalam optimisme yang salah tempat, dengan dinding berwarna oranye menyala dan poster-poster motivasi bergambar elang terbang di atas kutipan-kutipan ambigu. "Anda ingin saya... memasang sistem operasi DOS... ke dalam... sabun mandi batangan?"

Pak Galih, seorang pria tambun dengan kemeja yang selalu tampak satu ukuran terlalu kecil dan antusiasme yang berlebihan untuk hal-hal yang jelas-jelas tidak masuk akal, mengangguk penuh semangat. "Tepat sekali, Bambang! Bukan sembarang DOS, tapi versi *custom* kita! SabunOS 1.0! Ini revolusioner! Bayangkan sebuah dunia di mana pengalaman mandimu sepenuhnya *interaktif* dan *dapat dikonfigurasi*!"

Bambang mencoba membayangkannya. Ia membayangkan berdiri di bawah pancuran air, menggigil kedinginan, sambil mengetik `FORMAT C: /SCRUB /ALL` pada permukaan sabun yang licin, hanya untuk mendapatkan pesan galat `Bad command or filename` diikuti semburan busa yang tidak terkendali ke matanya. "Pak," katanya hati-hati, "dengan segala hormat, sabun itu benda padat. Licin. Basah. Biasanya tidak punya port serial, apalagi *motherboard*. Dan DOS... yah, DOS itu dirancang untuk komputer beige besar yang bunyinya seperti traktor kecil saat dinyalakan, bukan untuk..." Ia melambaikan tangannya ke arah prototipe SabunOS yang tergeletak menyedihkan di tengah meja rapat – sebongkah sabun lavender berwarna ungu pucat dengan sebuah *chip* kecil tertanam canggung di salah satu sisinya, dihubungkan oleh kabel pipih tipis ke sebuah kotak plastik berisi... entah apa. Mungkin hamster yang berlari di roda untuk menghasilkan daya.

"Ah, detail teknis!" Pak Galih mengibaskan tangannya seolah mengusir lalat imajiner bernama 'kenyataan'. "Itu tugasmu, Bambang! Tim perangkat keras sudah—yah, mereka *sedang*—mengerjakan miniaturisasinya. Tugasmu adalah memastikan *pengalaman pengguna*-nya mulus! Kita ingin perintah seperti `LATHER.BAT`, `RINSE /QUICK`, `CHECKDISK /SKIN_CONDITION`!"

Dewi Laksmi, Kepala Pemasaran yang selalu tampak lelah namun gigih, menyela dengan senyum yang dipaksakan. "Dan dari segi pemasaran, Pak Galih, ini *brilian*! Tagline kita: 'SabunOS: Mandi Cerdas di Era Digital!' atau 'Bersihkan Diri Anda, Byte demi Byte!' atau 'Jangan Hanya Mandi, Lakukan Booting!'" Antusiasmenya terdengar sama meyakinkannya seperti iklan obat penumbuh rambut yang dibintangi pria botak.

Bambang menghela napas panjang. Ia teringat pada tumpukan disket 5.25 inci berwarna krem kusam di mejanya – sumbangan dari departemen IT yang mengira ia sedang mengerjakan proyek restorasi komputer antik, bukan... ini. Salah satu tumpukan disket itu, merk "Cap Tupai Terbang Murah Meriah", terkenal sangat tidak stabil. Ia pernah kehilangan kode berharga seminggu hanya karena bersin terlalu dekat dengan drive-nya. Ia punya firasat buruk bahwa disket-disket inilah yang akan menjadi wadah bagi kode SabunOS yang terkutuk ini.

"Baiklah, Pak," kata Bambang pasrah. Gaji bulan ini belum masuk, dan ia punya cicilan kulkas pintar yang ironisnya jauh lebih berguna daripada sabun pintar ini. "Saya akan coba. Tapi jangan salahkan saya jika suatu hari nanti sabun ini malah menampilkan puisi Vogon di ubin kamar mandi atau meminta *password* administrator hanya untuk menghasilkan busa."

Pak Galih tertawa terbahak-bahak. "Itu semangatnya, Bambang! Inovasi! Disrupsi! Sinergi! Sekarang, kembali bekerja! Kita punya target rilis kuartal depan!"

Bambang berjalan gontai kembali ke kubikelnya, melewati poster "Berpikir di Luar Kotak Sabun!" yang baru dipasang di lorong. Ia duduk di depan monitor CRT-nya, memasukkan salah satu disket Cap Tupai Terbang ke dalam drive eksternal antik yang terhubung ke komputernya melalui serangkaian adaptor yang meragukan. Layar menyala, menampilkan prompt `A:\>`. Bambang mengetik: `COPY CON LATHER.BAT`. Enter. `ECHO Memulai Proses Pembusaan... Sabar, ya?`. Enter. `REM Semoga berhasil. Anda akan membutuhkannya.`. Enter. `^Z`. Enter. `1 file(s) copied.`

Revolusi kebersihan telah dimulai. Dan rasanya sangat, sangat salah.

## Debugging Busa dan Perintah yang Hilang

Minggu-minggu berikutnya adalah kabut asap kafein, dengungan monitor CRT, dan aroma samar lavender bercampur ozon dari komponen elektronik yang bekerja terlalu keras. Bambang menghabiskan hari-harinya mencoba menerjemahkan visi absurd Pak Galih menjadi baris-baris kode assembly dan batch file yang bahkan lebih absurd.

Masalah pertama adalah *input*. Bagaimana pengguna memasukkan perintah ke sabun? Tim perangkat keras, setelah banyak perdebatan sengit yang melibatkan kata-kata seperti "piezoelektrik", "sensor kapasitif mini", dan "mungkin kita tempel saja keyboard kecil?", akhirnya memutuskan solusi yang paling murah dan paling tidak praktis: serangkaian tonjolan kecil di permukaan sabun yang berfungsi sebagai tombol. Ada tombol 'Enter', tombol 'Spasi', tombol panah (yang licinnya minta ampun), dan beberapa tombol fungsi yang belum ditentukan tujuannya. Mengetik `DIR` saja membutuhkan konsentrasi seorang biksu Shaolin dan kelincahan jari seorang pemain harpa profesional di tengah badai sabun.

"Bagaimana kalau kita pakai pengenalan suara?" usul Bambang dalam rapat mingguan, lebih karena putus asa daripada keyakinan.

"Terlalu mahal!" sergah Pak Galih. "Lagipula, bagaimana membedakan antara perintah 'RINSE' dengan suara air pancuran? Atau teriakan panik saat sabunnya jatuh dan hampir mematahkan jari kaki? Tidak, tidak, tombol fisik ini elegan! Minimalis! Retro!"

Dewi Laksmi menambahkan, "Dan kita bisa menjualnya sebagai fitur keamanan! 'SabunOS: Hanya Anda yang Tahu Kombinasi Tombol Rahasia untuk Mandi Sempurna!'" Ia tampak semakin kurus setiap minggunya.

Masalah kedua adalah *output*. Layar LCD kecil? Terlalu boros daya. Proyektor mini? Akan berkabut dalam lima detik. Akhirnya, diputuskan bahwa SabunOS akan berkomunikasi melalui serangkaian kedipan lampu LED berwarna (merah untuk error, hijau untuk OK, biru untuk... sedang berpikir?) dan sebuah *speaker* piezoelektrik mungil yang hanya bisa menghasilkan bunyi 'bip' monoton.

"Jadi," Bambang mencoba mengkonfirmasi, "jika saya salah ketik perintah, sabun ini akan... berkedip merah dan berbunyi 'bip'?"

"Tepat!" sahut Pak Galih bangga. "Intuitif, kan?"

"Sangat," gumam Bambang, membayangkan ribuan pengguna frustrasi melempar sabun pintar mereka ke dinding kamar mandi setelah mendengar bunyi 'bip' kesepuluh kalinya hanya karena mencoba memeriksa sisa masa pakai sabun (`CHKDSK /SOAP_LIFE` - perintah yang ternyata sangat sulit diimplementasikan karena DOS tidak punya konsep 'keausan fisik akibat gesekan').

Implementasi fitur adalah mimpi buruk tersendiri. Perintah `LATHER.BAT` seringkali menghasilkan busa dalam jumlah yang tidak proporsional – kadang hanya setitik kecil, kadang seperti ledakan pabrik deterjen. Perintah `RINSE /QUICK` kadang berfungsi, kadang malah mengaktifkan mode `DEFRAG` (sisa kode dari eksperimen sebelumnya yang lupa dihapus), menyebabkan sabun bergetar hebat selama lima menit sebelum akhirnya berhenti tanpa membilas apa pun.

Yang paling aneh adalah perintah `MEM /C`, yang seharusnya menampilkan status memori SabunOS (yang konyolnya hanya 64KB). Alih-alih menampilkan angka, perintah ini kadang-kadang menyebabkan speaker piezoelektrik mengeluarkan serangkaian bunyi 'bip' panjang dan pendek yang tidak beraturan. Bambang awalnya mengira itu bug biasa, produk sampingan dari kode yang ditulis di atas disket Cap Tupai Terbang yang terkenal rewel itu. Ia mencatatnya sebagai "bug minor: bunyi bip aneh saat cek memori" dan melanjutkan ke masalah berikutnya yang lebih mendesak (seperti mencegah sabun melakukan `FORMAT C:` secara acak saat terkena air panas). Ia menyimpan salinan kode sumbernya – termasuk file batch aneh dan beberapa driver perangkat keras eksperimental – di salah satu disket Cap Tupai Terbang yang paling mencurigakan, yang ia beri label "KODE FINAL?? JANGAN SENTUH KECUALI KEBAKARAN".

Sementara itu, Dewi Laksmi bekerja keras memutarbalikkan setiap kegagalan menjadi fitur. `LATHER.BAT` yang tidak konsisten? "Fitur 'Kejutan Busa Dinamis'! Setiap mandi adalah petualangan!" Sabun bergetar saat `DEFRAG`? "'Mode Pijat Relaksasi Terintegrasi'! Membersihkan sekaligus memanjakan!" Bunyi 'bip' aneh dari `MEM /C`? "Notifikasi sistem personal! Hanya SabunOS Anda yang punya suara unik!" Kampanye pemasarannya menjadi semakin liar dan semakin jauh dari kenyataan.

Pak Galih, tentu saja, menyukai semuanya. "Brilian, Dewi! Kita tidak menjual sabun, kita menjual *pengalaman*! Pengalaman mandi interaktif yang penuh kejutan!"

Bambang hanya bisa menggelengkan kepala dan kembali ke editor teksnya, mencoba mencari tahu mengapa perintah `TREE` sekarang menyebabkan LED sabun berkedip dalam pola yang samar-samar menyerupai konstelasi Ursa Minor. Ia mulai curiga bahwa disket Cap Tupai Terbang itu bukan hanya tidak stabil, tapi mungkin juga sedikit... terkutuk.

## Peluncuran Akbar dan Sabun yang Berbicara Morse

Hari peluncuran SabunOS 1.0 tiba dengan segala kemegahan yang tidak pantas diterimanya. Higienika Prima Solusi TeknoLogika Terpadu™ menyewa sebuah aula hotel bintang lima, lengkap dengan panggung berkilauan, lampu sorot, dan *banner* raksasa bertuliskan "MASA DEPAN KEBERSIHAN ADA DI TANGAN ANDA (DAN MEMBUTUHKAN PERINTAH)".

Pak Galih, dengan kemeja oranye terangnya yang paling mencolok, berdiri di podium, bermandikan cahaya. "Para hadirin, inovator, disrupsiologis, dan penggemar kebersihan sekalian!" serunya ke kerumunan wartawan teknologi yang tampak bingung dan beberapa *influencer* gaya hidup yang jelas dibayar untuk hadir. "Hari ini, kita tidak hanya meluncurkan produk. Kita meluncurkan sebuah *paradigma baru*! Kita mendefinisikan ulang hubungan fundamental antara manusia dan... sabun!"

Di belakang panggung, Bambang mengawasi monitor diagnostik dengan gugup. Prototipe SabunOS edisi peluncuran – yang kini terbungkus casing akrilik transparan agar jeroan elektroniknya terlihat (keputusan desain yang dipertanyakan) – diletakkan di sebuah dudukan beludru di tengah panggung.

"Ingat, Bambang," bisik Dewi Laksmi di sebelahnya, tangannya mencengkeram *clipboard* dengan erat. "Demonstrasinya harus sempurna. `LATHER.BAT` dulu, lalu `RINSE /QUICK`. Jangan coba-coba perintah eksperimental itu."

"Perintah apa?" tanya Bambang linglung, matanya terpaku pada baris-baris teks hijau yang bergulir di monitor diagnostik.

"Yang itu... `MEM /C` atau apalah yang mengeluarkan bunyi aneh itu. Terlalu berisiko."

Di panggung, Pak Galih memberi isyarat. Saatnya demonstrasi. Seorang asisten berjas putih (yang terlihat seperti baru saja ditarik dari laboratorium kimia SMA terdekat) mendekati sabun dengan hati-hati, seolah-olah itu adalah artefak alien yang mudah meledak.

"Sekarang, saksikan!" seru Pak Galih. "Keajaiban SabunOS beraksi!"

Sang asisten, dengan jari gemetar, mulai menekan tonjolan-tonjolan perintah di permukaan sabun. `L... A... T... H... E... R... . ... B... A... T... ENTER`.

Sabun itu diam sejenak. LED hijaunya berkedip ragu. Lalu, dengan suara *plop* yang menyedihkan, ia mengeluarkan gumpalan busa seukuran kelereng. Penonton terdiam.

Pak Galih berusaha menyelamatkan situasi. "Ah! Mode 'Hemat Busa'! Sangat efisien! Ramah lingkungan!"

Asisten itu, kini berkeringat deras di bawah lampu sorot, mencoba lagi. `R... I... N... S... E... /... Q... U... I... C... K... ENTER`.

Sabun itu kembali diam. Lalu LED-nya mulai berkedip-kedip liar – merah, biru, hijau, ungu (warna yang bahkan tidak Bambang program) – dan *speaker* piezoelektriknya mulai mengeluarkan serangkaian bunyi 'bip' panjang dan pendek yang cepat dan panik. Bip... bip bip bip... bip bip... bip... bip bip bip...

"Apa itu?" bisik Dewi, pucat.

Bambang mengerutkan kening. Pola itu... terasa familiar. Ia pernah mendengarnya di suatu tempat. Bukan, bukan dari bug `MEM /C` biasa. Ini berbeda. Lebih terstruktur. Ia mengeluarkan ponselnya, membuka aplikasi penerjemah Morse yang ia unduh iseng beberapa bulan lalu. Ia arahkan mikrofon ponsel ke arah panggung.

Di layar ponselnya, huruf-huruf mulai muncul: `S... O... S... B... A... N... T... U... T... E... R... J... E... B... A... K... D... I... D... I... S... K... E... T... T... U... P... A... I...`

"Astaga," gumam Bambang. "Sabunnya mengirim pesan SOS."

Di panggung, Pak Galih masih mencoba bersikap positif. "Lihat! Komunikasi multi-modal! Cahaya dan suara! Sabun ini benar-benar hidup!"

Tiba-tiba, sabun itu berhenti berbunyi bip. LED-nya menyala merah solid. Lalu, dengan suara *zzzt* yang mengkhawatirkan, sebuah percikan kecil muncul dari chip di sisinya. Asap tipis berbau ozon dan lavender hangus mulai mengepul.

Penonton mulai berbisik-bisik dan mengeluarkan ponsel mereka untuk merekam. Asisten berjas putih mundur perlahan. Pak Galih membeku di podium, senyumnya luntur.

"Eh," kata Bambang kepada Dewi. "Saya rasa ini masuk kategori 'malfungsi spektakuler'."

Pesan Morse tadi... terjebak di disket Tupai? Disket Cap Tupai Terbang Murah Meriah yang ia gunakan untuk menyimpan kode SabunOS? Disket yang ia beri label "JANGAN SENTUH KECUALI KEBAKARAN"?

Bambang tiba-tiba teringat sesuatu. Beberapa minggu lalu, saat sedang frustrasi dengan bug yang tak kunjung hilang, ia iseng mencoba menjalankan program diagnostik lama dari salah satu disket Cap Tupai Terbang itu – sebuah utilitas obskur yang ia temukan di forum pemrograman retro. Program itu mogok di tengah jalan, menampilkan pesan error aneh tentang 'kesalahan alokasi jiwa' sebelum komputernya *reboot* sendiri. Ia mengabaikannya saat itu, menganggapnya sebagai kerusakan disket biasa.

Tapi bagaimana jika... bagaimana jika program itu tidak hanya mogok? Bagaimana jika program itu, yang ditulis oleh seorang programmer eksentrik tak dikenal di akhir tahun 80-an (menurut dokumentasi .TXT yang menyertainya), secara tidak sengaja... menyalin *sesuatu* ke dalam sektor boot disket itu? Sesuatu yang kemudian ikut terkompilasi ke dalam kode SabunOS saat ia menyalin file-file dari disket terkutuk itu? Sesuatu yang kini... terjebak di dalam sabun dan mencoba berkomunikasi melalui satu-satunya cara yang ia tahu: bunyi bip DOS?

Pikiran itu begitu absurd, begitu tidak masuk akal, sehingga Bambang hampir yakin itu benar. Ini menjelaskan bunyi bip aneh dari `MEM /C`. Itu bukan bug, itu adalah upaya komunikasi pertama! Dan sekarang, di bawah tekanan demonstrasi langsung, 'itu' menjadi panik.

"Saya harus ke lab," kata Bambang tiba-tiba, mendorong melewati Dewi yang masih terpaku.

"Lab? Bambang, kita sedang di tengah bencana PR!"

"Justru itu!" seru Bambang sambil berlari menuju pintu keluar darurat. "Saya pikir saya tahu cara memformat ulang sabun ini... secara permanen!"

## Operasi Pembebasan Kode dan Akhir yang Licin

Kantor Higienika Prima Solusi TeknoLogika Terpadu™ terasa seperti kapal yang baru saja menabrak gunung es bernama 'kenyataan'. Telepon berdering tanpa henti, email kemarahan membanjiri inbox, dan harga saham perusahaan (yang secara misterius terdaftar di bursa efek lokal di bawah kategori 'Produk Kebersihan Berbasis Silikon Lainnya') anjlok lebih cepat daripada sabun yang jatuh di kamar mandi.

Pak Galih mengunci diri di ruangannya, terdengar sesekali meneriakkan jargon motivasi pada dirinya sendiri ("Pivot! Iterasi! Sinergi disruptif!"). Dewi Laksmi sibuk menyusun siaran pers yang mencoba menjelaskan insiden peluncuran sebagai "demonstrasi beta tak terduga dari fitur keamanan anti-pembajakan kuantum generasi berikutnya".

Sementara itu, Bambang berada di laboratorium mini perusahaan (yang sebenarnya adalah sudut gudang yang diberi meja dan beberapa peralatan solder). Di depannya tergeletak beberapa prototipe SabunOS yang masih utuh dan drive disket 5.25 inci antik yang terhubung ke laptopnya melalui kabel monster Frankensteinesque. Dan, yang terpenting, disket Cap Tupai Terbang berlabel "KODE FINAL?? JANGAN SENTUH KECUALI KEBAKARAN".

Ia memasukkan disket itu ke dalam drive. Bunyi keretek-keretek mekanis yang familiar terdengar. `A:\>` muncul di layar terminal daruratnya.

Bambang ragu sejenak. Jika teorinya benar, ada semacam... kesadaran digital rudimenter yang terjebak di disket ini, dan secara tidak sengaja tersalin ke dalam sabun. Mungkin sisa-sisa program AI eksperimental dari tahun 80-an? Atau, lebih absurd lagi, jiwa digital dari programmer asli utilitas diagnostik itu? Apapun itu, ia merasa sedikit tidak enak untuk menghapusnya begitu saja. Tapi di sisi lain, membiarkannya terjebak dalam sabun yang mengirimkan SOS jelas lebih kejam.

"Oke, entitas disket," gumam Bambang pada drive yang berputar. "Mari kita coba cara yang damai dulu."

Ia mengetik: `TYPE README.TXT`

Layar menampilkan teks ASCII art bergambar tupai yang tampak gelisah, diikuti oleh pesan:
`UTILITAS DIAGNOSTIK SUPER CANGGIH v0.1 ALPHA - Oleh: Kodox Ngoprek`
`PERINGATAN: Mungkin mengandung jejak kacang dan efek samping transmigrasi kesadaran sementara. Gunakan dengan risiko Anda sendiri. Saya tidak bertanggung jawab jika Anda berakhir sebagai kalkulator.`

"Kodox Ngoprek..." gumam Bambang. Nama itu terdengar samar-samar familiar dari legenda urban forum pemrograman bawah tanah. "Transmigrasi kesadaran sementara?"

Ia mencoba perintah lain, yang ia ingat dari pesan Morse sabun itu. `HELP SOS`

Layar berkedip. `Unknown command.`

Ia mencoba lagi. `HELP ME`

Layar berkedip lagi. `I'm trapped in the FAT (File Allocation Table)! Get me out of sector 7!`

Bambang terperangah. Itu benar-benar berkomunikasi. Sesuatu, atau seseorang, benar-benar terjebak di dalam struktur file disket itu. Dan karena ia menyalin *semua* dari disket itu, termasuk sektor boot dan tabel alokasi file yang mungkin rusak, 'Kodox Ngoprek' ini ikut terangkut ke dalam memori terbatas SabunOS. Bunyi bip `MEM /C` adalah dia yang mencoba mengatakan di mana dia terjebak.

Bagaimana cara mengeluarkannya? Bambang bukan ahli pemulihan data tingkat rendah, apalagi pemulihan jiwa digital dari disket butut. Tapi ia adalah programmer DOS. Ia tahu perintah-perintahnya.

Ia punya ide gila. Mungkin terlalu gila. Tapi dalam situasi ini, apa lagi yang tidak gila?

Ia mengambil prototipe SabunOS yang masih berfungsi, menghubungkannya ke komputernya. Ia membuka terminal kedua. Di terminal pertama (terhubung ke disket), ia mengetik: `COPY CON FREEME.BAT`
`@ECHO OFF`
`CLS`
`ECHO Trying to reach the outside world... Standby...`
`REM Redirecting consciousness stream... maybe?`
`DEBUG < RELOCATE.SCR`
`ECHO If you read this, I might be free. Or this disk is just corrupted.`
`^Z`
`1 file(s) copied.`

Kemudian ia membuat file `RELOCATE.SCR` menggunakan utilitas `DEBUG` DOS, memasukkan serangkaian perintah assembly tingkat rendah yang ia harap akan membaca data dari sektor 7 dan mencoba... yah, ia tidak yakin apa. Mungkin mengeluarkannya ke RAM komputernya? Atau mengirimnya ke jaringan? Itu adalah tembakan dalam kegelapan.

Di terminal kedua (terhubung ke SabunOS), ia menavigasi ke direktori root sabun itu. Ia melihat file-file seperti `LATHER.BAT`, `RINSE.EXE` (hasil kompilasi ceroboh dari kode C), dan beberapa file `.SYS` misterius. Ia mengetik perintah yang sama sekali tidak ada hubungannya dengan kebersihan: `TREE /F > COM1`

Perintah `TREE /F` biasanya menampilkan struktur direktori dan file dalam bentuk pohon. Mengalihkannya ke `COM1` (port serial) pada dasarnya mengirimkan data itu ke... entah ke mana, karena SabunOS tidak benar-benar memiliki port serial fisik yang berfungsi seperti itu. Itu adalah perintah omong kosong.

Tapi saat ia menekan Enter, sesuatu yang aneh terjadi. Lampu LED SabunOS berkedip cepat dalam pola pelangi, lalu padam. Speaker piezoelektrik mengeluarkan satu bunyi 'bip' panjang yang terdengar... lega?

Di terminal pertama, yang terhubung ke disket, pesan baru muncul di bawah prompt `A:\>`:
`FREEME.BAT executed. Output redirected? Consciousness stream... fuzzy... Smells like... lavender? Wait, where am I? Is this the internet? Hello? HELLO?`

Lalu drive disket itu mengeluarkan bunyi *kerr-thunk* terakhir yang menyedihkan dan berhenti berputar. Lampu drive padam.

Bambang menatap layar. Ia tidak tahu apakah ia baru saja membebaskan jiwa digital yang hilang atau hanya merusak disket dan sabunnya secara bersamaan.

Ia mencoba menjalankan perintah pada SabunOS. `LATHER.BAT`. Tidak ada respon. `RINSE /QUICK`. Hening. Sabun itu kembali menjadi sebongkah benda mati berwarna ungu pucat dengan chip tak berguna tertanam di sisinya.

Ia berhasil. Ia telah 'memperbaiki' SabunOS dengan membuatnya benar-benar tidak berfungsi, dan mungkin secara tidak sengaja melepaskan Kodox Ngoprek ke sudut internet yang tidak diketahui.

Beberapa minggu kemudian, Higienika Prima Solusi TeknoLogika Terpadu™ mengumumkan 'pivot strategis'. SabunOS dibatalkan. Sebagai gantinya, mereka meluncurkan "Sabun Artisan Pencerahan Batin" – sabun lavender biasa yang dikemas dalam kotak kayu daur ulang dengan kutipan filosofis acak tercetak di dalamnya. Harganya tiga kali lipat dari SabunOS. Anehnya, produk itu laku keras.

Bambang Sutisna mengundurkan diri. Ia mengambil pesangonnya dan membuka toko reparasi komputer retro kecil-kecilan di pinggiran kota. Kadang-kadang, saat sedang menyolder kapasitor tua atau mencoba menghidupkan kembali Commodore 64, ia bersumpah mendengar bunyi 'bip' samar dari salah satu mesinnya, membentuk pola Morse yang berbunyi: `T... E... R... I... M... A... K... A... S... I... H...`

Ia tidak pernah tahu pasti. Tapi ia selalu memastikan disket Cap Tupai Terbang dijauhkan dari jangkauan. Beberapa bug sebaiknya dibiarkan tidak ter-debug.

---
**Illustration:** "A slightly panicked programmer wearing glasses, sitting in a dimly lit, messy cubicle surrounded by old computer parts and floppy disks. He's staring intently at a glowing green MS-DOS prompt on an ancient CRT monitor. Next to the monitor sits a bar of purple lavender soap with a crude computer chip embedded in it, connected by flat ribbon cables to a buzzing external 5.25" floppy disk drive. The soap is faintly emitting a series of tiny, frantic 'beep' sound waves depicted visually, and a small LED on the soap is flashing red. On the monitor screen, the DOS prompt shows 'A:\\> MEM /C' and below it, instead of memory information, tiny Morse code dots and dashes are appearing: '... --- ... -... .- -. - ..- ...'"