# Misteri Penataan Ulang Lemari Pakaian di Cemara Melambai

Pak Guntur Senggono bukanlah sekadar penghuni biasa di Kompleks Perumahan Cemara Melambai. Sementara tetangga lain sibuk dengan cicilan KPR, arisan RT, atau gosip terbaru tentang siapa yang kucingnya kawin lari lagi, Pak Guntur memiliki obsesi yang jauh lebih fundamental dan, terus terang saja, membingungkan: menerapkan prinsip Cascading Style Sheets (CSS) pada koleksi gantungan bajunya. Baginya, lemari pakaian bukan sekadar tempat menyimpan sandang, melainkan sebuah Document Object Model (DOM) fisik yang elemen-elemennya (gantungan baju) harus ditata dengan gaya presisi menggunakan aturan-aturan CSS yang ia tulis sendiri dalam buku catatan bersampul kulit imitasi motif buaya. Kegilaan ini mencapai puncaknya ketika gantungan-gantungan itu mulai merespons kode-kodenya secara harfiah.

## Bab Satu: Deklarasi Global dan Kegelisahan Awal

Semua bermula pada suatu Selasa Kliwon yang cerah, hari di mana Pak Guntur memutuskan untuk melakukan *refactoring* besar-besaran pada `lemari.css` miliknya – sebuah dokumen imajiner yang entah bagaimana memiliki efek nyata pada properti fisik gantungan bajunya. Duduk bersila di depan lemari jati dua pintu warisan mertuanya, ia bergumam, "Selektor universal (`*`) perlu di-reset. Terlalu banyak *margin* dan *padding* bawaan dari pabrik Kait Abadi ini."

Ia mengambil sebuah spidol permanen hitam dan menulis di halaman pertama buku catatannya:

```css
/* Reset Global Gantungan v3.14 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-hanger; /* Properti kustom, tentu saja */
  transition: all 0.3s ease-in-out; /* Biar ada efek kalau diubah */
}
```

Seketika, terdengar bunyi 'clack-clack-clack' lembut dari dalam lemari. Ketika Pak Guntur membukanya, semua gantungan bajunya – plastik, kayu, beludru, bahkan beberapa kawat hasil laundry darurat – tampak merapat satu sama lain, kehilangan jarak antar sesamanya. Gantungan plastik yang tadinya punya sedikit lekukan ekstra di bahu kini tampak lebih ramping, seolah *padding*-nya benar-benar hilang.

"Nah, kan," gumam Pak Guntur puas. "Dasar yang bersih. Sekarang, kita definisikan kelas-kelas dasarnya."

Istrinya, Bu Laras, yang sedang menyapu teras, melongok ke dalam kamar. "Bapak ngomong sendiri lagi sama lemari?" tanyanya, nada suaranya campuran antara lelah dan terbiasa.

"Bukan ngomong sama lemari, Laras," sahut Pak Guntur tanpa menoleh. "Aku sedang menetapkan *stylesheet* dasar untuk elemen-elemen gantungan. Ini krusial untuk *maintainability* jangka panjang."

Bu Laras menghela napas. "Terserah Bapak sajalah. Asal nanti kalau saya mau ambil daster, gantungannya nggak tiba-tiba berubah jadi warna neon atau terbang ke pojok lemari."

Kejadian seperti itu pernah terjadi minggu lalu ketika Pak Guntur bereksperimen dengan properti `position: absolute;` dan `z-index` pada gantungan baju batik kesayangannya. Hasilnya adalah batik tersebut melayang anggun di dekat langit-langit kamar selama dua hari sebelum Pak Guntur menemukan cara menurunkan `z-index`-nya kembali ke nilai normal. Sejak saat itu, Bu Laras menetapkan aturan tak tertulis: eksperimen CSS boleh, tapi jangan sampai mengganggu aksesibilitas daster.

Pak Guntur melanjutkan pekerjaannya. Ia mulai mendefinisikan kelas-kelas.

