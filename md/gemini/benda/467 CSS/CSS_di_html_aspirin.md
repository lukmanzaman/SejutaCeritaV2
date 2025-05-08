# Kegentingan Penyelarasan Pinggiran Universal

## Di Mana Sakit Kepala Bukan Sekadar Sakit Kepala

Budi Pekerti terbangun dengan sensasi yang familiar namun tidak menyenangkan: kepalanya terasa seperti baru saja digunakan sebagai arena gulat antara dua badak yang sangat antusias, dan salah satu badak itu mungkin baru saja memenangkan sabuk juara dengan membenturkan kepalanya ke dinding berulang kali. Ini adalah sakit kepala level "Aku-butuh-aspirin-sekarang-atau-aku-akan-mencoba-menggunakan-kepalaku-sebagai-palu".

Dengan mengerang—sebuah suara yang secara akustik bisa dideskripsikan sebagai perpaduan antara pintu gudang berkarat dan kucing yang sangat kecewa—Budi mencoba bangkit dari tempat tidur. Atau lebih tepatnya, ia mencoba untuk tidak *terlempar* dari tempat tidur. Kasurnya, tampaknya, telah memutuskan pagi ini untuk menerapkan properti `position: absolute; top: -50px; left: 20%;` relatif terhadap lantai kamar tidurnya. Ini berarti ia sekarang melayang sekitar setengah meter di udara dan sedikit miring ke kiri, membuat upaya untuk bangun menjadi latihan keseimbangan yang berbahaya.

"Oh, bukan lagi," gumam Budi, berhasil mendaratkan kakinya di lantai dengan bunyi gedebuk yang kurang anggun. Lantai, syukurlah, masih mempertahankan `position: static;` standarnya. Setidaknya ada satu hal yang normal.

Ia berjalan sempoyongan menuju kamar mandi, instingnya berteriak mencari kotak P3K dan pil putih kecil penyelamat hidup yang dikenal sebagai Aspirin. Namun, pintu kamar mandi menolak untuk bergerak. Ia mendorong. Ia menarik. Ia bahkan mencoba sedikit menggoyangkannya, berharap engselnya hanya sedikit macet. Tidak ada hasil.

Sebuah catatan kecil tertempel di pintu, ditulis dengan font *Comic Sans* yang menyakitkan mata (sebuah kejahatan estetika tersendiri). Bunyinya:

**PERINGATAN: ELEMEN PINTU**
Properti `margin-right: -100%;` sedang aktif. Tidak dapat dibuka karena bertabrakan dengan elemen dinding tetangga (`overflow: hidden;`). Harap ajukan Formulir Perubahan Properti 7B-Omega ke Departemen Penyelarasan Tata Letak sebelum pukul 09:00.

Budi menatap catatan itu. Kemudian ke pintu. Kemudian kembali ke catatan. Sakit kepalanya berdenyut lebih keras. "Departemen Penyelarasan Tata Letak?" bisiknya. "Sejak kapan rumahku punya departemen?"

Ini adalah masalah yang semakin sering terjadi belakangan ini. Dunianya tampaknya perlahan-lahan menyerah pada semacam logika desain web yang gila. Semuanya diatur oleh aturan yang membingungkan tentang *padding*, *margin*, *float*, dan *z-index*. Kemarin, cangkir tehnya memutuskan untuk `float: left;` tepat di tengah ruang tamu, menolak untuk dipindahkan kecuali Budi menerapkan `clear: both;` pada karpet di bawahnya.

"Baiklah," kata Budi pada dirinya sendiri, mencoba menenangkan denyutan di pelipisnya. "Aspirin dulu. Baru urus birokrasi pintu."

Ia berbalik menuju dapur, tempat ia biasanya menyimpan persediaan Aspirin darurat. Namun, perjalanannya terhalang oleh sofa ruang tamu, yang pagi ini memutuskan untuk memiliki `display: block; width: 100vw;`, secara efektif memblokir seluruh lorong.

"Serius?" erang Budi. Ia mencoba memanjat sofa, tetapi permukaan kainnya anehnya licin, seolah-olah dilapisi `background-image: url('images/lendir-siput.png'); repeat: tile;`. Ia tergelincir kembali dengan bunyi *plop* yang menyedihkan.

