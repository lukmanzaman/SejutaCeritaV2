# Perang Dingin Penataan Margin Rak Buku

## Sebuah Divisi Bernama Kekacauan

Budi menatap deretan rak buku di Sektor 7G Perpustakaan Kota Tua dengan intensitas yang biasanya hanya diperuntukkan bagi kode yang menolak untuk di-debug pada pukul tiga pagi. Rak-rak kayu berwarna mahoni kusam itu, yang menampung koleksi Fiksi Ilmiah dan Fantasi (sebuah penggabungan yang selalu dianggap Budi sebagai pelanggaran prinsip pemisahan konten yang paling mendasar), tampak… salah. Bukan salah dalam artian miring atau reyot, meskipun beberapa bagian memang menunjukkan tanda-tanda kelelahan struktural yang mengkhawatirkan. Tidak, ini adalah kesalahan yang lebih halus, lebih *stylistic*.

"Marginnya," gumam Budi pada dirinya sendiri, mengabaikan tatapan heran seorang pengunjung yang sedang mencari buku panduan merajut pola sweter untuk kucing Sphynx-nya. "Margin antar blok buku ini benar-benar kacau. Dan padding di dalam setiap 'shelf-container' ini tidak konsisten sama sekali."

Budi, seorang Pustakawan Junior yang baru dua bulan lalu menyelesaikan kursus kilat "HTML & CSS untuk Manekin Perpustakaan", telah mengembangkan kebiasaan yang agak mengganggu: melihat dunia melalui kerangka kerja Cascading Style Sheets. Baginya, rak buku bukanlah sekadar tempat menyimpan buku; itu adalah `div` besar yang berisi `ul` (unordered list) dari `li` (list item, alias buku), masing-masing dengan properti `border`, `padding`, dan `margin`-nya sendiri. Dan saat ini, properti visual Sektor 7G benar-benar melanggar setiap kaidah desain yang pernah ia pelajari dari tutorial video berdurasi 15 menit di YouTube.

## Konflik Properti Visual

Masalah ini memuncak ketika Pak Herman, Kepala Pustakawan yang rambutnya sudah menyerah pada gravitasi jauh sebelum internet ditemukan, melakukan inspeksi rutin. Pak Herman adalah penganut setia Sistem Klasifikasi Desimal Dewey, sebuah sistem yang baginya adalah puncak keteraturan universal, setara dengan hukum termodinamika atau resep rahasia rendang neneknya.

"Budi!" suara Pak Herman menggelegar, memantul dari langit-langit tinggi perpustakaan yang penuh debu bersejarah (dan mungkin spora jamur langka). "Kenapa buku-buku Asimov ini kau tumpuk di atas kertas HVS? Dan mengapa ada celah selebar dua jari di antara *Foundation* dan *I, Robot*?"

Budi menarik napas dalam-dalam, mempersiapkan argumennya. "Itu bukan celah biasa, Pak. Itu `margin-bottom` yang saya terapkan secara manual. Buku *Foundation* edisi hardcover ini tingginya beda 3.7 milimeter dari *I, Robot* edisi paperback. Tanpa `margin-bottom` tambahan pada *I, Robot*, garis dasar teks di punggung buku tidak akan sejajar. Secara visual, itu sangat mengganggu. Ini merusak *vertical rhythm* dari keseluruhan `shelf-block`."

Pak Herman mengerjap. "Margin… vertikal… ritme? Budi, ini buku, bukan kode komputer atau tarian salsa. Kembalikan seperti semula. Sesuai urutan alfabetis penulis, lalu kronologis karya. Itu aturannya. Itu hukumnya!"

"Tapi Pak," Budi mencoba lagi, "jika kita anggap setiap rak sebagai `flex container`, kita bisa menggunakan `align-items: baseline;` untuk menyelaraskan item secara otomatis berdasarkan garis dasar teksnya! Atau setidaknya, kita bisa menerapkan `padding-top` yang berbeda untuk setiap buku agar bagian atasnya rata. Itu akan memberikan tampilan yang lebih bersih dan profesional pada antarmuka… maksud saya, rak."

Pak Herman memijat pelipisnya. "Antarmuka rak? Budi, kau sudah terlalu lama menatap layar monitor itu. Kembali bekerja. Pastikan semua buku dikembalikan sesuai nomor panggilnya. Dan singkirkan tumpukan kertas HVS itu!"

## Perang Dingin CSS vs Dewey

Sejak saat itu, dimulailah perang dingin yang sunyi namun intens di Sektor 7G. Setiap malam, setelah perpustakaan tutup, Budi akan menyelinap kembali dengan penggaris, selotip kertas, dan spidol permanen tipis. Dia mengukur jarak antar buku dengan presisi milimeter, mencoba menerapkan `grid system` imajiner. Buku-buku yang dianggapnya sebagai elemen penting diberi `z-index` mental yang lebih tinggi, ditempatkan di posisi yang lebih menonjol. Buku-buku yang lebih tipis atau sampulnya jelek diberi `opacity: 0.8;` (dengan cara diselipkan sedikit ke belakang).

Setiap pagi, Pak Herman akan datang lebih awal, mengembalikan semuanya ke keteraturan Dewey yang kaku. Buku-buku kembali berdempetan tanpa "padding", berbaris seperti tentara yang disiplin, mengabaikan sepenuhnya estetika "visual hierarchy" yang coba diterapkan Budi.

