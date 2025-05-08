# Perang Tombol dan Pembatas Kotak

## Gejala Awal Ketidakstabilan Digital

Wawan Sumirat menatap layar monitornya dengan ekspresi yang biasanya hanya terlihat pada orang yang baru saja menyadari kaus kakinya dipakai terbalik sepanjang hari, tapi kali ini menyangkut sesuatu yang jauh lebih fundamental dalam tatanan alam semesta digitalnya: sebuah `<div>` yang menolak patuh. Bukan sembarang `<div>`, tapi `<div>` yang seharusnya membungkus replika digital Kalkulator Kalkulus Prime Mk. IV, sebuah artefak plastik murahan berwarna krem pudar yang bertengger angkuh di meja Pak Basuki, sang manajer proyek.

Perusahaan tempat Wawan mengabdikan sebagian besar jam produktifnya, PT Nusantara Sentosa Makmur Jaya Abadi Sentausa (sering disingkat menjadi Nusamakmurjasen untuk efisiensi napas), sedang dalam gelombang transformasi digital. Atau setidaknya, begitulah yang tertulis di memo bersampul warna pastel optimis yang diedarkan dua bulan lalu. Implementasi pertamanya adalah digitalisasi semua alat tulis kantor, dimulai dari kalkulator. Mengapa? Tak seorang pun tahu pasti, tapi rumor menyebutkan ini adalah ide brilian Pak Basuki setelah menonton seminar motivasi online bertajuk "Sinergi Bit dan Atom Menuju Profitabilitas Kuantum".

Tugas Wawan: membuat kalkulator online yang *identik* secara fungsi dan tampilan dengan Kalkulus Prime Mk. IV. Masalahnya, Kalkulus Prime Mk. IV ini bukan kalkulator biasa. Selain tombol angka standar, operasi dasar, dan tombol memori yang tak seorang pun pernah gunakan, ia memiliki satu tombol ekstra misterius berlabel "Mungkin". Pak Basuki bersikeras tombol ini *harus* ada di versi digital.

"Itu kunci diferensiasi kita, Wan!" seru Pak Basuki tempo hari, sambil menepuk-nepuk Kalkulus Prime Mk. IV seolah itu adalah hewan peliharaan kesayangan yang baru memenangkan kontes. "Tombol 'Mungkin' ini memberikan dimensi ketidakpastian strategis dalam perhitungan. Bayangkan potensi penggunaannya saat rapat anggaran!"

Wawan, yang lebih percaya pada kepastian `float: left;` dan `margin: auto;`, hanya bisa mengangguk pasrah. Menerjemahkan "ketidakpastian strategis" menjadi kode JavaScript sudah cukup membingungkan, tapi masalah sebenarnya terletak pada CSS. Setiap kali Wawan mencoba menata elemen-elemen kalkulator digitalnya—memastikan `padding` antar tombol sesuai, `border-radius` sudutnya meniru lekukan plastik murahan itu, dan warna kremnya memiliki tingkat kepudaran yang tepat—hal-hal aneh mulai terjadi di bagian lain intranet perusahaan.

Pagi ini, misalnya, setelah menambahkan properti `box-shadow` yang halus pada tombol angka 7, Wawan mendapati bahwa seluruh bagan organisasi di halaman "Tentang Kami" tiba-tiba miring 15 derajat ke kiri. Kemarin, upayanya menyetel `line-height` pada layar LCD digital kalkulator mengakibatkan semua judul berita di portal internal berubah menjadi font Comic Sans berwarna pink cerah. Yang paling mengganggu, percobaan menerapkan `z-index` pada tombol "Mungkin" agar tampak sedikit menonjol entah bagaimana membuat menu navigasi utama situs berubah format menjadi puisi Haiku tentang kesepian server di malam hari.

"Ini bukan sekadar *bug* CSS biasa," gumam Wawan, menyeruput kopi paginya yang sudah dingin. "Ini seperti... pemberontakan *stylesheet*."

## Investigasi di Hutan Belantara Kode

