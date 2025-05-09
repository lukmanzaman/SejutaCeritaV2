# Algoritma Kayu Jati

## Bab Satu: Di Mana Kayu Bertemu Kode Kuno

Basuki Pahatjiwa memandang mesin di sudut studionya dengan tatapan yang biasa ia tujukan pada rayap yang obesitas atau politisi yang baru terpilih. Mesin itu adalah sebuah anomali metalik di tengah surga serbuk kayu dan aroma pernisnya. Warnanya krem pudar, seperti gigi palsu yang terlalu sering dicelup teh. Sebuah monitor CRT gemuk bertengger di atas unit sistem yang berisik, menampilkan kursor hijau berkedip monoton pada latar belakang hitam pekat: `C:\>`. Di sebelahnya, lengan robotik dengan berbagai pahat mini terpasang, menggantung canggung di atas sepotong kayu jati yang belum ternoda.

Ini adalah Mesin Ukir Presisi Otomatis Model 7 (MUPO-7), kebanggaan teknologi akhir 1980-an yang entah bagaimana masih berfungsi—atau lebih tepatnya, *kadang-kadang* berfungsi. Dan Basuki membencinya dengan segenap serat jiwanya yang artistik.

"Lagi?" suara Basuki terdengar seperti amplas kasar menggosok triplek. Ia menunjuk hasil karya terbaru MUPO-7: sebuah relief yang seharusnya menggambarkan Dewi Sri yang anggun, namun kini lebih mirip persilangan antara kentang penyok dan gurita yang sedang kejang. Salah satu lengan Sang Dewi tampak memegang sesuatu yang samar-samar berbentuk seperti… *mouse* komputer?

Basuki menghela napas panjang, menghirup aroma familier kayu dan debu, mencoba menenangkan sarafnya yang setipis lapisan pernis terakhir. Pekerjaan ini datang dari Tuan Grimbaldus Van Der Putter, seorang kolektor eksentrik yang kekayaannya hanya disaingi oleh ketidakjelasan instruksinya. Tuan Van Der Putter bersikeras menggunakan MUPO-7 miliknya sendiri, yang ia kirimkan bersama tumpukan disket 5.25 inci dan manual setebal batu nisan bertuliskan "Panduan Pengguna Ramah DOS 3.3 Modifikasi Khusus Ukiran". Ramah? Basuki lebih merasa bersahabat dengan tungau debu di pahat lamanya.

Setiap pagi selama seminggu terakhir, Basuki akan memasukkan disket instruksi terbaru dari Tuan Van Der Putter (selalu dikirim via kurir bersepeda jengki dengan helm berbentuk buah nanas), mengetikkan perintah misterius seperti `UKIR.BAT /pola:DEWISRI /halus:MAKSIMAL /toleransi:NOL`, lalu berdoa. Hasilnya selalu bervariasi antara 'agak aneh' hingga 'bencana surealistik'. Kemarin, ukiran Ganesha menghasilkan belalai yang berbentuk seperti kabel printer paralel. Hari sebelumnya, relief pemandangan sawah tiba-tiba memiliki artefak pikselasi seperti gambar GIF berkualitas rendah.

"Mesin terkutuk," gumam Basuki, menendang pelan kaki logam MUPO-7. Monitor berkedip sejenak, menampilkan pesan singkat: `Bad command or file name`.

"Oh, jadi sekarang kau menghinaku?" Basuki membalas, lupa sejenak bahwa ia sedang berbicara dengan tumpukan sirkuit dan besi tua. "Kau yang salah ukir, kenapa aku yang disalahkan?"

Pintu studionya berderit terbuka. Seorang wanita muda dengan kacamata tebal berbingkai hitam dan rambut dikuncir kuda yang tampak menentang gravitasi, melangkah masuk. Ia membawa tas laptop yang terlihat lebih modern dari keseluruhan studio Basuki, namun ekspresinya datar seperti layar DOS yang kosong.

"Permisi," katanya, suaranya nyaris tak terdengar di atas dengungan samar MUPO-7. "Saya Agnes Komputanti. Dari 'Solusi Sistem Silam'. Anda yang menelepon tentang masalah... eh... *interfacing* seni pahat dengan *command line interface*?"

