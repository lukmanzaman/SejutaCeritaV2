# Baterai Cadangan Penata Gaya Digital

### Hari yang Dimulai dengan Keputusasaan dan CSS

Barnaby Kliwon menatap layar laptopnya dengan intensitas yang biasanya hanya diperuntukkan bagi pengamat burung langka yang mengidentifikasi spesies baru atau petugas pajak yang mencurigai adanya penipuan skala kosmik. Namun, objek pengamatannya jauh lebih banal, namun tak kalah membingungkan: sebuah tombol di sudut kanan atas sebuah situs web yang menolak untuk berperilaku sopan. Tombol itu seharusnya hanya tombol. Sebuah persegi panjang sederhana dengan teks "Klik Saya Jika Berani (dan Punya Waktu Luang)". Tapi tidak. Tombol itu, berkat kombinasi CSS yang tampaknya dirancang oleh komite yang mabuk sirup obat batuk, melayang satu piksel terlalu ke kiri saat kursor mendekat, bergetar sedikit saat diklik (seolah-olah kedinginan), dan warnanya berubah dari biru cerah menjadi warna yang Barnaby curigai adalah "beige putus asa".

"Ini tidak mungkin," gumam Barnaby, menyisir rambutnya yang sudah menyerupai sarang burung yang ditinggalkan terburu-buru. "Properti `transform: translateX(-1px);` pada `:hover` seharusnya tidak membuatnya tampak *malu-malu*."

Kliennya, seorang pria bernama Pringgodani yang berkomunikasi secara eksklusif melalui email yang ditulis seluruhnya dalam huruf kapital dan diakhiri dengan tiga tanda seru, menginginkan tombol itu "LEBIH POP!!!". Barnaby tidak yakin apa arti "pop" dalam konteks desain web, tapi dia menduga itu melibatkan lebih sedikit getaran malu-malu dan lebih banyak... yah, sesuatu yang lain. Sesuatu yang mungkin melibatkan `box-shadow` yang lebih berani atau transisi yang lebih mulus.

Masalahnya diperparah oleh ikon baterai di sudut layarnya yang menunjukkan angka 7% yang mengancam. Pengisi daya laptopnya telah menyerah pada dunia fana seminggu sebelumnya, mengeluarkan percikan api kecil yang menyedihkan sebelum terdiam selamanya. Sebagai gantinya, Barnaby mengandalkan sebuah powerbank baru yang dibelinya dari situs lelang daring dengan harga yang mencurigakan. Namanya "Energi Semesta Abadi 7000" (ESA-7000), dan kotaknya menampilkan gambar nebula yang tampak seperti dilukis oleh anak TK yang sangat antusias.

Dengan desahan panjang yang membawa serta aroma kopi basi dan kepanikan tenggat waktu, Barnaby mencolokkan kabel USB ke ESA-7000 dan kemudian ke laptopnya. Powerbank itu berkedip biru sekali, lalu hening. Setidaknya laptopnya mulai mengisi daya. Itu sudah cukup.

### Ketika Kode Mulai Berimprovisasi

Barnaby kembali ke editor kodenya, siap bergulat sekali lagi dengan sifat keras kepala CSS. Dia mulai mengetik, mencoba properti `position: relative;` dengan harapan bisa menjinakkan tombol itu. Saat itulah hal-hal mulai menjadi... aneh.

Saat dia mengetik `color: #007bff;`, teks di layar berkedip sesaat sebelum berubah menjadi `color: cosmic_latte;`. Barnaby mengerjap. Cosmic Latte? Itu bahkan bukan nama warna CSS yang valid! Dia menghapusnya dan mengetiknya lagi. Hasilnya sama.

"Mungkin... cache?" gumamnya, meskipun dia tahu itu alasan yang lemah. Dia mencoba properti lain. `font-weight: bold;` entah bagaimana diterjemahkan menjadi `font-style: slightly-italic-but-unsure;`. Properti `margin-left: 10px;` menyebabkan seluruh paragraf di bawah tombol itu menjorok ke kanan sejauh layar memungkinkan, seolah mencoba melarikan diri dari halaman.

