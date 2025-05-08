# Dunia Kode yang Berantakan dan Makhluk Pengerat

## Babak Satu: Di Mana Sebuah Div Menolak Bekerja Sama

Mortimer Penhaligon menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi lubang hitam yang mengancam menelan tata surya atau antrean terakhir menuju toilet di festival musik besar. Masalahnya, bagaimanapun, jauh lebih kecil, jauh lebih spesifik, dan jauh lebih... kotak. Sebuah `<div>` sederhana, yang seharusnya duduk manis di sebelah gambar produk terbaru kliennya (sebuah pemanggang roti yang bisa mencetak ramalan cuaca di roti Anda), terus-menerus melompat beberapa piksel ke kiri. Tidak selalu, tentu saja. Itu akan terlalu mudah. Hanya kadang-kadang. Cukup sering untuk membuat kliennya mengirim email dengan subjek huruf kapital semua seperti "MASALAH TATA LETAK KRITIS!!!" dan cukup jarang untuk membuat Mortimer mempertanyakan kewarasannya sendiri.

"Ini pasti *caching*," gumamnya untuk kelima belas kalinya pagi itu, sambil menekan Ctrl+Shift+R dengan semangat seorang pendeta yang mengusir roh jahat. Tidak berhasil. Tata letak tetap bandel.

"Mungkin *browser*?" Ia membuka situs itu di lima peramban berbeda, termasuk satu yang ia unduh dari sudut gelap internet yang menjanjikan "pengalaman menjelajah kuantum" tetapi kebanyakan hanya menampilkan iklan obat kuat pria. Hasilnya sama. `<div>` itu terkadang patuh, terkadang memberontak.

"Baiklah, CSS sialan," desisnya, membuka *inspector tool*. Kode itu tampak sempurna. `float: left; margin-right: 15px; width: 300px;` Standar. Tidak ada yang aneh. Kecuali... tunggu. Ia menggunakan properti `shape-outside` yang agak baru pada gambar pemanggang roti itu, dengan nilai `polygon()` yang rumit untuk membuat teks mengalir indah di sekeliling siluet pemanggang. Itu canggih. Itu elegan. Itu mungkin penyebab seluruh malapetaka ini. "Ah, `polygon()` tersayang," renungnya, "kau begitu menggoda, namun begitu rapuh." Tapi menghapusnya akan merusak efek visual yang dibanggakannya kepada klien selama presentasi.

Di luar jendela apartemennya di lantai tiga, kehidupan berjalan seperti biasa. Artinya, sekelompok tupai melakukan manuver akrobatik di kabel telepon dengan kelincahan yang memalukan bagi sebagian besar atlet Olimpiade. Salah satu tupai, seekor jantan gemuk dengan tatapan licik yang Mortimer juluki "Si Dengki", tampak sedang sibuk mengubur sesuatu di petak tanah kecil tepat di atas kotak sambungan serat optik yang melayani gedungnya. Mortimer mengabaikannya. Tupai hanyalah tikus berbulu dengan agen PR yang lebih baik. Mereka tidak mungkin ada hubungannya dengan penderitaan CSS-nya. Kan?

## Babak Dua: Eskalasi, Tetangga, dan Teori Konspirasi Serat Optik

Hari-hari berikutnya menjadi kabur oleh kopi basi, dokumentasi CSS yang membingungkan, dan monolog internal yang semakin putus asa. Masalah `<div>` itu semakin parah. Sekarang, ia tidak hanya melompat ke kiri, kadang-kadang ia bergetar seolah-olah sedang kedinginan atau mencoba menahan tawa. Mortimer mencoba segalanya. Menulis ulang CSS dari awal. Mengorbankan sebuah *keyboard* karet tua kepada dewa-dewa kode. Bahkan bermeditasi sambil memvisualisasikan *box model* yang harmonis. Nihil.

Dalam keadaan putus asa, ia memutuskan untuk mencari udara segar, yang membawanya berpapasan dengan Agnes Periwinkle, tetangganya yang eksentrik dari lantai dua. Agnes sedang berada di luar, mengenakan topi berkebun berbentuk jamur raksasa dan sedang bercakap-cakap serius dengan Si Dengki.

"Mortimer, sayang!" sapanya riang. "Sedang mengagumi arsitektur kabel lingkungan kita?"

"Lebih tepatnya, sedang di ambang kehancuran profesional karena kode yang tampaknya dirasuki setan," jawab Mortimer getir.

Agnes terkekeh. "Oh, kode itu seperti tupai, Mortimer. Mereka punya ritme sendiri. Kau tidak bisa memaksanya. Kau harus *merasakan* alirannya. Terutama Si Dengki. Dia sedang sibuk mempersiapkan musim dingin, kau tahu. Sangat penting di mana dia menaruh biji kenarinya."

Mortimer hanya mengangguk sopan, menganggapnya sebagai ocehan ramah seorang pensiunan. Tapi saat ia kembali ke apartemennya, sesuatu yang dikatakan Agnes – tentang ritme dan tupai – beresonansi dengan cara yang aneh dan tidak nyaman. Mungkinkah... tidak, itu konyol.

Namun, didorong oleh kurang tidur dan kafein, Mortimer mulai melakukan sesuatu yang benar-benar tidak masuk akal. Ia membuka *log* aktivitas jaringan komputernya di satu jendela dan mengarahkan webcam ke petak tanah di luar jendela di jendela lain. Ia mulai mencatat.

