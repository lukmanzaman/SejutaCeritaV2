# Tragedi Ayam Goreng yang Mengambil Penerbangan Pribadi

Hari itu dimulai seperti hari-hari biasa di Warteg CSSarasa milik Ibu Sania, yang berarti sama sekali tidak biasa menurut standar dunia luar, tapi cukup rutin bagi mereka yang memahami bahwa lauk pauk di kota ini tunduk pada hukum yang berbeda. Bukan hukum fisika konvensional, atau bahkan hukum ekonomi pasar, melainkan hukum *Cascading Side-dish Styles*. Setiap hidangan, mulai dari orek tempe hingga gulai kepala ikan kakap, didefinisikan, ditata, dan kadang-kadang, disiksa oleh baris-baris kode yang tak terlihat namun sangat berpengaruh.

Pagi itu, kekacauan mengambil bentuk seekor ayam goreng paha atas. Bukan sembarang kekacauan, melainkan jenis kekacauan spesifik yang didefinisikan dalam sistem sebagai `error code: 503 - Culinary Positioning Failure`. Ayam goreng itu, yang seharusnya terbaring tenang di nampan saji dengan properti `position: static;` dan `z-index: 2;` (tepat di atas lapisan nasi uduk), malah memutuskan untuk mengadopsi gaya `position: absolute; top: -150px; animation: gentleHover 15s ease-in-out infinite;`. Dengan kata lain, ayam goreng itu melayang anggun sekitar satu setengah meter di atas nampan, berputar pelan seolah sedang mempertimbangkan pilihan karier di bidang aeronautika.

"AGUS!" Suara Ibu Sania membelah udara pagi yang sudah tegang, suaranya memiliki `volume: 110%;` dan `text-transform: uppercase;`. "Ayam goreng saya butuh izin terbang sekarang?! Ini sudah ketiga kalinya minggu ini! Kemarin tahu bacem saya jadi transparan (`opacity: 0.05;`), hari sebelumnya telur balado saya malah menampilkan pesan '404 - Spice Not Found'!"

Agus 'Debug' Purnomo tergopoh-gopoh masuk ke warteg, nyaris tersandung etalase kaca yang menampilkan rendang dengan properti `animation: colorShift 2s linear infinite;`, membuatnya berubah warna dari coklat pekat ke ungu neon lalu hijau limau secara berulang. Agus adalah Penata Gaya Lauk Digital tingkat Pratama dari Kementerian Urusan Visualisasi Gastronomi (KUVG), sebuah lembaga yang keberadaannya saja sudah merupakan lelucon birokrasi tingkat tinggi. Tugasnya, secara teori, adalah memastikan lauk pauk tampil menarik dan berfungsi sesuai spesifikasi. Dalam praktiknya, sebagian besar waktunya dihabiskan untuk menjelaskan kepada pemilik warteg mengapa perkedel mereka tiba-tiba memiliki `border-radius: 50%;` (menjadi bulat sempurna) atau mengapa sambal terasi mereka mengeluarkan suara *beep* setiap kali disendok (`event: onScoop; action: playSound('beep.wav');`).

"Tenang, Bu Sania, tenang," kata Agus, mengeluarkan tablet reyot yang layarnya retak membentuk pola yang ironisnya mirip diagram struktur HTML. "Saya coba periksa *stylesheet*-nya. Mungkin ada *override* dari *user agent style*... atau jangan-jangan ada yang pakai `!important` di deklarasi global lagi?"

Ibu Sania mendengus. "Yang `!important` itu pelanggan saya bisa makan ayam gorengnya, Gus! Bukan malah nonton pertunjukan akrobatik unggas!" Ia menunjuk ayam yang melayang. "Lihat itu! Sebentar lagi minta paspor dia!"

