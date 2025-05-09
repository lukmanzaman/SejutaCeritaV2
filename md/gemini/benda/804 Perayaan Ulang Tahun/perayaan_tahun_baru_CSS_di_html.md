# Resolusi Layar Pecah di Pesta Akhir Tahun

## Prolog: Spesifikasi Mimpi Buruk

Pak Purnomo menatap lembaran spesifikasi di tangannya dengan ekspresi wajah yang biasanya hanya terlihat pada orang yang baru saja diberitahu bahwa kucing kesayangannya tidak hanya bisa bicara, tetapi juga baru saja menerbitkan memoar laris tentang kebobrokan moral pemiliknya. Lembaran itu, dicetak di atas kertas paling tipis yang bisa dibayangkan—seolah-olah takut menambah beban berat pada konsep yang sudah rapuh di dalamnya—berjudul bombastis: "Panduan Implementasi Dekorasi Dinamis Berbasis Aturan Gaya (DDBAG) untuk Perayaan Malam Tahun Baru KodeKita Solusindo".

"Aturan Gaya?" gumam Pak Purnomo pada pot kaktus di mejanya, satu-satunya makhluk hidup (atau setidaknya, semi-hidup) yang tampaknya bersimpati dengan penderitaannya. "Sejak kapan mendekorasi pesta butuh 'aturan gaya'? Biasanya saya hanya perlu aturan sederhana: balon jangan sampai menutupi pintu darurat, dan jangan letakkan mangkuk sambal kacang di sebelah sound system."

Pak Purnomo adalah seorang veteran di dunia penyelenggaraan acara. Ia telah melewati era dekorasi kertas krep, era balon helium berbentuk aneh, bahkan era singkat dan membingungkan dari 'fontana cokelat interaktif'. Tapi ini? Ini adalah wilayah baru yang asing dan, terus terang, sedikit lembap. Kliennya kali ini, KodeKita Solusindo, sebuah startup teknologi yang namanya terdengar seperti hasil dari generator nama acak yang sedang demam, bersikeras bahwa pesta tahun baru mereka harus mencerminkan "etos inovasi disruptif dan paradigma digital" perusahaan. Yang, dalam bahasa manusia normal, berarti mereka ingin mendekorasi Aula Serbaguna "Harmoni Digital" menggunakan sesuatu yang mirip dengan bahasa pemrograman untuk website.

"Mereka bilang ini akan... 'scalable' dan 'responsive'," lanjut Pak Purnomo, kali ini pada sebuah stapler yang tampak tidak peduli. "Saya tidak tahu apa artinya itu dalam konteks taplak meja, tapi kedengarannya seperti sesuatu yang akan membuat prasmanan bisa diakses dari ponsel. Yang mana... mengerikan."

Orang yang ditugaskan untuk "mengimplementasikan DDBAG" ini adalah seorang pemuda bernama Baskoro. Baskoro adalah definisi berjalan dari stereotip programmer: kacamata tebal, kaus dengan referensi obskur yang hanya lucu bagi tiga orang lain di planet ini, dan kemampuan sosial yang membuat batu nisan terlihat seperti pembawa acara talk show. Pertemuan pertama mereka adalah bencana kecil yang melibatkan tumpahnya kopi ke keyboard Baskoro dan penjelasan lima belas menit tentang perbedaan antara `null` dan `undefined` yang Pak Purnomo coba serap sambil diam-diam menghitung jumlah ubin di langit-langit.

"Jadi, Pak Baskoro," kata Pak Purnomo dalam pertemuan itu, mencoba terdengar kompeten, "Bagaimana kita memastikan warna balonnya cocok dengan... uh... `<body>`?"

Baskoro menatapnya dari balik kacamata, seolah Pak Purnomo baru saja bertanya apakah mungkin mengkompilasi roti panggang. "Pak Purnomo, ini bukan tentang warna balon fisik. Sistem DDBAG ini mengontrol *properti visual* ruangan secara real-time. Kita mendefinisikan *selector* untuk elemen ruangan—dinding, lantai, pilar, bahkan mungkin... Anda tahu... zona udara tertentu—dan kemudian menerapkan *aturan gaya* pada selector tersebut."

"Zona udara?" Pak Purnomo merasakan kepalanya mulai berdenyut.

