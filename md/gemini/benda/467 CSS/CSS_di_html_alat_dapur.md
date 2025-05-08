# Algoritma Ayam Panggang yang Menolak Kerja Sama

## Ketika Kode Menjadi Terlalu Nyata

Budi Santoso sedang mengalami apa yang secara teknis dikenal dalam dunia pemrograman sebagai "Momen Keputusasaan Tingkat Kafein Tinggi". Ini adalah kondisi di mana seorang pengembang web, setelah menatap layar selama delapan belas jam berturut-turut, mulai curiga bahwa *keyboard*-nya secara aktif berkomplot melawannya, kemungkinan besar bekerja sama dengan server dan mungkin juga beberapa satelit cuaca yang sedang iseng.

Masalahnya adalah *website* "DapurNusantaraJuara.co.blog", sebuah proyek untuk klien yang antusiasmenya terhadap resep tradisional hanya dilampaui oleh ketidaksabarannya. *Website* itu, secara visual, tampak seperti hasil dari pertarungan sengit antara seorang desainer grafis yang mabuk dan sebuah program *rendering* yang baru saja mengalami krisis identitas.

Judul resep "Rendang Padang Legendaris", yang seharusnya duduk manis di tengah atas, malah ditemukan oleh Budi setelah lima menit menggulir ke kanan tanpa henti, terjepit di antara iklan pop-up untuk obat pelangsing dan gambar ilustrasi sapi yang tampak sangat terkejut. Ini adalah manifestasi mengerikan dari `position: absolute; right: -15000px;`, sebuah properti CSS yang Budi *yakin* tidak pernah dia ketik. Atau setidaknya, dia cukup yakin. Ingatannya agak kabur setelah kopi ke-sembilan.

Daftar bahan masakan untuk "Soto Ayam Ambengan Spesial" muncul sebagai tumpukan teks yang tidak terbaca, seolah-olah setiap `<li>` (elemen daftar) memutuskan untuk melakukan *dogpile* di atas `<li>` sebelumnya. Ini jelas ulah `line-height: 0.1;` yang dikombinasikan dengan `z-index: -5;` yang jahat, membuat bahan-bahan itu tidak hanya berdempetan tapi juga bersembunyi di balik gambar latar belakang berupa pola batik mega mendung yang terlalu ramai.

Dan gambar ayam panggang utuh untuk resep "Ayam Kodok Istimewa"? Alih-alih berada di tengah (`margin: auto;` seharusnya bekerja, demi jenggot Merlin!), gambar itu malah melorot ke bagian paling bawah halaman, nyaris menyentuh *footer*, seolah-olah ayam itu sendiri merasa malu dengan kekacauan di atasnya dan memutuskan untuk mengasingkan diri.

"Ini tidak mungkin," gumam Budi pada Pak Meong, kucingnya yang sedang asyik menjilati bulunya di atas tumpukan buku "JavaScript: The Definitive Guide" yang belum pernah dibuka. Pak Meong hanya menatap Budi sekilas, tatapan yang seolah berkata, "Selama mangkuk makananku terisi tepat waktu, masalah CSS-mu adalah masalahmu sendiri, Bung."

Budi sudah mencoba segalanya. *Hard refresh* (Ctrl+Shift+R sampai tombolnya nyaris jebol). Membersihkan *cache* (sampai ke remah-remah digital terdalam). Memvalidasi kode HTML dan CSS-nya di W3C (hasilnya: "Valid, tapi mungkin Anda perlu berlibur"). Mencoba di semua *browser* yang ada di muka bumi, termasuk Internet Explorer 6 via mesin virtual yang berjalan lebih lambat dari siput yang sedang mogok kerja. Kode HTML-nya bersih, semantik, indah. CSS-nya terstruktur rapi menggunakan metodologi BEM yang paling mutakhir (`recipe__ingredient-item--out-of-place`). Tidak ada yang salah. Secara teori.

Di sinilah teori dan praktik memutuskan untuk berpisah jalan, kemungkinan besar karena perbedaan pendapat filosofis mengenai sifat `float: left;`.

## Warisan yang Agak Merepotkan

Frustrasi, Budi bangkit untuk membuat kopi lagi. Dia menuju dapur kecilnya, sebuah ruangan yang lebih mirip laboratorium seorang alkemis yang gagal daripada tempat memasak. Di antara tumpukan piring kotor dan remah-remah biskuit, berdiri satu set alat dapur warisan dari Kakeknya, Profesor Alimin Prajitno.

Kakek Alimin adalah seorang pria yang brilian dalam cara yang agak… miring. Dia pernah mencoba menciptakan mesin penerjemah bahasa anjing (hasilnya hanya gonggongan dengan aksen Prancis), sistem penyiram tanaman otomatis yang ditenagai oleh emosi negatif (tanaman kaktusnya mati karena terlalu banyak mendengar keluhan Budi tentang *bug*), dan tentu saja, alat-alat dapur ini. Alat-alat ini tampak normal pada pandangan pertama, jika Anda mengabaikan antena kecil pada panci presto, *port* USB di gagang spatula, dan *dial* bertuliskan `border-radius` pada blender. Kakek Alimin mewariskannya pada Budi dengan catatan singkat: "Untuk merevolusi cara kita berinteraksi dengan… yah, sesuatu yang bisa dimakan. Mungkin."

Budi meraih *french press* Kakek – sebuah alat yang tampak mencurigakan dengan tombol `!important` berwarna merah menyala di samping pegangannya. Saat menuangkan gula ke cangkir, tangannya gemetar karena kafein dan keputusasaan, menyebabkan sebagian gula tumpah ke lantai linoleum dapurnya yang sudah banyak goresan.

