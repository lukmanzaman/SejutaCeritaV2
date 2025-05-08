# Perang Gaya di Langit Malam

## Di Mana CSS Bertemu Bubuk Mesiu

Kota Kecil Tepian Sungai (KTTS), sebuah tempat yang namanya terdengar seperti dipilih oleh komite yang kehabisan ide setelah makan siang terlalu banyak, memiliki satu kebanggaan besar: Festival Kembang Api Tahunan. Selama berpuluh-puluh tahun, festival ini adalah perayaan ledakan warna-warni yang semrawut, sebuah simfoni visual yang lebih mirip pertengkaran sengit antara pelangi daripada orkestrasi yang rapi. Dan penduduk KTTS menyukainya. Mereka menyukai ketidakpastiannya, ketidaksempurnaannya, dan kemungkinan kecil (tapi selalu ada) bahwa satu atau dua roket nyasar akan membakar atap gudang kosong milik Pak Lurah (lagi).

Namun, tahun ini, angin perubahan bertiup—angin yang berbau ambisi korporat dan sedikit aroma disinfektan. Ketua Panitia Festival yang baru, Agnes Paramitha, seorang wanita dengan tatapan setajam laser pointer dan keyakinan diri yang bisa membelah lautan (jika lautan itu terbuat dari spreadsheet), memutuskan bahwa kekacauan artistik itu sudah ketinggalan zaman. "Kita butuh *branding*," katanya dalam rapat panitia pertama, sambil mengetuk-ngetukkan pulpennya pada dokumen setebal batu bata yang berjudul "Strategi Revitalisasi Visual Ledakan Langit Malam KTTS 2.0". "Kita butuh konsistensi, struktur, dan estetika yang terdefinisi dengan baik!"

Di sudut ruangan, Bambang Sutisna, kepala divisi piroteknik KTTS selama tiga dekade terakhir—seorang pria yang wajahnya tampak seperti peta jalan yang rumit akibat terlalu sering terpapar asap mesiu dan kekecewaan hidup—hampir tersedak kopi pahitnya. "Estetika?" gerutunya. "Ini kembang api, Neng Agnes, bukan peragaan busana. Tugasnya meledak dengan indah, bukan mengikuti *mood board*!"

Agnes tersenyum, senyum yang lebih mirip peringatan daripada keramahan. "Tepat sekali, Pak Bambang. Meledak dengan indah *dan* terstruktur. Karena itu, tahun ini, kita akan mengimplementasikan sistem baru: Kode Visual Kembang Api Terstruktur, atau disingkat KVKAT."

Keheningan melanda ruangan, hanya dipecahkan oleh suara dengung samar dari proyektor tua.

"KVKAT?" tanya seorang anggota panitia yang tampak bingung, mungkin karena dia masih mencerna konsep "branding" untuk ledakan.

"Ya," kata Agnes, matanya berbinar antusias. "Ini terinspirasi dari teknologi revolusioner yang digunakan untuk menata tampilan halaman web. Bayangkan setiap jenis kembang api sebagai elemen. Kita bisa mendefinisikan *gaya*-nya: warna, ukuran ledakan, lintasan, bahkan suara ledakannya! Semuanya dikontrol oleh kode!"

Bambang menatap Agnes seolah wanita itu baru saja menyarankan agar mereka meluncurkan kembang api menggunakan ketapel raksasa yang ditenagai oleh hamster. "Kode? Maksud Neng Agnes, kita harus *ngetik* sebelum meluncurkan roket?"

"Tentu saja!" seru Agnes. "Misalnya, kita bisa membuat aturan seperti ini:" Dia menampilkan slide presentasi dengan teks aneh:

```css
kembangapi.roketMerah#utama {
  warna-primer: #FF0000;
  ukuran-ledakan: 150%; /* Lebih besar dari standar */
  lintasan: parabola-tinggi;
  efek-suara: 'DUARRR_MEGAH.wav';
  delay-anak-ledak: 1.2s;
  transisi-warna: pudar-ke-emas 0.5s ease-in-out !important;
}

kembangapi.airMancur.perak {
  tinggi-maksimal: 20meter;
  durasi: 45s;
  pola-percikan: menyebar-radial;
  opacity: 0.8; /* Agak transparan, untuk efek halus */
}
```

"Ini namanya CSS!" kata Agnes bangga. "Cascading Style Sheets. Tapi kita sebut saja KVKAT agar lebih sesuai dengan konteks piroteknik lokal."

Bambang memijat pelipisnya. "Jadi... kalau saya salah ketik titik koma, roketnya nggak mau meledak, gitu?"

"Atau lebih buruk," kata Agnes riang, "mungkin semua kembang api kita jadi warna *beige* karena ada *selector* yang bentrok di *stylesheet* global!"

Bambang memutuskan bahwa kopi paginya jelas kurang kuat. Atau mungkin terlalu kuat. Sulit untuk memastikannya di KTTS.

## Sebuah Pertemuan Kopi yang Berakibat Fatal (Secara Metaforis)

