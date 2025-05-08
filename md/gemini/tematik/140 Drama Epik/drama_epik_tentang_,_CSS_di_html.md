# Ketika Kaskade Berujung Petaka

## Kedatangan Seorang Pejuang Kode yang Belum Tahu Apa-apa

Jatmiko Purnomo, seorang pemuda dengan antusiasme yang melampaui pemahamannya tentang box model CSS, melangkah memasuki lobi PT Selaras Sandang Pangan Papan Digital Nusantara (PT SSPPDN) untuk pertama kalinya. Perusahaan ini, yang namanya terdengar seperti hasil rapat komite yang terlalu banyak minum kopi luwak oplosan, mengklaim sebagai pemimpin pasar dalam "solusi sinergis holistik berbasis kearifan lokal", sebuah deskripsi yang sama jelasnya dengan instruksi manual perakitan furnitur Swedia yang diterjemahkan bolak-balik melalui lima bahasa berbeda.

Kantor divisi digital terletak di lantai tujuh setengah, sebuah anomali arsitektural yang hanya bisa dijelaskan oleh pemborong yang mungkin keliru membaca denah sambil menonton sinetron. Udara di dalamnya terasa pengap, sarat aroma campuran antara kabel terbakar samar, pengharum ruangan aroma melati sintetis, dan keputusasaan laten. Di sinilah Jatmiko akan memulai karirnya sebagai Junior Frontend Developer, sebuah jabatan yang terdengar cukup bergengsi jika Anda tidak tahu bahwa tugas utamanya adalah memastikan tombol "Beli Sekarang" tidak berwarna hijau tai kuda.

Dia disambut oleh Mbak Sri Rejeki, sekretaris divisi yang memiliki kemampuan unik untuk mengetahui segala sesuatu tentang semua orang, biasanya sebelum orang itu sendiri menyadarinya. "Selamat datang, Dik Jatmiko," sapanya dengan senyum yang menyimpan lebih banyak lapisan daripada nested div paling rumit. "Meja Anda di sana, di zona demiliterisasi antara Blok Ratna dan Sektor Didit."

"Zona demiliterisasi?" tanya Jatmiko, alisnya terangkat.

"Oh, istilah lokal saja," jawab Mbak Sri sambil mengedip. "Anggap saja seperti perbatasan Korea, tapi dengan lebih banyak perdebatan tentang penggunaan rem versus em."

## Perang Dingin Gaya Lembar Riwayat Hidup

Tidak butuh waktu lama bagi Jatmiko untuk memahami maksud Mbak Sri. Divisi digital PT SSPPDN ternyata adalah medan pertempuran sengit antara dua kubu ideologis yang bersaing ketat dalam seni membuat website perusahaan tampak... ada.

Di satu sudut, bercokol Bu Ratna 'Ratu Inline' Wulandari, seorang wanita paruh baya dengan kacamata tebal dan keyakinan teguh bahwa satu-satunya cara terhormat untuk menata gaya elemen HTML adalah dengan menjejalkan semuanya langsung ke dalam atribut style. Baginya, file CSS eksternal adalah bentuk kemalasan intelektual dan pengkhianatan terhadap prinsip "apa yang kau lihat itulah yang kau ketik". Setiap kali dia menemukan <div> tanpa gaya inline, dia akan mendecakkan lidah seolah baru saja melihat seseorang makan bubur diaduk.

Di sudut lain, berdiri gagah (atau setidaknya, duduk dengan punggung agak bungkuk) Pak Didit 'Sang Selektor' Wijaya. Pak Didit adalah penganut aliran CSS eksternal yang puritan. Baginya, specificity adalah kitab suci, inheritance adalah hukum alam semesta, dan penggunaan !important adalah dosa kardinal yang setara dengan mencampur rendang dengan saus tomat. Dia mampu menghabiskan tiga jam rapat hanya untuk memperdebatkan apakah selector .produk-unggulan .deskripsi p lebih elegan daripada .konten-utama section[data-tipe='unggulan'] p.

Ketegangan antara keduanya begitu kental hingga bisa dipotong dengan wireframe. Mereka berkomunikasi nyaris secara eksklusif melalui komentar sarkastik di commit Git ("Menambahkan !important di sini. Demi kebaikan user, tentu saja." - Bu Ratna) atau sindiran pasif-agresif di pantry ("Ah, kopi tanpa ampas. Seperti CSS tanpa inline style, bersih tapi kurang greget." - Pak Didit).

Jatmiko, yang malang, ditempatkan tepat di garis bidik. Setiap kali dia menulis baris CSS, dia merasa seperti sedang menavigasi ladang ranjau. Menggunakan inline style akan mengundang tatapan tajam dari Pak Didit. Menggunakan CSS eksternal akan membuatnya menerima email dari Bu Ratna berisi tautan ke artikel blog tahun 2005 tentang "Keunggulan Gaya Tersemat". Dia mulai mempertimbangkan untuk menulis semua gayanya dalam JavaScript, hanya untuk membuat kedua belah pihak sama-sama bingung dan kesal.