Sakit kepalanya kini mencapai level "Aku-mungkin-akan-mulai-berbicara-dengan-perabotan". Ia melirik lampu gantung, yang berkedip-kedip dengan pola aneh. Sebuah inspeksi lebih dekat mengungkapkan catatan lain yang tertempel di saklarnya: `animation: blink 1s infinite; @keyframes blink { 50% { opacity: 0; } }`.

"Fantastis," gumam Budi. "Setidaknya kedipannya konsisten."

Ia memutuskan untuk mencoba rute alternatif: melalui jendela ruang makan. Untungnya, jendela itu tampaknya hanya memiliki `border: 1px solid #ccc;` standar. Ia membukanya dan melangkah keluar ke halaman belakang, hanya untuk mendapati dirinya berdiri di atas rumput yang tingginya tidak seragam secara aneh. Beberapa bagian setinggi mata kaki, sementara yang lain hampir tidak terlihat.

Seorang pria berkacamata tebal dengan setelan abu-abu kusam sedang berlutut di rumput, mengukur setiap helai dengan penggaris logam. Ia mendongak saat Budi mendekat.

"Selamat pagi!" kata pria itu dengan nada ceria yang tidak cocok dengan penampilannya yang kaku. "Inspektur Gutter dari Departemen Penyelarasan Tata Letak, divisi Pertamanan. Sedang memastikan properti `line-height` halaman Anda sesuai standar."

"Line-height?" tanya Budi, sambil memegangi kepalanya. "Ini rumput!"

"Tepat sekali!" seru Inspektur Gutter. "Dan setiap elemen visual di properti ini harus mematuhi Spesifikasi Kaskade Universal. Rumput Anda ini, terus terang saja, agak... *semrawut*. Beberapa helai memiliki `line-height: 1.5;`, sementara yang lain jelas-jelas `line-height: 0.8;`. Ini menciptakan inkonsistensi visual yang tidak dapat diterima!"

"Aku hanya butuh Aspirin," kata Budi putus asa. "Kepalaku rasanya mau meledak."

Inspektur Gutter mengerutkan kening. "Aspirin? Apakah itu properti CSS baru? Saya belum menerima memo tentang itu. Apakah itu bagian dari *Grid* atau *Flexbox*?"

Budi menghela napas panjang. Ini tidak akan mudah. "Itu obat. Untuk sakit kepala."

"Ah, sakit kepala!" Wajah Inspektur Gutter bersinar. "Apakah Anda sudah mencoba menyesuaikan `viewport meta tag` Anda? Seringkali sakit kepala disebabkan oleh *rendering* yang tidak tepat pada perangkat dengan resolusi berbeda. Atau mungkin ada masalah dengan `font-kerning` di korteks visual Anda?"

"Aku hanya butuh pil!" pekik Budi, sedikit terlalu keras.

Inspektur Gutter mundur selangkah, tampak tersinggung. "Pil? Sungguh tidak elegan. Solusi yang kasar. Mengapa tidak mencoba pendekatan yang lebih... *terstruktur*? Saya sarankan Anda berkonsultasi dengan Nyonya Inline-Block di ujung jalan. Dia ahli dalam 'elemen farmasi tersembunyi'."

## Perburuan Pil yang Tak Terlihat

Nyonya Inline-Block tinggal di rumah yang tampak normal dari luar, kecuali fakta bahwa pintunya tampak sedikit keluar dari bingkainya, seolah-olah memiliki `margin-left: 15px;` yang tidak perlu. Budi mengetuk.

Pintu terbuka sedikit, memperlihatkan seorang wanita dengan rambut ditata seperti tumpukan `<span>` yang tidak beraturan. Matanya menyipit curiga.

"Ya?" desisnya. Suaranya terdengar seperti *stylesheet* yang di-minify.

"Saya... uh... mencari Aspirin?" kata Budi ragu-ragu. "Inspektur Gutter yang menyarankan saya."

Mata Nyonya Inline-Block melebar sesaat, lalu kembali menyipit. "Aspirin, ya? Barang langka akhir-akhir ini. Terutama yang asli, bukan yang generik dengan `border-radius` jelek itu." Ia memberi isyarat agar Budi masuk.

Interior rumahnya adalah kekacauan tata letak yang membingungkan. Perabotan tampak ada di sana, tetapi tidak sepenuhnya. Sebuah meja kopi, misalnya, bisa dirasakan jika Budi meraba-raba udara di tempat yang seharusnya, tetapi tidak terlihat.

"Properti `visibility: hidden;`," jelas Nyonya Inline-Block, melihat kebingungan Budi. "Masih memakan ruang, tentu saja, tapi tidak mengganggu pemandangan. Efisien."

