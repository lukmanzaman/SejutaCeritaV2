# Penutupan Tirai Piksel yang Megah

## Departemen Estetika Digital dan Perlengkapan Kantor

Di lantai tujuh gedung PT. Stapler Abadi Jaya, sebuah perusahaan yang dedikasinya pada alat penyatu kertas hanya bisa disaingi oleh ketidakpeduliannya pada apa pun yang terjadi setelah jam lima sore, duduklah Barnabas "Byte" Baskoro. Barnabas bukanlah sekadar pengembang web; ia adalah seorang *Maestro Cascading Style Sheets*, seorang *Artis Tata Letak Digital*, seorang pria yang percaya bahwa tag `<div>` yang ditempatkan dengan buruk adalah kejahatan terhadap kemanusiaan yang terorganisir.

Masalahnya, PT. Stapler Abadi Jaya tidak terlalu peduli pada seni. Mereka peduli pada stapler. Stapler besar, stapler kecil, stapler elektrik, isi stapler, bahkan alat pencabut isi stapler yang secara ironis meniadakan fungsi produk utama mereka. Situs web perusahaan, menurut Pak Hardiman, sang Manajer Divisi Penjualan dan Kadang-kadang IT, hanya butuh satu hal: tombol. Tombol untuk memesan stapler, tombol untuk melihat katalog stapler, dan, yang paling penting, tombol untuk keluar setelah selesai melihat stapler.

"Barnabas," kata Pak Hardiman suatu Selasa pagi yang cerah dan penuh aroma fotokopi, "Saya mau tombol 'Keluar'. Yang jelas. Merah, mungkin? Atau biru? Pokoknya, klik, lalu selesai. Kembali ke halaman login."

Barnabas nyaris tersedak kopinya, yang ironisnya disajikan dalam cangkir dengan logo PT. Stapler Abadi Jaya yang didesain dengan buruk (menggunakan Comic Sans, sebuah pelanggaran estetika yang Barnabas coba lupakan setiap hari). "Selesai, Pak? Begitu saja? Sebuah *penutupan* sesi pengguna, momen transisi penting dari interaksi digital kembali ke realitas analog yang membosankan, Anda ingin mereduksinya menjadi sekadar... *klik*?"

Pak Hardiman mengernyit. "Ya? Memangnya mau bagaimana lagi? Ada kembang api?"

Sebuah percikan ide menyala di mata Barnabas. "Bukan kembang api, Pak. Sesuatu yang lebih... *elegan*. Lebih... *bermakna*. Sebuah *dramatic exit*!"

"Dramatis?" Pak Hardiman tampak bingung. "Kita ini jual stapler, Barnabas. Bukan tiket pertunjukan opera."

"Justru itu, Pak!" seru Barnabas, berdiri dari kursinya, hampir menumpahkan kopi yang tersisa. "Setiap interaksi adalah sebuah pertunjukan! Setiap kunjungan ke situs kita adalah babak dalam narasi konsumen! Dan setiap 'Keluar' adalah penutupan tirai! Itu harus memiliki *gravitas*, Pak! Harus ada *pathos*!"

Pak Hardiman menghela napas. Dia sudah terbiasa dengan ledakan filosofis Barnabas tentang properti `margin` dan `padding`. "Baiklah, Barnabas. Terserah. Asal jangan pakai suara aneh atau bikin komputer saya lemot. Saya ada rapat soal strategi pemasaran isi stapler ukuran baru."

## Simfoni Selektor dan Animasi Keyframe

Dengan restu (atau lebih tepatnya, kelelahan) dari Pak Hardiman, Barnabas mengunci diri di kubikelnya, sebuah ruang yang lebih mirip kuil pemujaan kode daripada tempat kerja. Dia memutuskan bahwa pintu keluar digital ini akan menjadi mahakaryanya, sebuah monumen untuk CSS murni, tanpa campur tangan JavaScript yang dianggapnya sebagai jalan pintas yang tidak artistik.

Dia mulai dengan HTML. Bukan sekadar `<button>Logout</button>`. Oh, tidak. Itu terlalu... *mentah*. Dia membuat struktur `<div>` berlapis-lapis, masing-masing dengan kelas yang puitis seperti `.tirai-beludru-kiri`, `.kerlip-perpisahan-final`, dan `.gema-sesi-yang-hilang`. Tombol itu sendiri adalah sebuah `<button>` yang dibungkus dalam tiga `<span>`, hanya untuk memastikan presisi piksel yang absolut.

Lalu datanglah CSS-nya. File `style.css` membengkak seperti adonan roti yang diberi terlalu banyak ragi. Barnabas menggunakan setiap trik dalam buku dan beberapa yang dia ciptakan sendiri saat demam kafein jam 3 pagi.

Dia mendefinisikan variabel CSS:
```css
:root {
  --kecepatan-turun-tirai-final: 5s;
  --opasitas-gema-sesi-hilang: 0.1;
  --warna-latar-kehampaan-digital: #1a1a1a;
  --durasi-transisi-perpisahan-elemen: 1.5s ease-in-out;
}
```

Dia membuat animasi `@keyframes` yang rumit:
```css
@keyframes tiraiMenutup {
  0% { transform: translateX(0); }
  100% { transform: translateX(50%); } /* Untuk tirai kiri */
}

@keyframes elemenMenghilangPuitis {
  0% { opacity: 1; filter: blur(0); transform: scale(1); }
  100% { opacity: 0; filter: blur(10px); transform: scale(0.8); }
}
```