Basuki memandangnya dari atas ke bawah. Gadis ini tampak seperti baru lulus kuliah, mungkin jurusan filsafat atau perpustakaan. "Solusi Sistem Silam? Kedengarannya seperti nama panti jompo untuk komputer."

Agnes sedikit tersenyum, senyum tipis yang lebih mirip *glitch* grafis daripada ekspresi manusiawi. "Kami spesialis sistem *legacy*, Pak. Semakin kuno, semakin menarik. DOS, OS/2, bahkan CP/M jika suasananya mendukung. Jadi, di mana pasiennya?" Ia melirik MUPO-7. "Ah, sebuah spesimen klasik. DOS 3.3, kemungkinan besar dengan *shell* kustom dan driver perangkat keras yang tidak standar. Menarik."

"Menarik?" ulang Basuki. "Benda ini menghancurkan reputasi saya! Lihat ini!" Ia menunjuk ukiran Dewi Sri yang gagal. "Seharusnya ini mahakarya! Tapi lihat! Lengannya seperti mencoba mencolok *port serial*!"

Agnes mendekati mesin itu, matanya bersinar di balik kacamatanya. Ia mengabaikan ukiran kayu itu sepenuhnya dan fokus pada monitor. Jarinya menari di atas keyboard yang menguning. `DIR`, `CHKDSK`, `MEM`. Layar menampilkan baris-baris teks putih kehijauan yang bagi Basuki tampak seperti mantra ilmu hitam digital.

"Hmm," gumam Agnes. "Memori konvensional 640KB, tampaknya stabil. Tidak ada sektor buruk di *hard drive* C:. File `COMMAND.COM` tampaknya utuh." Ia berhenti sejenak, mengetikkan sesuatu yang lain. `TYPE AUTOEXEC.BAT`. Layar menampilkan serangkaian perintah yang lebih membingungkan.

`@ECHO OFF`
`PROMPT $P$G`
`PATH C:\DOS;C:\UKIR;C:\UTIL`
`SET PAHAT=UKIR_HALUS.DLL`
`LH MOUSE.COM`
`REM Jalankan program ukir utama`
`UKIRLOAD.EXE /config:VPCONFIG.CFG`
`ECHO Sistem Ukir Siap.`

"Ah, `UKIRLOAD.EXE`," kata Agnes. "Kemungkinan besar ini program TSR (*Terminate and Stay Resident*) yang menangani komunikasi dengan lengan robotik. Dan ada *driver mouse* dimuat. Untuk apa mesin ukir butuh *mouse*?"

Basuki mengangkat bahu. "Mana saya tahu? Mungkin untuk menggambar bentuk yang lebih modern? Seperti... lingkaran?"

Agnes mengetik lagi. `CD UKIR`, lalu `DIR *.DAT`. Daftar file muncul. `POLA_DEWISRI.DAT`, `POLA_GANESHA.DAT`, `POLA_SAWAH.DAT`, dan satu file yang menarik perhatian Agnes: `RAHASIA_VANPUTTER.DAT`.

"Apa ini?" tanya Agnes, menunjuk file terakhir.

"Entahlah," jawab Basuki. "Disket instruksi dari Tuan Van Der Putter kadang berisi file aneh. Saya tidak pernah berani membukanya. Takut isinya virus atau resep masakan Belanda."

Agnes menatap layar, lalu ke lengan robotik, lalu kembali ke layar. "Ada yang aneh dengan cara sistem ini diatur. Biasanya, program ukiran akan membaca file pola dan menerjemahkannya langsung ke gerakan mekanis. Tapi `UKIRLOAD.EXE` ini... rasanya seperti ada lapisan perantara." Ia mengambil sebuah disket 5.25 inci dari tumpukan. "Boleh saya lihat salah satu disket instruksi Tuan Van Der Putter?"

Basuki menyerahkannya. Agnes memasukkannya dengan hati-hati ke dalam *floppy drive* A:, yang mengeluarkan suara berderak seperti sekelompok jangkrik mekanis sedang rapat. Ia mengetik `DIR A:`. Hanya ada satu file: `INSTRUKSI_HARI_INI.UKR`.