Beberapa hari kemudian, kekacauan implementasi KVKAT mulai terasa. Tim Bambang, yang lebih terbiasa menangani sumbu dan bubuk mesiu daripada *syntax highlighting* dan *debugging*, tampak frustrasi. Roket-roket menolak diluncurkan, mengeluarkan bunyi 'bip' menyedihkan alih-alih 'DUARRR'. Air mancur perak menyala sebentar lalu padam, seolah-olah mengalami *runtime error*.

Di tengah keputusasaan inilah takdir (atau kebetulan yang sangat sial) mempertemukan Agnes dengan Radit Purnomo. Radit adalah seorang programmer web lepas dari kota besar yang sedang mencoba menikmati liburan tenang di KTTS. Dia duduk di satu-satunya kafe di kota itu, mencoba mengabaikan keributan dari balai kota sebelah, sambil bergumam pada pelayan tentang pesanannya, "Kopinya hitam, gulanya sedikit, dan tolong pastikan taplak meja ini... *stylesheet*-nya agak berantakan, ya? Padding-nya tidak konsisten."

Kata "stylesheet" itu terdengar oleh Agnes seperti lonceng gereja di telinganya. Dia langsung menerjang meja Radit. "Anda! Anda mengerti *stylesheet*?" tanyanya dengan napas terengah, matanya membelalak seperti baru menemukan artefak kuno.

Radit, yang terkejut oleh serangan verbal mendadak itu, hanya bisa tergagap. "Eh... ya? Maksud saya, CSS? Untuk web?"

"CSS, KVKAT, sama saja!" potong Agnes, menarik lengan Radit. "Anda harus ikut saya! Sistem kembang api kami mengalami... *conflict cascade*! Mungkin ada *specificity war* antara aturan `.kembangapi.merah` dan `#utama`! Atau mungkin masalah *inheritance*!"

Radit, yang tadinya hanya ingin menikmati kopi dan ketenangan relatif KTTS, kini diseret menuju balai kota oleh seorang wanita panik yang berbicara dalam bahasa campuran antara manajemen proyek dan kode komputer. "Tunggu! Saya cuma mau kopi!" protesnya sia-sia.

## Logika Kurung Kurawal Melawan Ledakan Spektakuler

Di "ruang kontrol" KVKAT—yang sebenarnya adalah gudang tua yang dipenuhi kabel warna-warni dan layar monitor yang menampilkan kode membingungkan—Radit mendapati dirinya di tengah perdebatan sengit antara Agnes dan Bambang.

"Saya bilang juga apa!" seru Bambang, menunjuk layar yang menampilkan pesan error `Unexpected token '}' on line 47`. "Ini gara-gara kurung kurawal sialan! Mesiu itu tidak peduli sama kurung kurawal!"

"Itu bukan salah kurung kurawalnya, Pak Bambang!" balas Agnes tak kalah sengit. "Itu karena Anda mencoba menambahkan properti `ledakan-lebih-keras: benarSekali !important;` yang tidak valid! Tidak ada properti seperti itu di spesifikasi KVKAT 1.0!"

Radit, setelah beberapa menit mencoba memahami situasi absurd ini, akhirnya angkat bicara. "Permisi," katanya hati-hati. "Ini... ini kan sistem untuk kembang api? Kenapa pakai sintaks mirip CSS?"

Agnes menoleh padanya. "Karena efisien! Terstruktur! Bisa di-*maintain*!"

"Tapi kembang api kan... meledak?" kata Radit, merasa seperti menjelaskan konsep dasar fisika pada batu. "Dia tidak punya *Document Object Model*. Anda tidak bisa menyeleksi elemen ledakan dengan *class* atau *ID*."

"Tentu saja bisa!" bantah Agnes. "Kami memodifikasinya! Setiap roket punya *chip* penerima sinyal KVKAT yang menerjemahkan kode ini menjadi instruksi pembakaran dan pelepasan muatan kimia secara presisi!"

Bambang mendengus. "Presisi pantatmu! Kemarin roket 'Bunga Dahlia Biru Lembut' malah meledak kayak granat gara-gara salah ketik `font-size` jadi `force-size`!"

Radit menghela napas panjang. Liburannya resmi hancur. Dia mencoba menjelaskan dasar-dasar bagaimana CSS bekerja di web, bagaimana itu berkaitan dengan struktur HTML, dan mengapa menerapkannya pada bahan peledak mungkin bukan ide terbaik abad ini. Penjelasannya disambut dengan tatapan kosong dari Agnes (yang bersikeras bahwa analogi `<div>` dan `<span>` bisa diterapkan pada jenis-jenis ledakan) dan gerutuan dari Bambang (yang lebih tertarik bertanya apakah *bug* bisa diperbaiki dengan palu).

## !important: Jangan Pernah Mengatakan 'Stylesheet' di Depan Umum

