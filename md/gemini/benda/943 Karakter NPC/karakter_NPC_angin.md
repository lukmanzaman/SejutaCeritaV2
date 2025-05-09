# Ritme Tetap Pak Bejo

## Satu Siklus Sempurna

Pak Bejo adalah sebuah monumen ketepatan waktu yang dibalut seragam satpam berwarna biru agak pudar. Setiap pagi, tepat pukul 05:59:58 WIB (Waktu Indonesia Bejo), ia akan berdiri tegak di depan cermin kamar kosnya yang retak di sudut kanan bawah – retakan yang, menurut perhitungan presisinya, tidak mengganggu pantulan kancing ketiga dari atas pada seragamnya. Pukul 06:00:00, ia akan mengangguk sekali pada bayangannya, sebuah ritual yang menandai dimulainya ‘script’ hariannya.

Dunia, bagi Pak Bejo, adalah sebuah simulasi yang agak kurang dana. Ia bukan protagonis. Ia bahkan bukan karakter pendukung penting. Ia adalah NPC, *Non-Playable Character*, yang tugasnya adalah menjaga gerbang Perumahan Cemara Asri VII, membuka dan menutup palang portal dengan efisiensi robotik, dan mengucapkan salah satu dari tiga frasa standar kepada penghuni: "Selamat pagi/siang/malam," "Silakan, Bapak/Ibu," atau "Mohon tunggu sebentar." Variasi kalimat dianggap sebagai *bug* yang harus segera di-*patch* dengan kembali ke pengaturan awal.

Pos jaganya adalah kuil minimalis bagi rutinitas. Ada kursi plastik yang kakinya agak goyang (goyangan yang sudah ia kompensasi dengan kemiringan duduk 3.7 derajat ke kiri), sebuah termos berisi teh tawar hangat suam-suam kuku (suhu yang dijaga dengan akurasi termometer imajiner), dan sebuah buku tebal berisi daftar nomor telepon penting yang sampulnya sudah lebih banyak selotip daripada kertas aslinya. Di dinding tergantung kalender tahun lalu – bukan karena malas mengganti, tapi karena pergantian kalender belum masuk dalam jadwal *update* skripnya.

Pukul 07:00:00 hingga 17:00:00 adalah jam operasional standarnya. Mobil masuk, palang naik, frasa satu atau dua. Mobil keluar, palang naik, frasa satu atau dua. Sesekali, ada pejalan kaki. Untuk mereka, cukup anggukan kepala standar (kemiringan 15 derajat, durasi 0.8 detik). Interaksi lebih dari itu dianggap pemborosan *resource*. Ia tidak pernah bertanya kabar, tidak pernah mengomentari cuaca (cuaca adalah variabel latar belakang yang tidak relevan dengan fungsinya), dan tidak pernah, sekali pun, mengingat nama penghuni. Mereka adalah *asset* bergerak dengan properti `kendaraan_roda_empat` atau `pejalan_kaki`.

Hidupnya adalah sebuah *loop* yang nyaman. Tidak ada kejutan, tidak ada drama. Semua berjalan sesuai algoritma yang ia yakini telah ditulis oleh Pengembang Agung yang mungkin sedang sibuk mengurus *server* lain yang lebih penting.

## Interupsi Aerodinamis

Masalah dimulai pada suatu Selasa Kliwon yang cerah namun berangin. Angin ini bukan angin sepoi-sepoi basa-basi yang sekadar menggoyangkan daun atau menerbangkan debu. Ini adalah Angin. Dengan 'A' besar. Penduduk lokal yang lebih puitis (dan kurang kerjaan) mungkin akan memberinya nama dramatis seperti "Bayu Pembawa Pesan" atau semacamnya. Tapi bagi Pak Bejo, dalam sistem klasifikasinya yang kaku, angin ini adalah anomali, sebuah *event* tak terjadwal yang berpotensi merusak *runtime* skripnya. Ia menyebutnya, dalam hati tentu saja (karena NPC tidak seharusnya punya monolog internal yang kompleks), sebagai Gusti. Bukan Gusti dalam artian Ilahi, tapi lebih seperti… Gusti, tetangga sebelah yang suka iseng memindahkan pot bunga atau menyembunyikan sandal jepit.

Gusti si Angin mulai menunjukkan keisengannya sekitar pukul 09:15:03. Awalnya hanya gangguan minor: menerbangkan beberapa lembar formulir tamu yang belum sempat dijepit Pak Bejo (sebuah kelalaian mikrodetik yang akan ia sesali nanti malam saat melakukan *debugging* log harian). Kemudian, Gusti mulai meningkatkan level kejahilannya. Ia menggoyang-goyangkan palang portal otomatis seolah sedang bermain ayunan, membuat sensornya sedikit bingung dan mengeluarkan bunyi ‘bip-bip’ cemas.

