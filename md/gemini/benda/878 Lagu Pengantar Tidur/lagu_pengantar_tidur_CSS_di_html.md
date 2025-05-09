# Melodi Tengah Malam dari Div yang Mengantuk

Pak Guntur adalah seorang pria yang percaya pada keteraturan kode. Baginya, dunia web adalah kanvas logis di mana setiap elemen harus duduk manis di tempatnya, diatur oleh perintah-perintah CSS yang elegan. Namun, Kampung Sintaks Merdu, tempat ia tinggal, seringkali menentang logika tersebut dengan cara-cara yang paling tidak terduga. Di kampung inilah Pak Guntur, seorang pengembang web paruh waktu dengan spesialisasi membuat situs untuk usaha kecil menengah (yang biasanya melibatkan banyak foto ayam geprek), akan menemukan bahwa kode tidak hanya mengatur piksel, tetapi juga alam mimpi.

## ## Kegelisahan Piksel dan Bocah yang Sulit Tidur

Malam itu larut, seperti kebanyakan malam bagi Pak Guntur. Klien terbarunya, sebuah toko online bernama "Sandang Pangan Papan Pantun" yang menjual segala sesuatu mulai dari baju batik motif QR code hingga abon lele rasa vanila, menginginkan revisi "minor". Minor dalam kamus klien ini berarti mengubah seluruh tata letak halaman utama karena warna hijaunya "kurang terasa seperti hari Selasa".

Pak Guntur menghela napas panjang, aroma kopi basi bercampur dengan bau obat nyamuk bakar memenuhi ruang kerjanya yang sempit. Di luar jendela, suara jangkrik bersaing dengan dengung samar dari sebuah radio tua model tabung peninggalan kakeknya. Radio itu biasanya hanya menangkap statis, sesekali diselingi suara mirip orang berkumur dalam bahasa yang tidak dikenal, kecuali satu frekuensi aneh di ujung kanan skala yang kadang menyiarkan suara desisan ritmis seperti ombak digital. Malam ini, radio itu hanya mendesis pelan, hampir tak terdengar.

Di tengah keheningan yang relatif itu, terdengar suara lain yang lebih konsisten: rengekan. Itu adalah Joko "Si Pengulang" Purnomo, balita tetangga sebelah yang dianugerahi kemampuan paru-paru setara penyanyi seriosa dan ketahanan melek seperti penjaga mercusuar. Konon, Joko belum pernah tidur lebih dari dua jam berturut-turut sejak lahir. Para ibu di kampung sudah mencoba segalanya, dari ayunan otomatis hingga ramuan daun kelor tumbuk, tanpa hasil.

Sambil bergumam kesal pada properti `margin` yang tidak mau bekerja sama, Pak Guntur mulai membaca kodenya keras-keras, kebiasaan aneh yang membantunya menemukan kesalahan ketik. "Oke, `#boks-promo { position: relative; top: -5px; left: -2px; }`... kenapa kau tidak mau geser, hah?"

Lalu ia sampai pada bagian yang lebih kompleks, mencoba menengahkan tiga gambar produk secara vertikal dan horizontal. "Baiklah, mari kita coba mantra klasik: `.kontainer-tengah { display: flex; justify-content: center; align-items: center; height: 80vh; background-color: #f8f8ff; /* Ghost White, warna kesukaan hantu ramah */ }`"

Ia mengulang baris `display: flex; justify-content: center; align-items: center;` beberapa kali, mencoba berbagai variasi padding dan margin di elemen dalamnya. Saat itulah ia menyadari sesuatu yang aneh. Rengekan Joko dari rumah sebelah tiba-tiba berhenti. Digantikan oleh keheningan yang janggal.

Pak Guntur berhenti mengetik. Ia menajamkan telinga. Sunyi. Terlalu sunyi. Apakah terjadi sesuatu? Ia bangkit dan mengintip dari jendela. Di rumah sebelah, tampak siluet Ibu Joko sedang menggendong anaknya. Anehnya, Joko terlihat lemas, kepalanya terkulai di bahu ibunya. Tidur? Mustahil.

Pak Guntur kembali ke komputernya, sedikit bingung. Ia melanjutkan pekerjaannya, kali ini mencoba mengatur ukuran font. "`.judul-produk { font-size: 2.5rem; font-weight: bold; color: #8B0000; /* Dark Red, semerah amarah klien */ }`"

