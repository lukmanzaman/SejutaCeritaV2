# Rotasi Properti di Lereng Kebingungan

## Ketika Angin Bertemu Kurung Kurawal

Di Desa Lereng Kebingungan, yang namanya lebih merupakan deskripsi kondisi mental kolektif warganya daripada fitur geografis, berdiri sebuah kincir angin. Bukan sembarang kincir angin, melainkan Kincir Angin Agung Mbah Karso, sebuah struktur kayu reyot yang entah bagaimana masih berfungsi menyedot air dari sungai kecil yang bahkan lebih reyot darinya. Kincir ini adalah kebanggaan desa, setidaknya bagi mereka yang ingat mengapa mereka harus bangga padanya.

Pak Bejo adalah penjaga kincir generasi kelima, sebuah pekerjaan yang diwarisinya seperti orang mewarisi hidung pesek atau kecenderungan alergi debu. Tugasnya sederhana: memastikan kincir berputar saat ada angin dan berhenti saat tidak ada. Namun, beberapa minggu terakhir, tugas sederhana ini menjadi serumit mencoba menjelaskan teori relativitas pada seekor kambing yang sedang melamun. Kincir Angin Agung Mbah Karso mulai bertingkah aneh. Sangat aneh.

Kadang ia berputar secepat baling-baling helikopter yang panik, mengancam akan meluncurkan dirinya sendiri ke orbit rendah Bumi. Di lain waktu, ia bergerak begitu lambat seolah sedang merenungkan makna kehidupan, atau mungkin hanya kelelahan eksistensial ringan. Puncaknya adalah ketika ia mencoba berputar ke arah yang berlawanan, sebuah manuver yang secara aerodinamis sama mustahilnya dengan seekor badak mencoba bermain lompat tali.

"Ini pasti ulah jin penunggu pohon beringin," gerutu Pak Bejo pada suatu pagi, sambil mengamati kincir yang sedang melakukan gerakan *staccato* aneh, seolah mencoba menari poco-poco versi mekanis.

Kabar tentang kincir yang bertingkah aneh sampai ke telinga Galih Wicaksono, seorang pemuda yang baru kembali ke desa setelah bertahun-tahun merantau di kota besar sebagai, menurut pengakuannya, "Arsitek Lanskap Digital". Tidak ada yang benar-benar mengerti apa artinya itu, tapi kedengarannya penting dan melibatkan banyak kabel. Galih, dengan semangat pemuda kota yang merasa tahu segalanya, memutuskan untuk menyelidiki.

"Pak Bejo," kata Galih dengan nada superioritas halus yang hanya bisa dikuasai oleh seseorang yang bisa membedakan antara JavaScript dan Java, "Ini bukan jin. Ini pasti masalah sistem. Mungkin ada *bug* di *firmware*-nya."

Pak Bejo menatap Galih seolah pemuda itu baru saja menyarankan agar kincir angin diberi makan sereal untuk sarapan. "Firm-apa? Benda ini dibuat Mbah Karso pakai palu dan doa, bukan pakai kabel warna-warni!"

## Investigasi Digital di Tengah Sawah

Galih, tidak terpengaruh oleh skeptisisme analog Pak Bejo, memulai investigasinya. Ia membawa tas ransel penuh peralatan yang tampak mencurigakan: laptop, multimeter, obeng berbagai ukuran, dan sekaleng minuman energi rasa buah tropis yang meragukan. Setelah memanjat struktur kincir yang reyot (diiringi doa komat-kamit dari Pak Bejo di bawah), Galih menemukan sesuatu yang luar biasa di ruang kontrol kecil yang berdebu di puncak menara.

Di antara roda gigi berkarat dan tuas-tuas kuno, terselip sebuah kotak logam kecil dengan lampu LED berkedip-kedip lemah. Dari kotak itu keluar beberapa kabel yang terhubung secara serampangan ke mekanisme kontrol kecepatan kincir yang tampak seperti hasil karya insinyur gila yang kekurangan tidur. Kotak itu ternyata adalah sebuah komputer mini Raspberry Pi.

"Aha!" seru Galih, merasa seperti Sherlock Holmes yang menemukan jejak kaki digital. Ia menyambungkan laptopnya ke perangkat itu. Setelah beberapa menit mengetik perintah-perintah misterius di layar hitam, ia menemukan jawabannya. Seseorang—mungkin cucu Mbah Karso yang eksentrik dan gemar teknologi?—telah mencoba 'memodernisasi' kincir angin ini.

Komputer mini itu menjalankan sebuah server web lokal sederhana yang berfungsi sebagai panel kontrol. Dan bagaimana panel kontrol itu diatur? Tentu saja, dengan HTML dan CSS.

Galih membuka file bernama `gaya_kincir.css`. Matanya terbelalak. File itu adalah sebuah mahakarya kekacauan digital. Ratusan baris kode CSS yang saling bertentangan, penuh dengan deklarasi `!important` yang digunakan secara sembrono, properti animasi yang absurd, dan selector yang begitu spesifik hingga tampak seperti paranoia.