"Format file `.UKR`," gumam Agnes. "Proprietary. Tidak standar." Ia mencoba membukanya dengan editor teks bawaan DOS. `EDIT A:\INSTRUKSI_HARI_INI.UKR`. Layar dipenuhi karakter-karakter aneh dan simbol-simbol yang tidak dapat dibaca, diselingi beberapa kata yang terbaca seperti "KOORDINAT_X", "TEKANAN_PAHAT", dan "BELOK_PELAN_JANGAN_NABRAK".

"Ini bukan sekadar data pola," kata Agnes. "Ini seperti... skrip. Urutan perintah yang sangat spesifik. Dan lihat ini..." Ia menunjuk sebaris kode aneh di tengah-tengah kekacauan karakter: `IF ERRORLEVEL 255 GOTO UKIR_ULANG_KEPALANYA`.

Basuki bergidik. "Uk... ukir ulang kepalanya?"

"Sepertinya begitu," jawab Agnes. "Sistem ini dirancang untuk bereaksi terhadap kesalahan dengan cara yang... destruktif. Tapi apa yang memicu *errorlevel* 255?"

Mereka berdua terdiam, menatap layar hijau yang berkedip-kedip dan lengan robotik yang diam mengancam. Di suatu tempat di antara `PATH C:\DOS` dan `GOTO UKIR_ULANG_KEPALANYA`, tersembunyi jawaban atas misteri ukiran kentang penyok dan Ganesha berkabel paralel.

## Bab Dua: Memo Mesin Tik dan Pahat yang Terlupakan

Upaya menghubungi Tuan Grimbaldus Van Der Putter terbukti sama produktifnya dengan mencoba menjelaskan konsep *cloud computing* kepada Basuki. Nomor teleponnya hanya terhubung ke mesin penjawab otomatis dengan suara monoton yang menginstruksikan penelepon untuk "meninggalkan pesan setelah bunyi *beep*, atau lebih baik lagi, kirimkan memo tertulis melalui pos atau kurir terpercaya."

"Kurir terpercaya?" Basuki mendengus. "Maksudnya si Nanas Bersepeda itu?"

Agnes, yang lebih metodis, memutuskan untuk mencoba jalur memo. Ia mengetik surat singkat di laptopnya, menjelaskan masalah teknis MUPO-7 dan meminta klarifikasi mengenai file `.UKR` serta *errorlevel* 255. Ia mencetaknya, melipatnya rapi, dan menyerahkannya pada Basuki.

"Tolong kirimkan ini," kata Agnes. "Mungkin dia akan merespons jika ditulis di kertas."

Basuki ragu. "Anda yakin? Terakhir kali saya mengirim pertanyaan tertulis, balasannya adalah diagram skematik turbin uap abad ke-19 tanpa penjelasan apa pun."

Namun, keesokan paginya, Kurir Nanas Bersepeda benar-benar muncul, menyerahkan sebuah amplop tebal berwarna krem kepada Basuki. Di dalamnya, bukan jawaban langsung, melainkan selembar kertas yang diketik dengan mesin tik manual, lengkap dengan beberapa huruf yang tintanya sedikit pudar atau posisinya sedikit miring.

*Kepada Yth. Sdr. Basuki Pahatjiwa & Konsultan Teknisnya,*

*Terima kasih atas perhatian Anda terhadap detail operasional MUPO-7. Perlu dipahami bahwa mesin tersebut adalah instrumen presisi yang menuntut kepatuhan mutlak pada protokol.*

*File `.UKR` berisi instruksi algoritmik dinamis, bukan sekadar pola statis. Sistem ini dirancang untuk beradaptasi dengan variabel mikro pada medium kayu (kerapatan, kelembaban, kemungkinan adanya mata kayu tersembunyi) yang dideteksi oleh sensor piezoelektrik di ujung pahat (lihat Manual Bab 7, Sub-bab 14c, Paragraf 3, Kalimat ke-2).*