"Secara teoritis," kata Baskoro, matanya berbinar sejenak sebelum kembali ke ekspresi datarnya yang biasa. "Tapi untuk sekarang, kita fokus pada elemen dasar. Dinding, pencahayaan, mungkin posisi beberapa objek dekoratif non-statis." Ia menyerahkan sebuah remote control aneh pada Pak Purnomo. Benda itu lebih mirip perangkat dari film fiksi ilmiah anggaran rendah daripada pengontrol pesta. Penuh tombol-tombol kecil berlabel aneh (`Toggle Gravity Flux?`, `Apply Beige Filter`, `Debug Atmosphere`) dan satu tombol ungu besar di tengah dengan simbol yang tampak seperti persilangan antara pretzel dan diagram sirkuit. "Ini *override* manual darurat. Jangan disentuh kecuali benar-benar kiamat kecil terjadi. Terutama tombol ungu. Manualnya... sedang dalam proses penerjemahan dari bahasa Klingon teknis."

Pak Purnomo memutar-mutar remote itu. Rasanya licin dan tidak ergonomis. "Jadi, jika saya ingin taplak meja berwarna biru laut?"

"Anda tidak *ingin* taplak meja berwarna biru laut, Pak," Baskoro mengoreksi. "Anda *mendefinisikan* bahwa elemen dengan *class* `.tablecloth-main` memiliki properti `background-color: #0077cc;`. Atau mungkin `navy`, jika Anda merasa kurang spesifik hari ini."

Pak Purnomo menghela napas panjang. "Baiklah. Selama tidak ada yang perlu di-*compile* sebelum tamu datang."

Baskoro hanya memberinya tatapan kosong yang bisa berarti apa saja, dari "Tentu saja tidak" hingga "Seluruh eksistensi Anda adalah bug yang belum terlaporkan."

Maka, dimulailah persiapan paling membingungkan dalam karir Pak Purnomo. Alih-alih memilih pita dan bunga, ia menghabiskan sore harinya berdebat dengan Baskoro tentang apakah `padding` pada area prasmanan harus `10px` atau `1.5em`, dan apakah efek `box-shadow` pada pilar utama "terlalu Web 2.0". Baskoro, di sudutnya, mengetik dengan kecepatan panik, sesekali bergumam tentang "konflik specificity" dan "z-index war". Di layar laptopnya terlihat baris-baris kode yang tampak seperti mantra kuno:

```css
#aula-utama .dinding-barat {
  background-image: linear-gradient(to right, papayawhip, mistyrose);
  transition: background-image 0.5s ease-in-out;
}

.tamu-vip:hover {
  transform: scale(1.02); /* Sedikit penghargaan */
  box-shadow: 0 0 15px gold;
}

/* TODO: Investigasi kenapa meja.prasmanan kadang bergetar saat properti 'border-radius' diubah */
/* JANGAN SENTUH BLOK DI BAWAH INI - BERHUBUNGAN DENGAN GRAVITASI LOKAL? - AdminLama */
.zona-gravitasi-alternatif {
  /* display: none; -- Komentari untuk debugging darurat? */
  /* float: query-local-antigrav(); */
}
```

Pak Purnomo melihat komentar `AdminLama` itu. "Siapa AdminLama?" tanyanya.

"Tidak tahu," jawab Baskoro tanpa mengalihkan pandangan dari layar. "Mungkin pengembang sebelumnya. Kodenya penuh dengan komentar aneh seperti itu. Saya mencoba mengabaikannya."

"Berhubungan dengan gravitasi lokal?" Pak Purnomo merasa mual. "Baskoro, ini pesta tahun baru, bukan eksperimen fisika partikel!"

"Anggap saja itu dokumentasi yang buruk," kata Baskoro menenangkan, meskipun suaranya tidak terlalu meyakinkan. "Fokus pada warna lampu sorot. Apakah Anda lebih suka `lightcoral` atau `salmon`?"

Pak Purnomo hanya bisa memijat pelipisnya dan menyimpan remote ungu aneh itu di saku jasnya, berharap tidak akan pernah perlu menggunakannya. Ia punya firasat buruk bahwa malam tahun baru kali ini akan lebih 'disruptif' daripada yang diinginkan siapa pun.

## Malam Penyesuaian Properti