```css
/* Kelas Dasar Gantungan */
.gantungan {
  display: block; /* Gantungan adalah elemen blok, jelas */
  width: 40cm; /* Ukuran standar Kait Abadi */
  height: auto; /* Tinggi menyesuaikan */
  border: 1px solid transparent; /* Default tak terlihat */
  font-family: "Arial Kaku", sans-serif; /* Untuk label imajiner */
}

.gantungan-plastik {
  background-color: #f0f0f0; /* Abu-abu muda */
  border-radius: 5px; /* Sedikit lengkungan */
}

.gantungan-kayu {
  background-color: #deb887; /* Warna Burlywood */
  font-weight: bold; /* Kayu terasa lebih kokoh */
  box-shadow: 2px 2px 5px rgba(0,0,0,0.2); /* Efek tiga dimensi */
}

.gantungan-beludru {
  background-color: #4b0082; /* Indigo */
  color: white; /* Label imajiner jadi putih */
  border: 2px dashed yellow; /* Entah kenapa, iseng saja */
}
```

Setiap kali ia selesai menulis satu blok deklarasi, terdengar lagi bunyi 'klik' atau 'swoosh' halus dari dalam lemari. Ketika ia memeriksa, gantungan-gantungan itu benar-benar berubah sesuai spesifikasi. Gantungan plastik menjadi abu-abu muda dengan sudut agak melengkung. Gantungan kayu kini tampak sedikit lebih solid dengan bayangan tipis di bawahnya. Dan yang paling aneh, gantungan beludru berwarna indigo kini memiliki garis putus-putus kuning di tepiannya, sebuah pilihan gaya yang bahkan Pak Guntur akui agak norak tapi ia terlalu malas untuk mengubahnya sekarang.

"Ini baru permulaan," bisiknya pada diri sendiri. Yang tidak ia sadari, di bagian paling belakang lemari, terselip sebuah gantungan kawat tua berkarat (kita sebut saja `#gantungan-kawat-001`), peninggalan dari jasa *laundry* kiloan zaman kuliah. Gantungan ini tampak tak terpengaruh oleh semua aturan `*` atau kelas `.gantungan` yang baru saja dideklarasikan. Ia hanya diam, menggantung dengan gaya bawaannya yang kaku dan sedikit bengkok, seolah-olah ia adalah Internet Explorer 6 di dunia gantungan baju. Sebuah detail kecil yang akan menjadi penting nanti.

## Bab Dua: Konflik Spesifisitas dan Kemeja Favorit

Masalah mulai muncul ketika Pak Guntur mencoba menerapkan gaya yang lebih spesifik. Ia ingin kemeja lengan panjang birunya, yang selalu ia pakai untuk rapat penting (walaupun ia sudah pensiun dan rapat pentingnya sekarang paling banter adalah rapat RT membahas jadwal ronda), memiliki perlakuan istimewa.

"Baiklah, mari kita berikan ID unik untuk gantungan kemeja biru ini," gumamnya sambil menempelkan stiker kecil bertuliskan `#kemeja-utama` pada leher gantungan plastik tempat kemeja itu tergantung.

Lalu ia menulis di buku catatannya:

```css
/* Styling Khusus Kemeja Biru Langit */
#kemeja-utama {
  background-color: #add8e6 !important; /* Light Blue, dan harus! */
  border: 3px solid navy;
  transform: rotate(5deg) scale(1.1); /* Sedikit miring dan besar, biar menonjol */
  cursor: pointer; /* Kalau disentuh terasa beda */
}
```

Ketika ia menoleh ke lemari, gantungan plastik abu-abu muda itu kini memang berubah warna menjadi biru langit cerah dengan pinggiran biru tua tebal. Lebih aneh lagi, gantungan itu sedikit miring ke kanan dan tampak 10% lebih besar dari gantungan lainnya. Saat Pak Guntur menyentuhnya, ia merasakan sensasi getaran halus, seperti efek *hover* pada tautan web.

"Berhasil!" serunya girang.

Namun, kegembiraannya tidak berlangsung lama. Bu Laras, yang membutuhkan blus batik untuk arisan, membuka lemari dari sisi lain. Tanpa mengetahui sistem Pak Guntur, ia mengambil gantungan plastik biasa dan menggantungkan blusnya di sana. Kemudian, karena merasa blus itu penting, ia menempelkan label kertas kecil bertuliskan "PENTING ARISAN" di gantungan itu.

"Pak, ini gantungan kok jadi aneh semua warnanya?" komentar Bu Laras. "Saya pakai yang ini saja ya buat blus."

