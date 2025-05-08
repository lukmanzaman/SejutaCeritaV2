# Kode Kusut Rasa Kaviar

## Hari Ketika Huruf Menari Salsa

Budi Prakoso menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi final kejuaraan catur dunia atau label komposisi pada sebungkus mi instan edisi terbatas. Namun, kali ini, objek pengamatannya jauh lebih mengerikan: halaman depan website *Le Extravaganza*, toko daring spesialis makanan impor yang harga satu keranjang belanjaannya bisa dipakai untuk membeli pulau kecil di antah berantah (atau setidaknya membayar uang muka cicilan rumah tipe 21 di pinggiran galaksi Bima Sakti).

Masalahnya bukan pada konten – gambar *foie gras* yang mengilap dan deskripsi puitis tentang asal-usul jamur truffle hitam masih ada. Masalahnya adalah *bagaimana* semua itu ditampilkan. Teks deskripsi produk memutuskan untuk menari salsa dengan gambar produk, tumpang tindih dalam formasi yang membingungkan. Tombol "Tambah ke Keranjang" kini melayang di sudut kanan atas, seolah malu dengan harganya sendiri. Dan skema warna situs, yang seharusnya krem lembut dan emas elegan, kini berganti-ganti antara hijau alpukat busuk dan ungu terong lebam dengan kecepatan yang mengkhawatirkan. Ini bukan sekadar *bug*. Ini adalah pemberontakan digital berskala penuh.

Telepon berdering, nadanya nyaring dan panik, persis seperti teriakan pelanggan yang baru sadar harga sebotol kecil cuka *balsamic* setara dengan gaji sebulan. Di ujung sana, suara Pak Hendrik, pemilik *Le Extravaganza*, terdengar seperti kombinasi antara opera Italia yang gagal dan alarm mobil yang rusak.

"Budi! Budiman! Anak baik!" sapanya, sebuah panggilan yang selalu membuat Budi curiga. "Website kita... oh, dewa kuliner... website kita terlihat seperti kanvas pelukis abstrak yang sedang mabuk berat!"

"Saya lihat, Pak Hendrik," jawab Budi, mencoba terdengar tenang padahal jantungnya sedang melakukan *breakdance* di rongga dada. "Sepertinya ada masalah kecil dengan... *Cascading Style Sheets*."

"Oh, *Cascading* itu?" Pak Hendrik terdengar sedikit lega. "Baguslah kalau hanya masalah air terjun. Saya kira lebih parah. Mungkin ada hubungannya dengan kiriman keju *Roquefort* terbaru? Baunya memang agak... menantang."

Budi menghela napas. Menjelaskan CSS kepada Pak Hendrik sama efektifnya seperti mencoba mengajari ikan paus bernyanyi lagu keroncong. "Bukan air terjun sungguhan, Pak. Ini kode yang mengatur tampilan website. Warna, tata letak, jenis huruf..."

"Ah, huruf!" potong Pak Hendrik. "Hurufnya juga aneh! Jenis hurufnya sekarang terlihat seperti spageti yang terlalu lama direbus! Keriting dan lembek! Pelanggan VIP saya dari Monako mengeluh dia tidak bisa membaca deskripsi kaviar *Beluga*! Ini bencana!"

"Saya akan segera perbaiki, Pak," janji Budi, meskipun rasa percaya dirinya mulai menipis seukuran *wafer* tipis.

## Misteri Margin Miring dan Padding Parmesan

Budi menyelam ke dalam lautan kode CSS website *Le Extravaganza*. Awalnya tampak seperti masalah klasik: mungkin ada tanda titik koma yang hilang, atau sebuah *selector* yang salah ketik. Dia memperbaikinya satu per satu. Setiap kali dia memperbaiki satu elemen – misalnya, mengembalikan tombol "Tambah ke Keranjang" ke tempatnya yang semestinya – elemen lain akan memberontak. Memperbaiki warna latar? Tiba-tiba *padding* antar paragraf menjadi selebar Sungai Amazon. Mengatur ulang jenis huruf? Gambar produk memutuskan untuk berputar 45 derajat.

Ini seperti bermain whack-a-mole digital, tapi alih-alih tikus tanah, yang muncul adalah properti CSS yang semakin absurd. Budi mulai mencurigai sesuatu yang lebih jahat sedang terjadi. Mungkinkah sabotase? Serangan siber dari pesaing penjual acar bawang impor? Atau, seperti yang disiratkan Pak Hendrik secara tidak sengaja, mungkinkah ini ada hubungannya dengan keju?

(Pikiran terakhir ini begitu konyol sehingga Budi segera menepisnya. Komputer tidak peduli dengan produk susu fermentasi. Setidaknya, itulah yang diajarkan di buku manual. Buku manual, tentu saja, jarang sekali membahas interaksi antara *binary code* dan bakteri *Penicillium roqueforti*.)

Dalam keputusasaan, Budi memeriksa log server. Di antara barisan kode status dan alamat IP yang membosankan, dia menemukan entri-entri aneh yang muncul secara berkala. Entri itu tidak terlihat seperti log biasa, melainkan seperti daftar belanjaan yang ditulis oleh seseorang dengan selera mahal dan pemahaman sintaks pemrograman yang aneh:

`update_log: item_id=778 status=fresh margin-left=5px color=#FFD700 (Gold Leaf Edible)`
`update_log: item_id=102 status=ripe padding-bottom=15% font-family='Cursive Cheddar'`
`update_log: item_id=555 status=aromatic background-image=url('truffle_pattern.png') z-index=999`

