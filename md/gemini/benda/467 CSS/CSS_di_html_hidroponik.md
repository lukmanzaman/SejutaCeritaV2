# Kebun Raya Gaya Lembar Cascading

## Di Mana Div Bertemu Daun

Barnaby "Bar" Klump menatap tomat di hadapannya dengan ekspresi yang biasanya diperuntukkan bagi bug kritis di malam sebelum peluncuran produk. Tomat itu, alih-alih bulat montok seperti seharusnya citra tomat di benak umat manusia pada umumnya, berbentuk kubus sempurna. Sisi-sisinya rata, sudut-sudutnya tajam 90 derajat. Seolah-olah seseorang telah mengambil gambar JPEG berkualitas rendah dari sebuah tomat, memperbesarnya hingga pikselnya terlihat, lalu mencetaknya dalam tiga dimensi menggunakan daging buah yang malang.

"Ini tidak benar," gumam Bar, mengusap pelipisnya yang mulai berdenyut. "Aku yakin sudah menerapkan `border-radius: 50%;` dengan benar pada kelas `.buah-matang`."

"Omong kosong `border-radius`!" Sebuah suara melengking memecah keheningan laboratorium yang dipenuhi dengungan lampu UV dan aroma samar pupuk cair. Dr. Alistair Finch, pendiri sekaligus Kepala Divisi Ide Gila di Verdant Webologies, meluncur mendekat dengan kursi kantornya yang dimodifikasi dengan jet pendorong kecil (yang lebih sering membuatnya menabrak pot daripada mempercepat mobilitas). "Masalahnya ada pada struktur semantik tanamanmu, Klump! HTML-nya, eh maksudku, DNA tanamannya, pasti kacau! Mungkin kau menggunakan terlalu banyak `<div>` yang tidak perlu dalam struktur percabangannya!"

Bar hanya bisa menghela napas. Verdant Webologies bukanlah perusahaan pertanian biasa. Mereka tidak menanam sayuran; mereka *mendesain*nya. Dengan HTML untuk struktur dasar (akar, batang, daun) dan CSS—Cascading Style Sheets, bahasa yang biasanya digunakan untuk mempercantik halaman web—untuk mengatur tampilan dan *perilaku* tanaman (warna buah, bentuk daun, bahkan arah tumbuh). Bar, seorang mantan desainer web yang melamar pekerjaan ini karena salah membaca iklan ("Dicari: Ahli Tata Letak Hijau Dinamis"), kini mendapati dirinya berdebat tentang properti CSS dengan sebiji tomat kubus.

## Krisis Identitas Tomat

Masalahnya, investor akan datang besok. Bukan sembarang investor, tapi sekelompok pemodal ventura yang terkenal hanya tertarik pada dua hal: potensi keuntungan triliunan rupiah dan sesuatu yang benar-benar aneh. Dr. Finch telah menjanjikan mereka demonstrasi "Selada Responsif"—selada yang daunnya akan secara otomatis menyesuaikan ukuran dan kerapatan berdasarkan intensitas cahaya sekitar, mirip seperti *media query* CSS yang membuat website tampak bagus di layar ponsel maupun desktop.

Tekanan ada pada Bar. Tomat kubusnya dianggap sebagai pertanda buruk. Brenda, mantan insinyur *backend* yang kini bertanggung jawab atas "Database Nutrisi dan Manajemen State Tanaman", terus-menerus menyalahkannya. "Kode CSS-mu pasti menyebabkan *memory leak* pada sistem distribusi nutrisi tomat, Bar," katanya tanpa mengalihkan pandangan dari laptopnya, di mana ia sedang mencoba menerapkan algoritma *sorting* pada daftar varietas cabai. "Atau mungkin kau lupa menutup *tag* `<buah>` dengan benar?"