Tiba-tiba, dari rumah sebelah terdengar suara Joko, bukan menangis, tapi seperti gumaman dalam tidur, "...merah... merah..."

Pak Guntur membeku. Ia melihat baris kode yang baru saja dibacanya. `color: #8B0000;`. Merah Tua. Kebetulan? Mungkin. Ia memutuskan untuk menguji sebuah hipotesis gila. Ia sengaja membaca keras-keras sebuah properti CSS lain, kali ini yang lebih menenangkan.

"`.deskripsi-halus { font-family: 'Georgia', serif; line-height: 1.6; color: #696969; /* Dim Gray, abu-abu redup seperti harapan revisi terakhir */ opacity: 0.8; }`"

Ia mengulang bagian `opacity: 0.8;` beberapa kali. Keheningan kembali menyelimuti rumah sebelah. Pak Guntur merasa bulu kuduknya berdiri. Apakah... apakah kode CSS-nya baru saja menidurkan Joko "Si Pengulang"?

## ## Eksperimen Sintaksis dan Efek Samping Absurd

Keesokan paginya, Pak Guntur terbangun dengan perasaan campur aduk antara kelelahan dan kegembiraan seorang ilmuwan gila yang baru saja menemukan cara mengubah timah menjadi keju. Ia menghabiskan sarapan – nasi goreng sisa semalam dengan tambahan "Keripik Rasa Kebingungan" produksi istrinya, Bu Lilis – sambil merenungkan penemuannya.

"Mas, kok senyum-senyum sendiri? Kesambet jin penunggu `<div>`?" tanya Bu Lilis sambil menuangkan kopi.

"Lis, semalam terjadi sesuatu yang... aneh," kata Pak Guntur, lalu menceritakan kejadian dengan Joko dan kode CSS-nya.

Bu Lilis awalnya skeptis. "Ah, paling si Joko memang sudah capek saja. Kamu kebanyakan ngoding sampai otakmu ikut keriting kayak kurung kurawal."

"Tapi aku yakin, Lis! Ada hubungannya!" desak Pak Guntur. "Aku harus mencobanya lagi."

Kesempatan datang sore itu. Joko kembali menunjukkan performa vokalnya yang prima. Pak Guntur, dengan persetujuan (dan tatapan geli) dari Ibu Joko, berdiri di dekat jendela kamar Joko yang terbuka, memegang laptopnya seperti seorang dukun modern.

Ia memulai dengan hati-hati. "Oke, Joko, dengarkan Om Guntur ya... `.selimut-kode { padding: 20px; border-radius: 15px; background-color: #add8e6; /* Light Blue, sebiru langit sebelum hujan revisi */ }`"

Joko berhenti menangis sejenak, matanya yang bulat menatap Pak Guntur dengan curiga.

Pak Guntur melanjutkan, lebih fokus pada ritme dan pengulangan. "`.tidur-nyenyak { animation: fade-in 2s ease-in; transition: all 0.5s ease-out; z-index: 9999; }`" Ia mengulang `z-index: 9999;` beberapa kali dengan nada rendah dan monoton.

Perlahan, mata Joko mulai sayu. Kepalanya mengangguk-angguk. Dan dalam beberapa menit, diiringi gumaman `z-index... z-index...`, Joko tertidur pulas. Ibu Joko ternganga. Bu Lilis, yang ikut menonton, menjatuhkan keripik yang sedang dipegangnya.

"Berhasil!" bisik Pak Guntur penuh kemenangan.

Penemuan ini membuka kotak Pandora absurditas. Pak Guntur mulai bereksperimen lebih jauh, mencatat temuannya dalam sebuah dokumen bernama `NinnaBobo.css`.