Tepat pukul 09:30:00, mobil sedan metalik milik Bu Siska melaju mendekat. Bu Siska adalah *asset* bergerak tipe `kendaraan_roda_empat` dengan properti tambahan `sering_terburu-buru` dan `klakson_sensitif`. Pak Bejo, seperti biasa, bersiap menekan tombol pembuka palang.

"Selamat si..." Pak Bejo memulai frasa standarnya, tapi Gusti punya rencana lain. Sebuah hembusan kuat nan terarah meniup kertas-kertas dari meja Pak Bejo, salah satunya mendarat tepat di wajahnya, menutupi pandangannya sesaat.

*BIP! BIP! BEEEP!* Klakson Bu Siska meraung tidak sabar.

Pak Bejo, dengan gerakan mekanis, menyingkirkan kertas dari wajahnya dan menekan tombol. Palang portal terangkat dengan enggan, masih sedikit bergoyang akibat ulah Gusti.

"Bisa lebih cepat tidak, Pak?!" seru Bu Siska dari jendela mobil yang setengah terbuka. "Saya ini mau mengejar diskon panci di supermarket!"

Pak Bejo hanya mengangguk standar (15 derajat, 0.8 detik). Menjelaskan tentang intervensi aerodinamis tak terduga dari entitas angin bernama Gusti tidak ada dalam daftar dialognya. Bu Siska mendengus dan melajukan mobilnya, meninggalkan Pak Bejo untuk membereskan kertas-kertas yang kini tersebar seperti konfeti dalam perayaan yang tidak pernah ia setujui.

Gusti seolah tertawa – suara desau angin yang melewati celah pos jaga terdengar mencurigakan seperti cekikikan. Pak Bejo merasakan ada *error* kecil dalam sistemnya. Variabel ‘Angin’ ini mulai mengganggu stabilitas *loop*.

## Insiden Pelindung Kepala

Puncak gangguan Gusti terjadi sekitar pukul 11:00:00. Pak Bejo sedang berdiri di luar pos, mengamati seekor kucing oranye yang sedang mempertimbangkan apakah trotoar di seberang jalan cukup layak untuk dijelajahi. Ini adalah bagian dari *idle animation*-nya, momen ketika tidak ada *asset* bergerak yang perlu diproses. Ia berdiri tegak, pandangan lurus ke depan, tangan bersidekap di belakang punggung. Di kepalanya bertengger topi seragam biru tua, lambang otoritas mininya, bagian integral dari *character model*-nya.

Topi itu bukan sekadar topi. Bagi Pak Bejo, topi itu adalah penanda identitasnya sebagai NPC Penjaga Gerbang. Tanpa topi itu, ia merasa seperti… *file* yang korup. Ada semacam sirkuit logika internal di kepalanya yang menghubungkan keberadaan topi dengan kelancaran fungsi skripnya. Ini bukan logika biasa, tentu saja, tapi dalam dunia Pak Bejo, ini masuk akal sempurna.

Dan Gusti, tampaknya, mengetahui titik lemah ini.

Dengan sebuah hembusan yang licik dan terfokus, seperti sniper angin terlatih, Gusti menerbangkan topi itu dari kepala Pak Bejo. Topi itu melayang sejenak di udara, berputar-putar mengejek, sebelum akhirnya terbawa arus angin kencang, melesat tinggi melewati atap pos jaga, dan menghilang di balik deretan rumah mewah.

Pak Bejo membeku. *System error*. *Critical asset missing*.

Untuk pertama kalinya dalam catatan sejarah pengabdiannya, Pak Bejo menyimpang dari skrip. Ia tidak mengangguk, tidak mengucapkan frasa standar. Ia hanya berdiri mematung, tangannya meraba-raba kepalanya yang kini terasa gundul dan rentan. Matanya yang biasanya datar kini memancarkan sesuatu yang mendekati… kepanikan? Atau mungkin hanya *buffer overflow*.

Bu Siska, yang kebetulan baru kembali (rupanya diskon panci tidak semenarik yang dibayangkan atau stoknya habis), melihat kejadian itu. "Lho, Pak Bejo! Topinya terbang!" serunya dari dalam mobil.

Pak Bejo menoleh pelan, gerakannya kaku seperti robot kehabisan oli. Ia membuka mulut, tapi tidak ada suara keluar. Sistem dialognya tampaknya mengalami *crash*.

"Ya dikejar, Pak! Nanti hilang!" Bu Siska menambahkan, sedikit gemas.

Tapi Pak Bejo tidak bergerak. Mengejar topi tidak ada dalam daftar tugasnya. Fungsi utamanya adalah menjaga gerbang. Kehilangan topi adalah anomali level bencana yang tidak ada dalam protokol penanganannya. Ia hanya bisa berdiri di sana, merasakan *loop* hariannya pecah berkeping-keping. Angin Gusti berputar-putar di sekelilingnya, seolah puas dengan kekacauan yang ditimbulkannya.