*Errorlevel 255 adalah indikator 'Anomali Material Tak Terduga Tingkat Kritis'. Prosedur 'UKIR_ULANG_KEPALANYA' (istilah internal, harap maklum) adalah upaya darurat sistem untuk mengkompensasi dengan mengkalkulasi ulang jalur pahat secara radikal. Hasilnya mungkin tampak... *avant-garde*.*

*Saran: Pastikan kalibrasi sensor piezoelektrik akurat (Prosedur Kalibrasi 7B, lampiran manual) dan gunakan *hanya* kayu Jati Kualitas Prima dari Sumber Terverifikasi (daftar terlampir di memo sebelumnya, no. 34B).*

*Mengenai file `RAHASIA_VANPUTTER.DAT`, itu adalah utilitas diagnostik internal. Jangan dijalankan kecuali diinstruksikan secara eksplisit.*

*Hormat saya,*
*G. Van Der Putter*

*P.S. Pastikan `CHKDSK /F` dijalankan setiap pagi sebelum memulai proses ukiran. Ini penting untuk integritas data pola sementara.*

Basuki dan Agnes membaca memo itu bersama-sama, kening mereka berkerut.

"Sensor piezoelektrik?" gumam Basuki. "Saya pikir itu cuma ujung pahat biasa!"
"Algoritma dinamis? Adaptasi variabel mikro?" Agnes tampak lebih tertarik daripada bingung. "Ini lebih canggih dari yang saya duga. DOS mungkin hanya *front-end*. Ada semacam mikrokontroler atau *co-processor* di dalam mesin itu sendiri yang menangani logika ukiran secara *real-time*."
"Dan apa maksudnya dengan `CHKDSK /F`?" tanya Basuki. "Bukankah itu untuk memperbaiki kesalahan disk?"

"Biasanya iya," jawab Agnes. "Perintah itu memeriksa struktur file sistem dan mencoba memperbaiki *bad sector* atau *lost cluster*. Menjalankannya setiap hari agak berlebihan, kecuali... kecuali ada sesuatu yang secara rutin merusak struktur data sementara." Ia berpikir keras. "Atau... mungkin perintah itu punya efek samping yang tidak terdokumentasi pada sistem ini. Beberapa sistem *embedded* kuno kadang memetakan ulang fungsi perintah standar untuk tujuan diagnostik atau kontrol perangkat keras."

Agnes kembali ke MUPO-7. Ia membuka panel samping unit sistem, memperlihatkan jalinan kabel pita dan kartu ekspansi ISA yang berdebu. Matanya menyipit saat melihat sebuah kartu aneh yang tidak memiliki label standar. Kartu itu memiliki chip besar di tengahnya dan beberapa jumper yang posisinya tampak acak.

"Ini dia," bisik Agnes. "Kartu *co-processor* kustom. Kemungkinan besar ini yang menjalankan 'algoritma dinamis' itu. Dan lihat ini..." Ia menunjuk ke salah satu *chip* kecil di kartu itu. "Ini EEPROM. *Electrically Erasable Programmable Read-Only Memory*. Mungkin di sini konfigurasi atau *firmware* sensor piezoelektrik disimpan."

Sementara Agnes sibuk memeriksa jeroan mesin, Basuki termenung memikirkan memo Van Der Putter. Kayu Jati Kualitas Prima dari Sumber Terverifikasi. Ia memang selalu menggunakan jati terbaik, tapi sumbernya? Biasanya ia beli dari langganan lamanya di Jepara, Pak Karso, yang kayunya selalu bagus. Tapi akhir-akhir ini, karena pesanan mendesak, ia terpaksa membeli beberapa gelondong dari pemasok baru yang sedikit lebih murah, yang direkomendasikan oleh... entah siapa, ia lupa. Mungkinkah ini masalahnya? Kayu yang tidak sesuai 'standar Van Der Putter'?

Ia berjalan ke tumpukan kayu di sudut lain studionya. Ia mengambil sepotong sisa dari gelondong 'murah' itu dan membandingkannya dengan sisa kayu dari Pak Karso. Kelihatannya sama. Beratnya mirip. Pola seratnya serupa. Tapi saat ia mengetuknya... ada perbedaan halus dalam resonansinya. Kayu Pak Karso berdenting dengan nada yang jernih dan panjang. Kayu baru ini bunyinya sedikit lebih... tumpul? Kurang bersemangat?

