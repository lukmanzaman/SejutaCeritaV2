# Kaidah Penataan Piring Siang

Kantin Sekolah Menengah Atas Harapan Pupus memiliki reputasi. Bukan reputasi karena makanannya yang lezat—meskipun beberapa hidangan sesekali bisa digolongkan sebagai 'dapat dimakan tanpa penyesalan mendalam'—atau karena kebersihannya yang berkilauan, sebuah konsep yang tampaknya dianggap sebagai kemewahan opsional di sebagian besar institusi pendidikan. Tidak, reputasi Kantin Harapan Pupus bersumber dari sistemnya. Sistem yang begitu kaku, begitu arbitrer, begitu… terstruktur secara sintaksis, sehingga membuat birokrasi paling berbelit-belit di galaksi pun tampak seperti saran penyajian yang ramah.

Koko Wijaksono, seorang siswa kelas sebelas dengan tingkat kebingungan permanen yang sedikit di atas rata-rata, berdiri di ambang pintu masuk kantin, menarik napas dalam-dalam seolah hendak menyelam ke palung Mariana versi kuliner. Udara di dalam berbau campuran aneh antara semur jengkol, cairan pembersih lantai aroma pinus yang agresif, dan sesuatu yang samar-samar seperti ozon dari monitor CRT yang terlalu panas.

"Oke, Koko," gumamnya pada dirinya sendiri, menggenggam nampan plastiknya yang berwarna oranye pudar dengan erat. "Hari ini kita coba Nasi Rames. Aturan `#utama .lauk-utama { display: block; margin-bottom: 10px; }` masih berlaku, kan? Jangan sampai seperti kemarin, salah ambil `<span>` kerupuk sebelum `<div>` nasi utama, langsung kena semprot Bu Rupa."

## Gerbang Validasi HTML (HyperText Meal Layout)

Antrean sudah mengular, berkelok-kelok mengikuti garis-garis lakban warna-warni di lantai yang menandai alur `<div>` yang benar. Setiap siswa adalah sebuah 'elemen' yang harus mengalir sesuai 'dokumen' tata letak kantin. Salah posisi, salah antre, dan Pak Blok akan muncul entah dari mana. Pak Blok adalah petugas pengawas alur kantin, seorang pria besar dengan ekspresi wajah yang dipahat permanen antara kebosanan monumental dan ancaman implisit untuk menerapkan `clear: both;` secara fisik pada siapa saja yang mengganggu 'flow'. Dia jarang berbicara, lebih sering berkomunikasi melalui dengusan dan gerakan tangan otoritatif yang, entah bagaimana, selalu berhasil diterjemahkan oleh Ibu Rupa menjadi direktif CSS yang presisi.

"Perhatikan `padding` antar siswa!" Suara melengking Ibu Rupa memecah keriuhan rendah kantin. Ibu Rupa, Kepala Penata Gaya Makanan dan Pengawas Implementasi Standar W3C (Warung Makan, Catering, dan Cemilan), berdiri di dekat konter utama, matanya yang tajam memindai antrean seperti validator kode. Rambutnya disanggul ketat menyerupai simbol kurung kurawal `{}`. "Tidak ada `margin` negatif di sini! Semua elemen harus berada dalam `container`-nya masing-masing!"

Koko beringsut maju, memastikan kakinya tetap berada di dalam garis `<div>` yang ditentukan. Di sebelah kirinya, seorang siswa baru yang malang mencoba memotong antrean, melanggar prinsip 'sequential flow'. Detik berikutnya, Pak Blok sudah ada di sana, lengannya yang besar dengan lembut namun tegas mengarahkan siswa itu kembali ke 'tag' pembuka antrean, diiringi dengusan yang menurut interpretasi Ibu Rupa berarti: "Pelanggaran struktur DOM! Kembali ke elemen `<body>` awal!"