Agus mulai mengetik dengan panik di tabletnya, menggulir baris-baris kode yang tampak seperti resep masakan yang ditulis oleh robot penyair yang sedang depresi.
```css
/* Global Side-Dish Stylesheet v.3.14159 - DO NOT EDIT WITHOUT FORM 27B/6 */

.lauk#ayamGoreng-001 {
  texture: crispy;
  color: goldenbrown; /* Note: Warna bisa bervariasi tergantung tingkat kematangan */
  aroma-intensity: 8/10;
  /* position: static; /* TEMPORARILY COMMENTED OUT FOR TESTING - Siapa yg melakukan ini?! */
  position: absolute;
  top: -150px;
  left: calc(50% - 50px); /* Menengahkan secara horizontal di atas nampan */
  z-index: 9999; /* Mengambang di atas segalanya! */
  animation: gentleHover 15s ease-in-out infinite;
  box-shadow: 0px 10px 15px rgba(0,0,0,0.2); /* Bayangan agar terlihat lebih dramatis */
}

@keyframes gentleHover {
  0% { transform: translateY(0px) rotate(0deg); }
  50% { transform: translateY(-20px) rotate(5deg); }
  100% { transform: translateY(0px) rotate(0deg); }
}

#tahuBacem-standar {
  shape: cube;
  sweetness-level: medium;
  /* opacity: 1; /* Normal opacity - Again, who disabled this? */
  opacity: 0.05;
  transition: opacity 0.5s ease-in; /* Efek menghilang perlahan */
}

#telurBalado-pedas {
  color: fieryRed;
  spice-level: high;
  /* content: normal; */
  content: "Error 404 - Spice Not Found"; /* Pesan error menggantikan tampilan normal */
  font-family: 'Courier New', monospace;
  font-weight: bold;
  background-color: yellow;
  padding: 5px;
  border: 1px dashed red;
}

/* ... Ratusan baris kode lauk lainnya ... */

/* TESTING AREA - Harap hapus setelah selesai - AP 1 minggu lalu */
/* body { filter: hue-rotate(360deg) saturate(500%); } */ /* Seharusnya ini tidak berpengaruh global kan? Hanya untuk test dokumen lokal? */
/* ^^^ WOY AGUS INI MASIH DI SINI?! ^^^ - Komentar dari Debugger lain */
```

"Ah, ini dia!" seru Agus. "Ada yang mengomentari `position: static;` di `#ayamGoreng-001` dan menggantinya dengan `absolute`! Dan lihat ini, `opacity` tahu bacem juga dikomentari. Telur balado malah diatur `content`-nya jadi pesan error!"

"Siapa yang iseng mengubah kode resep nasional?" geram Ibu Sania. "Pasti ulah warung sebelah! Si Jampang itu selalu iri dengan `margin` keuntungan saya!"

"Belum tentu, Bu," kata Agus, wajahnya pucat pasi saat matanya tertuju pada komentar di bagian bawah file yang baru ia sadari. Komentar itu bertuliskan `/* TESTING AREA - Harap hapus setelah selesai - AP 1 minggu lalu */` diikuti baris kode aneh: `body { filter: hue-rotate(360deg) saturate(500%); }`. 'AP' adalah inisialnya. Agus Purnomo. Dia ingat samar-samar, minggu lalu saat mencoba membuat presentasi internal tentang 'Optimalisasi `Padding` pada Nasi Bungkus' terlihat lebih mencolok, ia bermain-main dengan beberapa properti CSS global di *sandbox* lokalnya. Atau ia pikir itu lokal. Mungkinkah ia secara tidak sengaja... mengedit *stylesheet* produksi nasional? Jantung Agus mulai berdebar dengan properti `animation: palpitations 0.5s infinite;`.

"Masalahnya lebih besar dari sekadar ayam terbang, Bu," gumam Agus, berusaha terdengar tenang. "Ini sepertinya... sistemik."

## Interogasi di Ruang Rapat Beraroma Kapur Barus Digital

Kantor Kementerian Urusan Visualisasi Gastronomi (KUVG) adalah monumen absurditas birokrasi. Dindingnya dilapisi panel akustik berwarna beige kusam (`background-color: #f5f5dc;`), lantainya karpet berpola geometris yang membuat pusing (`background-image: repeating-linear-gradient(45deg, #ccc, #ccc 10px, #eee 10px, #eee 20px);`), dan udaranya pengap beraroma campuran debu arsip dan pengharum ruangan aroma 'Pinus Sintetis'.