Wawan memutuskan untuk melakukan penyelaman mendalam ke dalam kode sumber intranet Nusamakmurjasen. Ini adalah tugas yang sebanding dengan arkeologi di situs pembuangan limbah berbahaya. Sistem ini merupakan tambal sulam dari berbagai teknologi, dibangun oleh generasi programmer yang datang dan pergi, masing-masing meninggalkan jejak gaya pengkodean unik mereka seperti grafiti di dinding toilet stasiun.

Ia membuka file `global_styles.css`, sebuah dokumen raksasa yang panjangnya bisa menyaingi novel epik fantasi. Komentarnya saja sudah cukup untuk membuat pusing. Ada komentar dalam bahasa Inggris, Indonesia, Jawa halus, beberapa baris kode biner yang tampak seperti lelucon internal, dan bahkan kutipan filsafat Stoikisme yang entah bagaimana menghubungkan konsep `display: flex;` dengan penerimaan takdir.

```css
/* === BAGIAN TOMBOL GLOBAL === */
/* Mohon jangan ubah apapun di sini kecuali Anda tahu apa yang Anda lakukan. */
/* Dan jujur saja, kemungkinan besar Anda tidak tahu. Saya sendiri sudah lupa. - Budi, 2018 */
.tombol-utama {
  background-color: #4a90e2; /* Warna biru korporat standar, dipilih setelah perdebatan 3 bulan */
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px; /* Sedikit melengkung, seperti senyum terpaksa saat rapat Senin pagi */
  cursor: pointer;
  /* transition: background-color 0.3s ease; */ /* Dinonaktifkan, menyebabkan logo berputar saat bulan purnama - Entah kenapa */
}

/* Variabel ini mungkin penting, mungkin juga tidak. Semoga beruntung. */
:root {
  --warna-latar-utama: #f8f8f8;
  --warna-teks-paragraf: #333;
  --jarak-antar-elemen-universal: 15px; /* Nilai ini didapat dari rata-rata tinggi badan tim IT dibagi Pi */
  --kecepatan-animasi-halus: 0.2s; /* Jika terlalu cepat, server suka bersin */
  --faktor-kegilaan-css: 1; /* JANGAN DIUBAH DI ATAS 1. PERNAH DICOBA. HASILNYA TIDAK INDAH. */
}

/* Entah kenapa ini mempengaruhi menu navigasi. Biarkan saja. Jangan tanya. */
body.tema-gelap .sidebar > ul > li:nth-child(odd) {
  font-family: 'Times New Roman', serif; /* Klasik dan berwibawa, seperti kakek yang suka bercerita bohong */
  font-style: italic;
}

/* INI PENTING SEKALI!!! JANGAN HAPUS!!! */
/* Mengatur agar semua elemen <p> di dalam <footer> sedikit melayang ke kanan saat cuaca mendung */
/* Implementasi masih eksperimental. Mungkin perlu sensor cuaca. - Anita, 2021 (Minggu terakhir sebelum resign) */
@media (prefers-reduced-motion: no-preference) {
  footer p {
    /* transform: translateX(2px) skewX(-3deg); */ /* Komentari dulu, kemarin bikin jadwal meeting jadi mundur sehari */
  }
}

/* Khusus untuk kalkulator online baru - Wawan, Hari ini */
/* Semoga berhasil, Nak. Dunia CSS itu kejam. */
#kalkulator-digital-prime-mk4 .tombol {
  /* Style tombol kalkulator di sini */
  /* PERHATIAN: Mengubah ini mungkin akan mengubah warna dasi CEO di foto profilnya */
}

#kalkulator-digital-prime-mk4 .tombol#tombol-mungkin {
  background-color: orange !important; /* HARUS ORANYE KATA PAK BASUKI. SEPERTI SENJA KATANYA. */
  font-weight: bold;
  /* box-shadow: 3px 3px 5px rgba(0,0,0,0.3); */ /* Ini yang bikin bagan org miring? Coba lagi nanti */
  /* z-index: 10; */ /* Ini yang bikin menu jadi Haiku? Misterius. */
}
```

