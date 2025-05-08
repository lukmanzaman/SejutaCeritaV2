# Kode Kekacauan Taman Ceria

## Panggilan yang Lebih Buruk dari Senin Pagi

Budi Santoso adalah seorang pria yang meyakini bahwa kopi diciptakan sebagai permintaan maaf alam semesta atas keberadaan pagi hari, terutama Senin pagi. Namun, pagi Selasa ini berhasil mengalahkan reputasi buruk Senin mana pun ketika telepon genggamnya berdering dengan nada dering khusus – suara bebek panik – yang hanya ia pasang untuk satu orang: Pak Herman Wijaya, pemilik "Taman Ceria Sejahtera Sentosa" (nama yang terdengar seperti dirancang oleh komite yang mabuk sirup batuk).

"Budi! Gawat! Kamu harus ke sini sekarang!" suara Pak Herman melengking, nyaris menenggelamkan suara bebek panik itu sendiri.

"Selamat pagi juga, Pak Herman. Ada masalah apa? Websitenya down lagi?" tanya Budi, mencoba terdengar tenang sambil menyeruput kopi paginya yang berharga.

"Website? Bukan! Ini lebih parah! Bambang ngaco lagi!"

Bambang. Ah, ya. Bambang adalah animatronik beruang madu setinggi dua meter yang menjadi ikon taman hiburan tersebut. Tugasnya sederhana: berdiri di dekat gerbang masuk, melambai ramah pada pengunjung, dan sesekali mengedipkan mata genit (ide orisinal Pak Herman yang ditolak mentah-mentah oleh dewan penasihat taman hiburan, tapi entah bagaimana tetap terpasang). 'Ngaco' dalam kamus Pak Herman bisa berarti apa saja, mulai dari sekadar macet hingga mencoba melakukan tarian *moonwalk* yang tidak terprogram.

"Ngaco bagaimana, Pak?" Budi bertanya dengan nada pasrah. Ia adalah seorang *web developer*, bukan insinyur robotik. Hubungannya dengan Bambang seharusnya sebatas memastikan foto beruang itu tampil dengan resolusi bagus di halaman 'Tentang Kami'.

"Dia... dia... melakukan *breakdance*!" seru Pak Herman. "Setiap kali ada orang yang coba klik tombol 'Pesan Tiket Online' di website baru yang kamu buat itu!"

Budi terdiam. Kopi paginya tiba-tiba terasa hambar. Website? *Breakdance*? Hubungannya apa? "Pak, saya rasa ada kesalahpahaman. Website itu isinya kode HTML, CSS, JavaScript. Itu teks di layar. Bambang itu kan mesin, kabel, hidrolik..."

"Justru itu!" potong Pak Herman dengan logika seorang kapten kapal yang menyalahkan posisi bintang karena kapalnya menabrak gunung es. "Pasti ada virus dari websitemu yang masuk ke otaknya Bambang! Kamu pakai *firewall* yang bagus kan?"

Budi memijat pelipisnya. Menjelaskan arsitektur *client-server* pada Pak Herman sama efektifnya dengan mencoba mengajari ikan paus bernyanyi opera. "Saya akan ke sana, Pak."

## Investigasi di Sarang Beruang Digital

Taman Ceria Sejahtera Sentosa terlihat seperti biasanya: perpaduan aneh antara kastil dongeng murahan dan pasar malam permanen. Di dekat gerbang, kerumunan kecil berkumpul, bukan untuk mengagumi Bambang, tetapi untuk merekamnya dengan ponsel mereka. Benar saja, si beruang madu raksasa itu sedang melakukan gerakan memutar di lantai yang akan membuat penari *breakdance* paling lihai pun iri, sementara kepalanya terkulai lemas seolah baru saja kehilangan argumen filosofis dengan dirinya sendiri.

Pak Herman menyambut Budi dengan wajah panik. "Lihat kan? Ini pasti gara-gara tombol 'Pesan Tiket' itu! Tadi ada ibu-ibu mau pesan tiket rombongan arisan, pas dia klik, Bambang langsung begini!"

Budi mendekati panel kontrol Bambang yang terbuka. Isinya campuran kabel warna-warni, papan sirkuit, dan beberapa sarang laba-laba yang tampak nyaman. "Pak, setahu saya, sistem kontrol animatronik ini terpisah total dari sistem website..."

"Ah, tidak juga!" sela seorang pemuda kurus berkacamata tebal yang muncul entah dari mana, membawa laptop dengan stiker band metal. "Saya Rian, keponakan Om Herman. Konsultan IT paruh waktu."

Budi menatap Rian curiga. Instingnya mengatakan 'konsultan IT paruh waktu' sering kali merupakan kode untuk 'orang yang baru belajar Python dari tutorial YouTube'.

Rian melanjutkan dengan bangga, "Saya yang bikin sistem integrasi revolusionernya! Jadi, gerakan Bambang itu sekarang bisa di-update *real-time* berdasarkan interaksi di website. Keren kan? Misalnya, kalau ada yang mengisi formulir 'Kontak Kami', mata Bambang seharusnya berputar sebagai tanda 'pesan diterima'."

Mulut Budi ternganga. "Anda... Anda menghubungkan *output* gerakan fisik animatronik ke *event listener* JavaScript di *frontend* website?"

"Tepat! Pakai API *custom* buatan saya sendiri. Sedikit eksperimental, tapi bayangkan potensinya! Nanti kalau ada promo diskon, Bambang bisa otomatis joget dangdut!"

