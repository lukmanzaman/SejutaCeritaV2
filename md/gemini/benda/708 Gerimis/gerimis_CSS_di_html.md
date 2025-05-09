# Elegi Elemen Mengambang Tak Kasat Mata

Wiryo Sudarmojo menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi objek terbang tak dikenal yang kebetulan mendarat di mangkuk mi instan rasa kari ayamnya. Di luar jendela apartemennya yang berembun, gerimis turun dengan irama monoton yang menjengkelkan. Setiap tetes yang mengenai kaca jendela seolah berbisik, *“Margin… padding… z-index… hehehe.”*

Wiryo yakin seyakin-yakinnya bahwa gerimis itu sengaja mengejeknya. Itu adalah satu-satunya penjelasan logis dalam dunia yang semakin tidak logis ini, di mana sebuah `div` sederhana menolak untuk berada di tempat yang seharusnya, seolah-olah ia memiliki kehendak bebas dan cita-cita pribadi untuk berlibur ke sisi kanan layar tanpa izin.

Kliennya, Tuan Prajogo dari "Prajogo Perkasa Pangan & Properti Paralel", menginginkan sebuah tombol "Pesan Sekarang Juga Atau Kehabisan Selamanya!" berwarna merah menyala dengan gradasi keemasan halus, berkedip genit setiap 0.73 detik, dan melayang *tepat* di sudut kanan atas, menutupi logo perusahaan klien lain yang secara teknis belum dihapus dari *template*. Permintaan ini datang melalui serangkaian email yang subjeknya berevolusi dari "Re: Sedikit Revisi Tampilan" menjadi "RE: RE: FW: RE: PENTING SEKALI NASIB PERUSAHAAN DI UJUNG JARI ANDA WIR!!!".

Kode CSS-nya tampak sempurna. Secara teori.

```css
.tombol-kiamat-konsumen {
  position: fixed; /* Tetap di sana, jangan macam-macam! */
  top: 10px;
  right: 10px;
  background: linear-gradient(to bottom right, #FF0000, #FFD700); /* Merah Keemasan Megah */
  padding: 15px 30px;
  border: 3px outset #FFFF00; /* Supaya lebih nonjol */
  color: white;
  font-family: 'Comic Sans MS', cursive, sans-serif; /* Pilihan Tuan Prajogo, tentu saja */
  font-size: 1.5em;
  font-weight: bold;
  text-shadow: 2px 2px 4px #000000;
  z-index: 9999 !important; /* Paling penting sejagat raya digital! */
  animation: kedip-genit 0.73s infinite alternate;
}

@keyframes kedip-genit {
  from { opacity: 1; transform: scale(1); }
  to { opacity: 0.8; transform: scale(1.05); }
}
```

Namun, dalam praktiknya, tombol itu bersikeras muncul di tengah-tengah deskripsi produk "Keripik Singkong Revolusioner Rasa Rendang", atau kadang-kadang, jika sedang ingin lebih artistik, ia akan bersembunyi malu-malu di balik *footer*, hanya menyisakan bayangan `text-shadow`-nya yang samar.

*Tap. Tap. Tap.*

Suara itu bukan dari gerimis. Itu datang dari langit-langit. Setetes air, dengan presisi seorang penembak jitu yang bosan, mendarat di bekas noda kopi berbentuk seperti tapir memakai topi fedora di atas meja kerjanya. Wiryo mendongak. Plafon putih gading itu kini dihiasi peta kepulauan baru yang basah dan mengkhawatirkan.

"Oh, bagus," gumam Wiryo. "Sekarang masalahnya sudah *overflow: visible*."

## Interupsi Struktural dan Saran Solutif Semantik

Ketukan di pintu apartemennya terdengar seperti palu godam yang menghantam keramik rapuh. Wiryo tersentak, hampir menumpahkan sisa kopi paginya yang sudah dingin dan berampas. Hanya ada satu orang yang mengetuk pintu dengan gaya intimidatif seperti itu: Pak Broto, pemilik kos sekaligus filsuf paruh waktu bidang perpipaan dan filsafat hidup praktis.

