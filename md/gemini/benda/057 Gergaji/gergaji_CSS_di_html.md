# Proyek Pemangkasan Properti Digital Secara Harfiah

## Di Mana Kode Bertemu Logam (dan Mungkin Akan Menyesal)

Budi Santoso menatap monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi orang yang mencoba membaca tanggal kedaluwarsa pada kemasan yoghurt di supermarket remang-remang. Di hadapannya terhampar bencana digital yang menyamar sebagai Cascading Style Sheets (CSS) untuk proyek terbaru kantor: "SoulSocks", sebuah platform revolusioner yang bertujuan mempertemukan kaus kaki tunggal dengan pasangannya yang hilang di mesin cuci alam semesta. Masalahnya, kode CSS itu lebih mirip hasil karya seekor gurita mabuk yang diberi akses ke keyboard daripada struktur gaya yang elegan. Elemen-elemen tumpang tindih seperti penumpang di kereta komuter jam sibuk, warna-warna berbenturan dengan semangat permusuhan antar geng, dan *padding* serta *margin* tampak tersebar secara acak oleh dewa kekacauan yang sedang iseng.

"Ini bukan lagi *spaghetti code*," gumam Budi pada dirinya sendiri, "Ini sudah level lasagna yang dipanggang terlalu lama, ditinggalkan di bawah hujan, lalu dilindas truk."

Di sudut mejanya, di antara tumpukan buku manual pemrograman yang sampulnya sudah menguning dan koleksi mug dengan kutipan motivasi yang ironis ("Kerja Keras Mengalahkan Bakat, Tapi Kopi Mengalahkan Keduanya"), tergeletak sebuah artefak aneh: gergaji tangan tua berkarat warisan kakeknya. Kakek Budi adalah seorang tukang kayu ulung yang percaya bahwa masalah apa pun bisa diselesaikan dengan pengukuran yang cermat dan pemotongan yang presisi. Entah bagaimana, gergaji itu berakhir di meja kerja Budi, biasanya berfungsi sebagai penahan kertas yang agak berlebihan atau sebagai pengingat bahwa setidaknya ada satu orang di garis keturunannya yang bisa membuat sesuatu yang nyata.

Hari itu, entah karena tekanan tenggat waktu yang semakin dekat atau karena efek samping dari minuman energi rasa "Blueberry Listrik" yang baru dicobanya, Budi mulai melihat gergaji itu dengan cara yang berbeda. Sebuah ide gila, tidak masuk akal, dan sangat berbahaya mulai terbentuk di benaknya.

## Sebuah Manual Kuno dan Logika yang Membengkok

Kegilaan Budi diperparah oleh penemuan sebuah buku usang berjudul "Menata Dunia Web dengan Presisi: Panduan CSS untuk Pemula yang Berani", terbitan tahun 1999. Buku ini, hadiah dari pamannya yang eksentrik (seorang pria yang pernah mencoba mengajari kucingnya bahasa Isyarat), memiliki pendekatan yang sangat… literal. Di bab tentang menghapus *styling* yang tidak diinginkan, tertulis kalimat ambigu: "Untuk benar-benar *memotong* elemen gaya yang berlebihan atau tidak perlu dari *struktur* Anda, terkadang diperlukan pendekatan yang lebih *langsung* dan *alat yang tepat* untuk memastikan pemisahan yang bersih."

Bagi orang normal, ini jelas metafora. Bagi Budi, yang otaknya kini berjalan pada campuran kafein, keputusasaan, dan interpretasi literal tingkat dewa, kalimat itu seperti wahyu ilahi. "Memotong... struktur... alat yang tepat..." bisiknya, matanya melirik ke arah gergaji berkarat itu. "Tentu saja! Bagaimana aku tidak terpikirkan sebelumnya?"

Rekan kerjanya, Siti Nurhaliza (bukan penyanyi itu, yang ini terobsesi dengan *time tracking* hingga level menghitung durasi kedipan mata), melihat Budi menatap gergaji dengan tatapan penuh arti.
"Budi," katanya tanpa mengalihkan pandangan dari *spreadsheet* pelacakan waktunya, "Waktu idle menatap objek non-produktifmu sudah mencapai 3 menit 47 detik. Itu setara dengan 0.0026% dari total jam kerja mingguan kita. Bisa tolong kembali fokus pada kekacauan *styling* itu?"
"Aku sedang fokus, Siti," jawab Budi, suaranya penuh keyakinan baru yang aneh. "Aku sedang merencanakan... pemangkasan."

Bos mereka, Pak Purnomo, seorang pria tambun yang selalu menggunakan analogi makanan untuk segala hal, kebetulan lewat. "Ada masalah, Budi? Kodenya kusut seperti mi instan yang direbus kelamaan?"
"Lebih parah, Pak," kata Budi. "Ini seperti... seperti mencoba memisahkan kuning telur dari putihnya menggunakan garpu taman."
Pak Purnomo mengangguk paham, meskipun jelas dia tidak paham. "Ah, begitu. Ya sudah, rapikan saja. Anggap saja seperti membuang bagian gosong dari roti bakar. Cepat dan tegas! Jangan sampai merusak bagian yang enak." Nasehat ini, ironisnya, semakin memperkuat tekad Budi. Cepat dan tegas. Alat yang tepat. Gergaji.

## Operasi Pemotongan Server Skala Mikro

