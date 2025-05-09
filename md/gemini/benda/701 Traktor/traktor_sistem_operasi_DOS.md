# Perintah Ganjil di Hamparan Sawah Digital

Pak Sugeng menatap layar monokrom kecil yang tertanam di dasbor traktornya dengan tatapan nanar. Keringat sebesar biji jagung mengalir di pelipisnya, sebagian karena terik matahari Desa Suka Ketik, sebagian lagi karena frustrasi murni. Traktor Primus 6.22 kesayangannya, sebuah mesin baja perkasa berwarna oranye pudar dengan sentuhan karat artistik, lagi-lagi berulah. Alih-alih deru mesin yang mantap, yang terdengar hanyalah bunyi 'bip' pendek menyedihkan, sementara di layar berpendar hijau kusam itu tertulis pesan keramat: `Bad command or file name: BAJAK.EXE`.

## Krisis Perintah di Tengah Garapan

"Ya ampun, Primus!" keluh Pak Sugeng, mengelap keringat dengan punggung tangan. "Kita sudah bahas ini kemarin. Perintahnya `BAJAK.EXE`, bukan `BAJAG.EXA` atau `BAJAK_SAWAH_PAK_SUGENG_YANG_GANTENG.BAT`! Kenapa kamu jadi pelupa begini?"

Primus, sang traktor, hanya menjawab dengan kedipan kursor datar di sebelah `C:\>`. Tidak ada tanda-tanda ia memahami keluhan tuannya, apalagi merasa bersalah telah mogok tepat di tengah-tengah garapan sawah yang baru setengah jalan. Dari teras rumah panggung di kejauhan, suara Bu Siti, istri Pak Sugeng, melengking membelah udara pagi yang mulai panas.

"Pak! Itu traktornya kenapa lagi? Diservis pakai doa lagi? Keburu musim tanam habis, Pak! Nanti kita makan angin pakai sambal terasi!"

Pak Sugeng menghela napas panjang. Menjelaskan kompleksitas Sistem Operasi Agrikultur Digital (SOAD) berbasis MikroSaf DOS versi 6.22 yang menggerakkan Primus kepada Bu Siti adalah pekerjaan yang lebih sulit daripada mencoba menjalankan *Windows 95* di kalkulator. Bagi Bu Siti, traktor ya traktor. Mestinya dinyalakan, jalan, membajak, selesai. Konsep *booting* dari disket 5.25 inci, mengkonfigurasi `CONFIG.SYS` dan `AUTOEXEC.BAT` agar alokasi memori cukup untuk fungsi `GARUK.COM`, adalah hal-hal yang berada di luar ranah pemahamannya, dan sejujurnya, di luar ranah keingintahuannya.

"Sabar, Bu! Ini lagi *troubleshooting* sedikit!" balas Pak Sugeng, suaranya dibuat setenang mungkin, padahal jemarinya sudah gemetar di atas keyboard QWERTY kokoh yang terpasang di sebelah tuas persneling traktor. Keyboard itu tahan air, tahan lumpur, dan tampaknya juga tahan terhadap ketikan panik Pak Sugeng.

Ini bukan kali pertama Primus berulah. Traktor itu adalah warisan dari paman jauh Pak Sugeng, seorang insinyur pertanian eksentrik yang percaya bahwa puncak teknologi agrikultur tercapai pada tahun 1992. Paman tersebut memodifikasi traktor standar menjadi mesin semi-cerdas yang otaknya adalah sebuah komputer IBN lawas yang disederhanakan, berjalan di atas MikroSaf DOS. Alasannya? Menurut surat wasiat sang paman, "Agar traktor ini memiliki jiwa yang logis dan tidak mudah terdistraksi oleh grafis warna-warni tak berguna."

Jadilah Pak Sugeng, seorang petani tulen yang lebih akrab dengan cangkul dan sabit, kini harus berurusan dengan disket-disket ringkih, perintah-perintah teks yang membingungkan, dan pesan-pesan galat yang lebih puitis daripada lirik lagu dangdut melankolis. Setiap pagi, ritualnya bukan hanya memeriksa oli dan bahan bakar, tapi juga memastikan disket *boot* tidak jamuran dan *drive* A: tidak kemasukan semut.

## Nostalgia Disket dan Debat FAT16