*   `color: yellow;` atau `background-color: #FFFF00;`: Membuat pendengar tidur sambil tersenyum lebar, terkadang diselingi tawa kecil. Mimpi dilaporkan melibatkan banyak anak ayam dan pisang goreng.
*   `font-family: 'Courier New', monospace;`: Menghasilkan tidur yang sangat terstruktur. Pendengar akan tidur dengan posisi geometris sempurna (misalnya, sudut siku-siku 90 derajat) dan bangun tepat waktu tanpa alarm.
*   `text-decoration: underline wavy red;`: Efektif untuk tidur siang singkat, tapi menyebabkan mimpi dikejar-kejar oleh garis bergelombang merah.
*   Properti `float: left;` atau `float: right;`: Sangat efektif untuk menidurkan hewan peliharaan, terutama ayam. Ayam-ayam Bu Lilis menjadi sangat tenang, meskipun beberapa mulai berjalan miring ke kiri atau ke kanan setelah bangun.
*   Penggunaan `!important`: Membuat pendengar tidur nyenyak tetapi bangun dengan keyakinan teguh bahwa mereka adalah ahli dalam topik acak, misalnya filateli abad ke-18 atau teknik beternak bekicot albino.
*   Selector kompleks seperti `nav > ul > li:nth-child(odd) a:hover`: Efeknya tidak dapat diprediksi, mulai dari tidur sambil berbicara bahasa pemrograman fiktif hingga bangun dengan keinginan kuat untuk merapikan semua kabel di rumah.

Bu Lilis, melihat potensi praktisnya, segera mengadopsi teknologi ini. Ia mulai membacakan potongan `NinnaBobo.css` untuk menenangkan ayam-ayamnya sebelum bertelur ("Biar telurnya bulat sempurna, Mas, kayak `border-radius: 50%;`"). Ia bahkan mencoba membisikkan `color: goldenrod;` pada adonan keripiknya, berharap warnanya lebih menarik. Hasilnya tidak konsisten, tapi cukup menghibur.

## ## Komunitas Kode Keras Kepala dan Standarisasi Absurditas

Berita tentang "Lagu Ninabobo Sintaks" Pak Guntur menyebar cepat di Kampung Sintaks Merdu, terutama di kalangan pemuda yang bercita-cita menjadi "Mastah Koding". Komunitas Developer "Kode Keras Kepala", sebuah kelompok yang biasanya menghabiskan waktu berdebat tentang editor teks terbaik (CatetanPlusPlus vs SublimTeks vs VeyaS Kode) atau framework JavaScript terhip (Reaktan vs Angularan vs VueJSederhana), melihat ini sebagai peluang.

Mereka mengadakan pertemuan darurat di balai desa, yang kini dihiasi poster-poster motivasi seperti "Tetap Tenang dan Terus Ngoding" atau "Hidup Itu Seperti Debugging, Penuh Kejutan Tak Terduga".

"Saudara-saudara seperjuangan piksel!" seru ketua komunitas, Mas Bambang "Flexbox" Sutopo, seorang pemuda dengan kacamata tebal dan jaket hoodie di tengah cuaca tropis. "Penemuan Pak Guntur ini revolusioner! Ini adalah persimpangan antara teknologi dan kearifan lokal! Kita harus menstandarkannya!"

Maka dimulailah upaya standarisasi yang absurd. Mereka memperdebatkan apakah lagu ninabobo harus menggunakan sintaks CSS murni atau bisa dicampur dengan HTML semantik.

"Menurut saya," ujar seorang anggota bernama Dedi "Grid" Prasetyo, "Penggunaan tag `<article>` sebelum deklarasi `.tidur { ... }` akan memberikan konteks semantik yang lebih baik bagi alam bawah sadar!"

"Tidak setuju!" sanggah anggota lain, Siti "Animasi" Lestari. "Itu akan menambah *bloat*! Kita harus fokus pada efisiensi properti. `animation-timing-function: ease-in-out;` jelas lebih menenangkan daripada `linear`!"

Perdebatan sengit terjadi mengenai penggunaan *hex codes* versus nama warna standar (`'lightblue'` vs `#add8e6`). Ada yang mengusulkan penggunaan variabel CSS (`:root { --warna-mimpi-indah: #E6E6FA; /* Lavender Lembut */ }`) untuk memudahkan kustomisasi tema tidur. Ada pula yang mencoba menggabungkannya dengan JavaScript, menciptakan "Lagu Ninabobo Interaktif" yang merespon dengkuran pendengar dengan mengubah properti `opacity` atau `transform: scale()`.

Pak Guntur, yang diundang sebagai pembicara kehormatan, hanya bisa menggaruk-garuk kepalanya yang tidak gatal. "Saya... saya hanya membaca kodenya saja," ujarnya pelan, yang disambut tepuk tangan meriah seolah ia baru saja mengungkapkan algoritma kompresi terbaru.