Wiryo membuka pintu dengan enggan. Pak Broto berdiri di sana, mengenakan kaus singlet putih yang agak transparan karena lembap (entah oleh gerimis atau keringat filosofis), celana kolor batik, dan sandal jepit yang berbeda warna. Ekspresinya serius, seolah hendak mengumumkan penemuan partikel subatomik baru di saluran pembuangan.

"Pagi, Wir," sapa Pak Broto, suaranya serak seperti kerikil diaduk dalam kaleng. "Saya dengar ada suara aneh dari unit Mas Wiryo. Seperti... tetesan kesedihan eksistensial?"

Wiryo menghela napas. "Pagi, Pak Broto. Bukan kesedihan, cuma air biasa. Plafon saya bocor lagi."

Pak Broto masuk tanpa diundang, matanya langsung tertuju pada noda basah di langit-langit. Ia mendekat, mendongak, dan mengangguk-angguk penuh arti. "Ah, ya. Ini jelas. Masalahnya ada di *flange gasket hydro-sprocket*-nya."

Wiryo mengerjap. "Hydro-sprocket?"

"Tentu saja," kata Pak Broto, menepuk-nepuk dinding seolah sedang memeriksa kematangan buah semangka. "Komponen krusial. Biasanya terbuat dari *unobtanium* sintetis, tapi yang di gedung ini mungkin pakai versi KW dari Cikarang. Gampang melar kalau kena gerimis yang sifatnya asam."

"Gerimis asam?" Wiryo melirik ke luar jendela. Tampak normal saja, tidak hijau neon atau berasap.

"Bukan asam secara kimiawi, Mas Wiryo," Pak Broto menjelaskan dengan sabar. "Asam secara... atmosferik. Penuh dengan ion-ion negatif penarik masalah. Makanya plafon bocor, internet lemot, jodoh seret."

Wiryo memutuskan untuk tidak melanjutkan diskusi tentang metafisika gerimis. "Jadi, bisa diperbaiki, Pak?"

"Oh, tentu, tentu," Pak Broto melambaikan tangannya dengan santai. "Tapi butuh proses. Birokrasi internal manajemen gedung, tahu sendiri. Harus isi formulir 7B-rangkap-Lima, lampirkan fotokopi KTP, KK, surat keterangan belum menikah dari RT/RW setempat, dan sampel air bocorannya untuk dianalisis di laboratorium spektral kami."

"Laboratorium... spektral?"

"Di ruang bawah tanah, sebelah gudang sapu. Jangan khawatir, minggu depan mungkin sudah ada hasilnya. Sementara itu," Pak Broto menunjuk ke layar monitor Wiryo, di mana tombol `Pesan Sekarang Juga Atau Kehabisan Selamanya!` sedang berkedip putus asa di belakang gambar maskot keripik singkong, "Itu kenapa tombolnya lari-larian begitu?"

Wiryo merasa kepalanya mulai berdenyut. "Itu... CSS, Pak. *Cascading Style Sheets*. Semacam aturan buat mengatur tampilan halaman web."

Pak Broto menyipitkan mata. "Oh, CSS? Saya kira itu merek cairan pembersih lantai. Yang iklannya pakai bebek joget itu, kan? Coba Mas Wiryo semprot sedikit ke monitornya. Siapa tahu elemennya jadi nurut."

Wiryo memijat pelipisnya. "Bukan, Pak. Ini kode komputer."

"Kode? Ah, sandi rahasia!" seru Pak Broto, matanya berbinar. "Seperti zaman perang dulu. Mungkin Mas Wiryo salah pakai sandi? Coba ganti kodenya jadi 'Merdeka Ataoe Mati 170845'. Pasti langsung rapi itu tombolnya."

