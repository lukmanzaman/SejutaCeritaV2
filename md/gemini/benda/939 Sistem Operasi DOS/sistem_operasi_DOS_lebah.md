# Algoritma Nektar Berbasis Karakter

Dionisius Puspawijaya, seorang pria yang usianya sudah cukup matang untuk mengingat bunyi modem dial-up namun semangatnya masih tertinggal di era disket floppy, memiliki keyakinan teguh: semua masalah di alam semesta, dari kemacetan lalu lintas hingga ketidakmampuan lebah peliharaannya menghasilkan madu berkualitas ekspor, dapat diselesaikan dengan penerapan prinsip-prinsip dasar Microsoft Disk Operating System. Atau setidaknya, sesuatu yang sangat mirip dengannya.

Di balkon apartemennya yang sempit, terjepit di antara jemuran tetangga dan pot tanaman lidah mertua yang tampak kritis, Dion memandang sarang lebahnya dengan tatapan seorang sistem analis yang menemukan bad sector di hard drive utama peradaban. Sarang itu, sebuah kotak kayu standar yang seharusnya penuh dengungan harmonis dan aktivitas produktif, malah lebih mirip *server* yang sedang *hang*. Lebah-lebahnya, alih-alih mengumpulkan nektar dan serbuk sari dengan efisiensi terstruktur, tampak lebih sibuk melakukan manuver terbang tak berarti atau sekadar berkerumun di pintu masuk sarang seolah sedang menunggu *prompt* C:\>.

"Ini tidak bisa dibiarkan," gumam Dion pada seekor lebah yang mendarat sesaat di ujung hidungnya sebelum terbang lagi dengan gaya yang Dion anggap sebagai 'fragmentasi data pergerakan'. "Kalian ini makhluk dengan sistem operasi biologis yang luar biasa, tapi jelas butuh *defrag*. Atau mungkin *reboot* total."

Keyakinan inilah yang mendorongnya menciptakan mahakarya teknologi terapan yang paling ambisius (dan mungkin paling tidak waras) dalam sejarah perlebahan urban: Bee-OS Command Interface v.0.9 beta. Perangkat ini terdiri dari sebuah keyboard IBM Model M klasik—yang tombolnya berbunyi seperti tepukan tangan dewa kecil setiap kali ditekan—terhubung melalui serangkaian kabel pelangi kusut ke sebuah *array* pengeras suara piezoelektrik seukuran kancing dan beberapa aktuator getar mini yang ditempelkan secara strategis di dinding sarang. Teorinya, setidaknya menurut catatan Dion yang ditulis di belakang tagihan listrik bulan lalu, adalah bahwa kombinasi frekuensi audio spesifik dan pola getaran dapat diterjemahkan oleh kesadaran kolektif lebah sebagai perintah imperatif. Semacam DOS, tapi untuk serangga.

Di sudut lain balkon, tergeletak di atas tumpukan majalah komputer lawas, sebuah kotak kardus berisi disket floppy 5.25 inci tampak menganga. Salah satu disket, berwarna krem pudar dengan label tulisan tangan yang hampir tak terbaca, sedikit menyembul keluar. Label itu, jika disipitkan, bertuliskan "PROGRAM CADANGAN SARANG V.1.0 - JANGAN DIHAPUS!". Dion pernah melihatnya sekilas beberapa minggu lalu saat memilah barang rongsokan, menganggapnya sebagai sisa proyek pemrograman database resep masakan ibunya yang gagal total di tahun 90-an, lalu melupakannya.

## Inisialisasi Protokol Sengat

"Baiklah, koloni," Dion mengumumkan pada sarangnya, jemarinya melayang di atas keyboard dengan antisipasi seorang konduktor orkestra gila. "Mari kita mulai dengan sesuatu yang mendasar. Inisialisasi urutan pengumpulan."

Ia mengetik dengan khidmat: `LOAD "NECTAR_COLLECT.BAS"` lalu menekan Enter.

Keyboard berderak. Pengeras suara piezoelektrik mengeluarkan serangkaian bunyi 'bip' dan 'bup' bernada tinggi yang menyakitkan telinga manusia normal, namun Dion yakin ini adalah sintaksis yang sempurna untuk lebah. Aktuator getar berdengung lembut.

Hasilnya… kurang memuaskan.

Sekelompok lebah pekerja yang tadinya berkerumun di pintu masuk memang terbang, tetapi alih-alih menuju petunia Bu Tumini di balkon seberang (sumber nektar terdekat yang diketahui), mereka terbang lurus ke atas, menabrak langit-langit balkon, dan jatuh ke lantai dalam keadaan sedikit pusing. Beberapa lainnya mulai terbang dalam pola spiral yang semakin ketat, seolah terjebak dalam *infinite loop*. Satu lebah, yang Dion secara mental juluki #BEEF (karena dengungannya terdengar seperti kode hex tersebut), mulai mencoba mengumpulkan debu dari lantai balkon.

