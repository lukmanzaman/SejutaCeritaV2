# Perang Properti di Griya Koding

## Prologue yang Tidak Terlalu Penting, Mungkin

Di jantung ibu kota, berdiri megah sebuah bangunan yang, tergantung siapa Anda bertanya, merupakan simbol demokrasi, monumen arsitektur yang membingungkan, atau sumber migrain kronis bagi departemen IT-nya. Namanya Griya Koding Perwakilan Rakyat (GKPR), sebuah nama yang dipilih oleh komite yang tampaknya lebih tertarik pada aliterasi daripada akurasi deskriptif. Secara teknis, memang ada perwakilan rakyat di dalamnya, dan secara *sangat* teknis, ada elemen koding yang terlibat, meskipun bukan dalam cara yang dibayangkan oleh para pendiri bangsa, atau bahkan oleh para *web developer* yang waras.

Bangunan itu sendiri adalah sebuah keajaiban—atau bencana—desain responsif yang tak disengaja. Koridor-koridornya dikenal suka melebarkan atau menyempitkan diri tanpa pemberitahuan, sebuah fenomena yang oleh Mas Brackets Kusuma, Kepala Divisi Pemeliharaan Kode Struktural Gedung (jabatan yang terdengar jauh lebih keren daripada kenyataannya, yang sebagian besar melibatkan memukul-mukul server dengan sepatu), disebut sebagai "efek *margin: auto* yang terlalu antusias". Pintu-pintu kadang memutuskan untuk menjadi *inline-block* di tengah lorong, dan lift sering mengalami *transition-delay* yang membuat orang bertanya-tanya apakah mereka sedang menunggu transportasi vertikal atau pencerahan spiritual.

Semua ini, menurut legenda urban departemen IT (dan beberapa memo internal yang bocor dan segera diklasifikasikan sebagai HOAX oleh bagian humas), disebabkan oleh fakta bahwa cetak biru asli bangunan secara tidak sengaja ter-*commit* ke dalam *repository* yang sama dengan *stylesheet* utama situs web GKPR versi 0.1 beta. Hasilnya adalah sebuah bangunan yang perilakunya diatur oleh campuran aneh antara hukum fisika dan aturan CSS yang ditulis dengan buruk. Narator cerita ini, yang mengaku hadir saat kejadian meskipun kredibilitasnya sering dipertanyakan (terutama setelah insiden spageti terbang di kantin), bersikeras bahwa ini benar adanya. Atau mungkin juga tidak. Sulit untuk memastikan detail kecil ketika langit-langit lobi tiba-tiba memutuskan untuk menerapkan properti `background-image: url('kucing_lucu.gif');`.

## Urgensi Tata Letak Alat Makan

Suatu Selasa pagi yang cerah dan penuh potensi *bug* visual, suasana di GKPR lebih tegang dari biasanya. Bukan karena perdebatan sengit tentang anggaran negara atau kebijakan luar negeri, tetapi karena pemungutan suara yang akan datang untuk Rancangan Undang-Undang Tata Letak Alat Makan Presisi Tinggi (RUU TAMPPT). RUU ini, buah pemikiran Tuan Heksa Desimal—seorang anggota dewan senior yang keyakinannya pada kekuatan feng shui alat makan hanya bisa disaingi oleh ketidakpahamannya tentang teknologi—bertujuan untuk menstandarisasi posisi sendok, garpu, dan pisau di setiap meja makan di seluruh negeri, dengan toleransi kesalahan nol koma nol nol satu milimeter.

"Ini bukan sekadar soal estetika, Saudara-saudara!" gemuruh Tuan Heksa dari podium (yang hari itu untungnya memiliki `z-index` yang benar sehingga tidak tenggelam ke lantai). "Ini soal harmoni nasional! Bayangkan kekacauan jika garpu diletakkan terlalu dekat dengan sendok sup! Anarki!"

