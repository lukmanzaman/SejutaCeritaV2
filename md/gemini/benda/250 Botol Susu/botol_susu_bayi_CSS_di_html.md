# Warisan Sintaksis Si Kecil

## Tentang Ketidaksempurnaan Ergonomis Perangkat Laktasi Artifisial

Bagi Barry Nugroho, seorang pria yang menghabiskan sebagian besar jam sadarnya berdebat dengan titik koma dan properti `z-index` yang bandel, dunia pengasuhan bayi terasa seperti bug raksasa dalam kode kehidupan. Semuanya terasa tidak logis, tidak terstruktur, dan yang paling parah, tidak memiliki dokumentasi yang jelas. Puncak frustrasinya terwujud dalam bentuk sebuah objek plastik sederhana namun menjengkelkan: botol susu bayi.

Botol susu milik Kevin, putranya yang baru berusia enam bulan dan memiliki kemampuan menghasilkan volume desibel setara konser rock skala kecil, adalah contoh sempurna desain yang buruk. Pegangannya licin, alirannya kadang terlalu deras hingga membuat Kevin tersedak seperti sedang mengikuti audisi opera, kadang terlalu lambat seolah susu formula itu sedang melakukan meditasi mendalam sebelum bersedia keluar.

"Ini," gumam Barry pada suatu Selasa pagi yang kelabu, sambil memandangi botol itu dengan tatapan yang biasanya ia cadangkan untuk Internet Explorer versi 6, "adalah contoh sempurna dari elemen dengan *layout* yang tidak *responsive*. Tidak ada *graceful degradation*. Hanya *degradation* saja. Payah."

Istrinya, Laras, yang sedang mencoba menenangkan Kevin yang mulai mengomposisikan simfoni tangisannya, hanya mendesah. "Barry, itu botol susu, bukan *website* klien."

"Tapi prinsipnya sama, Laras! Fungsi harus mengikuti bentuk! Atau bentuk mengikuti fungsi? Entahlah, pokoknya ini tidak berfungsi!" Barry mengamati botol itu lebih dekat. Ada tonjolan kecil aneh di dekat bagian bawah, tampak seperti sisa cetakan plastik yang gagal diamplas. Sebuah detail minor yang mungkin diabaikan 99.99% populasi manusia, tapi bagi Barry, itu adalah `div` kosong yang mengacaukan seluruh *grid system*.

## Sebuah Upaya Penyelarasan Gaya Tingkat Lanjut

Malam itu, ketika Laras sudah terlelap dan hanya suara dengkuran halus Kevin (yang terdengar mencurigakan seperti *server* yang sedang *overload*) yang mengisi apartemen kecil mereka, Barry duduk di depan laptopnya. Alih-alih mengerjakan proyek *freelance* yang tenggat waktunya sudah melambai-lambai panik dari kalender digital, ia malah membuka *text editor*. Di sebelahnya, tergeletak botol susu terkutuk itu.

"Oke, Botol," bisik Barry, seolah sedang melakukan *code review* dengan objek tak bernyawa itu. "Mari kita lihat... `bottle.baby-kevin {`" Ia mulai mengetik, lebih sebagai katarsis daripada mengharapkan hasil nyata.

```css
.bottle.baby-kevin {
  grip-texture: enhanced-rubber; /* Ini properti imajiner, tentu saja */
  flow-rate: optimal; /* Optimal itu berapa? Siapa yang tahu? */
  leak-prevention: absolute !important; /* Pakai !important biar tegas! */
  user-friendliness: 99%; /* Kenapa tidak 100%? Entahlah. */
}
```

Ia menatap kode imajiner itu, lalu menatap botolnya. Ia menghela napas, merasa konyol. Tapi kemudian, iseng, ia mengambil botol itu dan, sambil menggumamkan properti CSS buatannya dengan intonasi seorang *project manager* yang frustrasi, ia menyentuh tonjolan aneh di bagian bawah botol.