Malam pergantian tahun tiba lebih cepat dari yang diharapkan Pak Purnomo, mungkin karena waktu itu sendiri tunduk pada beberapa properti `transition-duration` yang aneh dalam sistem DDBAG. Aula Serbaguna "Harmoni Digital" mulai terisi tamu-tamu dari KodeKita Solusindo – campuran antara programmer yang tampak tidak nyaman berada di luar habitat alami mereka (yaitu, di depan layar), beberapa staf marketing yang terlalu antusias, dan Bu Laksmi, CEO KodeKita, yang berkeliling dengan senyum lebar, menjelaskan kepada siapa saja yang mau (atau tidak mau) mendengar tentang "sinergi antara estetika algoritmik dan perayaan komunal".

Dari sudut pandang Pak Purnomo, yang berdiri di dekat pintu masuk dengan keringat dingin mulai membasahi kerahnya, kekacauan dimulai secara halus. Pertama, taplak meja di salah satu meja bundar tiba-tiba tampak... mengembang. Bukan mengembang seperti balon, tapi lebih seperti diberi `padding: 50px !important;` secara tiba-tiba. Piring-piring kecil berisi canapé terdorong ke tepi, beberapa bahkan jatuh dengan bunyi *plop* yang menyedihkan ke karpet.

"Baskoro!" bisik Pak Purnomo ke walkie-talkie yang terhubung langsung ke 'pusat komando' Baskoro di sudut ruangan (yang pada dasarnya adalah meja lipat dengan laptop dan tumpukan kaleng minuman energi).

"Ya, Pak?" suara Baskoro terdengar tegang. "Ada *runtime error* kecil dengan *selector* `.tablecloth-round`. Sedang saya perbaiki. Coba `Ctrl+Shift+R` pada mejanya?"

"Ini meja, Baskoro, bukan browser!" desis Pak Purnomo. "Orang-orang mulai menatap!"

Sebelum Baskoro bisa menjawab, masalah kedua muncul. Lampu gantung utama, yang seharusnya memancarkan cahaya keemasan hangat (`#FFD700`, sesuai spesifikasi), mulai berkedip-kedip antara warna tersebut dan warna hijau limau yang memuakkan (`#32CD32`). Beberapa tamu mendongak, tampak bingung.

"Itu... uh... fitur," kata Bu Laksmi dengan cepat kepada seorang tamu yang bertanya. "Sinkronisasi warna dinamis dengan... sentimen pasar kripto global. Sangat canggih." Tamu itu tampak tidak yakin tapi terlalu sopan untuk membantah.

Pak Purnomo merasa ingin mencabut kabel utama gedung, tapi ia tahu itu mungkin hanya akan memicu *fallback style* yang lebih buruk. Ia menghampiri Baskoro. "Apa yang terjadi sekarang?"

"Saya tidak tahu!" kata Baskoro, jarinya menari panik di atas keyboard. "Log-nya penuh dengan *warnings* aneh. `Unexpected token '}' in reality.css: line 404`. `Property 'flotasi-personal' is not a valid CSS property, did you mean 'float'?`. Ini tidak masuk akal!"

## Sudut Pandang: Korban Float dan Z-Index

Sementara Pak Purnomo dan Baskoro berjuang melawan kode yang tampaknya memiliki kehendak sendiri, para tamu mulai mengalami anomali mereka sendiri. Wawan, seorang *junior developer* yang baru tiga bulan bekerja di KodeKita, sedang bersandar santai di salah satu pilar marmer imitasi sambil mencoba mengobrol dengan Rini dari departemen HR.

"Jadi, resolusi tahun baru saya adalah..." Wawan memulai, tapi kalimatnya terputus saat ia merasakan sensasi aneh. Rasanya seperti lantai di bawah kakinya menjadi sedikit... sugestif. Ia melirik ke bawah. Kakinya masih menyentuh karpet, tapi ia merasa ringan, seolah-olah baru saja minum terlalu banyak soda atau secara tidak sengaja mengaktifkan cheat mode di kehidupan nyata.

"Resolusi Anda apa?" tanya Rini, tidak menyadari perubahan halus pada Wawan.

"Uh... saya... agak..." Wawan mencoba melangkah maju, tapi bukannya bergerak maju, ia malah melayang perlahan ke kiri, sejajar dengan lantai, seperti elemen `<div>` yang diberi properti `float: left;` tanpa ada `clear: both;` setelahnya. "Saya rasa resolusi saya adalah... belajar mengendalikan... ini?"

