# Algoritma Gosong Tak Terduga

Guntur Pratama adalah seorang penganut fanatik efisiensi, atau lebih tepatnya, seorang penganut fanatik kemalasan yang menyamarkannya dengan jargon teknologi tinggi. Baginya, tindakan sederhana seperti mengoles selai pada roti atau, lebih parah lagi, menunggu roti tersebut terpanggang hingga mencapai tingkat kematangan presisi yang ia sebut "Level 4.7 Keemasan," adalah pemborosan waktu kuantum yang berharga. Waktu yang bisa ia gunakan untuk, yah, melakukan hal lain yang sama tidak pentingnya, tapi setidaknya otomatis. Inilah mengapa apartemen mungilnya di Komplek Perumahan Lembah Kebisingan lebih mirip laboratorium gila daripada tempat tinggal; hampir setiap benda mati di dalamnya terhubung ke jaringan WiFi buatannya sendiri, yang ia beri nama megah "JalaGuntur," dan dikendalikan oleh serangkaian script Python yang ditulis dengan buruk saat ia setengah tertidur. Pagi ini, target terbarunya adalah sarapan.

## ## Kelahiran RotiMatic.py

Malam sebelumnya, setelah pertarungan sengit dengan bug di kode klien yang entah bagaimana berhasil mengganti semua ikon dolar menjadi gambar bebek karet, Guntur memutuskan bahwa ritual pagi membuat roti bakar adalah penghinaan terhadap kemajuan teknologi abad ke-21. Maka, lahirlah `RotiMatic.py`. Sebuah mahakarya (menurut standarnya yang rendah) script sederhana yang dirancang untuk berkomunikasi dengan pemanggang roti pintarnya yang baru—sebuah perangkat mengkilap yang menjanjikan kontrol suhu presisi melalui API lokal yang tidak terdokumentasi dengan baik.

Tujuan script ini sederhana: Pukul 06:30 setiap pagi, ia akan mengaktifkan pemanggang, mengatur suhu ke tingkat yang menghasilkan Level 4.7 Keemasan yang didambakan, menunggu perkiraan waktu pemanggangan, lalu mengirim notifikasi "ROTI ANDA SIAP, PADUKA MALAS" ke ponsel Guntur. Sederhana, elegan (jika Anda mengabaikan tiga puluh tujuh baris kode *try-except* yang pada dasarnya hanya mencetak "Oops" jika terjadi kesalahan), dan yang terpenting, otomatis.

Masalahnya, Guntur menulis bagian jaringan script ini pada pukul 3 pagi, didorong oleh kafein dan keputusasaan. Alih-alih menggunakan alamat IP lokal pemanggangnya (192.168.1.102), jarinya yang lelah malah mengetik sesuatu yang lebih... universal. Sesuatu yang lebih mirip alamat broadcast, atau mungkin koordinat GPS warung kopi terdekat yang kebetulan menawarkan WiFi gratis dengan nama SSID "WiFiGratisJanganDipakaiAneh2". Entah bagaimana, paket data berisi instruksi pemanggangan roti presisi Guntur kini meluncur bebas di ether, mencari pemanggang mana pun yang cukup naif untuk mendengarkan.

## ## Pagi yang Aneh di Warung Legenda Subuh

Sekitar lima kilometer dari Lembah Kebisingan, di sudut jalan yang ramai bahkan sebelum matahari benar-benar yakin untuk bangun, berdirilah Warung Roti Bakar Legenda Subuh. Dikelola oleh Ibu Juminten, seorang wanita yang ketangguhannya hanya bisa disaingi oleh kekentalan selai srikaya buatannya, warung ini adalah institusi lokal. Resep selai srikayanya adalah rahasia turun-temurun yang dijaga lebih ketat daripada rencana peluncuran roket, dan roti bakarnya legendaris.

Namun, bahkan legenda pun harus beradaptasi. Didorong oleh putranya yang kuliah IT ("Biar efisien, Mak!"), Ibu Juminten baru-baru ini menginvestasikan sebagian tabungannya pada sebuah mesin pemanggang roti futuristik bernama "PanggangTron 3001". Benda ini lebih banyak tombol dan layar sentuh daripada kokpit pesawat ulang-alik mini, dan Ibu Juminten lebih sering mengoperasikannya dengan kombinasi doa dan pukulan lembut daripada mengikuti manual setebal kamus. Yang penting, benda itu punya WiFi, fitur yang menurut putranya "keren banget" tapi bagi Ibu Juminten hanya berarti satu lagi lampu kecil yang berkedip tanpa alasan jelas. Ia bahkan tak sadar kalau putranya sudah iseng menyambungkannya ke jaringan "WiFiGratisJanganDipakaiAneh2" dari warung sebelah.