Wawan menghela napas panjang. Kode ini seperti peta harta karun yang digambar oleh bajak laut mabuk di atas serbet bekas. Ada begitu banyak aturan `!important`, selektor yang terlalu spesifik, dan komentar pasif-agresif yang membuat pelacakan sumber masalah menjadi mimpi buruk. Setiap perubahan kecil pada CSS kalkulatornya sepertinya memicu efek domino yang tak terduga di seluruh sistem, seperti menarik satu benang dari sweter rajutan nenek yang ternyata terhubung ke sistem rudal nuklir negara tetangga.

"Mungkin masalahnya bukan di CSS-ku," pikir Wawan. "Mungkin masalahnya... di segalanya?"

## Audiensi dengan Otoritas Tertinggi Absurditas

Menyadari bahwa menyentuh `global_styles.css` tanpa izin adalah tindakan yang berpotensi memicu kiamat digital skala kecil, Wawan memutuskan untuk menempuh jalur birokrasi. Ia perlu izin dari Departemen Teknologi Absurditas Terapan (TAT), sebuah entitas misterius yang dipimpin oleh Bu Retno.

Kantor TAT terletak di lantai basement gedung, di ujung koridor remang-remang yang jarang dilalui orang. Pintunya tidak memiliki gagang, hanya slot kecil untuk memasukkan formulir permintaan (Formulir TAT-001/Rev.Omega, setebal 500 halaman, harus diisi rangkap tujuh menggunakan tinta dari cumi-cumi jenis tertentu).

Setelah berhasil memasukkan formulir (proses yang melibatkan melipatnya menjadi origami bangau yang rumit), Wawan dipersilakan masuk oleh seorang staf bisu yang berkomunikasi hanya melalui kedipan mata dan gerakan alis yang ambigu. Ruangan Bu Retno lebih mirip kuil daripada kantor. Dindingnya dipenuhi diagram astrologi yang dihubungkan dengan kabel jaringan, sebuah bola kristal besar berkedip-kedip menampilkan kode hex acak, dan di tengah ruangan, Bu Retno duduk bersila di atas tumpukan *hard drive* bekas, merapalkan mantra yang terdengar seperti campuran bahasa pemrograman kuno dan resep masakan Padang.

"Ah, Wawan Sumirat," kata Bu Retno tanpa membuka mata, suaranya menggema seolah berasal dari dalam sumur tua. "Aku merasakan gangguan dalam aliran *cascade*."

"I-iya, Bu," gagap Wawan. "Saya hanya mencoba menata ulang `<div>` untuk kalkulator baru, tapi sepertinya memicu efek samping aneh pada `global_styles.css`."

Bu Retno membuka matanya. Pupilnya berputar-putar seperti logo *loading* yang tak berkesudahan. "Kalkulator... dengan tombol 'Mungkin'? Ah, artefak pilihan. Energinya kuat, mengganggu keseimbangan *specificity*."

"Jadi, Bu, bagaimana cara mengatasinya? Apakah saya boleh membuat *stylesheet* terpisah khusus untuk kalkulator?"

Bu Retno mengambil secangkir teh dari ampas kopi di sampingnya, meniupnya perlahan. Pola ampasnya tampak membentuk diagram Venn yang rumit. "Bintang-bintang sejajar tidak mendukung perubahan struktur *stylesheet* minggu ini," katanya datar. "Ramalan cuaca besok juga menunjukkan adanya potensi konflik `!important` di kuadran barat daya kode."

Wawan merasa kepalanya mulai pening. "Jadi... saya tidak boleh mengubah apa pun?"

"Tidak juga," Bu Retno menyesap tehnya. "Algoritma nasib menyarankan pendekatan yang lebih... holistik. Apakah kau sudah mempertimbangkan dampak *feng shui* posisi server terhadap *rendering* peramban?"

"Saya... belum, Bu."

"Atau pengaruh medan magnet Kalkulus Prime Mk. IV itu sendiri terhadap gelombang Wi-Fi kantor?"

