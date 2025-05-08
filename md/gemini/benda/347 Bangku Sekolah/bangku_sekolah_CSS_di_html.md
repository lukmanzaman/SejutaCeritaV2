# Kode Etik Furnitur Sekolah Menengah

## Perihal Ketidakstabilan Properti Visual Objek Pendidikan

Semua bermula pada hari Selasa yang sama sekali tidak istimewa, kecuali kenyataan bahwa bangku sekolah Budi Santoso memutuskan untuk mengadopsi perilaku yang lebih cocok untuk elemen halaman web daripada benda padat yang dirancang untuk menopang buku dan siku yang lelah. Budi, seorang siswa kelas dua SMA Harapan Bangsa Jaya Sentosa (nama yang dipilih oleh komite yang jelas dibayar per kata), adalah individu yang cukup normal, dalam artian ia cenderung menghirup oksigen dan sesekali lupa di mana ia meletakkan kunci motornya. Ia sama sekali tidak siap menghadapi krisis properti CSS yang menimpa perabot sekolahnya.

Insiden pertama terjadi saat pelajaran Matematika Lanjutan, sebuah mata pelajaran yang dikenal mampu membuat otak paling encer pun terasa seperti bubur sumsum basi. Pak Darmo, guru Matematika yang antusiasmenya terhadap kalkulus hanya bisa disaingi oleh koleksi perangko bergambar jamur langka miliknya, sedang menjelaskan tentang integral lipat tiga. Budi, seperti biasa, berusaha keras untuk terlihat memperhatikan, sebuah seni yang ia kuasai dengan baik. Ia mencondongkan tubuhnya ke depan, menyandarkan sikunya di atas permukaan bangku kayu laminasi berwarna coklat kusam itu.

