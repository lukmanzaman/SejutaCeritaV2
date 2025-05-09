# Kode Sumber Sisik

## Keinginan Sederhana dan Teknologi Purba

Jarwo Pangkreas adalah pria yang mendambakan ketenangan. Bukan jenis ketenangan yang datang dari meditasi di puncak gunung atau memenangkan lotre (meskipun itu tidak akan ditolaknya), melainkan ketenangan sederhana yang diharapkan bisa ditemukan dalam gerakan lembut ikan hias yang berenang di akuarium. Setelah bertahun-tahun bergelut dengan kekacauan dunia modern – tenggat waktu yang mustahil, rapat daring yang membosankan, dan pilihan merek sereal sarapan yang membingungkan – Jarwo memutuskan bahwa solusi untuk kegelisahannya terletak pada dunia akuatik mini di ruang tamunya.

Visinya jelas: sebuah tangki kaca berisi air jernih, beberapa tanaman plastik hijau cerah (karena tanaman asli tampak terlalu banyak tanggung jawab), kerikil warna-warni yang menenangkan, dan seekor ikan tunggal yang tidak banyak menuntut. Seekor *Neon Tetra*, mungkin. Namanya Plip. Ya, Plip si *Neon Tetra* akan menjadi oasis kedamaiannya.

Namun, alam semesta, dalam kebijaksanaannya yang tak terbatas dan sering kali aneh, memiliki rencana lain untuk Jarwo Pangkreas. Rencana ini melibatkan toko barang bekas yang berdebu, harga yang mencurigakan murah, dan sebuah artefak teknologi yang seharusnya sudah lama beristirahat dengan tenang di museum sejarah komputasi.

Di sudut toko yang remang-remang, di antara tumpukan majalah lama dan kaki palsu manekin, Jarwo menemukan "Aquatix 3000". Itu bukan akuarium biasa. Di samping tangki kaca standar yang tampak cukup normal, terdapat sebuah unit kontrol terpisah: kotak logam berwarna krem kusam dengan layar CRT kecil berukuran diagonal mungkin tujuh inci, dan sebuah keyboard mekanis yang tombol-tombolnya sudah menguning seperti gigi perokok berat. Harganya? Lebih murah dari biaya makan siang untuk dua orang di warteg kelas menengah.

"Ini... ini apa?" tanya Jarwo pada pemilik toko, seorang pria tua dengan kacamata tebal yang sepertinya lebih tertarik pada lalat yang berdengung di dekat jendela.

"Oh, itu," kata pria itu, melambaikan tangannya dengan acuh tak acuh. "Aquatix 3000. Canggih pada masanya. Bisa atur suhu, lampu, filter, jadwal makan... semuanya otomatis. Pakai sistem operasi khusus."

"Sistem operasi?" Jarwo mengerutkan kening. Ia membayangkan antarmuka sentuh yang ramping atau aplikasi ponsel pintar.

"Ya," kata pemilik toko, menyeringai sedikit. "Sesuatu yang... klasik."

Meskipun ada sedikit keraguan – lampu peringatan kecil berkedip di suatu tempat di benaknya, mungkin di dekat lobus temporal kanannya – harga murah dan janji otomatisasi memenangkan Jarwo. Ia membayangkan dirinya bersantai di sofa, menyeruput teh hangat, sementara Aquatix 3000 dengan patuh merawat Plip. Transaksi dilakukan, dan Jarwo, dengan susah payah, membawa pulang akuarium futuristik-namun-kuno itu.

## Selamat Datang di FISH-DOS

Mempersiapkan Aquatix 3000 ternyata lebih rumit dari yang dibayangkan. Setelah mengisi tangki dengan air (yang memerlukan selang panjang dari kamar mandi dan beberapa tumpahan kecil yang membuat karpetnya berbau seperti kolam renang umum), memasang filter eksternal yang berisik, dan menata kerikil warna-warni dengan presisi seorang ahli bedah saraf, tibalah saatnya menyalakan unit kontrol.

Layar CRT kecil berkedip hidup dengan bunyi *bzzzt* yang memuaskan sekaligus mengkhawatirkan. Teks hijau berpendar muncul di latar belakang hitam pekat:

```
FISH-DOS v.1.03b (Finware Integrated System Handler - Disk Operating System)
Copyright (c) 1988, AquaLogicorp International
All Rights Reserved (Seriously, Don't Copy This)

Initializing Piscine Environment Matrix... OK
Checking Filter Integrity... Nominal
Calibrating Thermal Sensors... Within Acceptable Deviation
Verifying Nutrient Dispenser Alignment... Probably Fine
Current timezone: Pacific/Pago_Pago

Aquatic Command Interface Ready.

C:\FISH>_
```

Jarwo menatap layar itu dengan tatapan kosong. `C:\FISH>`? Pago-Pago? Ini lebih mirip sesuatu dari film peretas tahun 80-an daripada akuarium modern. Tidak ada ikon, tidak ada menu *drop-down*, hanya kursor hijau berkedip yang menunggu perintah dengan kesabaran tak terbatas dari sebuah mesin.

"Oke, Plip," gumam Jarwo pada kantong plastik berisi ikan *Neon Tetra* yang mengambang di permukaan air untuk aklimatisasi suhu. "Sepertinya kita punya sedikit... tantangan teknologi."

Plip, tentu saja, tidak menjawab. Ia hanya menatap Jarwo dengan tatapan khas ikan yang bisa diartikan sebagai kebingungan mendalam atau sekadar keinginan untuk mendapatkan makanan.

Jarwo duduk di depan keyboard antik itu. Tombol-tombolnya terasa berat dan mengeluarkan bunyi *klak* yang keras setiap kali ditekan. Ia mencoba mengetik "BANTUAN".

`Bad command or file name.`

Ia mencoba "MENU".

`'MENU' is not recognized as an internal or external command, operable program or batch file.`

"Oke, sistem operasi pintar," gerutu Jarwo. "Bagaimana cara memberimu makan, Plip?" Ia mencoba "MAKAN".

`Syntax error. Usage: FEED /QUANTITY=<pellets|flakes|bloodworms_frozen> /AMOUNT=<integer> [/TARGET=<all|specific_fish_ID>]`

Jarwo menghela napas. Ini akan lebih sulit dari yang ia kira. Ia melirik setumpuk *floppy disk* 5.25 inci yang ikut disertakan, berlabel "Manual Aquatix 3000 - Vol 1 s/d 12". Masalahnya, ia tidak punya *drive* untuk membaca disket setua itu.

Dengan sedikit coba-coba dan mengingat-ingat pelajaran komputer zaman sekolah dulu, Jarwo berhasil menemukan beberapa perintah dasar. `LIGHTS ON` menyalakan lampu LED di atas akuarium, meskipun warnanya tampak sedikit terlalu ungu. `FILTER START` mengaktifkan filter dengan suara gemericik yang menenangkan. Tapi bagaimana dengan jadwal? Bagaimana dengan suhu?

Ia mencoba `SET TEMP=26C`.

`Error: Temperature must be set in Fahrenheit. Use /SCALE=F parameter.`

"Kenapa harus Fahrenheit?!" keluh Jarwo. "Siapa yang merancang ini? Orang Amerika yang terobsesi dengan satuan imperial?"

Setelah konversi cepat menggunakan ponselnya (ironi yang tidak luput darinya), ia mengetik `SET TEMP=79 /SCALE=F`.

`Command successful. Current water temperature: 78.8°F. Target: 79.0°F. Please wait.`

Setidaknya itu berhasil. Ia berhasil memberi makan Plip dengan mengetik `FEED /QUANTITY=FLAKES /AMOUNT=3`, meskipun ia tidak yakin apakah tiga serpihan itu cukup atau terlalu banyak. Plip tampak senang-senang saja, berenang mengejar serpihan makanan dengan antusiasme yang hanya bisa dimiliki oleh makhluk dengan memori tiga detik.

Selama beberapa hari pertama, Jarwo merasa seperti seorang teknisi NASA yang mengendalikan probe luar angkasa, bukan sekadar pemilik ikan hias. Setiap tindakan memerlukan perintah baris yang tepat. Mengganti warna lampu? `LIGHTS /COLOR=BLUE`. Mengatur timer filter? `SCHEDULE FILTER /CLEAN_CYCLE=DAILY /START_TIME=03:00 /DURATION=60M`. Semuanya terasa berlebihan dan sangat tidak intuitif.

