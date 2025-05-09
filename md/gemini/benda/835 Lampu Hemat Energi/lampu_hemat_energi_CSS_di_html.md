# Luminositas Gaya Lembar Kaskade

Wawan Waskito menatap langit-langit kantor dengan intensitas yang biasanya ia curahkan untuk menemukan titik koma yang hilang dalam ribuan baris kode JavaScript. Masalahnya, kali ini, bukan kode yang berperilaku aneh, melainkan sumber cahaya neon panjang dan kurus tepat di atas kubikelnya. Lampu itu, yang secara resmi terdaftar dalam inventaris aset Departemen Penataan Ulang Hal-Hal yang Sebenarnya Sudah Tertata sebagai "Unit Penerangan Hemat Energi, Model TL-HE-CSS-80W, Varian Biru Pucat Keabu-abuan", seharusnya hanya melakukan dua hal: menyala atau mati. Namun, beberapa hari terakhir, ia mulai menunjukkan repertoar yang lebih luas dan, terus terang, mengganggu.

Pagi ini, misalnya, lampu itu memutuskan untuk menerapkan efek `transition: color 0.5s ease-in-out;`. Warnanya bergeser perlahan dari biru pucat standar ke semburat ungu lavender yang tidak menyenangkan, kemudian kembali lagi, seolah-olah sedang ragu memilih tema warna untuk blog pribadinya. Kemarin, ia bereksperimen dengan `opacity: 0.7;` selama rapat penting tentang optimalisasi penggunaan klip kertas, membuat bayangan aneh menari-nari di atas Formulir Persetujuan Pengadaan Klip Kertas Ukuran Jumbo (FPPPKPUJ/Rev.4).

Wawan, seorang pria yang dunianya terbagi rapi menjadi *selector*, *properti*, dan *value*, merasa ada yang sangat tidak beres. Ini bukan sekadar lampu rusak. Ini... ini terasa seperti *bug rendering*.

"Mungkin ada masalah *specificity*?" gumamnya pada diri sendiri, sambil mengetuk-ngetuk dagu. "Atau mungkin ada *stylesheet* lain yang meng-override *default*-nya? Tapi di mana? Di *firmware* lampunya?"

Pikirannya melayang pada kemungkinan adanya `@media query` yang terpicu oleh tingkat kebosanan di ruangan, atau mungkin properti `z-index` yang membuat lampu itu merasa lebih unggul dari lampu-lampu lain di sekitarnya. Dia bahkan sempat curiga ada *inline style* yang diterapkan secara diam-diam oleh petugas kebersihan malam.

Ketukan di dinding kubikelnya menyentakkannya dari lamunan CSS-nya. Bapak Pranoto, Kepala Departemen yang terhormat, berdiri di sana, memegang map berwarna kuning stabilo yang menyilaukan. Bapak Pranoto adalah tipe orang yang percaya bahwa masalah serumit apa pun dapat diselesaikan dengan formulir yang tepat, diisi rangkap tiga, dan diberi cap stempel dengan tingkat tekanan yang pas.

"Ah, Waskito," sapanya dengan nada yang menyiratkan bahwa nama Wawan adalah semacam kode rahasia untuk efisiensi birokrasi. "Saya perhatikan Anda tampak... terdistraksi oleh luminaria di atas sana." Ia menunjuk lampu neon dengan ujung pena bolpoinnya, seolah menunjuk tersangka dalam barisan identifikasi.

"Benar, Pak," jawab Wawan. "Lampu ini... aneh. Warnanya berubah-ubah, kecerahannya tidak stabil. Rasanya seperti ada yang salah dengan... *styling*-nya."

