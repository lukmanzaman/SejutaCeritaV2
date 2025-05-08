# Hidangan Penutup Berbasis Kelas

### Undangan yang Mencurigakan dan Taplak Meja yang Aneh

Semua berawal dari undangan makan malam. Bukan undangan biasa via WhatsApp atau telepon basa-basi, melainkan selembar kartu tebal berwarna krem pucat yang diselipkan di bawah pintu rumah Budi, lengkap dengan *font* yang tampak dipilih dengan sangat hati-hati (mungkin Garamond, pikir Budi, atau jangan-jangan Georgia?). Pengirimnya adalah Bambang, tetangga sebelah yang baru dikenalnya beberapa minggu, seorang pria yang pembawaannya tenang namun sorot matanya menyimpan antusiasme yang agak... terstruktur.

Undangan itu sendiri sudah aneh. Selain detail waktu dan tempat (rumah Bambang, pukul tujuh malam), ada catatan kaki kecil di bagian bawah: "*P.S. Harap konfirmasi kehadiran Anda dengan mengirimkan sinyal `HTTP POST` ke server kami, atau cukup balas 'Ya' saja jika Anda tidak familiar dengan protokol tersebut.*" Budi, yang pemahamannya tentang internet terbatas pada membuka Facebook dan sesekali mencari resep ayam kecap, hanya membalas "Ya, datang" via SMS, merasa sedikit terintimidasi.

Malam itu, Budi datang tepat waktu. Pintu dibuka oleh Sri, istri Bambang, seorang wanita dengan senyum tipis yang tampak menyimpan cadangan sarkasme tak terbatas. "Ah, Budi. Silakan masuk. Jangan kaget kalau suasananya agak... *well-defined* malam ini," katanya, mengantar Budi ke ruang makan.

Hal pertama yang Budi perhatikan adalah meja makan. Bukan meja makannya itu sendiri, yang tampak seperti meja kayu jati standar, melainkan apa yang ada *di atasnya*. Taplak mejanya berwarna putih bersih, tetapi dengan garis-garis tipis berwarna abu-abu yang membentuk semacam *grid* atau kotak-kotak presisi. Di setiap persimpangan garis, ada titik kecil berwarna biru muda. "Taplak meja baru, Sri?" tanya Budi, mencoba memecah keheningan.

"Oh, ini? Bukan. Ini *framework*," jawab Bambang yang tiba-tiba muncul dari dapur, membawa nampan berisi gelas. "Kami sedang mencoba menerapkan *responsive design* pada tata letak meja makan. Taplak ini membantu memastikan *alignment* dan *padding* yang konsisten antar *elements*."

Budi hanya bisa mengangguk, otaknya mencoba mencerna kata-kata seperti *framework*, *responsive design*, *alignment*, *padding*, dan *elements* dalam konteks taplak meja dan gelas. Mungkin ini semacam istilah baru dalam dunia tata boga, pikirnya naif.

### Struktur Dokumen Makanan dan Konflik Selektor

Makanan pun mulai disajikan. Nasi putih diletakkan di tengah piring Budi, membentuk gundukan sempurna. "Ini adalah *main content container* kita," jelas Bambang. Kemudian, ayam goreng diletakkan di sebelah kiri nasi. "Kita beri `float: left` untuk *item* ayam ini." Lalu, tumis kangkung diletakkan di sebelah kanan. "Dan ini `float: right`. Perhatikan *margin*-nya agar tidak terjadi *overlap*."

Sambal ditaruh dalam wadah kecil terpisah di atas nasi. "Ini adalah *child element* dari *main content*, posisinya `absolute` relatif terhadap *parent container*-nya," tambah Bambang, menatap piring Budi dengan saksama seolah sedang memeriksa *source code*.

Sri hanya mendesah pelan. "Makan saja, Budi. Jangan terlalu dipikirkan *markup*-nya. Rasanya tetap sama kok, kecuali kalau Bambang lupa menambahkan garam karena sibuk mengatur *z-index* kerupuk."

Joko, anak remaja mereka yang duduk di seberang Budi, tampak lebih tertarik pada ponselnya. Sesekali ia bergumam, "Gacha lagi ampas..."

Budi mencoba makan dengan hati-hati, takut merusak 'tata letak' yang sudah diatur sedemikian rupa. Ia mengambil sedikit ayam (`float: left`), lalu sedikit nasi (`main content`), dan sedikit sambal (`child element, position: absolute`). Rasanya memang enak, tapi pengalaman makannya terasa seperti sedang mengikuti ujian praktik menata balok.

Masalah dimulai ketika Sri menambahkan semangkuk sayur asem ke tengah meja. "Ini *global element*, bisa diakses oleh semua *user*," kata Sri dengan nada datar.

Bambang mengerutkan dahi. "Sri, sudah kubilang, sayur asem itu seharusnya masuk dalam *div* tersendiri dengan *class* 'lauk-tambahan'. Menaruhnya di tengah tanpa *container* yang jelas akan merusak *flow* dokumen meja!"