"Agnes," panggil Basuki. "Saya rasa saya tahu apa masalahnya. Ini kayunya!"

Agnes mendongak dari dalam perut mesin, wajahnya sedikit berdebu. "Kayunya? Memo itu memang menyebutkannya, tapi..."

"Sensor piezoelektrik itu," potong Basuki. "Katanya mendeteksi kerapatan, kelembaban, *variabel mikro*. Mungkin kayu baru ini, meskipun terlihat bagus, memiliki struktur mikro yang berbeda? Cukup berbeda untuk memicu 'Anomali Material Tak Terduga Tingkat Kritis' itu?"

Agnes mengerutkan kening. "Secara teori, mungkin. Sensor itu bisa jadi sangat sensitif. Tapi bagaimana kita memastikannya tanpa alat ukur mikrostruktur kayu?"

Basuki tiba-tiba teringat sesuatu. Ia berjalan ke lemari perkakas lamanya, tempat ia menyimpan alat-alat ukir manual warisan kakeknya. Ia mengobrak-abrik isinya, melewati pahat-pahat yang sudah puluhan tahun menemaninya, hingga akhirnya menemukan apa yang dicarinya: sebuah pahat kecil dengan ujung yang sangat halus dan gagang kayu eboni yang sudah aus karena sering digenggam. Ini bukan pahat biasa. Kakeknya menyebutnya 'Pahat Perasa'. Katanya, pahat ini bisa 'merasakan' jiwa kayu.

"Ini," kata Basuki, menunjukkan pahat itu pada Agnes. "Kakek saya bilang, kalau mau tahu kayu itu 'jujur' atau tidak, gunakan ini."

Agnes memandang pahat kuno itu dengan skeptis. "Pak Basuki, dengan segala hormat, saya ragu pahat itu bisa mendiagnosis masalah kompatibilitas material dengan sensor piezoelektrik berbasis DOS."

"Mungkin tidak secara langsung," balas Basuki. "Tapi coba lihat ini." Ia mengambil potongan kayu baru dan dengan hati-hati menyapukan ujung Pahat Perasa di permukaannya. Terdengar suara seretan yang sangat halus, hampir tak terdengar. Lalu ia melakukan hal yang sama pada kayu dari Pak Karso. Suaranya sedikit berbeda. Lebih... merdu? Lebih konsisten?

"Perbedaannya halus," kata Basuki. "Tapi ada. Kayu baru ini terasa... *kosong* di beberapa titik. Tidak padat merata seperti kayu Pak Karso."

Agnes masih ragu, tapi ia melihat secercah harapan. "Baiklah. Anggap saja Anda benar. Kayu ini penyebab *errorlevel* 255. Tapi bagaimana dengan perintah `CHKDSK /F` itu? Apa hubungannya?"

Mereka kembali menatap layar DOS. `C:\>_`

"Mungkin," Agnes mulai berpikir keras, "Mungkin `CHKDSK /F` tidak hanya memeriksa disk. Mungkin perintah itu, pada sistem ini, juga mengirimkan sinyal *reset* atau kalibrasi ulang ke kartu *co-processor* itu? Seperti... menyuruhnya untuk 'melupakan' data anomali dari sesi sebelumnya dan memulai dengan basis data sensor yang bersih?"

"Jadi," Basuki mencoba memahami, "Setiap kali mesin ini mengukir kayu jelek, sensornya jadi 'bingung'. Dan `CHKDSK /F` itu seperti... obat sakit kepala digital untuk si sensor?"

"Analogi yang... menarik," kata Agnes. "Tapi mungkin mendekati kebenaran. Ini menjelaskan mengapa Van Der Putter bersikeras menjalankannya setiap pagi. Dia tahu sistemnya rentan terhadap 'kebingungan sensorik' jika materialnya tidak sempurna."