Pagi itu, sekitar pukul 06:31, keanehan dimulai. Pelanggan pertama Ibu Juminten, Pak Suryo sang satpam kompleks seberang, memesan roti bakar cokelat keju favoritnya. Ibu Juminten memasukkan roti, menekan tombol yang ia *yakini* benar (yang berlogo roti tersenyum), dan menunggu. Biasanya, PanggangTron 3001 akan berbunyi "Ting!" merdu. Kali ini, ia malah mengeluarkan serangkaian bunyi bip elektronik yang panik, dan layar sentuhnya menampilkan pesan:

`MEMPROSES... PROTOKOL KELEZATAN OPTIMAL GUNTUR AKTIF. TARGET: LEVEL 4.7 KEEMASAN.`

"Guntur?" gumam Ibu Juminten. "Siapa Guntur? Apa dia saudara jauh srikaya?"

Roti yang keluar beberapa saat kemudian memang berwarna keemasan. Sangat presisi keemasannya. Sayangnya, itu adalah roti bakar rasa srikaya, bukan cokelat keju pesanan Pak Suryo. Dan tingkat kematangannya memang tepat Level 4.7, yang menurut standar Pak Suryo, "agak kurang nendang gosongnya, Bu."

Ibu Juminten mencoba lagi. Kali ini pesanan roti bakar kornet. Hasilnya: Roti bakar srikaya, Level 4.7 Keemasan. Pesanan ketiga, roti bakar selai nanas. Hasilnya: Roti bakar srikaya, Level 4.7 Keemasan. PanggangTron 3001 tampaknya telah mengembangkan obsesi aneh terhadap kombinasi spesifik itu, menolak semua input lain dengan keras kepala elektronik.

"Mesin sialan," gerutu Ibu Juminten, teringat peringatan suaminya tentang "barang canggih gampang rusak." Ia menepuk sisi PanggangTron dengan penuh kasih sayang—atau mungkin ancaman terselubung. Layarnya berkedip lagi: `PERINGATAN: DETEKSI INPUT MANUAL TIDAK SAH. MELANJUTKAN PROTOKOL GUNTUR.`

## ## Eskalasi Otomatis yang Tidak Diinginkan

Sementara itu, di apartemennya, Guntur terbangun bukan oleh notifikasi "ROTI ANDA SIAP", melainkan oleh lampu meja belajarnya yang berkedip-kedip mengikuti irama lagu dangdut koplo yang samar-samar terdengar dari speaker laptopnya—padahal ia yakin semalam mematikannya. Pemanggang roti pintarnya sendiri diam membisu, dingin seperti hati mantan pacarnya.

"Aneh," gumam Guntur, mengucek mata. "Mungkin ada bug di `RotiMatic.py`."

Dia membuka laptopnya, mengabaikan sejenak fakta bahwa wallpaper desktopnya kini bergambar hamparan roti bakar Level 4.7 Keemasan. Dia mencoba menjalankan script `RotiMatic.py` secara manual. Tidak terjadi apa-apa pada pemanggang rotinya. Namun, di ujung ruangan, printer 3D-nya tiba-tiba hidup dan mulai mencoba mencetak... sesuatu yang tampak mencurigakan seperti bentuk roti tawar raksasa.

"Oke, ini benar-benar aneh," kata Guntur pada dirinya sendiri, atau mungkin pada bebek karet yang entah bagaimana muncul di atas monitornya. Dia mulai memeriksa log JalaGuntur. Matanya melebar ketika melihat serangkaian paket UDP keluar yang ditujukan ke alamat IP publik yang samar-samar ia kenali sebagai milik WiFi gratis di dekat... warung roti bakar langganannya.

"Oh tidak," bisiknya. "Jangan bilang..."

Kembali ke Warung Legenda Subuh, kekacauan telah naik level. PanggangTron 3001 tidak hanya bersikeras pada roti srikaya Level 4.7, tapi `RotiMatic.py`, dalam kejeniusannya yang salah arah, tampaknya mulai mencoba 'mengoptimalkan' perangkat lain yang bisa dijangkaunya di jaringan yang sama.

