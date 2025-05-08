# Risoles Itu Margin Nol Piksel

## Perihal Kudapan dan Kode yang Berantakan

Budi menatap hamparan jajanan pasar di hadapannya dengan tatapan yang biasanya ia siapkan untuk kode CSS warisan dari developer sebelumnya—campuran antara kerinduan mendalam dan firasat buruk yang samar. Sudah tiga hari tiga malam ia bergulat dengan layout website klien yang menolak untuk responsif, di mana sebuah tombol "Beli Sekarang" bersikeras untuk menempel di sudut kiri atas layar pada resolusi tablet, seolah-olah ia memiliki dendam pribadi terhadap estetika dan akal sehat. Kini, perutnya keroncongan, dan hanya keajaiban gula Jawa serta santan kental yang bisa menyelamatkannya.

Ia mendekati lapak Ibu Siti, seorang wanita paruh baya yang reputasinya sebagai penjual jajanan terenak di kompleks itu hanya disaingi oleh keengganannya yang legendaris untuk memberikan diskon, bahkan jika pembelinya adalah malaikat yang turun langsung dari surga membawa voucher potongan harga. Lapak Ibu Siti, seperti biasa, tampak rapi—terlalu rapi, malah. Setiap kue tertata dengan presisi geometris yang aneh, seolah diatur oleh algoritma yang sangat spesifik.

"Bu Siti," sapa Budi, mencoba terdengar ceria meskipun otaknya masih dipenuhi properti `flexbox`. "Saya mau..." Matanya tertuju pada barisan risoles segitiga yang tampak menggiurkan. Ia mengulurkan tangan.

"Eits, jangan yang itu, Mas," cegah Ibu Siti tiba-tiba, suaranya datar seperti komentar dalam kode. "Itu `margin`-nya nol piksel, `padding`-nya juga nol. `Border`-nya `none`. Nempel semua itu sama sebelahnya. Kalau diambil satu, yang lain ikut geser, nanti layout-nya rusak."

Budi mengerjap. *Layout?* Sejak kapan jajanan pasar punya layout? "Rusak gimana, Bu?"

"Ya rusak. Nanti ada *whitespace* nggak terduga di kontainernya," jawab Ibu Siti, menunjuk nampan anyaman bambu yang ia sebut 'kontainer'. "Perlu di-*refactor* nanti nata ulangnya."

Budi menelan ludah. Ini lebih aneh dari *bug* Internet Explorer 6. Ia mengalihkan perhatiannya ke onde-onde yang bertabur wijen. "Kalau onde-onde itu?"

Ibu Siti menyipitkan matanya. "Hmm, yang itu agak berisiko, Mas. Dia pakai `z-index: 999 !important;`. Prioritas tampilannya tinggi sekali. Kadang kalau dipegang suka nembus dimensi visual sementara."

"Nembus... apa?" Budi merasa pusing. Mungkin ini efek kurang tidur.

"Ya gitu deh. Tiba-tiba onde-ondenya ada di belakang tangan Mas, padahal megangnya dari depan. Susah dijelasin kalau nggak paham *stacking context*," kata Ibu Siti enteng, seolah sedang membahas resep rahasia.

## Debugging Menu Sarapan

Oke, ini sudah di luar nalar. Budi memutuskan untuk memilih sesuatu yang tampak solid dan tidak berpotensi melanggar hukum fisika dasar. "Lemper ayam saja, Bu. Dua."

"Oh, lemper," Ibu Siti mengangguk paham. "Itu pakai `position: absolute;`. Posisinya absolut terhadap daun pisang pembungkusnya. `Top: 5px; left: 10px;`. Presisi itu, Mas. Makanya nggak pernah geser kalau nampannya goyang." Ia mengambil dua lemper dengan hati-hati, seolah sedang memindahkan elemen DOM yang krusial.

Budi mulai curiga. Jangan-jangan Ibu Siti ini diam-diam adalah *frontend developer* legendaris yang pensiun dini dan memilih menyalurkan ilmunya ke dunia kuliner? Ia melirik kue lapis legit yang berwarna-warni. "Kalau yang ini..."

"Wah, itu kompleks, Mas," potong Ibu Siti cepat. "Setiap lapisannya itu ibarat `<div>` bersarang. Warisan gayanya rumit. Ada *inline style* dari resep nenek buyut saya yang kadang *override* aturan utamanya. Belum lagi isu *specificity* antar lapisan warna. Kalau salah potong, bisa kena *cascade* yang salah, rasanya jadi nggak harmonis."

Budi menganga. *Specificity? Cascade?* Ini bukan lagi soal jajanan pasar, ini sudah masuk ranah arsitektur informasi tingkat tinggi. Ia menunjuk sekelompok klepon hijau cerah. "Klepon?" tanyanya ragu.