Pak Sugeng membuka kompartemen kecil di sisi traktor, mengeluarkan sebuah kotak biskuit kaleng bekas yang kini berfungsi sebagai rumah bagi koleksi disketnya. Ada disket berlabel `BOOT_DISK_UTAMA`, `CADANGAN_JIKA_HUJAN`, `UTILITAS_TANAH_GAMBUT.SYS`, dan satu yang selalu membuatnya penasaran, berlabel `RAHASIA_PANEN_V.1.0` dengan tulisan tangan sedikit miring. Disket terakhir ini belum pernah ia coba, wasiat pamannya melarang keras menggunakannya kecuali dalam "kondisi darurat agrikultur tingkat kosmik." Pak Sugeng tidak yakin apa artinya itu, mungkin jika ada serangan ubur-ubur darat atau semacamnya.

Ia mengambil disket `BOOT_DISK_UTAMA`, meniup debu imajiner dari permukaannya (kebiasaan lama yang sulit hilang), lalu dengan hati-hati memasukkannya ke dalam slot *drive* A: yang terletak di bawah layar monokrom. Bunyi *krek-krek-zrrrt* yang khas terdengar, diikuti serangkaian teks yang muncul di layar.

`Starting MikroSaf DOS...`
`HIMEM.SYS loaded.`
`EMM386.EXE running in NOEMS mode (optimizing for torque).`
`Loading MOUSE.COM... Mouse not found. Probably eaten by field rat again.`
`Running AUTOEXEC.BAT...`
`PATH=C:\DOS;C:\ALAT;C:\BAJAK`
`PROMPT $P$G`
`CHKDSK C: /F`

Layar berhenti sejenak di perintah `CHKDSK`. Primus mengeluarkan bunyi *bip-bip* panjang seolah sedang berpikir keras. Lalu muncul pesan: `Found 5 lost allocation units in 2 chains. Convert lost chains to files (Y/N)?`

"Astaga, Primus!" gerutu Pak Sugeng. "Cluster hilang lagi? Kamu ini membajak sawah atau men-defrag hard disk?" Ia mengetik `N` lalu Enter. Ia pernah mencoba menjawab `Y` sekali, dan hasilnya adalah beberapa file teks aneh muncul di direktori utama bernama `FILE0001.CHK` sampai `FILE0005.CHK` yang isinya hanya karakter acak dan sesekali kata "lumpur". Tidak membantu sama sekali.

Proses *booting* berlanjut, dan akhirnya, kursor `C:\>` yang ditunggu-tunggu muncul kembali. Pak Sugeng menghela napas lega. Ia mencoba mengetik `BAJAK.EXE` lagi, kali ini dengan penuh perhatian, memastikan setiap huruf benar.

`C:\>BAJAK.EXE`
`...`
`...`
`Error: Insufficient conventional memory to run BAJAK.EXE. Need 512KB, have 488KB.`

Pak Sugeng memukul setir traktor pelan. "Memori lagi! Kenapa membajak sawah butuh memori sebanyak itu? Memangnya mau sambil render grafis 3D?"

Ia teringat perdebatan sengitnya minggu lalu dengan Pak Kardi, tetangganya yang baru saja membeli traktor impor super canggih buatan Jerman dengan layar sentuh berwarna, GPS, dan mungkin bisa membuat kopi espresso. Pak Kardi mengejek Primus sebagai "mesin ketik berjalan".

"Traktor saya pakai sistem operasi *proprietary* terbaru, Pak Geng," kata Pak Kardi sombong sambil mengelap traktor barunya yang mengkilap. "Sudah pakai *file system* NTFS, lebih efisien untuk data tekstur tanah."

"Ah, NTFS itu boros tempat!" balas Pak Sugeng tak mau kalah, mengutip dari buku manual DOS yang ia baca semalam suntuk. "FAT16 mungkin kuno, tapi lebih simpel dan tangguh! Lagipula, sawah saya tidak butuh *journaling file system*, yang penting kedalaman bajaknya konsisten!"

Pak Kardi hanya tertawa meremehkan. Kini, menghadapi masalah memori konvensional, Pak Sugeng merasa sedikit ciut. Mungkin Pak Kardi ada benarnya. Tapi harga diri seorang pemilik traktor DOS tidak bisa diremehkan.