Tepat saat sikunya menyentuh permukaan, bangku itu berubah warna. Bukan perubahan halus seperti kayu yang memudar karena sinar matahari. Tidak. Bangku itu berubah menjadi warna *magenta* cerah (#FF00FF, jika Anda penasaran), begitu menyilaukan hingga Pak Darmo berhenti di tengah penjelasan tentang batas integral dan menyipitkan mata.

"Budi," kata Pak Darmo, nadanya datar seperti grafik fungsi konstan, "Apakah bangkumu... baik-baik saja?"

Budi menarik sikunya dengan cepat. Bangku itu kembali ke warna coklat kusamnya yang familiar. Ia mencoba lagi, menyentuhkan ujung jarinya. *Magenta!* Ia mengangkat jarinya. Coklat.

"Sepertinya... ada efek `:hover`, Pak," gumam Budi, sebuah istilah yang ia pungut dari kursus kilat Desain Web gratis yang ia ikuti akhir pekan lalu karena dijanjikan sertifikat dan camilan gratis (yang ternyata hanya keripik singkong).

Pak Darmo mengernyit. "Efek apa? Apakah itu bagian dari kurikulum tersembunyi yang tidak saya ketahui?"

Situasi ini, tentu saja, dengan cepat meningkat dari 'aneh' menjadi 'membutuhkan intervensi kepala sekolah'.

## Debugging Dunia Nyata dan Kopi Tumpah

Ibu Ratna, Kepala Sekolah SMA Harapan Bangsa Jaya Sentosa, adalah seorang wanita yang memancarkan aura efisiensi baja dan kesabaran yang hampir habis. Beliau telah menangani siswa yang mencoba menerbangkan drone di aula, insiden hamster laboratorium yang membentuk serikat pekerja, dan keluhan tentang kualitas sinyal Wi-Fi di toilet lantai tiga. Tapi bangku yang merespons *pseudo-class* CSS adalah hal baru.

"Jadi," kata Ibu Ratna, menatap bangku Budi yang kini diletakkan di tengah ruangannya seperti artefak alien, "Kau bilang benda ini... berganti warna saat disentuh?"

"Dan tidak hanya itu, Bu," tambah Budi, merasa sedikit seperti teknisi yang dipanggil untuk memperbaiki printer yang kerasukan. "Tadi pagi, waktu saya coba taruh tas di atasnya, ukurannya tiba-tiba membesar. `padding`-nya jadi aneh, Bu. Tas saya sampai mental."

Ibu Ratna memijat pelipisnya. "Padding?"

"Ruang kosong di sekitar konten, Bu," jelas Budi. "Sepertinya bangku ini menganggap tas saya sebagai 'konten' dan memberikan ruang ekstra di sekelilingnya."

Untuk mendemonstrasikan, Budi dengan hati-hati meletakkan buku paket Fisika di atas bangku. Seketika, dimensi bangku itu tampak... mengembang. Bukan secara fisik membesar seperti balon, tetapi lebih seperti ilusi optik yang membingungkan. Ruang di sekitarnya tampak melengkung, dan buku itu terlihat lebih kecil di tengah permukaan yang terasa lebih luas, meski ukurannya tetap sama.

"Baiklah," kata Ibu Ratna, mengambil keputusan. "Kita panggil Pak Herman."

Pak Herman adalah guru Fisika merangkap Teknisi IT sekolah. Ia adalah tipe orang yang percaya bahwa setiap fenomena di alam semesta, betapapun anehnya, dapat dijelaskan dengan persamaan yang elegan atau, paling tidak, dengan me-reboot sesuatu. Ia mendekati bangku itu dengan tatapan seorang ahli bedah yang akan mengoperasi pasien yang sangat menarik (dan mungkin sedikit meledak).

"Menarik," gumam Pak Herman setelah setengah jam mengamati, mengukur, dan sesekali mengetuk bangku itu dengan pena. "Perilakunya konsisten dengan penerapan *style rules* tertentu. Observasi awal menunjukkan adanya *specificity conflict* antara gaya inheren material kayu dan... sesuatu yang lain." Ia mengeluarkan sebuah alat kecil yang tampak seperti gabungan antara pengukur medan elektromagnetik dan pembuka kaleng. "Ada anomali sinyal nirkabel di sekitar sini. Sangat lokal. Sangat... spesifik."

Ia menunjuk noda kopi samar di sudut bangku, hasil kecerobohan Budi minggu lalu. "Noda ini," katanya, mendekatkan alatnya, "Secara kebetulan, memiliki nilai warna heksadesimal yang sangat dekat dengan `#C4A484`, warna standar untuk elemen `<desk>` yang tidak ditentukan gayanya dalam beberapa *framework* obskur yang saya baca di forum kemarin."

"Jadi... kopi saya menyebabkan ini?" tanya Budi, ngeri membayangkan konsekuensi kafein pada furnitur.

"Tidak secara langsung," jawab Pak Herman. "Lebih seperti... *trigger*. Mungkin noda itu bertindak sebagai semacam *selector* ID yang unik. `id='noda-kopi-budi'`? Sinyal aneh ini sepertinya mengirimkan perintah gaya, dan bangku ini, entah bagaimana, menerjemahkannya." Ia menatap tajam ke arah router Wi-Fi sekolah yang berkedip-kedip di sudut ruangan, sebuah perangkat tua bernama "Project Chimera" yang terkenal sering bertingkah aneh. "Atau mungkin... bangku ini sendiri yang menjadi *access point*."

## Resolusi dan Properti `Display: None;`

Teori Pak Herman, meskipun terdengar gila, adalah satu-satunya penjelasan yang mereka miliki. Investigasi lebih lanjut pada "Project Chimera" mengungkapkan adanya *firmware update* yang gagal total seminggu sebelumnya, yang secara tidak sengaja membuat router itu menyiarkan paket data acak yang menyerupai sintaks CSS ke frekuensi yang tidak biasa. Entah bagaimana, struktur molekul unik dari bangku spesifik Budi (mungkin karena pernah tersambar petir kecil saat proses pengeringan kayu, siapa tahu?) membuatnya rentan terhadap interpretasi sinyal ini. Noda kopi itu memang bertindak sebagai *selector* yang tidak disengaja.

Solusinya, secara mengejutkan, datang dari Budi sendiri. Saat Pak Herman dan Ibu Ratna berdebat tentang apakah lebih baik memformat ulang router atau membungkus bangku itu dengan aluminium foil, Budi, yang bosan, iseng mengetik sesuatu di laptopnya yang terhubung ke jaringan sekolah. Ia sedang mencoba menyelesaikan tugas desain webnya.

Tiba-tiba, bangku itu menghilang. Lenyap begitu saja.

"Astaga!" seru Ibu Ratna. "Kemana perginya?"

Pak Herman memeriksa alatnya. "Sinyalnya berhenti. Tidak ada lagi anomali."

Budi menatap layar laptopnya, lalu ke ruang kosong tempat bangkunya tadi berada. Wajahnya pucat. "Eh... Bu, Pak... Saya rasa saya tidak sengaja mengetik `{ #noda-kopi-budi { display: none !important; } }` di *stylesheet* global sekolah."

Ada keheningan panjang.

"Yah," kata Pak Herman akhirnya, "Setidaknya kita tahu sekarang *specificity* perintah Budi lebih tinggi dari sinyal router. Dan properti `!important` memang sangat kuat."

Bangku itu tidak pernah muncul kembali. Budi harus menggunakan bangku lipat selama sisa tahun ajaran. Ia lulus kursus desain webnya, tetapi selalu merasa sedikit gugup setiap kali melihat properti `display: none;`. Ia belajar satu hal penting: di dunia yang semakin terhubung, terkadang batas antara kode dan kenyataan bisa menjadi sangat, sangat tipis. Dan kopi bisa lebih berbahaya dari yang Anda kira.

---
**Illustration:** "A frantic high school student (Budi) staring in horror at an empty space where his school desk used to be, while a baffled principal (Ibu Ratna) and a scientist-looking teacher (Pak Herman) holding a weird gadget look on. In the background, a Wi-Fi router labeled 'Project Chimera' sparks erratically. The style should be quirky and cartoonish, capturing the Douglas Adams-esque absurdity."