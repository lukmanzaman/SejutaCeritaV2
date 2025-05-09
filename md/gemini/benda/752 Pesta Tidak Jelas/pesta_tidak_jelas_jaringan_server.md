# Malam Ketika Sambungan Terputus-putus

Ini adalah kisah tentang sebuah perhelatan sosial yang definisinya mengambang bebas di antara keharusan sopan santun dan ketidakpastian topologi jaringan. Sebuah acara di mana camilan lebih mirip komponen cadangan dan percakapan sering kali terhenti oleh permintaan *ping* dadakan, bertempat di sebuah unit rumah susun yang lebih menyerupai pusat data yang kelebihan muatan daripada tempat tinggal manusia.

## Bab 1: Undangan yang Meragukan dan Kedatangan yang Canggung

Aku tidak begitu yakin bagaimana aku bisa berakhir di sini. Undangannya datang bukan melalui pos atau aplikasi pesan instan, melainkan muncul sebagai notifikasi *pop-up* aneh di layar laptopku minggu lalu, tepat ketika aku sedang berjuang menyelesaikan laporan kuartalan tentang fluktuasi harga kerupuk udang di pasar regional. Pop-up itu berbunyi: "Anda Diminta Bergabung: Sesi Sinkronisasi Kolektif 707. RSVP via Konfirmasi Subnet Mask." Di bawahnya ada dua tombol: "Terima (MTU 1500)" dan "Tolak (Packet Loss Diharapkan)". Karena takut kehilangan paket data penting (siapa tahu?), aku mengklik "Terima". Tidak ada detail lebih lanjut. Tidak ada nama pengirim yang jelas, hanya alamat IP lokal yang tampak mencurigakan: 192.168.1.1.

Alamat yang tertera membawa aku ke Rumah Susun Melati Blok C, sebuah bangunan beton yang tampak lelah, di mana antena parabola berkarat bersaing memperebutkan ruang dengan jemuran pakaian berwarna pudar. Unit 707 berada di lantai paling atas. Tidak ada bel. Yang ada hanyalah sebuah *keypad* numerik kecil yang ditempel di samping pintu dengan selotip listrik hitam, dan sebuah lampu LED kecil berwarna hijau yang berkedip stabil. Setelah ragu sejenak, aku mencoba memasukkan tanggal lahirku sebagai kata sandi. Gagal. Lalu nomor induk kependudukanku. Gagal. Akhirnya, putus asa, aku memasukkan 192.168.1.1. Terdengar bunyi *bip* panjang yang memuaskan, dan pintu terbuka sedikit dengan desisan hidrolik yang aneh.

Suasana di dalam… padat. Panas. Dan berbau seperti ozon dan debu yang dipanaskan. Ruang tamunya sempit, dijejali rak-rak logam berisi perangkat jaringan yang berdengung dan berkedip dalam berbagai irama. Kabel-kabel—oh, kabel-kabel itu—merayap di lantai, dinding, bahkan langit-langit, membentuk jalinan rumit berwarna abu-abu, biru, kuning, dan sesekali merah menyala. Beberapa kabel bahkan tampak *berdenyut* samar.

Sekitar selusin orang sudah ada di sana, berdiri canggung di antara rak server, atau duduk di *beanbag* yang bentuknya menyerupai kapasitor raksasa. Tidak ada musik yang jelas, hanya dengungan kolektif dari kipas pendingin dan sesekali bunyi *klik* atau *bip* dari perangkat keras. Pencahayaan utama berasal dari lampu LED status pada perangkat itu sendiri, menciptakan suasana temaram yang diselingi kilatan hijau, kuning, dan biru.

Seorang wanita dengan tatapan tajam dan rambut disanggul ketat seperti kabel koaksial yang digulung rapi—yang kemudian kuketahui bernama Mbak Firewall—berdiri di dekat pintu masuk, memegang sebuah tablet yang layarnya menampilkan diagram jaringan yang membingungkan. Dia menatapku dari atas ke bawah. "Identifikasi sesi?" tanyanya, suaranya datar seperti respons server yang sukses.

