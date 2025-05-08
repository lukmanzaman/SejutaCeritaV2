# Algoritma Manis Tak Terstruktur

## Sebuah Dilema Penataan Elemen Pencuci Mulut

Bambang Kuncoro bukanlah orang jahat. Ia hanya... spesifik. Terlalu spesifik, mungkin. Setelah karir singkatnya sebagai pengembang web junior berakhir secara spektakuler—insiden yang melibatkan percobaan menerapkan properti `float: right;` pada tumpukan dokumen pajak bosnya yang kebetulan sedang tidak mengapung sama sekali—Bambang memutuskan menyalurkan keahliannya ke bidang yang lebih... cair. Es campur.

Di sudut warung sederhana milik Bu Parti, yang lebih terkenal karena gosip antar pelanggannya daripada menu andalannya, Bambang sedang menghadapi krisis desain fundamental. Masalahnya bukan pada rasa, bukan pula pada kesegaran bahan. Masalahnya, menurut Bambang, terletak pada *struktur visual* dan *konsistensi tata letak* elemen-elemen dalam mangkuk es campur Bu Parti yang legendaris itu.

"Bu," ujar Bambang dengan nada serius, menunjuk semangkuk es campur yang tampak sangat normal di mata siapapun kecuali dirinya. "Perhatikan *alignment* cincau hitam ini. Secara estetika, ini kacau. Seharusnya ia memiliki `vertical-align: middle;` yang presisi terhadap sumbu Y mangkuk, dengan `margin` yang konsisten dari butiran mutiara."

Bu Parti, seorang wanita paruh baya yang telah menyaksikan lebih banyak drama percintaan di warungnya daripada sinetron mana pun, menghela napas. "Mbang," katanya sabar, "Itu cincau. Tinggal disendok, masuk mulut, kunyah. Selesai."

"Tapi Bu, ini soal *user experience*!" sergah Bambang, matanya berbinar oleh semangat yang biasanya hanya ditemukan pada orang yang baru saja menemukan *bug* kritis pada pukul tiga pagi. "Bagaimana konsumen bisa menikmati alur rasa yang optimal jika *layout*-nya berantakan? Cincaunya terlalu `left-aligned`, sementara serutan kelapa muda ini jelas-jelas kekurangan `padding`!"

Bu Parti memijat pelipisnya. Ini sudah minggu ketiga Bambang melakukan "optimalisasi antarmuka kuliner" di warungnya. Awalnya ia hanya pelanggan biasa yang mengeluh tentang "resolusi" alpukat yang terlalu rendah. Entah bagaimana, keluhan itu bermetamorfosis menjadi proyek pribadi Bambang untuk merevolusi dunia es campur menggunakan Cascading Style Sheets.

## Implementasi Kode dan Komplikasi Tak Terduga

Bambang mengeluarkan laptopnya yang ditempeli stiker "CSS is Awesome" yang ironisnya mulai mengelupas. Ia membuka sebuah *text editor*.

"Begini, Bu," jelasnya, mengetik dengan kecepatan mengkhawatirkan. "Kita definisikan dulu *selector* utamanya: `#es-campur-bu-parti`. Lalu kita atur properti dasarnya. Untuk cincau, kita bisa pakai `#es-campur-bu-parti .cincau { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); border-radius: 5px; }`. Ini akan memastikan cincau selalu di tengah, rapi, dan sedikit melengkung di sudutnya."

Bu Parti menatap layar, lalu ke mangkuk es campur, lalu kembali ke layar. "Terus cincaunya pindah sendiri gitu kalau kamu ketik?" tanyanya, separuh berharap separuh takut.

"Ya... tidak secara harfiah, Bu," jawab Bambang, sedikit kecewa karena hukum fisika belum mengejar kemajuan teknologi web. "Tapi ini adalah *blueprint* idealnya! Kita harus secara manual menata bahan-bahannya sesuai spesifikasi ini."

Maka dimulailah upaya penataan manual. Bambang, dengan pinset dan penggaris kecil, mencoba mengatur posisi setiap potongan nangka agar memiliki `margin-bottom: 10px;`. Ia mencoba memberikan efek `opacity: 0.8;` pada sirup merah dengan cara mengencerkannya sedikit—yang tentu saja gagal total karena sirup cenderung menyebar dan meresap, bukan menjadi transparan secara terkontrol. Upayanya menerapkan `z-index` agar kolang-kaling selalu tampak di atas tape singkong berakhir dengan kekacauan lengket.

"Mungkin kita butuh *framework*," gumam Bambang setelah satu jam berkutat tanpa hasil yang memuaskan secara visual maupun struktural. "Bootstrap Es Campur? Atau mungkin pendekatan minimalis ala Tailwind Cendol?"

Bu Parti hanya bisa berdoa dalam hati agar pelanggan berikutnya memesan teh hangat saja.

Di tengah frustrasinya, Bambang memperkenalkan elemen baru yang ia sebut sebagai "peningkat dinamisme rasa". Sebuah toples kecil berisi pasta durian yang telah difermentasi secara khusus—resep rahasia peninggalan kakek buyutnya yang, menurut legenda keluarga, pernah membuat seekor kerbau menari salsa.

"Ini akan kita beri ID `#durian-dinamis`," katanya antusias. "Dan kita terapkan *animation*: `@keyframes pulse { 0% { transform: scale(1); } 50% { transform: scale(1.1); } 100% { transform: scale(1); } } #durian-dinamis { animation: pulse 1.5s infinite ease-in-out; }`."