Pak Guntur tidak mendengar jelas, masih sibuk mengagumi `#kemeja-utama` miliknya. Namun, beberapa menit kemudian, ia menyadari ada yang tidak beres. Gantungan blus batik Bu Laras tiba-tiba mulai berkedip-kedip antara warna abu-abu muda standar dan warna biru langit cerah.

"Laras! Apa yang kamu lakukan?" tanya Pak Guntur panik.

"Cuma gantung blus, Pak. Kenapa memangnya?"

Pak Guntur memeriksa buku catatannya, lalu memeriksa label "PENTING ARISAN" di gantungan blus. "Ah, tidak! Kamu menciptakan konflik spesifisitas!"

"Konflik apa, Pak?"

"Kamu lihat, aturan `#kemeja-utama` punya spesifisitas tinggi karena itu ID. Tapi label 'PENTING ARISAN' itu mungkin secara implisit dianggap sebagai atribut `[data-penting='arisan']` atau bahkan kelas `.penting` oleh sistem interpretasi gaya lemari ini! Tergantung bagaimana lemari ini mengurai *markup* non-standar!" Pak Guntur mulai mondar-mandir. "Dan mungkin ada aturan lain di *stylesheet* bawaan lemari yang menarget kelas `.penting`! Atau lebih buruk lagi, mungkin ada aturan turunan dari `.gantungan-plastik.penting` yang bertabrakan dengan `#kemeja-utama` karena... karena... ah, mungkin karena blusmu juga warna biru?!"

Bu Laras hanya menatapnya dengan pandangan kosong. "Jadi, gantungannya kedip-kedip kenapa, Pak?"

"Itu karena *cascade* CSS-nya bingung! Dua aturan dengan bobot serupa atau ambigu mencoba diterapkan pada elemen yang sama! Ini seperti perang deklarasi gaya di dalam lemari!" Pak Guntur mengambil spidolnya lagi. "Tenang, aku akan perbaiki dengan meningkatkan spesifisitas ID atau menggunakan `!important` lagi, meskipun itu praktik yang buruk..."

Ia mulai menulis, tetapi setiap kali ia mencoba mendefinisikan ulang gaya, gantungan blus Bu Laras malah bertambah aneh. Sebentar ia berwarna hijau neon, sebentar transparan, sebentar mengeluarkan bunyi 'bip' pelan.

"Sudah, Pak, sudah!" seru Bu Laras. "Ambil saja blusnya, saya pakai gantungan kawat saja!" Ia meraih blusnya, melepaskannya dari gantungan yang kini berwarna pelangi berputar, dan mencari gantungan lain. Matanya tertuju pada gantungan kawat tua berkarat di belakang. `#gantungan-kawat-001`.

"Pakai yang ini saja. Kelihatannya normal," katanya sambil menggantungkan blus batik di sana. Ajaibnya, gantungan kawat itu tetaplah gantungan kawat. Tidak berubah warna, tidak berputar, tidak berbunyi. Ia hanya diam, kokoh memegang blus batik Bu Laras.

Pak Guntur mengerutkan kening. "Aneh. Gantungan itu sepertinya kebal terhadap semua *stylesheet*-ku. Seperti elemen *legacy* yang tidak mendukung CSS3. Atau mungkin... mungkin `display: none`?" Ia mendekat untuk memeriksa. Tidak, gantungan itu jelas terlihat.

Bu Laras mengangkat bahu. "Yang penting blus saya aman. Bapak lanjutkan saja main CSS-CSS-an nya. Saya mau berangkat arisan."

Pak Guntur ditinggal sendirian dengan lemari yang kini sebagian gantungannya berwarna-warni sesuai aturan CSS-nya, satu gantungan berkedip tak menentu, dan satu gantungan kawat misterius yang menolak untuk diatur gayanya. Ia merasa seperti *web developer* yang baru saja menemukan *bug* aneh yang hanya muncul di peramban obskur yang sudah tidak didukung.

## Bab Tiga: Debugging dengan Kopi dan Kerupuk Udang

Berbekal secangkir kopi hitam dan setoples kerupuk udang, Pak Guntur memulai sesi *debugging*. Ia duduk kembali di depan lemari, buku catatan terbuka di pangkuannya.

"Baik, mari kita isolasi masalahnya," gumamnya sambil mengunyah kerupuk. "Gantungan blus Laras tadi. Kelasnya `.gantungan-plastik`. Tidak ada ID. Tapi ada atribut non-standar 'PENTING ARISAN'. Mungkin ini diurai sebagai `[data-label*='PENTING']`?"

