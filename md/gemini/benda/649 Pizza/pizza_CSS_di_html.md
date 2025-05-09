# Elegi Adonan dan Algoritma yang Keliru

Agni Prameswara menatap adonan pizza di depannya dengan tatapan yang sama seperti saat ia menatap sebaris kode JavaScript yang menolak bekerja sama setelah begadang tiga malam. Ada pemberontakan inheren di sana, keengganan untuk mengikuti struktur, keinginan liar untuk meluber ke segala arah yang tidak diinginkan. Bedanya, kode JavaScript setidaknya tidak lengket dan berbau ragi.

"Rasakan alirannya, Mas Agni," suara Jo, pemilik kedai pizza "Lingkaran Sempurna" tempat Agni kini terdampar, menginterupsi perenungannya. "Adonan itu punya jiwa. Dia tahu kalau Mas kaku."

Agni mendengus. "Jiwa adonan ini sepertinya cenderung anarkis. Dia tidak menghargai *padding* dan *margin* yang tepat. Lihat ini," Agni menunjuk gumpalan yang bentuknya lebih mirip amuba depresi daripada lingkaran. "Ini jelas properti `border-radius`-nya kacau. Kita butuh konsistensi! Kita butuh *framework*!"

Jo terkekeh, tangannya yang berlumuran tepung menepuk bahu Agni, meninggalkan jejak putih seperti pesan samar dari dunia kuliner. "Framework itu membatasi, Mas. Pizza itu seperti puisi. Bebas, mengalir, kadang sedikit keluar jalur tapi tetap indah."

"Puisi tidak harus masuk ke dalam kotak kardus ukuran standar, Jo," balas Agni getir. "Dan puisi tidak diprotes pelanggan karena toppingnya meluncur ke satu sisi seperti longsoran keju di lereng saus tomat."

Keberadaan Agni di dapur beraroma oregano dan keputusasaan ini adalah hasil dari serangkaian peristiwa yang sangat tidak logis, melibatkan virus komputer pemeras yang menuntut tebusan dalam bentuk kombinasi topping pizza yang mustahil secara geometris, sebuah kesalahpahaman fatal di forum *dark web* tentang "pai apel", dan akhirnya, perjanjian kerja paksa yang aneh dengan Jo, yang kebetulan sedang mencari "asisten digital" untuk kedainya, meskipun satu-satunya perangkat digital di sana adalah mesin kasir antik bernama Kasandra yang lebih sering mencetak simbol-simbol aneh daripada struk.

## Deklarasi Gaya di Atas Meja Tepung

Pagi itu dimulai seperti biasa: dengan argumen filosofis tentang sifat keteraturan versus kekacauan, yang diterapkan pada medium yang paling tidak mungkin, yaitu pizza. Agni, dengan kacamata melorot di hidung dan sisa adonan menempel di rambutnya yang mulai menipis, sedang mencoba menerapkan prinsip CSS pada daftar menu baru.

"Jo, kita tidak bisa hanya menulis 'Pizza Spesial'," katanya sambil menunjuk layar laptop butut yang dibawanya. "Itu tidak deskriptif. Tidak ada *metadata*. Bagaimana mesin pencari—atau bahkan pelanggan yang lapar—tahu apa isinya? Kita perlu kelas! `class='pizza-spesial-hari-ini'` dengan deskripsi di dalamnya. Mungkin `id='pizza-kejutan-jo'` jika benar-benar unik."

Jo sedang mengamati gelembung udara di adonan lain dengan intensitas seorang ahli nujum membaca masa depan di dalam secangkir teh basi. "Nama itu getaran, Mas Agni. 'Pizza Spesial' itu mengundang misteri. Pelanggan datang karena penasaran. Kalau dikasih tahu semua isinya, elemen kejutannya hilang. Itu seperti... seperti spoiler untuk alam semesta."

"Alam semesta tidak peduli dengan nama pizzamu, Jo!" sergah Agni, frustrasi. "Tapi pelanggan peduli jika mereka alergi nanas dan 'Pizza Spesial'-mu ternyata adalah pesta nanas tropis dengan taburan serpihan kelapa!"