"Font-family 'Cursive Cheddar'?" gumam Budi. "Sejak kapan keju punya jenis huruf sendiri?"

## Penampakan di Gudang Glamor

Teori paling logis (dalam konteks situasi yang sangat tidak logis ini) adalah ada sesuatu di server fisik yang menyebabkan kekacauan. Mungkin ada tikus yang bersarang di *motherboard* dan menggerogoti kabel data sambil memimpikan keju *Gruyère*. Dengan berat hati, Budi memutuskan untuk melakukan kunjungan lapangan ke markas *Le Extravaganza*, sebuah gudang yang lebih mirip galeri seni daripada tempat penyimpanan makanan.

Gudang itu berbau seperti surga bagi pecinta kuliner – campuran aroma roti *sourdough* segar, zaitun Mediterania, dan sesuatu yang tajam namun menyenangkan yang mungkin adalah keju berusia seabad. Di tengah ruangan, di depan rak-rak berisi toples kaviar berkilauan dan botol minyak zaitun berukir, duduklah seorang wanita muda bernama Susi. Dia adalah Kepala Staf Logistik dan Inventaris, sebuah jabatan mentereng yang pada dasarnya berarti dialah yang memastikan ham Spanyol tidak tertukar dengan sosis Jerman.

Susi sedang khusyuk mengetik di tabletnya, dahinya berkerut penuh konsentrasi. Budi mendekat, mencoba menjelaskan tujuannya memeriksa server yang terletak di sudut ruangan. Saat itulah mata Budi menangkap sekilas apa yang ada di layar tablet Susi. Itu adalah semacam *spreadsheet* atau aplikasi inventaris, tapi kolom dan nilainya... terlihat familier secara mengerikan.

Kolom: `element_style` | Nilai: `border: 2px solid #A0522D; /* Sienna Ham */`
Kolom: `text_decoration` | Nilai: `underline wavy #008000; /* Olive Oil Drizzle */`
Kolom: `position` | Nilai: `absolute; top: 10px; right: -5px; /* Escargot Escapee */`

"Susi," kata Budi, suaranya tercekat. "Apa... apa yang sedang kamu lakukan?"

Susi mendongak, tersenyum cerah. "Oh, hai Mas Budi! Lagi update data stok baru nih. Biar rapi dan otomatis masuk ke sistem website."

"Otomatis... masuk ke sistem website?" ulang Budi, firasat buruk mulai menjalari tulang punggungnya seperti anggur dingin.

"Iya! Saya bikin *script* kecil pakai Python," jelas Susi bangga. "Jadi setiap saya input data barang baru di sini, *script*-nya langsung baca data ini terus *update file*... uhm... apa ya namanya... *mainStylesheet.css* di server. Praktis kan? Jadi tampilan produk di website langsung sesuai sama deskripsi unik barangnya!"

Budi terdiam. Dunia terasa berputar pelan. Jadi, bukan *bug*. Bukan *hacker*. Bukan pula konspirasi keju. Penyebab kekacauan digital *Le Extravaganza* adalah seorang staf logistik yang terlalu efisien, yang dengan polosnya menciptakan sistem di mana deskripsi subjektif tentang makanan impor secara harfiah ditulis ulang menjadi kode CSS yang mengatur tata letak seluruh website. 'Cursive Cheddar' bukanlah jenis huruf fiktif; itu adalah interpretasi Susi terhadap tekstur keju *cheddar* tua yang baru datang. 'Escargot Escapee' mungkin adalah deskripsinya untuk siput kalengan yang diletakkan agak miring di rak.

## Epilog Keju dan Kode

Penjelasan Susi kepada Pak Hendrik berlangsung singkat dan membingungkan. Pak Hendrik lebih tertarik pada fakta bahwa Susi berhasil membuat sistem otomatis daripada dampak destruktifnya pada citra digital tokonya.

"Luar biasa, Susi! Inovatif!" puji Pak Hendrik. "Tapi mungkin lain kali, nama *file*-nya jangan yang itu ya? Bagaimana kalau 'Catatan_Stok_Rahasia_Milik_Susi.xlsx'?"

Susi mengangguk setuju. Budi, sementara itu, menghabiskan satu jam berikutnya dengan hati-hati membersihkan *file mainStylesheet.css* dari referensi kuliner yang tidak disengaja dan memperbaiki *script* Python Susi agar menyimpan datanya di tempat yang tidak akan menyebabkan krisis estetika digital.

Website *Le Extravaganza* akhirnya kembali ke tampilan normalnya yang mewah dan statis. Budi mengirimkan tagihan kepada Pak Hendrik, dengan item tambahan: "Biaya Pemulihan Stabilitas Mental Akibat Paparan Kode Berbasis Keju". Anehnya, Pak Hendrik langsung menyetujuinya, dengan syarat Budi mau mencoba kiriman terbaru *andouillette* (sosis jeroan Prancis yang aromanya legendaris).

Budi menolak dengan sopan, memutuskan bahwa untuk sementara waktu, satu-satunya kode yang ingin dia lihat adalah yang tidak bisa dimakan.

---
**Illustration:** "A frantic web developer staring in horror at a computer screen displaying a chaotically broken website. Text and images are overlapping wildly. In the background, peeking from behind the monitor, is a giant, smug-looking wheel of Swiss cheese with CSS code properties like `font-family: 'Gouda Sans';` and `margin: 5em;` visibly etched onto its surface. The overall style is cartoonish and absurd."