Di suatu tempat di bagian belakang unit kontrol, tersembunyi dari pandangan biasa, ada sebuah tombol fisik. Tombol merah besar yang menonjol, dilindungi oleh penutup plastik bening, dengan label yang dicetak tebal: **"PERINGATAN: JANGAN PERNAH DITEKAN KECUALI DALAM KONDISI DARURAT EKSTRIM DAN ANDA TELAH MEMPERSIAPKAN HANDUK."** Jarwo menganggapnya sebagai lelucon pengembang yang aneh, semacam *easter egg* era prasejarah digital. Ia memutuskan untuk mengabaikannya. Untuk saat ini.

## Konsultasi dengan Orakel Diskette

Masalah dimulai pada hari keempat. Jarwo bangun di tengah malam karena suara musik disko yang keras dan lampu warna-warni berkedip-kedip dari arah ruang tamu. Dengan panik, ia berlari keluar kamar, hanya untuk menemukan Aquatix 3000 sedang mengadakan pesta pribadi. Lampu LED-nya berkedip merah, biru, hijau, dan kuning dalam pola yang tampaknya acak, sementara speaker internal kecil (yang Jarwo bahkan tidak tahu ada) memainkan versi instrumental MIDI dari "Stayin' Alive". Plip tampak berputar-putar di dalam tangki, mungkin bingung atau mungkin mencoba menari.

"Apa-apaan ini?!" seru Jarwo, mencoba mencari perintah untuk menghentikan kekacauan itu. `LIGHTS OFF` tidak berfungsi. `SOUND OFF` menghasilkan `Bad command`. Dalam keputusasaan, ia mencabut steker unit kontrol. Keheningan dan kegelapan yang tiba-tiba terasa melegakan, meskipun Plip sekarang tampak membeku di tengah air, mungkin trauma.

Keesokan paginya, setelah menyalakan kembali sistem (yang disambut dengan layar boot `Current timezone: Pacific/Pago_Pago` yang sama, yang lagi-lagi diabaikan Jarwo dalam kekesalannya), ia menemukan air akuarium mulai keruh. Perintah `FILTER STATUS` menunjukkan `Filter Efficiency: 34% (Requires Manual Intervention)`.

"Intervensi manual apaan?" gerutu Jarwo. "Aku harus menyelam ke sana?"

Ia memutuskan sudah waktunya mencari bantuan profesional. Atau setidaknya, bantuan yang tertera di salah satu disket manual yang berhasil ia buka menggunakan *floppy drive* eksternal antik yang ia beli secara daring dengan harga selangit. Di file `README.TXT` (setelah perjuangan mengonversi format WordStar lama), tertera nomor telepon "Dukungan Teknis AquaLogicorp".

Jarwo menekan nomor itu dengan perasaan campur aduk antara harapan dan firasat buruk. Setelah nada dering yang panjang dan berulang, telepon itu akhirnya dijawab.

"Halo, Divisi Dukungan Legasi AquaLogicorp, Bambang Diskette berbicara. Spesialis FISH-DOS dan sistem akuatik pra-milenium. Bagaimana saya bisa mengoptimalkan pengalaman akuatik Anda hari ini?" Suara di ujung sana terdengar antusias, sedikit sengau, dan diiringi bunyi ketukan keyboard mekanis yang samar di latar belakang.

Jarwo menjelaskan masalahnya: lampu disko malam hari, air keruh, dan kebingungannya secara umum dengan antarmuka baris perintah.

"Ah, ya," kata Bambang Diskette dengan nada seorang dokter yang mendiagnosis penyakit langka yang menarik. "Gejala klasik ketidakcocokan *firmware* minor atau mungkin fragmentasi *cluster* pada *buffer* siklus sirkulasi. Apakah Anda sudah mencoba menjalankan `CHKDSK /F /FISH`?"

"Cek disk ikan?" tanya Jarwo, bingung.

"Perintah standar untuk memeriksa integritas sistem file akuatik," jelas Bambang sabar. "Sangat penting. Lalu, coba defragmentasi *cache* filter dengan `DEFRAG /FILTER /FORCE`."

Jarwo mencoba mengetik perintah-perintah itu. `CHKDSK` berjalan lambat, menampilkan serangkaian pesan samar tentang *bad sectors* dalam "Habitat Allocation Table". `DEFRAG` tampak tidak melakukan apa-apa selain menampilkan bar-bar berwarna yang bergerak di layar selama sepuluh menit.

