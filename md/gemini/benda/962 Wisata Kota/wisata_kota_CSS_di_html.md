# Kode Warna Warisan Wali Kota

## Selamat Datang di Dimana Semuanya Agak Miring

Ketapang Digital bukanlah kota biasa. Tentu, ia memiliki jalan, bangunan, taman, dan jumlah merpati yang secara statistik mencurigakan seperti kota-kota lain. Namun, Ketapang Digital memiliki satu keunikan yang membuatnya terkenal—atau mungkin lebih tepatnya, terkenal karena suatu alasan yang terus berubah tergantung siapa yang Anda tanya dan seberapa banyak kopi suboptimal yang telah mereka konsumsi hari itu. Kota ini, dalam sebuah ledakan modernisasi yang ambisius sekaligus agak gegabah, memutuskan untuk mengintegrasikan seluruh tata ruang visualnya dengan sistem Cascading Style Sheets (CSS) terpusat.

Idenya, yang lahir di kepala Profesor Zulkifli Z-Index yang brilian namun cenderung lupa di mana ia meletakkan kacamatanya (seringkali di atas kepalanya), adalah untuk menciptakan "kota yang hidup dan responsif". Dalam teorinya, warna Fasad Balai Kota bisa diubah untuk merayakan hari libur nasional dengan satu baris kode (`#balaikota { background-color: festive-red; }`), lebar trotoar bisa disesuaikan secara dinamis untuk mengakomodasi jam sibuk (`.trotoar { width: 150%; transition: width 0.5s ease-in-out; }`), dan bahkan pola bunga di taman kota dapat diatur ulang sesuai musim (`.petak-bunga:nth-child(odd) { border-radius: 50%; }`).

Sayangnya, seperti banyak ide brilian yang melibatkan birokrasi, anggaran terbatas, dan seorang programmer utama yang hobi mengoleksi resep acar kubis antik, implementasinya... yah, mari kita sebut saja 'unik'.

Di sinilah kita bertemu Joko "Padding" Pangaribuan, seorang pemandu wisata lokal dengan senyum yang dipaksakan selebar properti `width: 100%` dan tingkat optimisme yang tampaknya tidak terpengaruh oleh kenyataan bahwa bangku taman di belakangnya baru saja berubah warna dari hijau menenangkan menjadi magenta yang menusuk mata (`#FF00FF`). Dia sedang memimpin tur kecil yang terdiri dari satu orang: Agnes Marginata.

Agnes adalah tipe turis yang membawa buku panduan setebal batu bata dan pensil untuk mencatat inkonsistensi. Buku panduannya, berjudul "Menjelajahi Ketapang Digital: Panduan Interaktif dengan Snippet Kode", tampak lebih membingungkan daripada membantu. Matanya menyipit saat melihat bangku magenta.

"Permisi, Pak Joko," kata Agnes, suaranya datar seperti halaman HTML tanpa CSS. "Menurut buku panduan saya, halaman 47, paragraf 3, properti `background-color` untuk elemen `.bangku-taman-standar` seharusnya adalah `rgb(50, 150, 50)`. Bukan... ini." Dia menunjuk ke bangku yang kini memancarkan aura disko tahun 80-an yang tidak diinginkan. Di sudut halaman buku panduannya, tercetak kecil kode aneh: `body { overflow-x: hidden !important; /* Tapi kadang tidak */ }`. Tampak seperti kesalahan cetak yang konyol.

Joko terkekeh, suara yang terlalu bersemangat. "Ah, Ibu Agnes! Itulah keindahan Ketapang Digital! Sistem CSS kami sangat *dinamis*. Mungkin ada *event listener* yang terpicu. Atau mungkin... uh... pembaruan tema musiman?" Dia melirik jam tangannya, berharap ini waktunya makan siang, atau setidaknya waktunya sesuatu yang lain berubah warna untuk mengalihkan perhatian.

## Properti Penting yang Tidak Terlalu Penting

Perjalanan mereka berlanjut. Joko mencoba menunjukkan "Plaza dengan `display: flex` yang Mengagumkan", di mana seharusnya patung-patung dan air mancur tersusun rapi secara horizontal. Hari ini, entah bagaimana, semua patung menumpuk vertikal di satu sudut (`flex-direction: column; justify-content: flex-start;`), menciptakan tugu pahlawan lokal yang tampak sangat tidak nyaman terjepit di antara dua cupid gemuk dan seekor lumba-lumba perunggu.

"Inovatif, bukan?" seru Joko, mencoba mengabaikan ekspresi Agnes yang semakin masam. "Ini menunjukkan fleksibilitas... secara harfiah!"

Agnes tidak terkesan. Dia sedang memeriksa kode di bukunya lagi. "Di sini tertulis `container-plaza { display: flex; justify-content: space-around; }`. Tidak ada `flex-direction: column` sama sekali. Dan kenapa patung lumba-lumba itu sekarang memiliki `border: 5px dotted red;`?"