Barnaby mulai merasa pusing. Mungkin ini efek kurang tidur? Atau kopi ketiga yang dia tenggak setengah jam lalu? Dia melihat ke arah ESA-7000. Benda itu sekarang memancarkan dengungan yang sangat samar, hampir tak terdengar, dan terasa sedikit hangat saat disentuh. Mungkin itu normal? Powerbank memang bisa hangat, kan?

Dia memutuskan untuk menggunakan senjata pamungkas CSS: `!important`. Dengan gemetar, dia menambahkan deklarasi itu ke properti `background-color` tombol. Hasilnya instan dan dramatis. Seluruh halaman web tiba-tiba membalik warnanya. Latar belakang putih menjadi hitam pekat, teks hitam menjadi putih menyilaukan, dan tombol itu sendiri sekarang bersinar dengan warna hijau limau yang agresif.

"Oke," kata Barnaby pada langit-langit kamarnya yang kotor. "Ini pasti halusinasi. Kurang vitamin B12, mungkin."

Sebuah notifikasi email muncul. Dari Pringgodani. Subjek: RE: PERKEMBANGAN TOMBOL???!!! Isinya: "BARNABY, SAYA BARU SAJA MEMERIKSA LINK PREVIEW YANG ANDA KIRIM KEMARIN. HALAMANNYA SEKARANG TERLIHAT SEPERTI NEGATIF FOTO LAMA DAN TOMBOLNYA BERKEDIP SEPERTI LAMPU DISKO MURAHAN. APA INI BAGIAN DARI KONSEP 'POP' YANG ANDA AJUKAN??? INI... BERBEDA!!! TOLONG PERJELAS!!!"

Barnaby tidak ingat mengirim link preview baru. Dan dia yakin tidak membuat tombolnya berkedip. Dia melihat kembali ke kodenya. Tidak ada properti animasi, tidak ada `@keyframes`, tidak ada JavaScript aneh. Hanya CSS standar yang entah bagaimana telah memberontak.

### Elektron Positif dan Solusi Tak Terduga

Putus asa, Barnaby mencoba pendekatan lain. Dia mulai menghapus baris kode secara acak, berharap bisa mengembalikan keadaan seperti semula. Setiap kali dia menekan `Backspace` atau `Delete`, dengungan dari ESA-7000 tampak sedikit berubah nada. Dan efeknya pada layar semakin tidak menentu. Menghapus properti `border-radius` membuat gambar logo di header meregang secara horizontal hingga memenuhi seluruh lebar layar. Mencoba mengomentari blok CSS menyebabkan kursor mouse mulai meninggalkan jejak pelangi kecil di belakangnya.

"Ini gila," bisik Barnaby. Dia mencabut kabel USB dari laptop. Layar langsung kembali normal. CSS kembali seperti semula – membosankan, sedikit rusak, tapi dapat diprediksi. Dia mencolokkannya lagi. Dengungan kembali, dan tombol itu mulai berputar perlahan di tempatnya.

Matanya tertuju pada ESA-7000. Di bawah logo nebula yang cerah itu, ada serangkaian simbol kecil yang tampak seperti campuran hieroglif Mesir dan diagram sirkuit yang digambar buruk. Dan di bawahnya lagi, dalam cetakan yang sangat kecil, hampir tak terlihat, ada tulisan: *"Mode Penataan Gaya Aktif. Lepaskan elektron positif untuk menonaktifkan."*

Mode Penataan Gaya Aktif? Melepaskan elektron positif? Apa artinya itu? Apakah dia harus membongkar benda ini dan membuang beberapa partikel subatomik? Sains tidak pernah menjadi mata pelajaran favorit Barnaby. Dalam frustrasinya, dia mengambil powerbank itu dan tanpa sadar mengocoknya dengan keras, seolah mencoba mengeluarkan jawaban (atau mungkin elektron positif) darinya.

Terdengar bunyi *klik* kecil dari dalam ESA-7000. Dengungan itu berhenti seketika.