Komunitas "Kode Keras Kepala" akhirnya menerbitkan "Panduan Praktis Implementasi Lagu Ninabobo Berbasis CSS v1.0 (Beta)", sebuah dokumen setebal 50 halaman yang penuh diagram alir, spesifikasi teknis, dan contoh kode yang rumitnya bisa menidurkan programmer paling berpengalaman sekalipun, bahkan tanpa dibacakan. Panduan ini juga menyertakan peringatan keras agar tidak menggunakan `font-family: 'Wingdings';` karena efek sampingnya "belum terpetakan dan berpotensi mengganggu tatanan tipografi astral".

## ## Ketika Kode Mulai Merasakan Kantuknya Sendiri

Ironisnya, sementara manusia dan ayam di Kampung Sintaks Merdu mulai tidur lebih nyenyak berkat CSS, situs-situs web yang dibuat Pak Guntur mulai menunjukkan gejala aneh. Situs "Sandang Pangan Papan Pantun", yang sering menjadi 'kelinci percobaan' kode-kode baru Pak Guntur (tanpa sengaja, tentu saja), mulai berperilaku ganjil.

Halaman produk yang distyle dengan banyak properti penenang seperti `opacity`, `transition`, dan `background-color` lembut, menjadi sangat lambat dimuat. Klik pada tombol "Beli Sekarang" terasa seperti membangunkan beruang dari hibernasi. Gambar-gambar produk memudar masuk dan keluar dengan sangat lambat, seolah-olah mereka sendiri sedang menguap.

Sebaliknya, sebuah situs untuk sanggar senam lokal yang Pak Guntur coba 'segarkan' dengan properti `animation: bounce 1s infinite;` dan `color: lime;` (atas permintaan instruktur senam yang 'ceria'), mulai menunjukkan efek samping yang hiperaktif. Pop-up iklan muncul menari-nari di layar, tombol bergetar tak terkendali, dan teks berjalan melompat-lompat seperti sedang aerobik.

Puncak keanehan terjadi pada website pribadi Bu Lilis untuk "Keripik Rasa Kebingungan". Pak Guntur, dalam upaya menidurkan Joko suatu malam, tanpa sadar membaca keras-keras kode untuk tata letak utama:

`.wadah-utama { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem; padding: 20px; background-color: #F5F5DC; /* Beige Bersahaja */ }`

Keesokan harinya, Bu Lilis menelepon Pak Guntur dengan panik. "Mas! Website keripikku aneh! Foto-foto produknya... mereka bergerak sendiri!"

Pak Guntur membuka situs itu. Benar saja. Gambar-gambar toples keripik rasa "Rendang Rumput Laut", "Soto Sereal", dan "Gulai Granola" tampak perlahan-lahan bergeser di layar, menata ulang diri mereka dalam formasi grid yang berbeda setiap beberapa menit. Beberapa gambar bahkan terlihat 'bersandar' pada gambar lain, seolah-olah mereka sedang mencari posisi tidur yang nyaman di dalam `.wadah-utama`.

Pak Guntur menatap layar dengan ngeri. Kode itu tidak hanya memengaruhi pendengar biologis; ia mulai memengaruhi struktur digital itu sendiri. Elemen-elemen HTML tampaknya benar-benar *merasakan* efek dari CSS yang diterapkan pada mereka. `<div>` yang mengantuk. `<p>` yang gelisah. `<img>` yang butuh tidur siang. Konsep ini begitu absurd hingga membuat kepala Pak Guntur pusing. Mungkin ia butuh dibacakan `font-family: 'Arial', sans-serif;` untuk menenangkan pikirannya yang mulai kacau.

Saat itulah ia teringat radio tua di ruang kerjanya. Radio yang hanya mendesis dan kadang menyiarkan suara aneh. Mungkinkah ada hubungannya? Mungkinkah frekuensi aneh itu adalah... semacam 'CSS reset' untuk realitas? Ide itu terlalu gila. Tapi di Kampung Sintaks Merdu, batas antara gila dan mungkin seringkali hanya setipis `border: 1px solid transparent;`.

## ## Kontes Ninabobo dan Kekacauan Selektor Global

