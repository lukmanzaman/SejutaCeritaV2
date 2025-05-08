# Pergulatan Elemen Kacang Panjang

## Penataan Ulang Komposisi Sayuran

Barnaby Kliwon menatap piring di depannya dengan intensitas seorang ahli bedah saraf yang akan memisahkan dua neuron yang terlalu akrab. Di atas piring keramik putih bersih—yang dipilihnya karena memiliki properti `background-color: #FFFFFF` paling murni—terhampar komponen-komponen dasar dari apa yang suatu hari nanti, jika semua berjalan sesuai spesifikasi, akan menjadi Gado-Gado. Namun, saat ini, itu lebih mirip tumpukan elemen HTML yang belum diberi sentuhan Cascading Style Sheets (CSS). Berantakan. Tidak terstruktur. Sebuah penghinaan terhadap desain yang baik.

"Purnomo," kata Barnaby dengan nada datar yang biasanya ia gunakan saat menemukan penggunaan tag `<font>` di kode produksi tahun 2024. "Lihat ini."

Purnomo, teman serumah Barnaby yang sedang asyik mencoba melipat serbet menjadi bentuk angsa (sebuah usaha yang sejauh ini lebih menghasilkan bentuk bebek penyet), mendongak. "Lihat apa, Barn? Tahu? Kentang? Aku lapar."

"Bukan *apa*-nya, Purnomo. Tapi *bagaimana*-nya," desah Barnaby, menunjuk tumpukan sayuran rebus dengan penjepit makanan—alat yang ia sebut sebagai 'Pointer Tool'. "Lihat bagaimana elemen-elemen ini ditempatkan. Tidak ada `margin`. Tidak ada `padding`. Elemen `div.lontong` ini bertabrakan langsung dengan `span.tauge`. Dan lihat `img.kerupuk` itu! `float: none`? Ini anarki visual!"

Purnomo menggaruk kepalanya. "Tapi kan nanti juga diaduk sama bumbu kacang? Semuanya bakal jadi... satu?"

Barnaby tersentak seolah Purnomo baru saja menyarankan menggunakan Comic Sans untuk dokumen legal. "Diaduk? Purnomo, Gado-Gado bukanlah sup kacau balau. Ini adalah antarmuka pengguna kuliner! Setiap elemen harus ditempatkan dengan presisi. Bumbu kacang itu bukan sekadar saus; itu adalah *stylesheet* global yang mengikat semua elemen visual menjadi satu kesatuan yang harmonis. Tapi stylesheet global tidak akan berguna jika struktur HTML dasarnya—dalam hal ini, tatanan sayurannya—sudah rusak sejak awal!"

"Jadi...?" Purnomo bertanya hati-hati, merasakan aura kuliah teknis yang tak terhindarkan mendekat.

"Kita perlu menerapkan CSS yang benar pada Gado-Gado ini," Barnaby menyatakan, matanya berkilat. "Pertama, kita definisikan `container`-nya, yaitu piring ini. Lalu, kita atur `display: flex` untuk elemen-elemen utama seperti lontong, tahu, dan kentang. Untuk sayuran hijau seperti kacang panjang dan kangkung, kita bisa gunakan `display: block` dengan `margin-bottom` yang cukup agar tidak menumpuk."

Ia mengambil sepotong lontong. "Elemen `lontong`, ID #utama. Kita beri `padding: 5px` di sekelilingnya untuk *breathing room*. Tahu dan tempe, kelas `.protein-block`, harusnya `float: left`, tapi mungkin lebih baik pakai Flexbox saja agar *responsive*." Barnaby bergumam, lebih pada dirinya sendiri. "Bagaimana dengan `border-radius` untuk kentang rebus? 8px? Terlalu modern? Mungkin 4px sudah cukup untuk kesan 'tradisional tapi rapi'."

Purnomo hanya bisa menatap kosong. Perutnya mulai mengeluarkan bunyi-bunyian yang terdengar seperti *runtime error*.

## Debugging Bumbu Kacang dan Konflik Spesifisitas

Masalah sesungguhnya muncul saat Barnaby mulai mempersiapkan bumbu kacang. Baginya, ini adalah bagian paling krusial: mendefinisikan *stylesheet* utama.

"Purnomo, coba cicipi *prototype* bumbu ini," kata Barnaby sambil menyodorkan sendok kecil berisi saus kacang berwarna cokelat keemasan.

Purnomo mencicipi. "Enak, Barn. Agak kurang pedas sedikit?"

"Kurang pedas?" Barnaby mengerutkan dahi. "Itu bukan bug, itu fitur. Pedasnya diatur via *utility class* terpisah, yaitu sambal. Ini adalah prinsip *separation of concerns*. Bumbu kacang utama harus fokus pada `font-family`... maksudku, `flavor-profile` dasar: manis, gurih, sedikit asam. Pedas adalah *modifier*."