Memang benar. Patung lumba-lumba yang malang itu kini dikelilingi garis putus-putus merah terang, seolah-olah baru saja dipilih dalam editor gambar yang terlalu antusias.

"Mungkin... fitur debug yang tidak sengaja aktif?" gagap Joko. Keringat mulai membasahi kerahnya. Dia ingat rapat terakhir dengan departemen IT kota, yang lebih banyak diisi dengan perdebatan sengit tentang apakah menggunakan `tabs` atau `spaces` untuk indentasi kode itu lebih 'estetis secara filosofis'.

Mereka berjalan menuju Jembatan Gantung `position: absolute`. Menurut brosur (dan logika dasar teknik sipil), jembatan itu seharusnya menghubungkan dua tepi sungai. Namun, hari ini, tampaknya properti `left` dan `top`-nya telah diatur secara acak. Jembatan itu menggantung sekitar sepuluh meter di sebelah kiri titik seharusnya, melayang canggung di atas taman bunga tulip yang kini memiliki `opacity: 0.5`, membuatnya tampak agak hantu.

"Err... mungkin ini bagian dari pengalaman 'augmented reality'?" Joko mencoba lagi, senyumnya mulai terlihat seperti properti `border-collapse: collapse;`.

Agnes menghela napas panjang. "Pak Joko, saya mulai curiga sistem ini tidak 'dinamis'. Saya curiga sistem ini rusak. Parah. Seperti... seperti seseorang mencoba menata seluruh kota menggunakan `!important` di setiap baris kode."

Joko ingin membantah, tetapi tiba-tiba trotoar di depan mereka berkedip-kedip sebelum menghilang sama sekali, digantikan oleh pesan error bergaya konsol: `Error 404: Sidewalk Not Found. Did you mean 'pavement'? Applying fallback style: display: none;`. Mereka terdampar di tengah jalan.

"Oke," aku Joko akhirnya, optimisme terakhirnya menguap seperti variabel JavaScript yang tidak dideklarasikan. "Mungkin ada *sedikit* masalah."

Di kejauhan, Balai Kota tiba-tiba mulai menampilkan animasi gradien pelangi yang berputar cepat, cukup untuk membuat burung camar yang paling tangguh pun merasa mual. Dari pengeras suara publik yang biasanya menyiarkan pengumuman pajak atau musik instrumental yang membosankan, terdengar suara statis diikuti oleh rekaman suara Pak Lurah Flexbox: "Warga Ketapang Digital yang terhormat, nikmatilah pemandangan kota kita yang penuh warna dan selalu berubah! Ini bukan *bug*, ini adalah *fitur* ketidakpastian digital yang merayakan... uh... spontanitas!" Suara itu kemudian terputus oleh suara 'klik' keras dan hening.

## Debugging Massal di Alun-Alun Overflow

"Kita harus melakukan sesuatu," kata Agnes, tekad baru muncul di matanya. Dia membuka buku panduannya lagi, kali ini bukan untuk memeriksa kode, tapi untuk merobek halaman belakang yang berisi peta darurat dan, anehnya, formulir laporan *bug* CSS kota dalam rangkap tiga.

"Melakukan apa?" tanya Joko putus asa. "Menelepon *helpdesk*? Antriannya biasanya lebih panjang dari daftar *deprecated tags* HTML5. Terakhir kali saya menelepon karena lampu jalan saya terjebak dalam *infinite animation loop*, mereka menyarankan saya untuk 'clear cache and cookies' rumah saya."

"Tidak," kata Agnes. "Kita perlu menemukan sumber masalahnya. Profesor Zulkifli Z-Index. Di mana dia?"

Joko tampak tidak nyaman. "Yah, Profesor Zulkifli... agak... menghilang. Sejak insiden 'Kolam Renang Umum dengan Properti `overflow: hidden`' yang menyebabkan airnya meluap ke kantor pajak minggu lalu, dia tidak terlihat. Beberapa orang bilang dia bersembunyi, yang lain bilang dia terjebak dalam *recursive function* di suatu tempat di sistem."

Agnes menatap peta darurat. Ada satu lokasi yang ditandai dengan ikon tanda seru merah menyala: "Ruang Kontrol CSS Cadangan - Di Bawah Patung Lumba-Lumba Bergaris".

"Patung lumba-lumba?" seru Joko. "Yang tadi?"

Mereka bergegas kembali ke Plaza `display: flex` yang kini lebih mirip tumpukan barang bekas (`align-items: stretch;` tampaknya baru saja diterapkan). Patung lumba-lumba itu masih berkedip-kedip dengan garis putus-putus merahnya. Agnes memperhatikan sesuatu yang tidak dia lihat sebelumnya: di sirip punggung lumba-lumba, ada panel kecil yang hampir tidak terlihat, dengan tulisan 'Akses Darurat CSS - Jangan disentuh kecuali Anda tahu apa itu `z-index`'.

