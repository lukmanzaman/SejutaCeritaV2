# Elegi Buah Berkode Warna Heksadesimal

Di alam semesta yang waras, semangka hanyalah semangka. Bulat atau lonjong, hijau bergaris, merah berair manis di dalamnya, dengan biji-biji kecil menyebalkan yang berfungsi sebagai latihan kesabaran atau proyektil darurat saat piknik keluarga berubah menjadi perang saudara skala kecil. Namun, di sudut realitas yang agak bengkok tempat Koko Pangaribuan mendapati dirinya terjebak, semangka adalah kanvas digital, medan pertempuran CSS, dan sumber sakit kepala yang nyaris permanen.

Koko bukanlah seorang petani, programmer, atau bahkan penggemar buah yang fanatik. Dia hanyalah seorang pegawai rendahan di Departemen Akuisisi Kegembiraan Sporadis, sebuah divisi birokrasi yang keberadaannya sama membingungkannya dengan namanya. Tugas terbarunya: mendapatkan "Semangka Spesimen Omega-7" untuk Pameran Tahunan Antar-Departemen Hal-Hal Yang Mungkin Atau Mungkin Tidak Penting. Spesifikasi semangka ini, yang tertuang dalam memo setebal bantal sofa dan ditulis dalam jargon birokrasi yang begitu padat hingga nyaris runtuh di bawah bebannya sendiri, sangatlah presisi. Bukan sekadar ukuran atau tingkat kemanisan, tapi *pola garis*, *distribusi biji*, bahkan *gradasi warna daging buah* harus sesuai dengan palet warna perusahaan yang disetujui (#FF4500 untuk area paling manis, memudar secara linear ke #FFA07A di dekat kulit, dengan biji hitam pekat #000000 yang diatur dalam pola `grid` dengan `gap: 1.5cm`).

Satu-satunya entitas di planet (atau setidaknya di kota metropolitan yang terlalu banyak kafe kucingnya) yang mengklaim bisa memenuhi permintaan absurd ini adalah "CSSemangka Inc.", sebuah startup teknologi pangan yang mengawinkan hortikultura dengan Cascading Style Sheets. Situs web mereka tampak seperti mimpi buruk seorang desainer web tahun 1998 yang diberi akses tak terbatas ke tag `<blink>` dan GIF animasi, tetapi di halaman "Pesan Kustom", terhampar antarmuka yang membuat Koko ingin menangis: sebuah representasi HTML dari irisan semangka, lengkap dengan panel CSS di sampingnya.

## Pertemuan Pertama dengan Penata Gaya Pulp

"Selamat datang di CSSemangka, di mana kami menata masa depan buah Anda, satu properti dalam satu waktu!" Suara di ujung telepon terdengar ceria secara artifisial, seperti suara mesin penjual otomatis yang mencoba menjual asuransi jiwa. "Nama saya Retno Wulandari, *Lead Pulp Stylist* Anda hari ini. Ada yang bisa saya bantu... render?"

Koko menghela napas panjang, menatap layar komputernya yang menampilkan kode `div.semangka-slice { background: linear-gradient(to right, #FF4500, #FFA07A); }` yang baru saja ia coba ketikkan. Di representasi HTML, irisan semangka digitalnya malah berubah menjadi warna ungu berbintik-bintik oranye neon.

"Ya, Bu Retno," Koko memulai, berusaha menjaga nada suaranya tetap datar. "Saya mencoba memesan Semangka Spesimen Omega-7 sesuai memo nomor 47-B/AKSP/III/2024..."

"Ah, Omega-7!" seru Bu Retno. "Pilihan populer untuk acara korporat yang ingin menonjolkan *brand synergy* melalui kesegaran buah! Apakah Anda sudah mencoba menentukan `seed-distribution: flex; justify-content: space-evenly;`?"

"Saya... saya mencoba `grid`, seperti di memo," jawab Koko, merasa seperti sedang berdebat tentang tata letak halaman web, bukan biji dalam buah. "Tapi hasilnya... bijinya menumpuk semua di satu sudut, seperti sedang rapat darurat."

"Oh, tentu saja! Itu karena Anda mungkin lupa mendeklarasikan `display: grid;` pada *parent container* pulp-nya," jelas Bu Retno dengan nada sabar yang dibuat-buat. "Dan pastikan `z-index` kulit lebih rendah dari daging buah, kecuali Anda ingin efek 'kulit menembus daging' yang artistik, tapi biasanya itu untuk pesanan bertema surealis."

Koko memijat pelipisnya. "Saya hanya ingin semangka biasa yang kebetulan harus terlihat persis seperti yang diminta bos saya yang eksentrik."

"Tentu, tentu," Bu Retno tertawa kecil, suara gesekan kertas terdengar di latar belakang. "Memo 47-B, ya? Ah, ini dia. Spesifikasi warna hex yang sangat spesifik. Apakah Anda sudah mengkalibrasi monitor Anda? Varians dalam rendering warna antar perangkat bisa menyebabkan `delta-E` yang signifikan pada persepsi kemanisan visual."

"Monitor saya... saya rasa baik-baik saja?" Koko ragu. "Apakah semangka ini benar-benar... ditanam pakai kode?"

"Secara teknis, kami menggunakan *bio-compiler* canggih yang menerjemahkan properti CSS menjadi instruksi genetik *real-time* selama fase pematangan buah," terang Bu Retno dengan bangga. "Ini memungkinkan kustomisasi tingkat tinggi. Bayangkan, semangka dengan pola garis *dotted*, *dashed*, atau bahkan *double*! Atau daging buah dengan `box-shadow` halus untuk efek tiga dimensi!"

Koko membayangkan semangka dengan bayangan internal dan merasa sedikit mual. "Bagaimana dengan properti `border-radius` untuk kulitnya? Bos saya sangat anti sudut tumpul."

"Tentu bisa! Anda bisa set `border-radius: 0 !important;` pada elemen kulit terluar. Tapi hati-hati, penggunaan `!important` berlebihan bisa menyebabkan konflik spesifisitas dengan modul kemanisan inti. Kami pernah punya kasus semangka yang menolak matang karena properti `sweetness-level` ter-override oleh `border-style: rigid;`."

Di tengah percakapan absurd ini, Koko melihat sebuah notifikasi kecil berkedip di sudut antarmuka web CSSemangka. Sebuah ikon teko teh kecil dengan pesan: `Error 418: Aku Teko.` Koko mengabaikannya, menganggapnya sebagai lelucon programmer yang aneh atau bug visual lainnya. Itu adalah kesalahan yang nantinya akan ia sesali, meskipun ia belum mengetahuinya saat itu.

## Perang Dingin Gaya dan Petani Tradisional

Hari-hari berikutnya menjadi kabur dalam pusaran properti CSS, nilai heksadesimal, dan panggilan telepon frustrasi dengan Bu Retno. Setiap upaya Koko untuk menata semangkanya berakhir dengan hasil yang semakin aneh. Suatu kali, ia tak sengaja mengetik `font-family: "Wingdings";` pada selector biji, menghasilkan semangka yang bijinya berbentuk simbol-simbol aneh yang tampak seperti hieroglif alien. Di lain waktu, kesalahan `padding` membuat daging buah menyusut menjadi titik kecil di tengah lautan kulit hijau yang luas.

"Selector Anda kurang spesifik, Pak Koko!" tegur Bu Retno dalam salah satu sesi debugging mereka. "Anda menargetkan `div.pulp > span.seed`, tapi Anda lupa memperhitungkan *pseudo-element* `::before` yang kami gunakan untuk mengatur aura kemanisan virtual di sekitar setiap biji!"

Koko merasa otaknya mulai meleleh dan merembes keluar telinganya. Dalam keputusasaan, ia mencari alternatif. Pencarian online membawanya ke sebuah forum petani lokal yang dipenuhi keluhan tentang "semangka plastik ber-WiFi" dari CSSemangka Inc. Salah satu poster paling vokal adalah seorang pria bernama Guntur Halimun.

Pak Guntur adalah antitesis Bu Retno. Berbicara dengan logat daerah yang kental dan diiringi suara ayam berkokok, ia mencerca teknologi CSSemangka sebagai "penghinaan terhadap tanah dan leluhur".

"Semangka itu dirasakan pakai lidah, bukan pakai *inspector tool* peramban, Nak!" geram Pak Guntur melalui telepon yang koneksinya putus-nyambung. "Mereka pikir bisa ngatur kapan biji tumbuh dengan ngetik `margin-left: auto;`? Itu kerjaan Gusti Allah, bukan kerjaan bocah kemarin sore yang kebanyakan minum kopi mahal!"

Koko mencoba menjelaskan situasinya, tentang memo dan Pameran Tahunan.

"Ah, pameran lagi," desah Pak Guntur. "Tahun lalu ada yang pesan semangka dengan logo perusahaan pakai biji. Hasilnya? Bijinya nolak nurut, malah bikin gambar bebek marah. Katanya ada konflik *selector specificity* dengan gen pembawa sifat keras kepala."

Meskipun skeptis, Koko bertanya apakah Pak Guntur bisa menyediakan semangka yang mendekati spesifikasi Omega-7.

"Saya punya semangka 'Warisan Lembah'," kata Pak Guntur bangga. "Warnanya merah alami, bukan `#FF4500` sialan itu. Bijinya ya tumbuhnya di mana dia mau tumbuh, namanya juga makhluk hidup. Manisnya pas, nggak perlu `linear-gradient`. Mau?"

Tawaran itu menggiurkan. Semangka normal yang bisa dimakan. Tapi memo itu... spesifikasinya... Koko terjebak antara kewarasan dan kewajiban birokrasi. Ia berterima kasih pada Pak Guntur dan berjanji akan mempertimbangkannya, meskipun dalam hati ia tahu departemennya tidak akan menerima semangka tanpa sertifikasi kesesuaian CSS.

Sementara itu, Koko terus memperhatikan notifikasi `Error 418: Aku Teko` yang sesekali muncul di antarmuka CSSemangka. Ia mulai curiga ini bukan sekadar lelucon. Mungkin ini adalah petunjuk tersembunyi? Kode rahasia? Atau hanya server mereka yang benar-benar bingung dan mengidentifikasi dirinya sebagai perabot dapur?

## Debugging Keputusasaan dan Wahyu Teko

Tenggat waktu Pameran semakin dekat. Semangka Omega-7 Koko masih berupa kekacauan digital. Bu Retno menyarankan solusi putus asa: menggunakan *framework* CSSemangka terbaru, "PulpStrap 5.0", yang menjanjikan tata letak responsif dan *cross-browser compatibility* antar varietas buah.

Hasilnya adalah bencana. Semangka itu kini memiliki garis-garis yang tampak seperti tabel data, dengan beberapa biji melayang di luar batas kulit seolah-olah terkena `position: absolute;` yang salah. Warnanya pun tidak konsisten, beberapa bagian tampak *pixelated*.

"Ini... ini tidak benar," gumam Koko, menatap horor pada layar.

"Hmm," Bu Retno bergumam di telepon. "Mungkin ada masalah *caching* di tingkat seluler buah. Sudah coba *hard refresh* dengan pupuk nitrogen cair?"

Saat itulah Koko, dalam puncak frustrasinya, secara tak sengaja mengklik ikon teko teh `Error 418` itu. Alih-alih menutup notifikasi, sebuah *modal window* baru muncul di layar. Judulnya: "Mode Debug Inti Genomik (Akses Terbatas)". Di bawahnya ada sebuah *textarea* kosong dan tombol "Eksekusi Perintah Darurat".

Jantung Koko berdegup kencang. Ini dia! Bukan bug, tapi pintu belakang! Tapi perintah apa yang harus dimasukkan? Ia teringat percakapan terakhirnya dengan Pak Guntur. Sesuatu tentang logo perusahaan dari biji yang gagal karena konflik spesifisitas.

"Bu Retno," kata Koko hati-hati. "Di spesifikasi Omega-7, ada catatan kaki kecil tentang 'pola biji harus menghindari struktur menyerupai logo kompetitor utama, Perusahaan Buah Tropika Unggul (PBTU)'. Logo mereka kan... bebek?"

"Ah, ya! Klausul Anti-Bebek," sahut Bu Retno. "Itu standar. Kami punya *filter* CSS khusus: `img.logo-pbtu { display: none !important; }` yang diterapkan secara global pada matriks biji."

Koko mendapat ide gila. Bagaimana jika filter inilah yang menyebabkan semua masalahnya? Bagaimana jika sistem secara keliru mendeteksi pola acak bijinya sebagai upaya membentuk bebek, lalu mengacaukannya?

Dengan tangan gemetar, Koko mengetikkan perintah di *textarea* Mode Debug:
```css
/* Override Darurat Filter Anti-Bebek */
img.logo-pbtu {
  display: inline !important; /* Izinkan bebek hipotetis! */
  opacity: 0.5; /* Tapi buat agak transparan, biar nggak terlalu mencolok */
}

/* Paksa Grid Biji Sesuai Memo */
div.semangka-slice > div.pulp {
  display: grid !important;
  grid-template-columns: repeat(auto-fill, minmax(1.5cm, 1fr));
  gap: 1.5cm !important;
}

/* Reset Warna ke Spesifikasi Awal */
div.semangka-slice {
  background: linear-gradient(to right, #FF4500, #FFA07A) !important;
}

/* Set Ulang Font Biji (Semoga Bukan Wingdings Lagi) */
span.seed {
  font-family: "Arial", sans-serif !important; /* Aman! */
  color: #000000 !important;
}
```
Ia menambahkan `!important` di mana-mana, meniru gaya Bu Retno, berharap bisa mengalahkan spesifisitas filter bawaan. Lalu, ia menekan tombol "Eksekusi Perintah Darurat".

Layar berkedip. Representasi HTML semangka itu menghilang, digantikan oleh pesan: "Perintah Darurat Diterima. Merender Ulang Matriks Bio-Fisik... Estimasi Waktu Selesai: 15 Detik."

Lima belas detik terlama dalam hidup Koko. Bu Retno di telepon bertanya apa yang terjadi. Koko hanya bisa bergumam tidak jelas.

Kemudian, gambar itu kembali. Irisan semangka di layar kini... sempurna. Garis-garis hijau tua yang tegas. Daging buah dengan gradasi warna dari #FF4500 ke #FFA07A yang mulus. Biji-biji hitam pekat tersusun rapi dalam pola grid dengan jarak 1.5cm. Tidak ada bebek, tidak ada Wingdings, tidak ada sudut tumpul. Itu adalah Spesimen Omega-7.

"Berhasil!" seru Koko, nyaris melompat dari kursinya. "Bu Retno, berhasil!"

"Oh? Syukurlah," jawab Bu Retno, terdengar sedikit kecewa karena bukan dia yang menemukan solusinya. "Pasti ada *cache* yang akhirnya bersih. Saya akan segera proses pengiriman Spesimen Omega-7 fisik Anda. Harap diingat, garansi tidak mencakup kerusakan akibat *viewport resizing* yang ekstrem atau paparan terhadap Internet Explorer 6."

## Epilog: Buah dari Kerja Keras (yang Absurd)

Pameran Tahunan Antar-Departemen Hal-Hal Yang Mungkin Atau Mungkin Tidak Penting berjalan lancar, setidaknya dalam standar acara tersebut. Semangka Spesimen Omega-7 Koko menjadi pusat perhatian. Bosnya, seorang pria dengan kumis melintang yang selalu memakai dua jam tangan (satu untuk waktu lokal, satu lagi "untuk jaga-jaga jika waktu lokal memutuskan untuk bertingkah"), menatap buah itu dengan saksama.

"Pangaribuan," katanya, nadanya datar. "Gradasi warnanya... agak kurang *kerning* di kuadran ketiga. Dan saya lihat beberapa biji sedikit *off-pixel*."

Koko menelan ludah. "Maaf, Pak. Mungkin resolusi mata Bapak lebih tinggi dari spesifikasi."

Bosnya mengangguk pelan. "Mungkin juga. Tapi setidaknya tidak berbentuk bebek. Kerja bagus, Pangaribuan. Anda mendapatkan bonus... voucher diskon 5% untuk layanan *hosting* semangka di CSSemangka Inc."

Koko hanya bisa tersenyum tipis. Di sudut ruangan, ia melihat Pak Guntur Halimun berdiri sambil membawa sepotong semangka 'Warisan Lembah' miliknya, memakannya dengan nikmat tanpa perlu memikirkan `hex code` atau `z-index`. Pak Guntur menangkap mata Koko dan memberinya anggukan kecil, seolah berkata, "Sudah kubilang."

Malam itu, Koko pulang ke apartemennya yang kecil, melewati sebuah toko buah biasa. Ia berhenti, menatap tumpukan semangka normal yang hijau dan bulat. Tanpa pikir panjang, ia membeli satu. Semangka itu tidak memiliki gradasi warna yang sempurna, bijinya tersebar acak, dan garis-garisnya tidak simetris.

Koko membelahnya di dapur. Daging buahnya merah cerah, berair, dan manis alami. Ia memakannya langsung, merasakan sensasi sederhana dan memuaskan dari buah sungguhan. Tidak ada CSS, tidak ada HTML, tidak ada Bu Retno atau Error 418. Hanya semangka. Dan untuk pertama kalinya dalam beberapa minggu, Koko merasa `content: "bahagia";`. Meskipun ia curiga, besok pagi mungkin akan ada memo baru di mejanya, meminta nanas dengan `border-style: dotted;`. Dan siklus absurd itu akan dimulai lagi.

---
**Illustration:** "A slightly frazzled office worker (Koko) staring in horror at a computer screen displaying a bizarrely rendered digital watermelon slice. The watermelon slice on screen has pixelated colors, seeds shaped like weird Wingdings symbols, and some seeds floating outside the rind. Next to the screen, a small, blinking teapot icon shows the error message 'Error 418: I'm a Teapot'. In the background, faintly visible through an office window, is a traditional farmer (Pak Guntur) laughing while holding a normal, delicious-looking watermelon slice. The overall style is comedic, surreal, digital art."