"Hmm," gumam Dion, menggaruk dagunya. "Mungkin ada *syntax error*? Atau… memori tidak cukup?" Ia melirik sarangnya. "Kalian butuh `HIMEM.SYS` versi lebah, sepertinya."

Terdengar suara batuk keras dari balkon sebelah. Bu Tumini, pemilik warteg legendaris "Tumini Jaya Nikmat Selalu" dan pengamat tetap keanehan Dion, menyembulkan kepalanya dari balik jemuran handuk bergambar bebek karet.

"Mas Dion!" suaranya melengking, memotong konsentrasi Dion. "Itu suara *nging-nging* aneh dari tempatmu lagi, ya? Lebahmu nggak lagi bikin masalah, kan? Kemarin cucu saya digigit tawon, jangan-jangan itu lebahmu yang lagi nyasar!"

Dion tersenyum kaku. "Bukan, Bu Tumini. Ini… eh… sistem alarm anti-maling baru. Menggunakan frekuensi ultrasonik lebah."

Bu Tumini menyipitkan matanya. "Ultrasonik kok bunyinya kayak radio rusak? Awas ya, Mas. Kalau sampai lebahmu itu ganggu pelanggan saya lagi cari ketenangan sambil makan soto, saya lapor Pak RT!"

Ancaman Bu Tumini selalu menggantung seperti *error message* yang tak bisa ditutup. Dion curiga, jangan-jangan Bu Tumini diam-diam menyemprotkan sesuatu ke arah sarangnya. Mungkin semprotan anti-serangga beraroma pandan yang ia lihat dijual di warungnya. Itu bisa menjelaskan perilaku anomali lebah-lebah ini. Sebuah sabotase halus!

## Error 404: Kewarasan Not Found

Bertekad untuk mengatasi 'interferensi eksternal' (baca: Bu Tumini) dan 'bug internal' (baca: ketidakmampuan Bee-OS), Dion memutuskan untuk mencoba pendekatan yang lebih agresif.

"Oke, mari kita coba optimalkan alokasi sumber daya," katanya pada keyboard. Ia mengetik: `MEMMAKER /BATCH`

Serangkaian bunyi 'cit-cit-cit' dan getaran kompleks terpancar dari perangkatnya. Kali ini, respons lebah lebih… terstruktur. Mereka berhenti terbang tak tentu arah dan mulai bergerak serempak. Mereka terbang keluar sarang dalam formasi yang rapi, menuju… tempat sampah di ujung gang.

Dion menganga ketika lebah-lebahnya kembali beberapa menit kemudian, masing-masing membawa 'harta karun' baru: sobekan kertas tisu, sepotong bungkus permen, tutup botol plastik, bahkan sehelai rambut palsu berwarna ungu neon yang entah berasal dari mana. Mereka dengan hati-hati memasukkan temuan ini ke dalam sel-sel sarang yang seharusnya berisi madu.

"Tidak, tidak, tidak!" seru Dion, panik. "Itu bukan *resource* yang benar! `CHKDSK /F`! Coba perbaiki struktur file sarang!"

Perintah `CHKDSK` menghasilkan serangkaian dengungan panjang dan rendah yang terdengar seperti mantra sedih. Lebah-lebah berhenti mengangkut sampah. Mereka mulai membongkar sebagian struktur sarang lilin mereka sendiri dan membangunnya kembali dalam bentuk… logo Windows 95 yang sedikit miring dan terdistorsi. Lengkap dengan efek *gradient* kasar yang dibuat dari propolis berwarna berbeda.

"Astaga," bisik Dion. Ini lebih buruk dari *Blue Screen of Death*. Ini… *Bees Screen of Despair*.

Bu Tumini kembali muncul. "Mas Dion! Itu lebahmu ngapain bawa-bawa tutup botol Fanta saya?! Itu buat setoran ke bank sampah, tahu!"

"Ini… eh… program daur ulang baru, Bu!" dalih Dion cepat. "Sangat ekologis. Mereka sedang memilah sampah organik dan anorganik."

"Organik anorganik gundulmu!" bentak Bu Tumini. "Itu sarang bentuknya kok jadi aneh gitu? Kayak jendela rusak? Kamu main ilmu hitam ya, Mas?!"

