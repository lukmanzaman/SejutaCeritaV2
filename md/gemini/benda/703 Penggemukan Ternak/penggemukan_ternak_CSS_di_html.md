# Kode Kerbau dan Rumput Responsif

Di Desa Rengginang Rebus, sebuah tempat yang namanya saja sudah mengundang pertanyaan filosofis tentang tekstur dan metode memasak, hiduplah seorang peternak bernama Pak Bengkok. Bukan karena fisiknya bengkok, tapi karena logikanya seringkali mengambil jalan memutar yang paling tidak efisien namun entah bagaimana selalu sampai tujuan, seperti mencoba menggaruk punggung dengan siku kaki. Pak Bengkok memelihara beberapa ekor sapi jenis 'Sapi Perah Digital' (nama lokal, tidak ada hubungannya dengan teknologi, hanya karena coraknya mengingatkan pada motherboard rusak) dan sekawanan ayam 'Kampung Ketik Ulang' (karena kebiasaan mereka mematuk tanah seolah sedang mengetik naskah penting). Suatu hari, keponakannya yang baru lulus kursus kilat 'Web Design untuk Pemula dan Mereka yang Terpaksa' datang berkunjung dan, dalam upaya terlihat berguna, membuatkan sebuah situs web sederhana untuk 'Usaha Ternak Maju Mundur Pak Bengkok'. Situs itu berisi foto-foto ternak, sedikit deskripsi puitis tentang keindahan pupuk kandang di pagi hari, dan sebuah halaman kontak yang tidak pernah dihubungi siapa pun kecuali bot spam dari Nigeria yang menawarkan warisan tak terduga. Yang tidak disadari Pak Bengkok, keponakannya, dalam ketergesaannya untuk kembali bermain gim daring, secara tidak sengaja menautkan *file* CSS (Cascading Style Sheets) situs web tersebut ke sistem manajemen pakan otomatis eksperimental yang baru dipasang Pak Bengkok – sebuah sistem yang dibelinya dari penjual keliling yang meyakinkannya bahwa alat itu bisa membuat rumput tumbuh lebih cepat hanya dengan membisikkan kata-kata motivasi.

## ## Margin Otomatis dan Pusat Gravitasi Sapi

Seminggu setelah situs web itu 'mengudara' (sebuah istilah yang dianggap Pak Bengkok terlalu harfiah untuk sesuatu yang hanya ada di layar), keanehan mulai terjadi. Sapi kesayangannya, bernama Kliwon (karena lahir tepat saat mati lampu di malam Kliwon), yang biasanya suka merumput di sudut kandang dekat pohon nangka, tiba-tiba mulai berdiri tepat di tengah-tengah lapangan penggembalaan. Setiap hari, tanpa gagal, Kliwon akan mengambil posisi persis di pusat geometris lapangan, memandang lurus ke depan dengan ekspresi filsuf sapi yang sedang merenungkan makna selulosa.

Pak Bengkok awalnya mengira Kliwon sedang tidak enak badan atau mungkin terpengaruh medan magnet lokal yang konon bisa membuat kompas berputar seperti gasing mabuk. Namun, ketika ia mencoba memindahkan Kliwon secara paksa, sapi itu akan melawan dengan lembut namun tegas, dan begitu dilepaskan, ia akan kembali berjalan perlahan ke titik tengah, seolah ditarik oleh gaya tak kasat mata.

"Ada apa denganmu, Kliwon?" tanya Pak Bengkok, sambil menggaruk kepalanya yang tidak gatal. "Kau seperti elemen `<div>` yang diberi `margin: auto;`." Ucapan itu keluar begitu saja, sisa-sisa penjelasan keponakannya tentang 'membuat gambar rata tengah' yang samar-samar diingatnya.

Anehnya, setelah mengucapkan itu, Kliwon tampak mengangguk pelan.

Di saat yang sama, keponakannya di kota, iseng memperbarui situs web Pak Bengkok. Ia mengubah gaya untuk gambar sapi Kliwon di galeri. Tadinya ia hanya ingin menambahkan sedikit bayangan agar terlihat lebih 'profesional'.