Bapak Pranoto mengerutkan kening, kerutan yang tampak telah dilatih bertahun-tahun untuk menunjukkan kebingungan administratif yang mendalam. "*Styling*? Maksud Anda desainnya? Saya jamin, Waskito, lampu model TL-HE-CSS-80W ini telah melalui proses tender yang sesuai dengan Peraturan Pengadaan Barang dan Jasa Nomor 17/DPUHTSSST/2019. Estetikanya mungkin minimalis, tapi fungsionalitasnya..." Ia terdiam sejenak saat lampu di atas Wawan berkedip cepat tiga kali, seperti mengirimkan sinyal SOS dalam kode Morse digital. "...yah, biasanya fungsional."

"Bukan desain fisiknya, Pak," Wawan mencoba menjelaskan, merasa seperti sedang menerjemahkan CSS ke bahasa birokrasi kuno. "Maksud saya... perilakunya. Seolah-olah ada aturan gaya visual yang diterapkan padanya. Seperti CSS di halaman web. Mungkin properti `animation: blink 1s infinite;` atau semacamnya?"

Bapak Pranoto tampak semakin bingung. "CSS? Apakah itu semacam standar ISO baru untuk pencahayaan? Saya tidak ingat menerima memo tentang itu. Coba Anda isi Formulir Keluhan Aset Kantor Tidak Berfungsi Optimal (FKA-KTBO/BiruMuda/LampiranC), ya? Jelaskan masalahnya di bagian 'Deskripsi Kerusakan'. Gunakan huruf kapital semua, jangan lupa." Ia menyodorkan map biru muda lainnya dari balik map kuning stabilo yang dipegangnya. Warna map, Wawan pernah diberitahu dengan sangat serius oleh Bapak Pranoto, memiliki signifikansinya sendiri dalam ekosistem formulir departemen. Kuning stabilo untuk persetujuan mendesak, biru muda untuk keluhan standar, hijau daun untuk laporan rutin, dan merah padam untuk... yah, Wawan tidak yakin ingin tahu untuk apa warna merah padam itu.

Wawan menerima formulir itu dengan lesu. Menjelaskan `!important` pada properti `flicker-rate` kepada seseorang yang menganggap *dropdown menu* sebagai inovasi teknologi puncak adalah tugas yang sia-sia.

## Investigasi Fluoresen

Sementara Wawan merenungkan cara terbaik untuk mendeskripsikan `box-shadow: 0 0 10px rgba(255, 0, 255, 0.8);` dalam kolom formulir yang sempit, Mbak Retno, rekan kerjanya dari kubikel sebelah, melongokkan kepala. Mbak Retno adalah perpaduan unik antara analis data dan dukun digital. Ia percaya pada kekuatan *cache* yang bersih, *cookie* yang selaras, dan tata letak meja yang sesuai dengan prinsip *feng shui* untuk kelancaran aliran data.

"Mas Wawan, lampunya lagi?" tanyanya, matanya menyipit ke arah sumber cahaya yang kini memancarkan cahaya oranye lembut, mirip lampu pijar jadul yang sedang bernostalgia. "Sudah coba di-*restart* komputernya?"

"Ini lampu, Mbak Retno, bukan komputer," Wawan menghela napas. "Dan masalahnya bukan sekadar hidup atau mati."

"Hmm," gumam Mbak Retno, mengetuk-ngetuk pelipisnya. "Mungkin ada ketidakseimbangan energi digital di area ini. Coba geser sedikit posisi monitor Mas Wawan ke kiri. Menurut bagan *Ba Gua* digital yang saya unduh kemarin, posisi *default*-nya mungkin menghalangi aliran *chi* positif ke *grid* pencahayaan."

Wawan memutuskan untuk mengabaikan saran itu. Ia lebih percaya pada kemungkinan adanya *selector* CSS yang salah target daripada energi *chi* yang terhambat. Ia membuka laptopnya, bukan untuk mengisi formulir, tetapi untuk melakukan sesuatu yang lebih produktif: mencoba "menginspeksi elemen" lampu neon tersebut. Tentu saja, tidak ada *browser developer tools* untuk lampu kantor, tapi Wawan adalah seorang improvisator ulung.

Ia membuka *text editor* kosong dan mulai mengetikkan kode CSS hipotetis, sambil matanya terus mengawasi lampu di atas.