"Eh," aku tergagap, "Aku mendapat undangan… pop-up?"

Dia mengernyit. "Pop-up? Metode transmisi tidak standar. Coba sebutkan tiga *port* TCP umum."

Aku panik sejenak. Port TCP? Aku bahkan tidak yakin apa itu. "Mungkin… 80? Untuk… internet?" Aku mencoba mengingat pelajaran komputer SMP. "Lalu… 25? Email?" Aku menebak liar. "Dan… 443? Yang aman?"

Mbak Firewall menatap tabletnya, lalu kembali padaku. "Hm. Kredensial dasar terverifikasi. Silakan masuk. Jangan menyentuh *backbone* utama," katanya, menunjuk ke arah sekelompok kabel tebal yang mengular ke sebuah ruangan lain yang pintunya tertutup rapat. "Dan hindari *collision domain* di dekat area minuman."

Area minuman yang dimaksud adalah sebuah meja kecil di sudut, di atasnya terdapat dispenser air galon yang dimodifikasi dengan selang-selang tambahan dan lampu LED biru, serta nampan berisi apa yang tampak seperti keripik sirkuit dan biskuit berbentuk *port* USB. Aku memutuskan untuk menunda eksplorasi kuliner tersebut.

## Bab 2: Interaksi Aneh dan Protokol yang Tidak Dapat Dipahami

Mencoba berbaur di pesta ini seperti mencoba menegosiasikan perjanjian *peering* BGP tanpa dokumentasi. Aku mendekati seorang pria kurus berkacamata tebal yang sedang sibuk melilitkan kabel *ethernet* berwarna ungu di lengannya seperti gelang. Namanya, seperti yang kudengar dari percakapan sebelah, adalah Djaja Kabelan.

"Permisi," sapaku. "Pesta yang… menarik."

Djaja menoleh, matanya bersinar di balik lensa tebal. "Menarik? Kurang optimal, kataku. Latensinya terasa tinggi malam ini. Kau perhatikan *jitter* dalam percakapan?" Dia menunjuk ke arah dua tamu lain yang tampak berbicara, tetapi dengan jeda beberapa detik di antara setiap kalimat, seolah-olah mereka berkomunikasi melalui koneksi satelit yang buruk. "Aku curiga ada *bottleneck* di *switch* agregasi lantai ini."

"Oh," kataku, tidak tahu harus merespons apa. "Jadi… Anda sering ke sini?"

"Ini *deployment* pertamaku di node ini," jawab Djaja. "Aku biasanya ditugaskan ke *cluster* yang berbeda. Tapi kudengar arsitektur di sini unik. Mereka masih menggunakan beberapa *hub* warisan, kau tahu? *Hub!* Di zaman sekarang!" Dia menggelengkan kepalanya dengan ngeri yang tulus.

Sebelum aku bisa bertanya apa itu *hub* dan mengapa itu begitu mengerikan, seorang pria berperawakan lebih tua dengan setelan jas yang agak kusut dan ekspresi serius mendekat. Dia memperkenalkan dirinya sebagai Pak Protokol.

"Selamat datang di Sesi Sinkronisasi 707," katanya dengan nada resmi. "Saya harap Anda sudah membaca memo tentang prosedur interaksi standar?"

"Memo?" Aku bertanya, merasa semakin tersesat.

Pak Protokol mendesah. "Selalu ada saja yang tidak memeriksa *inbox* metadata mereka. Baiklah, dengarkan baik-baik. Protokol dasar malam ini adalah sebagai berikut: Satu, sapaan harus mencakup pengakuan *acknowledgement* (ACK) verbal atau non-verbal dalam waktu 500 milidetik. Dua, topik percakapan harus relevan dengan parameter sesi saat ini—yaitu, pemeliharaan koherensi jaringan atau eksplorasi potensi *throughput* sosial. Tiga, permintaan data pribadi (seperti nama atau pekerjaan di luar konteks jaringan ini) memerlukan otentikasi dua faktor, biasanya berupa teka-teki logika atau demonstrasi kemampuan *subnetting*."

