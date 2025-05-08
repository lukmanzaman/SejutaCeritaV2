# Hari Ketika Poligon Apel Terlihat Jelas Sekali

Pak Drajat memasuki Supermarket "Serba Ada Tapi Kadang Ga Ada" di Manggadua Setengah dengan satu misi mulia: mendapatkan Tekstur Ayam Beresolusi Tinggi untuk makan malam. Bukan ayam sungguhan, tentu saja, tapi paket data tekstur yang, jika diterapkan dengan benar pada model ayam 3D virtual di dapurnya, akan menghasilkan pengalaman kuliner digital yang tak tertandingi. Hari ini adalah hari Selasa diskon tekstur, dan Pak Drajat tidak mau ketinggalan promo "Beli 2 Normal Map, Gratis 1 Bump Map".

## ## Lorong Pertama: Isu Pencahayaan Global dan Pisang Bersegi

Begitu melewati pintu geser otomatis yang sedikit *lagging* (membuka dalam tiga *frame* patah-patah), Pak Drajat langsung merasakan ada yang tidak beres dengan *ambient occlusion* supermarket hari ini. Bayangan di bawah rak-rak tampak terlalu tajam, seolah di-*render* menggunakan metode *ray tracing* yang belum optimal. "Hmm, pencahayaan globalnya agak kasar," gumam Pak Drajat sambil mengernyit, "Seperti masih pakai *preset* 'Draft'".

Ia berjalan menuju lorong buah. Di sana, tumpukan apel merah mengkilap tampak... aneh. Jika dilihat dari sudut tertentu, permukaan apel itu tidak bulat sempurna, melainkan terdiri dari poligon-poligon kecil yang terlihat jelas. Salah satu apel bahkan tampak memiliki *vertex* yang sedikit menonjol keluar, merusak ilusi kebulatannya.

"Permisi, Mas," Pak Drajat menyapa seorang petugas berseragam hijau lumut yang sedang mengatur pisang. Petugas itu, Mas Gondrong Penjaga Lorong 3D, rambutnya gondrong legendaris dan kakinya melayang sekitar lima sentimeter dari lantai keramik—sebuah *glitch* fisika minor yang sudah jadi rahasia umum di kalangan pelanggan tetap.

"Ya, Pak Drajat? Ada yang bisa dibantu optimasi?" tanya Mas Gondrong, suaranya sedikit bergema seolah ada efek *reverb* yang salah konfigurasi.

"Ini apelnya," Pak Drajat menunjuk tumpukan buah itu, "Jumlah poligonnya kenapa rendah sekali hari ini? Biasanya lebih halus *mesh*-nya."

Mas Gondrong mengamati apel-apel itu dengan saksama, lalu mengangguk paham. "Ah, iya. Kemarin ada *update patch* untuk sistem *rendering* buah-buahan, Pak. Prioritasnya dialihkan ke peningkatan *shader* pisang biar lebih realistis efek bintik coklatnya. Jadi, sementara *Level of Detail* (LOD) untuk apel agak diturunkan. Harusnya tidak terlalu kentara dari jarak lima meter."

Pak Drajat mendengus. "Lima meter? Saya memilih buah dari dekat, Mas. Bukan dari ujung lorong pakai *zoom tool*." Ia menunjuk pisang yang sedang diatur Mas Gondrong. "Kalau pisang bagaimana? Katanya dioptimasi?"

Pisang di tangan Mas Gondrong memang tampak lebih realistis dari biasanya, dengan tekstur bintik coklat yang meyakinkan. Namun, saat Mas Gondrong memutarnya, terlihat jelas bahwa sisi belakang pisang itu... rata dan berwarna abu-abu polos. "Wah, *back-face culling*-nya aktif ini," kata Mas Gondrong, sedikit malu. "Lupa saya matikan. Maaf, Pak. Ini biar hemat *resource*."

Pak Drajat menghela napas. Mencari tekstur ayam berkualitas tinggi di tengah supermarket yang sedang mengalami krisis *rendering* seperti ini akan menjadi tantangan tersendiri.

## ## Lorong Minuman: Refleksi Aneh dan Bug Tembus Pandang

Melanjutkan perjalanannya, Pak Drajat melewati lorong minuman dingin. Kulkas-kulkas berdinding kaca memajang aneka botol dan kaleng. Namun, pantulan pada kaca kulkas itu tampak membingungkan. Alih-alih memantulkan lorong supermarket, kaca itu malah menampilkan pemandangan pantai tropis yang cerah, lengkap dengan pohon kelapa bergoyang dan ombak berbuih.

