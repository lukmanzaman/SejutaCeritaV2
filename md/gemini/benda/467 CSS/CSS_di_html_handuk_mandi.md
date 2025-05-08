# Kode Biru Handuk Kuning

## Tentang CSS dan Benda Lembap Lainnya

Barnaby "Bar" Chumley adalah seorang pria yang percaya pada keteraturan. Bukan keteraturan jenis "jangan menumpahkan saus spageti di dasi saat wawancara kerja", melainkan jenis keteraturan yang lebih fundamental, lebih algoritmik. Baginya, alam semesta beroperasi berdasarkan seperangkat aturan gaya yang elegan dan dapat diprediksi, mirip sekali dengan Cascading Style Sheets (CSS) yang ia gunakan sehari-hari untuk menata kekacauan digital yang dikenal sebagai World Wide Web. Jika sebuah elemen `div` bisa diatur `padding`-nya, `margin`-nya, dan `border-radius`-nya dengan presisi piksel, mengapa, oh mengapa, handuk mandinya tidak bisa?

Pertanyaan ini bukanlah sekadar renungan filosofis sambil lalu. Bagi Bar, ini adalah masalah praktis yang mendesak, sebuah *bug* dalam *rendering engine* realitas kamar mandinya. Handuk mandi barunya, sebuah benda berwarna kuning cerah yang dibelinya karena sedang diskon 70% (sebuah anomali statistik yang sulit ia abaikan), adalah sumber frustrasinya. Handuk itu terlalu... *fluffy*. Terlalu menyerap. Terlalu tidak terstruktur. Setiap kali selesai digunakan dan digantung, ia melambai-lambai dengan cara yang sangat tidak `block-level element`. Ia lebih mirip `inline element` yang kehilangan `display property`-nya.

"Ini tidak bisa diterima," gumam Bar pada suatu Selasa pagi, sambil menatap handuk kuning itu dengan intensitas yang biasanya ia cadangkan untuk kode JavaScript yang menolak bekerja di Internet Explorer 6 (hantu digital yang masih menghantui mimpi buruknya). "Handuk ini membutuhkan *refactoring*."

## Implementasi Struktur pada Serat

Maka dimulailah Proyek Handuk Kuning. Tujuannya: menerapkan prinsip-prinsip dasar CSS pada objek tekstil lembap. Langkah pertama adalah mendefinisikan *box model*-nya. Bar mengeluarkan pita pengukur laser dan jangka sorong digitalnya.

"Baiklah, Handuk," katanya pada benda mati berwarna kuning itu, "mari kita tentukan `width` dan `height` efektifmu saat dalam keadaan *idle*, yaitu tergantung."

Setelah serangkaian pengukuran yang cermat, disertai gumaman tentang `viewport units` dan `aspect ratio`, Bar mulai bereksperimen dengan lipatan. Lipatan pertama, jelas, harus memiliki `margin-bottom` yang konsisten. Ia mencoba berbagai teknik: lipatan tiga klasik (`display: block;`), gulungan sushi (`border-radius: 50%; overflow: hidden;`), bahkan lipatan origami angsa yang ambisius (`transform: rotate(45deg) skew(-10deg, -10deg);`, yang dengan cepat ia tinggalkan karena menghasilkan sesuatu yang lebih mirip bebek tertabrak).

Bu Sulis, tetangga sebelah apartemennya yang memiliki kemampuan misterius untuk muncul kapan saja dengan membawa semangkuk rendang atau pertanyaan tentang cara kerja remot TV, kebetulan lewat saat pintu kamar mandi Bar sedikit terbuka. Ia melihat Bar sedang menyemprotkan sesuatu dari kaleng ke handuk kuning yang terlipat kaku di atas meja setrika darurat.

"Eh, Mas Bar lagi ngapain toh? Kok handuknya disemprot obat nyamuk?" tanya Bu Sulis, alisnya terangkat.

Bar menoleh, matanya bersinar dengan semangat seorang ilmuwan gila yang baru saja berhasil membuat roti panggang terbang. "Ini bukan obat nyamuk, Bu Sulis! Ini larutan kanji modifikasi. Saya sedang mencoba menerapkan properti `position: sticky;` pada lipatan teratas, agar ia tetap *fixed* relatif terhadap *viewport* rak handuk, tapi hanya setelah melewati *scroll threshold* tertentu... secara metaforis, tentu saja."

Bu Sulis hanya mengangguk pelan, ekspresinya campuran antara kebingungan dan kekhawatiran. "Oh, gitu ya, Mas. Kirain mau bikin kaku biar bisa buat gebuk tikus. Ya sudah, ini ada rendang sedikit." Ia meletakkan mangkuk di ambang pintu dan berlalu, mungkin untuk memeriksa apakah kucingnya mulai mencoba membayar tagihan listrik.

