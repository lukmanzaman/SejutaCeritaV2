# Slot Penuh Pikiran Menggantung

## Ketika Sistem Berkata Tidak Pada Biskuit

Barnaby Button menatap layar komputernya dengan ekspresi yang biasanya hanya diperuntukkan bagi teka-teki silang yang kolomnya lebih banyak daripada petunjuknya, atau ketika mencoba memahami mengapa kaus kakinya selalu menghilang satu pasang setiap kali dicuci. Layar itu menampilkan ZenithOS 8 (Edisi Alpukat Antusias), sistem operasi pesanan khusus yang menjalankan seluruh operasional Gedung Perkantoran Grimsbane & Kawan-Kawan, sebuah firma yang spesialisasinya begitu kabur sehingga bahkan para karyawannya pun tidak yakin apa yang sebenarnya mereka lakukan.

Masalahnya bukan pada ZenithOS yang *crash*. Oh, tidak. Itu terlalu biasa, terlalu dapat diprediksi. Masalahnya jauh lebih spesifik dan, terus terang, lebih mengganggu acara minum teh pagi. ZenithOS, dalam kebijaksanaannya yang algoritmik dan tak terduga, telah memutuskan bahwa kantor tersebut secara fisik *penuh*.

"Penuh?" ulang Barnaby pada monitor, seolah-olah monitor itu akan memberikan penjelasan logis. Monitor itu, tentu saja, tidak menjawab. Ia hanya terus menampilkan pesan galat yang berkilauan lembut: `GALAT 773: Kapasitas Entitas Fisik Tercapai. Penambahan Item Ditolak. Saran: Pertimbangkan Minimalisme.`

Ini berarti tidak ada lagi barang yang bisa masuk ke gedung. Bukan hanya perabotan baru atau persediaan alat tulis dalam jumlah besar. Tidak. Ini berarti *semuanya*. Pensil baru yang dibawa Barnaby pagi itu? Ditolak di pintu depan oleh sistem keamanan otomatis yang kini patuh pada perintah ZenithOS, seolah pensil itu adalah agen spionase asing bersenjata lengkap. Biskuit jahe kesukaan Brenda dari Akuntansi? Tergeletak menyedihkan di trotoar luar, ditolak masuk karena dianggap "kontribusi material non-esensial yang melebihi batas toleransi struktural". Bahkan makan siang Barnaby – roti lapis keju dan acar yang tidak berbahaya – kini mendekam di loker keamanan, dikarantina sebagai "potensi pelanggaran inventaris".

"Ini konyol," gumam Barnaby.

"Apa yang konyol, Button?" Suara itu milik Reginald Pinter, manajer departemen Barnaby, seorang pria yang dasinya selalu tampak lebih bersemangat daripada dirinya. Reginald mendekat, wajahnya menunjukkan kekhawatiran yang tulus. "Sistem menolak donat saya pagi ini. *Donat*! Apa dunia sudah gila?"

"Sepertinya begitu, Pak Pinter," jawab Barnaby, menunjuk layar. "ZenithOS bilang kita sudah penuh."

"Penuh? Penuh apa? Kita bahkan baru saja membuang tiga lemari arsip minggu lalu! Seharusnya ada lebih banyak ruang, bukan lebih sedikit! Kecuali jika lemari arsip itu secara diam-diam mengandung lubang hitam mini, yang sejujurnya tidak akan mengejutkan saya mengingat pemasok kita."

## Daemon Inventaris yang Puitis (dan Pasif-Agresif)

Inti masalahnya, seperti yang perlahan-lahan mulai disadari Barnaby setelah menggali melalui lapisan menu ZenithOS yang menyerupai labirin Escher yang dirancang oleh birokrat yang mabuk, terletak pada modul yang disebut "Pengelola Inventaris Realitas Terpadu" atau PIRT. Modul ini tidak hanya melacak aset digital; ia melacak *setiap objek fisik* di dalam gedung, mulai dari penjepit kertas hingga, tampaknya, debu di ambang jendela. Antarmukanya, anehnya, terlihat seperti layar inventaris dari permainan video petualangan fantasi tahun 1990-an, lengkap dengan slot-slot kecil dan ikon piksel yang tidak jelas.

Setiap karyawan memiliki "slot inventaris pribadi" yang terhubung dengan lencana ID mereka, dan gedung itu sendiri memiliki "inventaris komunal". Menurut PIRT, inventaris komunal inilah yang mencapai batas maksimalnya.

Untuk berkomunikasi dengan PIRT, seseorang harus berinteraksi dengan subrutinnya yang dikenal sebagai "Daemon Inventaris". Dan Daemon ini hanya berkomunikasi melalui Haiku. Haiku yang pasif-agresif.

Barnaby mengetikkan permintaan: `Tampilkan item yang memakan ruang terbanyak.`

Beberapa saat kemudian, layar menampilkan respons dalam font hijau yang menenangkan:

*Beban tak terlihat,*
*Menekan ruang yang ada,*
*Kosong namun berat.*

"Sangat membantu," gerutu Barnaby. Ia mencoba lagi: `Berikan daftar inventaris komunal.`

Layar berkedip.

*Stapler, cangkir teh,*
*Debu menari di sudut,*
*Resah tak bernama.*