Masalahnya, pemungutan suara akan dilakukan secara elektronik melalui tombol-tombol canggih di meja setiap anggota. Namun, pagi itu, tombol-tombol tersebut—khususnya tombol 'Setuju' dan 'Tidak Setuju'—menghilang. Secara harfiah. Lenyap dari pandangan.

"Ini sabotase!" teriak Tuan Heksa, matanya melotot. "Pasti ulah elemen-elemen tak bertanggung jawab yang ingin mengacaukan tatanan sendok garpu kita! Mungkin... mungkin ini konspirasi *selector* universal!"

Ibu Elara Selector, anggota dewan yang lebih muda, lebih paham teknologi, dan diam-diam menganggap RUU TAMPPT sebagai pemborosan waktu legislatif terbesar sejak Undang-Undang Warna Resmi Kaus Kaki Nasional, menghela napas. "Tuan Heksa, saya rasa ini lebih masalah teknis. Mungkin ada konflik CSS di sistem antarmuka meja kita."

"CSS?" Tuan Heksa mengernyit. "Maksud Anda Catatan Sidang Sempurna? Apa hubungannya catatan sidang dengan tombol hilang?"

"Bukan, Pak. *Cascading Style Sheets*," gumam Ibu Elara, menyadari percuma menjelaskan lebih lanjut. Ia mengeluarkan tabletnya, mencoba mengakses *developer tools* internal GKPR, hanya untuk disambut pesan error: `Error 404: Logic Not Found`.

## Investigasi Kusut Mas Brackets

Mas Brackets Kusuma dipanggil ke ruang sidang paripurna dengan tingkat urgensi yang biasanya hanya diperuntukkan bagi insiden tumpahan kopi di atas *server* utama atau serangan *hacker* yang meminta tebusan berupa pasokan keripik kentang seumur hidup. Wajahnya sudah menunjukkan ekspresi lelah duniawi yang khas dimiliki oleh orang yang pernah mencoba menjelaskan konsep *specificity* CSS kepada komite anggaran.

"Tombolnya hilang, Mas Brackets," kata Ibu Elara, menunjuk ke meja kosong di depannya.

Mas Brackets mendekat, mengamati meja dengan kacamata tebalnya. Ia bergumam pelan, "Mari kita lihat... *inspect element*..." Ia mengeluarkan perangkat diagnostik portabelnya—sebuah Raspberry Pi yang dimodifikasi dengan antena darurat dari gantungan baju dan perangkat lunak yang ia tulis sendiri dalam semalam suntuk sambil menenggak kopi basi.

Setelah beberapa menit mengetik dengan kecepatan panik dan sesekali mengumpat pada properti `!important` yang tampaknya tersebar di mana-mana seperti ranjau darat digital, Mas Brackets menemukan biang keladinya. "Aha! Ini dia! Ada aturan CSS global yang menimpa tampilan tombol: `#tombol-voting button { position: absolute; left: -9999px; visibility: hidden; /* Disembunyikan sementara untuk pemeliharaan estetika - Admin Lama */ }`."

"Admin Lama?" tanya Ibu Elara. "Siapa itu?"

"Tidak ada yang tahu pasti," jawab Mas Brackets muram. "Dia menghilang beberapa tahun lalu setelah insiden di mana semua gambar profil anggota dewan terganti dengan foto capybara. Tapi kodenya... kodenya masih menghantui sistem ini." Ia menunjuk ke sebuah komentar lain: `/* TODO: Perbaiki logika display ini sebelum RUU Sendok Garpu dibahas. Kalau lupa, salahkan gargoyle di atap. Dia tahu sesuatu. */`

"Gargoyle?" Tuan Heksa, yang sedari tadi menyimak dengan bingung, tiba-tiba bersemangat. "Maksudmu Patung Penjaga Kebijaksanaan di atap itu? Yang matanya bisa menyala merah kalau ada rapat sampai larut malam?"