Sebelum Wiryo sempat menjelaskan bahwa sintaks CSS tidak mengenal semangat patriotisme, Pak Broto sudah menepuk bahunya. "Ya sudah, Mas Wiryo. Saya tinggal dulu. Ingat, formulir 7B! Dan coba itu saran CSS saya tadi. Kalau berhasil, traktir mi ayam Pak Kumis, ya!"

Pak Broto berlalu, meninggalkan Wiryo dengan kebocoran plafon, tombol `div` pemberontak, dan aroma samar kamper dari kaus singletnya.

## Penyelarasan Semesta Semu dan Konsekuensi Tak Terduga

Wiryo kembali ke komputernya, rasa frustrasinya kini bercampur dengan keputusasaan tingkat lanjut. Gerimis di luar semakin deras. Tetesan dari langit-langit kini membentuk irama yang lebih kompleks, seperti kode Morse yang mencoba menyampaikan pesan penting tentang asuransi jiwa atau resep rahasia sambal terasi.

Ia mencoba segala cara: mengubah `position` menjadi `absolute`, `relative`, bahkan `sticky` (yang membuat tombolnya menempel genit di kursor mouse selama beberapa detik sebelum menghilang lagi). Ia mencoba `float: right`, `display: flex` dengan `justify-content: flex-end`, `grid-template-areas` yang rumitnya mengalahkan silsilah keluarga kerajaan Eropa. Tidak ada yang berhasil. Tombol itu seolah memiliki kesadaran kuantum, hanya muncul ketika tidak sedang diobservasi oleh *developer tools*.

Dalam keputusasaannya, matanya tertumbuk pada ikon kecil di sudut perambannya. Ikon bergambar penggaris bengkok dan bintang kejora. Itu adalah *browser extension* yang ia pasang beberapa bulan lalu saat sedang dilanda demam produktivitas singkat: "Penyejajar Semesta Semu 3000". Deskripsinya samar-samar menjanjikan "optimalisasi alur kerja digital melalui penyelarasan partikel sub-piksel dengan medan morfogenetik lokal". Wiryo memasangnya karena namanya keren dan ia sedang menunda pekerjaan lain saat itu. Ia bahkan belum pernah menggunakannya.

"Ah, persetan," gumam Wiryo. Ia mengklik ikon itu. Sebuah *sidebar* muncul, penuh dengan *slider*, tombol radio, dan diagram pie berwarna pastel yang membingungkan. Ada pengaturan untuk "Koherensi Kontekstual", "Resonansi Semantik", dan sebuah tombol besar bertuliskan "SELARASKAN!". Di bawahnya, dengan huruf kecil, tertulis: *"Peringatan: Dapat menyebabkan efek samping realitas minor."*

"Realitas minor?" Wiryo mendengus. "Dibandingkan berurusan dengan Tuan Prajogo, apa pun kedengarannya minor."

Ia menyeret *slider* "Tingkat Kepatuhan Elemen Visual" ke angka 11 ("Karena kenapa tidak?"). Ia mencentang kotak "Paksa Penerapan Hierarki DOM Universal". Lalu, dengan gemetar antara harapan dan kelelahan kafein, ia mengklik tombol "SELARASKAN!".

Layar berkedip sesaat. Komputer mengeluarkan suara dengungan rendah yang aneh, seperti kulkas yang sedang merenungkan makna kehidupan. Lalu, keajaiban terjadi.

Di layar monitor, tombol `Pesan Sekarang Juga Atau Kehabisan Selamanya!` melompat ke posisi yang benar. Tepat di sudut kanan atas, merah menyala, gradasi keemasan, berkedip genit setiap 0.73 detik. Sempurna. Seolah tidak pernah ada masalah.

Wiryo ternganga. Ia memeriksa kodenya. Tidak ada yang berubah. Ia me-*refresh* halaman itu. Tombolnya tetap di sana. Ia membuka *incognito mode*. Tetap sempurna.