Ia mencoba menulis aturan CSS baru:

```css
/* Mencoba menimpa atribut aneh */
.gantungan-plastik[data-label*='PENTING'] {
  background-color: pink !important; /* Tes warna mencolok */
  border: 5px dotted limegreen !important;
  animation: goyang-dumang 1s infinite; /* Biar jelas kalau kena */
}

@keyframes goyang-dumang {
  0% { transform: translateX(0); }
  50% { transform: translateX(10px); }
  100% { transform: translateX(0); }
}
```

Gantungan yang tadi dipakai Bu Laras (kini kosong setelah blusnya dipindah) seketika berubah menjadi merah jambu menyala dengan pinggiran titik-titik hijau limau, dan mulai bergoyang ke kiri dan ke kanan dengan ritme yang mengganggu.

"Aha! Jadi benar, label itu dibaca sebagai atribut data!" seru Pak Guntur. "Sekarang, kenapa tadi bertabrakan dengan `#kemeja-utama`?" Ia berpikir keras. "Mungkin karena keduanya sama-sama mencoba mengubah `background-color` dan `border`? Dan karena ada `!important` di `#kemeja-utama`, tapi mungkin juga ada `!important` implisit dari label 'PENTING' itu?"

Ini semakin rumit. Logika CSS di dalam lemari ini tampaknya memiliki interpretasi sendiri tentang prioritas dan spesifisitas, mungkin dipengaruhi oleh faktor-faktor seperti tingkat "kepentingan" emosional yang terdeteksi dari label tulisan tangan Bu Laras.

"Ini tidak bisa dibiarkan," putus Pak Guntur. "Aku butuh sistem penamaan kelas yang lebih baik. Mungkin metodologi BEM (Block, Element, Modifier)?"

Ia mulai merancang ulang strukturnya dalam pikiran. Lemari adalah *block* (`lemari`). Gantungan adalah *element* (`lemari__gantungan`). Jenis gantungan adalah *modifier* (`lemari__gantungan--plastik`, `lemari__gantungan--kayu`).

```css
/* Implementasi BEM (versi Pak Guntur) */
.lemari__gantungan {
  /* Properti dasar gantungan */
  display: inline-block; /* Coba display baru */
  margin: 5px;
}

.lemari__gantungan--plastik {
  background-color: #eee;
}

.lemari__gantungan--kayu {
  background-color: #d2b48c; /* Tan */
}

.lemari__gantungan--beludru {
  background-color: #8a2be2; /* Blue Violet */
}

/* Modifier status */
.lemari__gantungan--penting {
  border: 2px solid red;
  font-weight: bold; /* Label imajiner jadi tebal */
}

/* Modifier spesifik item */
#kemeja-utama.lemari__gantungan--penting {
  /* Kombinasi ID dan kelas untuk spesifisitas maksimum */
  background-color: lightblue;
  border: 4px dashed darkblue !important; /* Harus lebih kuat! */
  transform: scale(1.2) rotate(-3deg); /* Lebih besar lagi! */
}
```

Ia menyalin ini ke buku catatannya. Lemari berderak pelan. Gantungan-gantungan kini tampak tersusun lebih rapi dalam barisan (`display: inline-block`), masing-masing dengan sedikit jarak (`margin: 5px`). Gantungan `#kemeja-utama` kini lebih menonjol lagi, sedikit miring ke kiri, dan dikelilingi garis putus-putus biru tua tebal. Gantungan yang tadi dipakai Bu Laras kembali normal menjadi abu-abu muda, karena Pak Guntur belum menambahkan kelas `.lemari__gantungan--penting` padanya secara fisik.

"Lumayan," gumam Pak Guntur. "Struktur yang lebih terorganisir akan mengurangi konflik."

Namun, saat ia mengagumi karyanya, matanya kembali tertuju pada gantungan kawat `#gantungan-kawat-001` di belakang. Gantungan itu masih sama saja. Tidak terpengaruh `display: inline-block`, tidak punya `margin`. Ia hanya menggantung di sana, seolah menertawakan semua usaha Pak Guntur untuk memaksakan tatanan CSS padanya.