"Saya rasa tidak ada hubungannya, Bu. Itu kan kalkulator plastik biasa."

Bu Retno tersenyum tipis, senyum seseorang yang tahu lebih banyak tentang lapisan terdalam kode HTML daripada yang seharusnya diketahui manusia waras. "Di dunia digital, Wawan, tidak ada yang 'biasa'. Semua terhubung. Setiap `<span>`, setiap `margin`, setiap tombol plastik murahan. Pergilah. Meditasi pada sifat `inheritance` CSS. Jawabannya mungkin tersembunyi di tempat yang paling tidak kau duga."

Wawan keluar dari kantor TAT dengan perasaan lebih bingung dari sebelumnya. Satu-satunya hal yang jelas adalah Bu Retno dan departemennya adalah perwujudan sempurna dari "The Invisible Hand" yang mengatur kekacauan ini, sebuah kekuatan birokrasi absurd yang keputusannya lebih didasarkan pada ramalan daripada logika pemrograman.

## Momen Pencerahan di Antara Bungkus Nasi Uduk

Kembali ke kubikelnya yang suram, Wawan menatap Kalkulator Kalkulus Prime Mk. IV yang fotonya terpampang di layar sebagai referensi desain. Ia memperbesar gambar tombol "Mungkin" yang berwarna oranye menyolok itu. Di sebelahnya, tergeletak bungkus nasi uduknya dari makan siang, terbuat dari aluminium foil yang mengkilap.

Tiba-tiba, ucapan Bu Retno berdengung di telinganya: *"pengaruh medan magnet Kalkulus Prime Mk. IV itu sendiri terhadap gelombang Wi-Fi kantor?"*

Itu konyol. Benar-benar tidak masuk akal. Kalkulator mainan murahan tidak mungkin memancarkan medan magnet yang cukup kuat untuk mengganggu sinyal Wi-Fi dan secara acak memodifikasi CSS di server. Itu melanggar hukum fisika, logika, dan kewarasan dasar.

Namun, di Nusamakmurjasen, hukum kewarasan seringkali hanya dianggap sebagai saran.

Wawan teringat sesuatu. Pak Basuki sering terlihat iseng menekan-nekan tombol Kalkulus Prime Mk. IV saat sedang berpikir atau bosan dalam rapat. Terutama tombol "Mungkin". Ia melakukannya hampir tanpa sadar.

"Jangan-jangan..." Wawan merasakan sebuah ide gila mulai terbentuk. Ide yang begitu absurd sehingga mungkin saja benar di lingkungan ini.

Ia berjalan ke meja Pak Basuki saat sang manajer sedang keluar untuk "sesi *brainstorming* sinergis" (yang biasanya berarti tidur siang di mobil). Dengan hati-hati, Wawan mengambil Kalkulus Prime Mk. IV. Benda itu terasa ringan dan murahan di tangannya. Ia membaliknya. Di bagian belakang, ada stiker kecil dengan tulisan dalam huruf cetak mikro:

**Kalkulus Prime Mk. IV - Spesifikasi Teknis (Ringkasan):**
*   Sumber Daya: 1x Baterai Kancing LR44 (tidak termasuk)
*   Layar: LCD 8 digit (tujuh segmen)
*   Fitur Tambahan: Tombol "Mungkin" (Peringatan: Dapat menyebabkan interferensi nirkabel minor pada frekuensi 2.4GHz dalam radius 5 meter saat ditekan berulang kali. Efek samping termasuk perubahan warna latar website acak, rotasi logo tak terduga, dan generasi puisi Haiku spontan pada elemen navigasi. Lihat manual lengkap dalam Bahasa Esperanto buatan mesin untuk detail—jika Anda bisa menemukannya).
*   Peringatan Alergi: Diproduksi di fasilitas yang juga memproses kacang.