"Berhasil?" bisiknya tak percaya. "Hanya... begitu saja?"

*PLUK!*

Sesuatu yang basah dan dingin mendarat di kepalanya. Wiryo menyentuhnya. Air. Ia mendongak. Tetesan dari langit-langit kini turun dengan deras, membentuk tirai air tipis tepat di atas meja kerjanya. Tapi bukan itu yang aneh.

Yang aneh adalah tetesan itu kini jatuh dalam formasi yang rapi. Mereka tidak lagi jatuh acak, melainkan membentuk garis-garis lurus vertikal dan horizontal, seolah mengikuti *grid* tak kasat mata. Beberapa tetesan bahkan tampak berhenti sejenak di udara, seperti ragu-ragu memilih *margin* atau *padding* sebelum melanjutkan perjalanannya ke lantai.

Wiryo menoleh ke jendela. Gerimis di luar juga tampak berbeda. Tetesan air hujan kini turun dalam pola yang teratur, beberapa membentuk kolom-kolom rapi, yang lain menyebar dengan jarak yang konsisten. Di kejauhan, kabel listrik yang biasanya melengkung karena gravitasi kini tampak lurus kaku, sejajar sempurna dengan cakrawala. Pohon-pohon di seberang jalan daunnya tampak tersusun simetris. Bahkan seekor kucing belang tiga yang sedang melintas berjalan dengan langkah-langkah yang terukur presisi, seolah mengikuti properti `animation-timing-function: steps(4, end)`.

"Apa... apa yang terjadi?" Wiryo tergagap.

Ponselnya berdering. Nama Tuan Prajogo muncul di layar. Dengan tangan gemetar, Wiryo menjawab.

"WIRYO!" Suara Tuan Prajogo terdengar panik, bukan marah. "Situsnya bagus! Tombolnya sempurna! Tapi ada masalah lain! Semua harga produk di katalog tiba-tiba jadi rata kanan semua! Dan deskripsinya jadi *justified* secara paksa! Kolom testimoni pelanggan jadi mengambang di sebelah kiri logo! Dan yang paling parah... semua gambar keripik singkong jadi ter-crop berbentuk lingkaran sempurna!"

Wiryo menatap layar komputernya, lalu ke langit-langit yang bocor dengan presisi geometris, lalu ke luar jendela di mana dunia tampak sedang menjalani proses *refactoring* visual besar-besaran.

Penyejajar Semesta Semu 3000. *Peringatan: Dapat menyebabkan efek samping realitas minor.*

"Minor," desis Wiryo. Ia mulai curiga definisi 'minor' bagi pembuat *extension* ini mungkin sedikit berbeda dari definisi kamus umum.

## Debugging Realitas dan Properti Warisan

Situasi berkembang dari buruk menjadi sureal dengan kecepatan yang mengkhawatirkan. Telepon dari Tuan Prajogo hanyalah awal. Laporan-laporan aneh mulai bermunculan di grup WhatsApp kompleks perumahan.

Bu Parmi dari Blok C mengeluh semua pot bunganya tiba-tiba tersusun rapi berdasarkan gradasi warna, padahal ia yakin semalam masih acak-acakan. Pak RT melaporkan bahwa semua mobil di parkiran secara misterius terparkir dengan jarak persis 50cm antar bemper, membentuk *grid* yang sempurna. Bahkan warung mi ayam Pak Kumis kabarnya mengalami fenomena aneh: semua mangkuk mi ayam tersaji dengan susunan topping yang identik secara piksel-demi-piksel.

Wiryo panik. Ia kembali membuka *sidebar* Penyejajar Semesta Semu 3000. Tombol "BATALKAN PENYELARASAN" tampak menggoda, namun di bawahnya ada peringatan lain: *"Membatalkan penyelarasan dapat menyebabkan diskontinuitas spasial-temporal residual dan/atau potensi konflik properti warisan gaya."*

