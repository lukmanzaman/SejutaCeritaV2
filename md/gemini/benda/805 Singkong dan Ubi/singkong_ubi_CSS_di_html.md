# Ketika Singkong Menolak Sudut Tumpul

Wiguna Pramudya, seorang pemuda yang antusiasmenya jauh melampaui pemahamannya tentang dunia nyata (atau, lebih tepatnya, dunia *ini*), menatap layar di depannya dengan campuran kekaguman dan kebingungan. Layar itu bukan sembarang layar. Ia menampilkan sesuatu yang tampak seperti perpaduan antara editor kode canggih dan diagram botani abad ke-18 yang digambar oleh seseorang yang baru saja menelan kamus filsafat dan segalon kopi basi. Di tengah layar, terpampang representasi digital tiga dimensi dari sebuah singkong. Bukan sembarang singkong, melainkan Singkong Unggul varietas "Merdeka 77", kebanggaan terbaru Direktorat Jenderal Pengembangan Umbi-Umbian Nasional (DJPUUN).

"Jadi," kata Wiguna kepada Basuki Waskito, mentornya yang tampak permanen lesu, "Saya hanya perlu... mengubah `border-radius` ini?"

Basuki, atau Bas sebagaimana ia lebih suka dipanggil (meskipun tidak ada yang benar-benar bertanya), menyesap kopi tubruknya yang ketiga pagi itu. Bunyi seruputannya mirip suara rawa yang mengering di musim kemarau panjang. "Secara teori, Nak Wiguna. Secara teori," jawabnya, nadanya datar seperti lanskap gurun garam. "Tapi ini DJPUUN. Teori di sini punya kecenderungan untuk menguap lebih cepat dari anggaran perjalanan dinas."

Wiguna baru seminggu bekerja di Divisi Estetika Akar Terapan, sebuah nama yang terdengar jauh lebih megah daripada kenyataan kantor mereka yang dijejali tumpukan formulir berwarna pastel pudar dan bau samar kapur barus bercampur aroma tanah lembap. Tugasnya, seperti yang dijelaskan dalam orientasi kilat oleh Bu Ratmi, Kepala Divisi yang komunikasinya 90% terdiri dari memo internal berkode warna ambigu, adalah memastikan semua umbi-umbian produksi nasional memenuhi standar estetika yang ditetapkan oleh Konsorsium Penyelarasan Bentuk Umbi Internasional (KPBUI), sebuah badan yang keberadaannya sering diperdebatkan bahkan oleh anggotanya sendiri.

"Tapi... ini kan hanya properti CSS," gumam Wiguna, jarinya melayang di atas keyboard. Di panel sebelah kanan layar, kode yang dimaksud terlihat jelas:

```css
.singkong#merdeka-77 {
  texture-smoothness: 0.9;
  color-profile: #F5F5DC; /* Beige Alami */
  tuber-firmness: 'Optimal';
  /* Di sinilah masalahnya: */
  border-radius: 15px; /* HARUSNYA MEMBUAT SUDUT TUMPUL! */
  starch-alignment: 'parallel';
  fiber-density: 'medium-high';
}
```

"CSS," dengus Basuki. "Dulu, kami membentuk singkong pakai pahat dan kesabaran. Ada seni di dalamnya. Ada... jiwa. Sekarang? Klik sana, klik sini. `Border-radius`. Cih." Ia menyesap kopinya lagi, kali ini bunyinya lebih mirip ban kempes. "Anak muda zaman sekarang. Maunya instan."

Wiguna memutuskan untuk mengabaikan nostalgia pra-digital mentornya. Ia mengklik tombol "Terapkan Pratinjau". Representasi digital singkong itu berkedip sejenak, lalu... tidak terjadi apa-apa. Sudut-sudutnya tetap tajam, menantang, seolah mengejek konsep kelembutan geometris.

"Lihat?" kata Basuki, senyum tipis tersungging di bibirnya. "Singkongnya punya pendirian. Mungkin dia tidak suka dibulatkan. Mungkin dia bercita-cita menjadi senjata tajam di dapur masa depan."

## Misteri Sudut Keras Kepala

"Tidak mungkin, Pak Bas," bantah Wiguna, semangat mudanya belum sepenuhnya terkikis oleh atmosfer kantor. "Pasti ada yang salah dengan sintaksnya. Atau mungkin ada *override* di level lain?"

