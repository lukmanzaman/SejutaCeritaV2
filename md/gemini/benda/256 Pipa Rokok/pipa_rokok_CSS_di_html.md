# Algoritma Asap Tembakau

### Epifani di Tengah Kepulan dan Kode

Budi Santoso, seorang pria yang usianya sudah cukup matang untuk mengingat *dial-up* tapi belum cukup tua untuk lupa betapa menyebalkannya CSS, menatap layar komputernya dengan intensitas seorang ahli bedah saraf yang sedang mencoba memisahkan dua neuron kembar siam menggunakan sendok garpu. Di layar, sebuah kotak *div* berwarna *beige* yang seharusnya duduk manis di sudut kanan atas halaman web klien (Asosiasi Kolektor Tutup Botol Soda Langka Sedunia, cabang Ciledug), malah melayang-layang tak tentu arah seperti balon gas yang kehilangan pegangan di festival layang-layang.

"Sialan kau, `float`!" geram Budi, jari-jarinya mengetik properti `clear: both;` dengan kekuatan yang cukup untuk membuat keyboardnya mengerang protes. Tidak ada hasil. Kotak itu tetap mengambang dengan angkuh.

Di sebelahnya, Laras, desainer grafis muda yang ceria dan terlalu optimis untuk bekerja di tempat seperti Piksel Patah (sebuah nama yang ironisnya dipilih sendiri oleh Budi setelah insiden layar pecah tiga tahun lalu), sedang asyik menggambar ilustrasi vektor seekor tapir mengenakan topi bowler. "Masalah lagi, Mas Bud?" tanyanya tanpa mengalihkan pandangan dari tabletnya.

"Masalah?" Budi mendengus. "Ini bukan masalah, Laras. Ini adalah konspirasi kosmik yang dirancang khusus untuk menguji batas kewarasan seorang *front-end developer* paruh baya. CSS ini... ia punya kehendak sendiri. Ia membenciku."

Di atas mejanya yang berantakan, di antara remah-remah kerupuk dan tumpukan kertas catatan berisi diagram *wireframe* yang sudah usang, tergeletak sebuah benda pusaka: pipa rokok milik kakek buyutnya. Pipa itu terbuat dari kayu *briar* tua yang gelap, dengan mangkuk yang agak besar dan batang melengkung elegan. Yang membuatnya unik adalah ukiran-ukiran kecil nan rumit di sepanjang batangnya, pola geometris yang tampak acak namun presisi. Budi baru menemukannya kemarin saat membongkar gudang. Iseng, dia mengisinya dengan tembakau Virginia sisa lebaran tahun lalu dan mulai menghisapnya sambil bekerja, sekadar untuk menyalurkan frustrasi.

Dan saat itulah keanehan dimulai. Ketika dia menghisap pelan dan dalam, kotak *div* sialan itu tiba-tiba bergeser sedikit ke kiri. Ketika dia menghembuskan asap tebal, *padding*-nya seolah menebal. Budi awalnya mengabaikannya sebagai halusinasi akibat kurang tidur dan terlalu banyak kafein. Tapi kejadian itu terus berulang.

### Metode Merokok Modular

"Tidak mungkin," gumam Budi pada dirinya sendiri, matanya bergantian menatap layar dan pipa di tangannya. "Ini gila." Tapi kegilaan seringkali merupakan satu-satunya jalan keluar dari labirin CSS. Dengan hati-hati, dia mengambil pipa itu lagi.

Dia menarik napas pendek dan cepat. Di layar, teks di dalam kotak *div* itu melompat ke baris baru (`word-wrap: break-word;`?). Dia menghembuskan asap dalam bentuk cincin-cincin kecil (sebuah keahlian yang dia pelajari saat remaja dan kini menemukan aplikasi praktisnya). Sudut-sudut kotak *div* itu melembut (`border-radius: 8px;`?).

"Laras, lihat ini!" seru Budi, terlalu bersemangat.

Laras menoleh, mengangkat alis. "Lihat apa, Mas? Asap rokok Mas Budi yang memenuhi ruangan lagi?"