"Konflik properti warisan gaya?" Wiryo bergumam. Kedengarannya seperti sesuatu yang bisa membuat Pak Broto muncul lagi dengan teori baru tentang pipa *unobtanium*.

Ia mencoba menurunkan *slider* "Tingkat Kepatuhan Elemen Visual" kembali ke angka yang lebih masuk akal, mungkin 2 atau 3. Tapi *slider* itu macet. Ia mencoba mematikan centang "Paksa Penerapan Hierarki DOM Universal". Tidak bisa. *Extension* itu seolah berkata, "Sudah terlanjur, Bung. Nikmati saja dunia yang lebih rapi ini."

*Tap. Tap. Grid.*

Kebocoran di langit-langit semakin menjadi. Air kini membentuk pola kotak-kotak kecil yang presisi di lantai keramiknya. Wiryo mulai merasa seperti karakter dalam simulasi komputer yang *buggy*.

Tiba-tiba, ia teringat sesuatu. Pak Broto. *Flange gasket hydro-sprocket*. Formulir 7B. Mungkin... mungkin Pak Broto, dengan segala kekonyolannya, secara tidak sengaja memegang kunci?

Wiryo berlari keluar apartemen, menuruni tangga darurat (karena lift hari ini bergerak dengan kecepatan konstan 0.5 meter per detik, tanpa *easing*), dan menuju ruang bawah tanah yang lembap dan berbau aneh (campuran antara debu, kapur barus, dan sedikit aroma misteri laboratorium spektral).

Ia menemukan Pak Broto sedang duduk di depan sebuah meja reyot, dikelilingi tumpukan formulir 7B yang menggunung. Di depannya ada sebuah mesin tik tua yang tampak batuk-batuk mengeluarkan asap tipis setiap kali tutsnya ditekan. Pak Broto sedang mengetik dengan khusyuk.

"Pak Broto!" seru Wiryo, terengah-engah. "Gawat! Dunia jadi... rata!"

Pak Broto mendongak, tidak tampak terkejut. "Ah, Mas Wiryo. Sudah merasakan efeknya, ya? Saya sudah duga. Ini pasti gara-gara gerimis asam dan medan morfogenetik yang tidak stabil."

"Bukan, Pak! Ini gara-gara saya! Saya mengklik tombol di komputer!"

Pak Broto berhenti mengetik. Ia menatap Wiryo lekat-lekat. "Tombol yang mana? Tombol 'Pesan Sekarang Juga Atau Kehabisan Selamanya!' itu?"

"Bukan! Tombol lain! Namanya 'SELARASKAN!' di *extension* Penyejajar Semesta Semu 3000!"

Pak Broto menghela napas panjang, seperti balon udara yang kehilangan semangat. "Ah... Penyejajar Semesta Semu 3000. Versi 1.2 atau sudah update ke 1.3 beta?"

Wiryo tercengang. "Bapak... tahu?"

"Tentu saja saya tahu," kata Pak Broto, kembali mengetik formulir 7B. "Saya salah satu *beta tester*-nya dulu. Sebelum saya pensiun dari Divisi Penataan Realitas Minor di Departemen Urusan Absurditas Kota."

Wiryo merasa otaknya mencoba melakukan *reboot* paksa. "Departemen... Urusan... Absurditas Kota?"

"Bagian kecil dari birokrasi, Mas Wiryo. Mengurus hal-hal seperti sinkronisasi lampu lalu lintas yang aneh, pola migrasi burung dara yang tidak logis, dan memastikan jumlah lubang di jalan raya tetap dalam batas toleransi komedi situasi. Penyejajar Semesta Semu itu proyek sampingan kami untuk merapikan estetika urban yang kacau. Tapi ternyata efek sampingnya agak... berlebihan." Pak Broto menunjuk tumpukan formulir. "Makanya sekarang saya fokus di manajemen properti. Lebih bisa diprediksi. Kecuali soal *flange gasket hydro-sprocket* itu, tentu saja."

