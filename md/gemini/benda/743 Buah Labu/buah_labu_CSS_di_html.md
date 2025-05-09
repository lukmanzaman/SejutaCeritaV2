# Kode Oranye di Ruang Kerja

## Alarm Tengah Malam di Dunia Maya (yang Sebenarnya Masih Sore)

Jarwo Kuncoro menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penampakan diskon besar-besaran kopi luwak sintetis favoritnya atau notifikasi bahwa cicilan panci kuantumnya akhirnya lunas. Namun, kali ini penyebabnya jauh lebih mengerikan. Website Klub Pecinta Terasi Fermentasi Dingin se-Jabodetabek (KPTFD-J), klien terbarunya yang paling… ehm, *beraroma*, tampak seperti baru saja dilewati kawanan badak yang sedang berlatih tarian salsa.

Semua elemen `div` yang seharusnya tertata rapi kini saling tumpang tindih dengan semangat anarkis. Tombol "Pesan Terasi Sekarang Juga!" melayang genit di sudut kiri atas, sebagian terpotong. Gambar-gambar terasi unggulan—kebanggaan KPTFD-J—berputar-putar lambat dengan efek `transform: rotate(3deg);` yang jelas-jelas tidak pernah Jarwo tulis. Bahkan paragraf deskripsi tentang filosofi fermentasi dingin kini ditampilkan dengan font Papyrus berwarna magenta menyala. Papyrus! Sebuah kejahatan terhadap kemanusiaan digital!

"Tidak mungkin," gumam Jarwo, jemarinya menari panik di atas keyboard mekanikalnya yang berisik (dia bersumpah bunyinya membantu proses berpikir, meski tetangga sebelah sering menggedor tembok). "CSS-ku sempurna. Aku menghabiskan tiga jam hanya untuk memastikan `padding` pada logo ikan teri itu presisi hingga piksel terakhir."

Dia membuka *developer tools* di browsernya. Tab 'Styles' menampilkan pemandangan yang lebih horor daripada film tentang badut pembawa gergaji mesin. Ada properti-properti aneh yang belum pernah ia lihat seumur hidupnya sebagai pengembang web paruh waktu yang bercita-cita penuh waktu (jika saja klien bisa membayar tepat waktu).

`vegetable-align: slightly-lopsided;`
`gourd-padding: 1.7 root-vegetable-units;`
`squash-shadow: 3px 3px 5px rgba(128, 128, 0, 0.5); /* Olive? Seriously? */`

"Apa-apaan ini?!" seru Jarwo, hampir menumpahkan sisa kopi luwak sintetisnya (batch kali ini terasa agak seperti ban dalam bekas). "Sejak kapan ada unit `root-vegetable-units`? Apakah ini ulah peretas dari asosiasi pesaing, Klub Pecinta Petis Udang Rebon?"

Dia panik membuka aplikasi chatting dan menghubungi Helmi, teman sesama developernya yang terkenal dengan solusi-solusi yang brilian namun seringkali membutuhkan gelar doktor fisika kuantum untuk dipahami.

**Jarwo:** Helmi! Gawat! Website KPTFD-J kena hack! Ada kode CSS aneh muncul entah dari mana! `vegetable-align`! Pernah dengar?
**Helmi:** (Setelah jeda 5 menit, mungkin sedang merenungkan makna alam semesta atau mencari meme kucing yang pas)
**Helmi:** Hmm, `vegetable-align`? Itu fitur eksperimental dari browser *'Brokoli Browser'* versi nightly build 0.0.1alpha-rc3-patch-tuesday, mungkin? Coba cek User Agent string klien. Atau mungkin itu properti dari library CSS baru berbasis WebAssembly yang dikompilasi dari bahasa LISP dialek Sunda Kuno? Sudah coba `!important` di semua properti?
**Jarwo:** Ini website terasi, Helmi! Bukan proyek CERN! Dan jangan mulai lagi soal `!important`!
**Helmi:** Kalau begitu, jelas ini masalah *state management* di level *root DOM node*. Solusinya mudah: refactor semua frontend pakai SvelteKit, backend pakai Rust dengan Actix Web, database pakai SurrealDB, dan deploy ke cluster Kubernetes pribadi yang kamu hosting di Raspberry Pi di bawah kasur. Nanti aku kirim link tutorial 87 bagiannya.
**Jarwo:** (Menutup chat dengan frustrasi) Kadang aku curiga Helmi itu sebenarnya AI yang dirancang untuk membuat developer lain merasa bodoh.