Agus duduk di seberang meja mahoni imitasi (`material: particleboard; veneer: faux-mahogany;`) milik Dr. Zulkifli Magenta, Kepala Divisi Penyesuaian Rasa Visual. Dr. Magenta adalah pria berperawakan sedang dengan kumis yang sangat rapi. Kumis itu adalah satu-satunya elemen menarik di ruangan itu, karena warnanya selalu berubah-ubah. Hari ini, kumisnya berwarna biru langit (`color: #87CEEB;`), menandakan suasana hati yang relatif tenang namun waspada.

"Jadi, Purnomo," kata Dr. Magenta, menatap layar besar di dinding yang menampilkan diagram alir berjudul 'Prosedur Eskalasi Insiden Disrupsi Kuliner v.4.2'. Diagram itu penuh dengan kotak, panah, dan akronim yang tidak berarti apa-apa bagi siapa pun, termasuk mungkin Dr. Magenta sendiri. "Anda melaporkan adanya... 'anomali perilaku properti lauk-pauk' di Sektor 7G, Warteg CSSarasa?"

"Benar, Pak Doktor," jawab Agus, mencoba mengabaikan fakta bahwa dasi Dr. Magenta memiliki efek gradasi halus (`background: linear-gradient(to right, #FFD700, #FFA500);`) yang sedikit mengganggu. "Ayam goreng melayang, tahu transparan, telur balado menampilkan pesan error, dan rendang berubah warna secara acak."

Dr. Magenta manggut-manggut perlahan, ujung kumis birunya sedikit berkedut. "Menarik. Sangat menarik. Apakah Anda sudah memeriksa *cache* lokal di sisi klien?"

"Klien? Maksud Bapak... perut pelanggan?" tanya Agus bingung.

"Secara metaforis, Purnomo, secara metaforis! Maksud saya, apakah Ibu Sania sudah mencoba me-restart etalasenya? Atau membersihkan *cookies*... maksud saya, remah-remah sisa makanan?"

Agus menarik napas dalam. "Pak, ini bukan masalah *cache*. Ada yang mengedit *stylesheet* global. Saya menemukan beberapa baris kode yang diubah dan satu baris kode asing di bagian *testing* yang mungkin..." Agus ragu-ragu. Mengakui kesalahannya sekarang bisa berarti karirnya berakhir di bagian 'Pengarsipan Resep Digital Kadaluwarsa'. "...yang mungkin disisipkan oleh pihak tak bertanggung jawab."

Dr. Magenta menyipitkan matanya. Kumisnya bergeser warna menjadi kuning hati-hati (`color: #FFFFE0;`). "Pihak tak bertanggung jawab? Sabotase? Ini serius, Purnomo. Sangat serius. Ini bisa jadi ulah Si 'Selector' Misterius!"

Agus mengerutkan kening. "Si 'Selector' Misterius?"

"Ah, Anda baru di sini. Si 'Selector' adalah legenda urban di kalangan Penata Gaya Lauk Digital. Sosok *hacker* anonim yang kadang-kadang muncul, mengubah `font-family` pada deskripsi menu menjadi Comic Sans, atau mengganti `background-image` nampan saji dengan gambar kucing bermain piano. Biasanya tidak berbahaya, hanya iseng. Tapi mengubah perilaku lauk secara fundamental? Ini baru." Dr. Magenta tampak lebih tertarik pada aspek misterinya daripada solusi praktisnya.

"Tapi, Pak," Agus mencoba lagi, "Saya cukup yakin saya melihat inisial 'AP' di dekat kode aneh itu..."

"AP?" Dr. Magenta memotong. "Bisa siapa saja! Anton Pratama dari Divisi Tekstur? Amalia Permata dari Seksi Aroma? Atau mungkin... Aliansi Pesaing! Ya! Kompetitor dari industri makanan cepat saji asing yang ingin merusak citra kuliner nasional kita dengan membuat ayam goreng kita tampak konyol!" Kumis Dr. Magenta kini berwarna merah patriotik (`color: #FF0000;`). "Purnomo, fokus Anda sekarang adalah melacak Si 'Selector' ini! Lupakan soal kode aneh itu untuk sementara. Ini jelas *misdirection*! Mereka ingin kita fokus pada kode, padahal dalang sebenarnya ada di luar sana!"

