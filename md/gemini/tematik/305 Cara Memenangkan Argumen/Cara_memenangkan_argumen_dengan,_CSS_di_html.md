# Saga Penyelarasan Tombol Terakhir

## Misteri Piksel Bergeser di Departemen Estetika Digital

Bambang "Pixel" Purnomo menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi lubang hitam mini atau diskon besar-besaran di toko perkakas. Di hadapannya terbentang portal internal Departemen Penataan Estetika Digital Nasional (PEDeNa), sebuah mahakarya birokrasi digital yang kerumitannya hanya bisa disaingi oleh formulir pajak antargalaksi. Tugas Bambang, yang tertera dalam memo setebal buku telepon dengan kop surat berlogo elang memegang kuas cat, terdengar sederhana: memastikan sebuah tombol—Tombol Konfirmasi Katalog Warna Penjepit Kertas Standar Nasional (TK KWP SN)—berada tepat di tengah layar.

Masalahnya, tombol itu menolak.

Bukan penolakan keras kepala ala demonstran membawa spanduk. Bukan. Ini lebih halus, lebih menyebalkan. Tombol itu, dengan label "OKE FIX DEAL WARNA INI!", tampak sempurna di hampir semua resolusi. Tapi, pada lebar layar antara 1024 piksel dan 1027.5 piksel (sebuah rentang yang, secara statistik, hanya dimiliki oleh tiga tablet model lama dan monitor cembung milik wakil kepala departemen urusan penjilidan spiral), tombol itu bergeser sekitar 3 piksel ke kiri. Tidak banyak, memang. Tapi dalam dunia PEDeNa, di mana gradasi warna abu-abu saja memiliki sub-komite pengawas sendiri, 3 piksel adalah bencana estetika skala Richter 7.

Lebih parahnya lagi, pergeseran ini hanya terjadi jika portal diakses menggunakan peramban resmi departemen: KijangPeramban V.0.8 Alpha RC2. Sebuah peramban yang konon dibangun dari nol menggunakan bahasa pemrograman "Sansekerta Digital" dan diklaim oleh Kepala Departemen, Pak Dibyo Waskito, memiliki "jiwa nusantara yang terkompresi secara lossless". Bagi Bambang, KijangPeramban lebih terasa seperti memiliki jiwa kusir delman yang mabuk tuak—tak terduga, sering mogok, dan selalu menuju arah yang tidak diinginkan. Dan hanya terjadi pada hari Selasa. Selalu Selasa.

"Kau mempermainkanku, bukan?" gumam Bambang pada layar, lebih tepatnya pada inspektur elemen KijangPeramban yang menampilkan baris-baris kode CSS dari fail bernama 'TataRiasResmi_v42_final_REVISI_FINAL_banget_JANGANeditLAGI.css'. Fail itu sendiri sudah merupakan artefak arkeologi digital, penuh dengan komentar misterius seperti /* Diperbaiki oleh Gunawan angkatan '98 - Semoga arwahnya tenang di sisi server */ dan blok !important yang ditumpuk seperti benteng pertahanan terakhir melawan invasi desain modern.

Bambang merasa fail CSS itu memiliki kesadaran sendiri. Bukan kesadaran seperti manusia, tentu saja, lebih mirip kesadaran batu kerikil yang sangat, sangat pasif-agresif. Ia bisa merasakan fail itu seolah menyeringai setiap kali properti margin: auto; miliknya diabaikan begitu saja oleh KijangPeramban yang berjiwa nusantara itu.

"Aku tahu kau di sana," bisik Bambang lagi, jarinya melayang di atas keyboard, siap mengetikkan selector CSS yang lebih spesifik, lebih kejam. Mungkin body > div#kontainer-utama > main.konten-inti section#bagian-penting > div.bungkus-tombol-kritis > button.tombol-konfirmasi-warna-penjepit-kertas-standar-nasional { text-align: center !important; position: relative !important; left: 1.5px !important; /* Rasakan ini! */ }. Tapi ia tahu, oh ia tahu, itu hanya akan memancing pembalasan dari sudut lain stylesheet yang tak terduga. Mungkin semua border akan berubah jadi garis putus-putus berwarna ungu neon.

## Sang Maestro Kekacauan dan Aroma Birokrasi

Di kubikel sebelahnya, terdengar suara ketikan riang gembira. Itu pasti Gugun "Div" Darmawan, kolega sekaligus antitesis filosofi pemrograman Bambang. Jika Bambang adalah penganut Zen dalam struktur HTML dan keanggunan CSS, Gugun adalah penganut aliran 'Pemrograman Gaya Bebas'—sebuah mazhab yang memandang inline styles, tag <span> kosong untuk perataan, dan penggunaan !important berulang kali sebagai puncak ekspresi artistik digital.