```css
.sapi-kliwon {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width: 50%; /* Sedikit lebih kecil biar proporsional */
  box-shadow: 5px 5px 15px rgba(0,0,0,0.3); /* Bayangan halus */
}
```

Kembali di desa, Kliwon tiba-tiba terlihat sedikit 'menyusut' ukurannya (relatif terhadap lapangan) dan sebuah bayangan tipis namun jelas muncul di tanah di sekeliling kakinya, meskipun matahari sedang terik dan tidak ada awan sama sekali. Bayangan itu tetap ada bahkan ketika Kliwon bergerak sedikit untuk mengunyah rumput. Pak Bengkok mengucek matanya. "Ini pasti ilusi optik," gumamnya. "Atau mungkin rumput ini mengandung zat halusinogen ringan."

## ## Padding dan Penambahan Bobot Misterius

Tak puas hanya dengan sapi yang berdiri di tengah lapangan dengan bayangan permanen, Pak Bengkok mulai curiga bahwa situs web itu mungkin memiliki pengaruh lebih. Ia ingat keponakannya pernah berkata, "Ini *stylesheet*, Paman. Seperti baju untuk elemen HTML. Bisa bikin gemuk, kurus, berwarna-warni."

"Gemuk?" pikir Pak Bengkok. Matanya berbinar. Penggemukan ternak adalah tujuan utamanya. Bagaimana jika... bagaimana jika CSS bisa diterapkan secara harfiah?

Dengan bantuan buku manual komputer bekas yang dibelinya seharga dua ikat kangkung, Pak Bengkok berhasil menemukan cara masuk ke panel editor situs webnya. Ia mencari *file* `style.css` dengan antusiasme seorang alkemis yang baru menemukan resep mengubah timah menjadi emas (atau setidaknya menjadi perunggu berkualitas lumayan).

Ia menemukan bagian kode untuk Kliwon. Dengan tangan gemetar, ia menambahkan satu baris properti:

```css
.sapi-kliwon {
  display: block;
  margin-left: auto;
  margin-right: auto;
  width: 50%;
  box-shadow: 5px 5px 15px rgba(0,0,0,0.3);
  padding: 50px; /* Tambahkan ruang di sekelilingnya! */
}
```

Ia menekan tombol 'Simpan' dengan napas tertahan. Di luar jendela, terdengar suara 'muuuu' yang agak teredam, seperti sapi yang tiba-tiba memakai jaket tebal. Pak Bengkok berlari ke lapangan.

Kliwon masih berdiri di tengah, namun kini tampak... lebih berisi. Bukan gemuk karena lemak, tapi seolah-olah ada lapisan udara tak terlihat setebal 50 piksel (atau satuan ukuran desa yang setara) di sekeliling tubuhnya. Ia terlihat lebih besar, lebih empuk, seperti bantal sofa raksasa berbentuk sapi. Ketika Pak Bengkok mencoba menyentuhnya, tangannya berhenti sekitar satu jengkal sebelum mencapai kulit Kliwon, terhalang oleh 'padding' tak kasat mata itu.

"Berhasil!" seru Pak Bengkok. "CSS benar-benar bisa menggemukkan ternak!"

Kabar tentang 'sapi bantalan udara' Pak Bengkok menyebar cepat di Desa Rengginang Rebus. Tetangganya, Mas Paijo, seorang peternak bebek yang selalu merasa bersaing dengan Pak Bengkok dalam segala hal (termasuk dalam hal jumlah lalat yang hinggap di teras rumah), datang untuk melihat sendiri.

"Apa rahasianya, Kang Bengkok?" tanya Mas Paijo curiga, matanya menyipit melihat Kliwon yang tampak gembul secara aneh. "Kau beri dia makan marshmallow?"

"Rahasia dapur perusahaan, Jo," jawab Pak Bengkok sambil tersenyum misterius, mengelus dagunya seolah sedang memikirkan properti `border-radius`.

## ## Float Left dan Kekacauan Ayam Kampung