Tiba-tiba Agnes menunjuk ke Pahat Perasa di tangan Basuki. "Pahat itu... ujungnya sangat halus. Terbuat dari apa?"

Basuki memeriksanya. "Entahlah. Semacam logam keras. Sangat tua."

Agnes mendekat, mengamati ujung pahat itu dengan seksama. "Bentuknya... presisinya... Pak Basuki, apakah Anda pernah menggunakan pahat ini untuk... membersihkan ujung sensor piezoelektrik di lengan robotik itu?"

Basuki tertegun sejenak. "Membersihkan? Tidak sengaja mungkin pernah. Kadang ada serbuk kayu menempel di sana. Saya mungkin pernah mencongkelnya pelan pakai ini."

Mata Agnes melebar di balik kacamatanya. "Ya Tuhan! Jangan-jangan... jangan-jangan pahat ini bukan sekadar 'Pahat Perasa'! Jangan-jangan ini adalah alat kalibrasi manual yang hilang untuk sensor piezoelektrik itu! Bentuk ujungnya mungkin dirancang khusus untuk menyetel ulang atau membersihkan permukaan sensor dengan cara yang sangat spesifik!"

Pahat tua warisan kakeknya. Detail yang tampak tidak relevan, tersembunyi di antara alat-alat lain. Kini, pahat itu mungkin menjadi kunci untuk menjinakkan MUPO-7.

## Bab Tiga: Kebenaran di Balik Prompt C:\>

Dengan teori baru yang melibatkan kayu berkualitas rendah dan pahat kalibrasi yang menyamar, Basuki dan Agnes memutuskan untuk melakukan eksperimen terkontrol. Pertama, Basuki mengganti balok kayu di MUPO-7 dengan sepotong Jati Kualitas Prima dari stok Pak Karso. Kedua, sebelum memulai, Agnes dengan hati-hati menggunakan ujung 'Pahat Perasa' untuk membersihkan permukaan kecil yang tampak seperti lensa di ujung pahat robotik, sesuai hipotesisnya bahwa itu adalah sensor piezoelektrik. Ketiga, mereka menjalankan `CHKDSK /F` sesuai instruksi Tuan Van Der Putter. Layar menampilkan pesan singkat tentang beberapa *lost cluster* yang diperbaiki (yang aneh, karena mereka belum melakukan apa pun yang bisa merusaknya), lalu kembali ke prompt `C:\>`.

"Baiklah," kata Agnes, mengambil disket instruksi terbaru (kali ini untuk ukiran Naga Jawa yang rumit). "Kita coba lagi. Masukkan perintahnya, Pak Basuki."

Dengan sedikit gentar, Basuki mengetik: `UKIR.BAT /pola:NAGAJAWA /detail:TINGGI /kecepatan:SEDANG`. Ia menekan Enter.

Mesin berderit hidup. Kipas di unit sistem meraung sedikit lebih keras. Lengan robotik bergerak dengan keanggunan yang mengejutkan, mendekati balok kayu jati. Pahat mini mulai berputar, lalu menyentuh permukaan kayu. Kali ini, tidak ada suara aneh. Tidak ada gerakan tersendat. Hanya suara konsisten kayu yang dipahat dengan presisi tinggi.

Mereka berdua menahan napas, mengamati proses itu selama hampir satu jam. Lengan robotik menari di atas kayu, mengukir sisik naga, kumis meliuk, dan mata yang tampak hidup. Tidak ada tanda-tanda kentang penyok atau gurita kejang. Tidak ada `Errorlevel 255`. Tidak ada `UKIR_ULANG_KEPALANYA`.

Ketika mesin akhirnya berhenti dan lengan robotik kembali ke posisi istirahat, yang tersisa di atas meja adalah ukiran Naga Jawa yang indah dan sempurna. Detailnya luar biasa, bahkan lebih halus dari yang bisa Basuki capai dengan tangan.

"Berhasil!" seru Basuki, nyaris tidak percaya. "Kayunya! Dan pahat ini!" Ia mengangkat Pahat Perasa dengan penuh kemenangan.