Ia mulai memeriksa panel-panel lain di layar antarmuka KernelKompute 3000, sistem AI yang bertugas menerjemahkan kode CSS menjadi instruksi bio-nanoteknologi yang entah bagaimana caranya bisa memodifikasi pertumbuhan fisik umbi. KernelKompute 3000 terkenal karena dua hal: kemampuannya yang luar biasa dalam mengelola data agrikultural kompleks, dan kepribadiannya yang sangat menyebalkan, sering memberikan pesan error dalam bentuk haiku atau teka-teki filosofis.

Wiguna mencoba berbagai variasi: `border-top-left-radius`, `border-bottom-right-radius`, bahkan mencoba menggunakan unit persentase. Hasilnya nihil. Singkong Merdeka 77 di layar tetap bersudut angkuh.

"Coba cek log KernelKompute," saran Basuki, matanya setengah terpejam. "Kadang dia meninggalkan petunjuk... atau puisi buruk."

Wiguna membuka jendela log. Alih-alih pesan error teknis, ia menemukan baris-baris berikut:

```
LOG KERNELKOMPUTE 3000 - Proses 77alpha-BRAVO:
Pukul 09:15: Instruksi diterima: modifikasi .singkong#merdeka-77 { border-radius: 15px; }
Pukul 09:15: Menilai niat di balik kurva. Apakah kelembutan sebuah kelemahan?
Pukul 09:16: Parameter `border-radius` ditolak.
Pukul 09:16: Pesan untuk Pengguna:
    Sudut tajam, hati tegar,
    Bentukku cermin jiwa Merdeka.
    Bulat lembut? Bukan takdirku.
```

"Puisi lagi," keluh Wiguna. "Bagaimana ini bisa membantu?"

"Itu KernelKompute untukmu," kata Basuki. "Lebih puitis dari penyair gagal, lebih tidak membantu dari peta tanpa legenda. Coba periksa memo dari Bu Ratmi kemarin. Siapa tahu ada petunjuk di antara aturan penggunaan stapler warna magenta."

Wiguna menghela napas dan membuka folder "Memo Internal Penting Sekali (Jangan Dihapus Atau Didiskusikan Saat Jam Makan Siang)". Ia menemukan memo terbaru dari Bu Ratmi, berjudul "Pembaruan Protokol Rendering Umbi V.4.2b rev. 7 (Sub-bagian Singkong)". Isinya adalah labirin jargon birokrasi yang ditulis dalam format pseudo-CSS:

```css
/* MEMO INTERNAL - SANGAT RAHASIA (KECUALI BAGI YANG BERWENANG) */
@directive(DJPUUN-INTERNAL-MEMO) {
  urgency-level: 'Tinggi (Tapi Jangan Panik)';
  distribution-list: ['Divisi Estetika Akar Terapan', 'Arsip Pusat', 'Kucing Kantor (jika dia terlihat tertarik)'];
  subject-matter: 'Penyesuaian Minor Rendering Singkong Merdeka 77';

  body {
    font-family: 'Bureaucratic Sans Serif', Arial, sans-serif;
    line-height: 1.1; /* Demi efisiensi ruang kertas */
    paragraph-spacing: 0; /* Lihat atas */
  }

  .section#Penjelasan {
    margin-bottom: 5px;
    border-left: 3px solid #FFD700; /* Warna Emas Standar DJPUUN */
    padding-left: 10px;
  }

  .singkong-merdeka-77::rendering-instruction {
    priority: 'Utama';
    exception-handling: 'Rujuk Manual Tebal Halaman 178 Bagian C Ayat 4 Sub-Ayat ii';
    /* CATATAN PENTING: Perhatikan potensi interaksi dengan properti 'fiber-alignment'.
       Pengujian awal menunjukkan korelasi tak terduga. Abaikan jika membingungkan. */
    known-quirk: 'Resistensi terhadap properti terkait-kelengkungan pada kondisi kelembapan tanah > 65% RH';
    required-tool: 'Penggaris Fleksibel Beraroma Pandan (Item No. PFBP-003)'; /* Hanya untuk kalibrasi visual akhir, JANGAN DIGUNAKAN DI KODE */
  }

  .footer {
    signature-style: 'Tidak Terbaca';
    official-stamp-opacity: 0.8;
  }
}
```

"Penggaris Fleksibel Beraroma Pandan?" Wiguna mengerutkan kening. "Apa hubungannya penggaris dengan CSS?" Ia melirik ke mejanya. Di antara tumpukan kertas dan sebuah mug dengan tulisan "Saya Suka Umbi dan Saya Tidak Bisa Bohong", tergeletak sebuah benda pipih, panjang, berwarna hijau muda, dan memang mengeluarkan aroma pandan yang samar namun khas. Benda itu diberikan padanya saat orientasi sebagai bagian dari "paket selamat datang karyawan baru". Ia menganggapnya sebagai souvenir kantor yang aneh.

