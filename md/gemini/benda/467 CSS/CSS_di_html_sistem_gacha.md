# Kode Warna Keberuntungan Tak Terduga

## Misteri Departemen Aplikasi Gaya Visual

Barnaby Buttersworth bukanlah tipe orang yang mudah panik. Sebagai seorang desainer web lepas yang telah bergelut dengan Internet Explorer 6 di masa jayanya, ia merasa telah melihat segala kengerian digital yang mungkin terjadi. Namun, proyek terbarunya, mendesain ulang formulir aplikasi online untuk Departemen Pengelolaan Hal-Hal yang Seharusnya Mudah Tapi Dibikin Rumit (DPHTSBTDR), mulai menguji batas kesabarannya yang setipis kertas roti.

Masalahnya bukan pada HTML-nya. Struktur dasarnya cukup logis, meskipun dibuat oleh seseorang yang tampaknya percaya bahwa tag `<div>` adalah satuan mata uang yang harus dihemat. Masalahnya terletak pada CSS, atau lebih tepatnya, pada *cara* mendapatkan CSS tersebut.

Alih-alih menggunakan stylesheet eksternal atau bahkan inline style yang waras, DPHTSBTDR telah mengimplementasikan sistem baru yang revolusioner, atau setidaknya begitulah bunyi memo internal bernomor #887/DPHTSBTDR/CSS-GACHA/IV/2024 yang bocor (dan segera dibantah keberadaannya). Sistem ini mengharuskan setiap properti CSS—mulai dari `color: #FF0000;` yang sederhana hingga `transform: rotate(3deg) skewX(15deg) scaleY(0.8);` yang absurd—diperoleh melalui apa yang mereka sebut sebagai "Mesin Alokasi Visual Estetika Terpadu" atau MAVET.

MAVET, dalam istilah awam yang lebih jujur, adalah sebuah mesin gacha. Ya, sebuah mesin penjual otomatis bergaya arkade, lengkap dengan tuas besar berkarat dan layar CRT berkedip-kedip yang menampilkan animasi piksel rendah bergambar palet warna yang berputar-putar, ditempatkan di sudut lobi lantai tiga gedung DPHTSBTDR yang remang-remang dan berbau samar seperti kubis rebus dan keputusasaan birokratis.

Untuk mendapatkan satu baris kode CSS, Barnaby harus membeli token seharga kopi mahal dari mesin lain di sebelahnya (yang sering menelan uang tanpa mengeluarkan token), memasukkan token ke MAVET, menarik tuas, dan berdoa agar yang keluar bukanlah `font-family: "Wingdings 2";` untuk kesekian kalinya.

## Perburuan Padding dan Margin Impian

"Saya hanya butuh `padding: 10px;` sederhana!" keluh Barnaby pada petugas keamanan gedung yang tampaknya sudah kebal dengan ratapan para desainer web. Petugas itu, Pak Suryono, hanya mengangkat bahu.

"Kemarin ada yang dapat `border: 5px dotted hotpink;` tiga kali berturut-turut," kata Pak Suryono datar, sambil mengunyah kuaci dengan ritme yang meditatif. "Dia mencoba menerapkannya pada formulir pengajuan izin mendirikan kandang hamster."

Barnaby menghela napas, memasukkan token terakhirnya untuk hari itu. Ia menarik tuas dengan perasaan campur aduk antara harapan kosong dan kepastian akan kekecewaan. Mesin berderak, bergetar, dan mengeluarkan secarik kertas thermal kecil. Barnaby memungutnya dengan tangan gemetar.

`display: inline-block !important; /* Hanya berlaku jika bulan purnama jatuh pada hari Selasa */`

Barnaby menatap kertas itu. Lalu menatap Pak Suryono. Pak Suryono balas menatap, lalu kembali fokus pada kuacinya. Keheningan yang canggung menyelimuti mereka, hanya dipecah oleh suara dengungan lampu neon di atas dan bunyi samar seseorang menangis di bilik toilet ujung koridor. Mungkin desainer lain yang baru saja mendapatkan `text-shadow: 5px 5px 10px rgba(0, 255, 0, 0.5);`.

Selama seminggu berikutnya, Barnaby menjadi inventaris permanen di lobi lantai tiga. Ia menghabiskan tabungannya untuk token MAVET. Koleksi CSS-nya kini mencakup properti-properti eksotis seperti:
*   `background-image: url('kucing_tersenyum_pixelated.gif');`
*   `cursor: crosshair;` (Entah kenapa ini dianggap properti *styling*)
*   `line-height: 0.2;` (Membuat teks bertumpuk seperti kecelakaan kereta api tipografi)
*   `color: transparent;` (Sangat berguna untuk membuat teks menghilang begitu saja)
*   Dan favorit pribadinya: `font-weight: bold; /* Efek samping: dapat menyebabkan pusing ringan */`