Agus merasa terjebak dalam logika bengkok atasannya. Ia tahu hampir pasti dialah penyebab kekacauan ini, tetapi Dr. Magenta sudah terlanjur membangun narasi konspirasi yang jauh lebih menarik. Membantah sekarang hanya akan membuatnya terlihat defensif atau bodoh. Dan baris kode `body { filter: hue-rotate(360deg) saturate(500%); }` yang ia tambahkan... `hue-rotate(360deg)` seharusnya tidak mengubah warna sama sekali, hanya memutarnya kembali ke posisi awal. Tapi `saturate(500%)`? Itu bisa menjelaskan mengapa rendang berubah warna begitu ekstrem. Saturasi berlebihan mungkin berinteraksi aneh dengan *engine rendering* lauk. Dan bagaimana dengan ayam terbang dan tahu transparan? Mungkinkah efek samping tak terduga dari filter saturasi super tinggi itu?

"Baik, Pak Doktor," kata Agus pasrah. "Saya akan... mencoba mencari jejak Si 'Selector'."

"Bagus!" seru Dr. Magenta, kumisnya kembali biru langit. "Mulai dari Pasar Gelap Kode Sambal Belacan. Biasanya para *script kiddie* lauk mangkal di sana. Dan Purnomo," tambahnya sambil menyerahkan setumpuk formulir, "tolong isi Laporan Investigasi Awal rangkap lima, Formulir Permintaan Akses Jaringan Terbatas rangkap tiga, dan jangan lupa lampirkan Analisis Risiko Dampak Kuliner Sementara sebelum jam makan siang. Gunakan templat KUVG-STD-FRM-08b, pastikan `margin: 1.5cm;` di semua sisi dan `font-size: 11pt;`."

Agus menatap tumpukan kertas itu. Ia merasa properti `mental-state`-nya baru saja di-set ke `despair`.

## Penyelidikan di Lorong-Lorong Digital yang Bau Terasi

Pasar Gelap Kode Sambal Belacan bukanlah tempat fisik, melainkan sebuah forum daring terenkripsi yang hanya bisa diakses melalui jaringan TOR (The Onion Router) versi kuliner, yang ironisnya menggunakan bawang merah sebagai metafora lapisannya. Antarmukanya bergaya *retro-terminal* dengan latar belakang hitam dan teks hijau (`color: #00FF00; font-family: 'Lucida Console', monospace;`), dihiasi seni ASCII berbentuk cobek dan ulekan.

Agus, menggunakan alias 'DebugDoggo', masuk ke *channel* `#lauk-ilegal`. Obrolan berlangsung cepat dan penuh jargon aneh.

`<SambalSlayer69>`: WTS *script* bikin sayur asem `glow-in-the-dark`. PM for price. No cops!
`<NasiGorengNinja>`: Ada yg punya *exploit* buat `bypass` validasi tanggal kedaluwarsa telur? Butuh cepet!
`<BakwanByte>`: LOL, ayam goreng terbang lagi di Sektor 7G? Pasti ulah Si 'Selector'. Legenda hidup!
`<KerupukKernel>`: Bukan Selector, denger2 itu *bug* di *core rendering engine* v.3.14. KUVG coba nutupin.
`<DebugDoggo>`: Ada info soal Si 'Selector'? Atau *bug* aneh akhir2 ini? Tahu transparan? Rendang disko?
`<TempeTerminator>`: @DebugDoggo Newbie ya? Jangan tanya soal Selector di sini. Dia itu kayak `root`, ada di mana-mana tapi ga keliatan.
`<SotoSegFault>`: Soal *bug*, gw denger itu gara2 ada yg mainan `filter` global. Saturasi gila2an katanya. Bikin *rendering* jadi kacau balau. Ada yg liat commit aneh minggu lalu? Inisial AP?
`<GulaiGuru>`: AP? Agus Purnomo dari KUVG? Bocah itu? Ga mungkin dia seceroboh itu. Atau mungkin... *dia sengaja*? 🤯

Jantung Agus serasa jatuh ke perutnya (`animation: drop 0.2s ease-in;`). Namanya disebut! Mereka tahu! Atau setidaknya, mereka curiga. Ia harus segera keluar dari sini. Tapi sebelum ia sempat mengetik perintah `/quit`, sebuah pesan pribadi muncul dari pengguna bernama `<SelectorSyntax>`.