Rini menatapnya dengan mulut ternganga saat Wawan melayang melewati sekelompok tamu lain, wajahnya campuran antara panik dan kebingungan total. "Wawan? Kamu baik-baik saja? Kamu terlihat... mengambang?"

"Saya rasa begitu!" seru Wawan dari jarak lima meter, kini perlahan naik sedikit lebih tinggi. "Mungkin ada hubungannya dengan pilar itu! Jangan bersandar di sana!"

Di sisi lain ruangan, Rini sendiri mulai merasa aneh. Orang-orang sepertinya tidak memperhatikannya. Saat ia mencoba mengambil minuman dari pelayan, tangan pelayan itu melewatinya seolah ia tidak ada di sana. Ia melambai pada seorang kolega, tapi kolega itu hanya menatap lurus melewatinya. Rasanya seperti `z-index`-nya tiba-tiba diatur menjadi `-1`, membuatnya terender di belakang elemen-elemen lain di ruangan.

"Permisi?" katanya, suaranya terdengar samar. Ia melihat bayangannya di jendela kaca besar. Ia masih di sana, tapi tampak agak transparan, seperti lapisan hantu di atas pemandangan malam kota. "Apakah ada yang bisa melihat saya?"

Seorang tamu berjalan menembusnya tanpa menyadarinya, membuat Rini menggigil meskipun suhu ruangan normal. "Oke," gumam Rini pada dirinya sendiri. "Mungkin resolusi tahun baru saya adalah menjadi lebih... terlihat?"

## Debugging Dunia Nyata dan Eskalasi Absurditas

Kekacauan meningkat secara eksponensial. Pak Purnomo berlari kesana kemari seperti wasit dalam pertandingan tenis yang pemainnya menggunakan granat alih-alih bola. Ia mencoba menenangkan tamu yang kursinya tiba-tiba memutuskan untuk menerapkan `margin-left: 200%;`, mendorong mereka ke tengah lantai dansa. Ia mencoba menjelaskan kepada band (yang untungnya masih menggunakan sistem analog kuno) mengapa panggung mereka sekarang memiliki properti `border: 5px dotted hotpink;`.

"Baskoro, lakukan sesuatu!" teriak Pak Purnomo ke walkie-talkie, menghindari seorang tamu paruh baya yang tampaknya terjebak dalam *animation loop* `transform: rotate(360deg);` setelah terlalu dekat dengan sound system.

"Saya mencoba!" balas Baskoro, suaranya terdengar putus asa. "Tapi setiap kali saya memperbaiki satu bug, tiga bug baru muncul! Sepertinya ada *cascade* yang tidak terkendali! Atau mungkin... mungkin komentar AdminLama itu benar?"

"Gravitasi lokal?!" Pak Purnomo bergidik. "Jangan bicara omong kosong! Ini pasti ulah pesaing! Atau hacker! Periksa firewall!"

"Firewall-nya baik-baik saja! Ini lebih dalam dari itu! Ini seperti... inti dari rendering realitas itu sendiri yang bermasalah!"

Bu Laksmi, entah bagaimana masih mempertahankan senyum optimisnya (meskipun sedikit kaku sekarang), mencoba melakukan *damage control*. "Semua ini bagian dari pengalaman!" serunya kepada kerumunan yang semakin panik. "Ini adalah demonstrasi live dari ketidakpastian kuantum yang diterapkan pada desain interior! Sangat Web 3.0!"

"Saya tidak peduli ini Web berapa!" teriak seorang pria yang kepalanya sekarang terjebak di dalam `<div>` virtual transparan dengan `overflow: hidden;`. "Keluarkan saya dari sini!"

Baskoro mencoba menerapkan perbaikan cepat. Untuk Wawan yang melayang, ia mencoba menambahkan aturan global: `* { clear: both !important; }`. Hasilnya, Wawan jatuh mendadak dari ketinggian dua meter, untungnya mendarat di atas tumpukan besar *beanbag* yang entah bagaimana muncul di sana (mungkin hasil dari *selector* `.emergency-landing-zone { display: block; }` yang terpicu?). Untuk Rini yang tak terlihat, Baskoro mencoba `body * { z-index: 9999; }`. Ini membuatnya terlihat kembali, tetapi juga membuatnya berkedip-kedip masuk dan keluar dari eksistensi seperti lampu neon rusak.