"Kamu ini," kata Pak Guntur pada gantungan kawat itu, "kamu ini seperti `<div>` kosong tanpa kelas atau ID yang menolak semua gaya dari *parent*-nya. Atau jangan-jangan... jangan-jangan kamu pakai *shadow DOM* sendiri?"

Gantungan kawat itu tidak menjawab, hanya memantulkan sedikit cahaya dari lampu kamar pada karatnya.

## Bab Empat: Bencana `display: none` dan Penyelamatan Tak Terduga

Merasa sistemnya sudah cukup stabil, Pak Guntur memutuskan untuk melakukan langkah berani: menyembunyikan gantungan-gantungan yang sedang tidak terpakai untuk sementara, agar lemari terlihat lebih lapang.

"Kita pakai `display: none` untuk gantungan kosong," putusnya. Ia mengambil spidol lagi. "Selektornya adalah... `.lemari__gantungan` yang tidak memiliki elemen anak berupa baju. Bagaimana cara menulisnya dalam CSS? Ah, mungkin `:empty`?"

Ia menulis dengan hati-hati:

```css
/* Sembunyikan gantungan kosong */
.lemari__gantungan:empty {
  display: none !important; /* Harus hilang! */
}
```

Segera setelah tinta spidol mengering di buku catatan, terjadi keheningan total dari dalam lemari. Tidak ada bunyi 'klik' atau 'swoosh'. Pak Guntur tersenyum, membayangkan lemari yang rapi hanya berisi gantungan dengan baju.

Ia membuka pintu lemari dan... ternganga.

Lemari itu benar-benar kosong. Bukan hanya gantungan kosong yang hilang. SEMUA gantungan lenyap. Kemeja, celana, daster, batik, semuanya kini teronggok di dasar lemari dalam tumpukan kain kusut yang menyedihkan. Seolah-olah perintah `display: none` tidak hanya diterapkan pada gantungan kosong, tapi pada *semua* gantungan, dan efeknya adalah melenyapkan gantungan itu dari keberadaan fisik, menyebabkan semua pakaian jatuh.

"TIDAAAAK!" jerit Pak Guntur. "Kenapa?! Kenapa `:empty` menarget semuanya?! Apakah baju dianggap sebagai pseudo-elemen `::before` atau `::after` dan bukan anak elemen langsung? Atau mungkin... mungkin interpretasi lemari ini menganggap 'kosong' berarti 'tidak sedang dilihat oleh saya'?"

Panik, ia mencoba membatalkan perintah itu. Ia mencoret baris `display: none !important;` di buku catatannya. Tidak ada efek. Ia mencoba menulis aturan baru:

```css
/* Coba kembalikan! */
.lemari__gantungan {
  display: inline-block !important;
  visibility: visible !important;
  opacity: 1 !important;
}
```

Tetap tidak ada yang terjadi. Tumpukan baju di dasar lemari tetap diam membisu. Gantungan-gantungannya seolah terhapus dari eksistensi oleh sebuah perintah CSS yang terlalu kuat atau disalahartikan.

"Gawat! Ini bencana! Laras bisa marah besar!" Pak Guntur mulai berkeringat dingin. Bagaimana cara mengembalikan gantungan-gantungan itu? Apakah ia perlu melakukan *hard reset* pada lemari? Adakah tombol Ctrl+Z fisik di suatu tempat?

Di tengah kepanikannya, matanya menangkap sesuatu di sudut belakang lemari, di atas tumpukan pakaian. Satu-satunya benda yang masih menggantung.

Itu adalah `#gantungan-kawat-001`.

Gantungan kawat tua berkarat itu masih di sana, tidak terpengaruh oleh bencana `display: none`. Ia menggantung dengan tenang, seolah berkata, "Sudah kubilang, CSS modernmu itu tidak mempan padaku."

Sebuah ide gila melintas di benak Pak Guntur. "Gantungan *legacy*... tidak terpengaruh CSS... mungkin ia bisa..."

Ia meraih gantungan kawat itu. Rasanya dingin dan sedikit kasar karena karat. Ia memandang tumpukan baju, lalu kembali ke gantungan kawat.

"Bisakah kamu...?" bisiknya ragu.

Dengan hati-hati, Pak Guntur menggunakan gantungan kawat itu untuk mencoba "mengait" salah satu kemeja dari tumpukan. Saat ujung kawat menyentuh kerah kemeja biru langitnya (yang seharusnya ada di gantungan `#kemeja-utama`), tiba-tiba terjadi percikan listrik statis kecil.