```css
/* Coba reset gaya lampu Wawan */
#lampu-neon-di-atas-meja-wawan {
  color: #F0F0F0; /* Warna standar biru pucat keabu-abuan */
  opacity: 1;
  animation: none;
  transition: none;
  box-shadow: none;
  filter: brightness(1);
  text-decoration: none; /* Mungkin saja dia mencoba menggarisbawahi sesuatu? */
  margin: 0; /* Pastikan tidak ada margin aneh */
  padding: 0; /* Dan padding yang tidak perlu */
  float: none; /* Jangan mengambang ke mana-mana! */
  position: static !important; /* TETAP DI TEMPATMU! */
}
```

Saat Wawan mengetikkan baris `position: static !important;` dan menekan tombol titik koma (';') – tombol yang kebetulan agak longgar di *keyboard* eksternalnya yang murah dan sering harus ditekan dua kali – lampu di atasnya berkedip keras sekali, lalu kembali ke warna biru pucat standar. Selama beberapa detik, lampu itu tampak normal. Stabil. Membosankan. Persis seperti seharusnya.

"Berhasil!" seru Wawan pelan, hampir tidak percaya.

Mbak Retno mendongak. "Apanya yang berhasil, Mas?"

"Saya... saya pikir saya berhasil men-debug lampunya," kata Wawan, masih menatap lampu dengan waspada.

Namun, kelegaan itu hanya berlangsung singkat. Beberapa menit kemudian, lampu di atas meja Mbak Retno mulai berkedip dengan pola irama lagu dangdut populer. Lampu di sudut ruangan, dekat mesin fotokopi, mulai memancarkan cahaya hijau terang dengan efek `border-radius: 50%;` yang membuatnya tampak seperti bola disko murahan. Lampu di lorong luar bahkan mulai menerapkan `transform: rotate(5deg);`, sedikit miring seolah sedang mencoba meregangkan otot neonnya.

"Oh tidak," desah Wawan. "Ini... ini *cascade*!"

Sepertinya, "perbaikan" yang ia lakukan pada lampunya sendiri telah memicu efek berantai pada *stylesheet* global sistem pencahayaan kantor. Atau lebih buruk lagi, mungkin ada semacam *inheritance* gaya yang tidak terdokumentasi.

Bapak Pranoto kembali muncul, kali ini wajahnya menunjukkan tingkat kekhawatiran birokratis level oranye. "Waskito! Apa yang terjadi dengan sistem penerangan kita? Lampu di ruangan saya baru saja menampilkan teks berjalan 'ISI FORMULIR SEKARANG' dengan efek *marquee*! Ini sangat tidak profesional!"

"Saya rasa saya tahu penyebabnya, Pak," kata Wawan, menunjuk laptopnya. "Ini ada hubungannya dengan CSS."

"Lagi-lagi CSS ini!" geram Bapak Pranoto. "Apakah ini semacam virus komputer baru? Haruskah kita menghubungi Tim Tanggap Insiden Siber Departemen Keuangan? Mereka punya antivirus bagus, katanya."

"Bukan virus, Pak. Ini... ini bahasa pemrograman untuk gaya visual," Wawan mencoba menjelaskan lagi, merasa semakin putus asa. "Entah bagaimana, lampu-lampu ini... menginterpretasikannya."

## Menelusuri Kode Sumber Luminaria

Situasi di Departemen Penataan Ulang Hal-Hal yang Sebenarnya Sudah Tertata dengan cepat berubah dari sekadar aneh menjadi kekacauan pencahayaan total. Lampu-lampu berperilaku semakin liar. Satu kelompok lampu di bagian akuntansi mulai menerapkan `display: flex; justify-content: space-between;`, membuat pola cahaya yang tampak seperti grafik batang yang terus berubah. Lampu di pantry menolak menyala kecuali seseorang mendekat sambil membawa biskuit kelapa (memicu semacam `:hover` dengan kondisi `data-biscuit="coconut"`?).