Konter makanan itu sendiri adalah sebuah mahakarya (atau bencana, tergantung perspektif) desain tata letak. Makanan tidak hanya disajikan; mereka 'dirender'. Nasi putih ditumpuk rapi dalam `<div>` utama di tengah piring. Lauk-pauk ditempatkan di `<span>` atau `<aside>` terpisah, dengan `margin` dan `padding` yang diukur dengan cermat menggunakan penggaris khusus. Sayuran hijau sering kali diberi properti `float: left;`, sementara kuah atau saus harus mematuhi aturan `overflow: hidden;` agar tidak meluber keluar dari 'elemen' induknya.

Menu hari itu terpampang di papan tulis digital yang kadang berkedip, ditulis dalam format yang mirip HTML berkomentar:
```html
<!-- Menu Utama - Kamis Bahagia -->
<div id="menu-utama">
  <h1>Nasi Rames Komplit</h1> <!-- class="populer" style="font-weight: bold;" -->
  <p>Deskripsi: Nasi putih pulen dengan lauk pilihan.</p>
  <ul> <!-- Pilihan Lauk (Pilih maks 2) -->
    <li class="lauk" data-harga="5000">Ayam Goreng Serundeng</li> <!-- ID: ayam-gs -->
    <li class="lauk" data-harga="4000">Telur Balado</li> <!-- ID: telur-bld -->
    <li class="lauk" data-harga="6000">Rendang Daging Sapi</li> <!-- ID: rendang-sp, HATI-HATI PEDAS! -->
    <li class="lauk spesial" data-harga="3000">Tempe Orek Manis</li> <!-- ID: tempe-om, float: right; -->
  </ul>
  <div class="sayur-pendamping">
    <span style="color: green;">Tumis Buncis</span> | <span style="color: orange;">Acar Kuning</span>
  </div>
  <!-- Jangan lupa sambal di <div id="kondimen"> -->
</div>

<!-- Sup Hari Ini -->
<div id="sup-spesial">
  <h2>Sup <code>inline-block</code> Wortel</h2>
  <p>Disajikan dengan sendok khusus. <span style="font-style: italic;">PERHATIAN: Elemen ini bersifat inline-block!</span></p>
  <!-- ID: sup-ibw -->
</div>

<!-- Minuman & Lainnya di #footer-menu -->
```

Koko menelan ludah. Nasi Rames terdengar aman. Dia hanya perlu memilih lauk yang benar dan memastikan tidak ada pelanggaran `styling`. Dia memperhatikan sendok khusus yang disebutkan di menu sup, sebuah sendok sayur logam yang tampak biasa saja kecuali gagangnya sedikit bengkok dan permukaannya memantulkan cahaya lampu neon kantin dengan kilauan ungu yang aneh. Sendok itu tergeletak di samping panci sup wortel, tampak tidak berbahaya. *Mungkin hanya sendok bengkok biasa*, pikir Koko. *Tidak mungkin sendok bisa jadi masalah, kan?*

## Konflik Cascade dan Keruntuhan Layout

Saat giliran Koko hampir tiba, sebuah pengumuman bergema dari pengeras suara kantin, suara Ibu Rupa terdengar tegang: "Perhatian, seluruh elemen siswa! Baru saja terjadi pembaruan mendadak pada *stylesheet* global kantin! Harap sesuaikan perilaku *rendering* Anda! Mungkin ada beberapa *glitch* visual sementara kami melakukan *hotfix*!"

Kepanikan ringan menyebar di antrean. Pembaruan *stylesheet* biasanya berarti kekacauan. Terakhir kali ada pembaruan minor pada `font-family`, semua tulisan di papan menu berubah menjadi Wingdings selama setengah jam.

Koko akhirnya sampai di depan konter Nasi Rames. "Nasi Rames satu, Bu," katanya hati-hati. "Lauknya Ayam Goreng sama Telur Balado."

Pelayan di balik konter, seorang wanita paruh baya bernama Mbak Tinah yang tampak lelah dengan dunia, mengangguk tanpa ekspresi. Dia mulai menata piring Koko. Nasi diletakkan di tengah. Telur Balado ditempatkan di `<span>` sebelah kanan. Lalu dia meraih Ayam Goreng… dan di sinilah keanehan dimulai.