Merasa di atas angin, Pak Bengkok memutuskan untuk bereksperimen lebih lanjut. Ia melihat ayam-ayam 'Kampung Ketik Ulang'-nya yang berkeliaran tak beraturan di halaman. "Terlalu acak," pikirnya. "Perlu sedikit struktur."

Ia kembali ke editor CSS-nya dan membuat *class* baru untuk ayam-ayamnya:

```css
.ayam-ketik-ulang {
  float: left; /* Biar rapi di sisi kiri! */
  margin-right: 10px; /* Jarak antar ayam */
  width: 80px; /* Ukuran standar ayam */
  height: auto;
}
```

Ia menerapkan *class* ini ke semua gambar ayam di situs webnya. Efeknya di dunia nyata sungguh seketika dan kacau.

Semua ayam Pak Bengkok tiba-tiba berhenti mematuk, kepala mereka terangkat serempak, lalu dengan gerakan sinkron yang mengerikan, mereka semua mulai berjalan beriringan menuju sisi kiri halaman rumahnya. Mereka berbaris rapi, menjaga jarak sekitar 10 'piksel desa' satu sama lain, membentuk kolom vertikal ayam yang memanjang dari teras depan hingga ke pagar bambu. Setiap kali ada ayam baru yang keluar dari kandang, ia akan langsung bergabung dengan barisan di sisi kiri. Halaman rumah Pak Bengkok yang tadinya penuh kehidupan kini menjadi kosong di bagian tengah dan kanan, dengan konsentrasi ayam yang padat dan membingungkan di sisi kiri.

"Waduh," gumam Pak Bengkok. "Kok jadi begini?"

Masalahnya tidak berhenti di situ. Properti `float: left;` tampaknya membuat ayam-ayam itu mengabaikan objek lain di jalan mereka. Seekor ayam menabrak pot bunga, membuatnya jatuh dan pecah. Ayam lain berjalan lurus melewati tempat makanannya sendiri, seolah-olah itu tidak ada. Mereka hanya fokus untuk tetap berada di 'kiri'. Bahkan ketika Bu Bengkok mencoba menyapu halaman, ayam-ayam itu hanya mengalir di sekitar sapu, seperti air mengelilingi batu, selalu kembali ke formasi kiri mereka.

"Ini tidak benar," keluh Bu Bengkok. "Halaman jadi susah dibersihkan. Ayam-ayam ini seperti elemen web yang tidak mau di-*clear*."

Pak Bengkok mencoba solusi cepat. Ia menambahkan properti `clear: both;` pada elemen `<div>` tak terlihat yang ia bayangkan ada di bawah barisan ayam itu. Hasilnya? Ayam-ayam itu berhenti total, membeku di tempat, menatap kosong ke depan, seolah menunggu *render* halaman selesai.

## ## Border-Radius dan Sapi Berbentuk Aneh

Sementara itu, Mas Paijo tidak tinggal diam. Merasa tersaingi oleh teknologi penggemukan Pak Bengkok, ia memutuskan untuk menggunakan 'senjata' webnya sendiri. Ia pernah mengikuti kursus singkat 'JavaScript untuk Efek Situs Norak' dan merasa inilah saatnya menggunakannya.

Ia memasang beberapa lampu kelap-kelip di kandang bebeknya dan sebuah papan skor digital kecil yang menampilkan berat badan bebek secara *real-time* (yang sebenarnya hanya angka acak yang di-*generate* oleh skrip sederhana). Ia juga menambahkan efek `<marquee>` pada spanduk di depan kandangnya yang bertuliskan "Bebek Paijo: Lebih Berat, Lebih Mengkilap!". Tulisannya berjalan bolak-balik dengan kecepatan yang membuat pusing.

Efeknya pada bebek-bebeknya? Mereka tampak lebih stres dan berputar-putar di kandang mengikuti arah tulisan `<marquee>`, beberapa bahkan mencoba meniru kedipan lampu dengan mata mereka. Berat badan mereka justru menurun.

Di sisi lain, Pak Bengkok, setelah berhasil mengatasi masalah `float` ayam (dengan menghapus properti itu sama sekali dan membiarkan mereka kembali ke kekacauan alami mereka), kini terobsesi dengan properti lain: `border-radius`.