Jarwo kembali menatap kode aneh itu. Dia mencoba menghapusnya, menggantinya, menimpanya dengan gaya lain. Setiap kali dia me-refresh halaman, kode sayur-mayur itu kembali lagi, seolah mengejeknya. Website KPTFD-J tetap menjadi kanvas surealis kekacauan digital.

## Introduksi Sebuah Labu yang Mencurigakan

Di sudut ruangan kerja Jarwo, di antara tumpukan buku "Belajar HTML dalam 24 Jam" (yang sudah dimilikinya selama 3 tahun) dan kabel-kabel yang menyerupai sarang ular piton, tergeletak sebuah labu. Bukan labu Halloween yang menyeramkan, tapi labu kuning jenis Kabocha yang tampak sangat organik dan sedikit sombong. Ukurannya sedang, kulitnya mulus dengan beberapa guratan hijau tua, dan batangnya masih menempel, melengkung angkuh.

Labu itu adalah 'oleh-oleh' dari Bu Parmi, tetangga sebelah yang meyakini bahwa semua penyakit modern disebabkan oleh kekurangan serat labu dalam diet perkotaan. Bu Parmi seringkali muncul di depan pintu Jarwo dengan hasil kebunnya yang melimpah, mulai dari cabai rawit yang bisa melubangi lambung hingga terong ungu seukuran lengan bayi. Jarwo biasanya menerima dengan sopan, lalu diam-diam menaruhnya di sudut ruangan, berniat memberikannya kepada petugas kebersihan (yang selalu menolak dengan sopan).

Labu Kabocha ini sudah ada di sana selama tiga hari. Jarwo tidak terlalu memperhatikannya, selain sesekali menggunakannya sebagai ganjalan pintu darurat saat angin bertiup kencang.

Namun, saat Jarwo sedang menatap nanar ke layar, mencoba mencari tahu mengapa warna latar belakangnya berubah menjadi `background-color: compost-brown;` (serius, siapa yang membuat nama warna ini?), dia melihat sesuatu dari sudut matanya. Labu itu. Sepertinya… berdenyut? Sangat lembut, nyaris tak terlihat.

"Efek kafein," gumam Jarwo, memijat pelipisnya. "Atau mungkin halusinasi akibat terlalu lama melihat kode Papyrus magenta."

Dia kembali fokus pada layar. Dia memutuskan untuk mencoba pendekatan drastis: menghapus seluruh file `style.css` dan melihat apa yang terjadi. Dengan tangan gemetar, dia menekan `Delete`. Dia me-refresh halaman.

Hasilnya? Lebih parah. Halaman itu kini benar-benar kosong, kecuali satu gambar terasi fermentasi yang diperbesar hingga memenuhi seluruh layar, dengan tulisan "404 - File Gaya Tidak Ditemukan, Tapi Saya Tetap Stylish" melayang di atasnya dengan font Comic Sans oranye terang.

Dan labu di sudut ruangan? Kini tampak sedikit lebih mengkilap. Hampir seperti… puas?

"Oke, ini sudah tidak lucu," kata Jarwo pada ruangan yang kosong. "Mungkin router WiFi Bio-Quantum™ murahan yang kubeli dari iklan pop-up itu akhirnya menggoreng otakku." Router itu, sebuah perangkat berbentuk dodecahedron aneh yang berkedip-kedip dengan lampu LED warna pelangi, memang tampak sedikit lebih antusias dari biasanya.

