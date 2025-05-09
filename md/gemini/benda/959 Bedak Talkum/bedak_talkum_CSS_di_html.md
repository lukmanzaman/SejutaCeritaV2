# Algoritma Bedak Kusut

## Estetika Partikel di Ambang Kekacauan

Warman Wiguno menatap gumpalan bedak talkum di sudut ruang ganti bayi Stasiun Sentral Kotaraya Purnabakti dengan ekspresi yang biasanya hanya diperuntukkan bagi formulir pajak yang dicetak miring atau teh yang terlalu manis. Ini bukan sekadar gumpalan. Ini adalah sebuah deklarasi perang estetika. Ini adalah penghinaan terhadap Pasal 7 Ayat 3b Peraturan Walikota No. 1138/PB/VII tentang Penataan Visual Serbuk Halus di Fasilitas Publik, yang secara spesifik mengatur `particle-distribution: smooth-gradient; lump-formation: none !important;`.

Warman bekerja untuk Departemen Penataan Estetika Bubuk Halus (DPEBH), sebuah entitas birokrasi yang keberadaannya seringkali membuat orang mengernyit, lalu mengangkat bahu, lalu lupa pernah memikirkannya – persis seperti efek kebanyakan rapat komite. Tugasnya, dan tugas DPEBH secara keseluruhan, adalah memastikan bahwa segala bentuk bubuk halus – dari bedak bayi hingga serbuk gergaji di bengkel kayu bersubsidi, bahkan debu kosmik yang sesekali bocor dari observatorium kota yang salah kelola – mematuhi standar visual yang ketat. Standar ini, entah bagaimana caranya dalam sejarah birokrasi yang berkelok dan penuh memo tak terbaca, dikodifikasikan menggunakan dialek CSS (Cascading Style Sheets) yang sangat korup dan penuh tambalan.

Misalnya, peraturan untuk bedak di pangkas rambut vintage mengharuskan properti `powder-puff-application: nostalgic-pat; final-dusting-opacity: 0.7; aroma-profile: "Eau de Bapak-Bapak Bijak";`. Sementara, debu di perpustakaan kota harus mematuhi `dust-layer-thickness: ≤2px; spiderweb-integration: subtle; visibility: low-priority; /* Jangan sampai mengganggu kutu buku */`. Pekerjaan Warman pada dasarnya adalah debugging visual dunia fisik menggunakan sintaks yang dirancang untuk membuat teks di internet berwarna biru alih-alih ungu. Itu adalah pekerjaan yang absurd, tentu saja, tapi setidaknya gajinya cukup untuk membiayai kecintaannya pada teh melati berkualitas sedang dan langganan majalah "Filateli Forensik".

Namun, gumpalan di Stasiun Sentral ini berbeda. Warnanya sedikit terlalu... berkilau. Dan bentuknya? Bukan gumpalan acak. Ini lebih mirip tumpukan `<div>` yang lupa diberi `clear: both;` setelah elemen *float*. Gumpalan itu bahkan tampak berdenyut samar, seolah merender ulang dirinya setiap beberapa detik. Ini adalah jejak pertama dari "Serbuk Kilau Abadi", produk baru yang melanda Kotaraya Purnabakti seperti `font-family: "Wingdings";` yang diterapkan ke seluruh dokumen konstitusi.

"Ini bencana, Warman! Bencana!" Suara Bu Retno Kusmardilah, kepala DPEBH, melengking dari interkom mejanya beberapa jam kemudian. Warman bisa membayangkan bosnya itu sedang mencengkeram Manual Prosedur Operasional Standar (versi 3.14, revisi Omega-7) seolah-olah itu pelampung di lautan birokrasi. "Laporan masuk dari seluruh penjuru kota! Bedak di taman bermain membentuk pola *checkerboard*! Debu di museum sejarah berkilauan seperti disko! Dan... dan seseorang melaporkan bedak talkum di kamar mandinya mulai merespons perintah suara, tapi hanya untuk mengubah warna jadi magenta!"

Warman menghela napas panjang, aroma samar bedak basi dan kertas formulir memenuhi paru-parunya. "Apakah kita sudah mencoba menambahkan `!important` pada semua aturan yang ada, Bu?" tanyanya, sebuah refleks yang tertanam setelah bertahun-tahun berjuang melawan spesifisitas CSS yang bandel.

