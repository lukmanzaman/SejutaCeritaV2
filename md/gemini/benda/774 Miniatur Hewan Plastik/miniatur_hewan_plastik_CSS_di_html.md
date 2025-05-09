# Selektor Universal untuk Fauna Plastik

## Properti yang Tidak Kooperatif

Pringgodani Wirjohadiningrat, atau Pringgo bagi mereka yang cukup berani menyingkat mahakarya onomastik orang tuanya, sedang berada di ambang krisis struktural. Bukan krisis finansial, bukan pula krisis paruh baya yang klise melibatkan mobil sport merah atau keinginan mendadak memelihara musang. Krisis Pringgo jauh lebih spesifik, jauh lebih presisi, dan jauh lebih… *plastik*.

Di hadapannya terbentang Rak Display “Sabana Digital V.2.0”, sebuah konstruksi kayu lapis ambisius yang diniatkannya menjadi surga keteraturan bagi koleksi miniatur hewan plastiknya. Masalahnya, penghuni surga ini menolak untuk mengikuti *stylesheet* yang telah dirancang Pringgo dengan cermat di benaknya.

“Jerapah Sialan!” gumam Pringgo, menatap tajam pada figur jerapah plastik setinggi tujuh sentimeter yang lehernya tampak miring dengan sudut yang menantang hukum `vertical-align: middle;`. “Sudah kubilang, `align-items: center;`! Kau berada dalam *flex container*, demi semua *div* yang bersarang!”

Jerapah itu, tentu saja, tidak menjawab. Ia hanya berdiri di sana, membeku dalam keangkuhan polivinil kloridanya, lehernya tetap miring seolah mengejek konsep tata letak Pringgo. Di sebelahnya, seekor badak plastik bercula satu tampak sedikit keluar dari area yang ditentukan, melanggar batas tak kasat mata yang Pringgo definisikan sebagai `padding: 10px;`.

“Dan kau, Badak,” Pringgo melanjutkan omelannya, jarinya menuding-nuding, “Propertimu jelas-jelas `overflow: hidden;`! Bagaimana bisa sebagian pantatmu merangsek ke zona Zebra? Apa kau pikir ini *wild west* tanpa *box model*?”

Pringgo menghela napas panjang, aroma debu dan keputusasaan sintetik memenuhi paru-parunya. Sejak meninggalkan karirnya yang gemilang (atau setidaknya, cukup untuk membayar cicilan) sebagai *front-end developer* karena insiden ‘Tombol Kirim yang Menolak Mengirim Apapun Kecuali Kecemasan’, Pringgo mendedikasikan hidupnya pada seni penataan miniatur hewan plastik. Baginya, ini bukan sekadar hobi. Ini adalah penerapan prinsip desain web yang paling murni pada domain fisik. Rak display adalah *viewport*. Miniatur adalah *elemen*. Dan CSS… oh, CSS adalah bahasa universal yang mengatur harmoni kosmik, setidaknya di atas kayu lapis Sabana Digital V.2.0.

Masalahnya, dunia fisik adalah *browser* yang sangat buruk. Penuh *bug rendering*, tidak konsisten, dan seringkali mengabaikan properti `!important` sekalipun.

## Debugging Realitas

Pringgo mencoba pendekatan lain. Mungkin masalahnya bukan pada elemen individual, tapi pada *parent container* itu sendiri. Dia mundur selangkah, menyipitkan mata, mencoba memvisualisasikan *bounding box* rak tersebut.

“Mungkin aku harus mencoba `display: grid;`?” gumamnya. “Mendefinisikan `grid-template-areas` dengan nama-nama puitis seperti ‘Zona-Air-Minum-Jerapah’ dan ‘Area-Berkubang-Badak’?”

Ide itu tampak menjanjikan. Dia bahkan sudah membayangkan sintaksnya di kepala:
```css
.sabana-digital {
  display: grid;
  grid-template-areas:
    "header header header"
    "nav content sidebar"
    "footer footer footer"; /* Tunggu, ini kan layout web standar? Salah! */
  grid-template-areas:
    "pohon-baobab air-minum batu-besar"
    "rumput-tinggi rumput-tinggi area-badak"
    "zona-zebra zona-zebra zona-zebra";
}

.jerapah { grid-area: air-minum; }
.badak { grid-area: area-badak; }
.zebra-1 { grid-area: zona-zebra; } /* Dan seterusnya... */
```

