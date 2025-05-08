# Antrean Div Paling Fleksibel

## Kedatangan yang Agak Mengambang

Bambang menatap antrean itu. Lalu ia menatap formulir perpanjangan kartu perpustakaan di tangannya. Lalu kembali ke antrean. Formulir itu tampak sederhana, hanya butuh nama, alamat, dan pernyataan di bawah sumpah bahwa ia tidak akan menggunakan buku resep masakan sebagai tatakan gelas lagi. Antrean di depannya, bagaimanapun, tampak seperti sesuatu yang dirancang oleh komite yang mabuk berat setelah tiga hari mempelajari manual Vogon yang bocor—bukan, bukan Vogon, tentu saja tidak—manual... katakanlah, manual Birokrasi Tata Ruang Antar Departemen yang sangat, sangat tebal dan membosankan.

Orang-orang tidak hanya berdiri. Beberapa tampak sedikit transparan di bagian tepi, seolah-olah properti `opacity` mereka disetel ke 0.8. Yang lain memiliki warna baju yang berkedip-kedip aneh setiap kali ada yang terlalu dekat, mungkin semacam `:hover` state yang diterapkan secara paksa pada tekstil katun. Seorang pria di depan bahkan tampak memiliki `margin-bottom` yang luar biasa besar, menciptakan ruang kosong selebar satu meter di belakangnya, yang tentu saja tidak berani dilangahi siapa pun karena takut melanggar *layout*.

"Luar biasa, bukan?" sebuah suara berbisik di samping Bambang. Itu Pak Joko, seorang pria dengan kumis yang tampaknya memiliki properti `z-index` lebih tinggi dari alisnya. "Ini adalah implementasi terbaru dari Mandat Penataan Elemen Publik No. 734/Bagian IV/Ayat c. Semuanya diatur oleh CSS."

"CSS?" Bambang mengerutkan kening. "Maksud Anda... seperti di website?"

"Tepat!" seru Pak Joko, tampak bangga seolah baru saja menjelaskan teori relativitas menggunakan boneka kaus kaki. "Setiap warga negara dianggap sebagai elemen `<div>` dalam struktur `<body>` pelayanan publik. Antrean ini, secara spesifik, adalah sebuah `flex container` dengan `flex-direction: column`. Sangat efisien."

Bambang menunjuk seorang wanita yang tampaknya terjebak dalam posisi `position: absolute;` di sudut ruangan, sedikit melayang di atas lantai. "Apakah itu juga efisien?"

Pak Joko melirik sekilas. "Ah, itu. Kasus klasik. Dia mungkin lupa menyetel `relative` pada *parent container*-nya pagi ini. Atau mungkin dia mencoba trik `transform: translateZ(-1px);` untuk memotong antrean dan gagal total. Pemula."

## Investigasi Gaya dan Struktur

Proses maju dalam antrean ini lebih mirip debug daripada sekadar menunggu. Setiap beberapa menit, seorang petugas berseragam abu-abu kusam—yang mungkin memiliki `background-color: #ccc;` dan `border-radius: 0px;`—akan muncul entah dari mana (mungkin dari `display: none;` menjadi `display: block;`), memegang tablet yang anehnya tebal. Petugas itu, Ibu Siti, akan mengetuk-ngetuk layar, bergumam tentang `selector specificity` dan `cascading errors`, lalu salah satu orang di antrean akan tiba-tiba tersentak, berubah warna, atau bahkan sedikit menyusut (efek `scale(0.95) on validation error`, mungkin?).

Bambang mencoba bertanya kepada Ibu Siti ketika gilirannya mendekat, atau setidaknya ketika zona `padding` di depannya menyusut. "Permisi, Bu, saya hanya ingin memperpanjang kartu perpustakaan."

Ibu Siti menatapnya dari atas kacamatanya (`border: 1px solid black;`), matanya menyipit seolah mencoba memvalidasi *markup* Bambang. "ID Elemen Anda?"

"Uh... Bambang?"

"Bukan nama *class* atau *ID* Anda dalam DOM Layanan Publik?" desaknya.

"Saya... saya tidak yakin punya," jawab Bambang.

Ibu Siti mendesah, suara yang terdengar seperti *error log* yang dicetak di kertas dot matrix. "Kalau begitu Anda harus mengajukan Formulir Permintaan Penugasan ID Unik 12B, yang antreannya ada di gedung seberang, Lantai `calc(100vh - 50px)`."

"Tapi... saya hanya perlu stempel!" protes Bambang, mengacungkan formulirnya.

"Semua elemen harus memiliki *identifier* yang valid sebelum propertinya dapat dimodifikasi!" tegas Ibu Siti. "Itu aturan dasar *styling*! Bagaimana kami bisa menerapkan `:visited` *pseudo-class* pada status perpustakaan Anda jika Anda bahkan tidak terdefinisi?"

Di tengah keputusasaan yang mulai terasa seperti `overflow: hidden;` pada otaknya, Bambang melihat sesuatu yang aneh. Di lantai, dekat kaki seorang pria yang tampaknya memiliki `box-shadow` yang sangat dramatis, tergeletak secarik kertas kumal. Bambang, dengan gerakan yang ia harap terlihat seperti `transition: all 0.3s ease-in-out;`, membungkuk dan mengambilnya.

Kertas itu berisi coretan kode. Tampaknya bagian dari *stylesheet* yang lebih besar. Sebagian besar tidak terbaca, tetapi satu baris menonjol:

```css
.antrean-utama > div.warga-negara {
  padding-bottom: 1000px !important; /* HARUSNYA 10px? - Koreksi Segera! */
  /* margin-left: auto; */ /* Dibatalkan oleh Komite Tata Letak */
  /* background: linear-gradient(to bottom, #eee, #ccc); */ /* Terlalu boros sumber daya */
}

```

"Seribu piksel?" gumam Bambang. "Padding seribu piksel di bawah setiap orang?"

"Ah, ya," sahut Pak Joko, yang entah bagaimana sudah berada di sampingnya lagi, mungkin menggunakan `position: sticky;`. "Itu untuk memastikan *proper whitespace* dan *visual hierarchy*. Sangat penting dalam desain antrean modern."

"Tapi ini bukan website!" seru Bambang. "Ini... ini ruang fisik! Seribu piksel dalam skala ini mungkin setara dengan... lima meter! Itu sebabnya antrean ini sampai ke ujung jalan dan kembali lagi tiga kali!"

## Resolusi Render Ulang

Pak Joko tampak bingung, seolah konsep ruang fisik adalah *framework* JavaScript baru yang belum ia pelajari. "Tapi... tapi CSS bilang begitu. Dengan `!important` pula. Kita tidak bisa melawan `!important`."

Bambang merasa pusing. Seluruh absurditas situasi ini—antrean yang diatur oleh kode web, orang-orang yang diperlakukan seperti elemen HTML, petugas yang lebih peduli pada *selector* daripada stempel—memuncak dalam satu kesadaran sederhana: ini semua karena salah ketik. Kesalahan ketik yang diperparah oleh aturan birokrasi yang kaku (`!important`).

Dengan keberanian yang didorong oleh keputusasaan dan keinginan kuat untuk membaca buku resep (bukan untuk tatakan), Bambang berjalan—atau lebih tepatnya, melakukan `transform: translateX(50px);`—ke arah Ibu Siti, mengabaikan protes Pak Joko tentang mengganggu *element flow*.

"Bu Siti," kata Bambang, menyodorkan kertas kumal itu. "Lihat ini. `padding-bottom: 1000px !important;`. Dan ada catatan 'HARUSNYA 10px?' di sebelahnya."

Ibu Siti mengambil kertas itu. Matanya menyipit lagi, kali ini seperti *linter* yang menemukan *syntax error*. Dia mengeluarkan tabletnya, mengetik dengan kecepatan yang mengkhawatirkan. Layar tablet berkedip-kedip dengan kode.

"Hmm," gumamnya. "Referensi silang dengan *Master Stylesheet* v.7.2 Revision 9... Ya Tuhan... Komentar dari Auditor Junior Tertanggal Tiga Tahun Lalu... Diabaikan karena Prioritas Tiket Rendah..."

Dia menekan sebuah tombol besar berwarna merah di layar tabletnya yang bertuliskan "FORCE RE-RENDER (USE WITH EXTREME CAUTION)".

Sesaat tidak terjadi apa-apa. Lalu, terdengar suara gemuruh rendah, seperti *browser cache* yang sedang dibersihkan secara paksa. Seluruh antrean bergetar. Orang-orang yang tadinya memiliki `margin` atau `padding` aneh tiba-tiba tersentak mendekat satu sama lain. Wanita yang melayang di sudut mendarat dengan bunyi 'Buk' pelan (`position: static;` diberlakukan kembali). Ruang kosong menyusut drastis. Dalam waktu kurang dari sepuluh detik, antrean yang tadinya mengular tiga kali di luar gedung kini hanya memenuhi separuh ruangan.

Pak Joko menatap sekeliling dengan mulut ternganga. "Luar biasa! Optimalisasi *layout* yang brilian! Saya selalu bilang kita butuh *refactoring*."

Ibu Siti menatap Bambang, kali ini dengan ekspresi yang hampir... manusiawi? Atau mungkin hanya `border-color: green;` yang menandakan validasi sukses. "Anda... Anda menemukan *bug* kritis ini?"

"Saya hanya ingin perpanjang kartu perpustakaan," kata Bambang lelah.

Ibu Siti mengambil formulir Bambang, mencapnya dengan bunyi keras tanpa melihatnya. "Sudah. Sekarang, jika Anda permisi, saya harus mengajukan laporan insiden *Critical Layout Failure* dan mungkin... mungkin mengusulkan Anda untuk Penghargaan Warga Negara Paling Jeli dalam Penemuan *Typo* Birokrasi."

Bambang hanya mengangguk, mengambil formulirnya, dan berjalan keluar dari gedung itu secepat mungkin, memastikan properti `display`-nya tetap `block` dan tidak ada `transition` aneh yang membuatnya menghilang sebelum mencapai pintu keluar. Di luar, dunia tampak normal. Tidak ada `padding` aneh, tidak ada `:hover` state pada pejalan kaki. Tapi Bambang tahu, di suatu tempat di jantung kota, kode masih berjalan, dan mungkin saja besok pagi, halte bus akan memutuskan untuk menerapkan `border-radius: 50%;` pada semua penunggunya. Ia bergidik.

---
**Illustration:** "A ridiculously long queue of people inside a drab government office. Some people are slightly transparent, one man's shirt flickers colors when someone gets near him, another levitates slightly in a corner (`position: absolute`). A stern-looking female official (`Ibu Siti`) consults a thick tablet, while a man with an overly prominent mustache (`Pak Joko`) explains something nonsensically to the bewildered protagonist (`Bambang`) who holds a library card form and a crumpled piece of paper with CSS code showing `padding-bottom: 1000px !important;`. The overall style should be absurdist cartoonish realism."