Saat ayam goreng itu menyentuh piring, ia tidak mau diam. Seolah-olah properti `position: absolute;` telah diterapkan padanya. Ayam itu melayang sekitar dua sentimeter di atas nasi, berputar pelan.

"Eh?" Koko mengerjap. Mbak Tinah mendengus, mencoba menekan ayam itu ke bawah, tapi ayam itu melawan, kembali melayang seperti satelit unggas pribadi.

"Ibu Rupa!" teriak Mbak Tinah. "Ayamnya kena `z-index` tinggi lagi nih! Atau `position: fixed` mungkin?"

Ibu Rupa bergegas mendekat, kacamatanya melorot ke ujung hidung. "Astaga! Ini pasti efek samping *update*! Pak Blok! Coba terapkan `clear: both;` pada elemen ayam itu!"

Pak Blok mendekat, menatap ayam melayang itu dengan tatapan kosongnya yang khas, lalu melakukan gerakan menebas di udara dengan tangannya. Ayam itu tetap melayang.

"Tidak berhasil, Bu!" lapor Mbak Tinah.

"Coba ganti `display`-nya! Mungkin `display: none;`?" saran Ibu Rupa putus asa.

"Jangan!" seru Koko panik. "Nanti ayam saya hilang!"

Kekacauan mulai menyebar. Di konter sebelah, mangkuk Sup `inline-block` Wortel tiba-tiba mulai memancarkan cahaya oranye terang, dan setiap wortel di dalamnya berdenyut seirama. Seorang siswa yang mencoba mengambil es teh manis mendapati gelasnya menerapkan `border-radius: 50%;` secara instan, berubah menjadi bola kaca berisi teh yang tumpah ke mana-mana. Piring-piring lain mulai menunjukkan anomali: kentang goreng yang menolak untuk `stack`, malah menyebar secara horizontal (`display: flex; justify-content: space-around;`?), sambal yang warnanya berubah-ubah seperti properti `background-color` dengan animasi `keyframes`.

"Ini bukan *glitch* biasa!" jerit Ibu Rupa, menarik-narik sanggul kurawal-nya. "Ini... ini *cascade conflict* tingkat parah! Ada *stylesheet* liar yang meng-override aturan kita!"

## Investigasi Kode Sumber dan Sendok Bengkok

Kantin berubah menjadi zona bencana CSS. Siswa berlarian panik, mencoba menyelamatkan makanan mereka dari perilaku aneh. Pak Blok mencoba menerapkan `order` pada siswa yang berlarian, tapi usahanya sia-sia seperti mencoba menerapkan `float` pada elemen `inline`.

Koko, terjebak di antara ayam melayang dan sup wortel yang berdenyut, mencoba berpikir logis—sebuah tantangan di lingkungan yang secara aktif menentang logika. *Semua orang fokus pada makanan yang error*, pikirnya. *Ayam goreng, es teh, kentang... tapi masalahnya terlalu luas. Ini bukan bug di satu elemen, ini masalah global.*

Dia teringat pengumuman Ibu Rupa tentang *stylesheet* liar. Sesuatu sedang menyiarkan aturan CSS yang salah ke seluruh kantin. Tapi apa? Jaringan Wi-Fi sekolah? Sinyal ponsel? Atau...

Matanya tertuju pada sendok Sup `inline-block` Wortel yang bengkok itu. Sendok itu sekarang tidak hanya berkilauan ungu, tapi juga tampak bergetar hebat. Di permukaan logamnya yang melengkung, Koko bersumpah dia bisa melihat pantulan teks yang aneh, berkedip-kedip seperti pesan error di konsol *developer*:

```css
/* OVERRIDE STYLESHEET - SENDOK_RUSAK_v2.css */
* {
  position: random !important; /* HAHAHA */
  color: invert(100%) !important;
  animation: spin 1s linear infinite !important;
  border-radius: 50% !important; /* Semua harus bulat! */
}

#ayam-gs {
  z-index: 9999 !important; /* Terbanglah, ayamku! */
  transform: rotate(360deg);
}

/* Dan jangan lupakan sup wortel */
#sup-ibw {
  box-shadow: 0 0 50px orange !important;
  filter: hue-rotate(180deg); /* Biar lebih ceria */
}

/* TODO: Tambahkan lebih banyak kekacauan */
```

"Sendok itu!" Koko menunjuk. "Masalahnya ada di sendok sup!"

Ibu Rupa menoleh, matanya menyipit. "Sendok? Omong kosong apa ini, Koko? Itu hanya properti `utensil` standar untuk elemen `sup` tipe `inline-block`!"

"Tapi lihat!" Koko bersikeras. "Sendoknya menyiarkan... CSS jahat!"

Ibu Rupa mendekati panci sup, mengamati sendok yang bergetar dan memancarkan kode aneh itu. Wajahnya pucat pasi. "Astaga... tidak mungkin! Ini... ini sendok yang sama yang dulu pernah tidak sengaja terjatuh ke dalam prototipe Mesin Pembuat Tata Letak Otomatis yang gagal total tahun lalu! Kami kira sudah kami nonaktifkan *transmitter*-nya!"

Ternyata, sendok itu bukan sekadar sendok bengkok. Itu adalah artefak dari eksperimen teknologi kantin yang ambisius namun berbahaya, sebuah perangkat yang dirancang untuk menerapkan gaya CSS secara nirkabel ke molekul makanan. Dan ketika seseorang (kemungkinan besar Pak Blok saat mencoba mengaduk sup dengan terlalu bersemangat) membengkokkannya lagi pagi ini, ia secara tidak sengaja mengaktifkan kembali *transmitter* internalnya, menyiarkan *stylesheet* rusak yang tersimpan di memorinya.

Semua fokus pada ayam goreng yang aneh atau es teh yang berubah bentuk hanyalah pengalihan perhatian. Sumber kekacauan yang sebenarnya telah tersembunyi di depan mata, sebuah sendok sup yang tampak sepele.

## Menerapkan Patch Darurat (Dengan Selotip dan Keberanian)

"Kita harus menonaktifkannya!" seru Ibu Rupa panik. "Pak Blok! Terapkan `display: none;` pada sendok itu!"

Pak Blok mencoba meraih sendok, tetapi tangannya seperti ditolak oleh medan gaya tak terlihat (`pointer-events: none;` mungkin?). Sendok itu bergetar semakin kencang, dan kini nasi di piring Koko mulai berkedip antara `visibility: visible;` dan `visibility: hidden;`.

"Tidak bisa!" kata Ibu Rupa putus asa. "Dia punya `!important` di semua propertinya! Kita tidak bisa meng-override-nya!"

Koko melihat sekeliling dengan panik. Dia butuh cara untuk menghentikan transmisi. Matanya tertuju pada gulungan selotip coklat besar di meja kasir yang biasanya digunakan untuk menempel pengumuman `404 Menu Not Found`. Sebuah ide gila terlintas.

Dia berlari ke kasir, menyambar selotip, dan kembali ke panci sup. Mengabaikan protes Ibu Rupa ("Jangan sentuh artefak itu! Bisa menyebabkan *rendering loop* tak terbatas!"), Koko mengambil napas dalam-dalam dan membungkus kepala sendok yang bergetar itu dengan beberapa lapis selotip coklat. Untuk tindakan terakhir, dia merobek selembar kertas tisu, menulis `!important { display: none; }` dengan spidol merah yang ditemukannya di saku, dan menempelkannya di atas selotip.

Hening.

Getaran sendok berhenti. Cahaya anehnya meredup. Pesan error CSS di permukaannya menghilang.

Perlahan, kantin kembali normal. Ayam goreng Koko mendarat dengan bunyi 'pluk' lembut di atas nasi. Es teh kembali ke bentuk gelasnya. Kentang goreng berhenti menari. Warna-warna kembali seperti semula. Kekacauan CSS telah ditambal, secara harfiah, dengan selotip dan deklarasi `!important` darurat.