Mas Brackets dan Ibu Elara saling pandang. Patung gargoyle itu memang ada, sebuah ornamen arsitektur aneh yang ditambahkan pada renovasi terakhir atas usul Tuan Heksa sendiri (yang mengklaim gargoyle itu membawa 'energi legislatif positif'). Kebanyakan orang menganggapnya sekadar dekorasi eksentrik. Tapi komentar kode itu... terasa aneh. Narator cerita ini, yang kebetulan sedang membersihkan jendela di dekat situ (pekerjaan sampingan yang meragukan), bersumpah melihat Mas Brackets bergumam tentang kemungkinan gargoyle itu punya alamat IP statis. Tapi siapa yang percaya narator yang bahkan tidak bisa membedakan `<div>` dari `<span>`?

## Kekacauan Semakin Meng-Cascade

Sementara Mas Brackets mencoba mencari cara untuk meng-*override* CSS sialan itu tanpa menyebabkan seluruh struktur digital (dan mungkin fisik) GKPR runtuh, kekacauan mulai menyebar. Di kantin, menu digital mulai menampilkan properti CSS alih-alih nama makanan. Seorang anggota dewan mengeluh karena pesanannya, `Nasi Goreng Spesial (color: #FF4500; padding: 15px; box-shadow: 3px 3px 5px #888888;)`, ternyata hanya semangkuk nasi putih hambar.

Notifikasi di ponsel para anggota dewan mulai muncul dengan `font-family: Comic Sans MS;` menyebabkan kepanikan massal dan rumor tentang peretasan oleh kelompok badut internasional. Sistem pengatur suhu ruangan terjebak dalam *infinite loop* antara `temperature: 16deg C;` dan `temperature: 30deg C;`, membuat ruangan sidang terasa seperti simulasi perubahan iklim ekstrem dalam skala mikro.

Tuan Heksa, semakin panik, mulai menyalahkan segala sesuatu mulai dari sinyal 5G hingga kurangnya apresiasi terhadap seni tata letak alat makan. "Ini pasti karena kita tidak menghormati posisi garpu salad!" serunya.

Ibu Elara, sementara itu, teringat sesuatu. "Mas Brackets, saya pernah melihat Admin Lama itu... dia sering terlihat di sekitar gargoyle di atap. Membawa semacam... kotak makan siang yang aneh?"

Mas Brackets berhenti mengetik. Matanya melebar di balik kacamata. "Kotak makan siang? Atau... *external hard drive* yang disamarkan?" Ia melihat kembali komentar kode tentang gargoyle itu. "Jangan-jangan..."

## Puncak di Atap Ber-Syntax Error

Berbekal *laptop*, kabel LAN sepanjang 50 meter, dan tekad putus asa, Mas Brackets dan Ibu Elara (yang bersikeras ikut karena merasa bertanggung jawab atas RUU aneh yang memicu krisis ini) menaiki tangga darurat menuju atap GKPR. Angin bertiup kencang, membawa aroma knalpot dan ambisi politik yang gagal.

Di sana, bertengger di sudut atap, duduklah Patung Penjaga Kebijaksanaan—gargoyle batu dengan ekspresi bosan yang permanen. Mas Brackets mendekat dengan hati-hati. Dan benar saja, tersembunyi di balik telinga kiri gargoyle yang penuh lumut, ada sebuah panel kecil. Di dalamnya: sebuah port USB yang tampak sangat tidak pada tempatnya di patung abad pertengahan imitasi.

"Luar biasa," bisik Mas Brackets. "Admin Lama benar-benar sinting. Dia menyambungkan *stylesheet* utama gedung ke... patung?"

Ia mencolokkan *laptop*-nya. Layar langsung menampilkan sebuah *interface* login sederhana dengan judul: `GargoyleStyle Master Control v0.9 (Beta - Jangan disentuh!)`. Di bawahnya, sebuah *prompt* kata sandi berkedip-kedip mengancam.

"Kata sandinya apa?" tanya Ibu Elara cemas. Waktu pemungutan suara tinggal beberapa menit lagi.

Mereka mencoba berbagai kombinasi: `admin123`, `password`, `GargoyleRocks`, `RUU_Sendok_Garpu_Itu_Bodoh` (ini ide Ibu Elara). Semua gagal.

