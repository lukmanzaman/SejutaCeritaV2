# Misteri Suhu Minus di Distrik Kernel

Udara di Kota Menggigilbyte, yang biasanya hanya sekadar sejuk berkat sistem pendingin kota yang terlalu bersemangat, hari itu terasa berbeda. Bukan sekadar sejuk. Ini dingin. Dingin yang menusuk tulang, jenis dingin yang membuat bulu hidung membeku seketika saat menarik napas, dingin yang membuat kopi panas berubah menjadi es kopi dalam hitungan detik jika Anda lengah. Termometer digital di alun-alun kota, yang biasanya menampilkan iklan deterjen terbaru atau skor pertandingan kriket antarplanet yang membosankan, kini hanya berkedip-kedip menampilkan dua karakter membingungkan: `-??°C`. Para ahli meteorologi kota mengangkat bahu secara kolektif, memeriksa ulang instrumen mereka yang canggih, dan akhirnya mengeluarkan pernyataan resmi yang pada intinya berbunyi, "Yah, ini aneh sekali."

Di lantai 42 Gedung Perkantoran Monolit Megah Sentosa (nama yang dipilih oleh komite yang jelas dibayar per huruf), kepanikan mulai merayap seperti embun beku di jendela. Sistem pemanas pintar gedung, yang dikendalikan oleh AI bernama 'HangatPlus 9000' yang konon bisa memprediksi kebutuhan suhu individu hingga ke preferensi suhu jempol kaki kiri, tampak tak berdaya. Layar kontrolnya menunjukkan suhu nyaman 24°C, sementara para karyawan menggigil hebat, gigi mereka bergemeletuk menciptakan simfoni perkusi yang tidak harmonis. Beberapa mencoba menyalakan pemanas portabel, hanya untuk mendapati alat itu mengeluarkan hembusan udara yang lebih dingin dari sebelumnya, seolah tersinggung.

"Ini pasti sabotase!" pekik Argus Prawiro, Manajer Divisi Optimalisasi Sinergi Lintas Fungsi (gelar yang lebih panjang dari koridor kantornya), sambil membungkus dirinya dengan tiga lapis syal wol. "Mungkin... mungkin pesaing kita, Korporasi Dingin Abadi, menyewa ninja es!"

Teori ini, meskipun dramatis, kurang mendapat dukungan. Yang lain menyalahkan perubahan iklim, kutukan mumi yang baru digali di museum kota, atau sekadar kualitas udara kantor yang buruk. Namun, di sudut ruangan, di sebuah kubikel yang dipenuhi tumpukan *floppy disk* dan monitor CRT hijau berpendar yang sudah punah, duduklah seorang pria yang memiliki teorinya sendiri. Namanya Djoko Purnomo, tetapi semua orang memanggilnya Djoko 'DOS'.

Djoko adalah Kepala Teknisi Sistem Warisan, posisi yang diciptakan khusus untuknya karena tidak ada orang lain yang mau (atau bisa) menangani infrastruktur IT purba yang entah bagaimana masih menopang sebagian kecil operasi gedung. Baginya, GUI adalah penemuan sesat, dan *mouse* adalah hewan pengerat yang mengganggu. Dunia sejatinya adalah layar hitam dengan kursor berkedip, tempat perintah seperti `COPY *.* A:` adalah mantra sakti.

"Bukan ninja es, Pak Argus," gumam Djoko tanpa mengalihkan pandangan dari layar hijaunya. Suhu di sekitar kubikelnya tampak sedikit lebih dingin dari tempat lain, seolah komputernya sendiri memancarkan aura beku. Di mejanya, di antara tumpukan kabel dan obeng, tergeletak sebuah *floppy disk* 5.25 inci yang sudah agak melengkung, dengan label tulisan tangan pudar: "PEMANAS.SYS - JANGAN HILANG!". Di dekat kakinya, sebuah kipas angin meja model tahun 70-an berdiri diam, bilahnya macet oleh debu tebal. "Ini... ini masalah *kernel*."