"Masih berkutat dengan tombol keramat itu, Mbang?" tanya Gugun ceria, kepalanya muncul dari balik partisi kubikel. Rambutnya berdiri acak-acakan, seolah baru saja bergulat dengan konsep z-index. "Sudah coba jurus andalanku?"

Bambang menghela napas. Jurus andalan Gugun biasanya melibatkan kombinasi position: absolute;, angka left dan top yang tampak dipilih secara acak menggunakan dadu, dan diakhiri dengan mantra sakti transform: translateX(-50.0000001%); /* Semoga berhasil ya! Aku sih optimis! */. Hasilnya memang kadang tombolnya di tengah, tapi elemen lain di halaman itu biasanya akan terpencar seperti habis terkena ledakan bom logika.

"Belum, Gun. Aku masih mencoba jalur diplomasi," jawab Bambang datar. "Mencoba memahami kenapa dia tidak mau nurut."

"Diplomasi? Sama CSS?" Gugun tertawa terbahak-bahak, suara tawanya mirip suara modem dial-up yang sedang sekarat. "Mbang, Mbang. CSS itu kayak kucing. Dia cuma nurut kalau dia mau. Mending langsung paksa aja pakai !important paling kuat sedunia!"

"Dan membuat semua padding di footer jadi negatif?" balas Bambang sinis. Terakhir kali Gugun 'membantu', halaman profil pegawai berubah menjadi kolase abstrak foto KTP yang tumpang tindih dengan diagram pai anggaran departemen.

Gugun mengangkat bahu. "Seni itu butuh pengorbanan, Mbang. Kadang, demi sebuah tombol yang presisi, seisi alam semesta digital harus rela sedikit berantakan. Itu namanya collateral beauty."

Bambang memilih untuk tidak menanggapi. Ia kembali menatap kode. Sesuatu yang lain mengganggunya hari ini, selain tombol sialan itu. Sebuah aroma samar namun persisten. "Aroma Birokrasi Segar," pengharum ruangan otomatis standar PEDeNa, yang disemprotkan setiap jam, tepat di menit ke-30. Baunya campuran aneh antara kertas tua yang lembap, tinta printer yang baru mengering, dan teh basi yang didiamkan semalaman. Aroma itu selalu membuat kepalanya sedikit pening. Ia melirik kalender di mejanya. Selasa. Tentu saja Selasa.

Di sudut mejanya, tiga mug berwarna abu-abu identik berjejer rapi. Itu adalah ritual paginya: menyelaraskan ketiga mug itu dengan presisi milimeter menggunakan penggaris kecil yang selalu dibawanya. Itu memberinya sedikit rasa kontrol di tengah kekacauan digital yang melandanya setiap hari. Hari ini, entah kenapa, mug-mug itu tampak sedikit... tidak sinkron. Mungkin hanya perasaannya saja.

Ia juga membuka aplikasi antik di ponselnya: replika jam kukuk digital milik neneknya. Aplikasi itu tidak hanya menunjukkan waktu, tapi juga mencatat log aktivitasnya dengan cap waktu yang presisi hingga seperseribu detik. Setiap kali ia menyimpan perubahan pada fail CSS, setiap kali ia me-refresh KijangPeramban, setiap kali ia mengumpat pelan, jam kukuk digital itu mencatatnya. Ini adalah bagian dari sistem pembuktiannya jika suatu saat ia dituduh merusak portal secara sengaja oleh Pak Dibyo. Atau oleh Gugun. Atau oleh fail CSS itu sendiri.

## Eskalasi Absurditas dan Pesan Leluhur Digital

Hari-hari berikutnya adalah kabut kafein, kode, dan keputusasaan. Pak Dibyo mulai meminta laporan harian tentang progres penyelarasan tombol, yang harus dicetak rangkap tiga, menggunakan font Papyrus ukuran 11.5pt, dan dijilid dengan staples berwarna emas (karena emas melambangkan 'prestise digital', menurut memo terbaru).

Gugun, dengan niat baik yang destruktif, suatu malam menyelinap dan mencoba 'membantu'. Keesokan paginya, Bambang menemukan tombol TK KWP SN memang berada di tengah. Sempurna. Namun, seluruh teks lain di halaman itu berubah warna menjadi magenta transparan dan berkedip-kedip mengikuti irama lagu "Maju Tak Gentar" versi MIDI. Butuh waktu tiga jam bagi Bambang untuk mengembalikan kekacauan itu, sambil menahan keinginan untuk menggunakan keyboard-nya sebagai alat musik perkusi di kepala Gugun.