Tiba-tiba, pintu atap terbuka. Tuan Heksa muncul, terengah-engah. "Liftnya... *transition-delay*-nya... lima menit! Saya harus naik tangga! Ada apa ini? Kenapa kalian bermain dengan patung kesayangan saya?"

Frustrasi dan kehabisan ide, Mas Brackets menatap Tuan Heksa. "Pak, Anda yang usul pasang patung ini. Anda tahu kata sandi atau semacamnya?"

Tuan Heksa tampak bingung. "Kata sandi? Tidak ada. Saya hanya memberinya mantra perlindungan setiap pagi." Ia mendekat ke *laptop*, menyipitkan mata ke layar login, lalu tanpa sadar mengetikkan mantranya: `SemuaAkanIndahPadaWaktunyaTapiLamaSekali`.

*Bip!* Akses Diberikan.

Layar menampilkan kode CSS utama gedung. Di baris paling atas, sebuah komentar baru berkedip: `Hehe. Kena kau. Salam dari Koki Syntax Error. Lain kali jangan pecat orang hanya karena menyajikan soto dengan garpu.`

"Koki Syntax Error?" seru Ibu Elara. "Maksudnya Pak Bejo, mantan kepala koki kantin yang dipecat Tuan Heksa karena insiden soto itu?"

Mas Brackets dengan cepat menemukan baris kode yang menyembunyikan tombol voting dan menghapusnya, lalu menekan Simpan tepat saat bel tanda akhir pemungutan suara berbunyi di bawah.

## Epilog yang Sedikit Mengambang

Tombol-tombol voting muncul kembali sepersekian detik sebelum batas waktu. Para anggota dewan, yang sudah pasrah, menekan tombol secara acak. Hasilnya? RUU TAMPPT ditolak dengan selisih satu suara. Suara penentu datang dari seorang anggota yang tertidur dan kepalanya tidak sengaja menekan tombol 'Tidak Setuju'.

Koki Syntax Error, alias Pak Bejo, ditemukan beberapa jam kemudian mencoba melarikan diri dari area GKPR menggunakan sepeda motor yang dimodifikasi dengan mesin *blender* industri, sambil meneriakkan slogan-slogan tentang kebebasan kuliner dan tirani tata letak.

Kehidupan di GKPR kembali ke tingkat absurditas normal. Koridor masih suka berubah ukuran, lift masih suka bermeditasi, dan Tuan Heksa mulai merancang RUU baru tentang Standarisasi Sudut Kemiringan Sandaran Kursi Kantor. Mas Brackets mendapat memo penghargaan resmi, meskipun *font*-nya di-*render* sebagai `Wingdings` karena *update* sistem terbaru. Ibu Elara mulai serius mempertimbangkan kursus *web development*.

Dan gargoyle di atap? Ia tetap di sana, menatap kota dengan ekspresi batunya yang abadi. Beberapa staf IT bersumpah kadang-kadang melihat cahaya merah redup berkedip dari matanya ketika ada *bug* CSS kritis di sistem. Narator cerita ini? Yah, saya mungkin sedikit melebih-lebihkan bagian tentang koki yang kabur naik motor blender. Mungkin dia hanya naik ojek biasa. Tapi cerita itu jadi kurang menarik, bukan? Yang pasti, logika di GKPR akan selalu menjadi properti CSS dengan nilai `display: none;`.

---
**Illustration:** "A frantic, nerdy IT guy (Mas Brackets) wearing thick glasses is plugging a laptop into a hidden USB port behind the ear of a grumpy-looking stone gargoyle statue perched on the roof of a large, official-looking building (GKPR). Beside him, a well-dressed politician woman (Ibu Elara) looks on anxiously. In the background, another older, confused politician (Tuan Heksa) is just arriving on the roof, out of breath. The scene has a chaotic, slightly surreal humor vibe, set against a city skyline at dusk. Style: Whimsical cartoon with detailed textures."