Budi memutuskan untuk melakukan "operasi" ini pada server *staging* lama yang terletak di sudut ruangan server yang berdebu dan jarang dikunjungi. Server itu, sebuah menara beige raksasa dari era dot-com, secara teknis masih terhubung ke jaringan internal, meskipun sebagian besar isinya adalah file-file lama tak berguna, termasuk koleksi resep kue rahasia milik istri salah satu pendiri perusahaan. Budi beralasan, jika ini berhasil pada server tua, mungkin bisa diterapkan (dengan lebih hati-hati) pada server produksi. Logikanya sempurna, setidaknya dalam dunianya sendiri.

Dengan mengenakan kacamata pengaman yang biasa ia pakai saat memotong bawang dan sarung tangan berkebun milik petugas kebersihan, Budi mendekati rak server. Gergaji di tangannya terasa berat dan nyata, kontras dengan sifat abstrak masalah yang ingin ia selesaikan. Siti, penasaran dengan penurunan drastis produktivitas Budi (menurut *tracker*-nya), mengintip dari balik pintu.

"Apa yang—" Siti mulai bertanya, tapi terdiam melihat pemandangan itu. Budi sedang menempelkan telinganya ke sisi server, seolah mendengarkan detak jantungnya.
"Aku harus menemukan *node* yang tepat," gumam Budi. "Manual itu bilang 'pisahkan dengan bersih'. Aku harus memotong tepat di antara `<div class='header-yang-mengerikan'>` dan `<nav class='navigasi-mimpi-buruk'>`."

Dengan tekad bulat, Budi mengangkat gergaji. Terdengar suara gesekan logam berkarat yang memekakkan telinga saat ia mulai menggergaji salah satu panel samping server. Bukan kabel, bukan *motherboard*, hanya panel logam penutup. Logikanya: jika *casing*-nya "dipotong", maka *struktur* di dalamnya akan ikut terpengaruh secara metaforis-fisik. Percikan api kecil beterbangan. Siti menutup mulutnya, antara ngeri dan ingin segera mencatat kejadian ini dalam log anomali kantor.

*ZRRRTTT... KLANG!*

Sepotong panel logam jatuh ke lantai. Budi mundur, terengah-engah, menatap hasil karyanya. Di mejanya, layar monitor yang tadinya menampilkan kekacauan CSS SoulSocks tiba-tiba berkedip. Lalu, halaman itu me-render ulang dirinya sendiri. Secara ajaib, *layout*-nya menjadi rapi. Elemen-elemen tersusun harmonis, warna-warna serasi, *padding* dan *margin* terlihat masuk akal. Seolah-olah gergaji itu, melalui tindakan fisik yang absurd, telah mengirimkan perintah `!important` paling kuat di alam semesta langsung ke inti kode.

## Hasil yang Tak Terduga dan Karir Baru

Siti menatap monitor Budi, lalu ke server yang sebagian terbuka, lalu kembali ke monitor. Kalkulator internal di otaknya berputar cepat. "Metode pemotongan fisik... Waktu eksekusi: 1 menit 12 detik. Dibandingkan estimasi debugging manual 8 jam kerja... Efisiensi meningkat 39.900%." Matanya berbinar dengan cahaya penemuan ilmiah.

Pak Purnomo datang tergopoh-gopoh karena mendengar suara gaduh. "Ada apa ini? Suaranya seperti orang mencoba membelah kelapa dengan sendok?"
"Saya... saya memperbaiki CSS-nya, Pak," kata Budi, masih sedikit syok karena metodenya berhasil.
Pak Purnomo melihat layar Budi, lalu ke server yang rusak. Alisnya terangkat. "Kamu memperbaikinya... dengan itu?" tanyanya, menunjuk gergaji.
Budi mengangguk pelan.
Pak Purnomo terdiam sejenak, lalu tersenyum lebar. "Luar biasa, Budi! Pendekatan *out-of-the-box*! Atau dalam kasus ini, *into-the-box*... dengan gergaji! Ini baru inovasi! Mengingatkanku pada cara nenekku memisahkan biji durian dari dagingnya pakai linggis kecil."

Sejak hari itu, Budi Santoso dikenal di kantor bukan hanya sebagai programmer, tetapi sebagai "Konsultan Senior Pemecahan Masalah Digital Secara Kinetik". Gergaji kakeknya kini dipajang di lobi kantor dalam kotak kaca, dengan plakat bertuliskan: "Alat yang Merevolusi Pemangkasan Kode Kami". Dan proyek SoulSocks? Entah bagaimana, platform itu sukses besar, meskipun tidak ada yang tahu pasti apakah keberhasilannya karena perjodohan kaus kaki yang akurat atau karena cerita aneh di balik kerapian antarmukanya. Budi sendiri hanya tersenyum misterius setiap kali ditanya rahasianya, sambil diam-diam mempertimbangkan apakah palu godam bisa digunakan untuk memperbaiki *database query* yang lambat.

---
**Illustration:** "A bewildered office worker in safety goggles and gardening gloves sawing into the side panel of an old beige computer server tower with a rusty hand saw. Sparks are flying lightly. In the background, another coworker wearing a headset is meticulously timing the event with a stopwatch while sipping coffee calmly. The office environment looks mundane except for this absurd activity. Style: cartoonish, slightly surreal, capturing the mundane absurdity."