Dan di sinilah alam semesta memutuskan untuk berhenti bercanda dan mulai tertawa terbahak-bahak. Gula yang tumpah itu tidak menyebar secara acak. Tidak. Gula itu membentuk pola *grid* yang sempurna. Kotak-kotak presisi, dengan jarak antar butir (`gap`) yang konsisten. Persis seperti properti `display: grid; grid-template-columns: repeat(3, 1fr); gap: 5px;` yang dia gunakan untuk *layout* kartu resep di *website* itu.

Budi membeku. Dia menatap gula di lantai. Lalu dia menatap *french press* di tangannya. Lalu kembali ke gula. Pola *grid* itu menatapnya balik, berkilauan di bawah cahaya lampu dapur yang redup. Pak Meong mendekat, mengendus formasi gula itu dengan curiga, lalu memutuskan itu tidak cukup menarik untuk dimakan dan kembali tidur.

Sebuah bola lampu imajiner (kemungkinan besar model LED hemat energi dengan *bug firmware* aneh) menyala di atas kepala Budi. Sebuah gagasan yang begitu absurd, begitu tidak masuk akal, sehingga *pasti* benar.

## Debugging dengan Wajan

Dia teringat kejadian aneh beberapa hari lalu. Saat mencoba resep "Sup Buntut Melayang" (nama resep dari klien, bukan salah Budi), uap dari panci presto Kakek yang berantena itu tampak… melayang ke kiri secara tidak wajar, menabrak dinding dapur sebelum menghilang. `float: left;`, pikir Budi getir.

Dan kemarin, saat menumis kangkung untuk makan malamnya sendiri menggunakan spatula USB Kakek, kangkungnya tampak terlalu renggang di wajan, menyisakan ruang kosong yang canggung di antara batang-batangnya. `padding: 15px;`. Tentu saja.

Blender dengan *dial* `border-radius`? Dia pernah membuat jus alpukat yang keluar dalam bentuk bola-bola hijau sempurna. Dia pikir itu hanya kebetulan yang aneh.

Alat dapur Kakek Alimin tidak hanya "pintar". Alat-alat itu *literal*. Mereka menafsirkan perintah gaya—yang entah bagaimana bisa mereka tangkap dari laptop Budi melalui semacam Wi-Fi dapur kuantum yang hanya dipahami Kakek Alimin—dan menerapkannya pada entitas fisik di dekatnya. Terutama makanan. CSS bukan lagi Cascading Style Sheets. Itu adalah Cita rasa Super Sinting.

Masalah *website* "DapurNusantaraJuara.co.blog" bukanlah *bug* digital. Itu adalah *bug* kuliner. *Layout*-nya kacau karena proses *generating* konten resep (yang melibatkan Kakek Alimin merekam dirinya memasak dengan alat-alat itu bertahun-tahun lalu untuk *database* awal klien, sebuah detail yang baru diingat Budi) telah secara fisik mengacaukan bahan-bahan sesuai dengan CSS yang (mungkin secara tidak sengaja) aktif saat itu. Ayam panggang itu benar-benar *diberi margin* secara fisik hingga nyaris jatuh dari loyang. Judul rendang itu entah bagaimana *diposisikan secara absolut* ke sudut terjauh dapur Kakek saat dimasak.

Solusinya sekarang jelas, meski melelahkan. Budi harus "memperbaiki" *website* itu dengan memasak ulang resepnya, kali ini dengan kesadaran penuh akan bahaya properti CSS tertentu.

Dia memulai dengan "Opor Ayam Sederhana". Dengan hati-hati, dia menempatkan potongan ayam di panci (memastikan tidak ada `position: absolute;` dalam pikirannya). Dia menambahkan santan dengan `margin-bottom: 10px;` yang wajar dari tepi panci. Dia memotong bawang merah dengan `font-size` (ukuran potongan) yang seragam, menghindari `text-transform: uppercase;` yang bisa membuat bawangnya menjadi balok-balok besar. Dia mengaduk perlahan, membisikkan `transition: all 0.5s ease-in-out;` untuk memastikan gerakan yang mulus.

Setelah satu jam memasak dengan penuh kehati-hatian CSS, Budi memeriksa *website*-nya. Halaman resep Opor Ayam tampil sempurna. Rapi, terstruktur, indah. Ayamnya berada di tengah, bumbunya proporsional, langkah-langkahnya jelas.

Budi tersenyum lega, lalu senyumnya memudar. Dia baru saja menemukan solusi paling tidak efisien dalam sejarah *web development*. Setiap kali klien ingin *update* atau menambah resep baru, dia harus… memasak. Dia harus melakukan *live coding* dengan wajan dan spatula.

Dia duduk di kursi dapurnya, menatap spatula USB Kakek Alimin. Sebuah pikiran berbahaya melintas. "Kalau aku pakai `color: #FF0000;` atau `font-weight: bold;` saat menumis… apa yang akan terjadi?" Dia menggelengkan kepala. Jangan. Atau… mungkin dia bisa memulai bisnis baru: "Konsultasi Desain Web Kuliner Berbasis CSS Fisik". Kedengarannya sangat Douglas Adams-esque, pikirnya, sebelum bertanya-tanya siapa Douglas Adams itu. Mungkin seorang *chef* terkenal.

---
**Illustration:** "A frantic-looking web developer, Budi, staring in bewildered horror at a perfect grid pattern formed by spilled sugar on his messy kitchen floor. Next to the sugar grid sits a bizarre-looking french press coffee maker with a small antenna and a glowing red '!important' button. Budi's cat, Pak Meong, nonchalantly walks away from the sugar grid, utterly unimpressed. The kitchen is cluttered with coding books and weird kitchen gadgets."