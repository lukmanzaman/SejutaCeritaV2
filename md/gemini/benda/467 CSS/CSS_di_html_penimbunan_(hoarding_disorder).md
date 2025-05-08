# Kode Kasih Sayang Pak Basuki

## Halaman Yang Tak Pernah Selesai Dimuat

Di sebuah jalan yang namanya terdengar seperti seseorang bersin saat mencoba mengucapkan alfabet, berdirilah sebuah rumah yang lebih mirip gudang konsep sebuah situs web yang gagal daripada tempat tinggal. Rumah itu milik Pak Basuki, seorang pria yang usianya bisa diperdebatkan—antara "sudah cukup tua untuk mengingat dinosaurus secara pribadi" dan "baru saja melewati masa garansi pabrik". Rumahnya adalah manifestasi fisik dari apa yang terjadi jika Anda membiarkan seribu tab browser terbuka terlalu lama di otak Anda: penuh sesak, tumpang tindih, dan secara fundamental tidak mungkin dinavigasi tanpa peta atau pemandu sorak yang sangat antusias.

Inilah yang dihadapi Andi, seorang pemuda dengan kacamata tebal dan optimisme yang belum teruji oleh kenyataan pahit dunia penimbunan kompulsif. Andi adalah seorang *web developer*, profesi yang membuatnya terbiasa dengan kekacauan terstruktur. Namun, kekacauan di rumah Pak Basuki berada pada level yang berbeda. Ini bukan sekadar `<div>` dalam `<div>`; ini adalah `<meta>` tag yang bersarang di dalam `<script>` yang rusak, semuanya dibungkus dalam `<blink>` tag yang seharusnya sudah punah.

"Selamat datang di... eh... kediaman saya," kata Pak Basuki, menyibak tirai manik-manik yang terbuat dari tutup botol soda bekas dan disket komputer era 90-an. "Anggap saja ini *homepage*."

Andi mencoba tersenyum, tetapi otot wajahnya sepertinya sedang melakukan *debugging* internal. "Terima kasih, Pak. Saya Andi, dari... eh... 'Inisiatif Merapikan Struktur Kehidupan'." Nama yang agak megah untuk layanan sosial tingkat kecamatan, tapi Andi merasa itu terdengar lebih *profesional*.

"Ah, ya! Sang *validator*!" seru Pak Basuki dengan gembira. "Anda datang untuk memeriksa *markup* saya, bukan? Silakan masuk, tapi hati-hati dengan *margin* di sebelah kiri. Agak sempit."

Andi melangkah masuk, nyaris tersandung tumpukan majalah *Tempo* edisi 1983 yang diberi label tulisan tangan: `<section id="referensi-historis" class="penting jangan-dibuang prioritas-tinggi">`.

## Memahami Stylesheet Kehidupan

Tugas Andi sederhana: membantu Pak Basuki mengurangi volume barang yang, menurut definisi klinis, sudah melampaui batas kewajaran dan memasuki ranah "bisa membuat petugas pemadam kebakaran menangis". Namun, Pak Basuki punya pandangan lain. Baginya, rumahnya bukanlah tumpukan sampah acak; itu adalah sebuah Dokumen Objek Model (DOM) yang kompleks, diatur oleh serangkaian aturan *Cascading Style Sheets* (CSS) yang hanya dia yang mengerti.

"Lihat tumpukan koran ini?" Pak Basuki menunjuk gunung kertas setinggi pinggang. "Ini bukan sekadar koran. Ini adalah `<div class="berita-kemarin float-left padding-top-10px">`. Posisinya sangat penting untuk *layout* keseluruhan ruangan."

Andi, yang otaknya secara otomatis mencoba memvisualisasikan ini dalam kode, merasa pusing. "Tapi, Pak... ini menghalangi akses ke jendela. Bagaimana jika ada..."

"Ah, *z-index*!" potong Pak Basuki. "Saya sudah memikirkannya. Jendela itu punya `z-index: -1;`. Secara teknis, dia ada di belakang tumpukan koran. Jadi, tidak menghalangi."

Logika itu begitu absurd namun disampaikan dengan keyakinan seorang arsitek sistem senior sehingga Andi hanya bisa mengangguk pelan, seraya otaknya mengirimkan pesan *error 404: Sanity Not Found*.

Hari-hari berikutnya adalah pelajaran intensif tentang CSS versi Pak Basuki. Andi belajar bahwa tumpukan botol plastik kosong adalah `ul.wadah-potensial li { display: inline-block; border: 1px dotted #ccc; }`. Kumpulan remot TV rusak adalah `<nav id="kontrol-masa-lalu" style="opacity: 0.5; pointer-events: none;">`. Dan koleksi sendal jepit sebelah adalah `footer.elemen-pasangan-hilang span::before { content: "?"; color: red; }`.

Pak Basuki bahkan memiliki 'stylesheet' tulisan tangan di buku catatan tebal, penuh dengan aturan-aturan seperti:
```css
/* Aturan Umum Rumah Basuki v3.14 */
body.rumah-basuki {
  font-family: "Tulisan Tangan Nenek", cursive;
  background-image: url('wallpaper-dinding-motif-bata-luntur.jpg'); /* Tidak bisa diganti */
  max-width: 80%; /* Agar tidak terlalu meluber ke tetangga */
  margin: auto; /* Secara teoritis terpusat */
}

.barang-kenangan-istri {
  position: absolute; /* Tidak boleh dipindah! */
  top: 10px;
  right: 10px;
  border: 5px solid gold !important; /* Sangat Penting! */
}

#tumpukan-misterius-pojok {
  display: none; /* Kecuali kalau ada tamu penting atau petugas pajak */
}
```