"Oke, `grip-texture: enhanced-rubber`," gumamnya sambil menggosok tonjolan itu. Anehnya, permukaan botol di area pegangan terasa... sedikit lebih kesat? Mungkin hanya perasaannya.

"Lalu, `flow-rate: optimal`," lanjutnya, memiringkan botol seolah memeriksa.

Keesokan paginya, saat waktu minum susu Kevin tiba, sesuatu yang ganjil terjadi. Kevin minum dengan tenang. Tidak ada tersedak, tidak ada protes keras. Aliran susunya tampak... lancar. Barry menatap botol itu dengan curiga, lalu ke arah Kevin, lalu kembali ke botol.

Laras, yang melihat pemandangan langka ini, berkomentar, "Tumben dia anteng. Kamu ganti susunya?"

"Tidak," jawab Barry, matanya menyipit. "Aku... melakukan beberapa *debugging*."

Sejak saat itu, Barry mulai terobsesi. Setiap malam, ia akan duduk dengan botol itu, menggumamkan perintah-perintah CSS yang semakin absurd sambil menyentuh tonjolan misterius itu.

"`bottle { border-radius: 5px; /* Biar sudutnya lebih halus */ }`"

"`bottle:hover { background-color: lightblue; /* Ini konyol, aku tahu */ }`"

Anehnya, botol itu seolah merespons. Warnanya memang tidak berubah jadi biru muda saat disentuh (itu akan melanggar beberapa hukum fisika dasar), tapi Kevin secara konsisten menjadi lebih kooperatif saat minum dari botol yang telah "dioptimalkan" Barry.

## Intervensi Observasional dari Unit Tetangga Sebelah

Kegiatan malam Barry tidak luput dari perhatian Bu Laksmi, tetangga sebelah unit mereka yang memiliki kemampuan pengamatan setajam teleskop Hubble dan kecenderungan untuk menyebarkan informasi lebih cepat dari koneksi *fiber optic*. Suatu sore, saat Barry sedang "meng-CSS" botol susu di balkon (ia butuh udara segar setelah mencoba menerapkan `flexbox` pada jadwal tidur Kevin), Bu Laksmi muncul di balkon sebelahnya, menyiram tanaman kaktusnya dengan tatapan penuh selidik.

"Mas Barry," sapanya dengan nada manis yang menyimpan potensi investigasi mendalam. "Rajin sekali main sama botol susu."

"Eh, iya, Bu," jawab Barry canggung, buru-buru menyembunyikan botol itu di belakang punggungnya seolah itu adalah *source code* rahasia negara.

"Anak saya dulu botolnya biasa saja, nggak pernah dipegang-pegang aneh begitu," lanjut Bu Laksmi, menyipitkan matanya. "Itu botolnya nggak apa-apa, kan? Nggak ada... *roh*-nya, gitu?"

Barry menelan ludah. Menjelaskan tentang CSS ke Bu Laksmi terasa lebih sulit daripada menjelaskan *asynchronous JavaScript* kepada seekor kucing. "Tidak, Bu. Ini cuma... perawatan rutin. Biar higienis."

"Oh," kata Bu Laksmi, jelas tidak percaya. "Perawatan rutin sambil ngomong sendiri pakai bahasa planet mana itu?"

## Ketika Validasi W3C Bertemu Popok Basah

Obsesi Barry mencapai puncaknya ketika ia mencoba menerapkan *media queries* pada botol itu. "Oke, Botol," katanya pada suatu malam, " `@media (max-width: 600px) { nipple-shape: ergonomic-small-mouth; }` " Tujuannya adalah agar bentuk puting botol menyesuaikan diri tergantung pada seberapa lebar Kevin membuka mulutnya. Tentu saja, tidak terjadi apa-apa secara fisik.

