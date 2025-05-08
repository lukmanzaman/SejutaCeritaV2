# Tatanan Gaya Bawah Permukaan

## Entitas Tak Terduga Bernama Budi

Budi Santoso adalah seorang pengembang web, spesifiknya di bagian *frontend*, yang berarti tugasnya adalah membuat situs web terlihat... yah, seperti situs web, bukan sekumpulan teks acak yang muntah ke layar. Dia bekerja untuk Pemerintah Kota Megapolitan Jaya, sebuah entitas yang terkenal lebih karena formulirnya yang membingungkan daripada inovasi digitalnya. Pekerjaan Budi belakangan ini adalah mimpi buruk berselimut kode. Situs web baru Pemkot, yang digadang-gadang sebagai lompatan kuantum menuju era digital (meskipun lebih mirip lompatan kikuk di atas keyboard yang lengket), sedang mengalami pemberontakan gaya.

Elemen-elemen di halaman itu tampaknya memiliki kehendak sendiri. Sebuah kotak berita penting (`<div class="berita-utama">`) bersikeras untuk tampil *di atas* logo kota (`<img id="logo-kota">`), seolah-olah berita tentang peresmian taman bermain baru lebih vital daripada lambang kebesaran Megapolitan Jaya itu sendiri. Teks pada kolom samping (`<aside>`) memutuskan bahwa batas kolom hanyalah saran, dan dengan riang gembira meluber ke area konten utama (`<main>`), menciptakan tumpang tindih informasi yang membuat kepala pening. Dan yang paling meresahkan, warna latar belakang seluruh halaman (`<body>`) kadang-kadang, tanpa peringatan, berubah menjadi hijau neon yang menyilaukan (`#00FF00`), seolah-olah situs itu sedang mencoba berkomunikasi dalam bahasa alien atau sekadar merayakan Hari St. Patrick setiap hari.

"Ini pasti masalah `z-index`," gumam Budi pada layar monitornya yang menampilkan ratusan baris kode CSS. "Atau mungkin `position: absolute` yang lepas kendali. Atau... atau mungkin situs ini memang benci padaku." Atasannya, Pak Harjono, seorang pria yang pemahamannya tentang teknologi terbatas pada kemampuan menyalakan komputer dan mengirim email dengan subjek huruf kapital semua, punya pandangan lebih sederhana: "BUDI, PERBAIKI SEKARANG! SAYA TIDAK MAU LIHAT WARNA HIJAU MENYALA ITU LAGI SAAT RAPAT DENGAN WALIKOTA!"

## Filsafat Aliran Bawah Tanah Pak Jajang

Di belahan dunia lain Megapolitan Jaya, tepatnya beberapa meter di bawah permukaan aspal yang retak-retak, Pak Jajang sedang merenungkan aliran kehidupan, atau lebih tepatnya, aliran air limbah. Pak Jajang adalah veteran petugas pemeliharaan gorong-gorong, seorang filsuf tak diakui yang melihat pipa-pipa berkarat dan endapan lumpur sebagai metafora kompleksitas eksistensi urban. Baginya, gorong-gorong bukanlah sekadar saluran pembuangan, melainkan "struktur *backend* peradaban", urat nadi tersembunyi yang memastikan kota tidak tenggelam dalam produk sampingannya sendiri.

Namun, belakangan ini, "struktur backend" itu bertingkah aneh. Air yang seharusnya mengalir tenang menuju instalasi pengolahan malah dilaporkan berbalik arah di beberapa titik, seolah-olah memutuskan untuk mengunjungi kembali sumbernya. Di distrik bisnis, air mancur dadakan muncul dari penutup gorong-gorong yang sebelumnya damai. Dan di area perumahan elite, beberapa warga mengeluh toilet mereka mengeluarkan suara gemericik aneh, seolah sedang mencoba menyanyikan lagu mars.

"Alirannya tidak sinkron," gumam Pak Jajang sambil menatap ke dalam lubang gorong-gorong yang menganga gelap, baunya menusuk hidung seperti kritik pedas. "Ada yang mengganggu hierarki. Mungkin ada 'sampah prioritas tinggi' yang menyumbat di titik kritis."