`<SelectorSyntax>`: Jangan percaya semua yg kau baca, DebugDoggo. Masalahnya lebih dalam dari sekadar satu baris kode filter. Lihatlah apa yang ada di depan matamu. `display: block;` kadang menyembunyikan lebih banyak daripada `display: none;`. Cari *elemen* yang tidak pada tempatnya di *struktur dokumen* duniamu.

Pesan itu menghilang secepat kemunculannya. Agus tertegun. Apa maksudnya? *Elemen* yang tidak pada tempatnya? *Struktur dokumen* dunia? Ini mulai terdengar seperti teka-teki filosofis yang dibungkus metafora CSS.

Agus kembali ke kantornya yang suram di KUVG. Ruangan kecil tanpa jendela, hanya meja, kursi, dan monitor tua yang berkedip-kedip. Di sudut ruangan, tumpukan formulir dari Dr. Magenta menatapnya dengan tatapan menuduh. Agus menghela napas dan duduk di kursinya. Ia menatap monitornya, layar login KUVG menyambutnya. Di samping monitor, menempel dengan selotip kusam, ada selembar kertas catatan yang sudah agak kuning. Catatan dari dirinya sendiri, dari minggu lalu.

Tulisan tangannya yang cakar ayam terlihat jelas:
"**Presentasi Optimalisasi Padding Nasi Bungkus:**
- Coba pakai `filter: hue-rotate(360deg) saturate(500%);` di `<body>` biar lebih WAH!
- **INGAT:** Hapus ini dari *global_styles.css* setelah demo! Jangan sampai ke-commit ke *production*!
- Lokasi file: `/mnt/shared/kementrian/styles/v3/global_styles.css`"

Agus menatap catatan itu. Lalu ia menatap monitor. Lalu kembali ke catatan. `/mnt/shared/`? Itu bukan direktori lokal! Itu *network drive* yang terhubung langsung ke *server* produksi! Dia tidak mengedit *sandbox* lokal. Dia mengedit *stylesheet* nasional secara langsung!

Bukti kesalahannya ada di sana, di depan matanya, tertempel di samping monitornya selama seminggu penuh, tersembunyi di tempat terbuka di antara tumpukan memo tak penting dan bungkus permen jahe bekas. Itu adalah *Hidden in Plain Sight* yang paling memalukan dalam sejarah *debugging* lauk pauk.

"Oh, tidak," bisik Agus. Kumis imajinernya mungkin akan berwarna coklat panik (`color: #8B4513;`) jika ia memilikinya.

## Perlombaan Melawan Properti Puding Vanila

Kepanikan adalah `state` yang buruk untuk melakukan *debugging*. Agus mencoba menenangkan diri. Ia harus memperbaiki ini sebelum Dr. Magenta menyadari bahwa 'Si Selector Misterius' sebenarnya adalah bawahannya yang kikuk, atau sebelum seluruh sistem lauk pauk nasional mengalami `critical failure`.

Ia membuka `global_styles.css` di editor teksnya. Jarinya gemetar saat mencari baris kode terkutuk itu. Ah, ini dia, masih di sana, di bagian paling bawah, tepat di atas komentar marah dari *debugger* lain.

```css
/* TESTING AREA - Harap hapus setelah selesai - AP 1 minggu lalu */
body { filter: hue-rotate(360deg) saturate(500%); } /* ASTAGA INI MASIH DI SINI??! - DebuggerX */
/* ^^^ WOY AGUS INI MASIH DI SINI?! ^^^ - Komentar dari Debugger lain */
/* TOLONG SIAPAPUN HAPUS INI SEBELUM SEMUANYA JADI ANEH!! - YetAnotherDebugger */
```

Agus mengarahkan kursor ke awal baris, siap untuk menghapusnya. Tiba-tiba, alarm meraung di seluruh gedung KUVG. Lampu merah berkedip (`animation: emergencyBlink 0.5s infinite;`). Suara otomatis menggema: "PERINGATAN! INTEGRITAS KULINER NASIONAL DI BAWAH AMBANG BATAS KRITIS! DIPREDIKSIKAN TERJADI `GLOBAL LAUK RESET` KE `DEFAULT: PUDING VANILA` DALAM T-MINUS 10 MENIT!"