Wawan ternganga. Itu dia. Tersembunyi di depan mata, di stiker belakang kalkulator murahan yang dianggap semua orang tidak lebih dari pajangan meja konyol. Fitur "interferensi nirkabel acak" itu nyata. Setiap kali Pak Basuki menekan tombol "Mungkin", kalkulator itu mengirimkan semacam sinyal sampah ke jaringan Wi-Fi, yang entah bagaimana oleh sistem warisan Nusamakmurjasen yang aneh diterjemahkan sebagai perintah untuk memodifikasi `global_styles.css` secara acak.

Solusinya bukanlah kode CSS yang rumit atau perizinan birokrasi yang menyiksa. Solusinya jauh lebih sederhana, lebih absurd.

Wawan kembali ke mejanya, mengambil bungkus nasi uduk aluminium foilnya. Dengan gerakan cepat, ia membungkus Kalkulus Prime Mk. IV dengan rapat menggunakan aluminium foil tersebut, menciptakan sangkar Faraday darurat yang paling tidak elegan di dunia.

Kemudian, ia kembali ke komputernya, membuka editor kodenya, dan dengan gemetar menambahkan kembali properti `box-shadow` pada tombol angka 7. Ia menekan F5 untuk me-refresh halaman intranet.

Ia memeriksa bagan organisasi. Tetap tegak lurus.
Ia memeriksa portal berita internal. Judulnya tetap menggunakan font standar, tidak ada Comic Sans pink.
Ia memeriksa menu navigasi utama. Tetap daftar link biasa, tidak ada Haiku tentang server.

Berhasil. Solusinya adalah aluminium foil.

## Resolusi dan Refleksi yang Sedikit Miring

Wawan melaporkan temuannya kepada Pak Basuki (minus bagian membungkus kalkulator dengan foil bekas nasi uduk). Ia hanya mengatakan bahwa ia berhasil "mengisolasi anomali interferensi elektromagnetik minor yang berasal dari perangkat keras non-standar di sekitar unit kerja".

Pak Basuki manggut-manggut, tampak terkesan. "Ah, interferensi elektromagnetik! Tentu saja! Seharusnya aku sudah menduganya. Itu pasti karena sinergi kuantum antara plastik ABS dan gelombang mikro kosmik latar belakang. Bagus, Wan! Teruslah berpikir *out-of-the-box* seperti itu!"

Pak Basuki tidak terlalu peduli kalkulator fisiknya kini terbungkus aluminium foil. "Lebih futuristik!" katanya riang. "Seperti sesuatu dari film fiksi ilmiah anggaran rendah!"

Tombol "Mungkin" di versi digital akhirnya diimplementasikan. Fungsinya? Setiap kali ditekan, ia akan menampilkan angka acak antara 0 dan 1, disertai kutipan motivasi absurd yang diambil dari komentar-komentar di `global_styles.css`. Pak Basuki menyukainya.

Wawan Sumirat, sang programmer junior, belajar pelajaran berharga hari itu. Bahwa di dunia teknologi korporat yang aneh, solusi paling elegan seringkali bukanlah kode yang bersih atau algoritma yang canggih, tetapi kadang-kadang hanyalah selembar aluminium foil bekas. Dan bahwa *cascade* dalam CSS bisa jadi lebih misterius dan tak terduga daripada ramalan Bu Retno. Ia juga memastikan untuk selalu menyimpan persediaan aluminium foil di lacinya, untuk berjaga-jaga jika ada perangkat keras lain yang mulai memancarkan puisi Haiku ke jaringan. Hidup di Nusamakmurjasen memang penuh kejutan.

---
**Illustration:** "A slightly frazzled young Indonesian programmer (Wawan) nervously holding a cheap, beige plastic calculator (Kalkulus Prime Mk. IV) tightly wrapped in crinkled aluminum foil, presenting it to his clueless, overly enthusiastic middle-aged boss (Pak Basuki) in a bland office cubicle setting. In the background, a computer monitor displays a wildly chaotic website with tilted organizational charts, Comic Sans fonts, and navigation menus written in Haiku. The overall style should be humorous, slightly absurd, and reminiscent of bureaucratic satire."