## Optimasi Memori Gaya Desa Suka Ketik

"Baiklah, Primus," kata Pak Sugeng sambil mengambil disket lain berlabel `UTILITAS_MEMORI`. "Waktunya sedikit bersih-bersih di *upper memory block*."

Ia memasukkan disket utilitas, lalu mengetikkan perintah `MEMMAKER`. Sebuah program berbasis teks dengan antarmuka biru klasik muncul.

`Welcome to MemMaker.`
`MemMaker will optimize your system's memory usage.`
`Choose Optimization Method:`
`1. Express Setup (Recommended for Plowing)`
`2. Custom Setup (Requires Agronomy Degree)`

Pak Sugeng selalu memilih opsi 1. Opsi 2 terlalu menakutkan; ia pernah mencobanya sekali dan berakhir dengan Primus yang hanya mau berjalan mundur sambil memainkan melodi lagu "Suwe Ora Jamu" dalam format *speaker* PC internal yang parau.

MemMaker mulai bekerja, memindahkan *driver* dan TSR (Terminate and Stay Resident programs – entah apa itu, Pak Sugeng hanya tahu itu memakan memori) ke *upper memory*. Layar berkedip beberapa kali, Primus mengeluarkan serangkaian bunyi *klik* dan *bip* yang terdengar seperti sedang mengalami cegukan digital.

`MemMaker has finished optimizing memory.`
`Your previous CONFIG.SYS and AUTOEXEC.BAT have been saved as CONFIG.UMB and AUTOEXEC.UMB (UMB probably stands for 'Untuk Memori Baik').`
`Rebooting tractor now...`

Primus mati sejenak, lalu proses *booting* dimulai lagi. Kali ini, Pak Sugeng memperhatikan dengan saksama pesan-pesan yang muncul. Ya! Setelah `CHKDSK` (yang kali ini tidak menemukan *lost cluster*, syukurlah), ada tambahan baris: `Free Conventional Memory: 524KB`.

"Hore!" seru Pak Sugeng, hampir saja memeluk layar monokrom itu. Ia segera mengetik `BAJAK.EXE` lagi.

`C:\>BAJAK.EXE`
`Initializing Plow Subsystem... OK.`
`Checking Soil Humidity Sensor... OK.`
`Engaging Hydraulic Lift... OK.`
`BAJAK.EXE Ready. Press ENTER to begin plowing sequence.`

Dengan hati berdebar, Pak Sugeng menekan tombol Enter. Mesin Primus berderu hidup dengan suara yang lebih mantap. Roda-roda rantainya mulai bergerak, dan mata bajak di belakangnya turun perlahan, siap membelah tanah Desa Suka Ketik sekali lagi.

"Nah, begitu dong, Primus!" kata Pak Sugeng lega. "Kerja sama yang baik!"

Primus tidak menjawab, hanya deru mesinnya yang kini terdengar sedikit lebih... puas? Pak Sugeng mulai membajak sawahnya, mengikuti garis-garis lurus yang sudah ia tandai. Di layar, teks terus bergulir, memberikan informasi yang menurut Pak Sugeng agak berlebihan:

`Current Speed: 5 km/h`
`Engine RPM: 1850`
`Plow Depth: 25.7 cm`
`Soil Type: Alluvial Clay (Requires FAT16 optimization)`
`Estimated Time to Completion: 3 hours 14 minutes 7 seconds`
`WARNING: Object detected 50m ahead. Probably Pak Kardi staring judgmentally.`

Pak Sugeng terkekeh membaca baris terakhir. Entah itu fitur asli dari pamannya, atau Primus mulai mengembangkan selera humornya sendiri.

## Serangan Wereng dan Disket Keramat

Seminggu berlalu dengan relatif damai. Pak Sugeng berhasil menyelesaikan pembajakan, dan Bu Siti sudah mulai menanam bibit padi. Primus berjalan lancar, hanya sesekali meminta `SCANDISK` dijalankan setelah melewati medan yang berbatu, seolah-olah batu bisa merusak *file allocation table* tanah.

Namun, kedamaian itu terusik ketika datang laporan tentang serangan wereng coklat di petak sawah sebelah utara. Wereng-wereng itu ganas dan menyebar cepat. Pak Kardi, dengan traktor Jermannya yang canggih, sudah menyemprot sawahnya menggunakan sistem penyemprot presisi berbasis satelit. Pak Sugeng tahu ia harus bertindak cepat.