## Detektif Kaus Kaki Bergaris

Kepanikan Pak Bejo (atau *system crash*, tergantung sudut pandang) rupanya cukup signifikan untuk memicu respons dari manajemen perumahan. Bukan respons yang efisien seperti mengirim satpam pengganti atau sekadar membelikan topi baru. Tidak. Mereka melakukan apa yang biasa dilakukan oleh entitas birokrasi yang sedikit kelebihan dana dan imajinasi: mereka menyewa seorang detektif swasta.

Masuklah Detektif Pargono. Pria ini adalah antitesis dari Pak Bejo. Jika Pak Bejo adalah perwujudan keteraturan kaku, Pargono adalah definisi berjalan dari kekacauan berpakaian rapi (meskipun kerapiannya agak dipertanyakan). Ia mengenakan setelan jas yang sedikit kusut, dasi kupu-kupu miring, dan yang paling mencolok, sepasang kaus kaki bergaris warna-warni yang menyembul dari balik sepatu pantofelnya yang terlalu mengkilap.

"Pargono," ia memperkenalkan diri dengan jabat tangan yang terlalu erat, matanya memindai Pak Bejo dari atas ke bawah. "Saya di sini untuk menyelidiki… insiden anomali properti terbang."

Pak Bejo hanya menatap kosong. Sistemnya masih dalam mode *recovery*.

"Jadi," Pargono memulai, mengeluarkan buku catatan kecil dan pensil yang ujungnya dikunyah. "Menurut laporan awal, sebuah pelindung kepala milik Anda, teridentifikasi sebagai 'topi satpam standar, warna biru tua', telah secara misterius menghilang akibat intervensi gaya aerodinamis tak terduga. Betul?"

Pak Bejo mengangguk pelan. Satu anggukan.

Pargono manggut-manggut serius. "Menarik. Sangat menarik." Ia berjalan mengitari Pak Bejo, matanya tidak tertuju pada arah topi itu terbang, tapi justru ke bawah, ke arah kaki Pak Bejo. "Kaus kaki Anda… hitam polos. Klasik. Tapi kurang berani."

Pak Bejo mengerjap. Ini jelas tidak ada dalam skrip interogasi standar.

"Saya sendiri lebih suka pola," Pargono melanjutkan, menunjuk ke arah kaus kakinya sendiri yang berwarna kuning, hijau, dan ungu. "Garis-garis ini, contohnya. Memberikan ilusi pergerakan bahkan saat diam. Sebuah pernyataan filosofis, jika Anda mau."

Bu Siska, yang masih terjebak di gerbang karena palangnya entah kenapa macet lagi, membunyikan klakson. *BEEP!*

Pargono mengabaikannya. "Korban, eh, maksud saya, Pak Bejo. Apakah Anda melihat sesuatu yang mencurigakan sebelum topi Anda… melakukan manuver elevasi tak terencana?"

Pak Bejo berpikir keras, mencoba mengakses *log file*-nya. "Angin," gumamnya pelan, satu kata yang berhasil lolos dari sistem dialognya yang masih terguncang.

"Angin!" Pargono mencatat dengan antusias. "Elemen klasik! Pelaku tak terlihat! Tapi… apakah angin ini memiliki motif? Apakah ia menyimpan dendam pada topi biru tua secara spesifik? Atau apakah ini bagian dari konspirasi yang lebih besar melibatkan produsen kaus kaki hitam polos?" Ia menatap Pak Bejo dengan tajam, seolah jawaban atas misteri alam semesta tersembunyi di balik kesederhanaan alas kaki sang satpam.

Fokus penyelidikan jelas telah dialihkan. Topi yang hilang menjadi subplot minor dalam drama absurd tentang preferensi kaus kaki sang detektif. Gusti si Angin, sang pelaku utama, mungkin sedang tertawa terbahak-bahak di suatu tempat di atas sana, tak tersentuh oleh logika Pargono yang berkelok-kelok.

## Artefak di Atas Antena

Penyelidikan Detektif Pargono berlangsung selama hampir satu jam, lebih banyak diisi dengan monolognya tentang sejarah pola kaus kaki dan teori konspirasi tentang industri tekstil daripada pencarian topi yang sebenarnya. Pak Bejo tetap dalam mode semi-pasif, menjawab pertanyaan Pargono tentang kaus kakinya dengan satu atau dua patah kata, sementara Bu Siska di mobilnya mulai terlihat mempertimbangkan untuk menabrak palang portal saja.

Tiba-tiba, seorang anak kecil bersepeda melintas sambil menunjuk ke atas. "Om Satpam! Topinya di sana!"