"Refleksi *environment map*-nya salah ini," gumam Pak Drajat. "Harusnya pakai *cubemap* lorong ini, bukan *placeholder* pantai." Ia mengetuk kaca kulkas berisi minuman soda merek "Spritz Cola: Rasa Piksel Segar!". Pantulan pantai itu beriak sesaat, lalu kembali stabil.

Lebih aneh lagi, beberapa botol minuman di rak paling bawah tampak tembus pandang secara periodik. Satu botol Spritz Cola akan terlihat normal, lalu tiba-tiba transparan selama sepersekian detik, memperlihatkan botol-botol di belakangnya, sebelum kembali solid.

"Masalah *alpha blending* sepertinya," Pak Drajat mencatat dalam hati. Ia teringat pernah mengalami hal serupa saat mencoba membuat efek jendela kaca patri virtual di simulator pembangunan rumahnya. Hasilnya adalah jendela yang kadang solid, kadang lenyap begitu saja.

Seorang ibu muda di dekatnya tampak kesulitan mengambil sebotol jus jeruk. Tangannya beberapa kali menembus botol itu seolah tak ada di sana. "Astaga, ini jus kenapa jadi *intangible* begini?" keluh si ibu.

Pak Drajat mendekat. "Coba ibu gerakkan tangan sedikit lebih lambat saat mendekati botol. Kadang *collision detection*-nya agak lambat merespons input frekuensi tinggi."

Si ibu mencoba saran Pak Drajat, menggerakkan tangannya perlahan seperti dalam gerakan *slow motion*. Ajaib, kali ini tangannya berhasil menggenggam botol jus itu. "Oh, begitu caranya! Terima kasih, Pak!"

"Sama-sama, Bu. Biasa, masalah *latency* antara *input* dan *physics engine*," jawab Pak Drajat dengan nada ahli. Pengalamannya berjam-jam memainkan *game* simulasi fisika yang terkenal *buggy* akhirnya berguna di dunia nyata... atau setidaknya, di dunia supermarket semi-nyata ini.

## ## Area Produk Segar: Z-Fighting dan Tekstur Ayam yang Hilang

Akhirnya, Pak Drajat sampai di area produk segar, tempat di mana seharusnya Tekstur Ayam Beresolusi Tinggi diletakkan. Namun, pemandangan yang menyambutnya cukup kacau. Rak pendingin daging tampak mengalami *Z-fighting* hebat. Beberapa potong model daging sapi saling tumpang tindih dan berkedip-kedip tak keruan dengan rak di bawahnya, seolah berebut *depth buffer* yang sama.

"Parah sekali ini," kata Pak Drajat, memijat pelipisnya. Ia mencari-cari paket Tekstur Ayam Beresolusi Tinggi, namun raknya tampak kosong. Hanya ada label harga digital yang berkedip-kedip tidak stabil, menampilkan harga Rp 45.000,- lalu berubah menjadi Rp ???,- lalu kembali lagi.

"Permisi!" Pak Drajat memanggil Mas Gondrong yang kebetulan melayang melintasi lorong itu, meninggalkan jejak partikel debu digital yang berkilauan sesaat. "Tekstur Ayam Resolusi Tinggi di mana ya?"

Mas Gondrong mendekat, mengamati rak yang kacau itu. "Oh, Tekstur Ayam. Itu biasanya di rak ini, Pak. Tapi sepertinya sedang ada isu *occlusion culling*."

"Maksudnya?" tanya Pak Drajat.

"Jadi, sistem *rendering* menganggap Tekstur Ayam itu terhalang oleh objek lain, padahal tidak. Mungkin terhalang oleh *bounding box* diskon sosis di sebelahnya yang ukurannya salah konfigurasi," jelas Mas Gondrong sambil menunjuk tumpukan sosis berbentuk aneh di rak sebelah, yang memang tampak dikelilingi semacam kotak transparan imajiner yang lebih besar dari ukuran sosisnya. "Akibatnya, Tekstur Ayamnya tidak di-*render*, dianggap tidak terlihat oleh kamera virtual pelanggan."

"Jadi, teksturnya ada di sana, tapi tidak terlihat?" Pak Drajat tak percaya.

"Secara teknis, datanya ada di *server*, Pak. Hanya saja *renderer*-nya gagal menampilkannya di *viewport* Bapak," Mas Gondrong mengoreksi. "Coba Bapak jalan memutar sedikit ke kiri, lalu jongkok. Kadang mengubah sudut pandang bisa mengakali *culling*-nya."

Pak Drajat mengikuti instruksi Mas Gondrong. Ia bergeser ke kiri, lalu berjongkok perlahan. Dan benar saja! Dari sudut pandang rendah itu, di antara kedipan *Z-fighting* daging sapi dan sosis, ia bisa melihat sekelebat kemasan biru metalik bertuliskan "Tekstur Ayam Beresolusi Tinggi - 8K UV Mapped".

