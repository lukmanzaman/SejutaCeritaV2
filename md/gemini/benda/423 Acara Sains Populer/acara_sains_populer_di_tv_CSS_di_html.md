# Televisi Membutuhkan Sedikit Pengaturan Margin

## Sebuah Pengantar Mengenai Gravitasi Visual dan Ketidakstabilan Piksel

Kanal Edukasi Absurd, atau yang lebih dikenal dengan singkatan KEA TV, bukanlah stasiun televisi biasa. Didirikan dengan dana hibah yang asal-usulnya sedikit kabur—melibatkan rumor tentang lotre yang dimenangkan oleh seekor wombat dan kesepakatan properti yang sangat menguntungkan dengan perusahaan yang menjual kaus kaki berpola flamingo—KEA TV memiliki misi mulia: mencerdaskan bangsa melalui program-program edukatif. Sayangnya, "edukatif" di sini sering kali diterjemahkan sebagai "membingungkan secara spektakuler," terutama ketika menyangkut acara unggulannya, "Dunia Sains Bersama Profesor Prahara."

Profesor Bambang Prahara adalah seorang pria dengan antusiasme yang menular dan dasi kupu-kupu yang selalu miring. Beliau memiliki gelar doktor dalam bidang yang tampaknya berubah setiap minggu (minggu lalu fisika partikel, minggu ini biologi lumut kerak), tetapi semangatnya untuk mempopulerkan sains tidak pernah padam. Masalahnya, semangat Profesor Prahara sering kali harus berhadapan dengan realitas teknologi KEA TV yang, mari kita katakan saja, memiliki kepribadiannya sendiri. Kepribadian ini sebagian besar dibentuk oleh Budi "Klik Kanan" Santoso, kepala departemen IT merangkap teknisi tunggal, yang memandang Cascading Style Sheets (CSS)—bahasa yang mengatur tampilan visual situs web dan, dalam kasus KEA TV, seluruh antarmuka siaran mereka—sebagai semacam seni hitam yang paling baik dihadapi dengan kombinasi kopi kental, doa, dan sering-sering menyalahkan cache browser.

## Ketika Apel Menolak Patuh pada Hukum Newton (dan CSS)

Episode hari itu seharusnya membahas konsep fundamental: gravitasi. Profesor Prahara berdiri di depan layar hijau yang (seharusnya) menampilkan latar belakang laboratorium yang canggih. Di tangannya tergenggam sebuah apel merah ranum, siap untuk didemonstrasikan jatuh ke lantai sebagai bukti tak terbantahkan dari teori Newton.

"Nah, pemirsa yang tercerahkan," Profesor Prahara memulai dengan senyum lebarnya, "Gravitasi adalah gaya tarik-menarik universal antara semua benda yang memiliki massa. Contohnya, apel ini..."

Saat itulah segalanya mulai berjalan tidak sesuai rencana—atau lebih tepatnya, sesuai dengan rencana kacau yang tampaknya dianut oleh file `main_broadcast_styles.css` milik KEA TV. Apel di tangan Profesor Prahara, yang seharusnya jatuh lurus ke bawah saat dilepaskan, malah—di layar pemirsa—mulai melayang perlahan ke atas. Bukan hanya melayang, tapi juga berputar anggun seolah sedang melakukan audisi untuk balet angsa versi buah-buahan.

"...akan jatuh ke bawah karena tarikan Bumi," lanjut Profesor Prahara, agak terganggu oleh tawa kecil dari kru di belakang kamera. Ia belum menyadari anomali visual tersebut. "Ini adalah prinsip dasar..."

Tiba-tiba, teks judul acara, "Dunia Sains Bersama Profesor Prahara," yang biasanya statis di pojok kiri bawah, mulai berputar liar dengan kecepatan mengkhawatirkan, seperti komidi putar yang lepas kendali. Lebih buruk lagi, latar belakang laboratorium canggih mendadak berubah menjadi pola polka dot berwarna hijau limau dan magenta terang yang berdenyut-denyut, seolah seseorang secara tidak sengaja menerapkan properti `animation: strobe-party 0.5s infinite;` pada elemen `<body>`.