Suatu hari, terjadi insiden yang kemudian dikenal sebagai "Tragedi Tombol Oranye". Jatmiko ditugaskan mengubah warna tombol utama di halaman produk dari biru menjadi oranye korporat. Dia melakukannya dengan hati-hati menggunakan file CSS eksternal, memilih selector yang spesifik namun elegan. Semuanya tampak baik. Namun, keesokan paginya, tombol itu berwarna ungu neon menyilaukan. Setelah investigasi panik yang melibatkan console.log dan kopi tiga cangkir, ditemukanlah biang keladinya: sebuah !important yang diselipkan Bu Ratna ke dalam inline style pada elemen induk lima tingkat di atasnya, hanya karena dia merasa "warna oranye itu kurang pop". Pak Didit merespons dengan menulis ulang separuh stylesheet menggunakan selector yang lebih spesifik, yang secara tidak sengaja membuat semua teks di footer menghilang.

"Ini bukan sekadar kode, Jatmiko," bisik Mbak Sri suatu sore, sambil menyiram tanaman plastik di mejanya. "Ini adalah drama epik tentang koma, titik koma, dan ego manusia. Terutama koma yang hilang dalam selector kompleks yang bisa meruntuhkan seluruh tata letak." Jatmiko tidak yakin apakah Mbak Sri sedang berfilsafat atau sekadar mengomentari bug yang baru saja dia buat.

## Kaskade Menuju Kegilaan

Puncak drama terjadi menjelang peluncuran ulang website PT SSPPDN yang dijanjikan akan "merevolusi pengalaman digital pelanggan selai durian". Bapak Agung Perkasa, CEO yang memimpin perusahaan dengan gaya seorang kapten sepak bola yang tidak tahu aturan offside, menetapkan deadline yang mustahil.

Tekanan memuncak. Bu Ratna, dalam upayanya "mempercantik" halaman testimoni, menyisipkan begitu banyak inline style dengan !important sehingga halaman tersebut mulai berkedip-kedip seperti lampu diskotik murah. Pak Didit, sebagai balasan, membuat sebuah stylesheet global baru bernama didit_rules_final_banget_v3.css yang menimpa hampir semua gaya sebelumnya, menyebabkan layout utama bergeser tiga piksel ke kiri dan logo perusahaan menjadi miring.

Website itu kini tampak seperti kolase surealis yang dibuat oleh anak TK yang terlalu banyak minum minuman berenergi. Tombol melayang entah ke mana, gambar tumpang tindih dengan teks, dan skema warna berubah acak setiap kali halaman di-refresh. Bapak Agung Perkasa, yang hanya melihat mockup statis, terus mengirim email berisi "Kerja bagus, tim! Terus cetak gol!"

Di tengah kekacauan, Jatmiko merasa pencerahan aneh. Dia menyadari bahwa perang antara Bu Ratna dan Pak Didit bukanlah tentang CSS. Ini tentang sesuatu yang lebih mendasar, lebih... absurd.

Dengan tekad nekat seorang martir kode, Jatmiko mulai menggali lebih dalam. Dia mengabaikan pertikaian !important vs specificity. Dia menelusuri riwayat commit, log server, bahkan catatan rapat lama yang ditulis di serbet kertas. Dan di sanalah dia menemukannya. Tersembunyi di dalam sebuah file JavaScript usang bernama fungsi_ajaib_jangan_dihapus.js, sebuah peninggalan dari developer sebelumnya yang menghilang secara misterius setelah insiden dengan mesin fotokopi, ada satu baris kode:

document.body.style.margin = Math.random() * 10 + 'px';

Baris kode itu, yang entah bagaimana aktif hanya pada hari Selasa ketiga setiap bulan ganjil atau ketika suhu ruangan mencapai 23.7 derajat Celcius, secara acak mengubah margin seluruh halaman, menyebabkan efek domino kekacauan layout yang kemudian ditimpali dengan perang gaya Bu Ratna dan Pak Didit.

## Epilog di Lorong Lantai Tujuh Setengah

Ketika Jatmiko mempresentasikan temuannya (setelah menonaktifkan baris kode laknat itu dengan komentar // APA-APAAN INI?!), keheningan melanda ruangan. Bu Ratna dan Pak Didit saling pandang, ekspresi mereka campuran antara malu, tidak percaya, dan sedikit lega karena bukan mereka penyebab utama kehancuran total.

Bapak Agung Perkasa, setelah dijelaskan dengan analogi "umpan lambung yang salah sasaran", hanya berkata, "Jadi, websitenya sudah benar sekarang? Bagus! Mari kita fokus pada target kuartal berikutnya!"

Bu Ratna dan Pak Didit tidak pernah benar-benar berdamai, tetapi intensitas permusuhan mereka berkurang menjadi sekadar perdebatan sengit sesekali tentang penamaan variabel. Jatmiko, yang kini naik pangkat menjadi "Penengah Kode Senior", belajar satu hal penting: dalam dunia pengembangan web, masalah sebenarnya jarang sesederhana kelihatannya, dan seringkali jauh lebih bodoh dari yang bisa dibayangkan. Dia mulai berpikir serius untuk pindah ke divisi pengujian rasa selai durian. Setidaknya di sana, satu-satunya bug yang perlu dia khawatirkan adalah yang mungkin merayap ke dalam sampel produk.

---

**Illustration:** "A chaotic office scene in the style of absurdist humor. A panicked young Indonesian man (Jatmiko) is caught between a stern middle-aged woman (Bu Ratna) pointing aggressively at an HTML style attribute on a flickering monitor, and a pedantic man (Pak Didit) holding up a giant printout of a CSS stylesheet like a sacred text. The monitor screen shows garbled website layout with clashing colors and misplaced elements. In the background, a hamster runs in a wheel connected by wires to a server rack, and a plastic plant on a desk looks suspiciously wilted. The overall mood is one of high-stakes tech drama mixed with utter absurdity."