Pikiran ini membuatnya sedikit lebih tenang. Ya, `grid` adalah solusi elegan untuk masalah penataan dua dimensi. Jauh lebih baik daripada mengandalkan `float` yang selalu terasa seperti solusi tambal sulam dari era web purba.

Dia mulai menggeser miniatur-miniatur itu, mencoba menerapkan struktur grid imajinernya. Jerapah dipindahkan ke sudut yang lebih logis sesuai `grid-area: air-minum;`. Badak didorong kembali ke `area-badak;`. Beberapa zebra diatur ulang di `zona-zebra;`.

Saat itulah dia melihatnya. Seekor miniatur bunglon kecil, terselip di antara `rumput-tinggi` dan `batu-besar`. Warnanya tampak… aneh. Bukan hijau plastik standar, tapi semburat kebiruan yang seolah berdenyut lembut. Pringgo mengerutkan kening. Mungkin hanya efek cahaya dari lampu meja? Atau mungkin catnya luntur? Dia pernah membeli satu set miniatur murah di pasar loak yang kualitas pewarnaannya setara dengan lukisan jari anak TK yang terlalu banyak minum sirup batuk. Dia mengabaikannya. Masalah yang lebih mendesak adalah memastikan badak itu tidak lagi mengalami *margin collapse* dengan batu besar.

“Permisi, Mas Pringgo?”

Suara itu datang dari pintu ruang tamu yang terbuka. Bu Retno, tetangga sebelah yang tampaknya memiliki kemampuan supernatural untuk muncul tepat di saat-saat paling tidak tepat, berdiri di sana dengan sepiring singkong goreng di tangan.

“Oh, Bu Retno,” sahut Pringgo, sedikit terkejut. Dia buru-buru mencoba menyembunyikan fakta bahwa dia baru saja berbicara serius dengan sepotong plastik berbentuk badak. “Ada apa, Bu?”

“Ini, tadi goreng singkong lebih,” kata Bu Retno, matanya melirik ke arah rak display dengan campuran antara kasihan dan kebingungan. “Mas Pringgo lagi… nata mainan lagi, ya?”

“Ini bukan sekadar ‘nata mainan’, Bu Retno,” Pringgo mengoreksi dengan nada sedikit tersinggung. “Ini adalah implementasi *grid layout system* pada objek fisik tiga dimensi. Sangat kompleks.”

“Oh,” Bu Retno tampak tidak yakin. “Kok kayaknya… berantakan ya, Mas? Itu jerapahnya kok kayak mau jatuh?”

Pringgo menahan keinginan untuk menjelaskan konsep `justify-self: end;` pada Bu Retno. “Itu disengaja, Bu. Bagian dari estetika… *asimetris responsif*.”

Bu Retno hanya mengangguk pelan, jelas tidak mengerti tapi terlalu sopan untuk bertanya lebih lanjut. “Ya sudah, ini singkongnya, Mas. Jangan sampai lupa makan.” Dia meletakkan piring di meja terdekat dan berlalu pergi, meninggalkan Pringgo sendirian lagi dengan kekacauan terstrukturnya.

Perkataan Bu Retno sedikit mengganggunya. Berantakan? Mungkin dia terlalu fokus pada kode di kepalanya sehingga tidak melihat gambaran besarnya? Pringgo menatap rak itu lagi. Mungkin Bu Retno benar. Dari sudut pandang non-developer, ini memang terlihat seperti tumpukan mainan acak.

## Kode yang Menjadi Liar

Frustrasi mulai menggerogoti Pringgo. Dia sudah mencoba `flexbox`, `grid`, bahkan mempertimbangkan untuk menggunakan `position: absolute;` pada setiap hewan dengan koordinat `top` dan `left` yang dihitung secara manual, sebuah ide yang dia buang karena terasa terlalu… *brute force*.

“Mungkin… mungkin masalahnya bukan pada layout,” pikirnya keras-keras. “Mungkin ini masalah *rendering engine* dunia nyata yang payah ini.”