Komunitas "Kode Keras Kepala", dalam semangat standarisasi dan promosi, memutuskan untuk mengadakan acara akbar: "Festival Sintaks Merdu & Kontes Lagu Ninabobo CSS Tingkat Kampung". Acara ini dijanjikan akan menampilkan demonstrasi langsung, lokakarya penulisan kode penenang, dan puncaknya, kontes di mana peserta akan mencoba menidurkan target (beberapa sukarelawan insomnia dan seekor kambing bernama Bedul) menggunakan komposisi CSS orisinal mereka.

Pak Guntur didapuk menjadi juri kehormatan, sebuah posisi yang membuatnya semakin tidak nyaman. Ia lebih suka bersembunyi di balik monitornya daripada menilai "keindahan artistik" dari sebuah `box-shadow` yang dirancang untuk menginduksi mimpi tentang marshmallow.

Hari H tiba. Lapangan desa diubah menjadi panggung teknologi rendah. Ada layar proyektor yang menampilkan visualisasi kode secara *real-time* (yang kadang *lagging*), sound system yang lebih sering mengeluarkan bunyi 'kresek-kresek' daripada melodi sintaksis, dan tentu saja, para peserta yang gugup memegang laptop mereka.

Kontes dimulai dengan lancar. Beberapa peserta berhasil membuat sukarelawan menguap dengan kombinasi `filter: blur(5px);` dan `transition-delay`. Seorang peserta bahkan sukses membuat kambing Bedul terkulai lemas dengan repetisi `border-collapse: collapse;` yang hipnotik.

Namun, masalah muncul ketika seorang peserta ambisius bernama Agus "Asterisk" Wijaya naik ke panggung. Agus percaya pada pendekatan "total". Ia yakin cara terbaik untuk menidurkan adalah dengan menerapkan gaya penenang ke *semua* elemen secara bersamaan.

"Untuk efek maksimal," Agus mengumumkan dengan percaya diri, "Saya akan menggunakan Selektor Universal!"

Ia mulai mengetik dan membacakan kodenya dengan lantang:

`* {`
`  transition: all 5s ease-in-out;`
`  opacity: 0.5;`
`  filter: grayscale(80%);`
`  cursor: wait;`
`}`

Efeknya instan dan kacau. Bukan hanya target di panggung yang mulai terkulai lemas, tapi *semua* orang di lapangan – penonton, panitia, penjual es cincau – mulai merasakan kantuk luar biasa. Gerakan mereka melambat drastis, warna-warna di sekitar mereka tampak memudar menjadi abu-abu, dan kursor imajiner di benak mereka seolah berubah menjadi ikon jam pasir.

Lebih buruk lagi, efeknya tampaknya menular ke perangkat elektronik. Laptop para peserta mulai melambat. Layar proyektor meredup dan menampilkan pembaruan dengan jeda yang menyiksa. Bahkan sound system mulai mengeluarkan suara 'kresek' yang lebih lambat dan dalam, seperti dengkuran mesin.

Kampung Sintaks Merdu terancam lumpuh dalam tidur kolektif yang disebabkan oleh satu Selektor Universal yang terlalu ambisius. Orang-orang mulai bersandar satu sama lain, menguap serempak. Kambing Bedul sudah tertidur pulas, mendengkur dengan suara mirip modem dial-up.

Pak Guntur, yang sedikit kebal karena paparan terus-menerus, menyadari bahaya ini. Ia harus melakukan sesuatu. Ia teringat radio tuanya dan frekuensi aneh itu. Mungkin ini saatnya mencoba ide gilanya.

## ## Frekuensi Reset dan Ketenangan Akhir

Dengan sisa-sisa kesadarannya, Pak Guntur berlari pulang, gerakannya terasa lambat seperti animasi CSS dengan durasi terlalu panjang. Ia menerobos masuk ke ruang kerjanya, mengabaikan Bu Lilis yang setengah tertidur di depan televisi yang menampilkan gambar statis abu-abu.

Ia menyalakan radio tua itu. Suara desisan memenuhi ruangan. Dengan tangan gemetar, ia memutar kenop frekuensi ke ujung kanan, ke area yang biasanya hanya menghasilkan suara aneh. Kali ini, alih-alih suara berkumur atau desisan ombak digital, radio itu mengeluarkan suara yang berbeda: nada rendah, jernih, dan berulang, seperti sebuah *reset* yang menenangkan.