"Jadi... bagaimana cara menghentikannya, Pak?" tanya Wiryo putus asa. "Bagaimana cara mengembalikan dunia ke kekacauan normalnya?"

Pak Broto mengambil selembar formulir 7B yang baru. "Ada satu cara. Agak tidak konvensional, tapi biasanya berhasil untuk me-reset properti gaya global." Ia menyerahkan formulir itu kepada Wiryo.

"Isi formulir ini?" tanya Wiryo ragu.

"Bukan diisi, Mas Wiryo," kata Pak Broto. "Tapi... gunakan sebagai *stylesheet*."

## Resolusi !important

Wiryo menatap formulir 7B di tangannya, lalu ke Pak Broto, lalu kembali ke formulir itu. Formulir itu penuh dengan kolom-kolom, kotak centang, dan instruksi birokratis yang membingungkan, ditulis dalam fonta Times New Roman ukuran 8pt yang menyakitkan mata.

"Maksud Bapak... saya harus mengetik semua ini... ke dalam CSS?"

"Tepat!" seru Pak Broto. "Tapi bukan sebagai aturan CSS biasa. Gunakan sebagai *inline style* langsung di elemen `<body>` halaman web Tuan Prajogo. Dan yang paling penting," Pak Broto mendekat dan berbisik, "Tambahkan `!important` di setiap akhir deklarasi properti yang ada di formulir ini."

Wiryo ragu. Ini adalah saran paling absurd yang pernah ia dengar, bahkan melebihi saran menyemprot monitor dengan cairan pembersih lantai. Tapi melihat kondisi dunia di luar – di mana awan-awan kini bergerak dalam formasi `flexbox` dengan `align-items: center` – ia merasa tidak punya banyak pilihan.

Kembali ke apartemennya, Wiryo membuka editor kodenya. Dengan jari gemetar, ia mulai mengetik. Ia tidak menyalin teks formulir secara harfiah, melainkan menerjemahkan esensi birokratisnya ke dalam properti CSS yang sama sekali tidak relevan, menempelkannya langsung ke tag `<body>`.

```html
<body style="
  border: 1px solid #ccc !important; /* Sesuai Lampiran A Ayat 3 */
  margin-top: 3cm !important; /* Jarak dari Kop Surat */
  padding-bottom: 2cm !important; /* Ruang untuk Tanda Tangan Pejabat */
  font-family: 'Times New Roman', serif !important; /* Fonta Resmi Kenegaraan */
  font-size: 8pt !important; /* Ukuran Standar Korespondensi Dinas */
  line-height: 1.5 !important; /* Spasi Ganda Untuk Koreksi */
  text-align: justify !important; /* Kerapian Adalah Koentji */
  color: #333 !important; /* Warna Tinta Hitam Standar */
  background-color: #f8f8f8 !important; /* Warna Kertas Buram Agak Kekuningan */
  letter-spacing: 0.5px !important; /* Agar Tidak Terlalu Rapat */
  word-wrap: break-word !important; /* Mengantisipasi Kata-Kata Panjang Birokratis */
  widows: 3 !important; /* Minimal 3 Baris Janda di Akhir Paragraf */
  orphans: 3 !important; /* Minimal 3 Baris Yatim di Awal Paragraf */
  /* ...dan seterusnya, menerjemahkan setiap kolom dan instruksi formulir... */
  box-shadow: inset 0 0 5px rgba(0,0,0,0.1) !important; /* Kesan Dokumen Penting Sedikit Lusuh */
  filter: grayscale(20%) !important; /* Mengurangi Saturasi Duniawi */
">
```

Butuh waktu hampir satu jam untuk mengetikkan semua 'aturan' dari Formulir 7B sebagai *inline style* dengan flag `!important`. Setiap baris terasa semakin tidak masuk akal.

Akhirnya, dengan napas tertahan, Wiryo menyimpan perubahan itu dan mengunggahnya ke server Tuan Prajogo. Ia me-*refresh* halaman web di perambannya.