"Ketemu!" seru Pak Drajat lega. Namun, meraihnya adalah masalah lain. Setiap kali tangannya mendekat, kemasan itu akan tertelan oleh *glitch Z-fighting* daging sapi atau terdorong oleh *bounding box* sosis yang tak terlihat.

"Ini seperti mencoba mengambil koin emas di *platformer* level neraka," keluh Pak Drajat.

Mas Gondrong berpikir sejenak. "Coba Bapak gunakan *cheat code*... eh, maksud saya, coba fokuskan pandangan ke label harga yang berkedip itu. Kalau timing-nya pas saat harganya jadi Rp ???,-, biasanya *collision* di sekitarnya sementara dinonaktifkan. Itu *bug* lama yang belum sempat di-*patch*."

Pak Drajat menatap label harga digital itu dengan saksama. Rp 45.000,-... Rp ???,-... Rp 45.000,-... Rp ???,-... Pada saat label menampilkan tanda tanya, Pak Drajat dengan cepat menjulurkan tangannya. Ajaib! Tangannya menembus *glitch* daging dan sosis, berhasil menggenggam kemasan Tekstur Ayam Beresolusi Tinggi yang didambakannya.

"Berhasil!" sorak Pak Drajat. Ia segera menarik tangannya kembali sebelum *collision*-nya aktif lagi.

"Selamat, Pak," kata Mas Gondrong sambil tersenyum tipis. "Anda telah menyelesaikan *quest* 'Mengambil Item Tersembunyi di Zona Glitch'. XP bonus akan ditambahkan ke kartu member Bapak."

Pak Drajat hanya bisa menggelengkan kepala. Belanja di sini memang selalu penuh petualangan tak terduga.

## ## Menuju Kasir: Keranjang Belanja yang Menembus Lantai

Dengan Tekstur Ayam di tangan, Pak Drajat merasa misinya hampir selesai. Ia mengambil keranjang belanja dorong untuk membawa barangnya ke kasir. Namun, keranjang itu pun tak luput dari keanehan. Roda depannya tampak sedikit menembus lantai keramik, seolah lapisan *collider* lantai sedikit terlalu tipis di area itu.

Saat Pak Drajat mendorongnya, keranjang itu bergerak dengan tersendat-sendat, kadang rodanya benar-benar tenggelam ke lantai sebelum muncul kembali dengan bunyi 'plop' digital yang samar.

"Oh, ayolah," keluh Pak Drajat. "Keranjang belanja pun kena *clipping*?"

Ia mencoba mendorongnya lebih cepat, berharap momentum bisa mengatasi *glitch* itu. Namun, hasilnya lebih buruk. Keranjang itu tiba-tiba melesat tak terkendali ke depan, menabrak rak biskuit dengan keras, menyebabkan beberapa kemasan biskuit merek "Kukis Krakatoa: Meletus di Mulut!" jatuh berhamburan dengan efek fisika *ragdoll* yang berlebihan.

"Maaf! Maaf!" seru Pak Drajat, mencoba menarik kembali keranjangnya yang kini sebagian badannya sudah menembus rak biskuit.

Mas Gondrong melayang mendekat lagi. "Wah, *physics impulse*-nya terlalu tinggi itu, Pak. Mungkin ada kebocoran data dari *update engine* mobil balap virtual semalam. Coba di-*reset* posisi keranjangnya."

"Bagaimana caranya?" tanya Pak Drajat panik.

"Biasanya cukup diangkat sedikit lalu diletakkan lagi. Atau kalau parah, coba ucapkan mantra *debug* standar: 'SetPos 0,0,0'," saran Mas Gondrong dengan nada serius.

Pak Drajat merasa konyol, tapi ia sudah terlalu lelah untuk berdebat. Ia mencoba mengangkat keranjang itu, tapi keranjang itu seolah terpaku menembus rak. Akhirnya, dengan suara pelan, ia bergumam, "SetPos... nol koma nol koma nol?"

Tidak terjadi apa-apa.

"Mungkin sensitif *case*," kata Mas Gondrong. "Coba 'setpos 0 0 0', tanpa koma, huruf kecil semua."

Pak Drajat mencoba lagi, lebih jelas. "setpos 0 0 0."

Tiba-tiba, keranjang belanja itu lenyap dari rak biskuit dan muncul kembali dengan sempurna di tengah lorong, tepat di depan Pak Drajat, dalam posisi diam.

"Nah, berhasil kan?" kata Mas Gondrong bangga. "Itu *command console* darurat."