Pak Guntur tidak tahu harus berbuat apa. Ia tidak punya "kode reset" untuk situasi ini. Dalam kepanikan, ia melakukan satu-satunya hal yang terpikirkan: ia mulai membacakan kode CSS paling dasar dan fundamental yang ia tahu, menyuarakannya ke arah mikrofon radio (meskipun radio itu tidak punya mikrofon, tapi logika sudah lama meninggalkan kampung ini).

"`:root {`"
"`  --warna-dasar: #ffffff; /* Putih Bersih */`"
"`  --font-utama: 'system-ui', sans-serif; /* Biarkan Sistem yang Urus */`"
"`  all: initial; /* Kembali ke Awal */`"
"`}`"
"`* { all: unset; /* Batalkan Semuanya! */ }`"

Ia mengulang baris `all: initial;` dan `all: unset;` berkali-kali, suaranya bercampur dengan nada aneh dari radio. Entah bagaimana, radio itu tampak mengamplifikasi kata-katanya, menyiarkannya bukan hanya sebagai suara, tetapi sebagai... niat. Niat untuk mereset.

Perlahan, keajaiban (atau keanehan kuantum, tergantung sudut pandang) terjadi. Di lapangan desa, orang-orang mulai bergerak normal. Warna-warna kembali cerah. Kursor imajiner di kepala mereka kembali menjadi panah standar. Laptop-laptop kembali responsif. Sound system berhenti mendengkur dan kembali ke bunyi 'kresek' normalnya.

Agus "Asterisk" terbangun dengan bingung, melihat kode di layarnya seolah itu adalah artefak alien. Kambing Bedul mengembik kaget, terbangun dari mimpi indahnya tentang padang rumput `borderless`.

Kembali di rumahnya, Pak Guntur mematikan radio itu. Nada aneh berhenti, digantikan desisan statis biasa. Ia terduduk lemas. Entah apa yang baru saja terjadi, tapi kekacauan Selektor Universal telah diatasi.

Kehidupan di Kampung Sintaks Merdu kembali normal, atau setidaknya, 'normal' menurut standar mereka. Kontes dibatalkan, Komunitas "Kode Keras Kepala" memutuskan untuk fokus pada proyek yang lebih aman, seperti membuat standar komentar kode yang puitis.

Pak Guntur, meskipun enggan, dielu-elukan sebagai pahlawan lokal. Ia kini dikenal sebagai "Pawang Sintaks" atau "Maestro Ninabobo CSS". Ia bahkan mendapat beberapa tawaran pekerjaan aneh, termasuk dari sebuah perusahaan kasur yang ingin ia merancang "Website yang Menjamin Mimpi Indah" dan dari seorang peternak lele yang ingin kode CSS untuk membuat lelenya tidak terlalu agresif.

Bu Lilis terus menggunakan potongan `NinnaBobo.css` untuk ayam dan keripiknya, dengan hasil yang masih bervariasi namun menghibur. Joko "Si Pengulang" kini tidur lebih teratur, meskipun kadang-kadang ia mengigaukan properti CSS seperti `margin: auto;` atau `padding-bottom: 10px;`.

Pak Guntur sendiri mencoba mengurangi kebiasaan membaca kode keras-keras. Ia menemukan bahwa mendengarkan musik keroncong ternyata cukup efektif untuk debugging, dan jauh lebih kecil kemungkinannya untuk secara tidak sengaja memformat ulang realitas atau menidurkan seluruh kampung. Namun, radio tua itu tetap ada di sudut ruang kerjanya, sesekali mendesiskan rahasia sintaksis alam semesta, menunggu untuk disetel kembali ke frekuensi yang tepat. Dunia web mungkin logis, tapi dunia nyata, terutama di Kampung Sintaks Merdu, jelas ditulis dengan kode sumber yang jauh lebih... fleksibel.

---
**Illustration:** "A slightly stressed Indonesian man (Pak Guntur) wearing glasses and a batik shirt, standing nervously in front of an old, tube-powered radio that emits a soft, calming blue glow. He's holding a laptop open, displaying CSS code like `.sleepy-div { opacity: 0.7; transition: all 2s ease-in; }`. Around him, several chickens are peacefully asleep on the floor in oddly neat, aligned positions, as if affected by `display: flex;`."