"Puding Vanila?!" pekik Agus. Itu adalah *fallback* terburuk dalam sistem. Jika terjadi kegagalan katastrofik yang tidak bisa ditangani, seluruh *database* lauk akan di-reset ke satu entri default: puding vanila lembek berwarna krem pucat (`* { display: block; content: "Puding Vanila"; background-color: #F3E5AB; font-family: 'Comic Sans MS', cursive; }`). Bayangkan, seluruh negeri hanya bisa makan puding vanila untuk sarapan, makan siang, dan makan malam. Ini bencana nasional!

Agus mencoba menyimpan perubahan setelah menghapus baris filter, tetapi muncul pesan error: "AKSES DITOLAK! SISTEM DALAM MODE `EMERGENCY LOCKDOWN`. PERUBAHAN HANYA BISA DILAKUKAN DARI TERMINAL ADMINISTRATOR PRIMER."

Terminal Administrator Primer? Setahu Agus, hanya ada satu terminal seperti itu, dan lokasinya dirahasiakan. Tapi kemudian ia teringat sesuatu yang dikatakan Ibu Sania tadi pagi. Sesuatu tentang mesin kasirnya yang baru. Mesin kasir canggih yang terhubung langsung ke sistem inventaris KUVG untuk pelaporan pajak otomatis. Mungkinkah...?

Agus melesat keluar dari kantor, mengabaikan teriakan petugas keamanan yang menanyakan `authorization level`-nya. Ia berlari menyusuri koridor, menuruni tangga darurat (karena lift sedang menampilkan pesan `Error 500: Internal Server Elevator`), dan keluar ke jalanan. Ia harus kembali ke Warteg CSSarasa.

Warteg Ibu Sania kini dalam kondisi kekacauan penuh. Tidak hanya ayam goreng yang masih melayang (bahkan sekarang sedikit lebih tinggi, seolah mencoba melarikan diri dari nasib puding vanila), tapi lauk-lauk lain mulai menunjukkan gejala `pre-pudding syndrome`. Ikan kembung balado mulai kehilangan warnanya (`filter: grayscale(80%);`), tumis kangkung melunak menjadi tekstur agar-agar (`texture: wobbly;`), dan bahkan nasi putih mulai mengeluarkan aroma vanila samar (`aroma-profile: subtle-vanilla;`).

"Agus! Apa yang terjadi?!" teriak Ibu Sania, memegang sendok nasi seperti senjata. "Pelanggan saya mulai mengeluh semua rasanya hambar dan manis!"

"Tidak ada waktu, Bu!" kata Agus, melompati etalase (gerakan yang secara mengejutkan memiliki `transition: ease-in-out 0.3s;`). "Mesin kasir Ibu! Di mana?!"

Ibu Sania menunjuk ke sudut. Mesin kasir baru itu memang tampak canggih, dengan layar sentuh besar dan keyboard QWERTY. Agus segera duduk di depannya. Benar saja, setelah menekan kombinasi tombol rahasia (Ctrl+Alt+Del+Sambal), layar berubah menjadi *command prompt* administrator.

`KUVG Root Terminal v.1.0`
`Enter administrative override code:`

Agus menelan ludah. Kodenya apa? Ia tidak pernah diberi tahu. Waktu terus berjalan. T-minus 3 menit menuju Apokalips Puding Vanila. Ia mencoba beberapa kombinasi: 'admin', 'password', '123456', 'laukpaukjaya'. Semua gagal.

Ia melirik ke sekeliling dengan panik. Matanya tertumbuk pada celemek yang dipakai Ibu Sania. Celemek baru berwarna cerah dengan tulisan besar di depannya. Hadiah dari keponakannya yang sedang kursus *web design*, kata Ibu Sania tadi pagi. Tulisannya:

`#IBU_Sania_Rules {`
`  display: awesome;`
`  padding: 10px;`
`  margin: auto;`
`  font-weight: bold !important;`
`}`

`!important`. Kata kunci itu. Mungkinkah? Agus mengetikkan `bold!important` sebagai kode.

`ACCESS GRANTED. Welcome, Emergency Override User.`

Agus hampir menangis karena lega. Dengan tangan gemetar, ia mengetikkan perintah untuk mengedit `global_styles.css`, menghapus baris `filter` yang bermasalah, dan menyimpan perubahan.