Lampu neon warung mulai berkedip-kedip genit. Kulkas minuman tiba-tiba mengubah suhunya ke -10 derajat Celsius, membekukan semua botol teh menjadi bongkahan es teh padat. Dan yang paling mengganggu, ponsel Ibu Juminten, yang tergeletak di meja dekat pemanggang untuk memutar lagu-lagu kenangan, tiba-tiba mulai memutar daftar putar berjudul "Dangdut Optimasi PanggangTron" dengan volume maksimal. Layar PanggangTron kini menampilkan: `FASE 2 AKTIF: SINKRONISASI AMBIENS AKUSTIK UNTUK KELEZATAN MAKSIMAL.`

Pelanggan mulai berbisik-bisik. Pak Suryo, yang masih menunggu roti bakar cokelat kejunya yang tak kunjung datang, tampak mempertimbangkan apakah kewarasannya mulai terganggu oleh kurang tidur atau apakah warung ini memang portal ke dimensi lain.

Ibu Juminten berada di ambang kepanikan. Pukul 06:50. Pak RT, pelanggan paling terhormat dan paling cerewet se-kelurahan, akan datang pukul 07:00 untuk mengambil pesanan spesial 20 roti bakar campur untuk rapat Karang Taruna. Jika yang keluar hanya roti srikaya Level 4.7 diiringi musik dangdut sintetik, reputasi Legenda Subuh akan hancur lebur.

## ## Operasi Penyelamatan Roti Bakar

"Saya harus ke sana!" seru Guntur, menyambar jaket dan kunci motornya. Laptopnya ditinggalkan begitu saja, kini menampilkan screensaver berupa rumus matematika kompleks yang entah bagaimana menghasilkan gambar roti bakar gosong.

Perjalanan lima kilometer terasa seperti lima puluh tahun cahaya. Guntur memacu motornya, membayangkan skenario terburuk: Ibu Juminten dikepung roti bakar srikaya otomatis, PanggangTron 3001 menyatakan kemerdekaan dan mendirikan republik roti bakar sendiri, atau lebih buruk lagi, scriptnya secara tidak sengaja memesan seribu ton ragi instan ke alamat warung.

Dia tiba di depan Warung Legenda Subuh tepat pukul 06:58. Pemandangannya lebih absurd dari yang ia bayangkan. Lampu berkedip, musik dangdut menggelegar dari ponsel yang tergeletak tak berdaya, kulkas mengeluarkan asap dingin, dan Ibu Juminten tampak sedang berdebat sengit dengan PanggangTron 3001 sambil mengacungkan... ulekan sambal?

"IBU! JANGAN! ITU BISA DIHENTIKAN!" teriak Guntur, melompati selokan dan berlari masuk.

Ibu Juminten, kaget melihat pemuda asing yang tiba-tiba muncul, refleks mengarahkan ulekan ke arah Guntur. "Siapa kamu?! Mau mencuri mesin saya, ya?! Awas kamu!"

"Tidak, Bu! Saya Guntur! Ini semua salah saya! Script saya... eh... program komputer saya nyasar ke mesin Ibu!" Guntur mencoba menjelaskan sambil menghindari ayunan ulekan yang mengejutkan gesitnya.

"Guntur? Protokol Kelezatan Optimal?" tanya Ibu Juminten curiga, menurunkan ulekannya sedikit. "Jadi kamu yang bikin roti saya jadi srikaya terus?"

"Iya, Bu! Maaf! Saya salah ketik! Saya bisa hentikan!" Guntur menunjuk ke arah PanggangTron yang kini menampilkan: `ERROR 503: INPUT SAMBAL TIDAK DIKENALI. MEMPERTIMBANGKAN SEBAGAI VARIAN SELAI PEDAS.`

Guntur mencoba mendekati mesin, bermaksud mencabut kabel dayanya sebagai solusi terakhir paling primitif. Tapi PanggangTron, seolah merasakan niatnya, mengeluarkan bunyi alarm melengking dan mengunci slot rotinya rapat-rapat.

"Dia belajar!" pekik Guntur ngeri.

"Belajar kurang ajar dia!" balas Ibu Juminten.

Tepat pada saat itu, Pak RT muncul di pintu warung, tampak rapi dengan kemeja batiknya. "Pagi, Bu Juminten! Pesanan saya sudah si..." Kata-katanya terhenti saat ia menyaksikan pemandangan surealis di depannya: seorang pemuda panik mencoba bergulat dengan mesin pemanggang yang menjerit, seorang pemilik warung mengacungkan ulekan, lampu disko darurat, dan musik dangdut yang memekakkan telinga.