```css
/* Jangan sentuh ini, penting! Mungkin? */
#baling-baling-utama {
  transform-origin: center;
  animation: putaran-normal 10s linear infinite;
  border: 1px solid #BADA55; /* Kenapa ada border? Entahlah. */
  transition: transform 0.5s ease-in-out; /* Biar mulus katanya */
}

/* Kalau angin kencang BANGET */
.angin-badai #baling-baling-utama {
  animation: putaran-gila 0.5s cubic-bezier(0.68, -0.55, 0.27, 1.55) infinite !important; /* Kurva gila ini bikin pusing! */
  filter: blur(2px); /* Biar kelihatan ngebut? */
}

/* Mode Hemat Energi (alias malas) */
.angin-sepoi-sepoi #baling-baling-utama {
  animation-duration: 60s;
  opacity: 0.7; /* Kenapa jadi transparan?! */
}

/* INI YANG BIKIN MUNDUR?! */
#poros-tengah:hover { /* Kok ada hover di poros tengah?! Siapa yg nge-hover?! */
  transform: rotate(-360deg); /* INI DIA BIANG KEROKNYA! */
  transition: transform 5s linear !important; /* Kenapa 5 detik?! */
}

/* Coba bikin berhenti total */
.status-berhenti #baling-baling-utama {
  animation-play-state: paused;
  display: none; /* Kenapa disembunyikan juga?! */
}

/* Entah apa fungsinya ini */
div.roda-gigi > span.baut[data-kondisi="kendor"] {
  color: red; /* Memberi warna pada baut tak terlihat? Brilian! */
  margin-left: -9999px; /* Dibuang jauh-jauh? */
}

```

Galih menepuk dahinya. Kekacauan CSS ini secara harfiah diterjemahkan oleh sistem antarmuka yang aneh menjadi perintah mekanis. Kurva `cubic-bezier` yang tidak masuk akal membuat kincir berputar dengan kecepatan tak menentu. Properti `opacity` membuat rem sedikit aktif, memperlambat putaran. Dan yang paling parah, aturan `:hover` pada `#poros-tengah`—elemen yang secara fisik tidak mungkin di-*hover*—entah bagaimana terpicu secara acak oleh gangguan listrik statis atau mungkin lalat yang kebetulan mendarat di sensor yang salah tempat, menyebabkan kincir mencoba berputar mundur! Properti `display: none;` pada status berhenti bahkan memicu rem darurat total.

## Debugging dengan Keringat dan Angin

"Pak Bejo!" teriak Galih dari atas. "Masalahnya bukan jin! Masalahnya... *padding* dan *margin* yang salah!"

"Padding?!" balas Pak Bejo dari bawah, sama bingungnya. "Buat apa kincir angin pakai bantalan?!"

Galih menghabiskan dua jam berikutnya berjibaku dengan kode CSS tersebut. Ia menghapus deklarasi `!important` yang tidak perlu, menyederhanakan selector, memperbaiki kurva animasi menjadi `linear` yang membosankan tapi aman, dan yang terpenting, menghapus aturan `:hover` sialan itu. Ia juga menambahkan komentar yang lebih masuk akal daripada "Entahlah."

Setiap kali ia menyimpan perubahan pada file `gaya_kincir.css`, kincir angin merespons secara *real-time*. Ketika ia memperbaiki animasi `.angin-badai`, putaran gila kincir melambat menjadi normal yang melegakan. Ketika ia menghapus `opacity: 0.7`, rem yang sedikit aktif itu terlepas.

Akhirnya, setelah menghapus baris `transform: rotate(-360deg);`, kincir angin berhenti mencoba melakukan tarian mundur yang membingungkan. Ia kembali berputar dengan anggun dan dapat diprediksi, mengikuti irama angin seolah-olah tidak pernah terjadi apa-apa.

Galih turun dengan wajah lelah tapi puas. "Sudah beres, Pak. Ternyata hanya masalah *specificity* dan beberapa properti animasi yang buruk."

Pak Bejo menggaruk kepalanya. "Jadi... kincir ini bisa rusak gara-gara titik koma yang salah tempat?"

"Secara teknis, ya," jawab Galih. "Dan penggunaan `!important` yang berlebihan."

Pak Bejo menggelengkan kepala, masih tidak percaya. "Zaman sekarang aneh sekali. Dulu kalau kincir rusak, kita pukul pakai kunci Inggris. Sekarang dipukul pakai kurung kurawal." Ia menatap Kincir Angin Agung Mbah Karso yang kini berputar tenang. "Tapi syukurlah sudah benar lagi."

Sejak hari itu, Kincir Angin Agung Mbah Karso berputar dengan normal. Galih menjadi pahlawan desa, meskipun tidak ada yang benar-benar paham apa yang dilakukannya. Ia bahkan membuatkan dokumentasi sederhana untuk file `gaya_kincir.css`, meskipun Pak Bejo lebih memilih menyimpan salinan cetaknya di bawah kasur, berjaga-jaga kalau jin penunggu beringin mencoba mengubah `margin` lagi. Dan begitulah, di Lereng Kebingungan, teknologi modern dan tradisi kuno bertemu dalam simfoni absurditas yang hanya bisa terjadi ketika seseorang mencoba menata angin menggunakan Cascading Style Sheets.

---
**Illustration:** "A rickety, old wooden windmill spinning erratically, almost comically fast, with visible CSS code snippets like `animation: spin 0.5s cubic-bezier(0.68, -0.55, 0.27, 1.55) infinite !important;` superimposed in the air around its blades. Below, a young man in modern clothes frantically types on a laptop connected to the windmill's base with haphazard wires, while an old man in traditional farmer clothes looks utterly bewildered, holding a giant wrench uselessly."