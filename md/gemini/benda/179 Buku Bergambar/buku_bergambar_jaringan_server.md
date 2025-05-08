# Rak Buku Rak Server Rak Pusing

## Ancaman Kertas di Dunia Kabel

Budi Santoso menatap layar monitor dengan intensitas yang biasanya hanya diperuntukkan bagi penonton final kejuaraan catur dunia yang mempertaruhkan nasib peradaban, atau mungkin seseorang yang mencoba memahami syarat dan ketentuan paket internet baru. Sebagai Teknisi Jaringan Senior di PT Arsip Megah Digital Sentosa (sebuah nama yang, ironisnya, lebih sering diasosiasikan dengan server yang lamban dan kopi instan basi daripada kemegahan digital), intensitas adalah nama tengahnya. Atau setidaknya, itu yang tertulis di lencana karyawannya yang sedikit terkelupas.

Hari itu dimulai seperti biasa: dengan dengungan monoton dari rak-rak server di ruang bawah tanah yang suhunya bisa membekukan antusiasme paling membara sekalipun, dan secangkir kopi yang rasanya seperti air bekas cucian kaos kaki dicampur harapan palsu. Namun, sekitar pukul 10:17 pagi (Budi selalu mencatat waktu anomali dengan presisi militer), sesuatu yang ganjil terjadi. Bukan jenis ganjil seperti Pak Herman dari Akunting tiba-tiba memakai dasi kupu-kupu menyala – itu terjadi minggu lalu. Ini jenis ganjil yang membuat *bandwidth* perusahaan anjlok seperti harga saham perusahaan penjual mesin faks.

Sistem pemantauan jaringan berkedip-kedip merah seperti pohon Natal yang sedang mengalami serangan panik. Latensi melonjak. Paket data hilang di eter digital seperti kaus kaki di mesin cuci. Budi, dengan ketenangan seorang ahli bedah yang akan mengoperasi bom waktu, mulai melacak sumber masalah. Firewall? Aman. Router inti? Berfungsi (dengan keengganan khas mesin). Switch distribusi? Tampak normal, jika 'normal' bisa mendeskripsikan kotak logam berkedip yang harganya setara mobil keluarga kecil.

Setelah satu jam penuh klik mouse yang menegangkan dan gumaman teknis yang tidak akan dipahami oleh 99.8% populasi manusia (dan 0.2% sisanya mungkin hanya pura-pura paham), Budi menemukan biang keroknya. Itu bukan serangan siber canggih dari pesaing. Bukan pula malware jenis baru yang menyamar sebagai pembaruan perangkat lunak antivirus. Sumber masalahnya... sebuah perangkat tak dikenal yang terhubung ke Port 47b di Rak Server Zeta-Prime.

## Eksibit A: Sebuah Buku Bergambar

Dengan langkah hati-hati seorang penjinak bom mendekati paket mencurigakan (yang dalam kasus ini, memang mencurigakan), Budi mendekati Rak Zeta-Prime. Di antara lautan kabel ethernet berwarna abu-abu kusam dan lampu LED hijau yang berkedip monoton, ada sesuatu yang sangat, sangat tidak pada tempatnya. Terhubung ke Port 47b melalui kabel USB berwarna pelangi yang tampak dijahit tangan dengan benang emas adalah... sebuah buku.

Bukan sembarang buku. Bukan manual server setebal batu bata atau katalog suku cadang jaringan. Itu adalah buku bergambar anak-anak, sampulnya tebal berlaminasi, dengan judul cerah ceria: *Petualangan Kiki Si Kabel Baik Hati*. Di sampulnya, gambar seekor kabel antropomorfik dengan senyum lebar dan mata besar sedang melambai riang.