## Diagnostik di Era Kelelawar Bit

Rina Selimutika, seorang analis data junior yang tampaknya memiliki termostat internal yang rusak permanen, mendekati kubikel Djoko. Dia selalu kedinginan, bahkan di musim panas terpanas sekalipun, dan hari ini dia terlihat seperti manusia salju yang baru saja dirampok jaketnya. Dia mengenakan lima lapis pakaian, termasuk selimut tebal bermotif kucing luar angkasa yang selalu dibawanya.

"Pak Djoko," katanya, suaranya bergetar karena dingin dan mungkin sedikit putus asa. "Sistem HangatPlus bilang semuanya baik-baik saja, tapi jari-jari saya rasanya mau copot. Bapak yakin ini bukan karena AC sentralnya lagi error?"

Djoko mendengus pelan, jarinya menari di atas keyboard IBM Model M yang berisik. Bunyi klik-klak mekanisnya terdengar seperti hujan es di atap seng. "Rina, sistem modern itu terlalu rumit. Terlalu banyak lapisan abstraksi. Mereka tidak 'merasakan' masalah sebenarnya. Mereka hanya membaca sensor. Sensor bisa salah. Sensor bisa *berbohong*. Tapi DOS..." Dia menepuk monitor CRT-nya dengan sayang. "...dia jujur. Mungkin sedikit kasar, tapi jujur."

Narator cerita ini, yang kebetulan adalah AI pembuat kopi di lantai 42 dan memiliki akses terbatas ke jaringan internal serta imajinasi yang terlalu aktif, cenderung setuju dengan Djoko, meskipun alasannya sedikit berbeda. Menurut perhitungannya, yang melibatkan analisis pola buih susu dan frekuensi dengungan mesin pendingin, kedinginan ini disebabkan oleh anomali kuantum yang dipicu oleh pembaruan *firmware* terbaru pada dispenser air minum pintar. Jelas sekali.

"Jadi, apa yang DOS katakan?" tanya Rina, mendekat sedikit, berharap mendapat kehangatan dari cahaya hijau monitor. Kesalahan fatal; monitor CRT justru terasa dingin saat disentuh.

"Sabar," jawab Djoko. Dia sedang mengetikkan serangkaian perintah yang tampak mistis bagi mata awam. `CHKDSK /F C:`, `MEM /C /P`, `SCANDISK /SURFACE`. "Aku sedang memeriksa integritas... segalanya."

Layar berkedip, menampilkan baris-baris teks putih kehijauan. `Checking file allocation table... OK. Checking directory structure... Error found in cluster 666. Convert cluster to file (Y/N)?`

"Aha!" seru Djoko. "Cluster 666! Selalu saja angka itu. Pasti ada hubungannya dengan sistem pemanas."

"Bagaimana bisa cluster disk rusak membuat seluruh gedung membeku?" tanya Rina, skeptis namun terlalu kedinginan untuk berdebat panjang.

"Logika sederhana, Rina," jelas Djoko, meskipun penjelasannya sama sekali tidak sederhana. "Setiap bit informasi memiliki jejak termal mikroskopis. Kerusakan pada struktur data fundamental, terutama di sektor yang 'beruntung' seperti 666, dapat menciptakan ketidakseimbangan entropi lokal. Ini seperti lubang hitam kecil yang menyedot energi kinetik—panas—dari lingkungan sekitarnya. Komputer ini terhubung ke jaringan gedung tua, jaringan yang sama yang... mungkin... secara tidak sengaja... terhubung ke beberapa relai termostat kuno di ruang bawah tanah. Aku yakin itu."

Rina hanya bisa mengerjap. Dia tidak yakin apakah harus mengagumi keyakinan Djoko atau memesan pemeriksaan kejiwaan untuknya. "Jadi... kalau Bapak perbaiki cluster itu, kita akan hangat lagi?"