Namun, keesokan harinya, saat ia mencoba memberikan botol itu pada Kevin, bayi itu menolaknya mentah-mentah, melancarkan serangan tangisan paling memekakkan telinga yang pernah Barry dengar. Laras mengambil alih, menggunakan botol cadangan yang belum tersentuh "sihir CSS" Barry, dan Kevin langsung tenang.

"Apa yang kamu lakukan pada botol ini?" tanya Laras, menatap Barry dengan curiga.

Barry merasa seperti *server* yang baru saja *crash*. Runtuhlah teorinya. Botol itu tidak merespons CSS. Ia hanya... kebetulan saja. Mungkin Kevin hanya sedang dalam *mood* yang baik beberapa hari terakhir. Mungkin aliran susu yang "optimal" itu hanya imajinasinya yang terlalu berharap.

## Sebuah Epifani dalam Format Cair

Merasa kalah dan sedikit gila, Barry memutuskan untuk membersihkan botol "ajaib" itu secara menyeluruh. Saat ia menggosok tonjolan aneh di bagian bawah dengan sikat, tonjolan itu terlepas. Ternyata itu bukan bagian dari botol, melainkan semacam penutup karet kecil yang menyembunyikan port micro-USB yang sangat kotor.

Bingung, Barry mencari informasi di internet berdasarkan merek dan model botol tersebut. Hasilnya membawanya ke sebuah artikel berita lama tentang startup teknologi parenting bernama "BabbleTech" yang bangkrut dua tahun lalu. Produk andalan mereka yang gagal total adalah "SmartBottle 3000", sebuah botol yang diklaim bisa menyesuaikan aliran susu, suhu, dan bahkan tekstur pegangan berdasarkan preferensi bayi yang dideteksi melalui sensor biometrik.

Artikel itu menjelaskan bahwa prototipe awal memiliki masalah besar: sensornya terlalu sensitif dan sering salah menginterpretasikan suara sekitar sebagai perintah. Terutama suara gumaman bernada rendah dengan pola intonasi tertentu... seperti suara seseorang yang frustrasi membacakan properti CSS. Tonjolan itu adalah penutup port untuk *firmware update*, dan sentuhan Barry mungkin secara acak mengaktifkan atau menonaktifkan profil pengaturan yang tersimpan di memori internal botol yang rusak itu.

Jadi, bukan CSS yang bekerja. Bukan sihir. Hanya teknologi gagal yang merespons gumaman frustrasi seorang programmer yang kurang tidur. Kevin tidak merespons CSS, ia hanya merespons aliran susu yang kadang nyaman (saat Barry tanpa sengaja mengaktifkan pengaturan yang pas) dan kadang tidak (saat Barry mengaktifkan pengaturan *default* yang buruk atau *random* lainnya).

Barry tertawa, tawa lelah seorang pria yang baru saja menyadari bahwa ia telah mencoba men-debug sepotong plastik dengan bahasa *styling* web. Ia membuang penutup karet dan sisa-sisa harapan teknologinya ke tempat sampah. Ia mengambil botol cadangan yang normal dan membawanya ke Laras.

"Aku rasa," katanya, "kita pakai yang ini saja. Yang ini... *browser compatibility*-nya lebih baik."

Laras hanya tersenyum. Di sudut ruangan, Kevin tertidur pulas, mungkin sedang memimpikan *margin* dan *padding* yang sempurna di dunia popoknya. Dan Bu Laksmi? Ia mungkin sedang menulis laporan observasinya tentang "Ritual Pemanggilan Entitas Botol Susu oleh Tetangga Sebelah". Dunia kembali normal, atau setidaknya, senormal mungkin bagi Barry Nugroho.

---
**Illustration:** "A stressed-looking programmer dad in pajamas, intensely trying to 'debug' a baby bottle connected to his laptop via a ridiculously long USB cable. The laptop screen shows CSS code targeting '.bottle'. In the background, a baby in a high chair looks utterly unimpressed, and a nosy neighbor wearing a bathrobe peers through the window with binoculars."