"Sudah?" tanya Bambang setelah beberapa saat hening.

"Sepertinya sudah," jawab Jarwo ragu.

"Bagus. Sekarang, untuk masalah lampu disko. Itu fitur, bukan bug," kata Bambang bangga. "Mode 'Pesta Kejutan Akuatik'. Dirancang untuk menstimulasi ikan pada jam-jam tak terduga. Mungkin parameter waktunya sedikit kacau. Coba ketik `CONFIG FISH` dan periksa entri `SurprisePartyTime`."

Jarwo mengetik `CONFIG FISH`, dan layar dipenuhi dengan baris-baris konfigurasi yang membingungkan. Ia menemukan baris `SurprisePartyTime=03:00:00 PST`. "Tertulis jam 3 pagi PST," lapor Jarwo.

"PST? Harusnya Pago Standard Time," koreksi Bambang. "Zona waktu default untuk FISH-DOS v.1.03b. Mungkin ada pembaruan zona waktu yang gagal diinstal pada tahun 1992. Tidak masalah. Untuk menonaktifkannya, ketik `SET SurprisePartyTime=NULL`. Hati-hati dengan huruf besar kecilnya, sistem ini sangat sensitif."

Jarwo berhasil menonaktifkan pesta kejutan itu. Tapi airnya masih keruh. "Bagaimana dengan filternya, Mas Bambang?"

"Ah, filter. Kemungkinan besar perlu *reset* manual konfigurasi matriks penyaringan. Perintahnya agak rumit. Siap mencatat? Anda perlu mengetik `DEBUG`, lalu pada prompt `-`, ketik `F 0100:0FFF 'RESET'` lalu `G` lalu `Q`."

"Debug?" Jarwo merasa bulu kuduknya berdiri. Itu terdengar berbahaya.

"Jangan khawatir," kata Bambang menenangkan. "Ini prosedur standar. Seperti mengganti oli pada mobil, tapi untuk matriks filter kuantum."

Dengan tangan gemetar, Jarwo mengikuti instruksi Bambang. Layar menampilkan serangkaian angka dan huruf heksadesimal yang tidak berarti baginya. Setelah mengetik `Q`, sistem kembali ke prompt `C:\FISH>`. Suara filter berubah sedikit, menjadi lebih keras dan berdeguk.

"Bagaimana?" tanya Bambang.

"Berubah suaranya," kata Jarwo. "Lebih keras."

"Tanda bagus! Artinya matriksnya sedang mengkalibrasi ulang," kata Bambang ceria. "Beri waktu beberapa jam. Ada lagi yang bisa saya bantu? Mungkin optimasi parameter kilauan sisik Plip?"

"Tidak, terima kasih," kata Jarwo cepat. "Saya rasa cukup untuk hari ini."

"Baiklah. Jangan ragu menelepon lagi jika Anda memerlukan penyetelan parameter gelembung udara atau ingin menginstal *driver* untuk udang hias. Bambang Diskette selalu siap membantu!" Telepon ditutup.

Jarwo menatap akuariumnya. Airnya masih keruh. Filter masih berisik. Plip tampak berenang dengan gaya lesu. Ketenangan yang ia dambakan terasa semakin jauh.

## Eskalasi Kekacauan dan Intervensi Tetangga

Hari-hari berikutnya tidak membawa perbaikan signifikan. Air tetap keruh meski filter berjalan 24/7. Suatu pagi, Jarwo menemukan suhu air melonjak hingga 30°C (86°F), membuat Plip terengah-engah di permukaan. Perintah `SET TEMP=79 /SCALE=F` tampaknya diabaikan. Pemanas internal terjebak dalam mode 'ON'. Jarwo terpaksa mencabut kabel pemanas secara manual.

Kemudian, muncul masalah baru: dispenser makanan otomatis mulai mengeluarkan pelet dalam jumlah besar setiap jam, mengubah dasar akuarium menjadi tumpukan makanan busuk. Perintah `FEED STOP` hanya menghasilkan `Error: Cannot stop essential nutrient protocol.`

Jarwo mulai merasa putus asa. Akuarium pintar ini lebih bodoh dan merepotkan daripada tangki kaca biasa. Ia bahkan mulai merindukan kerumitan rapat daring.