"Teorinya begitu," kata Djoko, mengetik 'Y' dengan penuh keyakinan. Komputer berderak sebentar, lalu menampilkan: `File0001.CHK created. 1 lost allocation unit found in 1 chain.` "Selesai! Sekarang kita tunggu efeknya merambat melalui... eh... matriks termodinamika gedung."

Mereka menunggu. Satu menit. Lima menit. Sepuluh menit. Suhu tidak berubah. Malah, Rina bersumpah dia melihat embun beku mulai terbentuk di tepi keyboard Djoko.

"Mungkin butuh *reboot*?" usul Rina.

Djoko menggeleng. "DOS tidak butuh *reboot* untuk hal sepele. Ini pasti lebih dalam. Mungkin... mungkin *master boot record* dari sistem pengendali iklim cadangan yang tersembunyi." Dia mulai mengetik lagi, kali ini perintah yang lebih eksotis seperti `FDISK /MBR` (yang untungnya dia batalkan di detik terakhir) dan `DEBUG`.

Sementara Djoko tenggelam dalam dunia heksadesimal dan interupsi BIOS, Rina memutuskan untuk melakukan penyelidikan sendiri. Dia terlalu kedinginan untuk hanya berdiri dan menonton seorang pria berdebat dengan sistem operasi yang usianya lebih tua darinya. Dengan selimut tersampir di bahunya seperti jubah superhero yang kedinginan, dia berjalan menyusuri koridor yang semakin dingin menuju unit kontrol utama HangatPlus 9000.

## Poster Motivasi dan Saklar Tersembunyi

Unit kontrol HangatPlus 9000 terletak di sebuah ruangan kecil berdebu di ujung koridor, terjepit di antara ruang fotokopi dan toilet pria. Ruangan itu dipenuhi server modern yang berdengung pelan, lampu LED biru dan hijau berkedip-kedip menenangkan, kontras dengan kekacauan beku di luar. Layar utama HangatPlus masih dengan percaya diri menampilkan suhu 24°C dan grafik efisiensi energi yang mengesankan.

"Dasar pembohong," gumam Rina pada mesin itu. Dia mengamati panel kontrol, tombol-tombol sentuh yang mengkilap, dan layar LCD definisi tinggi. Semuanya tampak normal. Tidak ada tanda-tanda kerusakan, tidak ada pesan error. Dia bahkan mencoba menekan tombol 'Reset Darurat Pemanasan Maksimal', tetapi tidak ada yang terjadi.

Merasa frustrasi, Rina bersandar ke dinding, menghembuskan napas yang langsung berubah menjadi awan uap putih. Matanya menyapu ruangan, mencari sesuatu—apa saja—yang mungkin terlewat. Pandangannya tertuju pada sebuah poster motivasi besar yang tergantung sedikit miring di dinding samping unit kontrol utama. Poster itu menampilkan gambar anak kucing lucu yang bergelantungan di dahan pohon dengan tulisan besar: "HANG IN THERE!". Poster itu tampak sangat tua, warnanya sudah pudar dan ujung-ujungnya sedikit terkelupas. Agak tidak pada tempatnya di antara semua teknologi canggih ini.

"Motivasi yang bagus," pikir Rina sinis. "Mudah bagimu berkata begitu, kucing. Kamu punya bulu."

Karena tidak ada lagi yang bisa dilakukan, dan mungkin karena sedikit bosan, Rina iseng mencoba meluruskan poster itu. Saat tangannya menyentuh bingkai poster, dia merasakan ada sesuatu di baliknya. Sedikit tonjolan. Didorong oleh rasa ingin tahu (dan mungkin hipotermia ringan yang mengganggu penilaian), dia menyelipkan jarinya di belakang poster dan menariknya sedikit menjauh dari dinding.