"Ah, nanas," Jo tersenyum melamun. "Buah yang kontroversial. Dia punya `z-index` tinggi dalam perdebatan kuliner."

Agni memijat pelipisnya. Berbicara dengan Jo tentang struktur adalah seperti mencoba menjelaskan relativitas umum kepada seekor hamster. Hamster itu mungkin akan mengangguk-angguk lucu, tapi pada akhirnya tetap akan kembali mengunyah biji kuaci.

Di sudut ruangan, Kasandra, mesin kasir seberat bayi badak, mengeluarkan bunyi *clunk* yang tidak menyenangkan, diikuti serangkaian bunyi *beep* elektronik yang terdengar seperti sedang batuk kode morse. Selembar kertas struk tersembul keluar. Agni mengambilnya. Bukan daftar harga atau total penjualan. Itu adalah sebaris kode:

`body { background-color: #FFDEAD; /* Navajo White - agak pucat seperti adonan kurang ragi */ }`

"Lihat?" kata Agni, menyodorkan struk itu ke Jo. "Bahkan mesin kasirmu setuju denganku. Dia tahu pentingnya *styling* dasar. Dia menyarankan warna latar belakang untuk 'body' kita. Navajo White. Pilihan yang... menarik."

Jo mendekat, mengendus struk itu. "Hmm, Navajo White. Kurang semangat. Mungkin perlu sedikit `rgba(255, 0, 0, 0.3)`? Merah transparan. Seperti percikan saus sambal halus di atas kanvas kehidupan."

Agni hanya bisa menghela napas. Ini akan menjadi hari yang panjang. Dan lengket.

## Kekacauan Topping dan Tag yang Tidak Tertutup

Masalah sebenarnya dimulai ketika pesanan mulai berdatangan. Kedai "Lingkaran Sempurna" memiliki pelanggan tetap yang sama eksentriknya dengan pemiliknya. Ada Pak Prapto, seorang pensiunan pustakawan yang selalu memesan pizza berdasarkan sistem Klasifikasi Desimal Dewey ("Saya ingin sesuatu dari kategori 641.5, spesifiknya .595, masakan Asia Tenggara, tapi dalam bentuk pizza."). Ada juga Bu Lilik, seorang seniman instalasi yang percaya bahwa komposisi topping pizza dapat mempengaruhi medan energi chi di sekitarnya ("Pastikan jamurnya membentuk formasi Fibonacci spiral, ya. Dan jangan sampai ada paprika hijau menyentuh zaitun hitam, itu tabu secara kromatik!").

Agni, dalam upayanya menerapkan logika pada kekacauan, mencoba membuat sistem pemesanan berbasis HTML. Setiap topping adalah sebuah elemen, dengan atribut data khusus (`data-jenis="sayur"`, `data-protein="daging-olahan"`, `data-tingkat-keanehan="tinggi"`). Ia bahkan mencoba menggunakan CSS Grid untuk mengatur tata letak topping secara presisi di atas adonan virtual sebelum diterapkan ke pizza fisik.

"Jo, pesanan Bu Lilik!" seru Agni dari depan laptopnya. "Dia minta `div.topping-jamur` dengan `display: grid; grid-template-columns: repeat(5, 1fr); grid-gap: 2px;` tapi harus melingkar! Bagaimana caranya membuat grid melingkar dengan CSS murni di atas pizza bundar?!"

Jo, yang sedang menguleni adonan dengan gerakan seperti penari Tai Chi, menjawab tanpa menoleh. "Jangan dipikirkan pakai logika grid, Mas. Pikirkan pakai rasa. Bayangkan jamur itu ingin menari di atas saus. Biarkan mereka menemukan formasinya sendiri. Itu namanya *responsive design* alami."

"Itu namanya topping berantakan!" bantah Agni. "Dan Pak Prapto pesan pizza 641.595. Itu apa? Pizza rendang? Pizza tom yum?"

Jo berhenti menguleni. "641.595... hmm, itu kode yang kuat. Berarti butuh keseimbangan antara pedas, asam, dan sedikit... melankolis. Kita pakai dasar saus kacang, taburi serai cincang halus, potongan daging sapi yang dimasak lambat, sedikit perasan jeruk nipis, dan... mungkin sejumput kenangan masa lalu?"

