# Pemformatan Ulang Kepala Pelanggan

Di sebuah gang sempit yang aromanya merupakan perpaduan kompleks antara knalpot bajaj, melati layu, dan janji-janji politisi yang menguap, berdirilah sebuah entitas usaha yang menentang hukum fisika dan tren tata rambut modern: Salon "Potong Komando". Dari luar, tempat itu tampak seperti toko kelontong yang menyerah pada nasib, tetapi plang kayu lapuk dengan ukiran kikuk bertuliskan "Potong Komando: Di Sini Rambut Anda Di-COMPILE, Bukan Dipotong" memberikan sedikit petunjuk tentang keanehan di dalamnya. Di sinilah takdir, atau mungkin hanya kebetulan statistik murni, membawa Bambang Purnomo, seorang pria paruh baya dengan keinginan sederhana: potongan rambut yang tidak membuatnya tampak seperti korban kecelakaan industri tekstil.

## Babak Pertama: Inisialisasi Sesi Potong

"Permisi?" Suara Bambang sedikit ragu saat mendorong pintu reyot yang berbunyi seperti modem dial-up sekarat. Interior salon remang-remang, diterangi cahaya kehijauan dari sebuah monitor tabung kuno yang bertengger di atas meja kerja penuh kabel kusut dan disket lima seperempat inci. Udara di dalam terasa berat, mengandung debu masa lalu dan ozon dari perangkat elektronik yang bekerja terlalu keras.

Di balik monitor, seorang pria kurus dengan kacamata tebal yang melorot di hidungnya mendongak. Ini adalah Pak Promptono, sang maestro di balik "Potong Komando", seorang mantan programmer COBOL yang menemukan panggilan sejatinya (atau setidaknya, satu-satunya panggilan yang tersisa setelah perusahaannya bangkrut akibat Y2K yang ternyata tidak sedramatis perkiraannya) dalam seni modifikasi folikel.

"Selamat datang di command prompt kehidupan," sambut Pak Promptono dengan nada datar yang biasa digunakan untuk membacakan pesan error. "Ada yang bisa di-input? Maksud saya, ada yang bisa dibantu?"

Bambang mengerjap. "Saya... saya mau potong rambut, Pak."

Pak Promptono mengangguk pelan, seolah permintaan itu adalah sebuah variabel yang perlu dideklarasikan. "Tentu. Silakan duduk di *hardware interface unit*," katanya sambil menunjuk kursi pangkas kulit imitasi yang robek di beberapa bagian, memperlihatkan busa kekuningan yang tampak mencurigakan. "Nama direktori?"

"Maaf?" Bambang bingung.

"Nama Anda, Tuan. Untuk membuat direktori kerja di *head-drive* Anda."

"Oh. Bambang. Bambang Purnomo."

Pak Promptono mengetik dengan sepuluh jari di keyboard mekanik yang berbunyi klik-klak memuaskan. Di layar hijau, muncul teks:
`C:\PELANGGAN> MD BAMBANG_P`
`C:\PELANGGAN> CD BAMBANG_P`
`C:\PELANGGAN\BAMBANG_P>`

"Baik, direktori `BAMBANG_P` sudah dibuat dan aktif," gumam Pak Promptono. "Sekarang, spesifikasi *output* yang diinginkan? Apakah kita akan melakukan `FORMAT` total, `COPY` gaya dari *template* yang ada, atau hanya `EDIT` beberapa *file* yang tidak diinginkan?"

Bambang menelan ludah. Dia hanya ingin dirapikan sedikit. "Eh, yang biasa saja, Pak. Pendek di samping, atasnya agak panjang sedikit. Yang rapi."

Pak Promptono manggut-manggut lagi, jarinya melayang di atas keyboard. "Ah, permintaan standar. `STYLE = DEFAULT_RAP`. Akan saya proses. Harap tunggu sementara sistem melakukan `CHKDSK` pada *scalp partition* Anda untuk memeriksa *bad sectors* atau *cross-linked follicles*." Ia mengambil sebuah alat aneh yang tampak seperti sisir yang disambungkan ke kabel paralel dan mulai menyisirkannya pelan ke rambut Bambang. Monitor mengeluarkan bunyi 'bip' beberapa kali.

Di sudut ruangan, seorang pemuda bernama Wawan Giga, asisten Pak Promptono yang malang, sedang berusaha keras menyapu potongan rambut dari lantai menggunakan sapu ijuk biasa, bukan *vacuum cleaner* berlabel "DEFRAG_LANTAI.EXE" yang selalu rusak. Wawan kadang berpikir untuk kabur dan bekerja di warung kopi kekinian, tapi entah kenapa, ada daya tarik aneh dalam menyaksikan bosnya mencoba menerapkan logika `IF-THEN-ELSE` pada masalah rambut bercabang.