Budi berdiri mematung. Otaknya, yang terlatih untuk memproses diagram topologi jaringan dan protokol TCP/IP, mencoba mencerna informasi ini. Buku. Bergambar. Terhubung ke server inti. Menyebabkan kelumpuhan jaringan skala perusahaan. Ini tidak masuk akal. Ini seperti menemukan seekor penguin bermain banjo di tengah rapat dewan direksi. Absurd. Mustahil. Tapi di sana, benda itu nyata, terpasang dengan kokoh, lampu indikator di port 47b berkedip-kedip seirama dengan senyum si Kiki di sampul.

"Oke," gumam Budi pada dirinya sendiri, mencoba menerapkan logika pada situasi yang jelas-jelas telah meninggalkan logika di pintu masuk ruang server. "Ini pasti semacam *hardware interface* eksperimental yang disamarkan. Mungkin dari Divisi R&D? Atau... sabotase industri yang sangat aneh?" Dia mengeluarkan ponselnya, siap melaporkan temuan anomali tingkat 'Saya Mungkin Perlu Cuti Panjang' ini.

"Halo, *Helpdesk*? Budi di sini. Ya, dari Jaringan. Ada anomali di Zeta-Prime... Ya, saya sudah cek log... Bukan, bukan *user error*. Saya menemukan... uh... perangkat keras tak dikenal terhubung ke port 47b." Ada jeda. "Deskripsinya? Yah... ini agak sulit dijelaskan... bentuknya seperti... buku bergambar."

Keheningan di ujung telepon begitu pekat, Budi bisa mendengar operator *helpdesk* mengunyah keripik kentang dari seberang gedung. "Buku... bergambar?" suara itu akhirnya bertanya, nadanya campuran antara tidak percaya dan curiga Budi sedang mabuk lem di ruang server. "Sudah coba di-restart... bukunya?"

Budi menarik napas dalam-dalam. "Tidak ada tombol restart di buku ini. Adanya gambar Kiki Si Kabel Baik Hati."

## Teori Konspirasi Kertas dan Kabel

Pak Herman, atasan Budi, tiba di ruang server dengan ekspresi wajah seseorang yang baru saja diberitahu bahwa anggaran departemennya akan dipotong untuk membeli mesin pembuat kopi baru yang bisa bicara (dalam bahasa Prancis). "Jadi, Budi," katanya, melirik buku itu dengan jijik seolah itu adalah kecoa bermutasi. "Apa ini? Lelucon dari divisi sebelah? Saya butuh jaringan ini kembali normal SEKARANG. Laporan kuartalan harus dikirim!"

"Saya tidak tahu, Pak," jawab Budi, merasa kewarasannya mulai menipis seperti lapisan ozon. "Tapi benda ini menyedot *bandwidth* seperti lubang hitam. Setiap kali saya coba isolasi port-nya, seluruh sistem malah melambat. Seolah-olah... buku ini *menginginkan* koneksi."

Pak Herman mendengus. "Buku tidak 'menginginkan' apa pun, Budi. Itu benda mati. Kertas dan lem. Cabut saja kabelnya!"

"Saya sudah coba, Pak. Tapi kabelnya seperti menyatu dengan port. Dan jujur saja, ada label kecil di belakangnya..." Budi membalik buku itu dengan hati-hati. "Tertulis: 'Properti Divisi Imajinasi Terapan - Jangan Dicabut Tanpa Formulir Z-7b'. Saya bahkan tidak tahu kita punya divisi itu."

"Divisi Imajinasi Terapan?" Pak Herman mengernyit. "Oh, itu pasti anak-anak desain grafis di lantai tiga. Mereka selalu punya nama aneh untuk proyek mereka. Abaikan saja. Cabut paksa!"

Saat itulah Pak Bejo, petugas kebersihan senior yang sepertinya sudah ada di gedung itu sejak zaman batu dan tahu lebih banyak tentang seluk-beluknya daripada siapa pun, muncul entah dari mana sambil mendorong troli pel. "Jangan dicabut, Mas Budi," katanya pelan, matanya yang bijak menatap buku itu. "Kabelnya harus bahagia."