Bu Siska, pustakawan senior yang menghabiskan sebagian besar waktunya merajut atau membaca novel roman picisan di balik meja informasi, sesekali ikut campur dengan komentar yang anehnya relevan. "Mungkin masalahnya di *responsiveness* rak itu, Bud," katanya suatu hari, tanpa mengalihkan pandangan dari pola rajutan syal barunya. "Kalau layarnya… maksudku, ruangannya… menyempit, bukunya jadi berantakan. Coba pakai *media query*."

Budi hampir saja menjelaskan bahwa rak buku tidak memiliki viewport, tetapi kemudian menyadari absurditas percakapan itu dan memilih diam.

## Penemuan Komentar Tersembunyi

Klimaks terjadi ketika Budi, dalam usahanya menerapkan `float: right;` pada koleksi lengkap *Dune* (karena menurutnya, buku itu butuh "ruang negatif" di sekitarnya untuk menekankan kebesarannya), secara tidak sengaja menyenggol salah satu panel belakang rak. Panel itu terlepas sedikit, memperlihatkan secarik kertas verge kuning yang terlipat rapi, terjepit di antara kayu dan dinding.

Penasaran, Budi menariknya keluar. Itu adalah catatan tulisan tangan yang sudah pudar, disertai sketsa aneh rak buku tersebut. Bunyinya:

*Proyek Rak Buku Modular 'Harmonia Estetika'*
*Desainer: Profesor Alistair Finch (Pensiunan Fisikawan Partikel & Desainer Furnitur Amatir)*
*Konsep: Mengintegrasikan Golden Ratio (φ) dan Grid Fibonacci ke dalam penyimpanan buku fisik. Setiap shelf memiliki proporsi internal yang diatur oleh φ. Jarak antar shelf mengikuti deret Fibonacci. Material: Kayu Mahoni Daur Ulang (Kode: MH-ERR-01 - batch dengan densitas tidak merata).*
*Catatan Kaki: Kegagalan struktural minor pada joinery unit 7G. Distribusi berat tidak seimbang. Cenderung 'render' buku secara tidak konsisten. Mungkin butuh 'refactoring' atau `!important` pada sekrup penahan.*
*Peringatan: Jangan tempatkan beban berat (>5kg) pada `shelf-node` ganjil dari atas. Resiko `collapse`.*

Budi tercengang. Rak buku ini bukan sekadar rak buku biasa. Ini adalah eksperimen desain yang gagal, sebuah upaya gila untuk menerapkan prinsip matematika dan estetika digital ke dunia fisik, yang secara inheren cacat. `Render` buku secara tidak konsisten? `Collapse`? Ini menjelaskan segalanya! Kekacauan visual itu bukan karena penataan yang buruk, tapi karena rak itu sendiri memang dirancang dengan logika CSS-wannabe yang rusak!

Saat itulah Pak Herman muncul, wajahnya pucat pasi melihat catatan di tangan Budi.

"Ah," kata Pak Herman pelan, suaranya kehilangan nada otoritatifnya. "Kau menemukannya."

Ternyata, Pak Herman tahu tentang asal-usul rak aneh itu. Dia yang menyetujui pembeliannya sepuluh tahun lalu saat perpustakaan kekurangan dana, tergoda oleh harga murah dan janji "desain avant-garde" dari Profesor Finch yang eksentrik (dan kini sudah pindah ke Patagonia untuk beternak alpaka). Pak Herman terlalu malu untuk mengakui kesalahannya, jadi dia hanya berusaha keras membuat rak itu terlihat senormal mungkin dengan sistem Dewey-nya.

## Resolusi Dengan Sedikit !important

Setelah percakapan yang canggung, penuh dengan istilah pinjaman dari dunia web dan perpustakaan ("Jadi, `bug` ini sudah ada sejak `deployment` awal?" tanya Budi. "Ya, spesifikasinya memang `deprecated`," jawab Pak Herman), mereka mencapai gencatan senjata.

Budi diizinkan mengatur satu bagian kecil rak (yang strukturnya paling stabil) sesuai prinsip "CSS"-nya, sebagai "etalase fitur". Sisanya tetap mengikuti Dewey, tetapi dengan sedikit kelonggaran pada `padding` jika memang diperlukan untuk stabilitas buku. Pak Herman berjanji akan mengajukan anggaran untuk rak baru, meskipun dia pesimis itu akan disetujui ("Prioritas tahun ini adalah lisensi database pola migrasi belut air tawar," keluhnya).

Saat mereka sedang membereskan kekacauan terakhir, Bu Siska lewat sambil membawa seteko teh herbal. "Sudah beres konfliknya?" tanyanya ceria. "Solusi paling gampang kan tinggal kasih `display: none;` saja pada rak itu di katalog online. Kalau tidak terlihat, tidak ada masalah, kan?"

Budi dan Pak Herman saling pandang. Untuk sesaat, solusi absurd itu terdengar sangat menggoda.

---
**Illustration:** "An old, slightly crooked wooden bookshelf in a dusty library. One young librarian with glasses is meticulously measuring the tiny space between two sci-fi books with a ruler, looking frustrated. An older, grumpy librarian stands beside him, arms crossed, looking exasperated. Scattered around are sticky notes with CSS terms like 'margin: auto;', 'padding: 10px;', and 'float: right;' attached to books and shelves. In the background, another librarian knits calmly, oblivious to the 'CSS vs. Dewey' cold war happening right next to her. The overall mood is comically serious and slightly chaotic."