Budi merasa pusing. Ini bukan sekadar ide buruk; ini adalah ide buruk yang dibungkus dengan lapisan kebodohan teknis dan diikat dengan pita ketidaktahuan fundamental tentang bagaimana dunia seharusnya bekerja.

"Coba saya lihat kode websitenya," kata Budi datar, mengeluarkan laptopnya.

## Debugging Beruang dengan Cascading Style Sheets

Budi membuka *inspector tool* di browsernya dan memeriksa halaman website Taman Ceria Sejahtera Sentosa. Desainnya... meriah. Warna-warni cerah bertabrakan, jenis huruf berubah setiap paragraf, dan tata letaknya tampak seperti hasil pertarungan sengit antara *grid* dan *flexbox* di mana keduanya kalah. Ia membuka file `style.css` dan hampir tersedak.

Isinya adalah mimpi buruk. Ribuan baris kode CSS yang tampaknya ditulis oleh seseorang yang belajar *web design* dari komik tahun 90-an. Selektornya spesifik secara absurd (`#gerbang-utama .tiang-kiri div.bagian-bawah span#baut-ketiga`), penuh dengan properti `!important` yang saling menimpa, dan komentar-komentar seperti `/* INI JANGAN DIHAPUS NANTI RUSAK SEMUA!!! */` atau `/* Kenapa ini gak di tengah ya? Coba tambah margin lagi */`.

"Rian," panggil Budi pelan, "API Anda ini... mentarget elemen HTML mana untuk memicu gerakan *breakdance* Bambang?"

Rian menunjuk layar Budi. "Itu, `div` dengan ID `#tombol-pesan-tiket-utama-besar-merah-mencolok`. Setiap kali ada event `onclick` di situ, API kirim sinyal 'Gerakan Spesial 007' ke Bambang."

Budi memeriksa elemen `#tombol-pesan-tiket-utama-besar-merah-mencolok` di *inspector*. Dan di situlah masalahnya. Akibat perang `position: absolute;`, `float: left;`, dan `margin: -50px 0 0 100px !important;` yang kacau balau di CSS, elemen tombol itu secara visual memang tampak di tempatnya, tetapi *bounding box* aktualnya menurut *render engine* browser ternyata tumpang tindih dengan setengah halaman, termasuk formulir kontak, beberapa gambar maskot lain, dan tautan ke kebijakan privasi (yang mungkin menjelaskan mengapa Bambang sesekali melakukan gerakan seperti sedang membaca dokumen hukum yang sangat membosankan).

"Jadi," Budi menarik napas panjang, "Setiap kali seseorang mengklik *area manapun* yang secara teknis tumpang tindih dengan *bounding box* tombol pesan tiket yang kacau ini, termasuk formulir kontak atau gambar tupai lucu di pojok, Bambang akan menerima sinyal untuk melakukan *breakdance*."

Pak Herman dan Rian menatapnya bingung. "Jadi... bukan virus?" tanya Pak Herman.

"Bukan, Pak. Ini masalah... *padding* dan *margin*," jawab Budi.

"Oh, seperti bantal sofa?" tanya Pak Herman penuh harap.

Budi memutuskan tidak menjawab. Ia mulai mengetik, menghapus properti `!important` yang ofensif, menyederhanakan selektor, dan mencoba memberlakukan sedikit kewarasan pada kekacauan CSS itu. Setiap kali ia mengubah satu baris kode dan me-*refresh* halaman, gerakan Bambang berubah. Satu saat ia melakukan gerakan robotik kaku, berikutnya ia tampak seperti sedang mencoba menangkap lalat imajiner.

Setelah setengah jam yang terasa seperti setahun di neraka *frontend*, Budi berhasil menata ulang CSS sehingga *bounding box* tombol tiket kembali normal. Ia meminta Rian mencoba mengklik tombol itu.

Bambang berhenti berputar. Ia kembali ke posisi semula, lalu perlahan mengangkat tangannya dan melambai datar. Sangat datar.

Kerumunan penonton kecewa dan bubar.

## Epilog yang Kurang Memuaskan

Pak Herman menatap Bambang yang kini hanya melambai monoton. "Kok... jadi kaku begitu ya, Bud? Kurang ekspresif. Yang tadi *breakdance* itu sebenarnya lumayan menghibur, kalau saja tidak terjadi pas orang mau bayar."

Budi menutup laptopnya. Rasanya ia butuh kopi lagi. Sekaliタンкер penuh.

"Tadi Rian bilang, bisa diatur pakai kode-kode di websitemu itu kan?" lanjut Pak Herman. "Kira-kira... bisa nggak ditambahkan efek... semacam kilauan bintang-bintang gitu pas Bambang melambai? Pakai... apa tadi namanya... CSS?"

Budi tidak menjawab. Ia hanya menatap kosong ke arah Bambang yang melambai tanpa jiwa, membayangkan betapa sederhananya hidup jika ia memilih karir sebagai peternak alpaka. Setidaknya alpaka tidak butuh *responsive design*.

---
**Illustration:** "A giant, slightly bewildered-looking animatronic honey bear wearing a tiny party hat is awkwardly attempting a breakdance move (like a freeze frame mid-spin) in front of a gaudy theme park entrance. A frazzled web developer is frantically typing on a laptop connected to the bear via a ridiculously tangled mess of colorful ethernet cables, while a clueless park owner in a safari suit looks on approvingly. The CSS code `#bear-left-paw { animation: funky-spin 2s infinite !important; }` is visible floating humorously in the air near the laptop screen."