Bar mencoba segalanya. Dia menerapkan `float: left;` pada barisan timun, berharap mereka akan tumbuh rapi berjajar. Hasilnya: semua timun tumbuh miring 45 derajat ke kiri, seolah sedang memberi hormat pada matahari terbenam. Dia mencoba `z-index: 999 !important;` pada tanaman kemangi agar lebih menonjol. Hasilnya: daun kemangi teratas menembus atap kaca rumah kaca mini, melambai-lambai di udara luar seperti bendera menyerah. Upaya terakhirnya adalah menerapkan properti `overflow: hidden;` pada tanaman paprika yang tumbuh terlalu lebat. Tanaman itu, tampaknya salah mengartikan perintah tersebut sebagai ancaman eksistensial, merespons dengan menjatuhkan semua buahnya serentak dalam sebuah rentetan letupan kecil yang menyedihkan.

"Mungkin kita butuh *framework*," usul Bar putus asa dalam rapat darurat sore itu. "Seperti Bootstrap untuk Brokoli, atau Foundation untuk Bunga Matahari?"

"Jangan konyol, Klump!" bentak Dr. Finch. "Tanaman adalah tentang keanggunan *vanilla CSS*! Murni, bersih, tanpa *bloatware*! Masalahnya pasti ada pada *specificity* selektormu!"

## Kabel Ungu Misterius

Di tengah keputusasaan, mata Bar tertuju pada sesuatu yang selama ini diabaikannya: seutas kabel *ethernet* berwarna ungu terang yang meliuk-liuk aneh dari *server* utama sistem fertigasi (penyiraman dan pemupukan otomatis) ke sebuah sudut ruangan yang gelap, terhubung ke... entah apa. Kabel itu tampak sangat tidak pada tempatnya di antara pipa PVC abu-abu dan kabel hitam standar. Warnanya ungu menyala, jenis ungu yang biasanya hanya ditemukan pada kaos band metal tahun 80-an atau minuman energi dengan efek samping yang dipertanyakan. Kadang-kadang, lampu indikator kecil di ujungnya berkedip-kedip dengan pola yang tidak menentu, seolah sedang mengirimkan pesan SOS dalam kode Morse yang hanya dipahami oleh modem dial-up kuno. Bar selalu menganggapnya sebagai salah satu dekorasi eksentrik Dr. Finch.

Besoknya, suasana tegang. Para investor, tiga sosok berpakaian necis dengan senyum kaku yang tampak dipelajari dari buku manual "Cara Berinteraksi dengan Ilmuwan Gila", sudah berdiri di depan etalase "Selada Responsif". Dr. Finch memulai presentasinya dengan antusiasme berlebihan, menjelaskan bagaimana `flexbox` digunakan untuk mengatur tata letak akar dan bagaimana transisi CSS memberikan efek *fade-in* yang mulus saat kuncup bunga mekar.

"Dan sekarang," kata Dr. Finch dengan dramatis, menekan sebuah tombol besar berwarna merah (yang sebenarnya hanya saklar lampu biasa yang dicat ulang), "saksikan keajaiban *responsive horticulture*!"

Lampu sorot diarahkan ke barisan selada. Untuk sesaat, tidak terjadi apa-apa. Kemudian, sesuatu yang jauh lebih spektakuler daripada sekadar penyesuaian ukuran daun dimulai.

Daun selada terdekat mulai berkedip-kedip antara hijau terang dan magenta neon, seolah terjebak dalam *loop* `:hover` yang tak berkesudahan. Tanaman tomat di sebelahnya, termasuk si kubus malang, tiba-tiba meregang secara vertikal hingga tingginya mencapai langit-langit, properti `height: 100vh;` tampaknya diterapkan secara paksa. Tanaman timun yang sudah miring ke kiri kini mulai berputar pelan, seolah seseorang menambahkan `animation: spin 3s linear infinite;`.

Kekacauan total. Warna-warna surealis meledak di seluruh lab. Beberapa daun bahkan mulai menampilkan pesan teks buram yang dicetak oleh sistem nutrisi presisi tinggi: "Error 404: Chlorophyll Not Found", "Unexpected token '}' in photosynthesis.js", dan yang paling mengkhawatirkan, "Syntax Error: Root element is missing".