Kecurigaan Dion pada Bu Tumini sebagai penyabot semakin kuat. Jelas wanita itu menggunakan semacam frekuensi pengganggu dari mesin kasir tuanya atau dari radio dangdut koplo yang selalu menyala di warungnya untuk mengacaukan sinyal Bee-OS. Ini perang!

## Debugging Dengungan Ver. 6.22

Hari-hari berikutnya adalah spiral kekacauan yang semakin menurun. Dion mencoba berbagai perintah klasik: `SCANDISK /SURFACE`, `DEFRAG /F`, bahkan `FDISK /MBR` (yang untungnya tidak menghasilkan efek apa pun selain membuat lebah berdengung dalam nada minor selama satu jam). Setiap upaya hanya menghasilkan perilaku yang lebih aneh. Pernah suatu kali perintah `COPY CON HIVE.TXT` membuat para lebah mencoba menulis pesan "HELP" menggunakan jejak propolis di dinding balkon, sebelum mereka menyerah dan kembali mengatur tutup botol.

Dion mulai putus asa. Dia bahkan mencoba mencari manual DOS asli di pasar loak online, berharap menemukan 'perintah lebah' rahasia yang mungkin terlewat. Hasilnya nihil, kecuali dia hampir tertipu membeli "Manual MS-DOS 6.22 Edisi Kolektor Berlapis Emas" seharga tiga juta rupiah dari penjual di Vladivostok.

Dia duduk termenung di depan Bee-OS Interface, menatap sarang berbentuk logo Windows 95 yang kini mulai dilapisi debu dan beberapa sampah baru (termasuk kuitansi warteg Bu Tumini yang tertiup angin). Lebah-lebahnya tampak lesu, berdengung pelan seolah kehabisan baterai CMOS. Bu Tumini sudah tiga kali mengancam akan membawa Satpol PP Lebah (jika ada lembaga semacam itu).

Mungkin ini saatnya menyerah. Mungkin lebah dan DOS memang tidak berjodoh. Mungkin dia harus kembali ke pekerjaan lamanya memperbaiki printer dot matrix.

Dalam keputusasaan, tangannya tanpa sadar menekan tombol `F1` di keyboard IBM Model M-nya. Tombol Help. Sebuah kebiasaan lama dari zaman ketika internet belum ada dan satu-satunya harapan adalah file bantuan offline yang seringkali sama membingungkannya dengan masalah itu sendiri.

Tidak ada layar bantuan yang muncul, tentu saja. Bee-OS tidak punya fitur itu. Yang terjadi adalah sesuatu yang jauh lebih aneh.

Semua pengeras suara piezoelektrik mengeluarkan satu bunyi 'PING!' yang jernih dan harmonis. Getaran berhenti total. Keheningan sesaat menyelimuti balkon, hanya terpecah oleh suara lalu lintas jauh dan desahan pasrah Dion.

Lalu, dengungan dimulai lagi. Tapi kali ini berbeda. Bukan dengungan kacau atau sedih. Bukan pula dengungan perintah Bee-OS.

Seluruh koloni lebah, serempak, mulai berdengung. Nada-nadanya familiar, elektronik, namun dimainkan dalam kunci minor yang melankolis. Mereka berdengung… lagu tema Tetris.

Dion ternganga. Lagu itu terus berlanjut selama sekitar satu menit, sebuah rendition akapela lebah yang menghantui dan anehnya menenangkan. Bu Tumini, yang kebetulan sedang menyiram tanaman, berhenti dan mendongak, ekspresinya campuran antara bingung dan curiga.

Ketika nada terakhir menghilang, keajaiban terjadi. Lebah-lebah itu, seolah baru saja menjalani sesi meditasi sonik yang mendalam, mulai bergerak dengan tujuan yang jelas. Mereka mengabaikan sampah. Mereka mengabaikan logo Windows 95. Mereka terbang keluar, kali ini lurus menuju petunia Bu Tumini dan bunga-bunga lain di sekitar kompleks apartemen. Mereka kembali beberapa saat kemudian, kaki-kaki kecil mereka sarat dengan serbuk sari kuning cerah, bukan debu atau tutup botol. Mereka mulai bekerja di sarang, memperbaiki struktur yang rusak dengan efisiensi yang tenang dan teratur.

Dion tidak percaya. Tombol `F1`? Tombol Help sialan itu? Itukah solusinya selama ini? Tersembunyi di tempat paling jelas, sebuah fungsi universal yang bahkan dipahami oleh kesadaran kolektif lebah? Mungkin `F1` adalah perintah biologis kuno untuk 'Minta Bantuan Universal' atau 'Reset ke Pengaturan Pabrik Alam'.