## Babak Kedua: Perintah Tak Dikenal dan Variabel Liar

Pak Promptono meraih sebuah disket dari tumpukan berdebu. Labelnya ditulis tangan dengan spidol permanen: "GAYA_RAMBUT_STD_V2.FLP". Ia memasukkannya ke dalam *drive* A: yang berbunyi mengerang protes.

`C:\PELANGGAN\BAMBANG_P> A:`
`A:\> DIR *.STY`

Layar menampilkan daftar file: `KLASIK.STY`, `CEPAK.STY`, `AGAK_GONDRONG.STY`, `ACAK_SENI.STY`.

"Hmm, `DEFAULT_RAP` tidak ada dalam daftar *style sheet* standar di disket ini," gumam Pak Promptono. "Mungkin ada di disket 'RAHASIA_BELAKANG.IMG' itu?" Ia melirik sekilas ke sebuah disket lain yang tergeletak sendirian di sudut meja, labelnya tampak lebih rapi dan sedikit misterius. Tapi ia menggeleng. "Tidak, itu untuk kasus darurat saja. Kita coba modifikasi `KLASIK.STY`."

Ia mulai mengetik serangkaian perintah yang membingungkan bagi siapa pun kecuali dirinya sendiri.
`A:\> COPY KLASIK.STY C:\PELANGGAN\BAMBANG_P\TEMP.STY`
`A:\> C:`
`C:\PELANGGAN\BAMBANG_P> EDIT TEMP.STY`

Layar berubah menjadi editor teks biru sederhana, menampilkan serangkaian kode dan angka yang tampaknya mewakili koordinat dan sudut pemotongan. Pak Promptono mulai mengedit, sesekali bergumam, "Parameter Samping Kiri = 0.5 cm, Toleransi = 0.01 mm... Poni depan, *trim* 15 derajat... Variabel `BELAKANG_BAWAH` perlu di-`NULL`-kan sedikit..."

Bambang mulai merasa gelisah. Udara semakin pengap, dan bunyi klik-klak keyboard terdengar seperti hitungan mundur menuju bencana gaya rambut. "Pak, yakin ini cara yang benar?"

"Tentu saja!" jawab Pak Promptono tanpa mengalihkan pandangan dari layar. "Metode manual itu penuh *human error*. Dengan sistem ini, presisi terjamin. Kecuali jika ada *bug* dalam *compiler* gunting saya, tentu saja." Ia menepuk sebuah gunting besar yang terhubung dengan kabel ke sebuah kotak misterius di bawah meja.

Tiba-tiba, layar berkedip dan menampilkan pesan merah menyala:
`Bad command or file name`
`C:\PELANGGAN\BAMBANG_P>`

Pak Promptono membeku. "Ah. Ini tidak terduga." Ia menekan beberapa tombol. Bunyi bip error terdengar berulang kali. "Sistem tampaknya menolak parameter `PONI_AGAK_PANJANG`. Mungkin konflik dengan *library* `TELINGA_TERLIHAT.DLL`?"

Wawan Giga mendekat dengan hati-hati. "Pak, mungkin... mungkin pakai sisir sama gunting biasa aja? Biar saya bantu?"

"Jangan ganggu proses *debugging*!" sentak Pak Promptono. "Ini masalah logika, bukan sekadar soal memotong! Mungkin variabelnya *overflow*? Atau kita perlu `REBOOT` kepala pelanggan?"

Bambang membelalak. "`REBOOT` kepala saya?!"

"Tenang, itu istilah teknis," kata Pak Promptono, meskipun tidak terdengar meyakinkan. Ia mencoba perintah lain.
`C:\PELANGGAN\BAMBANG_P> FORMAT C:\RAMBUT /Q /STYLE:COBA_LAGI`

Layar menampilkan: `WARNING: All data on non-removable disk C:\RAMBUT will be lost! Proceed with Format (Y/N)?`

Sebelum Pak Promptono sempat menekan 'Y', Wawan dengan panik mencabut salah satu kabel yang terhubung ke kursi. Layar menjadi hitam sejenak, lalu menampilkan pesan: `Non-System disk or disk error. Replace and press any key when ready`.

"Wawan! Apa yang kamu lakukan?! Kamu menyebabkan *system crash*!" seru Pak Promptono.

"Maaf, Pak! Tapi tadi Bapak hampir format rambut Pak Bambang!" balas Wawan, memegang kabel yang baru dicabutnya seperti jimat pelindung. Kabel itu ternyata menghubungkan kursi ke unit sensor aneh yang Pak Promptono sebut 'Head Geometry Scanner'.

## Babak Ketiga: Krisis Kompatibilitas dan Solusi Tak Terduga