Di tengah kepanikan itu, pikiran Bar melompat mundur beberapa jam. Dia ingat melihat Brenda di sudut ruangan tadi pagi, di dekat ujung kabel ungu misterius itu, mengetik dengan panik di laptopnya sambil bergumam, "Sialan, kenapa *gradient* latar belakang portofolioku jadi aneh begini setelah *update* terakhir?"

*Kabel ungu itu!* Kesadaran menghantam Bar seperti *force push* di Git. Kabel itu tidak terhubung ke entah apa. Itu terhubung ke laptop Brenda! Dan server fertigasi utama, entah bagaimana, telah salah dikonfigurasi untuk menerima *input styling* langsung dari... portofolio online Brenda! Setiap kali Brenda iseng mengubah CSS di situs pribadinya, perubahan itu secara tidak sengaja diterapkan pada seluruh ekosistem tanaman di Verdant Webologies! Kekacauan saat ini adalah hasil dari Brenda yang baru saja mencoba menerapkan tema *cyberpunk glitch art* baru ke halaman "Tentang Saya"-nya.

## Investor Menyukai Bug

Bar baru saja akan berteriak ketika investor utama, seorang wanita dengan tatapan mata setajam laser, melangkah maju. "Luar biasa!" serunya, matanya berbinar melihat selada magenta yang berkedip-kedip. "Ini... ini bukan pertanian. Ini adalah instalasi seni bio-digital generatif! Sebuah komentar pedas tentang hubungan simbiosis antara alam dan kode dalam masyarakat pasca-digital kita!"

Dua investor lainnya mengangguk setuju. "Brilian! Liar! Kami belum pernah melihat yang seperti ini!"

Dr. Finch, yang awalnya pucat pasi, langsung menangkap peluang itu. "Tentu saja!" katanya, membusungkan dada. "Anda pikir kami hanya menanam sayuran? Itu terlalu biasa! Verdant Webologies selalu tentang mendobrak batas, menciptakan dialog antara silikon dan selulosa! Ini adalah visi kami: Hortikultura Generatif Berbasis Kode!"

Investor langsung mengeluarkan buku cek. Mereka tidak lagi tertarik pada selada responsif, tapi mereka sangat ingin mendanai "Divisi Seni Tanaman Generatif" yang baru saja diciptakan Dr. Finch secara spontan.

## Karir Baru yang Tidak Diharapkan

Dalam sekejap, Bar dibebaskan dari segala tuduhan. Brenda, sang penyebab kekacauan tanpa sengaja, dipromosikan menjadi Kepala Divisi Seni Tanaman Generatif. Pekerjaan barunya adalah terus-menerus mengunggah kode CSS yang rusak dan aneh ke portofolionya untuk menghasilkan "karya seni" tanaman baru.

Bar kembali ke mejanya, menatap tomat kubus yang kini tampak sedikit... artistik? Mungkin ini tidak terlalu buruk. Setidaknya, *alignment*-nya sempurna. Dia menghela napas. Pekerjaannya kini berubah dari mencoba membuat tanaman patuh pada CSS menjadi sengaja merusaknya dengan cara yang paling estetis. Setidaknya, ini lebih menarik daripada memperbaiki *bug cross-browser* untuk klien yang tidak tahu apa yang mereka inginkan. Mungkin.

---
**Illustration:** "A surreal, cartoonish laboratory where plants are behaving erratically based on CSS code. A bright magenta lettuce flashes like a broken neon sign, unnaturally tall tomato plants with cubic fruits stretch to the ceiling, and cucumbers spin slowly. A panicked web designer (Bar) stares wide-eyed at the chaos, while an eccentric scientist (Dr. Finch) enthusiastically gestures towards the bizarre plants, presenting them to three impressed but stiff-looking investors in suits. A conspicuously bright purple ethernet cable snakes across the floor, plugged into a laptop displaying glitchy CSS code."