Dia menatap keyboardnya, lalu ke sarang yang mulai berdengung normal. Dia melirik ke tumpukan majalah dan kotak disket di sudut. Tunggu sebentar.

## Warisan Floppy yang Terlupakan

Rasa penasaran mengalahkan kelegaannya. Dion bangkit dan berjalan ke sudut balkon. Dia mengambil disket 5.25 inci berwarna krem pudar itu. "PROGRAM CADANGAN SARANG V.1.0 - JANGAN DIHAPUS!". Dia tidak pernah benar-benar mencoba membacanya. Dia bahkan tidak punya drive floppy 5.25 inci lagi.

Tapi dia punya Bee-OS Interface. Mungkin…

Dengan hati-hati, seolah menangani artefak kuno (dan memang begitu), Dion mencoba memasukkan logika 'membaca disket' ke dalam sistemnya. Dia tidak bisa benar-benar membaca data digitalnya, tapi mungkin dia bisa 'memindai' struktur fisiknya? Dia mengetik perintah spekulatif: `SCAN A: /PHYSICAL /TRANSLATE_TO_BEE_VIBRATION`

Keyboard berderak. Kali ini, tidak ada bunyi bip atau cit. Hanya getaran. Aktuator di sarang mulai bergetar dalam pola yang sangat kompleks, berdenyut dengan ritme yang aneh dan tidak teratur. Lampu indikator drive virtual di antarmukanya berkedip-kedip liar.

Lebah-lebah, yang tadinya bekerja dengan damai, berhenti. Mereka berkerumun, tampak gelisah. Dengungan mereka berubah menjadi nada rendah yang beresonansi.

Lalu, sesuatu mulai terbentuk di tengah sarang. Lilin baru diproduksi dengan kecepatan luar biasa. Lebah-lebah bekerja serempak, membangun struktur heksagonal yang presisi, tetapi polanya… berbeda. Lebih efisien. Lebih padat. Ada semacam keindahan geometris asing di dalamnya.

Setelah sekitar sepuluh menit, proses itu berhenti. Sarang itu kini memiliki bagian tengah yang tampak sangat berbeda, hampir seperti mesin biologis yang rumit. Dan di pusatnya, terbuat dari lilin paling murni, adalah sebuah simbol kecil: bukan logo Windows, bukan pula pola acak. Itu adalah logo spiral sederhana yang Dion samar-samar kenali dari sampul buku fiksi ilmiah murah yang pernah dibacanya.

Dion menelan ludah. Disket itu… bukan database resep ibunya. Itu adalah sesuatu yang lain. Sesuatu yang mungkin sebaiknya tetap terlupakan di dalam kotak kardus. Apa sebenarnya isi "PROGRAM CADANGAN SARANG V.1.0" itu? Siapa yang membuatnya?

Tiba-tiba, seekor lebah terbang mendekati Dion, melayang tepat di depan wajahnya. Dengungannya terdengar jelas, bukan lagi #BEEF atau nada Tetris. Itu adalah serangkaian klik dan bip pendek yang membentuk pola ritmis. Kode Morse?

"... --- ...", dengung lebah itu. S. O. S.

Dion mundur selangkah, menabrak pot lidah mertua. Dia menatap sarang baru yang efisien namun menyeramkan itu, lalu ke lebah pembawa pesan di depannya. Dia baru saja 'menginstal' sesuatu yang jauh lebih kompleks—dan mungkin jauh lebih berbahaya—daripada DOS sederhana ke dalam koloni lebahnya.

Bu Tumini berteriak lagi dari sebelah. "Mas Dion! Itu lebahmu sekarang terbangnya kok muter-muter kayak satelit?! Kamu pesan alien pakai Go-Food, ya?!"

Dion hanya bisa menatap ngeri pada keyboard Bee-OS-nya. Mungkin sudah waktunya mencoba tombol `Ctrl+Alt+Del`. Atau mungkin, lebih baik lagi, `FORMAT C:`. Kali ini, untuk sarangnya.

---
**Illustration:** "A chaotic apartment balcony scene. A disheveled middle-aged Indonesian man (Dion) in a slightly singed t-shirt stares in horror at an old beige MS-DOS keyboard connected by a mess of rainbow wires to a beehive. The beehive is partially rebuilt into a bizarrely efficient, alien-looking geometric structure made of beeswax, glowing faintly. In the center of the new structure is a small spiral logo. One bee hovers directly in front of the man's face, seemingly buzzing Morse code (...---...). In the background, a neighboring woman (Bu Tumini) leans over her balcony railing, pointing accusingly, surrounded by laundry and potted plants. Style: Detailed absurdist cartoon, vibrant colors, slightly fish-eye lens perspective, capturing the panic and strangeness."