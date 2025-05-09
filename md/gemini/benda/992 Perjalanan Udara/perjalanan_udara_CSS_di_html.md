# Kaskade Gaya di Ketinggian Tiga Puluh Ribu Kaki

Purnomo Jingga menatap papan keberangkatan digital dengan tatapan yang biasanya ia simpan untuk kode JavaScript yang ditulis oleh juniornya setelah tiga gelas kopi terlalu banyak. Papan itu tidak hanya menampilkan nomor penerbangan dan tujuan, tetapi juga properti `display: block;`, `text-align: center;`, dan anehnya, `float: left;` untuk beberapa baris yang membuatnya tumpang tindih secara janggal.

"Permisi," Purnomo memberanikan diri bertanya pada petugas berseragam biru langit dengan emblem awan berbentuk kurung kurawal di dadanya. "Penerbangan KA-101 ke Kota Renggang Sentosa, statusnya 'Pending Reflow', itu artinya apa ya?"

Petugas itu, yang name tag-nya bertuliskan "Basuki :hover {color: red;}", menghela napas panjang, seolah pertanyaan itu adalah bug paling menjengkelkan hari itu. "Artinya sistem layout bandara sedang menghitung ulang posisi semua elemen, Pak. Ada penambahan elemen baru di Gate 7—mesin penjual kaus kaki otomatis dengan `position: absolute;`—yang sedikit mengganggu *flow* penumpang. Harap bersabar selagi *rendering engine* kami bekerja."

Purnomo hanya bisa mengangguk pelan. Dia seorang *web developer*, terbiasa dengan istilah-istilah itu, tapi mendengarnya diterapkan pada bangunan fisik bandara terasa seperti mimpi demam setelah makan durian kadaluarsa. Ini adalah penerbangan pertamanya dengan Maskapai Kaskade Air, maskapai yang terkenal dengan penerapan prinsip-prinsip *Cascading Style Sheets* pada setiap aspek operasionalnya. Brosur mereka, yang ia pegang sekarang, dicetak dengan font Papyrus berwarna hijau limau di atas latar belakang oranye terang—sebuah kejahatan desain yang biasanya akan membuatnya langsung menutup tab browser, tapi di sini, itu adalah artefak fisik. Di pojok kanan bawah brosur, tercetak kecil: "Desain ini *inherits* dari induk perusahaan. *Specificity* mungkin berlaku." Brosur itu terasa agak lengket.

## Check-In dengan Margin Negatif