Aku hanya bisa mengangguk pelan, mencoba memproses aturan-aturan aneh ini. "Jadi… siapa tuan rumahnya?" tanyaku hati-hati, berharap ini termasuk topik yang relevan.

Pak Protokol menunjuk ke arah pusat ruangan, di mana sebuah rak server yang lebih besar dari yang lain berdiri megah. Di atasnya, sebuah *router* nirkabel kelas industri dengan banyak antena berkedip-kedip dengan pola yang kompleks. Sebuah lampu LED kecil berwarna jingga di bagian depannya berkedip dengan ritme yang aneh dan tidak teratur—detail yang entah kenapa menarik perhatianku.

"Itu Mas Router," bisik Pak Protokol. "Entitas inti dari sesi ini. Komunikasinya mungkin agak… terbatas pada lapisan fisik dan data link. Jangan berharap percakapan mendalam tentang filsafat atau cuaca."

Aku menatap Mas Router. Antenanya sedikit bergoyang seiring dengungan kipasnya. Apakah benda itu benar-benar tuan rumahnya? Apakah ini semacam lelucon rumit?

Di sudut lain, aku melihat seorang tamu yang sangat pendiam. Setiap kali seseorang mencoba berbicara dengannya, dia hanya akan menjawab dengan angka. "Bagaimana kabarmu?" tanya seorang wanita. Pria itu menjawab datar, "200 OK." Ketika ditawari minuman, dia menggeleng dan berkata, "403 Forbidden." Saat seseorang tidak sengaja menyenggolnya, dia bergumam, "400 Bad Request." Aku menjulukinya dalam hati sebagai Tamu Kode.

## Bab 3: Misteri di Balik Sesi Sinkronisasi

Seiring berjalannya malam (atau mungkin hanya siklus pemrosesan?), tidak ada yang menjadi lebih jelas. Tidak ada musik dansa, tidak ada pengumuman, tidak ada kue ulang tahun atau pidato perpisahan. Para tamu terus berkeliaran, sesekali memeriksa koneksi pada ponsel mereka (yang anehnya menampilkan bar sinyal Wi-Fi dengan nama SSID "MAS_ROUTER_SESSION_707"), atau berdiskusi dengan nada serius tentang hal-hal seperti "optimasi *packet shaping*" atau "manfaat IPv6 untuk peralatan rumah tangga."

Aku mencoba minuman dari dispenser aneh itu. Rasanya seperti air mineral biasa, tetapi dengan sedikit sensasi statis di lidah. Keripik sirkuit terasa… renyah dan agak logam. Tidak buruk, tapi juga tidak bisa dibilang enak. Lebih seperti sesuatu yang akan kau kunyah saat sedang bosan menunggu *file* besar diunduh.

Aku memberanikan diri mendekati Mas Router. Saat aku berdiri sekitar satu meter darinya, lampu-lampu LED di panel depannya mulai berkedip lebih cepat. Dengungannya sedikit berubah nada, menjadi lebih tinggi. Aku tidak tahu harus berkata apa pada sebuah *router*. "Halo?" ujarku ragu.

Tidak ada jawaban verbal. Hanya serangkaian kedipan lampu hijau, kuning, dan biru yang cepat, hampir seperti kode Morse. Lampu jingga aneh yang kuperhatikan sebelumnya tetap berkedip dengan ritme uniknya, seolah terpisah dari yang lain. Aku merasa seperti sedang mencoba berkomunikasi dengan batu yang sangat canggih.

Mbak Firewall mendekatiku. "Ada masalah *request timeout*?" tanyanya curiga.