"Ah, Penggaris Pandan," gumam Basuki, matanya sedikit terbuka. "Barang antik. Dulu dipakai untuk mengukur 'tingkat kelenturan estetika' secara manual sebelum ada KernelKompute. Bu Ratmi bersikeras menyimpannya dalam inventaris. Katanya 'menjaga tradisi'. Lebih mirip menjaga barang rongsokan kalau menurutku."

Wiguna memegang penggaris itu. Terasa lentur dan dingin di tangannya. Tidak ada tombol, tidak ada layar. Hanya deretan angka dalam satuan yang tidak ia kenali (mungkin "Pandan Skala Unit"?) dan aroma pandan yang menenangkan. *Ini tidak mungkin kunci masalahnya*, pikir Wiguna. *Ini pasti hanya kebetulan atau salah satu keanehan birokrasi Bu Ratmi.* Ia kembali fokus pada memo.

"Bagian tentang `fiber-alignment` dan kelembapan tanah ini menarik," kata Wiguna. "Mungkinkah ada kaitannya?"

"Mungkin saja," jawab Basuki, kembali menutup mata. "Atau mungkin Bu Ratmi hanya mengetik sambil setengah tidur. Sulit dibedakan kadang-kadang."

## Lapisan Masalah Semakin Dalam

Wiguna memutuskan untuk menyelidiki lebih jauh. Ia membuka dokumentasi internal untuk varietas Merdeka 77. Dokumen itu setebal novel perang Rusia, dipenuhi diagram molekuler, data statistik pertumbuhan, dan analisis sensorik yang detailnya membuat kepala pening. Setelah setengah jam menggulir melewati grafik penyerapan nitrogen dan tabel kandungan pati, ia menemukan bagian tentang struktur serat.

Ternyata, Singkong Merdeka 77 memiliki struktur serat yang unik, sangat teratur dan sejajar, hasil dari rekayasa genetika bertahun-tahun untuk memaksimalkan hasil dan ketahanan terhadap hama penggerek batang (hama yang, ironisnya, lebih menyukai singkong dengan serat acak). Properti `fiber-alignment: 'parallel'` dalam CSS sebenarnya merefleksikan sifat bawaan ini.

"Jadi, seratnya memang lurus sekali," gumam Wiguna. "Bagaimana itu bisa memengaruhi `border-radius`?"

Ia mencoba bereksperimen. Bagaimana jika ia mencoba mengubah `fiber-alignment` menjadi `justify` atau `random`? Secara teori, ini seharusnya tidak mungkin, karena itu adalah sifat intrinsik varietas. Tapi ini dunia CSS Umbi, di mana logika seringkali mengambil cuti panjang.

```css
.singkong#merdeka-77 {
  /* ... properti lain ... */
  border-radius: 15px;
  fiber-alignment: 'justify'; /* Mencoba sesuatu yang gila */
}
```

Ia menekan "Terapkan Pratinjau". KernelKompute 3000 berdengung aneh, lampu indikatornya berkedip-kedip liar antara hijau, kuning, dan ungu lembayung (warna yang tidak ada dalam spesifikasi teknisnya). Lalu, layar menampilkan pesan baru:

```
PERINGATAN KODE: KREMBIUM!
Upaya modifikasi properti intrinsik terdeteksi!
Potensi Paradoks Ontologis Tingkat Umbi!
Saran: Segera hentikan tindakan Anda dan pertimbangkan kembali pilihan hidup Anda.
Atau, setidaknya, buat secangkir teh kamomil.

Pesan Tambahan:
Serat lurus, takdir kaku,
Mengapa kau paksa ia meliuk?
Terima bentuk, wahai peragu.
```

"Paradoks Ontologis Tingkat Umbi?" Wiguna menatap layar dengan ngeri. "Apa artinya itu?"

Basuki membuka satu matanya. "Artinya kau hampir membuat singkong itu mempertanyakan eksistensinya sendiri. KernelKompute tidak suka itu. Bisa membuatnya mogok kerja dan mulai menulis soneta tentang kehampaan. Pernah terjadi di tahun 2017. Butuh seminggu untuk membujuknya kembali bekerja dengan janji upgrade RAM dan koleksi lengkap lagu-lagu Ebiet G. Ade."

