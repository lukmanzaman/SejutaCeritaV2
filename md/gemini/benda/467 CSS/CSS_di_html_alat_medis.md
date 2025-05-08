# Estetika Elektrokardiogram Ekstrem

## Ketika Piksel Lebih Penting dari Denyut Nadi

Bambang Sutrisno menatap layar di samping tempat tidurnya dengan intensitas yang biasanya hanya ia curahkan pada kode JavaScript yang menolak bekerja sama atau klien yang meminta perubahan desain *website* di menit-menit terakhir. Namun, kali ini, objek perhatiannya bukanlah baris kode atau palet warna heksadesimal, melainkan grafik hijau bergerigi yang seharusnya merepresentasikan aktivitas listrik jantungnya sendiri.

"Suster," panggil Bambang dengan suara serak, bukan karena penyakitnya, tapi lebih karena frustrasi menahun menghadapi elemen `<div>` yang tidak mau berada di tengah halaman. "Lihat ini. *Padding*-nya salah."

Suster Wati, seorang veteran di Rumah Sakit Umum Daerah "Harapan Pupus" yang telah menyaksikan lebih banyak drama daripada sinetron sore, mendekat dengan ekspresi sabar yang dipoles selama dua dekade. "Apanya yang salah, Pak Bambang? Denyutnya tidak teratur lagi?"

"Bukan denyutnya!" sergah Bambang, menunjuk layar monitor EKG baru mengkilap yang tampak terlalu canggih untuk ruangan bercat kusam itu. "Lihat garis hijaunya ini. Terlalu mepet ke batas atas *container*. Setidaknya butuh `padding-top: 10px;`. Dan *font* untuk angka BPM ini... Ya Tuhan, mereka pakai *Comic Sans*? Di alat medis? Ini kejahatan terhadap kemanusiaan!"

Suster Wati mengerjap. "Pak, itu monitor EKG model terbaru. Bagian dari program 'Digitalisasi Menuju Indonesia Sehat Sentosa 2025' atau apalah itu. Katanya canggih."

"Canggih teknologinya mungkin, Suster, tapi antarmukanya ini mimpi buruk *User Experience*! Siapa yang mendesain ini? Pasti *backend developer* yang dipaksa mengerjakan *frontend*," gerutu Bambang, mengabaikan sensasi berdebar aneh di dadanya yang sebenarnya menjadi alasan utama ia terdampar di ranjang ini.

Dokter Arifin, dokter muda yang antusias namun tampak sedikit kewalahan oleh dunia di luar buku teks kedokteran, masuk dengan membawa map berisi hasil tes. "Bagaimana perasaan Pak Bambang hari ini? Masih terasa berdebar?"

"Dokter," kata Bambang dengan nada serius, "kita perlu bicara tentang *Cascading Style Sheets* alat ini."

Dokter Arifin mengernyit. "CSS? Itu... semacam vitamin baru?"

"Bukan, Dokter! Itu yang mengatur tampilan visual!" Bambang mencoba menahan diri untuk tidak menjelaskan konsep *box model*. "Lihat grafik ini. Kadang garisnya hilang begitu saja, lalu muncul lagi melompat-lompat tidak karuan. Saya curiga ini bukan aritmia, tapi *rendering bug* di *browser engine* internalnya. Mungkin ada konflik antara *style global* dengan *style inline* yang dihasilkan *script* pemroses data EKG-nya."

Dokter Arifin menatap grafik yang memang tampak aneh. Garis hijau itu kadang datar seperti danau beku, lalu tiba-tiba melonjak seperti harga saham perusahaan teknologi sebelum akhirnya terjun bebas. "Hmm, ini memang pola yang tidak biasa," gumamnya, lebih berpikir tentang fibrilasi ventrikular daripada *Flexbox*. "Kita lakukan tes darah tambahan dan mungkin echo jantung."

"Tes darah tidak akan memperbaiki *z-index* yang salah, Dokter!" protes Bambang.

## Debugging Denyut Jantung

Hari-hari berikutnya berlalu dalam siklus yang membingungkan. Kondisi Bambang di monitor tampak memburuk secara dramatis. Garis EKG-nya kini lebih mirip seismograf saat gempa bumi daripada representasi organ vital. Dokter Arifin semakin cemas, mempertimbangkan prosedur invasif. Suster Wati mulai curiga pasiennya mengalami delirium akibat obat, terutama setelah Bambang mulai menggumamkan tentang pentingnya *responsive design* untuk grafik jantung.

"Mungkin saja, saat denyut jantung saya cepat, *viewport*-nya berubah dan memicu *media query* yang salah, lalu CSS-nya jadi kacau?" Bambang berteori pada Suster Wati saat makan siang (bubur rumah sakit yang menurut Bambang memiliki "konsistensi warna `#F5F5DC` yang monoton").

Suster Wati hanya mengangguk sambil memastikan infus Bambang berjalan lancar. Ia sudah pernah merawat pasien yang mengira dirinya adalah teko teh, jadi seorang *web developer* yang terobsesi CSS masih tergolong normal dalam skala keanehan rumah sakit.

Namun, keanehan monitor itu tak terbantahkan. Suatu sore, saat Bambang sedang tenang membaca artikel tentang *framework* CSS terbaru di ponselnya, monitor EKG-nya tiba-tiba menampilkan garis datar sempurna selama hampir sepuluh detik. Alarm berbunyi nyaring. Dokter Arifin dan beberapa perawat bergegas masuk, siap melakukan resusitasi.

"Tunggu!" teriak Bambang, masih tampak santai. "Saya baik-baik saja. Nadinya masih ada." Ia menunjuk pergelangan tangannya. "Ini pasti *rendering lag*. Mungkin *server*-nya kelebihan beban atau ada *memory leak* di *JavaScript*-nya."