"Prinsip... yang sangat... fundamental," Profesor Prahara tergagap, akhirnya melirik monitor kontrol dan menyadari bahwa apelnya kini sedang melakukan gerakan *loop-the-loop* di dekat langit-langit studio virtual. Ekspresinya berubah dari antusias menjadi campuran antara panik dan pasrah yang hanya bisa dicapai oleh seseorang yang terlalu sering berurusan dengan teknologi KEA TV.

## Intervensi Ilahi (atau Sekadar Kode yang Buruk)

Di ruang kontrol, suasana lebih mirip pusat komando saat krisis nuklir daripada studio TV edukasi. Produser acara, wanita paruh baya bernama Ibu Laksmi yang rambutnya mulai memutih prematur sejak bekerja di KEA TV, berteriak ke interkom.

"Budi! Apa yang terjadi dengan visualnya? Profesor Prahara terlihat seperti sedang memimpin disko di luar angkasa!"

Suara Budi terdengar dari speaker, tenang dan sedikit teredam, seolah berbicara dari dalam lemari arsip yang nyaman. "Tenang, Bu Laksmi. Ini mungkin hanya fluktuasi sementara pada medan kuantum kabel fiber optik. Atau mungkin ada tupai yang menggerogoti server lagi. Saya sedang coba atur ulang `z-index` beberapa elemen."

"`Z-index`? Budi, apelnya sekarang menari tango dengan logo stasiun!"

"Ah, ya. Mungkin properti `float: left;` pada logo agak terlalu agresif. Atau mungkin saya salah ketik `color: transparent;` jadi `color: epileptic-fit;`. Sebentar, saya cek."

Sementara itu, di studio, Profesor Prahara mencoba menyelamatkan keadaan dengan beralih ke topik fotosintesis. Sebuah gambar tanaman pot muncul di layar. Setidaknya, itu *dimaksudkan* sebagai tanaman pot. Yang muncul adalah gambar terbalik dari sesuatu yang mirip brokoli berwarna ungu neon, dengan potnya menempel secara aneh di sisi kiri layar seolah dipaksa oleh aturan `position: absolute; left: 0;`.

"Fotosintesis," kata Profesor Prahara dengan gigi terkatup, "adalah proses di mana tumbuhan... eh... menyerap cahaya matahari... yang tampaknya, dalam kasus ini, juga menyebabkan mutasi warna yang signifikan dan orientasi spasial yang membingungkan."

## Debugging Eksperimental dan Teori Kopi Tumpah

Narator merasa perlu menyela di sini untuk memberikan sedikit konteks. KEA TV, seperti disebutkan sebelumnya, dibangun di atas fondasi bekas pabrik biskuit "Renyah Abadi". Pabrik ini ditutup setelah insiden misterius yang melibatkan adonan yang mengembang secara eksponensial dan memenuhi seluruh bangunan. Beberapa staf KEA TV yang lebih percaya takhayul bersumpah bahwa sisa-sisa energi biskuit yang tidak stabil inilah yang kadang-kadang mengganggu peralatan elektronik, termasuk server CSS Budi. Tentu saja, ini omong kosong, tapi lebih menghibur daripada penjelasan Budi tentang "resonansi harmonik pada kapasitor fluks".

Budi, di ruang kontrol, sedang menatap baris-baris kode CSS dengan intensitas seorang biksu mempelajari kitab suci. Setiap kali dia mencoba mengubah sesuatu—misalnya, mengganti `font-family: Arial, sans-serif;` menjadi `font-family: Helvetica, sans-serif;`—efeknya justru semakin aneh. Pada satu titik, semua elemen `<div>` di layar tiba-tiba berubah menjadi lingkaran sempurna, seolah properti `border-radius: 50%;` diterapkan secara universal dan tanpa pandang bulu. Profesor Prahara sekarang terlihat seperti berbicara dari dalam gelembung sabun raksasa.