Bapak Pranoto, setelah gagal menemukan formulir yang sesuai untuk "Pemberontakan Luminaria Akibat Bahasa Pemrograman Visual", memutuskan untuk membentuk Satuan Tugas Khusus Penanganan Krisis Pencahayaan (STSKPK), yang terdiri dari dirinya sendiri, Wawan, dan Mbak Retno. Pertemuan pertama STSKPK diadakan di bawah cahaya lampu ruang rapat yang terus menerus mengubah `font-family` cahayanya (secara metaforis, tentu saja) dari 'Arial Neon' menjadi 'Comic Sans Fluorescent'.

"Baiklah, tim," kata Bapak Pranoto, mencoba terdengar berwibawa di tengah kerlipan cahaya ungu. "Langkah pertama: identifikasi akar masalah. Waskito, Anda menyebut CSS ini. Jelaskan lagi, pelan-pelan, seolah saya ini... yah, seolah saya ini atasan Anda yang tidak mengerti teknologi."

Wawan menarik napas panjang. "Begini, Pak. Di dunia web, CSS digunakan untuk mengatur tampilan halaman. Warna, ukuran huruf, tata letak, animasi. Nah, entah bagaimana, *firmware* atau sistem kontrol lampu-lampu hemat energi model TL-HE-CSS-80W ini tampaknya memiliki... *parser* CSS yang sangat literal dan mungkin sedikit terlalu sensitif."

"Parser?" ulang Mbak Retno. "Apakah itu ada hubungannya dengan *chakra* digital?"

"Bukan, Mbak," Wawan menghela napas lagi. "Parser itu program yang membaca kode dan memahaminya. Dalam kasus ini, sepertinya lampu ini 'membaca' sesuatu sebagai instruksi CSS dan menjalankannya."

"Tapi membaca dari mana?" tanya Bapak Pranoto. "Apakah ada yang meretas sistem kita?"

"Saya tidak yakin," jawab Wawan. "Bisa jadi ada gangguan sinyal, atau *bug* di *firmware* bawaan lampunya. Atau..." Ia berhenti sejenak, teringat sesuatu. "Atau mungkin input yang tidak disengaja." Matanya tertuju pada *keyboard* eksternalnya yang tergeletak di meja. Tombol titik koma (';') itu...

"Input seperti apa?" desak Bapak Pranoto.

"Saya belum yakin, Pak. Tapi saya curiga, setiap kali saya mencoba 'memperbaiki' lampu saya tadi, saya mungkin secara tidak sengaja mengirimkan perintah ke lampu lain juga. Seperti... efek *global scope*."

Mbak Retno manggut-manggut. "Ah, seperti hukum karma digital. Satu aksi mempengaruhi seluruh jaringan kosmik kantor."

Wawan memutuskan untuk fokus pada hipotesis yang lebih teknis. "Saya perlu melihat dokumentasi asli lampu ini, Pak. Spesifikasi teknisnya, manualnya, apa saja."

Bapak Pranoto mengangguk setuju. "Tentu saja! Saya akan minta Bagian Arsip mencari Dokumen Pengadaan Tender Lampu Hemat Energi Nomor DPT-LHE/17B/SubBagArsip/2019. Mungkin ada di gudang bawah, di sebelah tumpukan formulir cuti tahunan yang belum diproses sejak 2015."

Pencarian dokumen memakan waktu hampir sepanjang sore. Gudang bawah Departemen adalah labirin rak besi berdebu yang menyimpan sejarah birokrasi dalam bentuk kertas menguning. Akhirnya, sebuah map tebal berwarna krem kusam ditemukan, berisi ratusan halaman spesifikasi teknis, diagram sirkuit yang membingungkan, dan manual pengguna yang tampaknya diterjemahkan dari bahasa Mandarin ke Swahili, lalu ke Bahasa Indonesia menggunakan layanan terjemahan daring versi beta.