"Sejumput apa?" Agni menatapnya tak percaya.

"Kenangan masa lalu," ulang Jo dengan serius. "Saya simpan sedikit di toples belakang, di sebelah ekstrak vanila."

Agni memutuskan untuk tidak bertanya lebih lanjut. Ia hanya mengetik komentar di kodenya: `<!-- TODO: Clarify 'kenangan masa lalu' ingredient. Possible non-standard element. Check W3C validation. -->`

Di tengah hiruk-pikuk itu, Kasandra kembali berulah. Kali ini ia mencetak struk yang lebih panjang:

```css
.pizza-pak-prapto {
  position: relative;
  border: 1px dashed rgba(139, 69, 19, 0.5); /* Saddle Brown, semi-transparan, seperti harapan */
  padding: 15px;
  margin-bottom: 20px; /* Beri jarak dengan pesanan berikutnya */
}

.topping-serai::before {
  content: "🌿"; /* Simbol kesegaran? Atau peringatan? */
  color: green;
  font-size: 8px;
}

.topping-daging-sapi[data-cooked="slow"] {
  opacity: 0.8; /* Sedikit pudar, seperti ingatan */
  filter: sepia(20%);
}

/* Kenangan masa lalu tidak dapat di-style. Ia ada di lapisan lain. */
/* Z-index: infinity? */
```

"Dia... dia menulis CSS untuk pizza Pak Prapto," gumam Agni, antara ngeri dan kagum. "Dan dia benar soal kenangan masa lalu. Itu properti yang tidak bisa di-style."

Jo mengintip dari balik bahu Agni. "Tuh kan, Mas. Kasandra itu pintar. Dia mengerti bahasa alam semesta pizza. Dia tahu kalau kenangan itu `position: absolute;` tapi di dimensi lain."

Agni merasa sakit kepala mulai mendekat. Mungkin virus komputer pemeras itu tidak seburuk ini. Setidaknya virus itu logis dalam ketamakannya.

## Kode Tersembunyi di Balik Batu Bata

Hari-hari berikutnya berjalan dalam pola yang sama: Agni mencoba menerapkan struktur dan logika, Jo mencoba menerapkan aliran energi dan filosofi abstrak, dan Kasandra sesekali menyumbangkan potongan kode CSS atau pesan samar yang terdengar seperti lirik lagu rock progresif yang gagal. Pizza yang dihasilkan semakin aneh, namun anehnya, pelanggan tampak menyukainya. Pak Prapto mengklaim Pizza 641.595 "secara akurat menangkap esensi nostalgia kuliner regional", sementara Bu Lilik melaporkan bahwa medan energi chi di rumahnya "belum pernah seimbang ini" setelah menyantap pizza dengan jamur Fibonacci spiral.

Agni mulai curiga. Apakah kekacauan ini benar-benar acak? Atau ada metode tersembunyi di balik kegilaan Jo dan Kasandra? Perhatiannya mulai terfokus pada mesin kasir tua itu. Kasandra bukan sekadar mesin. Ia seperti simpul aneh yang menghubungkan dunia digital Agni dan dunia analog-absurd Jo.

Suatu sore, ketika sedang membersihkan area sekitar oven bata kuno yang menjadi jantung dapur "Lingkaran Sempurna", mata Agni menangkap sesuatu yang tidak biasa. Di salah satu batu bata yang sedikit longgar di bagian bawah, terukir samar-samar—bukan grafiti atau tanda tukang batu—melainkan sebaris kode yang familier namun aneh:

`#lingkaran-sempurna::backdrop { filter: hue-rotate(360deg) saturate(200%); --oven-heat: high; }`

Agni mengerutkan kening. Kode itu tampak seperti CSS, tapi properti `--oven-heat` jelas tidak standar. Dan selector `::backdrop` biasanya digunakan untuk elemen fullscreen, bukan untuk... kedai pizza fisik? Apa yang coba di-style oleh kode ini? Seluruh kedai?

"Jo," panggil Agni, menunjuk ukiran itu. "Kau tahu soal ini?"

Jo mendekat, menyipitkan mata. "Oh, itu. Tanda lahir kedai ini. Pemilik sebelumnya bilang itu semacam... mantra pelindung. Atau mungkin resep rahasia. Dia tidak terlalu jelas. Orangnya agak... eksentrik."