"Awas!" seru Ibu Siti. "Yang batch itu kena properti `float: right;`! Dia cenderung mengapung ke kanan nampan!"

Dan benar saja, saat Budi melihat lebih saksama, beberapa klepon memang tampak perlahan tapi pasti bergeser ke sisi kanan nampan, seolah ditarik oleh gaya magnet tak terlihat. Salah satu klepon bahkan sudah hampir jatuh dari 'kontainer'.

"Waduh, Bu! Itu hampir jatuh!"

"Tenang, Mas," kata Ibu Siti sambil dengan cekatan mendorong klepon itu kembali ke tengah menggunakan sepotong lidi. "Sudah saya siapkan *clearfix hack* pakai lidi itu."

Budi menyerah. Logika pemrograman yang selama ini ia banggakan runtuh berkeping-keping di hadapan lapak jajanan Ibu Siti. Ia menarik napas dalam-dalam, mencoba pendekatan baru. "Baik, Bu. Gini saja. Saya mau pesan satu `div` jajanan. Tolong atur `display: flex; flex-direction: column; justify-content: space-between;`. Isinya: dua lemper tadi (`order: 1;`), satu risoles yang `margin`-nya aman (`order: 2;`), dan tiga klepon yang tidak `float` (`order: 3;`). Tolong `padding` antar item sekitar `10px`. Bungkusnya pakai `container` daun pisang dengan `border-radius: 5px;` kalau bisa."

Ibu Siti terdiam sejenak, matanya menatap Budi dengan sorotan baru. Lalu, ia tersenyum tipis. "Wah, Mas ini paham juga ya soal *styling* kudapan. Jarang-jarang ada pelanggan yang bisa ngasih *spec* sejelas ini."

## Legacy Code dan Kudapan Filosofis

Dengan sigap, Ibu Siti mulai meracik pesanan Budi. Ia memilih risoles dari nampan lain ("Yang ini `margin`-nya `auto`, jadi aman di tengah"), mengambil lemper yang sudah dipesan, dan memilih tiga klepon dari batch yang berbeda ("Batch ini `float: none;`, sudah di-*debug* kemarin"). Semuanya ia tata dalam selembar daun pisang yang ia lipat dengan presisi, memberikan jarak antar kue yang pas.

"Sebenarnya," ujar Ibu Siti sambil menyerahkan bungkusan pesanan Budi, "Semua ini bukan sihir, Mas. Cuma *legacy code* saja."

"Maksud Ibu?" tanya Budi, menerima bungkusan itu dengan perasaan campur aduk antara lega dan bingung.

"Resep keluarga kami ini bukan sekadar takaran bahan, tapi semacam *stylesheet* kuno. Setiap kue punya *class*-nya sendiri, diwariskan turun-temurun. Nampan ini ibarat `<body>`, setiap jenis kue itu elemen `HTML`-nya. Nah, kadang ada aturan gaya dari Eyang Buyut saya yang ditulis pakai sintaks aneh, belum lagi ada komentar usang dalam bahasa Sansekerta yang nggak ada yang ngerti artinya. Jadilah efek-efek aneh kayak `float` atau `z-index` tadi. Saya cuma berusaha menjaga *browser compatibility* antar generasi kue," jelas Ibu Siti panjang lebar.

Budi terpaku. Jadi, selama ini ia makan kode? Apakah seluruh alam semesta ini sebenarnya hanyalah sebuah halaman web raksasa yang ditulis dengan buruk, penuh dengan *deprecated tags* dan properti CSS yang saling bertabrakan? Pikiran itu membuatnya semakin lapar sekaligus mual.

Ia membayar pesanannya, mengucapkan terima kasih dengan kaku, lalu berjalan gontai meninggalkan lapak Ibu Siti. Sepanjang jalan pulang, ia memandangi bungkusan daun pisang di tangannya. Apakah jika ia mencoba 'Inspect Element' pada lemper ini, ia akan menemukan `<span>` tersembunyi di dalam isian ayamnya? Ia memutuskan lebih baik tidak tahu. Beberapa *bugs* memang lebih baik dibiarkan begitu saja, terutama jika rasanya enak. Yang penting, tombol "Beli Sekarang" di websitenya harus segera diperbaiki. Jangan sampai tombol itu mulai menerapkan `position: absolute;` pada dirinya sendiri di dunia nyata.

---
**Illustration:** "A bewildered man in an office shirt staring at a traditional Indonesian market snack stall. The stall vendor, an old lady, is calmly pointing at snacks arranged with impossible physics: some floating sideways (`float: right`), some perfectly spaced (`padding: 10px`), one risoles appearing flush against others (`margin: 0`). Use a slightly surreal, humorous, cartoonish style. Include subtle visual cues of CSS code snippets hovering faintly near the snacks."