"Sudah, Warman! Sudah! Bahkan kita sudah coba selector universal `* { powder-behavior: behave-yourself-dammit; }`! Tidak mempan! Serbuk Kilau Abadi ini... dia liar! Dia tidak terikat aturan!"

Warman mengusap pelipisnya. Dia punya firasat buruk bahwa hari ini akan membutuhkan lebih dari sekadar teh melati. Dia mengeluarkan sebuah benda kecil dari laci mejanya: sebuah *powder puff* antik berlapis perak, warisan neneknya yang eksentrik. Benda itu terasa dingin dan anehnya menenangkan di tangannya. Neneknya selalu bilang benda itu punya "daya serap khusus", meskipun Warman curiga itu hanya cara halus untuk mengatakan bedaknya mudah luntur. Entah kenapa, dia selalu membawanya. Kebiasaan lama yang sulit hilang, seperti menggunakan `<table>` untuk layout.

"Mungkin," kata Warman perlahan ke interkom, "kita perlu melihat 'source code'-nya, Bu."

Hening sejenak di ujung sana, hanya terdengar suara gemerisik kertas panik. "Maksudmu... komposisi kimianya, Warman?"

"Bukan, Bu. Maksud saya... *source code*-nya." Warman sendiri tidak yakin apa maksudnya, tapi rasanya itu hal yang benar untuk dikatakan.

## Debugging Realitas Partikel

Kantor DPEBH adalah labirin kubikel berwarna krem pucat yang tampaknya didesain oleh seseorang yang percaya bahwa puncak estetika adalah ketiadaan estetika sama sekali. Lampu neon berdengung dengan nada minor yang konstan, menciptakan suasana penantian abadi akan sesuatu yang tidak akan pernah terjadi – mungkin jam pulang, mungkin pencerahan birokrasi. Di tengah kekacauan laporan Serbuk Kilau Abadi yang terus masuk, Warman merasa seperti *debugger* yang mencoba mencari titik koma yang hilang dalam kode sepanjang satu juta baris, sementara komputernya terbakar, dan keyboardnya terbuat dari puding.

Dia mencoba semua trik di buku manual DPEBH (sebuah dokumen tebal yang lebih banyak berisi diagram alir yang membingungkan daripada solusi praktis): meningkatkan spesifisitas selector (`body #public-spaces .baby-changing-station.corner-unit div.powder-dispenser::particle`), menggunakan `!important` secara berlebihan hingga kodenya terlihat seperti remaja pemberontak, bahkan mencoba properti eksperimental yang dirumorkan seperti `powder-align: zen-balance;` dan `clump-resistance: infinite;`. Hasilnya nihil. Serbuk Kilau Abadi seolah menertawakan usahanya, membentuk pola moiré yang menyakitkan mata atau tiba-tiba mengadopsi `font-weight: bolder;` yang membuat partikelnya terlihat lebih gemuk secara individual.

Bu Retno, di sisi lain, mengambil pendekatan yang berbeda. Percaya bahwa masalahnya bersifat "energetik", dia mewajibkan sesi "Yoga Harmoni Partikel" setiap pagi. Sesi ini melibatkan pose-pose aneh yang meniru struktur molekul talkum (seperti "Pose Silika Terhidrasi") dan nyanyian afirmasi positif pada sampel bedak. Itu tidak berhasil, tentu saja, tapi setidaknya membuat otot punggung beberapa staf terasa lebih baik. Dia juga mulai mengeluarkan memo dengan `font-size` yang semakin besar dan warna-warna neon yang menyilaukan, seolah-olah volume visual bisa menakuti bedak agar patuh.

Frustrasi dan putus asa, Warman melakukan sesuatu yang sangat dilarang oleh Manual Prosedur Operasional Standar pasal 1 ayat 1 tentang Konsultan Eksternal: dia menghubungi pasar gelap informasi teknis. Dia mengirim pesan terenkripsi (menggunakan sandi berbasis posisi spasi dalam puisi lama) ke sebuah alamat anonim yang dikenal hanya sebagai "Debugger".

