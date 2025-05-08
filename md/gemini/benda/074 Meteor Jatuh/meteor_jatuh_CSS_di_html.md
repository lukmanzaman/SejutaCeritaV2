# Tata Letak Langit Dan Kekacauan Kode

## Hari Ketika Piksel Berhamburan

Baskoro menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penjinak bom yang ragu memilih antara kabel merah atau biru, padahal keduanya tampak sama-sama mengancam akan meledakkan harapan dan impiannya (serta, dalam kasus Baskoro, deadline klien yang mendekat). Pagi itu, sesuatu yang sangat, sangat salah sedang terjadi pada mahakarya terbarunya: situs web untuk "Asosiasi Pecinta Aglonema Kabupaten Ngawi".

Semalam, situs itu adalah puncak kesempurnaan digital. Setiap `div` berada di tempatnya yang agung, setiap `padding` diukur dengan presisi nanometer virtual, dan palet warnanya—oh, palet warnanya—adalah simfoni hijau menenangkan yang akan membuat biksu Zen paling tenang pun mengangguk setuju. Namun pagi ini, situs itu tampak seperti hasil perkelahian sengit antara kanvas Jackson Pollock dan program Paint versi beta dari tahun 1995.

Header situs, yang seharusnya menampilkan logo aglonema anggun, kini melayang entah di mana di pojok kanan bawah, sebagian terpotong, dan entah bagaimana, berwarna magenta menyala. Teks paragraf tumpang tindih seperti tumpukan mi instan yang dimasak terlalu lama. Dan yang paling mengerikan, semua gambar aglonema yang indah itu kini memiliki `border-radius: 50%;` yang membuat mereka tampak seperti bola-bola disko hijau berbintik.

"Tidak mungkin," gumam Baskoro, jemarinya menari panik di atas keyboard, membuka *developer tools* browser seolah itu adalah kotak P3K untuk jiwa digitalnya yang terluka. "Aku yakin properti `border-radius` itu tidak ada di CSS-ku. Aku bahkan tidak menyukai lingkaran!"

Ia memeriksa file `style.css` miliknya. Bersih. Rapi. Logis. Tidak ada jejak magenta atau radius pembulatan yang serampangan. Ia mencoba me-refresh halaman. Hasilnya sama kacaunya. Ia mencoba di browser lain. Kekacauan yang sama, hanya sedikit lebih cepat loading-nya. Ia bahkan mencoba melihatnya di ponsel, yang segera ia sesali karena layar kecil itu membuat kekacauan visual tersebut terasa lebih personal dan menghina.

"Mungkin... mungkin ini masalah cache?" bisiknya pada dirinya sendiri, sebuah harapan tipis yang biasanya muncul tepat sebelum keputusasaan total melanda seorang pengembang web. Ia membersihkan cache dengan semangat seorang arkeolog yang membersihkan artefak rapuh. Tidak berhasil.

## Kabar Dari Luar Angkasa Dan Kepanikan Lokal

Saat Baskoro sedang mempertimbangkan untuk banting setir menjadi peternak lele hias, teleponnya berdering. Itu Wati, sesama pengembang web dari kota sebelah, yang suaranya terdengar seperti seseorang yang baru saja menyaksikan kucing kesayangannya mencoba menjelaskan teori relativitas umum.

"Bas! Situsmu baik-baik saja?" tanya Wati tanpa basa-basi.

"Baik-baik saja? Wat, situsku terlihat seperti baru saja dilempari pai oleh segerombolan badut mabuk!" sahut Baskoro. "Kenapa?"

"Sama! Semua situsku juga! Warnanya jadi aneh, layoutnya berantakan total! Tadinya kupikir ini ulah hacker atau pembaruan WordPress terkutuk lagi, tapi ini terjadi di semua platform! Bahkan situs statis HTML-ku yang sederhana!"

Kemudian Wati menyampaikan berita yang lebih aneh lagi. "Kau dengar berita pagi ini? Ada laporan tentang... yah, semacam meteor kecil atau sampah antariksa yang jatuh di dekat perbatasan kabupaten tadi malam. Tidak ada ledakan besar, hanya kilatan cahaya aneh dan suara mendengung seperti kulkas tua."

Baskoro terdiam. Meteor? CSS rusak? Hubungannya apa? Itu seperti menyalahkan gerhana matahari karena roti tawarnya gosong. Absurd. Tapi kemudian, melihat kondisi situs aglonemanya yang kini menampilkan semua teks dalam font Wingdings berwarna kuning neon, absurditas tampak seperti satu-satunya penjelasan yang tersisa.

"Jangan bilang kau berpikir..." Baskoro memulai.

"Aku tidak tahu harus berpikir apa lagi, Bas!" potong Wati. "Tapi coba pikir: kilatan cahaya aneh, suara mendengung... mungkin semacam pulsa elektromagnetik? Atau radiasi kosmik aneh yang hanya mempengaruhi... เอ่อ... interpretasi browser terhadap *Cascading Style Sheets*?"

Teori itu begitu gila sehingga terdengar hampir masuk akal di dunia di mana situs web aglonema bisa tiba-tiba memutuskan untuk menjadi penggemar berat gaya desain tahun 80-an yang paling norak.

## Diagnosa Digital Dan Teori Konspirasi CSS

Kabar menyebar cepat di komunitas teknologi lokal yang kecil namun penuh semangat (dan seringkali panik). Forum online dan grup WhatsApp dipenuhi dengan tangkapan layar situs web yang rusak parah dan teori-teori yang semakin liar.