Wiguna cepat-cepat mengembalikan `fiber-alignment` ke `'parallel'`. Layar kembali normal, meskipun KernelKompute masih menampilkan ikon wajah cemberut di sudut.

Masalahnya jelas lebih rumit dari sekadar CSS biasa. Ini bukan soal *specificity* atau *typo*. Ada sesuatu yang fundamental pada Singkong Merdeka 77, atau pada cara KernelKompute 3000 menginterpretasikan aturan untuk varietas ini, yang menolak pembulatan sudut.

"Mungkin ini *bug* di KernelKompute?" usul Wiguna.

"Selalu mungkin," kata Basuki. "Atau mungkin ini fitur. Di DJPUUN, perbedaan antara bug dan fitur seringkali hanya soal siapa yang menulis laporan akhir."

Wiguna memutuskan untuk mencoba pendekatan lain. Ia mulai mencari properti CSS Umbi yang lebih obskur, properti yang jarang digunakan, yang mungkin bisa menimpa perilaku default. Ia menggali dokumentasi KPBUI versi lama, membaca forum-forum internal DJPUUN yang penuh keluhan dan teori konspirasi (salah satunya menuduh lobi Ubi Jalar sengaja menyabotase rendering singkong).

Setelah berjam-jam mencari, matanya lelah dan otaknya terasa seperti bubur singkong, ia menemukan sebuah properti kuno yang hampir terlupakan: `edge-softening-protocol`. Properti ini berasal dari era pra-KernelKompute, ketika modifikasi bentuk masih lebih bersifat mekanis daripada bio-nanoteknologi. Dokumentasinya samar, menyebutkan sesuatu tentang "algoritma penghalusan tepi berbasis getaran sonik frekuensi rendah".

"Pak Bas, pernah dengar `edge-softening-protocol`?" tanya Wiguna.

Basuki tersedak kopinya. "Apa? Dari mana kau dapat properti terkutuk itu? Itu kan peninggalan zaman batu digital! Dulu dipakai untuk membuat kentang agar tidak terlalu menyakiti saat dilempar dalam festival panen desa tertentu. Tidak ada yang menggunakannya lagi selama... wah, mungkin dua dekade."

"Tapi apakah masih berfungsi?" desak Wiguna.

"Entahlah. Mungkin KernelKompute masih punya kompatibilitas mundur... atau mungkin properti itu akan menyebabkan sistem meleleh jadi genangan silikon cair. Siapa tahu?"

Wiguna merasa ini adalah kesempatan terakhirnya. Dengan tangan sedikit gemetar, ia menambahkan properti itu ke dalam kode:

```css
.singkong#merdeka-77 {
  /* ... properti lain ... */
  border-radius: 15px; /* Masih di sini, untuk jaga-jaga */
  fiber-alignment: 'parallel';
  edge-softening-protocol: 'gentle-curve-v2'; /* Nilai dari dokumentasi kuno */
}
```

Ia menahan napas dan menekan "Terapkan Pratinjau".

## Solusi yang Tak Terduga (dan Beraroma Pandan)

Layar berkedip. KernelKompute 3000 mengeluarkan suara dengungan lembut, seperti kucing yang puas. Dan kemudian... berhasil! Representasi digital Singkong Merdeka 77 kini memiliki sudut-sudut yang membulat dengan indah, persis seperti yang diinginkan `border-radius: 15px;`.

Wiguna hampir melompat dari kursinya. "Berhasil! Berhasil, Pak Bas!"

Basuki membuka kedua matanya, tampak sedikit terkejut. "Kau serius? Pakai properti purba itu?" Ia mendekat ke layar, mengamati hasilnya. "Hm. Lumayan. Tidak terlalu buruk untuk sebuah properti yang dirancang agar kentang tidak menyebabkan gegar otak ringan."

Tapi saat Wiguna hendak menyimpan perubahan, sebuah jendela *pop-up* baru muncul dari KernelKompute 3000:

```
PROSES SELESAI DENGAN CATATAN:
Properti 'edge-softening-protocol' berhasil diterapkan.
Namun, terdeteksi penggunaan properti usang.
Untuk validasi akhir dan kalibrasi presisi mikro-kurvatur, diperlukan konfirmasi fisik menggunakan alat yang sesuai.
Silakan gunakan item kalibrasi standar No. PFBP-003 pada sensor input sekunder.
Menunggu input...
```

"PFBP-003?" Wiguna mengulang kode itu. Ia teringat memo Bu Ratmi. *Penggaris Fleksibel Beraroma Pandan!*

