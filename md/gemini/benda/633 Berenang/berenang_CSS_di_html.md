# Deklarasi Gaya Apung Kolam Tirta Gemetar

## Spesifikasi Awal dan Masalah Render Tubuh

Barnaby Kleptoputri memandang permukaan Kolam Renang Umum Tirta Gemetar dengan kerutan di dahi yang biasanya hanya muncul ketika ia menemukan sebuah div bersarang tanpa penutup yang benar atau properti `z-index` yang berperilaku seperti remaja pemberontak. Bagi Barnaby, dunia adalah sebuah dokumen HTML raksasa yang buruk pengkodeannya, dan berenang adalah upaya sia-sia untuk menerapkan `float: left;` pada elemen tubuh yang keras kepala menolak untuk patuh.

Hari itu, ia bertekad. Gaya dada-nya, menurut analisis pribadinya yang cermat semalam suntuk (dibantu oleh tiga cangkir kopi instan dan diagram alir yang digambar di belakang tagihan listrik), memiliki `padding` yang tidak konsisten dan `margin` yang terlalu lebar saat mendekati tepi kolam (`#pool-edge-selector`). Ini jelas tidak efisien dan, yang lebih penting, tidak *elegan* secara visual.

"Ini harus diperbaiki," gumamnya, sambil mengencangkan kacamata renangnya yang aneh. Kacamata itu adalah prototipe gagal dari proyek sampingannya: sebuah *Heads-Up Display* yang seharusnya menampilkan *Computed Styles* dari objek dunia nyata. Sayangnya, sejauh ini ia hanya berhasil membuatnya menampilkan suhu air dengan akurasi plus-minus lima belas derajat dan sesekali menampilkan pesan error "SyntaxError: Unexpected token 'Bebek Karet'". Di dekat tombol pengaturnya, ada sebuah stiker kecil bergambar flamingo merah muda yang tampak tidak pada tempatnya.

Ia menceburkan diri ke air yang, menurut kacamatanya, bersuhu "Biru Kehijauan Agak Dingin?". Air itu terasa... biasa saja. Terlalu biasa. Seperti halaman web tanpa CSS sama sekali. Hambar. Tidak terstruktur.

## Interaksi dengan Stylesheet Eksternal yang Berisik

"Gerakan kakimu itu seperti properti `border-radius` yang diterapkan pada elemen `<div>` persegi panjang! Tidak natural! Butuh `transition: ease-in-out 0.5s;`!"

Suara itu datang dari tepi kolam. Seorang wanita paruh baya dengan peluit menggantung di leher dan ekspresi wajah yang menunjukkan bahwa ia telah melihat terlalu banyak gaya bebas yang menyerupai upaya putus asa seekor kucing tenggelam sedang menunjuk ke arah Barnaby. Ini adalah Agnes Piranhawati, instruktur renang residen Kolam Tirta Gemetar, yang baru-baru ini menyelesaikan kursus online "Menjadi Web Developer Handal dalam 6 Minggu (atau Lebih, Tergantung Koneksi Internet Anda)".

Barnaby, yang biasanya mengabaikan input eksternal kecuali berupa *pull request* yang ditulis dengan baik, mendongak. "Maaf, apa Anda baru saja mengatakan `border-radius`?"

"Tentu saja! Kakimu kaku! `flex-direction: column;` padahal seharusnya lebih `row wrap`! Dan tanganmu itu, `position: absolute;` sekali! Coba pakai `relative` dengan `top: 5px;` sedikit!" Agnes meniup peluitnya. Suaranya melengking seperti modem dial-up yang sedang berkonflik eksistensial.

Barnaby ternganga. "Anda... Anda mengerti CSS?"

"Mengerti? Nak," Agnes menyeringai, memperlihatkan gigi yang sedikit terlalu putih untuk usianya, "Saya *bernafas* dengan CSS. Bagaimana lagi cara menjelaskan konsep daya apung kalau bukan dengan `float`? Atau koordinasi gerakan kalau bukan `display: flex; justify-content: space-between;`?"

Ini adalah momen pencerahan bagi Barnaby. Mungkin, hanya mungkin, masalahnya bukan pada *elemen* tubuhnya, tetapi pada *stylesheet* yang ia terapkan. Ia berenang ke tepi. "Ajari saya, Master!"

Agnes menatapnya curiga. "Bayar dulu. Per sesi. Ada diskon kalau ambil paket `bundle.js` – maksud saya, paket bulanan."

## Debugging Riak dan Konflik Validator Lokal

Sesi dimulai. Agnes meneriakkan instruksi yang terdengar seperti campuran antara perintah militer dan dokumentasi Mozilla Developer Network.

"Oke, `body { overflow: hidden; }` dulu! Tahan napas! Sekarang, `kayuh-tangan { animation: spin 3s linear infinite; }` – tidak, tidak, terlalu cepat! Kurangi `duration`! Dan kakimu itu! `transform: scale(0.8);` sedikit saat menendang!"