Dia menatap miniatur bunglon itu lagi. Warnanya sekarang tampak kehijauan, tapi dengan sedikit kilau ungu di tepinya. Aneh. Dia mengambilnya. Plastiknya terasa biasa saja. Catnya juga tampak normal jika dilihat dari dekat. Tapi saat dia meletakkannya kembali, warnanya seolah bergeser lagi, kali ini menjadi semburat oranye.

“Apa ini… `transition: color 0.5s ease-in-out;`?” gumam Pringgo, lebih pada dirinya sendiri. Dia menggoyangkan tangannya di depan bunglon itu. Tidak ada perubahan. Dia mencoba memikirkan warna merah terang. Bunglon itu tetap oranye kusam.

“Oke, Pringgo, kau mulai kehilangan akal sehat,” katanya pada bayangannya di jendela. “Ini cuma mainan plastik.”

Tapi saat dia berbalik untuk mengambil buku catatan (berniat menggambar ulang *wireframe* raknya), sesuatu terjadi. Dari sudut matanya, dia melihat gerakan. Sangat cepat, hampir tidak terlihat.

Dia menoleh kembali ke rak. Semuanya tampak normal. Jerapah masih miring. Badak masih melanggar batas. Zebra-zebra berdiri dalam barisan yang membosankan.

“Pasti hanya imajinasiku,” Pringgo meyakinkan dirinya sendiri. “Terlalu banyak menatap *pixel*.”

Dia memutuskan untuk mengambil pendekatan drastis. Dia akan menerapkan `grid-template-areas` yang paling kompleks, yang paling ambisius, yang akan membuat setiap hewan berada tepat di posisi piksel sempurnanya (secara metaforis, tentu saja). Dia berkonsentrasi, membayangkan kode itu mengalir dari otaknya, melalui niatnya, ke dunia fisik.

```css
.sabana-digital-ultimate {
  display: grid;
  height: 100vh; /* Mengisi seluruh viewport rak! */
  grid-template-columns: repeat(12, 1fr);
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "logo logo logo ... nav nav"
    "main main main ... main main"
    "f f f ... f f"; /* Astaga, ini template web lagi! Fokus, Pringgo! */
}
```

Dia mencoba lagi, kali ini lebih fokus pada hewan.
```css
/* ... definisi grid yang sangat rumit ... */
.jerapah { grid-area: air-minum-tengah; align-self: end; }
.badak { grid-area: kubangan-pojok; z-index: 5; } /* Dia butuh di atas rumput! */
.bunglon { grid-area: dahan-tersembunyi; opacity: 0.8; /* Biar misterius */ }
/* ... dan seterusnya untuk 57 hewan lainnya ... */
```

Saat Pringgo memvisualisasikan baris terakhir dari kode imajinernya, disertai dengan `!important` mental yang sangat kuat, sesuatu yang benar-benar aneh terjadi.

Semua miniatur hewan di rak itu mulai bergerak.

Bukan gerakan halus atau meragukan seperti sebelumnya, tapi gerakan nyata yang tak terbantahkan. Jerapah itu tiba-tiba melompat ke tengah rak, menabrak seekor gajah dan membuatnya terguling. Badak itu meluncur melintasi zona zebra, meninggalkan jejak gesekan imajiner di atas kayu lapis. Zebra-zebra berpencar ke segala arah seolah-olah ada `display: flex; flex-direction: chaotic-random;`.

Kekacauan total meletus di Sabana Digital V.2.0. Hewan-hewan plastik itu bergerak sendiri, menabrak satu sama lain, jatuh dari rak, menata diri mereka dalam formasi yang sama sekali tidak masuk akal dan sama sekali tidak sesuai dengan `grid-template-areas` yang Pringgo bayangkan. Itu lebih mirip hasil dari *script* JavaScript yang ditulis oleh seekor monyet yang mabuk kopi.

Di tengah kekacauan itu, satu-satunya miniatur yang diam adalah si bunglon. Tapi warnanya kini berkedip-kedip liar seperti lampu disko murahan, berubah dari merah ke biru ke hijau ke ungu dalam suksesi yang memusingkan.

Pringgo terpaku, mulutnya ternganga. Ini bukan *bug rendering*. Ini bukan imajinasinya. Ini… pemberontakan properti CSS?