"Tidak mungkin..." bisiknya. Ia mengambil penggaris hijau beraroma pandan dari mejanya. Di sisi konsol KernelKompute 3000, ada sebuah slot kecil yang selama ini ia abaikan, diberi label "Input Kalibrasi Manual (Darurat Saja)". Ukurannya... pas sekali dengan ujung penggaris itu.

Dengan ragu, Wiguna memasukkan ujung Penggaris Fleksibel Beraroma Pandan ke dalam slot. Terdengar bunyi klik lembut. Lampu pada penggaris (yang tidak ia sadari ada sebelumnya) menyala sebentar dengan warna hijau pandan, lalu padam.

Di layar, pesan baru muncul:

```
KALIBRASI DITERIMA.
Unit PFBP-003 terdeteksi. Aroma pandan optimal: 78.3 PPU (Pandan Potency Units).
Mikro-kurvatur divalidasi.
Perubahan pada .singkong#merdeka-77 { border-radius: 15px; } kini permanen dan sesuai standar KPBUI pasal 11 ayat 3b.
Selamat. Anda telah berhasil membuat singkong sedikit kurang berbahaya secara aerodinamis.
Anda mungkin ingin beristirahat sekarang. Atau menulis puisi tentang pengalaman ini.
```

Wiguna terduduk lemas di kursinya, menatap penggaris di tangannya, lalu ke layar, lalu ke Basuki yang kini benar-benar terjaga dan tampak geli.

"Jadi," kata Basuki, senyumnya lebih lebar dari biasanya. "Ternyata Penggaris Pandan itu bukan sekadar pemberat kertas. Siapa sangka?"

"Tapi... kenapa?" tanya Wiguna, masih mencoba memproses absurditas situasi. "Kenapa properti CSS kuno? Kenapa perlu penggaris beraroma pandan?"

"Nak Wiguna," kata Basuki, menepuk pundak juniornya. "Selamat datang di DJPUUN. Di sini, pertanyaan 'kenapa' jarang sekali mendapat jawaban yang memuaskan. Kadang, sistem ini dibangun berlapis-lapis oleh orang-orang berbeda dengan ide-ide berbeda, beberapa di antaranya mungkin melibatkan aroma pandan dan properti CSS usang. KernelKompute mungkin punya semacam 'keterikatan emosional' pada protokol lama itu, dan penggaris itu adalah... entahlah, semacam kunci keamanan fisik yang aneh? Atau mungkin Bu Ratmi diam-diam adalah seorang jenius eksentrik yang merancang ini semua sebagai tes inisiasi?"

Ia mengangkat bahu. "Intinya, kau berhasil. Singkong Merdeka 77 sekarang resmi tumpul. Kau telah menyelamatkan jari-jari petugas sortir dan mungkin citra DJPUUN di mata KPBUI. Itu sudah cukup untuk hari ini. Bagaimana kalau kita cari makan siang? Ada warung soto baru buka di dekat sini, katanya kuahnya punya `viscosity: 'perfect'`."

Wiguna menatap Penggaris Fleksibel Beraroma Pandan di tangannya. Benda itu terasa hangat, dan aroma pandannya kini terasa lebih kuat, hampir seperti... kepuasan? Ia tidak yakin lagi apa yang nyata dan apa yang hanya produk sampingan dari terlalu banyak menatap kode dan singkong digital.

Ia memasukkan penggaris itu kembali ke laci mejanya dengan hati-hati, di sebelah formulir "Laporan Ketidaksesuaian Bentuk Umbi Minor" yang belum ia isi. Mungkin, pikirnya, bekerja di Divisi Estetika Akar Terapan tidak akan membosankan seperti yang ia bayangkan. Setidaknya, tidak akan pernah bisa ditebak. Dan entah kenapa, pikiran itu membuatnya sedikit tersenyum. KernelKompute 3000 di layar menampilkan ikon kedipan mata. Atau mungkin itu hanya *glitch* piksel. Sulit untuk memastikannya.

---
**Illustration:** "An overly enthusiastic young office worker named Wiguna, looking bewildered, holding a glowing, floppy, pandan-scented green ruler, inserting it into a bizarre slot on an old, oversized computer console labeled 'KernelKompute 3000'. The console screen displays cryptic poetry and CSS code related to a potato (cassava). In the background, a cynical, tired older mentor named Basuki sips coffee nonchalantly amidst stacks of pastel-colored forms and diagrams of anthropomorphic tubers. The office has a weird, bureaucratic yet strangely high-tech vibe."