Dengan sedikit usaha (dan menggunakan pensil Agnes sebagai tuas darurat), mereka berhasil membuka panel itu. Di dalamnya bukan tombol atau kabel rumit, melainkan sebuah keyboard QWERTY tua yang berdebu dan layar kecil yang menampilkan ribuan baris kode CSS yang berantakan. Komentar kode berserakan seperti sampah digital: `/* TODO: Perbaiki ini nanti, mau makan siang dulu */`, `/* Kenapa ini tidak bekerja? Sihir hitam mungkin? */`, dan yang paling mengkhawatirkan, `/* Selector global ini mungkin mempengaruhi SEMUANYA. Semoga berhasil! */`.

Tiba-tiba, layar berkedip dan menampilkan pesan: `SYSTEM OVERRIDE DETECTED. SOURCE: UNKNOWN BROCHURE. APPLYING GLOBAL STYLE? (Y/N)`.

Agnes melihat buku panduannya yang tergeletak di tanah. Kode aneh di sudut halaman itu: `body { overflow-x: hidden !important; /* Tapi kadang tidak */ }`. Itu bukan kesalahan cetak. Itu adalah *override* global! Mungkin seseorang mencoba mencegah *horizontal scrolling* pada antarmuka kota, tapi entah bagaimana kode itu tercetak di setiap brosur dan sekarang sistem mencoba menerapkannya secara global karena... yah, karena logika CSS Ketapang Digital memang seperti itu.

"Jangan tekan 'Y'!" seru Joko. "Siapa tahu apa yang akan terjadi jika seluruh kota memiliki `overflow-x: hidden`!"

Tapi terlambat. Seekor merpati, yang mungkin tertarik pada kedipan kursor atau hanya karena merpati memang suka mengacau, mendarat tepat di tombol 'Y'.

## Ketika Titik Koma Menjadi Masalah Publik

Hasilnya tidak apokaliptik. Tidak ada ledakan. Tidak ada bangunan runtuh. Tapi... aneh.

Semua elemen visual yang 'meluap' secara horizontal tiba-tiba terpotong. Balkon-balkon yang menjorok ke jalan tiba-tiba rata dengan dinding. Mobil-mobil yang setengah parkir di trotoar (karena trotoarnya sendiri tadi hilang) tampak seperti dipotong rapi oleh laser tak terlihat. Sungai yang mengalir di bawah Jembatan Gantung `position: absolute` (yang masih melayang di tempat salah) tiba-tiba berhenti di tepi 'layar' kota virtual, menciptakan air terjun datar yang aneh di udara.

Balai Kota berhenti berputar-putar dengan gradien pelanginya dan kembali ke warna `beige` yang membosankan (`#F5F5DC`), tetapi sekarang setengah dari menara jamnya tidak terlihat, terpotong oleh batas `overflow` yang baru.

Agnes dan Joko saling pandang. Kekacauan sebelumnya setidaknya... bergerak. Ini terasa statis dan salah secara fundamental.

"Yah," kata Agnes datar, mengambil buku panduannya. "Setidaknya warnanya sudah tidak magenta lagi."

Joko menghela napas. "Saya rasa ini bisa disebut 'perbaikan'. Atau setidaknya, perubahan. Saya butuh kopi. Kopi dengan `margin: auto;`."

Tiba-tiba, suara Profesor Zulkifli Z-Index terdengar dari interkom darurat di patung lumba-lumba. Suaranya serak dan panik. "Halo? Halo? Ada orang di sana? Saya terjebak! Saya tidak sengaja mengatur `position: fixed; bottom: -500px;` pada pintu ruang kontrol utama saya saat mencoba memperbaiki *bug* `border-radius` di pot bunga walikota! Dan sekarang sepertinya seseorang baru saja menerapkan `overflow: hidden` ke seluruh kota! Saya tidak bisa keluar! Dan saya kehabisan acar kubis!"

Agnes dan Joko bertukar pandang lagi. Ini akan menjadi sore yang panjang. Mungkin lebih panjang dari *scrollbar* horizontal yang baru saja mereka hilangkan dari seluruh kota. Setidaknya, tur Agnes menjadi jauh lebih interaktif daripada yang dijanjikan brosur.

---
**Illustration:** "An urban scene in chaos. Buildings are randomly colored bright magenta (#FF00FF) and beige, some visually cut off horizontally as if by `overflow: hidden`. A bronze dolphin statue in the center has a red dotted border (`border: 5px dotted red`). A tourist guide (Joko) looks exasperated, while a skeptical tourist (Agnes) points at a section of sidewalk that has vanished, replaced by a digital error message `Error 404: Sidewalk Not Found`. In the background, a bridge hangs awkwardly mid-air next to its intended position. The overall style is whimsical, colorful, and absurd, reminiscent of cartoonish digital glitches affecting a real city."