Dan kemudian, keajaiban terjadi. Gantungan `#kemeja-utama` tiba-tiba muncul kembali! Ia berkedip sejenak, lalu stabil dalam wujud terakhirnya (biru langit, miring, batas putus-putus), dan kemeja biru itu kini tergantung rapi padanya.

Pak Guntur terbelalak. "Berhasil! Gantungan kawat ini... dia seperti... seperti *debugger* atau *inspector* fisik! Dia bisa memaksa elemen yang hilang untuk render kembali!"

Dengan semangat baru, Pak Guntur mulai bekerja. Menggunakan `#gantungan-kawat-001` sebagai "pointer ajaib", ia menyentuh satu per satu pakaian di tumpukan itu. Setiap kali ia menyentuh sebuah baju, gantungan yang seharusnya memegangnya akan muncul kembali dari ketiadaan, lengkap dengan gaya CSS terakhir yang diterapkan padanya (kecuali yang `.lemari__gantungan:empty`, tentu saja).

Satu per satu, gantungan plastik abu-abu, kayu coklat, beludru indigo (dengan garis kuning putus-putus yang norak itu), semuanya kembali ke tempatnya, menggantung rapi di rel lemari. Prosesnya memakan waktu hampir setengah jam, diiringi bunyi 'pop' lembut setiap kali gantungan muncul kembali.

Akhirnya, lemari itu kembali normal. Semua gantungan berisi baju sudah kembali. Gantungan kosong tetap tidak terlihat, sesuai aturan `:empty` yang rupanya kini berfungsi dengan benar setelah "di-reset" oleh intervensi gantungan kawat.

Pak Guntur terduduk lemas di lantai, bersandar pada lemari. Di tangannya masih tergenggam `#gantungan-kawat-001`. Ia memandang gantungan tua itu dengan penuh hormat.

"Terima kasih," bisiknya. "Ternyata teknologi lama yang tidak kompatibel kadang bisa menyelamatkan kita dari kerumitan teknologi baru."

Ia memutuskan untuk memberikan perlakuan khusus pada gantungan kawat itu. Ia tidak akan mencoba menerapkan gaya CSS apa pun padanya. Ia akan membiarkannya apa adanya, sebagai pengingat akan kerapuhan sistem yang ia bangun, dan sebagai alat darurat jika terjadi bencana CSS lagi. Ia bahkan menulis komentar khusus di buku catatannya:

```css
/* PENTING: Jangan sentuh #gantungan-kawat-001 */
/* Gantungan ini kebal CSS dan berfungsi sebagai fallback darurat. */
/* Mungkin menggunakan rendering engine yang berbeda? Perlu investigasi lebih lanjut. */
#gantungan-kawat-001 {
  /* Biarkan kosong. Jangan coba-coba styling. */
}
```

Ketika Bu Laras pulang dari arisan, ia menemukan Pak Guntur sedang duduk tenang membaca koran di teras. Lemari pakaian tampak rapi (setidaknya dari luar).

"Sudah selesai main sama lemarinya, Pak?" tanya Bu Laras.

"Sudah, Laras. Semuanya terkendali sekarang," jawab Pak Guntur dengan senyum misterius. "Aku baru saja belajar pentingnya *graceful degradation* dan memiliki *fallback* yang solid dalam setiap sistem."

Bu Laras hanya mengangguk, tidak terlalu peduli apa artinya itu, selama dasternya masih mudah dijangkau dan tidak melayang di langit-langit kamar. Ia tidak pernah tahu bahwa kedamaian lemari pakaian mereka hari itu diselamatkan oleh sepotong gantungan kawat berkarat yang menolak untuk diatur oleh Cascading Style Sheets.

---
**Illustration:** "A middle-aged Indonesian man (Pak Guntur) kneeling in panic before an open wooden wardrobe. Inside, instead of hanging clothes, there's a messy pile of clothes on the wardrobe floor. All the clothes hangers have vanished, except for one single, old, rusty wire hanger (`#gantungan-kawat-001`) hanging conspicuously alone from the rail above the pile. Pak Guntur holds an open notebook with CSS code scribbled in it (`.lemari__gantungan:empty { display: none !important; }`). The scene has a slightly absurd, chaotic yet brightly lit atmosphere."