Dia menggunakan selektor `:hover` dan `:active` pada tombol logout untuk memicu transformasi di seluruh halaman. Ketika kursor melayang di atas tombol, semua elemen lain sedikit meredup, seolah menahan napas. Ketika tombol diklik:
1.  Latar belakang halaman memudar menjadi `--warna-latar-kehampaan-digital`.
2.  Semua konten halaman (`div`, `p`, `img`, bahkan logo PT. Stapler Abadi Jaya yang malang) memulai transisi `--durasi-transisi-perpisahan-elemen`, memudar dan sedikit mengecil seolah ditarik ke dalam singularitas digital (`elemenMenghilangPuitis`).
3.  Dua `<div>` besar (`.tirai-beludru-kiri` dan `.tirai-beludru-kanan`), yang sebelumnya tersembunyi di luar layar (`overflow: hidden` adalah sahabatnya), mulai bergerak perlahan dari sisi kiri dan kanan halaman, bertemu di tengah setelah `--kecepatan-turun-tirai-final` detik (`tiraiMenutup`). Tirai ini diberi gaya dengan `border` tebal dan `box-shadow` halus untuk mensimulasikan tekstur beludru.
4.  Tepat saat tirai bertemu, sebuah elemen `<span>` terakhir (`.pesan-perpisahan-epik`), yang diatur dengan `z-index` tertinggi, muncul di tengah dengan teks: "SESI ANDA TELAH BERAKHIR DENGAN KEHORMATAN." menggunakan font *serif* yang dramatis.

Seluruh proses memakan waktu sekitar tujuh detik. Tujuh detik kemegahan CSS murni.

## Presentasi dan Realitas yang Mengecewakan

"Sudah siap, Pak!" Barnabas mengumumkan dengan bangga seminggu kemudian, menyeret Pak Hardiman ke kubikelnya.

Pak Hardiman duduk dengan enggan. "Baiklah, tunjukkan."

Barnabas mengarahkan kursor ke tombol "Keluar" yang baru. Halaman meredup. Pak Hardiman sedikit tersentak. Barnabas mengklik. Latar belakang menghitam. Konten mulai memudar dan menyusut. Dua tirai virtual mulai merayap masuk dari sisi layar.

"Apa... apa ini?" tanya Pak Hardiman, matanya menyipit.

"Ini *dramatic exit*, Pak!" bisik Barnabas penuh semangat.

Tirai bertemu di tengah. Pesan epik muncul.

Hening.

Pak Hardiman menatap layar selama beberapa detik. Lalu dia menoleh ke Barnabas. "Jadi... tujuh detik untuk keluar? Barnabas, pelanggan kita mau beli stapler, bukan merenungkan kefanaan eksistensi digital mereka."

"Tapi estetikanya, Pak!"

"Estetika tidak bisa menyatukan dua lembar kertas," kata Pak Hardiman datar. "Bisa dibuat lebih cepat? Seperti... instan?"

"Instan?" Barnabas tampak terluka. "Itu seperti meminta Beethoven untuk meringkas Simfoni ke-9 menjadi satu nada!"

Di tengah perdebatan mereka, telepon berdering. Itu Bu Retno dari Akuntansi, suaranya panik. "Pak Hardiman! Sistem inventaris kita... angkanya... kenapa jadi pakai font aneh dan berkedip pelan-pelan?!"

Ternyata, CSS mahakarya Barnabas, melalui serangkaian kebetulan kosmik yang melibatkan *cache browser* yang korup, *proxy server* internal yang bertingkah aneh, dan fakta bahwa sistem inventaris kuno itu entah bagaimana me-render sebagian antarmukanya menggunakan komponen *webview* yang sama dengan browser Pak Hardiman, telah 'bocor'. Animasi `elemenMenghilangPuitis` secara tidak sengaja diterapkan pada tabel jumlah stok stapler Tipe-7B.

## Epilog di Lorong Stapler

Barnabas tidak dipecat. Itu terlalu... *biasa*. Dia dipindahkan ke bagian "Optimalisasi Alur Kerja Fisik," yang ternyata adalah nama keren untuk menghitung ulang jumlah stapler di gudang secara manual setelah sistem inventaris dinyatakan "sedang mengalami gangguan estetika sementara".

Tombol "Keluar" di situs web PT. Stapler Abadi Jaya sekarang adalah tombol biru standar dengan tulisan putih. Dibuat oleh seorang anak magang bernama Dodi yang menyelesaikan tugasnya dalam lima menit menggunakan *framework* CSS generik. Tidak ada tirai, tidak ada pesan epik. Hanya sebuah pengalihan halaman yang efisien dan membosankan.

Kadang-kadang, saat menyusun tumpukan stapler di gudang yang remang-remang, Barnabas membayangkan tirai beludru digital menutup perlahan di depan matanya. Setidaknya, pikirnya, dia telah membuat satu pintu keluar yang benar-benar *dramatis*, meskipun itu adalah pintu keluar dari karir web development-nya sendiri. Alam semesta, seperti biasa, terus berputar, sebagian besar tidak menyadari tragedi estetika yang terjadi di departemen IT sebuah perusahaan stapler.

---
**Illustration:** "A stressed-looking office manager in a cheap suit staring bewilderedly at a computer screen displaying a dramatically closing velvet curtain animation made of obvious pixel blocks (like old ASCII art but with CSS borders), while a manic web developer with wild hair gestures enthusiastically beside him in a cramped office cubicle surrounded by stapler boxes."