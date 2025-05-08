# Protokol Penataan Halaman Manual

## Sebuah Pengantar Mengenai Kerapian dan Kode Sumber Kehidupan

Barnaby Buttercup adalah seorang pria yang percaya pada keteraturan. Bukan jenis keteraturan yang membuat orang merapikan laci kaus kaki berdasarkan gradasi warna—itu terlalu *analog*. Barnaby mendambakan keteraturan digital, jenis yang presisi, bisa diprediksi, dan, yang terpenting, bisa didefinisikan dengan kode. Masalahnya, Barnaby tidak bekerja di lembah silikon yang gemerlap atau startup teknologi yang dinding kantornya dicat warna cerah menyakitkan mata. Barnaby bekerja di Departemen Klasifikasi Dokumen Semi-Penting Tingkat Kelurahan Suka Mundur, sebuah institusi yang kecepatan inovasinya setara dengan pergerakan lempeng tektonik yang sedang malas.

Di departemen ini, puncak teknologi adalah mesin fotokopi yang kadang-kadang bisa menyalin dua sisi tanpa perlu membalik kertas secara manual, sebuah prestasi yang sering dirayakan dengan ritual minum teh tawar kolektif. Namun, di tengah lautan formulir rangkap tiga dan map berwarna beige yang depresif, Barnaby menemukan pelipur lara: sebuah buku tulis bergaris biasa. Baginya, buku tulis ini bukan sekadar tempat mencatat nomor referensi arsip atau daftar belanjaan. Ini adalah kanvasnya, DOM (Document Object Model) pribadinya, yang ia coba tata dengan prinsip-prinsip Cascading Style Sheets (CSS).

"Lihat, Agnes," katanya suatu pagi kepada rekan kerjanya, Agnes Periwinkle, sambil menunjuk baris pertama di buku tulisnya. "Aku sudah menerapkan `padding-top: 10px;` dan `line-height: 1.5;`. Jauh lebih mudah dibaca, kan? Menghindari *kerning* yang buruk."

Agnes, yang sedang sibuk mencoba mengeluarkan teh celup dari cangkirnya tanpa meneteskannya ke laporan inventaris staples, hanya mendengus. "Selama garisnya masih lurus dan tintanya nggak luntur ke halaman sebelah, aku nggak peduli, Barnaby. Ngomong-ngomong, kamu lihat pulpen promosi dari seminar manajemen stres kemarin? Punyaku hilang."

Barnaby, tanpa mengalihkan pandangan dari buku tulisnya, menunjuk ke sebuah pulpen plastik murahan di mejanya. "Pakai saja ini. Aku dapat dua." Pulpen itu memiliki logo absurd berupa otak manusia yang sedang tersenyum sambil berendam di bak mandi.

## Insiden Tak Terduga Properti `background-color`

Semuanya berjalan normal—atau senormal mungkin di Departemen Klasifikasi Dokumen Semi-Penting—selama beberapa minggu. Barnaby dengan tekun mengisi buku tulisnya, sesekali bergumam tentang perlunya menerapkan `border-collapse` pada tabel coretannya atau pentingnya `z-index` agar catatan kakinya tidak tumpang tindih dengan teks utama. Agnes terus kehilangan barang-barang kecil dan mengeluh tentang kualitas teh. Mesin fotokopi terus macet setiap hari Selasa ketiga bulan ganjil.

Lalu, pada suatu Rabu pagi yang lembap, bencana terjadi. Barnaby membuka buku tulisnya untuk mencatat referensi arsip kasus sengketa batas kebun singkong tahun 1987, dan matanya terbelalak ngeri. Halaman yang seharusnya berwarna putih kusam standar pabrik kini memancarkan warna… *papayawhip*. Ya, `papayawhip`, sebuah warna CSS yang anehnya spesifik dan sama sekali tidak punya urusan berada di buku tulis bergaris.

"Tidak mungkin!" seru Barnaby, membuat Agnes tersedak tehnya. "Ada yang meng-override *stylesheet*-ku! Siapa yang berani menambahkan `background-color: papayawhip;` tanpa izin?!"

Agnes mencondongkan tubuh, menyipitkan mata. "Itu kan cuma agak kekuningan, Barnaby. Mungkin lembap semalam?"

"Lembap? Lembap tidak menghasilkan `papayawhip`! Ini jelas deklarasi properti ilegal!" Barnaby membolak-balik halaman dengan panik. "Ya Tuhan! `margin: auto;` juga diterapkan! Lihat, semua tulisanku terpusat secara horizontal! Dan… oh, tidak… `font-family: Comic Sans;`!"

Memang benar. Tulisannya, yang biasanya rapi dengan gaya `font-family: 'Times New Roman', serif;` (setidaknya dalam imajinasinya), kini tampak seperti ditulis oleh anak TK yang terlalu banyak minum sirup batuk, dengan gaya huruf Comic Sans yang ceria namun menyebalkan.

Agnes mengangkat bahu. "Mungkin kamu setengah tidur pas nulis kemarin?"

"Setengah tidur tidak menjelaskan perubahan *rendering engine* fundamental pada medium fisik ini!" pekik Barnaby. "Ini pasti *conflict*! Mungkin ada *stylesheet* global kantor yang baru diterapkan? Aturan baru tentang warna kertas formulir?"

## Debugging Analog dengan Logika Digital