Pertemuan diatur di lokasi yang paling tidak mencolok namun paling berdebu di kota: ruang server tua di bawah gedung arsip kota, di antara rak-rak *hard drive* yang berdengung dan kabel jaringan yang menyerupai spaghetti logam. "Debugger" ternyata adalah seorang pemuda kurus bernama Joko Purnomo, dengan rambut acak-acakan yang seolah menentang gravitasi dan sepasang *headphone* besar yang selalu menggantung di lehernya, bahkan saat dia berbicara. Matanya bersinar dengan intensitas yang biasanya hanya ditemukan pada orang yang baru saja menemukan solusi untuk *bug* berusia tiga tahun atau berhasil menyelaraskan `<div>` secara vertikal.

"Jadi," kata Joko, setelah Warman menjelaskan situasinya dengan nada putus asa, sambil sesekali menepis debu dari lengan bajunya. "Anda bilang bedaknya... menolak CSS?"

"Tepat," kata Warman. "Dia mengabaikan `!important`, dia menimpa spesifisitas, dia melakukan... hal-hal aneh. Kemarin, bedak di air mancur taman kota mulai menampilkan animasi *loading spinner*."

Joko manggut-manggut, matanya menyipit. "Menarik. Sangat menarik. Tapi Anda salah asumsi, Pak Warman."

"Salah asumsi?"

"Ya. Bedak ini tidak *menolak* CSS. Dia *berbicara* dalam dialek yang berbeda. Mungkin... dialek masa depan." Joko mengetuk-ngetuk dagunya. "Saya curiga ini bukan masalah `style` biasa. Ini masalah... struktur semantik partikel. Pernah periksa `<meta>` tag molekulernya?"

Warman menatapnya kosong. "`<meta>` tag... molekuler?"

"Tentu saja! Setiap partikel halus, Pak Warman, punya metadata tersembunyi. `charset`, `description`, `keywords`... Sama seperti halaman web. Serbuk Kilau Abadi ini... saya bertaruh `<meta name='particle-behavior-protocol' content='CSS-Level-5-Particle-Dynamics'>`-nya aktif. Itu masih eksperimental! Sangat tidak stabil!" Joko tampak bersemangat sekaligus ngeri. "Kita tidak bisa *memperbaiki* CSS-nya dengan aturan lama. Kita harus menemukan *dokumentasi sumber*-nya. Atau setidaknya, spesifikasi asli dari penciptanya."

Warman merasa kepalanya mulai pusing. CSS Level 5? Metadata molekuler? Ini jauh melampaui `border-radius` dan `text-align: center;`. "Penciptanya? Siapa?"

"Menurut rumor di jaringan bawah tanah para penata partikel," bisik Joko, mendekat seolah takut didengar oleh rak server, "namanya Dr. Arifin Sentosa. Seorang ahli kimia partikel yang brilian tapi eksentrik. Dia menghilang setahun yang lalu, tak lama setelah meluncurkan Serbuk Kilau Abadi secara terbatas. Pabriknya ditutup, disegel oleh... yah, katakan saja pihak yang berkepentingan dengan stabilitas partikel."

Sementara itu, ancaman lain muncul. Seorang pria berpakaian serba putih, dengan kacamata hitam meskipun berada di dalam ruangan dan membawa alat aneh berlapis krom yang berdengung pelan, mulai terlihat mondar-mandir di sekitar kantor DPEBH. Dia memperkenalkan dirinya hanya sebagai "Agen dari Inspektorat Jenderal Penampilan Partikel". Dia mengajukan pertanyaan-pertanyaan tajam tentang "deviasi varians partikel", "anomali indeks bias", dan "tingkat kepatuhan terhadap Direktif Estetika 7-Gamma". Warman menghabiskan sebagian besar waktunya mencoba mengalihkan perhatian Agen tersebut dengan laporan palsu tentang kesuksesan program "Bedak Ramah Lingkungan" atau menawarkan teh melati yang sengaja dibuat terlalu pahit.

Tekanan semakin meningkat. Bu Retno hampir mengalami gangguan saraf, terlihat mencoba menerapkan `position: absolute; top: -9999px; left: -9999px;` pada dirinya sendiri. Warman tahu mereka kehabisan waktu. Mereka harus menemukan pabrik Dr. Sentosa.

## Pabrik Kode Sumber dan Puff Perak Penyelamat