"Bagaimana jika sapi bisa lebih... aerodinamis?" pikirnya, terinspirasi oleh bentuk telur ayam.

Ia kembali ke CSS-nya:

```css
.sapi-kliwon {
  /* Properti sebelumnya ... */
  padding: 50px;
  border: 5px solid brown; /* Tambah border biar jelas */
  border-radius: 50%; /* Bulat sempurna! */
}
```

Ia mengklik 'Simpan'. Di lapangan, Kliwon mengeluarkan suara 'muuuu' yang lebih mirip suara bola pantai kempes. Tubuhnya mulai berubah bentuk. Sudut-sudut tubuhnya melunak, kakinya tampak memendek dan menyatu dengan tubuh, dan perlahan tapi pasti, Kliwon berubah menjadi bola sapi raksasa berwarna coklat dengan sedikit corak *motherboard* rusak. Ia berguling sedikit ketika mencoba bergerak. Lapisan 'padding' 50px masih ada, membuatnya tampak seperti bola sapi yang dilapisi permen kapas tak terlihat. Sebuah garis coklat solid setebal 5 'piksel desa' kini membingkai bentuk bulatnya.

Pak Bengkok tercengang. "Ini... mungkin sedikit berlebihan."

Kliwon yang kini berbentuk bola hanya bisa berguling-guling pelan untuk makan rumput, mengeluarkan suara 'muuuu' yang terdistorsi setiap kali berguling melewati gundukan tanah.

## ## Z-Index dan Hierarki Kandang

Kekacauan CSS ini mencapai puncaknya saat Pak Bengkok mencoba 'mengatur' tumpukan jerami di gudang menggunakan properti `position` dan `z-index`. Ia ingin tumpukan jerami A berada di atas tumpukan B, meskipun secara fisik B diletakkan di atas A.

Ia menulis kode imajiner di kepalanya:

```css
#jerami-A {
  position: relative;
  z-index: 10; /* Harus di atas! */
}

#jerami-B {
  position: relative;
  z-index: 5; /* Di bawah A */
}
```

Ia berkonsentrasi penuh, memvisualisasikan kode itu diterapkan pada tumpukan jerami di gudang. Tiba-tiba, terdengar suara gemuruh dari kandang sapi di sebelah gudang.

Pak Bengkok berlari keluar dan melihat pemandangan yang lebih absurd dari sapi berbentuk bola. Sapi-sapi lainnya (yang entah bagaimana ikut terpengaruh oleh gelombang CSS liar ini) kini melayang pada ketinggian yang berbeda-beda di dalam kandang. Seekor sapi bernama Legi (karena manis seperti gula jawa) melayang sekitar satu meter di atas tanah, sementara sapi lain bernama Pahing (karena sedikit pahit sifatnya) melayang hanya beberapa senti di atas jerami. Kliwon yang bulat masih tergolek di tanah, tampaknya memiliki `z-index` terendah.

"Astaga! `z-index`-nya bocor ke kandang!" seru Pak Bengkok. Sapi-sapi itu tampak bingung, kaki mereka mengayuh-ayuh di udara kosong. Memberi mereka makan menjadi tantangan baru yang membutuhkan tangga dan galah panjang.

## ## Resolusi Responsif dan Kembali Normal (Sebagian)

Kekacauan ini berlangsung selama beberapa hari. Desa Rengginang Rebus menjadi objek wisata dadakan bagi orang-orang yang ingin melihat sapi melayang dan ayam yang terobsesi dengan sisi kiri. Mas Paijo, meskipun bebeknya semakin kurus dan pusing, merasa sedikit terhibur melihat kesulitan Pak Bengkok.

Akhirnya, Bu Bengkok tidak tahan lagi. "Sudah cukup, Pak!" katanya tegas. "Kembalikan ternak kita seperti semula! Aku tidak tahan lagi harus memerah susu sapi sambil berdiri di atas bangku!"