Barnaby menghabiskan sisa hari itu dalam mode *debugging* panik. Dia mencoba menulis `!important` dengan pulpen merah di sebelah setiap baris kode CSS imajiner di margin buku tulisnya. Dia meniup-niup halaman, berharap bisa menghilangkan *cache* yang korup. Dia bahkan mencoba mencari manual HTML & CSS versi cetak di gudang arsip, berharap menemukan solusi untuk "bug rendering halaman statis berbasis selulosa". Yang dia temukan hanyalah setumpuk manual mesin ketik Olivetti dan kalender tahun 1993 bergambar pemandangan Danau Toba.

"Mungkin masalahnya di *selector specificity*?" gumamnya sambil mengamati halaman berwarna `papayawhip`. "Atau mungkin ada *pseudo-element* `::before` atau `::after` yang tidak terlihat tapi mengacaukan *layout*?"

Agnes, yang sudah menyerah mencoba memahami, menyarankan solusi pragmatis. "Kenapa nggak beli buku tulis baru saja?"

Barnaby menatapnya seolah Agnes baru saja menyarankan untuk memformat ulang alam semesta. "Dan kehilangan semua *custom styling* yang sudah kubangun? Tidak bisa! Ini masalah prinsip! Ini tentang integritas struktural dokumen!"

Keesokan harinya, masalahnya semakin parah. Beberapa paragraf kini memiliki `text-decoration: underline wavy red;`, seolah-olah ada pemeriksaan ejaan otomatis yang salah mengira kata "klasifikasi" sebagai kesalahan. Sudut kanan atas halaman mulai melengkung secara misterius, seolah-olah properti `border-top-right-radius: 15px;` telah diterapkan secara gaib.

"Ini gila," desah Barnaby. "Mungkin aku perlu melakukan *hard reset*." Dia memandang teko teh di meja Agnes dengan tatapan penuh perhitungan.

## Konflik Resolusi di Jam Makan Siang

Puncaknya terjadi saat jam makan siang. Barnaby, setelah memutuskan bahwa teh mungkin memiliki sifat "menetralkan *cache* visual", sedang bersiap untuk dengan hati-hati mencelupkan sudut buku tulisnya ke dalam cangkir Agnes (yang tentu saja ditolak mentah-mentah oleh Agnes). Tiba-tiba, terdengar suara gesekan spidol dari sudut ruangan.

Di sana, di dekat tempat sampah, berdiri Pak Slamet, petugas kebersihan paruh baya yang biasanya pendiam dan bergerak sehalus bayangan. Di tangannya ada satu set spidol warna-warni, dan dia sedang asyik menambahkan coretan artistik—termasuk garis bawah bergelombang merah dan lengkungan halus di sudut—pada sebuah buku tulis yang tampak familier. Buku tulis berwarna `papayawhip`.

Barnaby dan Agnes terdiam. Pak Slamet, menyadari kehadiran mereka, tampak sedikit kaget, lalu tersenyum malu-malu.

"Oh, maaf, Mas Barnaby," katanya pelan. "Saya lihat buku Mas ini garisnya rapi sekali, tapi kok warnanya pucat. Jadi saya pikir, saya tambahin sedikit hiasan biar lebih ceria. Saya suka warna pepaya matang ini." Dia menunjuk warna `papayawhip`. "Terus saya coba bikin pinggirnya melengkung sedikit biar nggak kaku. Bagus, kan?"

Barnaby menatap Pak Slamet, lalu ke buku tulisnya, lalu kembali ke Pak Slamet. Logika CSS-nya mencoba memproses informasi baru ini. *Manual override* oleh *user agent* tak terduga?

"Jadi… Anda yang menerapkan `background-color`, `text-decoration`, dan `border-radius`?" tanya Barnaby, nadanya campuran antara bingung dan takjub.

Pak Slamet menggaruk kepalanya yang tidak gatal. "Saya nggak tahu itu apa, Mas. Saya cuma suka menggambar saja kalau lagi istirahat." Dia menunjukkan pulpen promosi otak tersenyum yang tintanya sedikit luntur. "Pulpen ini juga aneh, tintanya kadang berubah warna kalau kena lembap."

Agnes menepuk dahinya. Pulpen promosi. Tentu saja.

Barnaby, alih-alih marah, justru mendekat ke Pak Slamet. "Menarik," gumamnya. "Implementasi gaya visual secara manual. Pak Slamet, pernah terpikir menggunakan sistem *grid* untuk mengatur elemen-elemen dekoratif Anda? Atau mungkin *flexbox* untuk tata letak yang lebih responsif terhadap ukuran halaman?"

Pak Slamet hanya mengerjap bingung. Agnes menghela napas panjang dan memutuskan sudah waktunya untuk menyeduh teh lagi. Di Departemen Klasifikasi Dokumen Semi-Penting Tingkat Kelurahan Suka Mundur, absurditas baru saja kembali ke level normalnya yang aneh.

---
**Illustration:** "A frantic-looking office worker (Barnaby) wearing slightly skewed glasses, desperately trying to 'debug' a standard lined notebook which inexplicably has pages the color of 'papayawhip' and text centered as if by 'margin: auto'. In the background, a pragmatic female colleague (Agnes) sips tea indifferently, while a quiet, elderly janitor (Pak Slamet) sheepishly hides a set of colorful markers behind his back near a trash can. The office setting is drab and bureaucratic, contrasting sharply with the absurdity of the notebook situation and Barnaby's panicked expression. Include the silly smiling brain logo from the promotional pen somewhere subtly, perhaps on the pen itself lying on the desk."