Dalam penjelajahannya di kedalaman 'TataRiasResmi_v42_final_REVISI_FINAL_banget_JANGANeditLAGI.css', Bambang menemukan lebih banyak lagi keanehan. Komentar-komentar seperti /* Bagian ini disentuh oleh Pak Budi sebelum pensiun. Auranya kuat. Jangan diubah. */ atau /* Selektor ini adalah warisan leluhur digital. Mengubahnya dapat menyebabkan ketidakstabilan dimensi viewport. Serius. */. Ada juga blok kode sepanjang 200 baris yang diberi komentar /* Fungsi? Entahlah. Tapi kalau dihapus, logo PEDeNa jadi miring 1 derajat ke kiri. Sudah dicoba. Jangan tanya kenapa. */.

Bambang mulai merasa kewarasannya menipis. Ia mulai berbicara lebih intens pada monitornya. "Ayolah, Kawan CSS," bujuknya pada suatu sore yang gerimis. "Kita bisa selesaikan ini baik-baik. Kau ingin di tengah, aku ingin kau di tengah. Apa susahnya?"

Layar KijangPeramban hanya menampilkan tombol yang masih bergeser 3 piksel ke kiri. Bambang bersumpah ia melihat sudut tombol itu sedikit terangkat, seolah tersenyum mengejek. Ia mulai mencurigai Gugun melakukan sabotase menggunakan metode yang lebih canggih. Mungkin gelombang psikis yang dipancarkan melalui susunan <div> bersarang yang buruk? Atau mungkin... mungkin fail CSS itu benar-benar hidup dan membencinya secara pribadi?

Malam itu, ia tidak pulang. Ia menghabiskan waktu berjam-jam membuat diagram di papan tulis putih, memetakan alur warisan (inheritance) dan kekhususan (specificity) CSS seperti silsilah keluarga kerajaan Eropa yang penuh skandal dan perkawinan sedarah. Ia mencoba mengisolasi masalah, mengomentari bagian demi bagian kode, berharap menemukan biang keladinya. Tapi setiap kali ia merasa dekat, tombol itu seolah bermain petak umpet, masalahnya berpindah ke properti lain, ke selector lain, ke kondisi media query yang berbeda.