"Eksentrik bagaimana?" tanya Agni, firasatnya mulai tidak enak.

"Yah, dia percaya bahwa oven ini terhubung ke semacam 'jaringan energi kosmik adonan'," jelas Jo. "Dan kode itu adalah cara untuk 'menyesuaikan frekuensi' agar pizza yang keluar selalu 'selaras dengan takdir pemakannya'."

Agni menatap kode itu lagi. `hue-rotate(360deg)` pada dasarnya tidak melakukan apa-apa pada warna, hanya memutarnya kembali ke posisi semula. Tapi `saturate(200%)` akan membuat warna menjadi sangat pekat. Dan variabel kustom `--oven-heat`... itu bisa berarti apa saja. Apakah ini kunci dari semua keanehan ini? Apakah Kasandra dan kode di oven ini saling berkomunikasi?

Sebuah ide gila mulai terbentuk di benak Agni. Ide yang melibatkan penerapan kode CSS non-standar pada mesin kasir antik untuk mempengaruhi output pizza berdasarkan filosofi kosmik pemilik sebelumnya. Ide yang begitu absurd sehingga mungkin saja berhasil di tempat ini.

## Eksekusi Kode dan Ritual Adonan

Malam itu, setelah kedai tutup, Agni duduk di depan terminal Kasandra. Ia berhasil menemukan cara untuk masuk ke mode diagnostik mesin itu, sebuah antarmuka berbasis teks yang tampak seperti peninggalan zaman batu komputasi. Jo berdiri di dekat oven, memegang segumpal adonan dengan khidmat, bersiap melakukan apa yang disebutnya "Ritual Penyelarasan Adonan Akhir Siklus".

"Oke, Jo," kata Agni, jari-jarinya melayang di atas keyboard yang menguning. "Aku akan mencoba memasukkan kode dari oven ini ke dalam... yah, ke dalam apa pun sistem operasi Kasandra ini."

"Masukkan dengan perasaan, Mas Agni," sahut Jo. Matanya terpejam, tangannya mulai menggerakkan adonan dalam pola-pola lambat dan melingkar di udara. "Bayangkan kau sedang menata ulang warna aura kedai ini."

Agni menarik napas dalam-dalam. Ini konyol. Ini benar-benar konyol. Tapi ia sudah terjebak di sini, berdebat tentang `border-radius` adonan dan `z-index` nanas. Apa ruginya mencoba hal yang lebih konyol lagi?

Dengan hati-hati, ia mengetikkan kode itu ke dalam baris perintah Kasandra, sedikit memodifikasinya agar sesuai dengan sintaks yang tampak diterima oleh mesin tua itu:

`SET KASANDRA.DISPLAY.BACKDROP.FILTER = "hue-rotate(360deg) saturate(200%)"`
`SET KASANDRA.INTERNAL.VARIABLE.OVEN_HEAT = "MAX"`

Ia ragu sejenak sebelum menekan Enter. Di seberangnya, Jo mulai menggumamkan sesuatu yang terdengar seperti campuran resep kuno dan lirik lagu dangdut.

Agni menekan Enter.

Untuk sesaat, tidak terjadi apa-apa. Kasandra hanya mengeluarkan bunyi *whirr* pelan yang biasa. Agni hampir saja menyimpulkan bahwa ini semua hanya buang-buang waktu.

Lalu, lampu neon di langit-langit kedai berkedip liar. Oven bata mengeluarkan suara *whoosh* yang lebih keras dari biasanya, dan cahaya jingga dari dalamnya tampak berdenyut dengan intensitas aneh. Kasandra mulai mencetak struk dengan kecepatan yang belum pernah Agni lihat sebelumnya, kertas bergulir keluar seperti lidah panjang yang antusias.

Jo membuka matanya. "Energinya berubah!" serunya. "Aku merasakannya di adonan! Adonan ini... dia tahu!"