## Percakapan Lintas Spesies (Semacam)

Frustrasi mencapai puncaknya. Jarwo berdiri dan mondar-mandir di ruangannya yang sempit. Dia mulai berbicara sendiri, sebuah kebiasaan yang sering muncul saat tenggat waktu mendekat dan kode menolak bekerja sama.

"Kenapa kamu lakukan ini padaku, CSS? Kita dulu teman baik! Aku memberimu `class`, `id`, `selector` yang indah! Aku bahkan belajar Flexbox dan Grid demi kamu! Kenapa kamu mengkhianatiku dengan `vegetable-align`?!"

Dia berhenti di depan labu Kabocha itu. Entah karena putus asa atau dosis kafein sintetis yang mulai mencapai tingkat berbahaya, dia menatap labu itu lekat-lekat.

"Atau jangan-jangan... ini ulahmu?" tuduh Jarwo, menunjuk labu itu dengan jari telunjuk. "Kamu terlihat mencurigakan sejak datang ke sini. Terlalu… oranye."

Labu itu, tentu saja, tidak menjawab. Hanya diam membisu dengan keanggunan sayuran.

Jarwo mendengus. "Konyol. Aku berbicara dengan labu." Dia kembali ke komputernya. Iseng, dia mencoba mengetik properti CSS yang benar-benar normal di *inspector tools*.

`color: blue;`

Dia menekan Enter. Di layar, judul utama website KPTFD-J berubah menjadi biru. Tapi ada yang aneh. Birunya bukan biru standar. Lebih seperti biru langit setelah hujan yang baru saja dibersihkan oleh pelangi. Dan labu di sudut ruangan? Guratan hijaunya tampak sedikit lebih menonjol.

Jarwo terbelalak. Dia mencoba lagi.

`font-family: 'Courier New', monospace;`

Teks di layar berubah menjadi Courier New. Dan labu itu? Permukaannya tampak sedikit lebih... *bertekstur*, seperti kertas ketik lama.

"Tidak mungkin..." bisik Jarwo. Dia memberanikan diri. Dia mengetik salah satu properti aneh yang muncul tadi.

`squash-shadow: none;`

Bayangan aneh berwarna zaitun di sekitar gambar terasi menghilang. Dan labu itu? Tampak sedikit 'kempis', seolah kehilangan sesuatu.

Jantung Jarwo berdebar kencang. Dia menoleh ke arah router WiFi Bio-Quantum™. Lampu pelangi berkedip semakin cepat. Mungkinkah... mungkinkah router super canggih (atau super aneh) ini menciptakan semacam koneksi nirkabel antara kode CSS-nya dan... labu organik?

"Oke, mari kita uji teori gila ini," gumam Jarwo. Dia tidak mengetik di komputer. Dia berdehem dan berbicara langsung pada labu itu dengan suara sejelas mungkin.

"Hei, Labu! Ehm... `padding: 30px;`!"

Di layar, semua elemen tiba-tiba mendapatkan ruang bernapas ekstra 30 piksel di sekelilingnya. Dan labu itu? Tampak sedikit lebih... gembung.

Jarwo hampir pingsan. "Jadi... selama ini... aku melakukan *debugging* pada sayuran?"

## Gaya Hidup Baru Berbasis Labu

Penemuan ini mengubah segalanya. Jarwo menyadari bahwa dia tidak bisa begitu saja membuang labu itu. Jika dia melakukannya, website KPTFD-J akan kembali ke kondisi anarkis, atau lebih buruk lagi, menampilkan pesan error tentang 'Koneksi Hortikultura Terputus'. Dia juga tidak bisa menjelaskan ini pada klien. ("Maaf, Pak Ketua Klub Terasi, tampilan websitenya agak off hari ini karena labu saya lagi nggak mood.")