Upaya Bar berlanjut. Ia mencoba menggunakan penjepit jemuran sebagai `pseudo-elements` (`::before` dan `::after`) untuk menandai batas lipatan. Ia bahkan sempat berpikir untuk menulis *media query* di label handuk menggunakan spidol permanen, agar lipatannya bisa beradaptasi tergantung pada tingkat kelembapan udara, tapi ia sadar itu mungkin sedikit berlebihan. Mungkin.

## Konflik Render yang Tak Terhindarkan

Puncak dari eksperimen ini terjadi pada Kamis pagi. Bar, setelah begadang semalaman mencoba menyempurnakan `box-shadow` pada lipatan handuk (menggunakan campuran tepung jagung dan arang aktif), akhirnya berhasil menciptakan apa yang ia anggap sebagai Lipatan Definitif™. Handuk itu berdiri tegak di rak, kaku seperti papan, lipatannya presisi hingga milimeter, warnanya kuning cerah yang nyaris agresif. Itu adalah mahakarya CSS fisik.

Dengan perasaan puas, Bar masuk ke pancuran. Air hangat, sabun, rutinitas pagi. Lalu tiba saatnya mengeringkan badan. Ia meraih Handuk Kuning yang Telah Dioptimalkan.

Saat itulah *rendering engine* realitas memutuskan untuk membalas.

Handuk itu terasa aneh. Kaku, ya, tapi bukan hanya kaku. Permukaannya terasa... licin. Seperti plastik murah. Saat Bar mencoba menggosokkannya ke kulitnya, tidak ada air yang terserap. Sama sekali. Nol. Handuk itu hanya mendorong air berkeliling di kulitnya seperti pel di lantai keramik. Ia mencoba lagi, lebih keras. Handuk itu tetap menolak menyerap setetes pun air, mempertahankan integritas strukturalnya yang kaku dengan keras kepala.

"Tidak mungkin!" seru Bar, kini basah kuyup dan mulai kedinginan. "Ini melanggar prinsip dasar *user experience* handuk! `Absorption rate`-nya nol! Ini pasti *bug*!"

Dalam kepanikannya, ia memeriksa kembali handuk itu. Ia membolak-baliknya, mencari *syntax error* fisik. Dan saat itulah ia melihatnya. Di sudut bawah, tersembunyi di balik lipatan `border` yang ia buat dengan susah payah, ada sebuah label kecil yang selama ini ia abaikan karena dianggap sebagai *metadata* yang tidak relevan.

Label itu bertuliskan: "Handuk Ajaib Serat Polimer Sintetis X-7. Menyerap SEMUANYA... kecuali air. Jangan dicuci. Jangan disetrika. Jangan diberi kanji. Hindari kontak dengan logika CSS. Buatan PT. Gagal Paham Tekstil."

Bar terpaku. Jadi, bukan *styling*-nya yang salah. *Content*-nya yang memang dari sananya sudah rusak. Handuk itu, benda kuning cerah yang ia siksa dengan teori desain web, memang tidak dirancang untuk mengeringkan manusia. Mungkin untuk menyerap tumpahan minyak industri, atau mungkin kesedihan eksistensial (meskipun Bar tidak percaya pada hal-hal tak terukur seperti itu).

Ia berdiri di sana, basah, dingin, dan dikalahkan oleh sepotong tekstil non-penyerap. Handuk kuning itu, dengan lipatan CSS-nya yang sempurna, tampak mengejeknya dalam diam.

Bar akhirnya mengeringkan badan menggunakan kaus lamanya (yang memiliki `absorption rate` cukup baik, meskipun `padding`-nya agak tidak konsisten). Handuk Kuning itu ia letakkan dengan hati-hati di sudut kamar mandi, sebagai monumen peringatan akan bahaya menerapkan logika digital pada dunia analog yang berantakan dan seringkali tidak masuk akal. Mungkin, pikirnya, beberapa hal memang lebih baik dibiarkan tanpa *stylesheet*. Setidaknya sampai ia bisa menemukan cara untuk menerapkan `!important` pada hukum fisika.

---
**Illustration:** "A man wearing thick glasses and a slightly-too-tight bathrobe is meticulously measuring a bright yellow bath towel with a digital caliper inside a chaotic bathroom. The towel is folded with unnaturally sharp creases, resembling a badly rendered 3D object. Steam rises from a nearby mug labeled 'CSS Fuel'."