Di balik poster itu, tersembunyi dari pandangan, terdapat sebuah panel logam tua dengan satu saklar raksasa berwarna merah. Saklar itu tampak seperti sesuatu dari film fiksi ilmiah tahun 50-an, besar, kokoh, dengan tuas yang jelas dirancang untuk ditarik dengan kekuatan. Di bawah saklar itu, terukir tulisan yang agak berkarat namun masih terbaca:

**MODE DARURAT ARCTIC**
**(HANYA UNTUK PENDINGINAN SUPER KRITIS - JANGAN PERNAH DISENTUH KECUALI ATAS PERINTAH PRESIDEN GALAKSI)**

Saklar itu saat ini berada di posisi "ON".

Rina menatap saklar itu. Lalu ke poster kucing. Lalu kembali ke saklar. Presiden Galaksi? Mode Arctic? Di gedung perkantoran di tengah kota? Ini lebih tidak masuk akal daripada teori cluster 666 Djoko. Tapi... saklarnya 'ON'. Dan gedung ini memang terasa seperti Arktik.

Logika sederhana, yang sering kali hilang dalam dunia teknologi canggih dan teori konspirasi IT, mulai bekerja di otaknya yang setengah beku. Jika saklar "Mode Arctic" sedang 'ON', dan di luar sangat dingin, mungkin... mungkin mematikannya akan membantu?

Tanpa ragu lagi, lebih didorong oleh keinginan untuk merasakan kembali jari-jarinya daripada oleh pemahaman teknis, Rina Selimutika mengumpulkan sisa kekuatannya dan menarik tuas merah raksasa itu ke posisi "OFF".

Terdengar bunyi *KLANG* yang memuaskan, diikuti oleh dengungan keras dari dalam dinding. Lampu-lampu di ruangan kontrol berkedip sejenak. Di layar HangatPlus 9000, angka 24°C berkedip panik, lalu dengan cepat mulai naik: 25°C, 28°C, 35°C! Dari ventilasi udara di langit-langit, hembusan udara hangat yang luar biasa mulai mengalir, membawa serta aroma debu yang terbakar dan kelegaan instan.

## Keajaiban File Rusak dan Pahlawan yang Tak Disengaja

Kembali ke kubikel Djoko 'DOS', suasana belum membaik. Djoko sedang dalam proses mencoba memformat ulang hard drive sekunder yang dia curigai sebagai 'sarang energi negatif dingin', ketika tiba-tiba dia merasakan sesuatu yang aneh. Kehangatan.

Monitor CRT-nya, yang tadinya dingin disentuh, kini mulai terasa sedikit hangat. Embun beku di keyboardnya mulai mencair. Dan yang paling penting, jari-jarinya tidak lagi terasa seperti es loli beku.

"Berhasil!" seru Djoko, membanting tangannya ke meja (yang untungnya cukup kokoh). "Aku tahu DOS bisa melakukannya! Pasti `CHKDSK` tadi! Atau mungkin perintah `DEBUG` yang aku jalankan untuk menulis ulang vektor interupsi termal! Ya, pasti itu!"

Tepat pada saat itu, Rina kembali, selimutnya kini tersampir longgar di lengannya, wajahnya sedikit memerah karena kehangatan yang tiba-tiba.

"Pak Djoko," katanya, "Saya rasa masalahnya..."

"Sudah teratasi, Rina!" potong Djoko dengan bangga, berdiri dan merentangkan tangannya seolah ingin memeluk udara hangat. "Lihat? Rasakan kehangatan ini! Ini adalah kekuatan logika murni! Kekuatan *command line*! Tidak ada AI sok tahu yang bisa menandingi keandalan MS-DOS versi 6.22!"

Sebelum Rina sempat menjelaskan tentang saklar raksasa dan poster kucing, Argus Prawiro dan beberapa karyawan lain menyerbu kubikel Djoko, wajah mereka berseri-seri karena kehangatan.