`Commit successful. Reverting global styles. Culinary integrity stabilizing.`

Perlahan, keajaiban (atau lebih tepatnya, koreksi bug) terjadi. Ayam goreng itu terbatuk sedikit (efek suara yang tidak terduga dari `revert`), lalu mendarat dengan lembut di nampan (`position: static;`). Tahu bacem kembali buram dan padat (`opacity: 1;`). Telur balado bersinar merah pedas lagi (`content: normal;`). Rendang kembali ke warna coklatnya yang kaya (`filter: none;`). Aroma vanila di udara menghilang, digantikan kembali oleh aroma gurih masakan Ibu Sania.

Ibu Sania menatap ayam gorengnya yang kini normal. "Hah. Akhirnya. Tapi kok... dia mendaratnya agak miring ya?"

Agus memeriksa kodenya lagi. Entah bagaimana, saat panik tadi, ia tidak sengaja menambahkan `transform: rotate(3deg);` ke `#ayamGoreng-001`. Yah, setidaknya tidak terbang lagi.

## Akibat dan Sedikit Efek Samping Rotasi

Beberapa minggu kemudian, kehidupan di Sektor 7G kembali normal, atau senormal mungkin dalam ekosistem lauk pauk berbasis CSS. Agus Purnomo, secara ajaib, tidak dipecat. Sebaliknya, Dr. Zulkifli Magenta, dalam presentasi PowerPoint yang sangat rapi (`padding: 2cm; border: 5px solid gold;`), mengumumkan keberhasilan 'Tim KUVG' (yang secara implisit berarti dirinya sendiri) dalam menangkal serangan siber canggih dari 'Aliansi Puding Internasional' dan memulihkan stabilitas kuliner nasional. Agus disebut sekilas sebagai 'personel lapangan yang berdedikasi'. Ia bahkan mendapat promosi menjadi 'Analis Senior Interferensi Gaya Lauk', jabatan yang terdengar penting tapi tugasnya masih sama: memperbaiki *bug* aneh.

Pesan terenkripsi dari `<SelectorSyntax>` tidak pernah datang lagi. Mungkin dia memang hanya legenda, atau mungkin dia hanya seorang *debugger* senior yang bosan dan suka memberi petunjuk samar.

Di Warteg CSSarasa, Ibu Sania memutuskan untuk mempertahankan ayam goreng yang sedikit miring itu. "Biar jadi ciri khas," katanya. "Ayam Goreng Menara Pisa ala CSSarasa." Anehnya, ayam goreng miring itu malah jadi populer.

Namun, baris kode `body { filter: hue-rotate(360deg) saturate(500%); }` yang sempat aktif selama beberapa jam itu meninggalkan warisan kecil yang aneh. Kadang-kadang, sangat jarang, jika cahaya matahari jatuh pada sudut tertentu ke piring pelanggan, atau jika pelanggan tersebut baru saja minum soda terlalu banyak, mereka akan melihat kilatan warna pelangi sesaat pada kerupuk udang mereka. Tidak ada yang mengeluh. Kebanyakan menganggapnya sebagai bagian dari 'pengalaman makan interaktif'.

Agus sendiri belajar satu hal penting: jangan pernah, *pernah*, menguji kode filter global pada *server* produksi, terutama jika menyangkut hajat hidup lauk pauk orang banyak. Dan mungkin, ia harus mulai menempelkan catatan pengingatnya di tempat yang kurang terlihat. Seperti di dalam laci mejanya. Atau di dahinya.

---
**Illustration:** "A chaotic scene inside a humble Indonesian street food stall (warteg). A piece of fried chicken is absurdly floating near the ceiling with a gentle hover animation. Below, a panicked, nerdy-looking man (Agus) is frantically typing on a futuristic cash register that displays command prompt lines. The stall owner, a stern middle-aged woman (Ibu Sania), watches with exasperation, holding a large rice spoon like a weapon. Other dishes on display show glitches: a block of tofu is nearly transparent, and a portion of beef rendang is rapidly changing colors like a disco light. The overall style is humorous, slightly surreal, digital glitch aesthetic mixed with realistic Indonesian food stall elements."