Agni mengambil struk panjang yang terus keluar dari Kasandra. Isinya bukan kode CSS atau pesan filosofis. Itu adalah daftar panjang kombinasi topping pizza yang sangat spesifik, masing-masing dengan nama kode aneh seperti "Paradoks Nanas Muda", "Simfoni Sosis Senja", dan "Algoritma Anchovy Absolut". Di sebelah setiap nama, ada serangkaian angka dan simbol yang tampak seperti... koordinat? Atau formula kimia?

Di bagian paling bawah struk, setelah resep terakhir ("Kejutan Keju Kuantum - Peringatan: Dapat Menyebabkan Pergeseran Realitas Lokal"), ada satu baris teks lagi:

`TRANSAKSI SELESAI. TEBUSAN VIRUS DITERIMA. FILE ANDA TELAH DIDEKRIPSI. SELAMAT MENIKMATI PIZZA ANDA.`

Agni ternganga. Tebusan virusnya? Dibayar? Oleh mesin kasir antik yang baru saja diberi makan kode CSS kosmik? Bagaimana?

## Epilog: Margin Baru dan Padding yang Tak Terduga

Ternyata, pemilik kedai sebelumnya bukan hanya eksentrik, tapi juga seorang peretas jenius yang bosan dan memutuskan untuk menyalurkan bakatnya ke dalam seni pizza. Kode di oven dan sistem internal Kasandra adalah bagian dari mekanisme rumit yang ia rancang untuk... yah, Agni tidak sepenuhnya yakin untuk apa. Mungkin untuk berkomunikasi dengan peradaban adonan maju di galaksi lain, atau mungkin hanya untuk mengerjai pemilik berikutnya.

Yang jelas, kombinasi input CSS absurd dari Agni dan "Ritual Penyelarasan Adonan" Jo entah bagaimana memicu Kasandra untuk melakukan transaksi *cryptocurrency* yang sangat kompleks menggunakan algoritma berbasis resep pizza, yang secara kebetulan memenuhi tuntutan virus pemeras di laptop Agni.

Komputernya kini bebas, tapi Agni mendapati dirinya enggan pergi. Ada sesuatu yang anehnya memuaskan dalam mencoba menerapkan logika `flexbox` pada peperoni atau memperdebatkan penggunaan `!important` pada tingkat kepedasan saus. Ia bahkan mulai berpikir bahwa Jo mungkin ada benarnya tentang "aliran energi pizza", meskipun ia lebih suka menyebutnya "interaksi variabel tak terduga dalam sistem yang kompleks".

Jo, di sisi lain, sangat senang dengan "peningkatan frekuensi" kedai mereka. Kasandra sekarang secara teratur mencetak resep-resep baru yang aneh dan kadang-kadang prediksi cuaca yang akurat secara membingungkan. Ia menawarkan Agni posisi permanen sebagai "Arsitek Informasi Kuliner dan Penjaga Kode Kasandra".

Agni Prameswara, sang *web developer* yang terobsesi dengan keteraturan, kini menghabiskan hari-harinya di sebuah kedai pizza di mana logika ditekuk seperti adonan dan kode ditulis dalam bahasa saus tomat dan oregano. Ia masih mengeluh tentang `border-radius` yang tidak konsisten, tapi sekarang dengan sedikit rasa... sayang? Atau mungkin itu hanya efek samping dari terlalu banyak menghirup aroma "Kenangan Masa Lalu" dari toples Jo. Dunia memang tempat yang aneh, dengan *padding* yang tak terduga dan *margin* untuk kesalahan yang lebih lebar dari yang ia kira. Dan terkadang, solusi untuk bug yang paling menyebalkan tersembunyi bukan di dokumentasi teknis, tapi di dasar oven bata tua, menunggu untuk di-style dengan benar.

---
**Illustration:** "A dimly lit, slightly chaotic pizza kitchen. In the center, a middle-aged man (Agni) wearing glasses and an apron covered in flour stares intently at a ridiculously old, oversized cash register (Kasandra) that is spewing out an impossibly long paper receipt filled with bizarre CSS code and pizza names like 'Quantum Cheese Surprise'. Next to him, another man (Jo) with a jovial expression and flour-dusted hands is performing a strange, slow-motion ritualistic dance with a lump of pizza dough near an ancient brick oven that glows with an unnaturally vibrant orange light. The overall atmosphere is one of focused absurdity and weird science happening in a mundane setting."