## Pertemuan Dua Dunia yang Lembab

Takdir, atau mungkin hanya kebetulan jam makan siang yang buruk, mempertemukan Budi dan Pak Jajang. Budi, yang perlu menjernihkan pikiran dari kode CSS yang memberontak, berjalan tanpa tujuan dan berhenti di dekat lubang gorong-gorong tempat Pak Jajang sedang bekerja, lebih tepatnya, merenung. Laptop Budi masih menyala di pangkuannya, menampilkan kekacauan hijau neon di layar.

"Permisi, Pak," kata Budi, otaknya masih terjebak dalam mode *debugging*. "Saya sedang punya masalah dengan *layout*... elemennya tumpang tindih. Seperti air di sini, mungkin? Harusnya mengalir terpisah, tapi malah bertumpuk."

Pak Jajang mengangkat kepalanya perlahan, matanya menyipit menatap Budi, lalu ke layar laptopnya. "Ah, anak muda. Masalah aliran, ya? Itu sering terjadi kalau ada yang memaksakan kehendak. Kau harus menghormati 'struktur induk'. Jangan paksakan elemenmu melayang (`float`) kalau jalurnya (`parent container`) tidak mendukung. Dan soal tumpang tindih (`overlap`)... itu jelas ada yang salah dengan prioritasnya (`z-index`, mungkin?). Yang di atas harusnya benar-benar di atas, kecuali ada aturan khusus (`!important`) yang mengganggunya."

Budi ternganga. Pak Jajang, sang filsuf gorong-gorong, baru saja memberikan nasihat *debugging* CSS paling aneh namun paling masuk akal yang pernah didengarnya. "Struktur induk... `float`... `z-index`... `!important`!" seru Budi. "Bapak jenius!"

Pak Jajang hanya tersenyum tipis. "Itu hanya logika aliran, Nak. Berlaku di mana saja, di atas maupun di bawah tanah."

Kembali ke mejanya, Budi menerapkan "filsafat gorong-gorong" Pak Jajang. Dia mengatur `z-index` berdasarkan "kedalaman" elemen di struktur HTML. Dia mengubah `float` beberapa elemen agar "mengalir" lebih alami. Dia bahkan menambahkan beberapa `!important` pada aturan warna latar, berpikir itu akan "memprioritaskan" warna yang benar.

Anehnya, setiap kali Budi menekan tombol *Save* dan perambannya me-*refresh* halaman *staging*, telepon di kantor Pemkot berdering lebih kencang. Laporan baru masuk: air di gorong-gorong dekat Balai Kota tiba-tiba menyembur hebat ke kanan jalan (bersamaan dengan Budi menerapkan `float: right;` pada sebuah *banner*). Lalu, tekanan air di seluruh distrik perumahan mendadak turun drastis (saat Budi mencoba mengganti warna latar hijau neon menjadi biru kalem dengan `!important`). Koneksi itu terlalu aneh untuk diabaikan, bahkan untuk logika Budi yang sudah terbiasa dengan keanehan kode.

## Momen Pencerahan yang Basah dan Berkabel

Puncaknya terjadi beberapa hari kemudian. Budi, didorong oleh rasa penasaran yang ganjil dan firasat buruk, membawa laptopnya ke dekat lokasi gorong-gorong yang paling bermasalah, tempat Pak Jajang sedang berjibaku dengan semburan air yang tak menentu, mirip *pop-up* iklan yang muncul tiba-tiba.

"Saya tidak mengerti!" teriak Budi pada laptopnya, jari-jarinya menari panik di atas keyboard. "Kenapa properti `display: none;` malah membuat air di sini menyembur lebih kencang?!"

"Ini bukan soal 'display', Nak!" balas Pak Jajang, basah kuyup. "Ini soal katup prioritas! Ada yang memerintahnya buka tutup seenaknya!"

Tepat pada saat itu, sebuah mobil dinas berhenti mendadak. Seorang wanita berseragam teknisi kota, dengan wajah panik dan rambut acak-acakan, melompat keluar. Namanya Ibu Ratna, Kepala Divisi Infrastruktur Digital dan Sanitasi Terpadu (sebuah nama jabatan yang terdengar seperti hasil rapat komite yang terlalu lama).