Ia membawa Budi ke dapur, yang lebih membingungkan lagi. Stoples dan wadah tampak kosong, tetapi ketika Nyonya Inline-Block meraih ke dalamnya, ia mengeluarkan... yah, Budi tidak yakin apa itu, karena tangannya juga tampak menerapkan `opacity: 0.5;` saat berada di dalam wadah.

"Ini dia," kata Nyonya Inline-Block, meletakkan sesuatu yang tak terlihat namun terasa seperti pil kecil di telapak tangan Budi. "Aspirin kualitas terbaik. Properti `display: none;` pada lapisan luarnya, jadi tidak ada yang bisa melihatnya. Tapi percayalah, isinya manjur. Efek `transition: pain-relief 0.5s ease-in-out;` dijamin."

Budi menatap tangannya yang kosong. "Bagaimana cara meminumnya?"

"Telan saja," kata Nyonya Inline-Block tidak sabar. "Apa lagi? Jangan bilang kau mau menambahkan `box-shadow` dulu?"

Dengan perasaan skeptis yang luar biasa, Budi menelan pil tak terlihat itu. Anehnya, ia bisa merasakan sesuatu meluncur di tenggorokannya. Ia menunggu. Sakit kepalanya masih berdenyut.

"Mungkin butuh waktu," kata Nyonya Inline-Block. "Atau mungkin *cache* browser Anda perlu dibersihkan?"

Budi hanya bisa mengerang.

## Pencerahan yang Terlambat

Saat berjalan pulang (kali ini ia memutuskan untuk memanjat sofa `width: 100vw;` dengan tekad baja, mengabaikan lapisan lendir imajiner), sebuah pikiran aneh melintas di benak Budi. Bagaimana jika masalahnya bukan dunia yang rusak? Bagaimana jika masalahnya adalah dia yang mencoba menerapkan logika lamanya pada sistem baru yang absurd ini?

Bagaimana jika sakit kepalanya bukan disebabkan oleh kurangnya Aspirin, tetapi oleh penolakannya untuk menerima bahwa pintu *bisa* memiliki `margin-right: -100%;` atau bahwa rumput *membutuhkan* `line-height` yang konsisten?

Ia berhenti di depan pintu kamar mandinya yang masih membandel. Alih-alih mendorong atau menarik, ia hanya berdiri di sana, menatap catatan Comic Sans itu. Ia menarik napas dalam-dalam.

"Baiklah," katanya pada pintu (dan mungkin pada alam semesta secara umum). "Kau menang. `Margin-right: -100%;` itu... pilihan desain yang menarik. Aku yakin ada alasannya."

Anehnya, saat ia menerima kekonyolan itu, sesuatu terjadi. Pintu itu tidak bergerak. Tidak ada yang berubah secara fisik. Tetapi denyutan di kepalanya mulai mereda. Bukan hilang sama sekali, tapi berkurang menjadi dengungan latar yang bisa ditoleransi.

Ia kembali ke kamarnya. Kasurnya masih melayang secara aneh. Ia duduk di tepinya, membiarkan kakinya menggantung. Ia melihat ke luar jendela, ke halaman belakang tempat Inspektur Gutter masih sibuk mengukur rumput.

Mungkin Aspirin bukanlah jawabannya. Mungkin tidak ada jawaban sama sekali. Mungkin intinya adalah berhenti mencari jawaban dan mulai menerima pertanyaan-pertanyaan aneh yang diajukan dunia ini. Seperti, "Mengapa cangkir teh saya membutuhkan `clear: both;`?"

Sambil tersenyum tipis untuk pertama kalinya pagi itu, Budi memutuskan ia akan mencoba membuat secangkir teh. Bahkan jika cangkirnya memutuskan untuk melayang lagi. Setidaknya kali ini, ia tidak akan terlalu terkejut. Sakit kepalanya kini hanya sebatas `font-weight: bold;`, bukan lagi `text-transform: uppercase; font-size: 3em; color: red;`. Sebuah peningkatan, bagaimanapun juga.

---
**Illustration:** "A man with a headache sits resignedly on a bed floating awkwardly mid-air due to 'position: absolute;'. Outside his window, a fussy inspector in a suit meticulously measures blades of grass with a ruler, checking their 'line-height'. The overall style is whimsical, slightly chaotic, resembling a surreal webpage layout gone wrong."