Antrean check-in bergerak lambat, bukan karena jumlah penumpang, tapi karena aturan `margin` dan `padding`. Setiap penumpang diwajibkan berdiri tepat di dalam kotak `div` yang digambar di lantai, dengan `margin-bottom: 20px;` yang ketat. Petugas check-in, seorang wanita bernama Wulan `::before {content: '!')`;`, mengukur koper Purnomo dengan alat aneh yang mirip jangka sorong raksasa.

"Hmm," gumam Wulan, menatap layar tabletnya. "Dimensi koper Anda `350px` kali `550px` kali `200px`. Tapi `box-sizing`-nya masih `content-box`. Sesuai regulasi KA-CSS-Regulation-7.2b, semua bagasi harus menggunakan `box-sizing: border-box;` untuk konsistensi layout di kompartemen atas."

"Eh? Maksudnya?" Purnomo bingung.

"Artinya, Pak," Wulan menjelaskan dengan sabar, seolah pada anak kecil yang baru belajar tag `<p>`, "Ukuran total koper Anda harus sudah termasuk `padding` dan `border`-nya. Kalau tidak, bisa terjadi *overflow* di bagasi kabin. Mau di-refactor sekarang? Ada biaya tambahan untuk *inline styling*."

Purnomo, yang tidak ingin kopernya di-'refactor' (apa pun artinya itu), dengan cepat setuju membayar biaya tambahan. Wulan kemudian menempelkan stiker bertuliskan `!important` di atas label bagasinya. "Ini untuk memastikan *style* koper Anda tidak di-*override* oleh *style* koper lain di dekatnya," jelasnya.

Setelah melewati keamanan (di mana seorang petugas dengan alat pendeteksi logam mencari `hidden elements` dan `z-index` yang mencurigakan), Purnomo akhirnya menuju ruang tunggu Gate 404 (Not Found, tapi sepertinya memang ini gatenya). Di sana, kekacauan `float` semakin menjadi-jadi. Penumpang tampak 'mengambang' ke kiri dan kanan tanpa pola yang jelas, beberapa bahkan tampak tumpang tindih sebagian. Pengumuman boarding terdengar dari speaker dengan suara robotik yang menggunakan `font-family: 'Comic Sans MS', cursive;`—sebuah pilihan yang sangat mengganggu untuk informasi penting.

## Kabin Kelas :Flex

Memasuki pesawat Kaskade Air KA-101 terasa seperti masuk ke dalam sebuah website yang dirancang oleh komite. Dinding kabin memiliki `background-image: url('awan-pixelated.jpg');` yang berulang secara aneh. Lorongnya sempit, jelas menggunakan `width: fit-content;`.

Pramugari Melati Overflown menyambutnya dengan senyum kaku. Seragamnya memiliki `border-radius: 15px;` di semua sudut kerah dan manset. "Selamat datang di penerbangan KA-101. Silakan menuju kursi Anda sesuai `selector` pada *boarding pass* Anda. Harap pastikan Anda tidak menyebabkan *selector conflict* dengan penumpang lain."

Kursi Purnomo, 12B, berada di kelas `:Flex`. Bukan kelas bisnis atau ekonomi, tapi `:Flex`, yang menurut brosur (yang masih lengket itu), menawarkan "pengalaman duduk yang dinamis dan responsif". Kursinya memang aneh. Ada beberapa tuas dan tombol dengan label seperti `justify-content`, `align-items`, dan `flex-grow`. Purnomo mencoba menarik tuas `justify-content: space-between;` dan kursinya tiba-tiba melesat mundur, hampir menabrak penumpang di belakang, sementara ruang kakinya memanjang secara absurd.

"Maaf, Pak!" tegur Pramugari Melati. "Penggunaan properti `flexbox` hanya diizinkan setelah pesawat mencapai ketinggian jelajah dan *layout* kabin stabil. Saat ini, kami masih dalam fase *initial rendering*."

Penerbangan akhirnya lepas landas, diiringi suara mesin yang anehnya terdengar seperti modem dial-up yang sedang mencoba terhubung. Saat pesawat naik, Purnomo merasakan sensasi aneh. Bukan turbulensi biasa, tapi lebih seperti seluruh kabin sedang mengalami *layout shift*. Benda-benda di meja lipatnya bergeser sedikit ke kiri, lalu ke kanan, seolah-olah *viewport width* kabin berubah-ubah.

"Perhatian para penumpang," suara Kapten Ignotus Balapulang terdengar dari interkom, sedikit terdistorsi seolah melewati kompresi gambar yang buruk. "Kita baru saja mengalami sedikit *Cumulative Layout Shift* (CLS) karena perubahan mendadak pada *atmospheric pseudo-elements*. Tim *frontend*... maksud saya, tim navigasi kami sedang menerapkan beberapa *hotfix*. Mohon tetap kenakan sabuk pengaman Anda, yang propertinya telah diatur ke `position: sticky;`."

Makanan disajikan dalam wadah berbentuk `<div>` dengan beberapa kompartemen `<span>` berisi nasi, lauk (yang tampak seperti `placeholder image`), dan sayuran (dengan `opacity: 0.7;`). Rasanya? Tidak terdefinisikan. Seperti `null` atau `undefined`.

## Konflik Gaya di Udara

Setengah perjalanan, lampu kabin mulai berkedip-kedip antara biru terang dan merah muda pucat. Pengumuman dari kokpit terdengar lagi, kali ini suara Kapten Ignotus terdengar lebih panik.

"Para penumpang yang terhormat... eh, sepertinya kita mengalami... *specificity war* yang cukup serius di bagian sayap kiri. Ada *inline style* tak dikenal yang meng-*override* aturan `transform: rotate()` aerodinamis kami. Kami mencoba menggunakan selector yang lebih spesifik, bahkan `!important`, tapi... *style* ini sangat persisten."

Kepanikan mulai menyebar. Beberapa penumpang mulai mencoba 'menginspeksi elemen' jendela dengan menempelkan wajah mereka dan mengetuk-ngetuk kaca. Pramugari Melati berjalan mondar-mandir di lorong, membagikan 'komentar' penenang (`/* Jangan panik, ini hanya bug minor */`) yang dicetak di atas kertas tisu.

"Ini pasti gara-gara elemen baru di Gate 7 tadi!" seru seorang wanita di barisan depan. "Saya tahu `position: absolute;` selalu bikin masalah!"

Tiba-tiba, seorang pria tua berkacamata tebal dengan jas lab putih (yang entah bagaimana bisa lolos keamanan) berdiri. Di dadanya tersemat pin bertuliskan "Dr. Ardy WiryoMargin, Inspektur Layout Senior".

"Tenang, tenang!" seru Dr. Ardy dengan suara menggelegar. "Saya kebetulan sedang dalam penerbangan ini untuk mengaudit *stylesheet* global Kaskade Air. Biar saya lihat."

Dengan gesit, Dr. Ardy mengeluarkan alat yang tampak seperti kaca pembesar raksasa yang terhubung ke tablet kuno. Dia berjalan ke arah jendela darurat di sayap kiri, menyibakkan penutupnya, dan mulai 'menginspeksi' bagian luar sayap.

"Aha!" pekiknya setelah beberapa menit. "Saya menemukannya! Lihat ini!" Dia menunjukkan tabletnya pada Kapten (yang entah bagaimana sudah berada di kabin). "Ada `pseudo-class :after` yang disuntikkan entah dari mana, menempelkan `content: 'wing-wobble.gif'; animation: infinite wobble 1s linear !important;` tepat di *trailing edge* sayap!"

"Dari mana datangnya?" tanya Kapten Ignotus, wajahnya pucat pasi.

Purnomo tiba-tiba teringat sesuatu. Brosur lengket yang masih ada di kantong kursinya. Dia menariknya keluar. Di bagian paling bawah, di bawah tulisan *specificity*, ada baris kode CSS kecil yang hampir tak terlihat, ditulis dengan font Wingdings: `#KA101::wing-left:after { content: 'wing-wobble.gif'; animation: infinite wobble 1s linear !important; /* Sponsored by Warung Kaus Kaki Gate 7 */ }`.