Ia mulai melihat kode hex warna dalam mangkuk mi instan rasa kari ayam favoritnya (#FFD700 untuk kuah, #DEB887 untuk mi, #A0522D untuk serpihan daging kering). Ia yakin mendengar KijangPeramban terkekeh pelan setiap kali ia menekan F5. Kewarasannya bukan lagi menipis, tapi sudah terurai menjadi piksel-piksel individual yang mengambang tak tentu arah.

## Pencerahan Aroma dan Mug yang Tak Sejajar

Hari Penilaian Akhir Tiba. Selasa lagi. Pak Dibyo berdiri di belakang Bambang, auranya memancarkan ketidaksabaran birokratis. Gugun mengintip dari kubikelnya, wajahnya penuh antisipasi, seolah menunggu pertunjukan kembang api digital. Tekanan terasa begitu berat, Bambang bisa merasakannya menekan setiap atom di tubuhnya.

Dengan tangan gemetar, didorong oleh campuran putus asa dan empat cangkir kopi instan paling pekat, Bambang bersiap melakukan hal yang tak terpikirkan: rantai !important terpanjang dalam sejarah PEDeNa. Sebuah tindakan brutal yang akan memaksa tombol itu ke tengah, meskipun harus mengorbankan seluruh tatanan alam semesta digital portal internal.

Jarinya melayang di atas tombol !. Keringat dingin membasahi keningnya. Ia melirik ke samping, mencari sedikit ketenangan pada ritual paginya. Matanya tertuju pada tiga mug abu-abu di mejanya.

Dan ia melihatnya.

Mug paling kanan. Sedikit, hanya sepersekian milimeter, tidak sejajar dengan dua mug lainnya.

Sesuatu dalam otaknya berputar. Sebuah koneksi aneh terbentuk. Mug yang tidak sejajar. Hari Selasa. Tombol yang bergeser. Aroma Birokrasi Segar yang menyengat hidungnya saat itu. Kepalanya yang pening.

Ia meraih penggaris kecilnya, mengabaikan tatapan bingung Pak Dibyo dan Gugun. Dengan hati-hati, ia menyelaraskan kembali ketiga mug itu hingga sempurna. Lalu, ia membuka aplikasi jam kukuk digitalnya, menatap log aktivitas yang tercatat dengan cermat.

Ia memfilter log untuk hari Selasa saja. Ia melihat cap waktu saat tombol itu mulai bergeser di KijangPeramban. Lalu ia mencocokkannya dengan jadwal semprotan pengharum ruangan otomatis.

Cocok. Tepat di menit ke-30 setiap jam.

Sebuah teori gila, absurd, namun entah kenapa terasa sangat masuk akal dalam konteks PEDeNa, terbentuk di benaknya. Aroma Birokrasi Segar. KijangPeramban V.0.8 Alpha RC2 yang konon memiliki "jiwa nusantara" dan mungkin juga sensor partikel atmosfer eksperimental yang tidak terdokumentasi.

Dengan gerakan cepat, Bambang membuka halaman konfigurasi tersembunyi KijangPeramban (about:config, sebuah tempat yang bahkan teknisi IT departemen takut untuk membukanya). Ia mencari kata kunci 'atmosfer'. Dan di sanalah ia menemukannya: sebuah boolean flag bernama browser.rendering.experimental.atmosphericParticleInfluence.enabled dengan nilai true.

Deskripsinya samar: "Menyesuaikan rendering sub-piksel berdasarkan kepadatan partikel udara terdeteksi. Mungkin tidak stabil. Gunakan dengan risiko ditanggung browser."

Bambang mengubah nilainya menjadi false. Ia menahan napas. Ia menekan F5.

Tombol TK KWP SN. Tepat di tengah. Sempurna. Stabil. Tidak bergeser satu piksel pun.

Keheningan melanda kubikel itu. Pak Dibyo mengerjapkan matanya. Gugun ternganga.

Pengharum ruangan itu. Bahan kimia spesifik dalam "Aroma Birokrasi Segar" rupanya mengganggu sensor partikel udara超sensitif (dan jelas buggy) milik KijangPeramban. Gangguan ini, pada gilirannya, memengaruhi cara mesin rendering peramban itu menginterpretasikan nilai piksel fraksional yang digunakan oleh properti flexbox atau margin: auto untuk pemusatan horizontal. Efek ini hanya cukup signifikan untuk terlihat pada rentang resolusi sempit antara 1024px dan 1027.5px, dan hanya ketika konsentrasi partikel mencapai ambang batas tertentu—yang kebetulan terjadi beberapa saat setelah pengharum ruangan disemprotkan.

Fail CSS itu tidak pernah berdebat dengannya. Ia tidak pasif-agresif. Ia hanyalah kode. Korban tak bersalah dari peramban berjiwa nusantara yang alergi terhadap pengharum ruangan murahan.

## Epilog: Kemenangan Absurd dan Proyek Berikutnya

"Sudah kubilang kan!" seru Gugun tiba-tiba, memecah keheningan. "Ini pasti masalah atmosfer koding! Aku bisa merasakannya dari kemarin!"

Bambang hanya bisa menatap ketiga mug abu-abunya yang kini sejajar sempurna. Ia tidak memenangkan argumen dengan CSS. Ia memenangkan pertempuran melawan absurditas teknologi dan birokrasi, dengan petunjuk yang datang dari obsesinya sendiri terhadap keteraturan dan kepekaannya terhadap bau tak sedap.

Pak Dibyo, setelah pulih dari kebingungannya, menepuk pundak Bambang. "Luar biasa, Purnomo! Analisis yang mendalam! Tombol ini sekarang resmi menjadi Tombol Strategis Utama!" Ia tersenyum lebar. "Saya punya proyek baru untuk Anda dan Darmawan. Sangat penting. Kita perlu membuat warna latar belakang portal ini berubah secara dinamis, mengikuti suasana hati Menteri Keuangan hari itu. Gugun, Anda bagian interpretasi suasana hati. Bambang, Anda bagian implementasi teknisnya."

Bambang tidak mengatakan apa-apa. Ia hanya terus menatap mug-mugnya, bertanya-tanya apakah warna abu-abu mereka menyimpan rahasia algoritma suasana hati menteri, atau apakah ia hanya butuh kopi lagi. Mungkin secangkir teh. Tanpa aroma birokrasi.

---

**Illustration:** "An extremely stressed Indonesian office worker named Bambang, wearing glasses, staring intensely at a computer screen displaying a single stubbornly off-center button labelled 'OKE FIX DEAL WARNA INI!'. Around him, the office cubicle is filled with absurd details: three perfectly aligned grey mugs on his desk, a cuckoo clock app visible on his phone screen, nonsensical CSS code snippets floating in the air like ghosts (/* Warisan Leluhur Digital */, !important!important!important), a can of air freshener labelled 'Aroma Birokrasi Segar' spraying nearby, and his colleague Gugun peeking over the partition with a mischievous grin. The overall style is humorous, slightly surreal, and captures the feeling of technological frustration mixed with bureaucratic absurdity."