"Bukan! Lihat layarku! Perhatikan baik-baik!" Budi menghisap pipanya dengan ritme yang teratur, seperti sedang mengetuk kode Morse. Dan benar saja, elemen-elemen di halaman web itu bergerak, menata ulang diri mereka seiring dengan kepulan asap yang keluar dari mulut Budi. Sebuah *header* yang tadinya menempel di atas (`position: fixed;`) tiba-tiba menjadi statis. Gambar logo klien menyusut (`transform: scale(0.8);`).

Laras membelalak. "Oke... itu... aneh. Mas Budi pakai *script* aneh lagi?"

"Bukan *script*! Ini pipanya!" bisik Budi, seolah pipa itu bisa mendengar dan tersinggung. "Entah bagaimana, pipa ini... berkomunikasi dengan CSS-nya."

Selama beberapa jam berikutnya, Budi melakukan serangkaian eksperimen yang semakin absurd. Dia mencoba berbagai jenis tembakau. Tembakau Latakia yang berat dan berasap tampaknya efektif untuk properti `z-index`, sementara Cavendish yang manis lebih cocok untuk mengatur `color` dan `background-gradient`. Dia bahkan mencoba mencampur tembakau apel dengan sedikit tembakau ceri, berharap mendapatkan efek transisi animasi (`transition: all 0.5s ease-in-out;`), namun hasilnya malah membuat seluruh halaman berkedip-kedip dengan warna *magenta* dan *lime green*. Klien menelepon tiga kali, suaranya semakin panik setiap kali.

### Membongkar Sandi Ukiran Kuno

Di tengah kepanikannya, Budi kembali memperhatikan ukiran di pipa itu. Itu bukan sekadar hiasan. Pola-pola itu... ada logika di baliknya. Segitiga kecil diikuti garis bergelombang, lalu kotak dengan titik di tengahnya. Mungkinkah ini... semacam notasi?

Dia teringat cerita samar tentang kakek buyutnya, seorang pria eksentrik yang konon adalah penemu "mesin hitung uap portabel" (yang sayangnya meledak saat demo pertama) dan juga seorang perokok pipa kelas berat. Mungkinkah kakek buyutnya, dalam kejeniusan atau kegilaannya, menciptakan semacam antarmuka CSS berbasis asap?

Budi mengeluarkan ponselnya, memotret ukiran itu dari berbagai sudut, lalu memperbesarnya. Dia mulai mencocokkan simbol-simbol itu dengan properti CSS yang dia curigai terpengaruh oleh asapnya. Segitiga kecil? `margin-top`. Garis bergelombang? `text-decoration: underline wavy`. Kotak dengan titik? `display: flex; justify-content: center; align-items: center;`. Ini adalah *cheat sheet*! Sebuah panduan CSS visual yang diukir di pipa rokok!

"Luar biasa!" pekik Budi. "Kakek buyutku adalah seorang visioner *front-end*!"

Laras hanya menggelengkan kepala. "Atau mungkin Mas Budi yang terlalu banyak menghirup Latakia."

### Pertunjukan Asap Langsung

Tepat pukul tiga sore, pintu kantor Piksel Patah terbuka dan masuklah Pak Hardiman, ketua Asosiasi Kolektor Tutup Botol Soda Langka Sedunia cabang Ciledug. Wajahnya masam, setelan jasnya sedikit kusut, dan dia membawa aura ketidaksabaran yang pekat.

"Santoso! Saya harap situs web saya sudah benar sekarang! Rapat dewan kolektor dimulai jam empat, dan kita perlu menunjukkan galeri tutup botol edisi terbatas tahun 1978!"

Budi menelan ludah. Dia melirik pipa di tangannya, lalu ke layar yang masih menampilkan tata letak yang sedikit... artistik. "Tentu, Pak Hardiman. Sedang tahap *final polishing*. Silakan duduk."