Suasana di salon menjadi tegang. Bambang duduk kaku di kursi, separuh rambutnya tercukur aneh mengikuti parameter `KLASIK.STY` yang belum selesai, separuh lagi masih gondrong tak beraturan. Ia tampak seperti perpaduan antara anggota dewan terhormat dan landak korban tabrak lari. Pak Promptono mondar-mandir gelisah, bergumam tentang *interrupt request* yang tidak valid dan pentingnya *backup* rutin.

"Bagaimana ini, Pak?" tanya Bambang dengan suara bergetar. "Besok saya ada rapat penting dengan investor dari Swedia!"

"Tenang, Tuan Bambang. Setiap masalah teknis pasti ada solusinya. Mungkin kita perlu *downgrade* ke versi sistem yang lebih stabil," kata Pak Promptono, mulai mencari-cari tumpukan disket lain yang lebih tua. "Ah, ini dia! 'Folikel DOS 1.0'. Mungkin tidak secanggih yang baru, tapi lebih bisa diandalkan."

Saat Pak Promptono sibuk mencoba menyalakan kembali komputernya dan membujuk *drive* A: untuk membaca disket kuno itu, Wawan mendekati Bambang dengan membawa sisir dan gunting biasa. "Pak, biar saya rapikan sedikit sementara Pak Promptono sibuk," bisiknya.

Dengan gerakan cepat dan cekatan, Wawan mulai merapikan bagian-bagian rambut Bambang yang paling kacau, mencoba menyamarkannya sebaik mungkin. Ia bukan ahli, tapi setidaknya ia tahu dasar-dasar potong rambut konvensional.

Sementara itu, Pak Promptono berhasil menjalankan `Folikel DOS 1.0`. Layar kini menampilkan antarmuka yang lebih sederhana, hanya teks putih di latar belakang hitam.
`A:\> SET HAIR_MODE=SAFE`
`A:\> TRIM /SIDE:LEFT /LENGTH:SHORT`
`A:\> TRIM /SIDE:RIGHT /LENGTH:SHORT`

Ia mengambil gunting 'terkompilasi'-nya lagi, tapi kali ini gerakannya lebih kaku dan terbatas, seolah mengikuti instruksi yang sangat mendasar. Hasilnya... tidak lebih baik. Potongan di sisi kiri dan kanan jadi rata seperti tembok, kontras dengan bagian atas yang masih belum tersentuh Wawan sepenuhnya.

"Sempurna!" seru Pak Promptono. "Mode aman memang membatasi kreativitas, tapi hasilnya konsisten! Sekarang tinggal bagian atas..."

Tepat saat itu, pintu salon terbuka lagi. Seorang wanita perlente dengan kacamata hitam besar dan tas tangan bermerek (palsu, tapi sangat meyakinkan) masuk. "Permisi, apakah ini Salon 'Potong Komando'? Saya Ibu Surtini. Saya dengar di sini bisa membuat gaya rambut *avant-garde*?"

Pak Promptono langsung berbinar. "Tentu saja, Nyonya! Kami baru saja berhasil menjalankan *upgrade* ke sistem operasi rambut terbaru... eh, maksud saya, kami selalu siap dengan inovasi! Silakan duduk di *hardware interface* kedua!" Ia menunjuk kursi lain yang kondisinya sedikit lebih baik.

"Saya mau gaya 'Asimetris Dekonstruksi Postmodern dengan Sentuhan Fragmentasi Digital'," kata Ibu Surtini sambil menunjukkan gambar dari majalah fashion luar negeri yang tampak mustahil diwujudkan di dunia nyata, apalagi dengan teknologi Pak Promptono.

Pak Promptono menatap gambar itu, lalu ke layarnya, lalu ke tumpukan disketnya. Matanya tertuju pada disket berlabel "RAHASIA_BELAKANG.IMG". Sebuah ide gila (atau mungkin satu-satunya ide yang tersisa) muncul di benaknya.

"Wawan!" panggilnya. "Ambil disket 'RAHASIA_BELAKANG.IMG' itu! Mungkin... mungkin ini saatnya!"

Wawan mengambil disket itu dengan ragu. Labelnya memang rapi, tapi ada coretan kecil di sudutnya yang tampak seperti gambar kucing sederhana.

Pak Promptono memasukkan disket itu ke *drive* A:. Ia mengetik perintah:
`A:\> LOAD SECRET.EXE /TARGET:BAMBANG_P /OVERRIDE_SAFETY`

Layar berkedip-kedip liar. Komputer mengeluarkan serangkaian bunyi bip aneh yang ritmis. Gunting di tangan Pak Promptono mulai bergerak sendiri dengan pola yang tidak terduga. Ia mendekati Bambang yang pasrah.