Layar berkedip liar. Komputer mengeluarkan suara seperti kaset kusut yang diputar mundur. Lalu, semuanya kembali... normal?

Tombol `Pesan Sekarang Juga Atau Kehabisan Selamanya!` masih di tempatnya, hasil kerja Penyejajar Semesta Semu 3000 yang entah bagaimana masih bertahan. Tapi harga produk tidak lagi rata kanan. Deskripsi kembali rata kiri. Gambar keripik singkong kembali ke bentuk kotaknya yang membosankan.

Wiryo berlari ke jendela. Gerimis turun seperti biasa, acak dan tidak terduga. Kabel listrik kembali melengkung dengan anggun. Kucing belang tiga tadi kini sedang mengejar kupu-kupu dengan gerakan lincah yang tidak terstruktur. Dunia kembali ke kekacauan organiknya yang nyaman.

Namun, ada satu perubahan kecil. Segala sesuatu di luar jendela – bangunan, pohon, awan, bahkan orang-orang yang berjalan – kini tampak memiliki sedikit efek *grayscale* dan bayangan halus di tepinya, seolah-olah seluruh dunia kini dirender dengan `box-shadow: inset 0 0 5px rgba(0,0,0,0.1) !important; filter: grayscale(20%) !important;`. Sedikit lebih suram, sedikit lebih birokratis, tapi setidaknya tidak lagi kaku seperti *grid*.

*Tap. Tap. Tap.*

Suara dari langit-langit kembali normal. Acak. Tidak presisi. Wiryo mendongak. Noda basah itu masih ada, bahkan sedikit lebih besar.

Ponselnya berdering. Tuan Prajogo lagi.

"WIRYO!" Kali ini suaranya lega. "Sudah normal lagi! Bagus! Tapi... kenapa semuanya jadi agak... abu-abu? Seperti fotokopian formulir pajak?"

Wiryo tersenyum tipis. "Itu... fitur baru, Pak. Estetika *vintage bureaucratic chic*. Sedang tren."

Terdengar gumaman di seberang sana. "Oh? Tren, ya? Baiklah kalau begitu. Bagus kerjanya, Wiryo! Nanti saya transfer bonusnya... setelah mengisi formulir klaim bonus rangkap tiga, tentu saja."

Wiryo menutup telepon. Ia menatap layar komputernya, lalu ke langit-langit yang bocor, lalu ke dunia luar yang kini sedikit lebih abu-abu. Ia membuka *sidebar* Penyejajar Semesta Semu 3000. *Extension* itu kini menampilkan pesan: *"Error 7B: Gaya global ditimpa oleh spesifisitas tingkat dokumen tertinggi (!important). Penyelarasan dibatalkan. Realitas dikembalikan ke pengaturan default pabrik (dengan sedikit modifikasi warisan gaya)."*

Wiryo menutup laptopnya. Mungkin sudah waktunya mencari ember untuk menampung air bocoran. Dan mungkin, hanya mungkin, ia akan mencoba saran Pak Broto tentang mi ayam Pak Kumis. Siapa tahu, dunia yang sedikit lebih abu-abu ini cocok dengan semangkuk mi ayam hangat. Setidaknya, mangkuknya tidak lagi tersusun secara geometris sempurna.

---
**Illustration:** "A stressed Indonesian web developer (Wiryo) in a messy room, looking horrified at his computer screen which shows chaotic CSS code. Outside the window, a comical geometric drizzle falls in perfect grid patterns. Simultaneously, water drips from the ceiling onto his desk, also forming a precise grid pattern on a coffee stain shaped like a tapir wearing a fedora. His landlord (Pak Broto), wearing a slightly damp singlet and batik shorts, stands beside him, gesturing wildly and nonsensically at the screen. The overall style should be absurd, slightly exaggerated, and humorous, reminiscent of quirky comic book art."