Menemukan lokasi pabrik Dr. Arifin Sentosa yang disegel ternyata lebih mudah dari yang diperkirakan, berkat bakat Joko dalam menggali data dari sumber-sumber yang paling tidak jelas (dalam hal ini, metadata tersembunyi dalam iklan online untuk salep anti-jamur yang secara kebetulan diproduksi oleh perusahaan cangkang yang terkait dengan Dr. Sentosa). Pabrik itu terletak di distrik industri tua Kotaraya Purnabakti, sebuah bangunan beton tanpa jendela yang tampak lebih seperti bunker daripada fasilitas produksi.

Memasukinya adalah cerita lain. Sistem keamanannya aneh: pintu terkunci yang hanya bisa dibuka dengan menjawab teka-teki logika berbasis sintaks HTML yang rusak, koridor yang layout-nya berubah secara acak seperti halaman web dengan `position: relative;` yang salah, dan robot pembersih yang berkomunikasi hanya melalui kode status HTTP (`404: Koridor Tidak Ditemukan`, `301: Dipindahkan Secara Permanen ke Ruang Produksi`).

"Ini gila," gumam Warman, saat mereka merunduk menghindari lengan robotik yang mencoba menerapkan `text-decoration: underline;` pada dahinya.

"Ini jenius!" seru Joko, matanya berbinar. "Dia membangun seluruh pabrik ini berdasarkan prinsip web! Lihat! Lantainya menggunakan *grid layout*! Sistem ventilasinya pasti dikontrol oleh *media queries* berdasarkan tingkat kelembaban!"

Setelah melewati serangkaian rintangan yang semakin absurd (termasuk teka-teki yang melibatkan penyusunan ulang tag `<head>` pada cetak biru pabrik dan menenangkan sistem alarm yang berteriak `Uncaught TypeError: Cannot read property 'silence' of undefined`), mereka akhirnya mencapai jantung pabrik: ruang produksi utama.

Ruangan itu luas, steril, dan anehnya sunyi. Di tengah ruangan, sebuah mesin raksasa yang tampak seperti persilangan antara reaktor nuklir mini dan mesin pembuat permen kapas, berdengung pelan. Di sekelilingnya, melayang awan besar Serbuk Kilau Abadi, berkilauan dan berdenyut dengan energi yang gelisah. Tapi kali ini, perilakunya lebih terstruktur, meskipun tetap aneh. Partikel-partikel itu membentuk dan membubarkan diri menjadi visualisasi data 3D yang kompleks, diagram alir algoritma, dan sesekali, pesan kesalahan CSS yang tampak familier namun mengerikan: `Error: Property 'particle-gravity' expects value <stable|chaotic>, found 'existential-dread'.`

Di salah satu dinding, sebuah layar besar menampilkan log aktivitas. Warman dan Joko mendekat. Log itu penuh dengan entri aneh:
`[timestamp] Applying rule: .universe * { smoothness: maximum; friction: none; }`
`[timestamp] Warning: Specificity conflict detected between 'reality.css' and 'user_preference_for_gritty_textures.css'. Defaulting to 'reality.css'.`
`[timestamp] Dr. Sentosa initiated override: @keyframes quantum-foam { 0% { opacity: 1; } 50% { opacity: 0.5; /* Testing Schrödinger's Lint */ } 100% { opacity: 1; } }`
`[timestamp] FATAL ERROR: CSS Level 5 Particle Dynamics engine overloaded. Attempting graceful degradation to Newtonian physics. Failed.`
`[timestamp] System entering uncontrolled aesthetic cascade...`

"Ya Tuhan," bisik Joko. "Dia tidak hanya membuat bedak. Dia mencoba... men-style ulang fisika dasar!"

Tiba-tiba, awan bedak di tengah ruangan mulai bergolak hebat. Bentuk-bentuk CSS yang kacau mulai muncul dengan cepat: `div { display: catastrophe !important; }`, `body { background-color: #FF00FF; /* Magenta Kiamat */ }`, `* { z-index: chaos; transition: reality 0.5s ease-out; }`. Energi di ruangan itu terasa berat, menekan. Lampu mulai berkedip.

"Dia akan lepas kendali!" seru Joko. "Jika awan ini menembus containment field pabrik, dia bisa mulai menerapkan *style* ini ke... yah, semuanya!"