Wawan membolak-balik halaman-halaman itu dengan putus asa. Sebagian besar berisi jargon teknik elektro yang tidak ia pahami dan peringatan keselamatan yang ditulis dengan huruf sangat kecil. Namun, di salah satu lampiran paling belakang, di bawah sub-bagian berjudul "Fitur Kustomisasi Tingkat Lanjut (Untuk Pengguna Berpengalaman Saja)", ia menemukan sesuatu yang membuatnya terbelalak.

Sebuah paragraf singkat, terjepit di antara diagram kapasitor dan daftar kode error, menjelaskan bahwa Model TL-HE-CSS-80W dilengkapi dengan "Antarmuka Interpretasi Gaya Visual Berbasis Teks (AIGVBT)" eksperimental. Fitur ini, menurut teks tersebut, dirancang untuk memungkinkan "penyesuaian atmosfer pencahayaan dinamis melalui input sekuensial sederhana yang menyerupai sintaks *Cascading Style Sheets*." Rupanya, para insinyur yang merancangnya adalah penggemar berat pengembangan web yang mungkin sedikit terlalu antusias.

"Ini dia!" seru Wawan. "Lampunya memang punya parser CSS!"

"Jadi, bagaimana cara kerjanya?" tanya Mbak Retno, matanya berbinar. "Bisakah kita membuat lampu ini menampilkan aura keberuntungan?"

"Belum sampai sana, Mbak," kata Wawan, membaca lebih lanjut. "Manual ini tidak menjelaskan bagaimana cara *mengirim* perintah CSS itu. Hanya disebutkan 'input sekuensial sederhana'. Bisa apa saja. Sinyal radio? Pola kedipan saklar? Atau..." Lagi-lagi ia melirik *keyboard*-nya. Tombol titik koma yang longgar. Titik koma adalah penutup deklarasi properti dalam CSS. Mungkinkah setiap kali ia menekannya, terutama jika harus menekannya dua kali karena longgar, itu mengirimkan semacam sinyal "akhir perintah" ke lampu terdekat, yang kemudian, karena *bug* atau desain yang buruk, menyebarkannya ke seluruh jaringan?

"Pak Pranoto," kata Wawan tiba-tiba. "Boleh saya pinjam map kuning stabilo dan biru muda Bapak sebentar?"

Bapak Pranoto tampak terkejut. "Map saya? Untuk apa, Waskito? Ini properti departemen!"

"Hanya untuk percobaan, Pak," kata Wawan. "Saya punya teori."

## Resolusi RGB dan Birokrasi

Wawan meletakkan map biru muda (kode formulir: FKA-KTBO/BiruMuda/LampiranC) di atas mejanya, tepat di bawah lampu neonnya yang sekarang memancarkan cahaya merah muda lembut dengan efek `text-shadow` halus (entah bagaimana). Kemudian, ia mengambil map kuning stabilo (kode formulir: tidak relevan, ini map persetujuan mendesak).

"Oke, lampu," gumam Wawan. "Mari kita lihat seberapa literal parser CSS-mu."

Ia membuka *text editor* lagi. Kali ini, ia tidak mengetik kode CSS sungguhan. Ia mengetik sesuatu yang lain.

```
/* Target lampu di atas meja Wawan, */
/* tapi hanya jika ada objek berwarna #ADD8E6 (biru muda) di dekatnya */
/* DAN objek berwarna #FFFFE0 (kuning muda/stabilo) TIDAK ADA */
#lampu-neon-di-atas-meja-wawan[data-nearby-color="#ADD8E6"]:not([data-nearby-color="#FFFFE0"]) {
  /* Kembalikan ke pengaturan pabrik! */
  all: initial !important;
  /* Mungkin perlu sedikit paksaan */
  color: rgb(240, 240, 240) !important;
  opacity: 1 !important;
  animation: none !important;
  filter: none !important;
}
```