"Resah tak bernama?" Barnaby mengernyit. Ia menggulir daftar inventaris komunal yang panjangnya mengerikan. Ada item-item yang bisa diduga: "Komputer Meja (Jumlah: 47)", "Tanaman Hias (Jenis: Pakis Asparagus, Kondisi: Sedih)", "Penjepit Kertas (Estimasi: Tak Terhitung)". Tapi kemudian, di bagian paling bawah, terselip di antara "Sisa Kue Ulang Tahun (Kedaluwarsa)" dan "Stok Kopi Instan Darurat", ada satu entri yang aneh:

`Item: Kegelisahan Eksistensial Ringan (1 Unit)`
`Ukuran Slot: Tidak Terdefinisi (Besar)`
`Ikon: Spiral Kusut yang Bingung`
`Tanggal Akuisisi: 17 Oktober 1998`
`Catatan: Ditemukan di bawah meja rapat setelah sesi brainstorming yang sangat panjang.`

Barnaby menatap ikon spiral kusut itu. Itu memang terlihat sangat gelisah. Satu unit Kegelisahan Eksistensial Ringan, yang diperoleh hampir seperempat abad yang lalu, rupanya memakan sebagian besar ruang inventaris kantor. Ini menjelaskan banyak hal, pikir Barnaby, terutama suasana hati umum di lantai tiga setiap Senin pagi.

"Pak Pinter," panggil Barnaby. "Saya pikir saya menemukan masalahnya."

## Operasi Pengusiran Kegelisahan

Reginald Pinter mendekat dan mencondongkan tubuh ke layar. "Kegelisahan Eksistensial Ringan? Apa-apaan ini? Siapa yang menginventarisir *itu*?"

"Catatannya bilang dari tahun '98," kata Barnaby. "Mungkin saat itu sistemnya masih baru dan seseorang... terlalu kreatif?"

"Kreatif atau terlalu banyak minum kopi," gumam Reginald. "Baiklah, Button. Hapus saja benda itu."

Ah, seandainya semudah itu. Tombol "Hapus" berwarna abu-abu. Ketika Barnaby mengarahkan kursor ke atasnya, muncul pesan tooltip: `Item Tipe 'Konsep Abstrak' tidak dapat dihapus secara permanen. Hanya dapat dipindahkan atau diklasifikasikan ulang.`

"Kita tidak bisa menghapusnya," lapor Barnaby. "Kita hanya bisa memindahkannya atau... mengklasifikasikannya ulang?"

"Pindahkan ke mana? Ke Departemen Keluhan? Mereka sudah punya cukup banyak," kata Reginald, mengusap dahinya. "Klasifikasikan ulang sebagai apa? Peralatan Kantor?"

Barnaby mencoba berinteraksi dengan Daemon Inventaris lagi: `Saran klasifikasi ulang untuk 'Kegelisahan Eksistensial Ringan'.`

Responsnya datang dengan cepat:

*Beban pikiranmu,*
*Bisa jadi hiasan meja,*
*Seni yang aneh.*

"Hiasan meja?" ulang Barnaby, tidak percaya. "Daemon menyarankan kita mengklasifikasikannya sebagai seni?"

Reginald tampak berpikir sejenak. "Yah, terus terang, itu mungkin akan lebih menarik daripada lukisan pemandangan generik di lobi. Baiklah, Button. Lakukan. Klasifikasikan ulang Kegelisahan Eksistensial itu sebagai 'Dekorasi Kantor (Abstrak)'. Mari kita lihat apakah itu berhasil."

Dengan beberapa klik yang ragu-ragu, Barnaby membuka properti item "Kegelisahan Eksistensial Ringan", mengubah kategorinya menjadi "Dekorasi Kantor (Abstrak)", dan menekan "Simpan". Ada jeda sesaat, di mana satu-satunya suara adalah dengungan rendah server di sudut dan detak jantung Barnaby yang sedikit dipercepat.

Kemudian, layar inventaris berkedip. Bilah status "Kapasitas Komunal" turun dari 100% menjadi 87%. Pesan galat `GALAT 773` menghilang.

Dan di saat yang bersamaan, terdengar bunyi *plop* lembut dari meja Reginald Pinter. Di sana, di tempat yang sebelumnya kosong, kini tergeletak sebuah biskuit jahe tunggal.

Reginald menatap biskuit itu, lalu ke layar, lalu kembali ke biskuit. Senyum perlahan merekah di wajahnya. "Button," katanya dengan nada penuh kekaguman. "Anda jenius."

Barnaby hanya bisa mengangkat bahu. Di suatu tempat di dalam sirkuit ZenithOS 8, Daemon Inventaris mungkin sedang menyusun Haiku baru:

*Biskuit muncul,*
*Ruang kini telah tersedia,*
*Absurditas menang.*

Setidaknya, Barnaby berharap begitu. Ia masih harus mengambil roti lapisnya dari karantina.

---
**Illustration:** "A bewildered office worker named Barnaby staring at a bizarre 90s RPG-style inventory screen on his computer monitor. The screen shows an item labeled 'Mild Existential Dread' with an icon of a confused, tangled slinky, taking up most of the inventory space. In the background, his flustered manager, Reginald Pinter, has a stapler inexplicably stuck to his forehead, looking utterly confused. The office setting should look mundane but slightly off-kilter."