Barnaby berusaha keras menerjemahkan metafora itu menjadi gerakan fisik. Anehnya, itu mulai masuk akal. Gaya dadanya mulai terasa lebih... terstruktur. `Padding` antar gerakan terasa lebih konsisten.

Namun, muncul masalah baru. Saat Barnaby mencoba menerapkan `float: right;` untuk berbelok, ia hampir bertabrakan dengan seorang bapak tua yang sedang mengambang santai menggunakan ban dalam truk.

"Hei! Jaga `margin`-mu, Nak!" teriak bapak itu.

"Maaf, Pak! `clear: both;` saya agak lambat merespons!" balas Barnaby.

Di sudut lain, dua remaja putri sedang mencoba gaya kupu-kupu yang lebih mirip `animation: glitchy- flapping 0.2s infinite alternate;`. Air di sekitar mereka tampak beriak dengan cara yang aneh, hampir seperti artefak kompresi JPEG.

Pada saat itulah Pak Tejo, penjaga kolam veteran dengan tatapan mata yang bisa membekukan lahar panas dan kumis yang menentang hukum gravitasi, berjalan mendekat. Di tangannya ada buku peraturan kolam setebal kamus dan sebuah catatan kecil yang ia sembunyikan di sakunya, bertuliskan "Pupuk Organik Cair Super Ajaib – Diskon Beli 2 Gratis 1".

"Ada apa ini ribut-ribut?" tanya Pak Tejo, suaranya serak seperti amplas. "Kalian ini mengganggu `rendering` ketenangan kolam! Ikuti aturan `default browser`! Dilarang menggunakan `!important` pada gaya renang!"

Agnes memutar bola matanya. "Pak Tejo, ini bukan soal `!important`. Ini soal `specificity`. Gaya renang anak ini tadinya seperti tabel bersarang dari era Geocities. Saya hanya mencoba membuatnya lebih `semantic`."

"Saya tidak peduli `semantic` atau `syntactic`!" bentak Pak Tejo. "Di kolam saya, semua elemen harus `display: block;` dan berenang lurus! Tidak ada `inline-flex` atau `grid` aneh-aneh! Dan kau," ia menunjuk Barnaby, "Kacamata apa itu? Terlalu mencolok! Melanggar `aesthetic guidelines` paragraf 7, sub-bagian C!"

Barnaby merasa terpojok. Ini adalah pertarungan klasik: developer versus klien (atau dalam hal ini, validator W3C lokal yang terlalu kaku).

## Ketika Properti Air Menjadi Sticky

Sementara perdebatan tentang validitas penggunaan `pseudo-elements` dalam gaya punggung memanas, sesuatu yang aneh mulai terjadi pada air kolam. Awalnya halus. Warna air yang biasanya biru cerah mulai memudar menjadi semburat kehijauan yang tidak sehat, seperti warna `background` yang salah kode hex-nya.

"Hmm," gumam Agnes, menyipitkan mata. "Ini seperti `opacity: 0.8;` diterapkan pada `#water-element`."

Kemudian, air mulai terasa lebih kental. Gerakan Barnaby menjadi lebih sulit, seolah-olah `viscosity` properti CSS (yang tentu saja tidak ada, tapi narator merasa perlu menggambarkannya demikian demi efek dramatis) telah diubah menjadi `sticky`. Beberapa perenang lain mulai mengeluh.

"Airnya lengket!" seru seorang ibu muda yang mencoba mengajari anaknya mengapung. Anaknya kini menempel di permukaan seperti stiker.

"Ini... ini tidak benar," kata Barnaby, memeriksa kacamatanya. Layar kecil itu sekarang berkedip-kedip menampilkan: `Warning: Global variable 'water_consistency' modified unexpectedly. Possible !important override from unknown source.`

Fokus Barnaby dan Agnes, yang tadinya tertuju pada perdebatan gaya renang dan aturan kolam, kini beralih ke fenomena aneh ini. Pak Tejo tampak semakin panik, tetapi berusaha menyembunyikannya di balik kumisnya yang gagah. Ia diam-diam merogoh sakunya, menggenggam catatan pupuk itu lebih erat.

"Ini pasti `bug` di *rendering engine* kolam!" seru Barnaby. "Mungkin ada *script* jahat yang berjalan di latar belakang?"

Agnes menggeleng. "Tidak. Ini terasa lebih seperti... properti inheren yang diubah paksa. Seperti ada yang menambahkan *inline style* langsung ke elemen `<kolam>`." Ia menatap tajam ke arah Pak Tejo.

Pak Tejo terbatuk. "Omong kosong! Mungkin filternya kotor. Atau... atau bulan purnama? Saya akan periksa pompa." Ia bergegas pergi ke ruang mesin, sedikit terlalu cepat untuk ukuran orang yang hanya ingin memeriksa pompa.

## Resolusi Melalui Selector yang Tepat (dan Sedikit Kebetulan)

Air semakin aneh. Kini muncul pola-pola kotak kecil di permukaan, seperti gambar yang belum selesai di-render. Beberapa bebek karet yang mengapung mulai bergerak tersentak-sentak, seolah terjebak dalam *infinite loop* animasi yang rusak. Kekacauan kecil terjadi. Orang-orang mencoba keluar dari kolam yang kini terasa seperti lem.