Ia menyiapkan tangki pestisida di belakang Primus. Biasanya, ia menggunakan penyemprot manual, tapi pamannya ternyata sudah memasang sistem penyemprot otomatis yang terintegrasi dengan Primus. Masalahnya, Pak Sugeng belum pernah menggunakannya. Ia menemukan disket berlabel `SEMPROT_PRESISI_V.0.9BETA` (label 'beta' membuatnya agak was-was).

Ia mem-boot Primus dengan disket itu. Programnya tampak lebih rumit dari `BAJAK.EXE`. Ada peta sawah digital (dalam format ASCII art, tentu saja), opsi untuk memilih jenis hama, konsentrasi pestisida, bahkan pola semprotan (linear, spiral, atau 'gaya bebas acak').

`Target Pest: Wereng Coklat (Nilaparvata lugens)`
`Recommended Dosage: 2.5 ml/liter`
`Select Spray Pattern:`
`1. Grid`
`2. Spiral Outward`
`3. Random Walk (Experimental - May attract butterflies)`

Pak Sugeng memilih Grid. Ia mencoba menjalankan program itu.

`C:\SEMPROT>SEMPROT.EXE -target=wereng -pattern=grid`
`...`
`Error: Critical System Fault. Kernel PANIC.SYS initiated.`
`Reason: Cannot calculate spray trajectory. Requires Advanced Trigonometry Library (TRIGLIB.DLL) not found.`
`System halted. Please consult your local mathematician or restart tractor.`

"TRIGLIB.DLL? Kernel PANIC?" Pak Sugeng panik betulan. Wereng tidak akan menunggu ia mencari file DLL atau berkonsultasi dengan guru matematika di sekolah desa. Ia mencoba me-restart Primus, tapi hasilnya sama. Program penyemprotan menolak bekerja tanpa pustaka trigonometri itu.

Bu Siti sudah berteriak-teriak lagi dari kejauhan, kali ini sambil mengacungkan sapu lidi. Situasinya genting. Pak Kardi pasti sudah terkekeh di sawahnya.

Dalam keputusasaan, mata Pak Sugeng tertuju pada kotak biskuit kaleng itu lagi. Pada satu disket yang belum pernah ia sentuh: `RAHASIA_PANEN_V.1.0`. Kondisi darurat agrikultur tingkat kosmik? Mungkin serangan wereng skala masif ini sudah cukup kosmik baginya. Toh, apa ruginya mencoba?

Dengan tangan sedikit gemetar, ia mengeluarkan disket `BOOT_DISK_UTAMA` dan memasukkan disket `RAHASIA_PANEN_V.1.0`. Bunyi *drive* A: terdengar berbeda kali ini, lebih... bersemangat?

Layar menjadi gelap sejenak, lalu muncul logo aneh: gambar padi digital dengan tulisan "AGRI-COMMANDO OS - Initializing..."

Tidak ada MikroSaf DOS. Tidak ada `CONFIG.SYS`. Hanya layar hitam dengan prompt yang berbeda: `AC:\>_`

Pak Sugeng terpaku. Sistem operasi apa ini? Agri-Commando? Ia mencoba mengetik `HELP`.

`AC:\>HELP`
`Available Commands:`
`TARGET [pest_type]`
`CALIBRATE [spray_density]`
`EXECUTE_MISSION`
`SELF_DESTRUCT (Use with extreme caution, may void warranty and scare chickens)`
`PLAY_TETRIS (For stress relief during long operations)`

Pak Sugeng melongo. Tetris? Misi? Penghancuran diri? Paman macam apa yang merancang ini? Tapi tidak ada waktu untuk bertanya. Ia mengetik:

`AC:\>TARGET WERENG_COKLAT`
`Target locked: Nilaparvata lugens. Calculating optimal eradication vector... Done.`

`AC:\>CALIBRATE 2.5ML`
`Spray density set. Warning: High concentration. Avoid direct inhalation or using as salad dressing.`

`AC:\>EXECUTE_MISSION`
`Confirm Mission: Eradicate Wereng Coklat infestation in Sector 7G? (Y/N)`