Pak Bengkok, menyadari bahwa eksperimennya telah kebablasan (terutama setelah Kliwon yang bulat tak sengaja berguling ke sungai dan harus diselamatkan dengan jaring ikan besar), setuju untuk menghentikannya. Tapi bagaimana caranya? Menghapus *file* CSS? Itu terlalu mudah dan tidak 'elegan'.

Ia teringat konsep terakhir yang dijelaskan keponakannya: Desain Responsif. Membuat situs web beradaptasi dengan ukuran layar yang berbeda menggunakan *media query*.

"Aha!" pikir Pak Bengkok. "Bagaimana jika aku membuat ternak ini 'responsif' terhadap kondisi normal?"

Dengan sisa-sisa pengetahuannya, ia menambahkan *media query* di akhir *file* `style.css`:

```css
/* Aturan CSS aneh sebelumnya ... */

/* Reset untuk kondisi normal (anggap saja 'layar' dunia nyata sangat lebar) */
@media (min-width: 1px) { /* Berlaku untuk semua kondisi 'nyata' */
  .sapi-kliwon, .ayam-ketik-ulang, .sapi-lainnya {
    margin: initial;
    padding: 0;
    float: none;
    border: none;
    border-radius: 0;
    position: static; /* Kembali ke aliran normal */
    z-index: auto;
    width: auto;
    height: auto;
    box-shadow: none;
    display: block; /* Atau inline, tergantung elemen aslinya? Ah, sudahlah! */
  }
}
```

Ia menyimpan perubahan itu dengan perasaan campur aduk antara harapan dan ketakutan akan efek samping yang lebih aneh lagi.

Perlahan, keajaiban (atau kengerian) CSS mulai memudar. Kliwon kembali ke bentuk sapi normal, meskipun tampak sedikit bingung mengapa ia tidak lagi bulat. Bayangan aneh di bawah kakinya menghilang. Sapi-sapi yang melayang perlahan turun kembali ke tanah dengan bunyi 'gedebuk' yang lembut. Ayam-ayam berhenti berbaris di kiri dan kembali mematuk tanah secara acak, meskipun beberapa masih sesekali melirik curiga ke arah kiri halaman.

Semuanya hampir kembali normal. Hampir.

Kliwon, meskipun tidak lagi terikat `margin: auto;`, entah mengapa masih lebih suka berdiri di tengah lapangan. Mungkin ia sudah terbiasa, atau mungkin properti itu meninggalkan 'cache' residual dalam kesadaran sapinya. Dan ayam-ayam 'Kampung Ketik Ulang', sesekali masih terlihat mencoba mengetik sesuatu di tanah dengan paruh mereka, seolah sedang membalas komentar di forum pengembang web unggas.

Pak Bengkok memutuskan untuk tidak lagi menyentuh *file* CSS itu. Ia mencabut kabel sistem manajemen pakan otomatis eksperimental dan kembali menggunakan metode tradisional: sabit dan kata-kata motivasi sungguhan (yang ternyata sama tidak efektifnya dengan membisikkan ke mesin). Situs webnya tetap ada, tapi kini hanya berfungsi sebagai pengingat absurd tentang bagaimana baris-baris kode sederhana bisa membuat dunia peternakan menjadi panggung komedi surealis. Mas Paijo? Ia akhirnya menyerah dengan JavaScript noraknya dan bebek-bebeknya perlahan kembali normal, meskipun beberapa masih suka berkedip aneh saat melihat lampu terang. Desa Rengginang Rebus pun kembali tenang, meski sedikit lebih aneh dari sebelumnya.

---
**Illustration:** "A cartoonish, slightly distorted Indonesian farmer (Pak Bengkok) looking bewildered at a perfectly spherical cow (Kliwon) with motherboard patterns on its hide, hovering slightly due to visible `padding: 50px;` around it. In the background, chickens are lined up rigidly on the far left side of the yard (`float: left;`), ignoring everything else. Another cow is floating inexplicably higher in the air (`z-index: 10;`) inside a simple wooden stable. The overall style is colorful, absurd, and slightly surreal, capturing the clash between farming and CSS properties."