"Tidak, tidak," kataku cepat. "Hanya… mengagumi perangkat kerasnya."

"Mas Router adalah inti dari jaringan ini," katanya, hampir dengan nada hormat. "Tanpanya, tidak akan ada koherensi. Tidak ada sesi. Kita semua hanya akan menjadi *endpoint* yang terisolasi."

"Jadi… pesta ini untuk apa?" tanyaku lagi, masih penasaran. "Apakah ini ulang tahun Mas Router? Atau perayaan pemasangan fiber optik baru?"

Mbak Firewall menatapku seolah aku baru saja menanyakan apakah *firewall* bisa digunakan untuk memanggang roti. "Ini bukan 'pesta'," koreksinya. "Ini adalah Sesi Sinkronisasi terjadwal. Tujuannya adalah untuk memvalidasi integritas koneksi antar-node, melakukan *load balancing* sumber daya sosial-komputasi, dan mungkin, jika parameter memungkinkan, menginisiasi protokol *firmware update* kolektif."

Firmware update kolektif? Apakah itu berarti kami semua akan mendapat pembaruan perangkat lunak di otak kami? Aku mulai merasa sedikit pusing. Mungkin karena udara panas, bau ozon, atau konsep bahwa aku mungkin berada dalam semacam eksperimen jaringan sosial yang aneh.

Aku memperhatikan lampu jingga di Mas Router lagi. Kedipannya sepertinya semakin lambat, hampir tidak menentu. Satu kedipan panjang, dua kedipan pendek, jeda… Apakah itu pertanda sesuatu? Djaja Kabelan, yang kebetulan lewat sambil membawa gulungan kabel serat optik seperti selendang, juga memperhatikannya.

"Hm, indikator status *upstream* mulai tidak stabil," gumamnya. "Semoga bukan masalah di *provider*."

Pak Protokol berjalan mendekat, wajahnya tampak lebih serius dari sebelumnya. "Perhatian, semua node," katanya dengan suara yang sedikit lebih keras, memotong dengungan umum. "Terdeteksi anomali pada *uplink* primer. Harap pertahankan koneksi saat ini dan bersiap untuk kemungkinan failover ke koneksi sekunder."

Suasana di ruangan itu berubah. Percakapan terhenti. Semua mata tertuju pada Mas Router. Dengungannya berfluktuasi. Lampu-lampu statusnya berkedip tidak menentu.

## Bab 4: Crash Sistem dan Resolusi yang Tidak Terduga

Tiba-tiba, semua lampu LED di Mas Router—kecuali lampu jingga itu—padam. Dengungan di ruangan itu turun drastis, digantikan oleh keheningan yang canggung. Lampu-lampu di rak server lain mulai berkedip merah. Dispenser air berhenti mengeluarkan sensasi statis. Keripik sirkuit di nampan tampak… memudar, seolah kehilangan resolusi.

"Koneksi terputus!" seru Djaja Kabelan, panik. "Kita kehilangan *heartbeat* dari *core*!"

"Tenang!" perintah Mbak Firewall, meskipun suaranya sedikit bergetar. "Aktifkan prosedur darurat. Semua node, beralih ke mode *read-only*!"

Tamu Kode bergumam pelan, "503 Service Unavailable."

Pak Protokol tampak pucat. "Ini belum pernah terjadi sebelumnya dalam siklus operasi terjadwal."

Keheningan menyelimuti ruangan selama beberapa menit yang terasa seperti jam. Kami semua hanya berdiri di sana, menatap Mas Router yang gelap dan diam, kecuali satu lampu jingga yang kini menyala solid, tidak berkedip sama sekali. Rasanya seperti dunia digital kecil kami telah runtuh. Apa yang terjadi sekarang? Apakah kami terjebak di sini? Apakah kami perlu di-*reboot* secara manual?