Semua mata (kecuali mungkin mata Pargono yang masih terpaku pada kaus kaki Pak Bejo) mendongak. Tersangkut dengan elegan namun agak konyol di ujung antena televisi tertinggi di salah satu rumah paling megah di kompleks itu, adalah topi biru tua milik Pak Bejo. Ia bertengger di sana seperti mahkota absurd di atas kerajaan suburban.

"Ah-ha!" seru Pargono, akhirnya mengalihkan perhatiannya. "Bukti! Lokasi ditemukan! Jelas ini pekerjaan sindikat pencuri topi profesional yang menggunakan angin sebagai kamuflase! Mereka pasti mengincar teknologi rahasia yang tersembunyi di dalamnya!"

Pak Bejo hanya menatap topi itu. Tidak ada teknologi rahasia. Itu hanya topi. Tapi topi *nya*.

Mengambil topi dari antena setinggi itu terbukti lebih rumit dari yang dibayangkan. Melibatkan tangga yang reyot, instruksi Pargono yang membingungkan ("Gunakan prinsip Archimedes terbalik!"), dan campur tangan Pak RT yang kebetulan lewat dan punya galah bambu panjang. Akhirnya, setelah beberapa manuver akrobatik yang hampir berakhir bencana, topi itu berhasil diselamatkan. Sedikit penyok, tapi utuh.

Pargono memeriksa topi itu dengan kaca pembesar. "Tidak ada chip mikro. Tidak ada kompartemen rahasia. Hmm… mungkin motifnya murni estetika? Atau… jangan-jangan ini hanya pengalihan? Pelaku sebenarnya mengincar… pola kaus kaki Anda!" Ia kembali menatap kaki Pak Bejo.

## Kembali ke Skrip Semula?

Dengan topi kembali terpasang dengan aman (meskipun sedikit miring karena penyok) di kepalanya, sesuatu tampak kembali normal dalam sistem Pak Bejo. Ia berdiri lebih tegak. Matanya kembali datar. Ia berjalan ke pos jaga, menekan tombol yang benar, dan palang portal akhirnya terbuka lancar untuk Bu Siska yang sudah hampir menyerah pada nasib dan diskon panci.

"Selamat siang," kata Pak Bejo, frasa standar nomor dua, tanpa cela.

Bu Siska hanya bisa menggelengkan kepala dan melaju pergi, mungkin menuju toko peralatan rumah tangga lain atau langsung ke terapis.

Detektif Pargono merapikan dasi kupu-kupunya. "Kasus ditutup! Kesimpulan sementara: angin adalah kaki tangan, motif utama masih berkisar pada supremasi pola kaus kaki. Akan saya laporkan temuan ini." Ia menjabat tangan Pak Bejo lagi (kali ini tidak terlalu erat) dan pergi, meninggalkan jejak kebingungan dan aroma samar konspirasi tekstil.

Pak Bejo kembali ke *loop*-nya. Mobil masuk, palang naik, frasa satu atau dua. Mobil keluar, palang naik, frasa satu atau dua. Angin Gusti sudah mereda, kini hanya hembusan lembut yang seolah meminta maaf (atau mungkin hanya bosan).

Namun, sesuatu terasa sedikit berbeda. Ketika ia melakukan anggukan standar kepada pejalan kaki berikutnya, kemiringannya terasa 15.1 derajat, dan durasinya 0.85 detik. Sebuah penyimpangan mikro. Mungkin *glitch* sisa dari *system crash* tadi. Atau mungkin… sebuah *update* kecil dalam skripnya? Pak Bejo tidak yakin, dan ia tidak punya waktu untuk memikirkannya. Skrip harus berjalan. Ritme harus dijaga. Meskipun kini, ada kesadaran samar bahwa kadang-kadang, bahkan NPC paling kaku pun bisa sedikit terpengaruh oleh hembusan angin iseng dan detektif yang terobsesi kaus kaki. Dunia simulasinya mungkin tidak sekaku yang ia kira. Atau mungkin Pengembang Agung hanya sedang bereksperimen dengan *random event generator* yang baru. Siapa tahu? Yang penting, topi itu kembali. Dan ritme, meski sedikit goyah, terus berlanjut.

---
**Illustration:** "A bewildered-looking security guard, Pak Bejo, stands rigidly beside his guard post. His uniform hat is comically perched atop a tall TV antenna on a nearby luxurious house roof. A strong gust of wind, depicted as swirling transparent lines with mischievous intent (subtly named 'Gusti' on a piece of flying paper), whips around him. An eccentric detective, Pargono, wearing a crooked bowtie and colorful striped socks peeking from shiny shoes, ignores the hat situation and instead intensely examines Pak Bejo's plain black socks with a magnifying glass. A frustrated woman, Bu Siska, is stuck in her car behind the malfunctioning boom barrier, honking impatiently. The scene is absurd, slightly chaotic, under a bright but windy sky. Style: Whimsical, slightly cartoonish realism."