Dengan tangan gemetar, Budi mengisi pipanya dengan campuran tembakau yang sudah dia "kalibrasi". Dia perlu mengatur ulang *grid*, memperbaiki *float*, dan memastikan gambar tutup botol Fanta Grapefruit tahun 1978 itu tampil sempurna.

Dia mulai menghisap. Kepulan pertama: `display: grid;`. Kepulan kedua, sedikit lebih panjang: `grid-template-columns: repeat(3, 1fr);`. Hembusan cepat ke kiri: `float: none;`. Pak Hardiman menatapnya dengan curiga. Laras menutup wajahnya dengan tangan.

Semua berjalan lancar sampai Budi perlu mengatur `padding` di sekitar gambar utama. Dia membutuhkan hisapan Virginia yang lembut dan terkontrol. Tapi... dia kehabisan tembakau Virginia! Yang tersisa hanya Latakia pekat dan campuran apel-ceri yang berbahaya.

Panik, Budi mengambil sejumput Latakia. Dia mencoba menghisapnya selembut mungkin, tapi asap yang keluar terlalu tebal. Di layar, alih-alih *padding* yang pas, seluruh *section* galeri melompat ke lapisan paling atas (`z-index: 9999;`), menutupi logo dan menu navigasi.

"APA ITU?!" teriak Pak Hardiman, menunjuk layar.

"Uh... efek visual baru, Pak! Namanya... uh... *Heroic Overlay*!" Budi mencoba berkilah, sambil panik mencari sisa-sisa Virginia di laci mejanya.

### Kebenaran di Balik Kepulan Terakhir

Saat itulah, dalam kepanikannya, sikunya menyenggol tumpukan kertas di mejanya. Sebuah catatan kecil terlepas dan jatuh ke pangkuannya. Itu adalah catatan dari Laras, ditulis beberapa jam sebelumnya:

*"Mas Bud, tadi pagi pas Mas Budi ke toilet, aku nemu typo di file CSS utama. Ada titik koma (;) yang hilang setelah deklarasi `float: right` di kelas `.main-widget`. Udah aku benerin. Mungkin itu masalahnya? Semoga membantu! -Laras"*

Budi terpaku. Dia melihat catatan itu, lalu ke layar yang kini, secara ajaib, terlihat sempurna. Kotak *div* itu duduk manis di tempatnya. Galeri tutup botol tersusun rapi. Semua karena satu titik koma.

Dia menatap pipa di tangannya. Ukiran-ukiran itu masih ada, rumit dan misterius. Tapi sekarang tampak seperti... yah, ukiran biasa di pipa tua. Asap Latakia yang masih mengepul di udara tiba-tiba terasa seperti asap rokok biasa, bukan perintah CSS.

Pak Hardiman, yang terlalu sibuk mengagumi gambar tutup botol Fanta Grapefruit-nya, tidak menyadari momen pencerahan (atau kekecewaan?) Budi. "Bagus, Santoso! Akhirnya benar juga! Efek *Heroic Overlay* tadi agak berlebihan, tapi sisanya sempurna!"

Budi tersenyum kecut. Dia menyimpan pipa itu kembali ke laci. Mungkin kakek buyutnya memang visioner. Mungkin pipa itu memang ajaib. Atau mungkin, hanya mungkin, setelah berhari-hari menatap kode yang sama, otaknya hanya butuh sedikit asap dan banyak sugesti untuk menemukan satu titik koma yang hilang. Siapa yang tahu? Yang penting, situsnya berfungsi, klien senang, dan dia masih punya sisa tembakau apel-ceri untuk "perayaan" nanti malam. Mungkin dia akan mencoba membuat tombol *submit* berputar 360 derajat.

---
**Illustration:** "A slightly frazzled middle-aged web developer in a cluttered office, frantically smoking an ornate antique pipe. Billows of smoke rise from the pipe, magically arranging CSS elements (div boxes, text, images) on a nearby computer monitor which displays a chaotic website layout. Another younger, skeptical colleague watches with wide eyes from the side. The overall style should be quirky and reminiscent of humorous book illustrations."