Kekacauan mencapai puncaknya saat segmen tanya jawab. Pertanyaan dari pemirsa seharusnya muncul sebagai teks elegan di bagian bawah layar. Yang muncul adalah: "APAKAH BUMI ITU DATAR???" dalam font Comic Sans berukuran 72pt, berwarna kuning menyala, dan berkedip-kedip dengan properti `text-decoration: blink;` yang seharusnya sudah usang sejak tahun 1998.

Profesor Prahara tampak siap menangis. Saat itulah Dewi, seorang intern yang bertugas membawakan kopi untuk Budi, tersandung kabel dan tanpa sengaja menumpahkan secangkir besar kopi latte panas ke atas keyboard Budi.

"Aduh! Panas! Keyboard saya!" seru Budi, lebih khawatir pada perangkatnya daripada potensi luka bakar tingkat tiga. Sambil panik membersihkan tumpahan dengan tisu, tangannya secara acak menekan kombinasi tombol yang aneh—Ctrl+Alt+Shift+Semangka (jangan tanya kenapa ada tombol semangka, ini KEA TV).

Dan tiba-tiba... semuanya kembali normal.

Latar belakang menjadi laboratorium yang seharusnya. Teks judul kembali statis dan sopan di pojok. Apel (yang asli, di tangan Profesor Prahara) jatuh ke lantai dengan bunyi *gedebuk* yang memuaskan. Teks Comic Sans yang mengerikan lenyap. Semua `<div>` kembali menjadi persegi panjang yang membosankan.

Di layar monitor Budi, satu baris kode CSS kini terlihat berbeda. Baris yang sebelumnya aktif, entah bagaimana, berbunyi `/* display: utter-pandemonium !important; */` kini telah secara ajaib terkomentari oleh kombinasi tombol panik Dewi: `/* /* display: utter-pandemonium !important; */ */`. Rupanya, tanda komentar ganda adalah kunci untuk menonaktifkan kekacauan.

## Kesimpulan yang Tidak Memuaskan Secara Ilmiah

Acara berakhir dengan Profesor Prahara yang pucat tapi lega, mencoba memberikan ringkasan tentang gravitasi sambil sesekali melirik curiga ke apel di lantai. Budi, di ruang kontrol, dengan bangga mengumumkan kepada Ibu Laksmi bahwa dia baru saja melakukan "prosedur reset kinetik berbasis kafein" yang sangat canggih.

Tidak ada yang pernah tahu pasti bagaimana baris kode `display: utter-pandemonium` itu bisa masuk ke file CSS utama, atau bagaimana ia bisa aktif. Budi bersikeras itu ulah peretas dari stasiun TV sebelah yang iri dengan popularitas acara sains KEA TV (meskipun popularitas itu lebih karena kekacauan visualnya daripada konten ilmiahnya). Dewi sang intern dipuji sebagai pahlawan, meskipun dia menghabiskan sisa hari itu membersihkan sisa kopi dari keyboard Budi.

Dan begitulah kehidupan di KEA TV, di mana batas antara sains, teknologi, seni avant-garde yang tidak disengaja, dan kekacauan murni yang disebabkan oleh satu titik koma yang salah tempat (atau dalam kasus ini, sepasang tanda komentar ekstra) selalu setipis piksel di layar monitor yang berkedip-kedip.

---
**Illustration:** "A comically frazzled TV science host, Professor Prahara, wearing a crooked bow tie, stands amidst a visually chaotic TV studio. On the screen behind him, an apple floats upwards doing a loop-the-loop, the background is a flashing psychedelic polka dot pattern, and the show's title text is spinning wildly. In the foreground, a spilled cup of coffee splashes onto a keyboard, while a nonchalant IT technician, Budi, looks on unfazed. Exaggerated cartoon style, vibrant colors."