Budi dan Pak Herman bertukar pandang. "Bahagia?" ulang Budi.

"Iya," angguk Pak Bejo. "Seperti Kiki di buku itu. Kalau kabelnya tidak bahagia, datanya tidak mau jalan lancar. Coba dibuka halaman terakhirnya."

Dengan perasaan absurd yang semakin menjadi-jadi, Budi membuka buku itu. Halaman-halamannya berisi gambar-gambar sederhana tentang Kiki si Kabel yang membantu perangkat elektronik, menghubungkan komputer, dan selalu tersenyum. Di halaman terakhir, Kiki sedang memegang konektor RJ45 dengan kedua 'tangannya', tersenyum lebih lebar dari sebelumnya, seolah baru saja memenangkan lotre data. Di bawah gambar itu, ada tulisan tangan kecil: "Koneksi Optimal Tercapai Saat Kiki Tersenyum Paling Lebar."

Sebuah bola lampu metaforis menyala di atas kepala Budi, meskipun cahayanya agak redup dan berkedip-kedip. Divisi Imajinasi Terapan. Kabel bahagia. Buku sebagai antarmuka. Ini gila. Ini benar-benar sinting. Tapi... jaringan memang bermasalah. Dan buku ini memang ada di sini.

"Mungkin..." Budi memulai, ragu-ragu. "Mungkin ini semacam... *bio-feedback interface* untuk manajemen jaringan? Menggunakan... ilustrasi... untuk mengatur aliran data?"

Pak Herman menatapnya seolah Budi baru saja mengusulkan untuk mengganti semua server dengan kentang. Tapi karena putus asa, dia hanya melambai. "Lakukan apa saja, Budi! Asal jaringan ini kembali normal sebelum jam makan siang!"

Dengan enggan, Budi mulai 'berinteraksi' dengan buku itu. Dia mengelus gambar Kiki di halaman terakhir. Anehnya, lampu indikator di Port 47b mulai berkedip lebih stabil. Dia membuka halaman di mana Kiki sedang 'beristirahat' (digulung rapi), dan latensi sedikit membaik. Dia mencoba menutup buku itu, dan alarm sistem kembali berbunyi nyaring.

Selama dua puluh menit berikutnya, Budi Santoso, Teknisi Jaringan Senior dengan sertifikasi Cisco dan pengalaman bertahun-tahun, menghabiskan waktunya membacakan cerita *Petualangan Kiki Si Kabel Baik Hati* dengan suara pelan kepada sebuah rak server, sesekali mengelus gambar kabel tersenyum di dalamnya. Perlahan tapi pasti, grafik jaringan di monitornya kembali ke warna hijau yang menenangkan. Kecepatan kembali normal. Paket data mengalir lancar.

Ketika semuanya stabil, Budi menatap buku itu, lalu ke tangannya, lalu ke Pak Bejo yang tersenyum penuh arti dari sudut ruangan. Dia tidak tahu harus merasa jenius, gila, atau hanya sangat, sangat lelah.

Dia menutup buku itu dengan hati-hati (memastikan Kiki tetap tersenyum di sampulnya) dan kembali ke mejanya untuk menulis laporan insiden yang paling sureal dalam sejarah PT Arsip Megah Digital Sentosa. Subjek: "Anomali Jaringan Disebabkan oleh Artefak Literatur Anak-Anak yang Sensitif Secara Emosional." Dia punya firasat, laporan ini akan membutuhkan lebih dari satu formulir Z-7b.

---
**Illustration:** "A stressed IT technician in a cold server room, looking utterly bewildered as he gently strokes a brightly colored children's book titled 'Petualangan Kiki Si Kabel Baik Hati'. The book is absurdly plugged into a server rack with a rainbow-colored USB cable that seems hand-stitched. Server lights blink rhythmically around him. In the background, a janitor leans on his mop, smiling knowingly. The overall mood is a mix of high-tech sterility and baffling, whimsical chaos."