"Pak, tunggu!" seru Bambang. "Saya tidak mau gaya Fragmentasi Digital!"

"Ini bukan untuk Anda, ini... ini semacam *patch* untuk memperbaiki kerusakan tadi!" dalih Pak Promptono, matanya terpaku pada layar yang kini menampilkan... serangkaian karakter ASCII yang membentuk gambar kucing sedang duduk.

Gunting itu bergerak cepat di atas kepala Bambang, mengikuti pola aneh di layar. Helai-helai rambut berjatuhan. Wawan dan Ibu Surtini menatap dengan mulut ternganga.

Setelah beberapa menit yang terasa seperti keabadian dalam mode *turbo*, gunting itu berhenti. Pak Promptono menekan `ESC`. Layar kembali ke *prompt* `A:\>`.

Ada keheningan sesaat. Bambang takut membuka mata. Wawan perlahan mengambil cermin.

"Lihat, Pak Bambang," kata Wawan ragu.

Bambang membuka matanya. Di cermin, ia melihat pantulan kepalanya. Rambutnya... kini terpangkas membentuk pola pikselated yang aneh, membentuk siluet kasar seekor... kucing? Ya, tidak salah lagi. Itu adalah gambar kucing versi ASCII, diukir di rambutnya. Bagian sampingnya rata, bagian atasnya berpola kotak-kotak membentuk telinga, mata, dan kumis samar.

"Ini..." Bambang tidak bisa berkata-kata.

"Inovatif!" seru Ibu Surtini tiba-tiba. "Sangat meta! Sangat... *glitch art*! Saya mau yang seperti ini! Tapi versi anjing pudel!"

Pak Promptono menghela napas lega, menyeka keringat di dahinya. "Tentu saja bisa, Nyonya! Itu adalah *style* `ASCII_ART.PET`. Kebetulan `SECRET.EXE` itu adalah *random art generator* yang saya buat saat bosan dulu. Ternyata berguna juga."

## Babak Keempat: Kesimpulan yang Terfragmentasi

Bambang Purnomo keluar dari Salon "Potong Komando" satu jam kemudian. Rambutnya masih bergaya kucing ASCII. Anehnya, dalam perjalanan pulang, beberapa anak muda memujinya, menganggapnya sebagai gaya rambut *ironic retro-tech*. Ia bahkan mendapat diskon 50% dari Pak Promptono sebagai kompensasi "uji coba beta fitur baru". Investor dari Swedia keesokan harinya ternyata sangat terkesan dengan "keberanian artistik" Bambang, menganggapnya sebagai representasi pemikiran *out-of-the-box* yang mereka cari. Kesepakatan bisnis berjalan lancar.

Pak Promptono, setelah berhasil (dengan sedikit keberuntungan dan banyak perintah `DEBUG`) membuat gaya pudel ASCII untuk Ibu Surtini, memutuskan untuk menjadikan gaya rambut berbasis ASCII art sebagai spesialisasi barunya. Ia bahkan mulai mengerjakan "Folikel DOS 2.0: ASCII Art Edition".

Wawan Giga tetap bekerja di sana, kini bertugas sebagai *quality assurance* dan kadang-kadang harus diam-diam memperbaiki pola kucing yang sedikit miring menggunakan jepit rambut (*hardware override*, istilah Pak Promptono). Ia masih bermimpi tentang warung kopi, tapi entah kenapa, prospek melihat Pak Promptono mencoba men-`debug` rambut keriting menggunakan perintah `CHKDSK /F` terasa terlalu menghibur untuk dilewatkan.

Salon "Potong Komando" tetap berdiri di gang sempit itu, sebuah anomali dalam ruang dan waktu, sebuah bukti hidup bahwa dengan sedikit imajinasi (dan banyak perintah DOS yang salah), bahkan potongan rambut pun bisa menjadi sebuah petualangan absurd. Dan di suatu tempat di server data Pak Promptono (yang sebenarnya hanya tumpukan disket di laci), direktori `BAMBANG_P` kini berisi satu file: `KUCING_FINAL.STY`, menunggu untuk di-`COPY` ke pelanggan berikutnya yang bernasib sial... atau beruntung.

---
**Illustration:** "An old Indonesian man (Pak Promptono) frantically typing on a vintage beige computer keyboard connected to a CRT monitor displaying green DOS commands like 'FORMAT C:\\HAIR /STYLE:ASCII_CAT'. He wears thick glasses and a barber's apron. In the barber chair, a bewildered middle-aged customer (Pak Bambang) has his hair styled into a bizarre, blocky shape resembling an ASCII art cat. Floppy disks are scattered around. The scene is inside a small, cluttered, dimly lit Indonesian barbershop. Absurd, humorous, detailed, slightly retro-tech."