"Stop! Jangan sentuh apa-apa!" teriak Ibu Ratna, menunjuk laptop Budi dan kemudian ke lubang gorong-gorong. "Kami baru menemukannya! Ada... ada *bug*."

Budi dan Pak Jajang bertukar pandang. *Bug*?

"Sistem kontrol katup air digital gorong-gorong yang baru," jelas Ibu Ratna, terengah-engah. "Entah bagaimana, *endpoint* API-nya terhubung ke *server staging* situs web baru Pemkot! Setiap perubahan CSS yang Anda *deploy* untuk *live preview*..." dia menunjuk Budi, "...secara keliru diterjemahkan oleh sistem kontrol sebagai perintah langsung ke katup-katup di seluruh kota!"

Keheningan melanda, hanya terganggu oleh suara gemericik air dari gorong-gorong yang kini tampak sangat bersalah.

"Jadi," kata Budi perlahan, otaknya mencoba memproses informasi absurd ini. "Saat saya mengatur `z-index: 999;` untuk logo..."

"...Anda secara tidak sengaja memberi prioritas tertinggi pada katup pembuangan utama di bawah Balai Kota," sela Ibu Ratna.

"Dan `float: right;`..."

"...membuat katup pengarah di persimpangan ini membuka aliran ke kanan jalan."

"Dan `background-color: #00FF00 !important;`..."

"...itu... itu entah bagaimana menyebabkan lonjakan tekanan di sistem karena nilai hex-nya dianggap sebagai parameter tekanan abnormal oleh *parser* yang salah konfigurasi. Dan `!important` membuat katup itu mengabaikan sensor keamanan!" Ibu Ratna memijat pelipisnya. "Ini mungkin kesalahan konfigurasi paling monumental dalam sejarah pekerjaan umum."

## Normalisasi Aliran dan Karir

"Cepat!" kata Ibu Ratna pada Budi. "Kembalikan CSS-nya ke *default*! Atau hapus semua *styling*!"

Dengan tangan gemetar, Budi mengetik perintah paling drastis dalam kamus CSS:
```css
/* Tombol Panik Darurat Infrastruktur Kota */
* {
  all: unset !important;
}
```
Dia menekan *Enter*. Di layar laptopnya, situs web Pemkot berubah menjadi halaman putih polos dengan teks hitam standar, seperti dokumen Word yang belum diformat. Serentak, semburan air dari gorong-gorong di depan mereka mereda menjadi aliran tenang. Suara gemericik aneh dari dalam lubang menghilang. Di kejauhan, sirene mobil pemadam kebakaran yang tadinya meraung-raung perlahan-lahan senyap.

Pak Jajang hanya bisa menggelengkan kepala. "Zaman sekarang," gumamnya, "ketikan di komputer bisa bikin banjir betulan. Filosofi aliran sudah tidak relevan lagi."

Budi tidak dipecat. Bagaimanapun, dia secara tidak sengaja telah mengungkap *bug* infrastruktur kritis. Namun, dia juga tidak mendapat promosi. Dia dipindahkan ke bagian arsip, menyusun dokumen fisik, jauh dari *keyboard* mana pun yang mungkin terhubung ke sistem vital kota. Situs web Pemkot untuk sementara waktu dibiarkan tampil minimalis, dengan catatan kecil di bagian bawah: "Mohon maaf atas ketidaknyamanan visual, kami sedang melakukan penyesuaian infrastruktur backend dan frontend secara bersamaan." Sebuah penjelasan yang, secara teknis, sangat akurat namun sama sekali tidak menjelaskan apa pun.

---
**Illustration:** "A frantic web developer sitting cross-legged on a sidewalk next to an open manhole, furiously typing CSS code on a glowing laptop. Water is erratically spraying out of the manhole, splashing onto a bewildered, elderly sanitation worker in a raincoat who is holding a wrench and looking utterly confused. The laptop screen shows chaotic, overlapping website elements and bright neon green background color."