"Jadi... durennya nanti kedip-kedip?" tanya Bu Parti, semakin yakin bahwa salah satu dari mereka—kemungkinan besar Bambang—membutuhkan liburan panjang.

"Bukan kedip-kedip, Bu! Berdenyut! Memberikan sensasi rasa yang dinamis dan *engaging*!"

## Sebuah Perbaikan Mendesak dan Gaya Tetap Semesta

Beberapa hari kemudian, setelah serangkaian kegagalan implementasi CSS manual dan keluhan pelanggan tentang es campur yang "terlalu terstruktur" atau "kurang organik", Bambang mencapai titik puncaknya. Sebuah pesanan khusus datang: es campur tanpa nangka, ekstra tape, cincau harus berbentuk heksagonal, dan—ini yang paling penting—sensasi durian dinamis harus lebih *subtle*.

"Subtle? Bagaimana bisa membuat `@keyframes` menjadi subtle?" gerutu Bambang. Ia menatap toples pasta durian fermentasi itu. Lalu sebuah ide gila, jenis ide yang biasanya muncul tepat sebelum ledakan atau penemuan besar, terlintas di benaknya.

"Bu Parti! Saya butuh mixer!" seru Bambang. Bukan mixer biasa, tentu saja. Ia mengeluarkan perangkat aneh dari tasnya—sebuah mixer tangan yang telah dimodifikasi dengan kabel-kabel menjuntai dan sebuah *interface* kecil yang terhubung ke laptopnya. "Saya akan coba menerapkan aturan `!important` langsung ke struktur molekul durian ini!"

Bu Parti mundur perlahan. "Mbang, itu cuma duren..."

"Tidak, Bu! Ini adalah *node* dalam DOM (Dessert Object Model) kita!" Bambang mengetikkan serangkaian perintah aneh, mengubah kode CSS menjadi frekuensi audio yang disalurkan melalui mixer modifikasinya. Ia mengarahkan ujung mixer ke pasta durian. `#durian-dinamis { position: fixed !important; bottom: 20px; right: 20px; background-color: #FFD700 !important; }`.

Mixer bergetar hebat, mengeluarkan suara dengung rendah yang membuat gigi terasa ngilu. Pasta durian dalam toples mulai berpendar samar dengan warna kuning keemasan (#FFD700). Lalu, sesuatu yang sangat tidak diharapkan—bahkan oleh Bambang—terjadi.

Pasta durian itu tidak hanya berpendar. Ia terangkat perlahan dari toplesnya. Bukan melayang biasa. Ia tampak... terpaku. Terpaku pada posisi sekitar 20 sentimeter dari dasar mangkuk es campur yang sedang disiapkan Bambang, dan sekitar 20 sentimeter dari tepi kanan mangkuk. Bambang mencoba menggeser mangkuk itu. Anehnya, gumpalan pasta durian itu tetap pada posisinya, seolah-olah koordinat `bottom: 20px; right: 20px;` itu tidak relatif terhadap mangkuk, melainkan relatif terhadap... warung? Kota? Planet Bumi?

"Astaga," bisik Bambang. "Properti `position: fixed;`-nya merujuk pada *viewport* global!"

Mangkuk es campur itu kini memiliki gumpalan durian fermentasi berwarna emas yang melayang angkuh di dalamnya, menolak untuk bergerak bersama mangkuk, menentang gravitasi dan semua hukum fisika yang dikenal Bu Parti.

## Solusi Analog untuk Masalah Digital

Bu Parti menatap gumpalan durian yang melayang dengan tatapan kosong selama sepuluh detik penuh. Lalu, tanpa berkata apa-apa, ia mengambil sendok sayur stainless steel terbesar yang dimilikinya. Dengan satu ayunan cepat dan bertenaga—tenaga yang terakumulasi dari bertahun-tahun menghadapi pelanggan rewel dan teori konspirasi Bambang—ia menghantam gumpalan durian itu.

*TRAAANG!*

Gumpalan durian itu jatuh kembali ke dalam mangkuk dengan bunyi 'plop' yang tidak memuaskan. Efek `position: fixed; !important;` itu rupanya tidak dirancang untuk menahan serangan sendok sayur Bu Parti. Es campur muncrat ke mana-mana, termasuk ke kacamata Bambang.

Keheningan melanda warung. Bambang membersihkan kacamatanya. "Menarik," gumamnya. "Tampaknya ada *bug* pada *collision detection* saat properti `fixed` diinterupsi oleh gaya eksternal non-CSS. Perlu *patching*."

"Mbang," kata Bu Parti dengan suara datar yang berbahaya. "Mulai detik ini, satu kata lagi tentang CSS, HTML, JavaScript, atau kode komputer apapun di dekat es campur saya, sendok sayur ini akan menemukan *bug* di kepalamu. Paham?"

Bambang mengangguk cepat. Revolusi es campur berbasis CSS tampaknya harus ditunda. Keesokan harinya, ia terlihat sedang mencoba menata koleksi kaos kakinya di lemari menggunakan struktur `<table>` HTML, lengkap dengan `colspan` dan `rowspan` untuk kaos kaki yang hilang pasangannya. Beberapa masalah memang bersifat universal.

---
**Illustration:** "A bewildered middle-aged Indonesian woman street food vendor, wearing an apron, stares wide-eyed with a large metal ladle raised menacingly. In front of her, a bowl of Es Campur (mixed iced dessert) has exploded slightly. A nerdy young man with thick glasses, splattered with syrup, looks down at the messy bowl with intense concentration, ignoring the vendor's anger. A weirdly modified hand mixer lies discarded nearby. Style: humorous, exaggerated cartoon realism, slightly chaotic."