Pak Sugeng menelan ludah, mengetik `Y`, lalu Enter.

## Misi Pembasmian Gaya Agri-Commando

Apa yang terjadi selanjutnya sulit dipercaya. Mesin Primus meraung lebih keras dari biasanya. Layar monokrom kini menampilkan peta taktis sawah dengan titik-titik merah bergerak (mungkin representasi wereng) dan ikon traktor Pak Sugeng. Sistem penyemprot di belakangnya mulai bergerak sendiri dengan kecepatan dan presisi yang mengerikan, menyemprotkan pestisida dalam pola-pola kompleks yang tidak mungkin dilakukan manusia. Primus bergerak lincah di pematang sawah, berbelok tajam, kadang mundur sedikit, seolah-olah sedang menari tarian perang melawan hama.

Di layar, pesan-pesan terus bermunculan:
`Enemy cluster detected at coordinates 15, 32. Engaging.`
`Spray successful. Pest neutralized.`
`Evasive maneuver initiated. Avoiding scarecrow.`
`Ammo (Pesticide) level: 78%`
`Mission Progress: 45%`
`Playing motivational music: Ride of the Valkyries (PC Speaker rendition)`

Benar saja, dari *speaker* internal Primus yang biasanya hanya berbunyi *bip*, kini terdengar versi 8-bit lagu klasik itu, bercampur dengan deru mesin dan desisan penyemprot. Pak Sugeng hanya bisa duduk terpaku di kursi kemudi, merasa seperti penumpang di dalam kendaraan tempur paling aneh sedunia. Pak Kardi yang sedang mengawasi dari sawahnya tampak menganga lebar, traktor Jermannya yang canggih terlihat membosankan di samping Primus yang sedang 'berperang'.

Dalam waktu kurang dari satu jam, misi selesai.

`Mission Accomplished. All targets neutralized.`
`Pesticide remaining: 12%`
`Returning to base (Farmhouse coordinates).`
`Final Score: 9,850 points. New High Score!`
`AC:\>_`

Primus kembali ke posisi semula dengan tenang, mesinnya kembali normal. Sistem penyemprot melipat dirinya rapi. Layar kembali menampilkan prompt `AC:\>`.

Pak Sugeng masih tercengang. Ia melirik ke sawah. Wereng-wereng itu lenyap. Tanaman padinya aman. Ia mengeluarkan disket `RAHASIA_PANEN_V.1.0` dengan perasaan campur aduk antara kagum dan sedikit takut.

"Primus," bisiknya pelan. "Kamu ini... apa sebenarnya?"

Layar berkedip sejenak, lalu muncul teks baru:

`AC:\>Just a tractor, Pak. With a slightly unusual operating system. Ready for next task? Perhaps Tetris? (Y/N)`

Pak Sugeng tersenyum tipis. Ia mengeluarkan disket Agri-Commando dan memasukkan kembali disket `BOOT_DISK_UTAMA`. Layar kembali menampilkan logo MikroSaf DOS 6.22 yang familier. Kursor `C:\>` berkedip tenang.

"Tidak sekarang, Primus," jawab Pak Sugeng sambil menepuk dasbor traktornya. "Besok saja kita main Tetris. Sekarang, waktunya istirahat."

Dari teras, Bu Siti tampak bingung melihat sawah yang sudah bersih dari wereng dan traktor yang kini diam. Ia hanya menggelengkan kepala. Selama padi aman dan perut kenyang, ia memutuskan untuk tidak terlalu memikirkan keanehan traktor suaminya. Di Desa Suka Ketik, hal-hal aneh memang kadang terjadi, terutama jika melibatkan teknologi lawas dan sawah. Dan mungkin, itu tidak terlalu buruk.

---
**Illustration:** "A slightly rusty orange tractor (Primus 6.22) with a small green monochrome screen displaying `AC:\>PLAY_TETRIS? (Y/N)` embedded in its dashboard, parked in a muddy Indonesian rice paddy. Next to the steering wheel is a beige QWERTY keyboard speckled with mud. In the background, a farmer (Pak Sugeng) wearing a conical hat looks at the screen with a mix of exhaustion and amusement, while his wife (Bu Siti) watches suspiciously from a distant farmhouse porch. The overall mood is sunny, rural, yet subtly bizarre."