*   14:32: Si Dengki menggali dekat kotak sambungan. `<div>` melompat 3px ke kiri.
*   14:35: Si Dengki pergi. `<div>` kembali normal.
*   14:48: Si Dengki kembali, menjatuhkan kenari. `<div>` bergetar selama 0.5 detik.
*   15:01: Si Dengki menggaruk tanah dengan panik. Nilai `polygon()` di `shape-outside` berubah dari `polygon(0% 0%, 100% 0%, ...)` menjadi `polygon(0% 0%, 99.8% 0%, ...)` secara *real-time* di *inspector tool*.

Mortimer menatap catatannya, lalu ke layar, lalu ke tupai itu. Rahangnya ternganga. Ini bukan *caching*. Ini bukan *browser*. Ini bukan kode sialannya. Ini... tupai. Entah bagaimana, aktivitas penggalian Si Dengki di dekat kotak sambungan serat optik itu secara fisik memengaruhi transmisi data CSS ke komputernya, secara spesifik mengubah koordinat poligon pada properti `shape-outside`. Itu tidak masuk akal. Itu melanggar setidaknya tiga hukum fisika dan empat praktik terbaik pengembangan web. Tapi itu terjadi.

## Babak Tiga: Diplomasi Antar Spesies dan Solusi Kenari

Bagaimana cara mengatasi bug yang disebabkan oleh tupai? Tidak ada *thread* Stack Overflow untuk itu. Mortimer mempertimbangkan pilihannya:
1.  Memasang pagar listrik mini di sekitar kotak sambungan. (Kemungkinan ilegal dan akan membuat Agnes marah).
2.  Mencoba berkomunikasi dengan Si Dengki menggunakan serangkaian klik dan siulan yang kompleks. (Kemungkinan akan membuatnya tampak gila).
3.  Mengubah kode CSS-nya, mengakui kekalahan pada tupai.
4.  Berkonsultasi dengan Agnes Periwinkle, Duta Besar Tupai tidak resmi.

Pilihan keempat tampak paling tidak absurd, yang mengatakan banyak tentang situasinya. Ia turun lagi, membawa sekantong kenari kualitas premium sebagai persembahan diplomatik.

"Agnes," katanya dengan nada serius, "kita perlu bicara tentang Si Dengki dan dampaknya pada infrastruktur digital global."

Agnes mendengarkan dengan saksama saat Mortimer menjelaskan teorinya yang gila, sesekali mengangguk seolah itu adalah hal paling normal di dunia. "Ah, ya," katanya setelah Mortimer selesai. "Kotak itu. Selalu sedikit rewel. Getaran, kau tahu. Seperti instrumen yang sensitif. Si Dengki suka tempat itu karena tanahnya gembur. Mudah digali."

"Jadi... apa yang bisa kita lakukan?" tanya Mortimer, merasa sangat konyol bernegosiasi tentang perilaku tupai demi stabilitas CSS.

"Sederhana," kata Agnes. "Kita beri dia tempat yang lebih baik."

Maka dimulailah operasi paling aneh dalam karir Mortimer. Berbekal sekop kecil, sekantong tanah pot berkualitas tinggi, dan kenari terbaik yang bisa dibeli dengan uang, Mortimer dan Agnes menciptakan "Zona Penguburan Kenari VIP" di sudut lain halaman, jauh dari kotak sambungan serat optik yang sensitif itu. Agnes kemudian melakukan apa yang tampak seperti negosiasi serius dengan Si Dengki, yang melibatkan banyak anggukan kepala dan penawaran kenari. Ajaibnya, atau mungkin karena tanah baru itu memang lebih enak digali, Si Dengki tampak setuju. Ia mulai memindahkan persediaan musim dinginnya ke lokasi baru.

Kembali di depan komputernya, Mortimer menahan napas saat ia me-*refresh* halaman kliennya. `<div>` itu duduk dengan sempurna. Tidak melompat. Tidak bergetar. Teks mengalir mulus di sekitar pemanggang roti futuristik itu berkat `shape-outside: polygon(...)` yang kini stabil.

Mortimer bersandar di kursinya, kelelahan tapi lega. Ia telah memecahkan bug CSS paling aneh dalam sejarah manusia, dan solusinya melibatkan diplomasi tupai dan perbaikan lanskap skala mikro. Ia menutup *ticket* bug kliennya dengan catatan: "Masalah terselesaikan. Penyebab: Interferensi pengerat pada infrastruktur serat optik tingkat lokal. Solusi: Relokasi strategis sumber daya kacang-kacangan."

Ia ragu kliennya akan mengerti. Ia ragu *ada* yang akan mengerti. Tapi setidaknya, untuk saat ini, dunia digitalnya kembali teratur. Sampai tupai berikutnya menemukan cara baru untuk merusak internet.

---
**Illustration:** "A stressed web developer in a messy room staring wide-eyed at his computer screen, which shows CSS code rapidly changing. Outside the window, a fat, mischievous-looking squirrel is furiously burying a nut next to a visibly vibrating fiber optic junction box, while an eccentric old lady in a mushroom hat watches approvingly. The style should be cartoonish and absurdly detailed."