Di tengah kekacauan ini, datanglah Bu Menik, tetangga sebelah yang memiliki rasa ingin tahu sebesar antena parabola dan keyakinan pada pengobatan rumah untuk segala hal. Ia muncul di pintu Jarwo, membawa sepiring singkong goreng.

"Mas Jarwo, kok kayaknya pucat? Ada masalah?" tanya Bu Menik, matanya langsung tertuju pada Aquatix 3000 yang kini tampak seperti eksperimen sains yang gagal. "Ya ampun, itu akuariumnya kok butek gitu airnya? Ikannya lemes banget!"

Jarwo, dalam keputusasaannya, menceritakan semua masalahnya kepada Bu Menik – sistem operasi DOS yang rewel, perintah aneh, lampu disko, filter mampet, pemanas rusak, makanan berlebih.

Bu Menik mendengarkan dengan saksama, sesekali mengangguk dengan ekspresi serius. "Wah, rumit ya, Mas. Itu pasti kena sawan teknologi," simpulnya dengan yakin. "Coba deh, Mas, itu komputernya dikasih air doa sedikit. Atau coba taruh bawang putih di dekatnya, buat ngusir energi negatif."

Jarwo menatap Bu Menik, tidak yakin harus tertawa atau menangis. "Bu, ini masalah teknis..."

"Justru itu, Mas! Teknologi kan juga bisa kemasukan!" potong Bu Menik. "Kalau tidak, coba cara lain. Itu ikannya, si Plip, coba dikasih makan nasi sisa semalam sedikit. Mungkin dia bosan pelet terus."

"Bu, ikan hias tidak bisa makan nasi..."

"Dicoba saja dulu, Mas!" desak Bu Menik, matanya berbinar dengan keyakinan. Sebelum Jarwo bisa mencegahnya, Bu Menik mengambil sejumput kecil nasi dari piring singkong gorengnya dan melemparkannya ke dalam akuarium. Nasi itu tenggelam perlahan, diabaikan sepenuhnya oleh Plip yang malang.

"Nah, lihat kan? Mungkin butuh waktu," kata Bu Menik puas. Matanya kemudian tertuju pada layar CRT. "Itu tulisannya kok aneh, Mas? `C:\FISH>`? Kayak zaman komputer jadul." Ia mendekat, menunjuk-nunjuk layar dengan jarinya yang berminyak bekas singkong goreng. "Itu ada tulisan 'Pago-Pago'. Di mana itu, Mas? Kayak nama tarian."

Jarwo menghela napas. "Itu zona waktu, Bu. Saya juga tidak tahu kenapa disetel ke sana." Ia terlalu lelah untuk menjelaskan lebih lanjut.

Bu Menik terus mengamati layar dan unit kontrol. Jarinya yang penasaran menyentuh tombol-tombol keyboard antik. "Ini kok keras ya tombolnya?" gumamnya. Lalu, matanya menangkap sesuatu yang menarik di bagian belakang unit kontrol. "Wah, ini ada tombol merah bagus! Buat apa ini, Mas?" tanyanya, jarinya sudah mendekati penutup plastik tombol darurat itu.

"JANGAN!" teriak Jarwo, melompat maju. "Itu tombol darurat, Bu! Tidak boleh ditekan!"

Bu Menik menarik tangannya dengan kaget. "Oh, maaf, Mas. Kirain tombol buat lampu kelap-kelip lagi."

Jarwo merasa jantungnya berdebar kencang. Tombol itu. Tombol yang selalu ia abaikan. Mungkin... mungkin itu solusinya? Tapi label peringatan itu... "Darurat Ekstrim dan Anda Telah Mempersiapkan Handuk". Handuk? Kenapa handuk? Apakah akuariumnya akan meledak? Mengeluarkan air bah? Atau mungkin hanya menampilkan pesan kesalahan yang lebih membingungkan?

Pada titik ini, Jarwo merasa tidak ada ruginya mencoba. Ia sudah di ambang kegilaan. Ia melirik Bu Menik, yang masih menatap tombol merah itu dengan penuh minat. Ia melirik Plip, yang kini berenang miring. Ia melirik tumpukan makanan busuk di dasar tangki.