"Oke, mungkin `!important` bukan ide bagus," gumam Baskoro. Ia melihat ke remote ungu aneh yang tergeletak di mejanya, yang sebelumnya diberikan Pak Purnomo kembali karena dianggap "terlalu membingungkan". Tombol ungu itu seolah berdenyut samar di bawah cahaya ruangan yang kacau. Ia teringat komentar AdminLama. *Jangan sentuh blok di bawah ini - berhubungan dengan gravitasi lokal?*

## Hitungan Mundur Menuju Kekacauan Penuh Piksel

Jam mendekati tengah malam. Di luar, kota bersiap menyambut tahun baru dengan kembang api. Di dalam Aula Serbaguna "Harmoni Digital", suasana lebih mirip eksperimen laboratorium yang salah besar. Beberapa tamu sekarang memiliki warna kulit yang berubah sesuai `linear-gradient` dinding terdekat. Meja prasmanan telah memutuskan untuk mengadopsi `position: fixed; bottom: 0;`, membuatnya menempel di lantai seperti karpet lengket. Musik dari band terdengar terdistorsi, seolah-olah melewati filter `bitcrush`.

"Sepuluh! Sembilan! Delapan!" kerumunan mulai menghitung mundur, sebagian karena tradisi, sebagian karena putus asa ingin malam ini berakhir.

"Baskoro! Kembang api!" teriak Pak Purnomo panik. Ia ingat ada aturan CSS untuk menampilkan animasi kembang api di dinding saat tengah malam.

"Saya tahu!" balas Baskoro. "Saya mencoba menonaktifkannya! Tapi *selector*-nya terlalu spesifik! `#midnight-celebration::before`!"

"Tujuh! Enam! Lima!"

Baskoro mengetik dengan panik. `display: none !important;`. Enter. Tidak ada efek.

"Empat! Tiga! Dua!"

"Tidak berhasil!" seru Baskoro.

"SATU!"

Tepat pada pukul 00:00, tidak ada ledakan kembang api meriah di langit kota yang terlihat dari jendela. Sebaliknya, seluruh permukaan interior aula – dinding, lantai, langit-langit, bahkan beberapa tamu yang malang – tiba-tiba tertutup oleh properti `background-image: url('kembang_api_murahan_resolusi_rendah.gif'); background-size: cover; background-repeat: repeat;`.

Aula itu menjadi lautan piksel warna-warni yang berulang tanpa henti, disertai suara MIDI "Auld Lang Syne" yang memekakkan telinga yang tampaknya berasal dari mana-mana sekaligus (`audio: play('terompet_tahun_baru_buruk.mid'); loop: infinite;`). Beberapa tamu kini benar-benar tidak terlihat, terender *di belakang* latar belakang GIF yang mengerikan itu. Wawan, yang baru saja pulih dari jatuhnya, mulai melayang lagi, kali ini tak terkendali menuju langit-langit berpiksel. Rini berkedip lebih cepat, nyaris tak terlihat di tengah badai visual.

Pak Purnomo berdiri terpaku di tengah kekacauan, remote ungu di tangannya. Ia telah mengambilnya kembali dari meja Baskoro beberapa menit sebelumnya, berpikir mungkin salah satu tombol kecil bisa mematikan lampu atau sesuatu yang normal. Dalam kepanikannya melihat GIF kembang api murahan menutupi segalanya, tangannya gemetar. Ibu jarinya secara tidak sengaja menekan tombol ungu besar di tengah remote.

Hening.

## Pembersihan Cache Realitas

Seketika, semuanya berhenti. GIF kembang api lenyap. Suara MIDI terputus. Lampu kembali normal, meskipun beberapa bohlam tampak pecah. Dinding kembali ke warna putih standar yang membosankan. Para tamu yang terjebak dalam animasi atau posisi aneh kembali normal, mendarat dengan bunyi gedebuk atau sekadar berdiri tegak dengan ekspresi bingung. Wawan jatuh lagi, kali ini ke lantai yang keras (untungnya tidak terlalu tinggi). Rini menjadi solid dan terlihat sepenuhnya.

Di layar laptop Baskoro, semua kode CSS yang kacau menghilang, digantikan oleh satu pesan teks sederhana di terminal:

```bash
GLOBAL_STYLESHEET_OVERRIDE.CSS UNLOADED.
REVERTING TO /dev/null/reality.css.
Buffer flushed. Temporal anomalies corrected.
Happy New Year!
- AdminLama
```