Ia belum juga mendapatkan `padding: 10px;` atau `margin-bottom: 15px;` yang sangat dibutuhkannya agar formulir itu tidak terlihat seperti dirancang oleh seekor monyet yang baru saja menemukan keyboard.

## Teori Konspirasi dan Secercah Harapan Aneh

Di forum-forum desainer web bawah tanah (yang ironisnya memiliki desain yang sangat buruk karena keterbatasan CSS gacha), berbagai teori bermunculan. Ada yang menduga ini adalah bug JavaScript yang sangat kompleks. Ada yang menyalahkan peretas dari negara antah-berantah yang ingin menyabotase estetika formulir pemerintah. Ada pula yang percaya ini adalah eksperimen sosial untuk menguji batas kewarasan profesi desainer.

Barnaby sempat tergoda oleh teori bug, menghabiskan dua hari mencoba men-debug kode sumber halaman yang ternyata hanya berisi komentar HTML: `<!-- Dikerjakan oleh magang. Semoga berhasil. -->`.

Putus asa, pada hari kedelapan, Barnaby memutuskan melakukan hal gila. Ia akan menerapkan *semua* properti CSS acak yang telah ia kumpulkan ke elemen `<form>` utama. Toh, tidak mungkin bisa lebih buruk lagi, pikirnya naif.

Ia menyalin dan menempelkan semua baris kode aneh itu ke dalam satu blok `<style>`. Halaman formulir di perambannya berkedip liar. Teks menari-nari, latar belakang berganti-ganti antara gambar kucing piksel dan warna solid yang menyakitkan mata, kursor berubah menjadi bidikan senjata, dan beberapa label formulir kini ditulis seluruhnya dalam Wingdings. Itu adalah sebuah mahakarya kekacauan visual.

Namun, sesuatu yang aneh terjadi. Di sudut kanan bawah layar, sebuah notifikasi kecil muncul, yang sebelumnya tidak pernah ada: "Validasi Gaya Diterima. Tingkat Kerumitan Visual Memenuhi Standar Minimum Acak No. 42."

Barnaby tercengang. Ia memeriksa kembali kode CSS-nya yang mengerikan. Mungkinkah kombinasi dari `line-height: 0.2;` dan `display: inline-block !important; /* Hanya berlaku jika bulan purnama jatuh pada hari Selasa */` (yang kebetulan memang hari Selasa dan hampir purnama) secara tidak sengaja memicu semacam aturan validasi tersembunyi? Ataukah `font-weight: bold; /* Efek samping: dapat menyebabkan pusing ringan */` benar-benar membuat sistem pusing dan menyerah?

Ia tidak tahu, dan sejujurnya, ia tidak peduli. Formulirnya diterima. Proyeknya selesai.

## Epilog di Mesin Token

Barnaby mengemasi laptopnya, merasa lega sekaligus babak belur secara mental. Saat ia berjalan keluar, ia melihat seorang wanita muda berwajah panik sedang berdebat dengan mesin token.

"Tapi saya hanya butuh `text-align: center;` untuk sertifikat kelulusan kursus merajut saya!" seru wanita itu.

Barnaby berhenti sejenak. Ia merogoh sakunya, menemukan secarik kertas thermal yang belum terpakai dari salah satu "putaran keberuntungan"-nya. Ia memberikannya kepada wanita itu.

`opacity: 0.5; /* Meningkat 0.1 setiap jam */`

Wanita itu menatap kertas itu, lalu menatap Barnaby dengan tatapan kosong.

"Mungkin bisa dicoba," kata Barnaby, mencoba tersenyum meyakinkan. "Kadang-kadang, hal paling absurd justru berhasil di sini."

Ia berjalan meninggalkan gedung DPHTSBTDR, bersumpah tidak akan pernah lagi mengambil proyek pemerintah, kecuali jika mereka menawarkan pembayaran di muka dalam bentuk token MAVET emas murni. Meskipun ia curiga token itu pun mungkin akan menghasilkan `border-collapse: separate; /* Tapi hanya untuk tabel imajiner */`.

---
**Illustration:** "A desperate web designer, Barnaby Buttersworth, looking utterly defeated in front of a clunky, retro arcade-style gacha machine labeled 'MAVET' in a dimly lit, depressing government office lobby. The machine's screen shows a spinning color palette, and it has just dispensed a tiny thermal paper slip reading 'font-family: Wingdings 2;'. Another government employee in the background is nonchalantly eating sunflower seeds, ignoring the designer's plight."