Ibu Rupa menatap Koko, lalu ke sendok yang terbungkus selotip, lalu kembali ke Koko. Ada campuran antara kelegaan dan ketidakpercayaan di wajahnya. "Kamu... kamu baru saja... melakukan *hot-patch* pada *hardware* dengan selotip?"

Pak Blok mengeluarkan dengusan panjang yang terdengar hampir seperti pujian.

## Kembali ke Alur Normal (Yang Tetap Aneh)

Mbak Tinah, yang tampak tidak terpengaruh oleh seluruh kejadian itu seolah-olah ayam melayang adalah kejadian sehari-hari, melanjutkan menata piring Koko seolah tidak terjadi apa-apa. Dia menambahkan Tumis Buncis (`float: left;`) dan Acar Kuning (`margin-left: 5px;`), lalu menyerahkan piring itu pada Koko.

"Nasi Rames, Ayam Goreng, Telur Balado," katanya datar. "Total `padding` 15 piksel. Silakan ke kasir, `<div>` berikutnya."

Koko mengambil piringnya, yang sekarang tampak sangat normal, meskipun konsep 'normal' di kantin ini sudah sangat relatif. Dia membayar di kasir (yang menggunakan sistem `checkout` berbasis *grid* yang rumit) dan mencari tempat duduk di area `#main-content`.

Dia duduk sendirian di sudut, akhirnya bisa menikmati Nasi Ramesnya. Ayam gorengnya tidak lagi melayang, telur baladonya tetap pada posisinya, dan nasinya tidak berkedip. Rasanya... lumayan. Seperti Nasi Rames pada umumnya.

Dia memandang ke seberang kantin. Ibu Rupa sedang dengan hati-hati mengangkat sendok berselotip itu menggunakan penjepit panjang, membawanya pergi seolah itu adalah limbah nuklir. Pak Blok kembali berpatroli di antrean, memastikan `flow` tetap terjaga. Siswa lain makan dengan tenang, seolah insiden kekacauan CSS global barusan hanyalah mimpi buruk kolektif yang disebabkan oleh MSG berlebih.

Koko mengunyah ayamnya. Dia masih tidak sepenuhnya yakin apa yang baru saja terjadi. Apakah sendok itu benar-benar menyiarkan CSS jahat? Apakah selotipnya benar-benar berhasil? Atau apakah ini semua hanya halusinasi massal yang dipicu oleh bau semur jengkol dan pembersih lantai pinus? Dia mungkin tidak akan pernah tahu pasti.

Yang dia tahu hanyalah dia lapar, Nasi Rames ini cukup enak, dan besok dia mungkin akan mencoba Gado-gado, asalkan `layout`-nya tidak memerlukan `flexbox` yang terlalu rumit. Dia mengeluarkan ponselnya, membuka catatan. *Pengingat: Bawa selotip sendiri besok. Jaga-jaga kalau ada update `stylesheet` lagi.*

Di papan menu digital, sebuah notifikasi kecil muncul di sudut bawah: `System Update Complete. Cache Cleared. Applying new style rules for Friday...`

Koko menghela napas. Setidaknya hari ini dia berhasil makan siang.

---
**Illustration:** "An absurdly chaotic school canteen scene. In the center, a chicken drumstick floats mysteriously two inches above a plate of rice held by a bewildered Indonesian student (Koko). Nearby, a stern-looking woman in a tight bun shaped like curly braces (Ibu Rupa) frantically gestures at a large, stoic man (Pak Blok). Other food items exhibit CSS errors: French fries are horizontally spread out, a glass of iced tea has morphed into a sphere spilling liquid, and a ladle in a pot of glowing orange carrot soup is wrapped haphazardly in brown packing tape with a tissue paper note stuck on it reading '!important { display: none; }' in red marker. The overall style is humorous and slightly surreal."