Agnes tersenyum, kali ini senyum yang lebih lebar dan tulus. "Kombinasi keduanya, sepertinya. Kayu yang tepat, sensor yang dikalibrasi dengan benar—meskipun menggunakan alat yang tidak konvensional—dan prosedur `CHKDSK /F` yang misterius itu."

Namun, Agnes masih merasa ada yang belum selesai. "Tapi tetap saja aneh. Mengapa Tuan Van Der Putter membuat sistem yang begitu rumit dan rentan? Mengapa menggunakan DOS? Dan apa sebenarnya fungsi `CHKDSK /F` itu?"

Ia kembali duduk di depan monitor, rasa penasarannya terusik. Ia mulai memeriksa file-file di direktori `C:\UTIL` yang disebutkan dalam `AUTOEXEC.BAT`. Ada beberapa program utilitas DOS standar, tapi juga beberapa file `.EXE` dan `.COM` dengan nama-nama aneh: `KALIBRASI_SONIK.EXE`, `RESET_MIKRO.COM`, `VANPUTTER_DIAG.EXE`.

"Tuan Van Der Putter bilang file `RAHASIA_VANPUTTER.DAT` itu utilitas diagnostik internal," gumam Agnes. "Tapi itu file `.DAT`, bukan `.EXE`. Itu data, bukan program." Ia berpikir sejenak. "Kecuali... kecuali program diagnostik sebenarnya adalah `VANPUTTER_DIAG.EXE`, dan file `.DAT` itu berisi parameter atau... log?"

Ia menavigasi ke direktori `C:\UKIR` dan mengetik `TYPE RAHASIA_VANPUTTER.DAT`. Layar kembali menampilkan karakter-karakter aneh, tapi kali ini Agnes melihat pola. Ada timestamp, diikuti oleh serangkaian angka heksadesimal, dan kadang-kadang pesan singkat seperti `SENSOR_OK`, `ANOMALI_RINGAN`, `MATERIAL_DITOLAK`, dan `ERROR_255_TERCATAT`.

"Ini log!" seru Agnes. "Setiap kali mesin berjalan, ia mencatat status sensor dan potensi kesalahan ke file ini!"

Basuki mendekat. "Jadi, Tuan Van Der Putter bisa tahu kalau saya pakai kayu jelek?"

"Tepat," kata Agnes. "Tapi ada yang lebih aneh." Ia menggulir ke bawah log tersebut. "Lihat entri-entri setelah `CHKDSK /F` dijalankan. Selalu ada baris ini: `LOG_RESET_EXTERNAL_SIGNAL`. Dan setelahnya, kadang muncul: `PARAM_TMP_FLUSHED`."

Agnes terdiam, otaknya bekerja cepat. `CHKDSK /F`... perintah untuk memeriksa *file system*. Apa hubungannya dengan sinyal eksternal atau membersihkan parameter sementara? Kecuali...

"Ya Tuhan," bisik Agnes. "Ini... ini jenius sekaligus gila. Saya rasa saya tahu apa yang terjadi."

"Apa?" tanya Basuki tidak sabar.

"`CHKDSK /F`," jelas Agnes, "secara inheren melakukan banyak operasi baca/tulis intensif ke *drive*. Pada sistem kuno seperti ini, operasi tersebut bisa menimbulkan fluktuasi daya atau *noise* elektronik yang signifikan pada bus ISA tempat kartu *co-processor* itu terpasang."

"Jadi?"

"Jadi," lanjut Agnes, matanya bersinar karena penemuan, "Tuan Van Der Putter atau siapapun yang merancang sistem ini, memanfaatkan *noise* elektronik yang dihasilkan oleh `CHKDSK /F` sebagai *sinyal pemicu* non-standar! Kartu *co-processor* itu mendeteksi pola *noise* spesifik dari `CHKDSK /F` dan menginterpretasikannya sebagai perintah untuk mereset log internalnya (`LOG_RESET_EXTERNAL_SIGNAL`) dan membersihkan data sensor anomali yang tersimpan sementara (`PARAM_TMP_FLUSHED`)!"

Basuki tampak bingung. "Jadi... perintah untuk memperbaiki disk sebenarnya dipakai untuk 'membersihkan' otak si mesin ukir pakai sengatan listrik kecil?"