Lalu, sama tiba-tibanya seperti saat padam, lampu jingga itu mulai berkedip lagi. Kali ini dengan pola yang sangat cepat dan teratur. Hijau-jingga-hijau-jingga. Serangkaian bunyi *bip* rendah terdengar dari speaker internal Mas Router, diikuti oleh suara klasik modem *dial-up* yang sedang melakukan *handshake*. Suara yang anehnya menenangkan dalam konteks ini.

Lampu-lampu status lainnya mulai menyala kembali, satu per satu. Dengungan kipas kembali mengisi ruangan. Keripik sirkuit di nampan kembali tampak solid. Dispenser air mengeluarkan bunyi *gluk* kecil.

Mas Router mengeluarkan satu bunyi *bip* panjang yang nyaring.

Pak Protokol menghela napas lega, merapikan jasnya. "Protokol Inisiasi Ulang Selesai," umumkannya. "Sinkronisasi berhasil divalidasi. *Firmware* kolektif telah diperbarui ke versi 7.0.8-stable." Dia tersenyum tipis, yang pertama kulihat malam itu. "Sesi Sinkronisasi 707 dinyatakan sukses."

Para tamu lainnya mulai mengangguk setuju, seolah ini adalah hasil yang diharapkan. Djaja Kabelan mulai menggulung kembali kabelnya dengan lebih tenang. Tamu Kode berkata, "200 OK," dengan nada puas.

Mbak Firewall menatap tabletnya. "Log menunjukkan *uptime* telah direset. Semua koneksi stabil. Anda boleh melanjutkan interaksi… atau memulai prosedur *logout*."

Rasanya aneh. Apakah "pesta" ini memang hanya sebuah acara pembaruan *firmware* massal yang menyamar? Apakah *crash* tadi adalah bagian dari prosesnya? Lampu jingga itu… apakah itu indikator proses pembaruan? Aku merasa tidak mendapatkan jawaban, hanya lebih banyak pertanyaan.

Satu per satu, para tamu mulai mendekati pintu. Tidak ada ucapan selamat tinggal yang panjang atau basa-basi. Mereka hanya menempelkan telapak tangan mereka ke *keypad* di samping pintu, yang kini menyala biru. Terdengar bunyi *bip*, dan mereka melangkah keluar, menghilang ke koridor rumah susun. Proses *logout*, rupanya.

Aku mengikuti mereka. Meletakkan tanganku di *keypad*. Bunyi *bip*. Pintu terbuka. Aku melangkah keluar dari unit 707 yang panas dan berdengung itu, kembali ke keheningan malam koridor rumah susun. Udara terasa segar, normal.

Saat aku berjalan menuju lift, aku memeriksa ponselku. Tidak ada notifikasi baru. Tidak ada jejak SSID "MAS_ROUTER_SESSION_707". Seolah-olah semua itu tidak pernah terjadi. Apakah aku baru saja menghadiri pesta paling aneh dan tidak jelas dalam sejarah manusia, atau aku baru saja menjadi bagian dari diagnostik jaringan skala besar? Aku tidak tahu pasti.

Satu hal yang pasti, lain kali jika ada *pop-up* aneh muncul di laptopku menawarkan "Sinkronisasi Kolektif," aku mungkin akan memilih "Tolak (Packet Loss Diharapkan)". Atau mungkin tidak. Siapa tahu *update firmware* berikutnya membawa fitur baru yang menarik?

---
**Illustration:** "A cramped, dimly lit apartment living room overflowing with humming server racks and a chaotic tangle of colorful ethernet cables snaking across the floor, walls, and ceiling. In the center stands a large industrial router with many antennas ('Mas Router'), one specific small orange LED glowing prominently. Awkward guests, including one man tangled in purple cables ('Djaja Kabelan') and another man ('Tamu Kode') looking vacant, stand around drinking from a modified water dispenser with LED lights and eating snacks shaped like circuit boards and USB ports. The overall atmosphere is a bizarre fusion of a tech support center and a deeply uncomfortable social gathering."