"Mungkin... mungkin ini saatnya," gumam Jarwo pada dirinya sendiri.

## Klimaks Heksadesimal dan Wahyu Zona Waktu

Sebelum Jarwo sempat mengambil keputusan tentang tombol merah misterius itu, situasi memburuk dengan cepat. Dalam upayanya membersihkan tumpukan makanan busuk secara manual (dengan menggunakan saringan teh yang diikat ke sumpit), ia tanpa sengaja menyenggol keyboard. Beberapa tombol tertekan secara acak. Layar CRT berkedip, dan pesan baru muncul:

`Accidental Deletion Protocol Initiated.`
`Target: *.fish`
`Confirm Deletion (Y/N)?`

Mulut Jarwo ternganga. `*.fish`? Apakah sistem ini mengira Plip adalah sebuah file? Apakah ia akan menghapus... ikannya?

"Tidak! Tidak!" seru Jarwo panik, mencoba menekan 'N'. Tapi keyboard antik itu macet. Tombol 'N' tidak merespons. Kursor berkedip mengancam setelah pertanyaan konfirmasi.

"Mas, kenapa itu komputernya marah?" tanya Bu Menik cemas.

Dalam kepanikannya, Jarwo mencoba mengetik `ABORT`, `CANCEL`, `STOP`, apa saja. Semuanya menghasilkan `Bad command or file name`. Pesan konfirmasi masih menunggu.

Tiba-tiba, sebuah ide gila terlintas di benak Jarwo. Mungkin ia bisa mengakalinya. Ia mengetik `RENAME *.fish *.safe`.

`File not found - *.FISH`

Sistem itu bahkan tidak mengenali ikannya sebagai file yang bisa diganti nama! Keputusasaan melanda Jarwo. Plip akan dihapus secara digital!

Di tengah kepanikan Jarwo, Bu Menik, yang masih penasaran dengan mesin aneh itu, mencoba membantu dengan caranya sendiri. Ia melihat kabel-kabel di belakang unit kontrol. "Mungkin ada yang kendor, Mas," katanya, lalu mulai menggoyang-goyangkan salah satu kabel yang terhubung ke keyboard.

Saat itulah terjadi. Goyangan Bu Menik menyebabkan hubungan pendek sesaat. Layar CRT berkedip liar, menampilkan serangkaian karakter acak dan artefak grafis. Lalu, sistem me-reboot dengan sendirinya.

Layar kembali menampilkan urutan boot standar:

```
FISH-DOS v.1.03b (Finware Integrated System Handler - Disk Operating System)
Copyright (c) 1988, AquaLogicorp International
All Rights Reserved (Seriously, Don't Copy This)

Initializing Piscine Environment Matrix... OK
Checking Filter Integrity... Nominal
Calibrating Thermal Sensors... Within Acceptable Deviation
Verifying Nutrient Dispenser Alignment... Probably Fine
*** CMOS Checksum Error - Defaults Loaded ***
Setting Timezone based on System Location... Jakarta (GMT+7)
Current timezone: Asia/Jakarta

Aquatic Command Interface Ready.

C:\FISH>_
```

Jarwo menatap layar, matanya melebar. `CMOS Checksum Error - Defaults Loaded`. `Current timezone: Asia/Jakarta`.

Jakarta. Bukan Pago-Pago.

Sebuah bola lampu metaforis menyala di atas kepala Jarwo, begitu terang hingga hampir menyilaukan. Semua masalah – lampu disko jam 3 pagi (yang sebenarnya jam 3 sore di Pago-Pago), jadwal filter yang kacau, mungkin bahkan masalah suhu dan makanan – semuanya disebabkan oleh zona waktu yang salah! Sistem mengira ia berada di tengah Samudra Pasifik, bukan di pinggiran Jakarta. Goyangan kabel Bu Menik secara tidak sengaja telah mereset pengaturan BIOS ke default, termasuk zona waktu yang benar.

"Bu Menik!" seru Jarwo, hampir memeluk tetangganya itu. "Anda jenius!"

"Hah? Saya ngapain, Mas?" tanya Bu Menik bingung, masih memegang kabel keyboard.

"Anda... Anda memperbaiki zona waktunya!" kata Jarwo, menunjuk layar dengan gembira.