Dokter Arifin, yang tangannya sudah siap dengan defibrilator, menatap Bambang, lalu ke monitor, lalu kembali ke Bambang. Kebingungan terlihat jelas di wajahnya. "Tapi... monitornya bilang..."

"Monitornya bohong, Dokter! Atau setidaknya, menampilkan data dengan cara yang sangat, sangat buruk secara visual!"

Di tengah kekacauan itulah, Suster Wati akhirnya mengambil keputusan pragmatis. "Saya panggil teknisi IT saja."

## Wahyu dari Ruang Server

Munculah Pak Joko, teknisi IT Rumah Sakit Harapan Pupus. Ia adalah pria paruh baya dengan kacamata tebal dan kemeja yang sedikit kusut, membawa aura seseorang yang lebih sering berinteraksi dengan kabel daripada manusia.

"Ada masalah dengan monitor EKG baru ini, Pak Joko," jelas Dokter Arifin. "Pembacaannya sangat tidak stabil."

Pak Joko mendekati monitor, bukan untuk memeriksa sensor atau kabelnya, tapi langsung membuka panel kecil di belakangnya yang menyembunyikan port USB dan Ethernet. Ia mencolokkan *keyboard wireless* mini.

"Ah, iya," gumam Pak Joko sambil mengetik sesuatu yang tampak seperti alamat IP di *prompt* yang muncul di layar EKG (menggantikan grafik jantung untuk sesaat). "Monitor ini kan basisnya *web*, Dok. Biar murah. Kami beli lisensi *software*-nya dari vendor di... entah di mana. Tampilan standarnya jelek sekali, jadi saya coba percantik sedikit."

Bambang, yang tadinya lesu, langsung tegak duduk. "Anda... Anda mengedit CSS-nya?"

"Iya!" kata Pak Joko bangga. "Saya tambahkan animasi *gradient* di *background*, efek *glow* di garis hijaunya, dan *font* lucu ini kan? Saya dapat kodenya dari forum 'Desain Web Kilat Murah Meriah'. Katanya bisa bikin tampilan apa saja jadi modern." Ia menunjuk *font Comic Sans* yang dibenci Bambang.

Dokter Arifin dan Suster Wati saling pandang.

"Pak Joko," kata Bambang hati-hati, nadanya seperti seorang senior *developer* membimbing juniornya. "Kode CSS dari sumber acak bisa berbahaya. Bisa jadi ada properti yang tidak kompatibel atau bahkan *script* yang bentrok dengan pemrosesan data *real-time*-nya."

Pak Joko menggaruk kepalanya. "Oh, begitu ya? Saya cuma *copy-paste* saja sih. Bagian ini," ia menunjuk sebaris kode CSS di layar yang kini menampilkan editor teks sederhana, "`animation: pulseGlow 1s infinite alternate;` sama `font-family: 'Comic Sans MS', cursive, sans-serif !important;` ini memang kadang bikin lambat kalau datanya lagi banyak."

Saat itulah segalanya menjadi jelas, seperti *cache browser* yang baru dibersihkan. Masalahnya bukan jantung Bambang yang rusak parah. Masalahnya adalah CSS Pak Joko yang 'cantik' tapi merusak. Animasi, *font* non-standar, dan mungkin properti lain yang saling bertabrakan, telah mengganggu cara monitor menampilkan data EKG yang sebenarnya. Garis datar dan lonjakan liar itu adalah *artifact* visual, bukan krisis kardiologi.

"Coba hapus semua *custom CSS* Anda, Pak Joko," pinta Bambang. "Kembalikan ke *default*. Tolong."

Dengan beberapa ketukan *keyboard*, Pak Joko menghapus modifikasinya. Layar berkedip. Animasi *gradient* hilang, efek *glow* lenyap, dan *font Comic Sans* yang terkutuk itu berganti menjadi *font sans-serif* standar yang membosankan tapi fungsional. Dan garis EKG hijau itu... kini tampak stabil. Sedikit berdebar, memang, tapi dalam batas normal untuk seseorang yang baru saja menyadari bahwa ia hampir dioperasi jantung gara-gara CSS yang buruk.

Dokter Arifin menatap monitor dengan mulut sedikit terbuka. "Jadi... selama ini..."

"Hanya *bug* visual, Dok," kata Bambang lega, meskipun sebagian kecil dirinya meratapi hilangnya potensi estetika monitor itu. "Tapi, Pak Joko, Suster, Dokter... kalau boleh saran, *kerning* antar angka BPM itu masih agak terlalu rapat. Dan mungkin kita bisa pakai *font* yang lebih elegan tapi tetap *web-safe*? Saya bisa bantu buatkan *stylesheet*-nya nanti kalau sudah keluar."

Suster Wati hanya bisa memijat pelipisnya. Rumah Sakit Harapan Pupus mungkin butuh lebih dari sekadar digitalisasi; mereka butuh *web designer* yang kompeten sebagai konsultan medis.

---
**Illustration:** "A comical hospital room scene. A middle-aged patient in a hospital bed (Bambang) is angrily pointing at a state-of-the-art EKG monitor next to him. The monitor displays a wildly chaotic, nonsensical green EKG line that loops, spikes unnaturally, and occasionally spells out 'LOL' in jagged peaks. A young doctor (Arifin) looks utterly bewildered, holding a defibrillator upside down. A pragmatic senior nurse (Wati) facepalms in the background. An IT technician (Joko) with thick glasses is proudly showing off a snippet of CSS code on a tiny keyboard plugged into the EKG, featuring '!important' tags and Comic Sans font declaration. The overall style should be quirky and slightly absurd, emphasizing the clash between medical seriousness and web design ridiculousness."