Barnaby menatap layar. Semuanya membeku. Tombol itu berhenti berputar, tetapi tertahan dalam posisi miring 45 derajat. Warnanya adalah perpaduan aneh antara `cosmic_latte` dan hijau limau. Teksnya sebagian tebal, sebagian miring, dan sebagian menggunakan font Comic Sans (sebuah kejahatan desain tingkat tinggi). Properti `position` tampaknya telah menyerah sepenuhnya dan sekarang hanya `position: perhaps;`.

Sebuah kesadaran yang mengerikan menyelimuti Barnaby. ESA-7000 bukan hanya powerbank biasa. Benda itu, dengan sirkuit murahannya dan mungkin inti plutonium yang tidak stabil¹, entah bagaimana telah menyerap frustrasinya, kebingungannya, dan keputusasaan CSS-nya, lalu menerjemahkannya langsung ke dalam kode melalui semacam medan kuantum nirkabel yang tidak disengaja. "Mode Penataan Gaya Aktif" bukanlah fitur; itu adalah peringatan malfungsi eksotis. Mengocoknya secara tidak sengaja telah memutuskan apa pun yang menyebabkan gangguan itu.

¹ *Penulis tidak menyarankan bahwa powerbank murah mengandung plutonium. Itu akan sangat tidak bertanggung jawab dan kemungkinan besar ilegal di sebagian besar yurisdiksi galaksi.*

### Resolusi Avant-Garde

Dengan hati-hati, seolah menjinakkan bom digital, Barnaby mulai mencoba memperbaiki kekacauan itu. Dia berhasil mengembalikan sebagian besar halaman ke keadaan yang relatif waras, tetapi file CSS utamanya kini dipenuhi dengan properti omong kosong seperti `text-decoration: existential_wobble;` dan `opacity: 0.8 !mostly;`. Tombol itu sendiri menolak untuk sepenuhnya normal; ia tetap sedikit miring dan warnanya tidak mau kembali ke biru standar.

Akhirnya, Barnaby menyerah. Dia menyimpan versi yang paling tidak kacau, menulis email cepat ke Pringgodani. "Pak Pringgodani," tulisnya, "terlampir adalah versi final situs web. Saya telah menerapkan pendekatan *avant-garde* pada tombol tersebut, sebuah dekonstruksi estetika digital modern yang menantang persepsi pengguna tentang interaktivitas. Sangat *pop*, menurut pendapat saya."

Dia mengirimkannya dan bersiap untuk yang terburuk. Anehnya, balasan datang hampir seketika.

"BARNABY!!! INI LUAR BIASA!!! TOMBOL MIRING ITU JENIUS!!! SANGAT TIDAK TERDUGA!!! SANGAT DISRUPTIF!!! INILAH VISI YANG SAYA CARI!!! KERJA BAGUS!!!"

Barnaby menatap email itu, lalu ke layar laptopnya, lalu ke ESA-7000 yang sekarang terdiam di mejanya. Dia mengambil powerbank itu, membawanya ke luar, dan dengan hati-hati memasukkannya ke tempat sampah daur ulang terdekat yang memiliki label samar "Untuk Baterai dan Anomali Teknologi Kecil". Dia memutuskan sudah waktunya membeli pengisi daya laptop baru. Dan mungkin mengambil kursus melukis cat air. Sesuatu yang analog. Sesuatu yang tidak melibatkan CSS atau elektron positif.

---
**Illustration:** "A frazzled web developer Barnaby staring in horror at his laptop screen, which displays a webpage with wildly chaotic CSS: a button is tilted diagonally, text is using multiple bizarre fonts like Papyrus and Comic Sans simultaneously, colors are inverted, and the mouse cursor leaves a faint rainbow trail. Next to the laptop sits a cheap-looking powerbank labelled 'ESA-7000' with goofy nebula art, emitting a faint, sinister hum visualized as wiggly lines. The style should be cartoonish, absurd, and slightly exaggerated, capturing the panic and technological weirdness."