## Pesan dari Manajemen

Butuh beberapa menit bagi Pringgo untuk pulih dari keterkejutannya. Dia menyaksikan dengan ngeri saat miniatur singa mencoba melakukan `float: left;` melewati seekor kuda nil, hanya untuk terjebak di bawahnya dalam sebuah *layout bug* yang tragis.

Perlahan, sebuah kesadaran muncul di benaknya. Itu bukan kode *grid*-nya yang menyebabkan ini. Itu adalah sesuatu yang lain. Matanya tertuju pada bunglon yang masih berkedip-kedip panik.

“Kau…” bisik Pringgo. “Kau bukan sekadar elemen dengan `transition` aneh. Kau… kau *interpreter*-nya?”

Bunglon itu berhenti berkedip sejenak, warnanya menetap pada nuansa magenta yang mencurigakan, seolah-olah mengatakan, “Yah, akhirnya kau sadar juga, Dumbo.”

Tiba-tiba, semuanya masuk akal dalam logika absurd Pringgo. Bunglon itu, entah bagaimana, telah bertindak sebagai penerjemah antara niat CSS mental Pringgo dan miniatur lainnya. Dan jelas, dia adalah penerjemah yang sangat, sangat buruk. Mungkin dia salah menginterpretasikan `grid-template-areas` sebagai perintah untuk memulai pesta dansa hewan plastik. Atau mungkin `opacity: 0.8;` yang dia berikan pada bunglon secara tidak sengaja mengaktifkan mode ‘Kekacauan Kreatif’.

Pringgo menatap kehancuran di raknya. Sabana Digital V.2.0 kini lebih mirip lokasi bencana alam skala miniatur. Dia menghela napas panjang. Mungkin sudah waktunya menyerah pada CSS untuk dunia fisik. Mungkin ada metode yang lebih… permanen.

Dia berjalan ke laci mejanya dan mengeluarkan senjata pamungkas penataan objek fisik: lem super. Saat dia kembali ke rak, siap untuk menerapkan `position: sticky;` gaya lama pada hewan-hewannya yang memberontak, kakinya menyenggol miniatur badak yang terguling di lantai.

Dia membungkuk untuk mengambilnya, dan saat itulah dia melihatnya. Tertempel di bagian bawah perut plastik badak itu adalah secarik kertas kecil, ditulis dengan huruf cetak yang rapi dan nyaris mikroskopis.

Pringgo mengambilnya dan membaca:

**Err: Missing semicolon at line 42. Property 'position: absolute' ignored.**
**Suggestion: try `display: chaos;`**
**- Management**

Pringgo menatap catatan itu. Lalu ke badak. Lalu ke rak yang kacau balau. Baris 42? Dia tidak pernah menulis 42 baris kode! Dan siapa ‘Management’ ini? Apakah ada dewan direksi rahasia untuk miniatur hewan plastik? Apakah mereka mengadakan rapat pemegang saham di bawah sofa?

Pertanyaan-pertanyaan itu berputar di kepalanya, tetapi anehnya, dia tidak merasa perlu mencari jawaban. Ada semacam kelegaan dalam absurditas total situasi ini. Dunia fisik memang memiliki *rendering engine*-nya sendiri, lengkap dengan pesan *error* samar dan saran yang tidak membantu dari entitas tak dikenal.

Pringgo tersenyum tipis. Dia meremas catatan kecil itu dan melemparkannya ke tempat sampah. Dia membuka tutup lem super. Cukup sudah dengan CSS. Hari ini, dia akan menggunakan `display: glue;`. Dan mungkin, hanya mungkin, itu akan berhasil.

---
**Illustration:** "A man with a bewildered expression (Pringgo) standing in front of a wooden display shelf ('Sabana Digital V.2.0'). On the shelf, dozens of small plastic animal miniatures (giraffe, rhino, zebras, lion, etc.) are in chaotic, unnatural positions, some falling off, some upside down, as if frozen mid-movement after an explosion. In the center of the chaos, a small plastic chameleon miniature is glowing erratically with multiple bright colors like a faulty disco light. The man is holding a tube of super glue, looking defeated but slightly amused. The style should be humorous, slightly surreal, detailed plastic textures, vibrant colors on the chameleon."