"Bagaimana kita menghentikannya?" tanya Warman panik, mundur selangkah.

"Kita butuh semacam... *reset* universal! Atau cara untuk mengisolasi efeknya!" Joko mulai mengetik panik di terminal terdekat, mencari-cari dokumentasi Dr. Sentosa yang mungkin tertinggal. "Sial! Semuanya terenkripsi dengan algoritma berbasis warna heksadesimal!"

Saat itulah Agen Inspektorat Jenderal Penampilan Partikel menerobos masuk, diikuti oleh Bu Retno yang tampak pucat pasi. "Berhenti! Atas nama Estetika Partikel!" teriak Agen itu, mengarahkan alat pengukur kromnya ke awan bedak yang mengamuk. Alat itu segera mengeluarkan suara sirene melengking dan menampilkan pesan: `ERROR: PARTICLE NONSENSE EXCEEDS MEASURABLE LIMITS`.

Awan bedak itu sekarang berputar semakin cepat, menarik benda-benda kecil ke arahnya. Warman merasakan tarikan pada pakaiannya. Dalam kepanikannya, tangannya tanpa sadar mencengkeram *powder puff* perak antik di sakunya. Saat dia menariknya keluar, sesuatu yang aneh terjadi. Awan bedak yang bergolak itu tampak... ragu-ragu. Pusarannya sedikit melambat di dekat *puff* perak itu.

"Joko!" teriak Warman. "Lihat!"

Joko mendongak dari terminal. "Apa itu? Puff nenekmu?"

"Ya! Tapi lihat! Bedaknya bereaksi!" Warman memberanikan diri maju selangkah, mengarahkan *puff* itu ke arah awan. Benar saja, area awan yang paling dekat dengan *puff* itu tampak menjadi tenang, partikel-partikelnya berhenti berputar liar dan kembali menjadi serbuk putih biasa, meskipun hanya sesaat sebelum kembali terseret ke dalam kekacauan.

"Luar biasa!" seru Joko. "Puff itu! Pasti terbuat dari paduan logam langka yang bisa sementara menetralkan atau menyerap efek CSS Level 5 ini! Semacam... `filter: nullify-absurdity()`! Pak Warman, tahan bedak itu! Beri aku waktu!"

Dengan keberanian yang lahir dari keputusasaan birokrasi, Warman maju, memegang *puff* perak itu seperti perisai melawan badai partikel. Awan bedak menderu dan berputar di sekelilingnya, tapi area kecil di depannya tetap tenang, menciptakan koridor aman sementara. Di belakangnya, Joko mengetik dengan kecepatan gila, wajahnya diterangi oleh cahaya terminal.

"Ketemu!" teriak Joko akhirnya. "Dr. Sentosa meninggalkan catatan tersembunyi di komentar HTML log sistem! Sebuah perintah darurat! `body::before { content: ''; display: block; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(255, 255, 255, 0.99); z-index: 9999999; /* Tirai Putih Penyelamat */ }`! Ini semacam... pembungkus `<iframe>` konseptual untuk menahan efeknya!"

Joko menekan Enter. Mesin-mesin di pabrik berdengung keras. Proyektor tersembunyi di langit-langit menyala, menembakkan pola cahaya kompleks ke awan bedak. Perlahan, tapi pasti, awan yang bergolak itu mulai stabil. Putarannya melambat, warna-warna gilanya memudar, dan pesan-pesan CSS kacaunya larut menjadi serbuk putih biasa yang terkandung dalam semacam medan gaya tak terlihat yang berkilauan samar.

Keheningan turun di ruang produksi, hanya menyisakan dengungan mesin yang tenang dan napas terengah-engah Warman, Joko, Bu Retno, dan Agen Inspektorat.

Agen itu menurunkan alat pengukurnya yang sekarang hanya menampilkan `STATUS: BORINGLY STABLE`. Dia menatap medan gaya yang menahan bedak itu, lalu ke Warman, lalu ke *puff* perak di tangan Warman. "Secara teknis," katanya perlahan, "tingkat kepatuhan partikel sekarang berada dalam batas yang dapat diterima. Meskipun... metode penahanannya agak... tidak ortodoks." Dia tampak bingung, seolah manualnya tidak memiliki pasal untuk "intervensi bedak menggunakan aksesori nenek."