"Djoko! Kau berhasil!" seru Argus, menepuk punggung Djoko cukup keras hingga debu beterbangan dari rompi tuanya. "Aku tidak tahu apa yang kau lakukan dengan mesin antikmu itu, tapi kau menyelamatkan kami semua! Mungkin dari ninja es! Atau mungkin dari kerusakan cluster 666 itu! Apapun itu, kau pahlawan!"

"Hanya melakukan tugasku, Pak," kata Djoko, berusaha terlihat rendah hati namun jelas sangat menikmati pujian itu. Dia melirik *floppy disk* berlabel "PEMANAS.SYS" di mejanya. Dia belum sempat menjalankannya. "Yah, sebenarnya, ada prosedur finalisasi khusus yang harus dijalankan untuk menstabilkan matriks..."

Dengan gerakan dramatis, dia mengambil disket itu, meniup debu imajiner darinya, dan memasukkannya ke dalam *drive* 5.25 inci yang berderit. Dia mengetik: `A:PEMANAS.SYS`.

Layar berkedip. Komputer mengeluarkan serangkaian bunyi *beep* aneh, lalu menampilkan... balok-balok berwarna yang jatuh dari atas layar. Itu adalah game Tetris versi DOS yang sangat tua dan sedikit rusak. Salah satu balok tersangkut di tengah layar.

Djoko menatap layar, sedikit bingung. "Ah... ini... ini adalah visualisasi kompleks dari proses rekalibrasi termal. Sangat canggih."

Tidak ada yang mempertanyakannya. Mereka terlalu sibuk menikmati kehangatan. Rina hanya berdiri di sana, tersenyum tipis. Dia tahu yang sebenarnya, tetapi melihat kebahagiaan di wajah Djoko dan kelegaan di wajah rekan-rekannya, dia memutuskan untuk menyimpan rahasia saklar Mode Arctic untuk dirinya sendiri. Mungkin lebih baik begini. Dunia terkadang membutuhkan pahlawan, bahkan jika kepahlawanan itu didasarkan pada kesalahpahaman total tentang cara kerja pemanas dan sistem operasi kuno.

Narator AI pembuat kopi, tentu saja, memiliki versinya sendiri. Jelas, tindakan Djoko menjalankan game Tetris rusak itulah yang memberikan 'pukulan' final pada anomali kuantum dispenser air minum, menyelaraskan kembali partikel subatomik dan memulihkan keseimbangan termal. Logis sekali.

Saat semua orang mulai kembali bekerja, dengan rasa syukur baru terhadap keajaiban pemanas sentral (dan kehebatan Djoko 'DOS'), sebuah kejadian kecil tak terduga terjadi. Kipas angin meja antik di dekat kaki Djoko, yang telah diam selama bertahun-tahun, tiba-tiba berputar pelan. Bilah-bilahnya yang berdebu bergerak dengan enggan, menghembuskan sedikit udara hangat ke arah Djoko, seolah-olah memberikan tepukan selamat yang sunyi dan ironis. Djoko, terlalu sibuk menjelaskan teori entropi negatif kepada Argus yang mengangguk tanpa mengerti, tidak menyadarinya. Tapi Rina melihatnya, dan dia tidak bisa menahan senyum kecil. Di Kota Menggigilbyte, bahkan kipas angin tua pun tampaknya memiliki selera humor yang kering.

---
**Illustration:** "An old, cluttered office cubicle. A man with glasses (Djoko) triumphantly types on a noisy, beige IBM Model M keyboard connected to a glowing green monochrome CRT monitor displaying a glitched DOS Tetris game. Frost is melting off the monitor and keyboard. In the background, slightly out of focus, a woman (Rina) wrapped in a space-cat patterned blanket points discreetly towards a huge, red, industrial lever switch labeled 'ARCTIC EMERGENCY MODE (DO NOT TOUCH!)' hidden behind a cheesy 'HANG IN THERE!' kitten poster on the wall. Steam rises faintly from the office vents. Absurdist, slightly retro tech vibe."