"Secara metaforis, ya!" kata Agnes. "Ini adalah *hack* perangkat keras yang sangat cerdik dan sangat tidak ortodoks. Menggunakan efek samping dari perintah sistem operasi standar untuk mengontrol perangkat keras kustom. Tidak heran manualnya tidak menjelaskan ini secara gamblang. Ini bukan fitur standar DOS!"

Misteri `CHKDSK /F` terpecahkan. Itu bukan sekadar ritual pemeliharaan disk, melainkan bagian integral dari mekanisme kalibrasi ulang sensor mesin, dipicu oleh efek samping elektronik dari perintah DOS kuno.

Kini tinggal satu pertanyaan: *mengapa*? Mengapa Tuan Van Der Putter repot-repot membuat sistem yang begitu eksentrik?

Saat itulah Agnes, sambil iseng menggulir log `RAHASIA_VANPUTTER.DAT` lebih jauh ke belakang, menemukan sesuatu yang membuatnya terdiam. Di antara catatan `SENSOR_OK` dan `ANOMALI_RINGAN`, ada entri-entri yang berbeda.

`PROSES_KUNCI_ALPHA_OK`
`PROSES_KUNCI_BETA_GAGAL_MATERIAL`
`PROSES_KUNCI_GAMMA_OK`
`PROSES_KUNCI_DELTA_TERCATAT_ERROR_255`

"Kunci?" gumam Agnes. "Kunci Alpha, Beta, Gamma, Delta?"

Ia menoleh ke ukiran Naga Jawa yang baru selesai. Tampak sempurna sebagai karya seni. Tapi jika dilihat lebih dekat, pada sudut tertentu, di bawah cahaya tertentu... ada beberapa tonjolan dan lekukan di bagian dasarnya yang tampak terlalu geometris, terlalu presisi, bahkan untuk seekor naga mitologis. Bentuknya samar-samar menyerupai... gigi-gigi sebuah kunci yang sangat rumit?

"Pak Basuki," kata Agnes pelan. "Saya rasa... saya rasa ini bukan sekadar ukiran."

Basuki mendekat, menyipitkan matanya pada dasar ukiran naga itu. "Maksud Anda...?"

"Saya rasa," lanjut Agnes, "Tuan Van Der Putter tidak memesan karya seni. Dia memesan... kunci. Kunci mekanis yang sangat kompleks, disamarkan sebagai ukiran kayu. Setiap ukiran yang 'berhasil' mungkin adalah bagian dari sistem keamanan yang lebih besar. Dan mesin MUPO-7 ini, dengan sensor piezoelektrik super sensitif dan algoritma dinamisnya, adalah satu-satunya cara untuk memastikan presisi absolut yang dibutuhkan untuk membuat kunci-kunci ini berfungsi."

Mereka berdua menatap ukiran naga itu dengan pandangan baru. Bukan lagi sekadar mahakarya kayu jati, tapi sebuah artefak fungsional yang rumit, lahir dari perkawinan aneh antara seni pahat tradisional dan logika digital era DOS. Misteri itu mungkin terpecahkan, tetapi meninggalkan lebih banyak pertanyaan tentang Tuan Grimbaldus Van Der Putter dan kunci-kunci apa yang hendak ia buka dengan ukiran-ukiran ini.

Di sudut ruangan, monitor MUPO-7 menampilkan prompt `C:\>` yang tenang, seolah menyimpan lebih banyak rahasia di balik kedipan kursor hijaunya.

---
**Illustration:** "An old, beige 1980s computer with a bulky CRT monitor displaying a green `C:\>` DOS prompt sits in a dusty traditional wood carving workshop filled with wood chips. Next to the computer, a robotic arm awkwardly holds a miniature chisel over a half-finished, absurdly distorted wooden carving of a mythical creature that looks like a potato octopus. A grumpy, traditional woodcarver glares at the machine with disdain, while a young, nerdy woman with thick glasses excitedly points at the DOS screen, seemingly explaining something complex. In the foreground, an ancient, finely crafted chisel with an ebony handle lies on a workbench, subtly gleaming."