Solusinya? Dia harus beradaptasi.

Keesokan paginya, rutinitas Jarwo berubah total. Setelah menyeduh kopi luwak sintetisnya (dia mulai curiga kopi ini ada hubungannya dengan semua ini), dia mengambil semprotan air dan mendekati sang labu.

"Selamat pagi, Yang Mulia Labu," sapanya hati-hati. "Bagaimana tidurmu? Apakah pupuk kompos digital semalam cukup? Hari ini kita ada revisi kecil untuk KPTFD-J. Mereka ingin tombol 'Pesan Sekarang' lebih menonjol."

Dia menyemprotkan sedikit air ke labu itu. "Bagaimana kalau... `background-color: #FFBF00;` untuk tombolnya?"

Labu itu tidak bergerak.

"Hmm, mungkin terlalu kuning? Oke, oke. `background-color: #FFA500;`? Oranye klasik?"

Labu itu sedikit bergetar. Di layar monitor Jarwo (yang sengaja dia nyalakan menghadap labu), tombol 'Pesan Sekarang' berubah warna menjadi oranye cerah.

"Bagus! Terima kasih atas kerjasamanya," kata Jarwo lega. "Sekarang, untuk `border-radius`-nya..."

Hari-hari berikutnya adalah petualangan dalam desain web berbasis sayuran. Jarwo belajar bahwa labu itu sangat pemilih. Dia membenci warna `beige` ("Terlalu pucat! Tidak bersemangat!"), menyukai `box-shadow` yang halus, dan punya preferensi aneh terhadap `z-index` yang membuat beberapa elemen kadang muncul di tempat yang tidak terduga. Jika Jarwo lupa menyiraminya atau tidak 'berkonsultasi' dengan sopan, labu itu akan 'ngambek' dan mengubah semua font menjadi Wingdings.

Anehnya, klien KPTFD-J sangat menyukai desain baru yang 'organik' dan 'dinamis' ini. Mereka bahkan memberi Jarwo bonus berupa satu toples terasi fermentasi dingin edisi terbatas (yang baunya membuat kucing tetangga pingsan).

Helmi, tentu saja, punya teori sendiri saat Jarwo mencoba menjelaskan (tanpa menyebut labu secara eksplisit, hanya 'anomali lingkungan bio-digital').

**Helmi:** Ah, jelas itu fenomena resonansi stokastik antara *flux capacitor* di routermu dengan medan kuantum lokal yang dipengaruhi oleh komposisi tanah di pot tanaman terdekat. Solusinya? Bangun *Faraday cage* mini di sekitar workstation-mu menggunakan aluminium foil bekas bungkus nasi uduk. Atau upgrade ke router WiFi Antimateri™. Aku ada link diskonnya.

Jarwo hanya tersenyum. Dia tahu kebenarannya, se-absurd apapun itu. Dia mungkin satu-satunya web developer di dunia yang file CSS utamanya adalah labu Kabocha organik. Ini mungkin bukan karir yang dia bayangkan, tapi setidaknya, ruang kerjanya sekarang berbau sedikit lebih... sehat? Atau mungkin itu hanya bau terasi. Sulit dibedakan. Yang jelas, dia tidak pernah lagi meremehkan kekuatan sayuran, terutama yang diletakkan di dekat router WiFi Bio-Quantum™.

---
**Illustration:** "A slightly frazzled man (Jarwo Kuncoro) in a messy home office is earnestly talking to a large, proud-looking Kabocha squash sitting near a bizarre dodecahedron-shaped WiFi router blinking rainbow colors. On his computer monitor behind him, a website about fermented shrimp paste (Klub Pecinta Terasi Fermentasi Dingin) is displayed with chaotic, overlapping elements and strange CSS properties like `vegetable-align: slightly-lopsided;` visible in the developer console. The man is gesturing towards the squash as if explaining CSS properties. The overall style should be humorous and slightly surreal."