Ia sengaja mengetik dengan hati-hati, memastikan tidak perlu menekan tombol titik koma (';') dua kali. Kemudian, ia mengangkat map kuning stabilo tinggi-tinggi di bawah lampu. Tidak terjadi apa-apa. Lampu tetap berwarna merah muda. Lalu, ia menurunkan map kuning stabilo dan membiarkan hanya map biru muda yang terlihat oleh sensor (hipotetis) lampu.

Seketika, lampu neon di atas Wawan berkedip sekali, lalu kembali ke warna biru pucat keabu-abuan standar. Stabil. Normal.

"Berhasil!" pekik Mbak Retno. "Energi warna mapnya menyeimbangkan *grid*!"

"Bukan energi warna, Mbak Retno," kata Wawan, tersenyum tipis. "Tapi... ya, warnanya memang penting. Sepertinya lampu ini punya sensor warna sederhana sebagai bagian dari 'Antarmuka Interpretasi Gaya Visual Berbasis Teks'-nya. Dan entah bagaimana, kombinasi warna map Bapak Pranoto, ditambah ketukan tombol titik koma saya yang tidak disengaja, bertindak sebagai *trigger* dan *selector* untuk menerapkan gaya aneh itu."

Bapak Pranoto menatap kedua map di tangannya seolah baru pertama kali melihatnya. "Jadi... map ini... adalah kunci dari kekacauan ini?"

"Secara tidak langsung, Pak. Dan tombol titik koma saya," Wawan menunjuk *keyboard*-nya. Tombol ';' itu tampak begitu polos sekarang.

"Luar biasa!" seru Bapak Pranoto, matanya berbinar dengan pemahaman birokratis yang baru. "Jadi, kita bisa mengontrol semua lampu ini... dengan kombinasi formulir dan pengetikan yang tepat?"

"Secara teori, Pak," kata Wawan. "Kita perlu membuat semacam *master stylesheet* untuk seluruh kantor, yang meng-override semua gaya aneh ini dan mungkin menonaktifkan fitur AIGVBT itu jika memungkinkan. Mungkin dengan perintah seperti `#seluruh-kantor * { pointer-events: none; /* Mencegah input aneh */ }` atau semacamnya."

"Menarik!" kata Bapak Pranoto. "Saya akan segera membentuk Komite Perumusan Gaya Pencahayaan Kantor (KPGPK)! Kita perlu menetapkan standar warna map baru untuk berbagai *state* lampu! Kuning stabilo untuk `hover`, biru muda untuk `active`, hijau daun untuk `focus`! Waskito, Anda akan jadi ketua komite! Retno, Anda bagian analisis dampak *chi* digital!"

Wawan hanya bisa menghela napas. Masalah teknisnya mungkin terpecahkan, tetapi ia baru saja tanpa sengaja menciptakan lapisan birokrasi baru yang absurd. Setidaknya, lampu di atas kepalanya kini kembali normal. Untuk saat ini. Ia hanya berharap tidak ada yang tidak sengaja mengetik `body { background-color: black; color: lime; font-family: 'Courier New', monospace; }` di dekat sensor lampu ruang rapat. Itu akan jadi presentasi PowerPoint yang sangat berbeda.

Dan tombol titik koma itu? Wawan memutuskan untuk mencabutnya saja. Lebih aman begitu.

---
**Illustration:** "An absurdly bureaucratic office setting. Fluorescent lights are behaving erratically: one is blinking like a disco ball, another is slightly tilted, one is projecting the words 'FILL THE FORM NOW' in a marquee effect onto the wall. In the center, a flustered office worker (Wawan) is holding up two brightly colored folders (one light blue, one highlighter yellow) towards his own normally functioning fluorescent light above his cubicle, as if trying to appease it. His department head (Pranoto), wearing a ridiculously formal suit, looks on with newfound bureaucratic enlightenment. Another colleague (Retno) is meditating nearby, trying to digitally balance the 'chi' of the lighting grid. The keyboard on Wawan's desk is visibly missing the semicolon key. Style: Humorous, slightly surreal, reminiscent of bureaucratic satire."