"Oh, maaf. Aku lupa menambahkan `<div class="lauk-tambahan" style="display: block; margin: auto;">` sebelum meletakkannya," balas Sri, nadanya terdengar seperti sedang membaca mantra yang sangat membosankan.

"Masalahnya bukan hanya itu!" sergah Bambang, suaranya sedikit meninggi. "Warnanya! Kuah sayur asem ini terlalu mencolok! Ini mengganggu *color palette* yang sudah kita sepakati. Ini seperti menggunakan warna `#FF0000` terang di tengah desain monokromatik! Kamu sengaja menggunakan `!important` pada resep ini, ya?"

Budi tersedak kerupuknya. `!important`? Apa itu bumbu rahasia baru?

"Dengar, Mas," kata Sri, meletakkan sendoknya. "Ini sayur asem. Warnanya memang begini. Kalau mau warnanya kalem, ya jangan masak sayur asem. Masak saja gudeg, itu warnanya lebih *muted*."

"Bukan begitu cara kerjanya! Kita harus konsisten! Bagaimana kalau nanti ada *update* tema meja makan? Semua bisa berantakan kalau ada satu elemen yang tidak mengikuti *stylesheet*!" Bambang tampak benar-benar panik. Ia mulai menggeser-geser mangkuk sayur asem, piring lauk, bahkan gelas minum Budi, sambil bergumam tentang *specificity*, *inheritance*, dan *cascade*.

Joko mendongak dari ponselnya. "Pak, Bu," katanya pelan. "Mungkin... mungkin itu bukan masalah `!important` atau *stylesheet*."

Semua mata tertuju pada Joko.

"Mungkin," lanjut Joko, menunjuk ke arah kaki meja di sisi Bambang. "Kaki mejanya aja yang satu agak pendek, jadi miring. Makanya sayur asemnya kelihatan 'nabrak' ayam goreng."

Hening sejenak. Bambang menatap kaki meja, lalu ke mangkuk sayur asem, lalu ke taplak meja bergarisnya. Wajahnya memerah. Sri menahan tawa. Budi masih mencoba memahami apakah kaki meja yang pendek bisa diatasi dengan perintah `vertical-align: bottom;`.

### Resolusi dan Penyangkalan Tingkat Lanjut

Bambang berdeham. "Ah... iya. Benar juga. Mungkin ada sedikit isu struktural pada *hardware* meja ini. Bukan masalah *software* tata letaknya." Ia segera menyelipkan selembar tisu di bawah kaki meja yang pendek. Meja menjadi stabil. Mangkuk sayur asem kini tampak serasi, atau setidaknya tidak lagi terlihat akan meluncur menimpa ayam goreng.

"Nah, kan," kata Sri. "Kadang solusi paling sederhana itu bukan *refactoring code*, tapi cukup tambahkan *padding* fisik."

Makan malam dilanjutkan dalam suasana yang sedikit canggung, namun jauh lebih tenang. Bambang tidak lagi berkomentar tentang *layout*, meskipun Budi masih bisa melihat matanya sesekali mengamati *grid* di taplak meja dengan cemas.

Saat Budi pamit pulang, Sri mengantarnya ke pintu. "Maaf ya, Budi, kalau agak aneh. Sejak Bambang dirumahkan dari pekerjaannya sebagai *frontend developer* bulan lalu, dia jadi sedikit... terobsesi menerapkan keahliannya di rumah. Minggu lalu dia mencoba membuat sistem *inventory* dapur pakai *database* SQL, tapi malah bikin saya bingung nyari gula."

Budi akhirnya mengerti. Ini bukan tentang tata boga futuristik atau bumbu rahasia bernama `!important`. Ini hanyalah cara seorang pria yang kehilangan pekerjaannya untuk tetap merasa relevan dan memegang kendali, meskipun hanya sebatas tata letak ayam goreng di atas piring.

"Tidak apa-apa, Sri," kata Budi sambil tersenyum tipis. "Setidaknya makanannya enak. Meskipun saya masih belum yakin bagaimana cara memberi *rating* bintang lima dengan sintaks yang benar."

Dalam perjalanan pulang, Budi merenung. Mungkin ada benarnya juga pendekatan Bambang. Hidup ini, seperti halaman web, terkadang memang terasa lebih teratur jika ada *grid*, *padding*, dan *margin* yang jelas. Atau mungkin ia hanya terlalu banyak menghirup aroma sayur asem dan `!important`. Yang jelas, lain kali ia akan membawa bekal sendiri jika diundang makan malam lagi.

---
**Illustration:** "A dinner table scene where a man (Bambang) is frantically trying to arrange food items (chicken, rice, vegetables) on a plate according to grid lines drawn on the tablecloth, using coding gestures. His wife (Sri) looks exasperatedly calm, holding a bowl of brightly colored soup (`!important` sayur asem). Their teenage son (Joko) is ignoring them, engrossed in his phone. The guest (Budi) looks utterly bewildered, holding his fork mid-air, trying to understand the CSS terms being thrown around. The problematic short table leg is subtly visible, propped up by a napkin."