Ia kembali ke cobeknya. "Masalahnya ada pada *selector specificity*. Aturan `.rasa-gurih` dari kacang tanah tampaknya menimpa aturan `.rasa-manis` dari gula merah. Aku perlu menambahkan `!important` pada properti manisnya, tapi itu terasa seperti *hack*." Barnaby menggeleng. "Tidak, cara yang benar adalah merefaktor *selector*-nya. Mungkin dengan menambahkan ID unik pada gula merah, `#gula-jawa-utama`?"

Purnomo, yang sudah menyerah pada angsa serbetnya dan kini hanya membuatnya menjadi bola kusut, bertanya, "Kenapa nggak ditambahin cabai saja sedikit lagi?"

"Purnomo, ini bukan soal menambahkan cabai!" seru Barnaby frustrasi. "Ini soal menjaga integritas kode... eh, resep! Jika kita mulai menambahkan properti secara sembarangan, kita akan berakhir dengan *spaghetti code*... maksudku, *spaghetti sauce*... Ah, sudahlah!"

Ia memutuskan untuk mengambil pendekatan lain. "Baiklah, kita akan gunakan pendekatan *cascading*. Gula merah sebagai *base style*, kacang tanah sebagai *layer* di atasnya, lalu bawang putih dan kencur sebagai *pseudo-elements* `:before` dan `:after` untuk aroma."

Proses pembuatan bumbu kacang berlangsung selama satu jam berikutnya, diwarnai gumaman Barnaby tentang `variable scope` untuk tingkat keasinan garam dan apakah `opacity` terasi sudah cukup rendah agar tidak mendominasi `background-blend-mode` keseluruhan.

## Render Akhir dan Validasi W3C (Warung Tiga Cucu)

Akhirnya, setelah melalui proses *refactoring* dan *debugging* yang melelahkan, Gado-Gado versi Barnaby Kliwon siap disajikan. Setiap elemen tertata rapi di atas piring. Lontong memiliki `padding` yang konsisten. Tahu dan tempe tersusun dalam `grid` yang simetris. Tauge dan kacang panjang memiliki `line-height` yang pas. Bahkan kerupuk pun diberi `box-shadow` halus (secara metaforis, tentu saja). Bumbu kacang dituangkan dengan hati-hati, mengikuti alur `gradient` yang telah ditentukan.

"Nah," kata Barnaby bangga. "Ini adalah Gado-Gado yang valid W3C... eh, maksudku, Warung Tiga Cucu—standar tertinggi Gado-Gado di kompleks ini."

Purnomo menatap mahakarya itu. Memang terlihat rapi. Sangat rapi. Mungkin terlalu rapi. Setiap komponen tampak terisolasi dalam `div`-nya masing-masing.

"Jadi... boleh dimakan sekarang?" tanya Purnomo penuh harap.

"Tentu," jawab Barnaby. "Tapi ingat, aduklah sesuai *grid system* yang telah saya rancang. Jangan sampai merusak *layout*-nya."

Purnomo mengambil sendok. Ia mencoba mengikuti alur `flex-direction: column` yang tampaknya tersirat dalam penataan itu, tapi rasa laparnya mengalahkan kepatuhannya pada aturan desain. Dengan satu gerakan cepat, ia mengaduk seluruh isi piring menjadi satu kesatuan cokelat yang indah dan berantakan.

Barnaby memejamkan mata, menarik napas dalam. "Ya sudahlah," gumamnya. "Mungkin ini bisa dianggap sebagai *minified version*."

Purnomo, sambil mengunyah dengan nikmat, hanya bisa mengangkat bahu. Baginya, satu-satunya CSS yang penting adalah Cukup Sedap Sekali. Dan Gado-Gado ini, terlepas dari segala kerumitan teoritisnya, memenuhi kriteria itu dengan sempurna. Mungkin Barnaby, dengan segala kerumitannya, secara tidak sengaja telah menciptakan *framework* Gado-Gado yang paling lezat, meskipun paling tidak praktis, di dunia.

---
**Illustration:** "A plate of meticulously arranged gado-gado where each ingredient (tofu cubes, lontong slices, bean sprouts, boiled potato circles) is separated by visible grid lines or glowing padding space, looking like a wireframe UI design. A bottle of peanut sauce next to it is labeled 'Global Stylesheet (peanut-sauce.css)'. A confused man with a fork hesitates to eat it, while another man in chef's hat proudly points at it with a laser pointer, showing CSS code bubbles floating above each ingredient like `div.tofu { float: left; margin: 10px; }`. The scene is brightly lit and slightly surreal."