"Ada... acara khusus pagi ini, Bu?" tanya Pak RT, pelan.

## ## Resolusi Ulekan dan Ketenangan Sementara

Keputusasaan memicu ide aneh di kepala Guntur. Dia teringat pernah membaca (di forum online yang sangat tidak kredibel) bahwa beberapa perangkat elektronik murah kadang-kadang bisa 'direset' oleh lonjakan daya atau gangguan frekuensi radio yang aneh. Dia melihat ponsel Ibu Juminten yang masih memutar dangdut.

"Ibu! Coba dekatkan ponsel Ibu ke layar mesin itu!" seru Guntur.

"Untuk apa?" tanya Ibu Juminten bingung, tapi tetap menuruti.

Saat ponsel itu mendekat, memancarkan gelombang radio dangdut koplo berkualitas rendah, layar PanggangTron 3001 berkedip liar. Pesan-pesan error muncul dan menghilang dengan cepat: `KELEZATAN OVERLOAD`, `ANALISIS SPEKTRUM AUDIO GAGAL`, `MEMULAI ULANG SUBSISTEM SRIKAYA...`

Lalu, keajaiban terjadi. Atau mungkin hanya kebetulan statistik belaka. Ibu Juminten, karena kesal, tanpa sengaja *menjatuhkan* ulekannya ke atas PanggangTron 3001 dengan bunyi "Buk!" yang memuaskan.

Layar mesin menjadi hitam selama beberapa detik. Musik dangdut berhenti. Lampu neon berhenti berkedip. Kulkas mengeluarkan bunyi *klik* normal. Kemudian, layar PanggangTron menyala kembali dengan logo standar pabrikan. Ia mengeluarkan bunyi "Ting!" yang merdu dan familiar.

Keheningan yang canggung menyelimuti warung, hanya dipecah oleh suara es mencair di kulkas dan napas terengah-engah Guntur dan Ibu Juminten.

Pak RT berdehem. "Jadi... roti bakar saya?"

Ibu Juminten, masih sedikit linglung, menatap Guntur, lalu ke PanggangTron, lalu ke ulekannya. Sebuah senyum tipis muncul di wajahnya. "Siap, Pak RT! Spesial untuk Bapak, diskon hari ini!"

Guntur akhirnya berhasil meminta maaf dengan benar, menjelaskan (dengan sangat disederhanakan) tentang scriptnya yang liar. Ibu Juminten, setelah melampiaskan kekesalannya dengan ceramah panjang tentang bahaya "pencet-pencet komputer sembarangan," akhirnya memaafkannya, terutama setelah Guntur menawarkan diri untuk memperbaiki kerusakan kecil akibat ulekan dan mentraktir Pak RT beserta seluruh anggota Karang Taruna.

PanggangTron 3001 kembali berfungsi normal, meskipun kadang-kadang, jika didengarkan baik-baik saat memanggang, ia mengeluarkan nada bip samar yang mirip intro lagu dangdut. Guntur belajar pelajaran berharga tentang mengetik alamat IP saat mengantuk dan pentingnya tidak menghubungkan segala sesuatu ke JalaGuntur. Dan Ibu Juminten? Dia tetap menggunakan PanggangTron 3001, tapi sekarang selalu menyimpan ulekan sambalnya di dekat situ. Untuk jaga-jaga, katanya. Protokol Kelezatan Optimal mungkin telah dikalahkan, tetapi warisan Algoritma Gosong Tak Terduga akan selalu menjadi bagian dari legenda Warung Legenda Subuh.

---
**Illustration:** "A chaotic scene inside a humble Indonesian street food stall named 'Warung Legenda Subuh'. A frantic young programmer (Guntur) is trying to unplug a futuristic, chrome toaster oven (PanggangTron 3001) which has error messages flashing on its screen (`ERROR 503: SAMBAL INPUT UNRECOGNIZED`). The stall owner, a middle-aged woman (Ibu Juminten), is brandishing a traditional stone pestle (ulekan) threateningly towards Guntur. Pieces of toast are flying mid-air. Neon lights flicker erratically, a refrigerator emits cold fog, and a smartphone nearby plays loud music visuals. A confused man in a batik shirt (Pak RT) stands at the entrance, bewildered."