Malam festival tiba. Udara dipenuhi antisipasi dan bau samar ozon dari monitor yang bekerja lembur. Agnes berdiri di depan konsol utama, siap meluncurkan "Simfoni Visual Terstruktur" pertama dalam sejarah KTTS. Radit berdiri di sebelahnya, memegang alat pemadam api kecil untuk berjaga-jaga. Bambang berdiri di belakang, lengannya bersedekap, wajahnya masam seperti cuka basi.

"Oke, sekuens pertama: 'Fajar Menyingsing di Langit KTTS'!" seru Agnes, menekan tombol Enter dengan dramatis.

Di langit, beberapa roket meluncur ragu-ragu. Satu meledak dengan warna *pink pucat* yang menyedihkan, bukan merah menyala seperti yang didefinisikan di `fajar.css`. Dua lainnya hanya mengeluarkan desisan dan asap kelabu, seolah-olah mereka sedang mempertimbangkan kembali pilihan karir mereka sebagai kembang api. Satu lagi meluncur horizontal dan menabrak menara jam balai kota, menyebabkan jam itu berdentang tiga belas kali sebelum terdiam selamanya.

"Apa itu tadi?!" pekik Agnes. "Itu tidak ada di *script*!"

"Mungkin ada *z-index conflict* dengan menara jam?" gumam Radit sarkastis.

Agnes panik, mulai mengetik kode dengan membabi buta. `kembangapi { display: block !important; visibility: visible !important; explosion: guaranteed !important; }`

Hasilnya? Seluruh sistem KVKAT *crash*. Layar menjadi biru (ironisnya, bukan warna biru kembang api yang indah). Semua roket yang sudah siap luncur terdiam membisu.

Penonton di bawah mulai gelisah. Terdengar gumaman kekecewaan.

Saat itulah Bambang bertindak. Dengan geraman seorang veteran perang yang melihat rencananya digagalkan oleh birokrasi, dia mendorong Agnes dan Radit menjauh dari konsol. Dia merobek kabel-kabel KVKAT dari panel kontrol manual cadangan (yang untungnya tidak sempat "dimodernisasi" oleh Agnes). Dia menekan tombol merah besar berlabel "Mode Manual Darurat - HANYA GUNAKAN JIKA DUNIA AKAN KIAMAT ATAU ATASAN ANDA TERLALU BANYAK IDE ANEH".

Dan kemudian, kekacauan pun terjadi.

Roket meluncur tanpa pola. Warna bertabrakan di langit. Air mancur perak meletus bersamaan dengan ledakan raksasa berwarna ungu dan hijau limau. Ada roket yang berputar-putar seperti gasing mabuk, ada yang meledak dengan suara mirip bebek terjepit, ada yang membentuk pola wajah tersenyum sesaat sebelum lenyap. Itu adalah pertunjukan kembang api paling tidak terstruktur, paling kacau, paling tidak konsisten, dan paling spektakuler yang pernah disaksikan KTTS.

Penonton terdiam sesaat, lalu meledak dalam sorak-sorai yang lebih keras dari kembang api itu sendiri. Mereka menyukainya. Ini adalah kekacauan indah yang mereka kenal dan cintai.

## Epilog: Sebuah Kota yang Mencoba Menjadi Lebih Rapi, Tapi Gagal dengan Indah

Di tengah sorak-sorai, Agnes menatap langit dengan ekspresi bingung yang perlahan berubah menjadi pencerahan aneh. "Luar biasa," bisiknya. "Ini... ini adalah *dekonstruksi estetika piroteknik*! Sebuah meta-komentar tentang kerapuhan struktur dalam menghadapi chaos primordial! Ini bahkan lebih baik dari rencana awal!" Dia segera mencatat ide untuk presentasi evaluasi festival.

Bambang hanya menyeringai, menyalakan rokok kreteknya dengan sumbu kembang api yang masih menyala. Dia tahu dia akan mendapat masalah besok, tapi malam ini, langit adalah miliknya.

Radit, memanfaatkan momen kekacauan dan perayaan, menyelinap keluar dari gudang kontrol. Dia berlari menuju penginapannya, mengemasi tasnya secepat kilat, dan meninggalkan KTTS sebelum fajar menyingsing (yang kali ini benar-benar berwarna merah jingga, tanpa perlu kode CSS). Dia bersumpah pada dirinya sendiri, mulai hari itu, dia hanya akan menggunakan kata "stylesheet" dalam konteks yang sangat, sangat spesifik, dan sebaiknya hanya di dalam kepalanya sendiri. Karena di dunia ini, beberapa ide—seperti mencoba menata ledakan dengan logika kode—sebaiknya tetap berada di alam absurditas murni.

---
**Illustration:** "An old, grumpy pyrotechnician gleefully pushing a giant red emergency button, overriding a chaotic computer console displaying CSS-like code with error messages. Behind him, a frazzled businesswoman in a suit looks horrified, while a nerdy programmer awkwardly holds a small fire extinguisher amidst sparking wires and absurdly colorful, messy firework explosions lighting up the night sky outside a window."