"Ini!" seru Purnomo, mengacungkan brosur itu. "Penyebabnya dari sini! Dari brosur ini!"

Dr. Ardy merebut brosur itu. Matanya membelalak. "Luar biasa! *Cross-site scripting* fisik! Mereka menyuntikkan *style rogue* melalui materi promosi cetak! Jenius... sekaligus mengerikan."

## Resolusi dengan Komentar

Tanpa membuang waktu, Dr. Ardy mengeluarkan spidol permanen raksasa. "Kapten, buka jendela darurat sedikit! Saya perlu menambahkan *override*."

Dengan bantuan beberapa awak kabin yang kuat, jendela darurat sedikit terbuka, angin menderu masuk. Dr. Ardy menjulurkan tangannya dan dengan cepat menulis sesuatu di permukaan sayap: `/* wing-wobble.gif override start */ #KA101::wing-left:after { animation: none !important; content: '' !important; } /* wing-wobble.gif override end */`.

Seketika, getaran aneh pesawat berhenti. Lampu kabin kembali normal. Suara mesin terdengar lebih stabil, mungkin kembali ke `font-weight: normal;`.

Kapten Ignotus menyeka keringat di dahinya. "Terima kasih, Dr. Ardy! Anda menyelamatkan *render* kita hari ini."

Dr. Ardy hanya tersenyum tipis. "Sudah tugas saya memastikan *markup* penerbangan tetap *valid* dan *semantic*."

Pesawat akhirnya mendarat dengan selamat di Bandara Sentosa Flexbox, Kota Renggang. Saat Purnomo mengambil kopernya dari ban berjalan (yang bergerak dengan animasi `keyframes`), dia terkejut melihat kopernya kini berwarna ungu cerah dengan pola polkadot kuning.

Seorang petugas bandara melihat kebingungannya. "Ah, selamat datang di Sentosa Flexbox, Pak. *Stylesheet* bandara kami secara otomatis menerapkan tema lokal pada semua `incoming elements`. Ungu dan polkadot adalah `default style` kami minggu ini."

Purnomo menatap kopernya, lalu ke langit tempat pesawat Kaskade Air baru saja menghilang. Dia tidak tahu harus tertawa atau menangis. Mungkin dia hanya perlu membersihkan *cache*-nya. Atau mungkin, mencari maskapai penerbangan yang masih menggunakan tabel HTML untuk layout. Setidaknya itu lebih bisa diprediksi.

---
**Illustration:** "An elderly scientist in a white lab coat (Dr. Ardy WiryoMargin) frantically writing giant CSS comment code (`/* wing-wobble.gif override start */ ...`) with a huge permanent marker directly onto the wing of an airplane mid-flight, through a slightly open emergency exit window. Wind is blowing papers around inside the cabin. The airplane wing visibly stops wobbling. The style should be slightly whimsical, absurd, cartoonish realism."