Bu Retno, merasakan kesempatan, segera maju. "Tentu saja tidak ortodoks, Agen! Ini adalah implementasi brilian dari Protokol Penahanan Darurat Omega-12 DPEBH! Hasil kerja keras tim kami!" Dia menepuk punggung Warman dengan keras, hampir membuatnya menjatuhkan *puff* berharganya.

Warman hanya bisa menatap kosong ke awan bedak yang sekarang jinak di dalam kurungan cahayanya. Dia merasa lelah sampai ke tulang partikelnya. Dia tidak ingin lagi memikirkan `z-index` atau `particle-alignment`. Dia hanya ingin pulang, menyeduh teh melati, dan mungkin membaca edisi terbaru "Filateli Forensik", berharap tidak ada perangko yang tiba-tiba mulai menerapkan `border-style: dotted;` pada amplopnya.

## Normalitas yang Baru Diformat

Kehidupan di Kotaraya Purnabakti kembali ke keadaan yang bisa dibilang normal, meskipun normalitas itu sekarang memiliki catatan kaki dan beberapa properti CSS *inline*. Serbuk Kilau Abadi, yang sekarang secara resmi dinamai "Partikel Berperilaku Dinamis Terkendali Tipe Alfa", tetap terkurung di pabrik Dr. Sentosa, yang kini dijaga oleh unit khusus Inspektorat Jenderal yang dilatih dalam debugging visual tingkat lanjut.

Warman Wiguno kembali ke kubikel kremnya di DPEBH. Pekerjaannya sekarang sedikit berbeda. Selain memastikan kepatuhan bedak bayi terhadap gradien kehalusan, dia juga bertanggung jawab menulis dan memperbarui aturan CSS untuk "Tirai Putih Penyelamat" yang menahan anomali partikel di pabrik. Itu melibatkan banyak properti `position: fixed` dan `z-index` yang sangat tinggi.

Bu Retno, tentu saja, menerima penghargaan "Inovasi Birokrasi Partikel" dari Walikota. Dia sekarang sering berbicara tentang "sinergi lintas-dimensi dalam penataan estetika bubuk halus" dalam rapat-rapat. Joko "Debug" Purnomo menghilang kembali ke kedalaman jaringan bawah tanah teknologi, meskipun sesekali dia mengirimi Warman email terenkripsi berisi tautan ke spesifikasi CSS Level 6 yang bocor (yang tampaknya melibatkan properti seperti `emotional-resonance` dan `narrative-importance`).

Warman menyimpan *powder puff* perak antik neneknya di laci meja yang terkunci. Kadang-kadang, saat tidak ada yang melihat, dia mengeluarkannya, merasakan kesejukan logamnya, dan bertanya-tanya apakah neneknya dulu adalah seorang *CSS Whisperer* yang menyamar.

Sore itu, saat berjalan pulang, Warman menatap awan sore yang mengapung malas di langit Kotaraya Purnabakti. Awan putih lembut, biasa saja. Tapi sebuah pikiran mengganggu muncul di benaknya. Apakah awan itu benar-benar hanya kumpulan uap air? Atau apakah itu juga... merender? Mengikuti aturan `cloud.css` yang ditulis oleh entitas kosmik yang lelah? Apakah `opacity`-nya diatur? Apakah ada `border-radius` halus di tepinya?

Warman menggelengkan kepalanya, mencoba mengabaikan pikiran itu. Dia mempercepat langkahnya. Sudah waktunya minum teh. Dan dia sangat berharap tehnya tidak memutuskan untuk menerapkan `font-style: italic;` pada rasanya. Itu akan sangat mengganggu.

---
**Illustration:** "Absurdist scene: A panicked middle-aged Indonesian man in a slightly dusty office shirt (Warman) and an eccentric young man with wild hair wearing headphones around his neck (Joko) stand inside a bizarre, overly sterile factory. They are confronted by a large, chaotic cloud of glowing white talcum powder that is actively forming glitchy, pixelated shapes resembling CSS code snippets and error messages like '!important' and 'z-index: chaos;'. Warman nervously holds up a small, ornate, antique silver powder puff as if to ward off the cloud. Wires and strange pipes line the factory walls, some displaying glowing HTML error codes. Style: Humorous, slightly surreal, detailed."