"Kita harus melakukan sesuatu!" kata Agnes. "Bagaimana cara men-`debug` ini?"

Barnaby berpikir keras. Kacamata renangnya tiba-tiba berbunyi bip keras dan menampilkan pesan baru: `Error 418: I'm a teapot. Also, Flamingo protocol activated.`

"Flamingo protocol?" tanya Barnaby bingung. Ia tanpa sadar menyentuh stiker flamingo di kacamatanya. Tiba-tiba, layar kacamatanya menampilkan serangkaian kode aneh yang tampak seperti... resep pupuk cair?

```css
/* SUPER AJAIB ORGANIK BOOSTER - CONFIDENTIAL */
#water-element {
  nutrient-level: 9000 !important; /* Untuk pertumbuhan alga maksimal */
  viscosity: 'molasses' !important; /* Agar nutrisi menempel */
  color: #ADFF2F !important; /* GreenYellow, warna kesukaan istri */
  texture: url('bumpy_algae.png') repeat !important; /* Efek visual tambahan */
}
```

"Ya Tuhan!" seru Barnaby. "Ini bukan `bug`! Ini *fitur* yang tidak terdokumentasi! Seseorang... seseorang mencoba mengubah kolam ini menjadi lahan alga super subur menggunakan sintaks mirip CSS!"

Agnes menunjuk ke arah ruang mesin, tempat Pak Tejo terlihat sedang menuangkan cairan hijau kental dari jeriken berlabel "RAHASIA KEBUN JUARA" ke dalam salah satu pipa filter.

"Pak Tejo!" teriak Agnes. "Anda mencoba mengubah kolam renang menjadi pertanian alga pribadi dengan pupuk diskonan?!"

Pak Tejo membeku. "Eh... ini... untuk meningkatkan kadar klorin secara organik?"

"Klorin organik tidak membuat air jadi lengket dan berpola kotak-kotak, Pak!" bentak Barnaby. "Anda menggunakan `!important` secara berlebihan! Ini melanggar semua *best practices*!"

Situasi harus diselamatkan. Barnaby, dengan pemahaman barunya tentang "kode" yang berjalan, mencoba mencari cara untuk menimpanya. "Kita butuh *selector* yang lebih spesifik! Atau... atau kita bisa memicu *event listener* lain!"

Ia teringat fungsi aneh kacamatanya. "Agnes! Coba lakukan gaya kupu-kupu paling `glitchy` yang Anda bisa! Mungkin itu bisa memicu `fallback mechanism`!"

Agnes, tanpa bertanya lebih lanjut (karena situasi sudah terlalu absurd untuk dipertanyakan), melompat ke air lengket itu dan mulai melakukan gaya kupu-kupu yang gerakannya patah-patah dan tidak sinkron, persis seperti yang dilakukan dua remaja tadi. Air di sekitarnya mulai berkedip-kedip liar.

Kacamata Barnaby berbunyi lagi. `Event 'erraticButterflyStroke' detected. Executing safety override: reset_pool_defaults.css`.

Perlahan tapi pasti, air mulai kembali normal. Warna hijaunya memudar, kekentalannya berkurang, pola kotak-kotak menghilang. Para perenang yang menempel mulai bisa bergerak lagi. Bebek karet kembali mengapung dengan tenang.

Pak Tejo berdiri terpaku, jeriken pupuknya terjatuh. Ia dikalahkan oleh kombinasi CSS yang buruk, kacamata renang prototipe yang gagal, dan gaya kupu-kupu yang sengaja dibuat jelek.

Barnaby naik dari kolam, gaya renangnya mungkin belum sempurna, tetapi setidaknya ia berhasil men-`debug` sebuah kolam renang. Agnes menepuk punggungnya. "Kerja bagus, Nak. `Specificity` dan `event handling`-mu lumayan."

Pak Tejo hanya bisa menatap nanar ke arah kolamnya yang kembali normal, mimpinya tentang panen alga organik super pupus sudah. Mungkin ia akan mencoba peruntungan dengan bonsai lain kali. Barnaby, sementara itu, sudah memikirkan revisi berikutnya untuk kacamatanya: menambahkan fitur `linting` untuk mendeteksi penggunaan pupuk ilegal di fasilitas publik. Dunia, bagaimanapun, masih merupakan dokumen HTML yang butuh banyak perbaikan.

---
**Illustration:** "A chaotic swimming pool scene. The water is slightly green and has faint, glitchy square patterns on the surface. In the center, a middle-aged woman (Agnes) is doing an exaggeratedly awkward butterfly stroke. At the pool edge, a nerdy man (Barnaby) wearing strange, bulky swimming goggles with a small flamingo sticker is pointing excitedly at the water. Nearby, an old pool attendant (Pak Tejo) with a large mustache looks defeated, standing next to a tipped-over jerrycan labeled 'GARDEN SECRET' leaking green goo. Other swimmers look confused and stuck in the sticky water. The style should be comical and slightly surreal."