Andi menemukan dirinya terjebak. Setiap kali dia menyarankan membuang sesuatu—katakanlah, sebuah kaleng biskuit berkarat berisi kancing—Pak Basuki akan membuka buku catatannya dan menjelaskan mengapa elemen `div.kaleng-kancing#penyimpanan-strategis` memiliki `position: relative;` yang krusial untuk menjaga *integritas struktural* tumpukan di sebelahnya.

## Konflik Selector dan Resolusi Render

Masalah memuncak ketika Bu Retno, tetangga sebelah yang memiliki tingkat keingintahuan sebanding dengan kecepatan koneksi fiber optik, mencoba mengintervensi. "Pak Basuki! Tumpukan kardus di teras Anda sudah hampir masuk ke halaman saya!" serunya dari balik pagar.

"Itu bukan kardus biasa, Bu Retno!" balas Pak Basuki. "Itu adalah `<aside id="buffer-eksternal" class="butuh-refactoring">`! Dan *margin*-nya sudah saya set `auto`!"

"Saya tidak peduli *margin* apa itu! Itu menghalangi tukang pos!"

Andi mencoba menengahi, merasa seperti *JavaScript* yang mencoba mendamaikan *Internet Explorer 6* dengan *HTML5*. "Mungkin kita bisa... eh... *refactor* sedikit, Pak? Mengurangi *padding* atau..."

"Tidak bisa!" tegas Pak Basuki. "Struktur ini sudah *live* selama dua puluh tahun! Mengubah satu *selector* bisa merusak keseluruhan *render*!"

Saat itulah Andi melihatnya. Di sudut ruangan, terselip di antara tumpukan buku resep masakan era kolonial dan sebuah radio transistor yang mungkin pernah menangkap siaran proklamasi, ada sebuah kotak kayu kecil. Kotak itu tampak biasa saja, tetapi di buku catatan Pak Basuki, ada entri khusus:
```css
#kotak-kenangan-utama.sangat-pribadi {
  visibility: hidden;
  transition: all 0.5s ease-in-out; /* Jangan disentuh tanpa izin eksplisit */
  /* Ini adalah inti dari segalanya */
}
```
Andi menyadari sesuatu. Ini bukan sekadar hoarding. Ini adalah sistem pengarsipan emosional yang rumit, sebuah *database* kenangan yang dibangun dengan logika CSS yang bengkok. Setiap barang, setiap tumpukan, adalah *anchor* ke masa lalu, terutama kenangan tentang mendiang istrinya. Tumpukan koran itu? Berisi berita hari pernikahan mereka. Botol plastik? Sisa piknik keluarga terakhir. Kaleng kancing? Kancing dari baju favorit istrinya. CSS ini bukan untuk mengatur barang; ini untuk mengatur duka dan memori.

Andi mengambil napas dalam. Misi 'membersihkan' berubah. Ini bukan tentang menghapus *file*; ini tentang mengoptimalkan *kode*.

"Pak," kata Andi pelan. "Bagaimana kalau kita tidak menghapus elemen, tapi kita buat *stylesheet* baru? Versi yang lebih *responsive*? Kita bisa gunakan *Flexbox* atau *Grid* untuk menata ulang sedikit, membuat jalur evakuasi yang jelas, mungkin menambahkan *media queries* untuk situasi darurat?"

Pak Basuki menatap Andi, matanya yang biasanya berkilat aneh kini tampak merenung. "Maksudmu... *refactoring* tanpa kehilangan data inti?"

"Tepat," kata Andi. "Kita bisa membuat *child theme* untuk rumah ini. Menjaga struktur inti Anda tetap utuh, tapi membuatnya lebih... *user-friendly*."

## Komentar Kode di Akhir Halaman

Proses 'refactoring' memakan waktu berminggu-minggu. Andi tidak membuang banyak barang, tetapi dia membantu Pak Basuki mengelompokkan ulang, memberi label yang lebih jelas (dengan sintaks CSS yang 'valid' menurut standar Pak Basuki), dan memastikan jalur utama rumah bisa dilalui tanpa memerlukan kemampuan parkour. Mereka bahkan membuat 'dokumentasi' baru.

Bu Retno masih suka mengintip, tapi sekarang lebih karena penasaran daripada kesal. Rumah Pak Basuki masih penuh, tetapi entah bagaimana terasa lebih 'terstruktur'. Mungkin tidak akan lolos validasi W3C, tapi setidaknya sekarang ada kemungkinan kecil tukang pos bisa mencapai pintu depan.

Andi duduk di kursi goyang (yang sekarang memiliki `id="kursi-refleksi"` dan `animation: rock 10s infinite linear;`), menyesap teh melati dari cangkir retak (`class="wadah-minum vintage perlu-hati-hati"`). Dia memandang sekeliling pada kekacauan yang tertata rapi itu, pada sistem logika pribadi yang dibangun untuk menampung beban hati. Mungkin, pikirnya, setiap orang memiliki *stylesheet* internal mereka sendiri, penuh dengan aturan aneh, *hacks*, dan `!important` yang hanya masuk akal bagi mereka. Dan mungkin, tugas kita bukanlah untuk menghapusnya, tapi hanya membantu menambahkan beberapa komentar kode agar lebih mudah dibaca.

---
**Illustration:** "A slightly overwhelmed young man wearing thick glasses sits amidst towering, teetering stacks of junk labeled with CSS code tags like `<div class="old-newspapers important">` and `<ul class="bottle-collection">`. An elderly man beams proudly beside him, holding a tattered notebook labeled 'Master Stylesheet'. The room is chaotic yet strangely organized according to some bizarre logic. Outside the window, a curious neighbor peeks over the fence. The style should be whimsical and absurd, reminiscent of cartoon physics defying gravity."