Perlahan, keajaiban mulai terjadi. Lampu akuarium kembali ke warna putih normal yang menenangkan. Filter mulai bekerja dengan suara yang lebih halus dan efisien. Pembacaan suhu di layar mulai turun ke angka yang wajar. Dispenser makanan berhenti mengeluarkan pelet.

Air di akuarium belum jernih seketika, tentu saja, tapi setidaknya sistem tampaknya berfungsi sebagaimana mestinya. Plip, seolah merasakan perubahan itu, berhenti berenang miring dan mulai menjelajahi tanamannya (yang plastik) dengan gaya yang tampak lebih ceria.

## Epilog: Koeksistensi Damai dengan Kode Kuno

Beberapa minggu kemudian, kehidupan Jarwo Pangkreas menemukan ritme baru yang aneh. Ia tidak pernah menekan tombol merah besar itu (meskipun ia kadang-kadang meliriknya dengan rasa ingin tahu campur takut). Ia belajar beberapa perintah FISH-DOS yang lebih berguna, seperti `REPORT STATUS /ALL` dan `CLEAN /FILTER=INTERNAL /SCHEDULE=WEEKLY`. Ia bahkan berhasil menemukan file tersembunyi bernama `PONG.EXE` di salah satu disket manual dan memainkannya di layar CRT kecil itu saat bosan.

Aquatix 3000 masih sedikit rewel. Kadang-kadang ia mengeluarkan bunyi bip acak atau menampilkan pesan kesalahan samar tentang "Entitas Akuatik Tak Dikenal" (Jarwo menduga itu merujuk pada nasi Bu Menik yang masih tersembunyi di balik batu karang plastik). Tapi secara keseluruhan, sistem itu bekerja. Airnya jernih, suhu stabil, dan Plip tampak sehat dan bahagia, atau setidaknya sebahagia ikan *Neon Tetra* dalam kotak kaca yang dikendalikan oleh sistem operasi tahun 1988.

Bambang Diskette menelepon seminggu sekali untuk menanyakan apakah Jarwo ingin "meng-upgrade *driver* insang" atau "mengoptimalkan algoritma gelembung". Jarwo selalu menolak dengan sopan. Ia sudah cukup berdamai dengan keanehan FISH-DOS.

Bu Menik sesekali masih datang berkunjung, membawa makanan ringan dan saran-saran aneh. Ia yakin bahwa sentuhan ajaibnyalah yang telah "menyembuhkan" akuarium itu, sebuah klaim yang tidak dibantah oleh Jarwo. Biarlah ia percaya begitu.

Ketenangan yang dicari Jarwo akhirnya datang, meskipun bukan dalam bentuk yang ia bayangkan. Bukan ketenangan pasif dari sekadar menonton ikan berenang, melainkan ketenangan aktif yang datang dari memahami (sedikit) dan mengendalikan (kadang-kadang) sepotong teknologi absurd dari masa lalu. Ia belajar bahwa kadang-kadang, kekacauan bisa dikelola, dan bahwa bahkan sistem operasi yang paling kuno dan membingungkan pun bisa memiliki logika internalnya sendiri – asalkan zona waktunya diatur dengan benar.

Dan Plip? Ia terus berenang, mungkin merenungkan misteri besar kehidupan, atau mungkin hanya menunggu waktu makan berikutnya, tidak menyadari bahwa keberadaannya diatur oleh baris-baris kode hijau di layar hitam pekat, sebuah relik digital yang bertahan hidup di dunia modern. Jarwo kadang-kadang bertanya-tanya apa yang akan terjadi jika ia mengetik `FORMAT C: /U /AREYOUSURE?=ABSOLUTELY`, tapi ia segera menepis pikiran itu. Beberapa perintah lebih baik dibiarkan tidak diketik.

---
**Illustration:** "An anxious middle-aged Indonesian man in a batik shirt stares bewilderedly at a flickering green-on-black DOS prompt (`C:\FISH>_`) on an ancient CRT monitor next to a fish tank. Inside the now clear-water tank, a single neon tetra fish (Plip) swims normally amongst plastic plants. A curious neighbor woman beams proudly beside the man, holding a plate of fried cassava. On the monitor screen, the text 'Current timezone: Asia/Jakarta' is clearly visible. The scene has a whimsical, slightly retro-tech, absurd vibe."