Ada yang menyalahkan 5G. Ada yang menuduh pemerintah sedang menguji senjata siber baru. Seorang anggota forum yang terkenal eksentrik, Pak Dibyo, seorang pensiunan guru fisika yang kini mendedikasikan hidupnya untuk menemukan kerentanan keamanan pada kalkulator, bahkan memposting teori setebal 15 halaman (lengkap dengan diagram yang digambar tangan) yang menyatakan bahwa meteor itu sebenarnya adalah kapsul alien yang memancarkan "frekuensi resonansi stilistika" yang secara spesifik dirancang untuk mengacaukan properti `margin` dan `padding` di seluruh planet sebagai langkah awal invasi. Menurut Pak Dibyo, alien membenci *whitespace*.

Baskoro, meskipun skeptis, tidak bisa mengabaikan korelasi waktu antara jatuhnya benda langit misterius itu dan munculnya kekacauan CSS. Ia mulai bereksperimen. Ia mencoba mengubah warna latar belakang situsnya dari `#FFFFFF` (putih) menjadi `white`. Anehnya, itu berhasil! Tapi ketika ia mencoba `#000000` (hitam), layarnya malah menampilkan warna oranye terang yang menyakitkan mata.

"Ini tidak masuk akal!" seru Baskoro pada layar komputernya. "Seolah-olah... seolah-olah meteor itu membawa tabel warnanya sendiri dan memaksa browser kita untuk menggunakannya! Dan tabel warnanya dirancang oleh seseorang yang buta warna dan membenci estetika!"

Ia kemudian menemukan pola yang lebih aneh. Properti CSS yang menggunakan unit relatif seperti `%` atau `em` tampaknya lebih rentan terhadap kekacauan daripada unit absolut seperti `px`. Properti `float: left;` membuat elemen menghilang sama sekali, sementara `display: flex;` menyebabkan elemen-elemen tersebut bergetar hebat seolah-olah sedang kedinginan.

"Ini bencana!" ratap Wati di telepon lagi. "Situs e-commerce klienku sekarang menampilkan tombol 'Beli Sekarang' di dalam footer, dan semua harga ditampilkan dalam format tanggal!"

## Solusi Sementara Dan Kesadaran Baru

Di tengah keputusasaan, Baskoro mendapat ide gila. "Bagaimana jika... bagaimana jika kita mencoba menulis CSS dengan cara yang 'salah' menurut standar normal? Mungkin radiasi aneh ini membalikkan logika?"

Dengan semangat coba-coba yang putus asa, ia mulai melakukan hal-hal yang biasanya akan membuatnya bergidik ngeri. Ia menggunakan tag `<center>` yang sudah usang. Ia menulis inline style langsung di elemen HTML. Ia bahkan menggunakan `!important` pada hampir setiap properti, sebuah dosa besar dalam kitab suci CSS.

Dan ajaibnya... berhasil. Sedikit.

Situs aglonemanya tidak kembali sempurna, tapi setidaknya tidak lagi terlihat seperti muntahan pelangi digital. Headernya kembali ke atas, meskipun sedikit miring. Teksnya bisa dibaca lagi, walau font-nya masih agak aneh. Lingkaran-lingkaran gambar aglonema itu kini menjadi oval-oval yang sedikit penyok. Itu bukan kemenangan, tapi setidaknya bukan kekalahan telak.

Berita tentang "solusi gaya lama" menyebar. Para pengembang web di seluruh kabupaten mulai menggali kembali pengetahuan mereka tentang praktik-praktik kuno dari era Geocities, menggunakan tabel untuk layout dan tag `<font>` untuk styling. Itu adalah pemandangan yang menyedihkan sekaligus heroik.

Tidak ada yang tahu pasti apa yang sebenarnya jatuh dari langit malam itu. Apakah itu meteor, satelit rusak, atau kapsul alien pembenci whitespace kiriman Pak Dibyo? Laporan resmi hanya menyebutnya "anomali atmosfer minor". Tapi bagi Baskoro dan para pengembang web lainnya, itu adalah pengingat yang nyata dan sedikit memalukan bahwa di alam semesta yang luas dan kacau ini, bahkan kerapian kode CSS pun tidak abadi.

Baskoro akhirnya berhasil memulihkan situs aglonema ke kondisi yang "cukup baik", meskipun ia harus menambahkan komentar di dalam CSS-nya: `/* Kode ini sengaja dibuat berantakan untuk menangkal efek anomali kosmik. Jangan dioptimalkan! */`. Ia bahkan mulai berpikir, mungkin ada keindahan tersendiri dalam kekacauan. Mungkin sedikit `border-radius` pada aglonema tidak terlalu buruk. Atau mungkin ia hanya terlalu lelah untuk peduli lagi. Yang jelas, ia memutuskan untuk sementara waktu beralih ke *backend development*. Setidaknya di sana, kekacauan tidak terlalu terlihat secara visual.

---
**Illustration:** "A panicked web developer wearing a bewildered expression, sitting in front of a computer screen displaying a completely chaotic website with overlapping text, distorted images in weird colors (like magenta and neon yellow), and buttons floating randomly. Outside the window, a small, smoking crater is visible under a slightly weird-looking sky, perhaps with faint, colorful atmospheric ripples. The overall mood is comedic and absurdly stressful."