Aula itu sunyi senyap, kecuali suara batuk beberapa tamu dan desahan lega kolektif. Kemudian, Bu Laksmi bertepuk tangan dengan antusias.

"Luar biasa!" serunya. "Itu... itu adalah puncak dari pengalaman imersif kita! Bukankah itu... tak terduga?"

Tidak ada yang menjawab. Mereka terlalu sibuk memeriksa apakah bagian tubuh mereka masih utuh dan berada di tempat yang seharusnya.

Pak Purnomo menatap remote di tangannya, lalu ke Baskoro, yang balas menatapnya dengan mata terbelalak.

"Tombol ungu..." bisik Baskoro. "Itu membatalkan semuanya."

"AdminLama..." gumam Pak Purnomo. "Siapa dia?"

"Saya tidak tahu," kata Baskoro. "Tapi sepertinya dia meninggalkan tombol darurat terbesar di alam semesta."

## Epilog: Resolusi yang Tidak Terselesaikan

Pesta berakhir dengan canggung. Para tamu pulang dengan cerita yang mungkin tidak akan pernah dipercaya siapa pun. KodeKita Solusindo, secara ajaib, berhasil memutarbalikkan insiden itu menjadi "sukses viral tak terduga" dalam siaran pers mereka keesokan harinya, mengklaimnya sebagai "instalasi seni performatif berbasis augmented reality yang mendorong batas-batas interaksi manusia-komputer".

Pak Purnomo, setelah memastikan semua orang selamat dan tidak ada yang secara permanen terjebak sebagai `position: absolute;`, menyerahkan tagihannya kepada Bu Laksmi dengan tambahan biaya "Hazard Pay Akibat Anomali Gaya Kaskade". Ia bersumpah pada dirinya sendiri akan pensiun dini dan membuka toko bunga, tempat satu-satunya 'aturan gaya' adalah jangan menyiram kaktus terlalu banyak.

Baskoro menghabiskan minggu berikutnya mencoba melacak jejak "AdminLama" di sistem warisan KodeKita. Satu-satunya petunjuk yang ia temukan adalah log akses aneh dari terminal yang terhubung ke dispenser air di pantry, dan serangkaian file konfigurasi yang dilindungi kata sandi dengan nama seperti `kucing_nakal.conf` dan `gravitasi_itu_opsional.cfg`.

Wawan tidak pernah bersandar di pilar lagi dan mengembangkan ketakutan irasional terhadap properti `float`. Rini, di sisi lain, menemukan catatan kecil tertempel di punggung gaun pestanya saat mencucinya. Tulisan tangan yang rapi namun sedikit miring berbunyi: `<!-- TODO: Perbaiki masalah visibilitas pasca-tengah malam. Mungkin perlu z-index lebih tinggi atau kopi. - AL -->`.

Tidak ada yang pernah tahu pasti apa itu DDBAG, siapa AdminLama, atau mengapa sebuah remote ungu bisa mengatur ulang realitas lokal. Tapi setiap Malam Tahun Baru, mereka yang hadir di Aula Serbaguna "Harmoni Digital" malam itu akan merasakan sedikit getaran aneh tepat saat jam menunjukkan pukul dua belas, seolah-olah seseorang di suatu tempat sedang mempertimbangkan untuk mengetik `body { display: none; }` hanya untuk iseng. Dan Pak Purnomo? Ia menyimpan remote ungu itu di laci terkunci, berjaga-jaga kalau-kalau dunia membutuhkan *hard reset* lagi. Atau mungkin hanya untuk memastikan warna taplak mejanya benar-benar biru laut, tanpa perlu kode hex.

---
**Illustration:** "An absurdly chaotic New Year's Eve party scene inside a modern hall. In the center, a man in a suit (Pak Purnomo) looks shocked as he accidentally presses a large purple button on a bizarre remote control. Another man (Wawan) is floating horizontally near the pixelated ceiling, looking panicked. A young programmer (Baskoro) stares wide-eyed at a laptop displaying cryptic error messages amidst empty energy drink cans. Guests are in various states of confusion: one seems partially transparent (Rini blinking), another is stuck mid-spin. The walls, floor, and ceiling are covered in a low-resolution, repeating GIF of cheap fireworks. The overall style is humorous, chaotic, and slightly surreal, capturing the moment reality's CSS is reset."