Pak Drajat menatap keranjang itu, lalu menatap Mas Gondrong, lalu kembali ke keranjang. Ia memutuskan untuk tidak bertanya lebih lanjut. Ia mengambil Tekstur Ayamnya, mengabaikan keranjang belanja *buggy* itu, dan berjalan menuju kasir sambil memegang kemasan itu erat-erat.

## ## Kasir Puspita dan Penjelasan Absurd Akhir

Antrean di kasir tidak terlalu panjang, hanya beberapa orang yang tampak sama lelahnya dengan Pak Drajat menghadapi keanehan supermarket hari ini. Di depan, Mbak Kasir Puspita melayani pelanggan dengan senyum ramah yang tampak sedikit... terpikselisasi di ujung bibirnya. Monitor kasirnya menampilkan antarmuka yang mengingatkan Pak Drajat pada sistem operasi Windows 95, lengkap dengan tombol-tombol kotak berwarna abu-abu.

Ketika giliran Pak Drajat tiba, ia meletakkan Tekstur Ayam Beresolusi Tinggi di meja kasir. Scanner barcode Mbak Puspita mengeluarkan bunyi 'bip' yang terdistorsi, seperti file suara rusak.

"Satu Tekstur Ayam Beresolusi Tinggi, ya, Pak," kata Mbak Puspita, suaranya jernih namun dengan sedikit *artifact* kompresi audio. "Totalnya jadi... sebentar..." Layar kasirnya berkedip-kedip menampilkan angka acak sebelum akhirnya stabil di Rp 45.000,-. "Pas empat puluh lima ribu."

"Mbak Puspita," Pak Drajat memulai, tak bisa menahan diri, "Supermarket hari ini kok aneh sekali ya? Apelnya bersegi, minuman tembus pandang, daging *Z-fighting*, keranjang nembus lantai..."

Mbak Puspita tersenyum maklum. "Oh, itu biasa, Pak Drajat. Sedang ada proses *optimasi background* besar-besaran. Kami sedang mencoba mengimplementasikan *procedural generation* untuk tata letak lorong biar lebih dinamis setiap minggu."

"Generasi prosedural?" Pak Drajat mengernyit. "Untuk supermarket?"

"Betul, Pak. Jadi nanti setiap Bapak datang, posisi rak bisa berbeda, denahnya berubah. Biar pengalaman belanjanya selalu segar dan menantang! Tapi ya itu, efek sampingnya kadang ada *glitch* visual dan fisika sementara sistemnya belajar," jelas Mbak Puspita dengan enteng, seolah menjelaskan promo terbaru. "Ini seperti *early access* lah, Pak. Bapak termasuk *beta tester* kami."

Pak Drajat terdiam. Jadi, semua keanehan ini adalah fitur, bukan *bug*?

"Tapi Tekstur Ayam saya ini aman kan, Mbak? Tidak korup datanya?" tanya Pak Drajat cemas.

Mbak Puspita mengambil kemasan itu dan memeriksanya. "Tenang, Pak. Ini sudah lolos *checksum verification*. Resolusinya 8K, *UV mapping*-nya rapi, *normal map*-nya juga presisi. Dijamin ayam virtual Bapak bakal kelihatan *crispy* maksimal nanti malam."

Pak Drajat membayar dengan kartu debitnya. Mesin EDC mengeluarkan struk yang tintanya sedikit pudar di bagian tengah, seolah *printer buffer*-nya kepenuhan.

"Terima kasih sudah berbelanja di Serba Ada Tapi Kadang Ga Ada," kata Mbak Puspita ceria. "Jangan lupa *update* aplikasi member Bapak, minggu depan ada *patch* baru untuk memperbaiki *bug* apel bersegi!"

Pak Drajat hanya mengangguk pelan, mengambil Tekstur Ayamnya, dan berjalan keluar dari supermarket itu. Di luar, matahari sore bersinar dengan efek *lens flare* yang agak berlebihan. Ia memandang kemasan di tangannya. Setidaknya, misinya berhasil. Walaupun pengalaman belanjanya terasa seperti terjebak dalam simulasi yang belum selesai di-*compile*. Mungkin lain kali ia akan mencoba belanja online saja. Atau mungkin, ia akan kembali minggu depan, penasaran dengan *patch* apel terbaru. Belanja di Manggadua Setengah memang tidak pernah membosankan.

---
**Illustration:** "A middle-aged Indonesian man, Pak Drajat, cautiously reaches for a metallic blue package labeled 'Tekstur Ayam 8K' on a supermarket shelf. The shelf is glitching wildly, with low-poly beef models flickering and clipping through each other (Z-fighting). Nearby, a long-haired aisle attendant, Mas Gondrong, floats slightly off the floor, observing with a calm, knowing expression. The apples in a nearby bin clearly show their polygonal facets. The overall lighting is slightly harsh, like an unfinished 3D render."