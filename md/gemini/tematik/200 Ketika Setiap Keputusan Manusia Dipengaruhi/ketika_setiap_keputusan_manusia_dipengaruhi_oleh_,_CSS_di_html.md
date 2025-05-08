# Insiden Selector Universal yang Tak Terduga

## Ketika Kaus Kaki Menolak Tampil

Barnaby Plunkett memulai paginya seperti biasa: dengan secangkir teh Earl Grey encer dan perasaan samar bahwa alam semesta sedang mempermainkannya secara pribadi. Hari itu, permainan dimulai lebih awal. Ketika ia mencoba memakai kaus kakinya—pasangan favoritnya yang bermotif flamingo sedang bermain kriket—kaus kaki itu menolak muncul. Bukan hilang, tapi secara aktif menolak untuk terlihat di kakinya. Ia bisa merasakannya, kain wol gatal itu ada di sana, tapi secara visual, kakinya tampak... yah, tanpa kaus kaki.

"Aneh," gumam Barnaby pada teko tehnya, yang hari itu menampilkan border-radius: 50% yang membuatnya terlihat seperti bola logam kikuk. "Biasanya properti display: none; hanya berlaku untuk tagihan kartu kredit atau motivasi di Senin pagi."

Ia menghela napas, menerima nasib kakinya yang secara visual gundul, dan berangkat kerja di Departemen Pemilahan Data Sekunder dan Pengarsipan Dokumen Kurang Penting (DPDSDKDP), sebuah lembaga yang namanya saja sudah cukup untuk membuat orang tertidur dalam rapat.

Kota Monospace berdengung dengan energi CSS yang kacau pagi itu. Sebuah bus melayang sekitar tiga piksel di atas jalan karena properti position: relative; top: -3px; yang salah diterapkan. Seorang pria berteriak pada mesin penjual otomatis yang menolak memberikan minuman karena status :hover pada tombol tidak terpicu dengan benar. Dan yang paling mengganggu, warna langit tampak seperti #F0F8FF (AliceBlue) yang sedikit pudar, padahal seharusnya #87CEEB (SkyBlue) yang cerah. Ada sesuatu yang salah dengan stylesheet global.

## Jemima dan Masalah Z-Index

Di kantor, Barnaby menemukan temannya, Jemima Floop, sedang berjuang untuk duduk di kursinya. Atau lebih tepatnya, melalui kursinya. Jemima memiliki kondisi z-index kronis yang rendah, membuatnya seringkali muncul di belakang objek lain secara tak terduga. Hari ini sepertinya parah.

"Pagi, Barnaby," kata Jemima, suaranya sedikit teredam karena sebagian kepalanya tampak tertanam di sandaran kursi. "Kau lihat kunci mejaku? Sepertinya jatuh ke dalam laci lagi."

"Pagi, Jemima," balas Barnaby, berusaha tidak menatap langsung ke bagian kursi tempat hidung Jemima seharusnya berada. "Langit aneh hari ini, ya? Dan kaus kakiku tak terlihat."

"Oh, itu? Kudengar ada pembaruan stylesheet global semalam. Mungkin ada beberapa bug minor," kata Jemima, akhirnya berhasil memposisikan dirinya di atas kursi dengan sedikit usaha dan gerutuan tentang stacking context. "Agravain Pootle dari DTLG yang mengurusnya, kau tahu orangnya kan? Yang selalu memakai dasi kupu-kupu dengan gradien linier yang mengerikan?"

Barnaby bergidik. Agravain Pootle, Kepala Sub-Direktorat Penyelarasan Elemen dan Validasi Sintaksis di Departemen Tata Letak Global (DTLG). Pria itu adalah definisi birokrat perfeksionis yang terobsesi dengan aturan. Jika Pootle terlibat, ini bukan sekadar bug minor. Ini kemungkinan besar adalah bencana tipografi berskala besar yang dibungkus pita merah birokrasi.

Tiba-tiba, lampu kantor berkedip-kedip liar, dan sebuah pengumuman terdengar dari pengeras suara dengan suara monoton yang hanya bisa dihasilkan oleh sistem otomatis yang tidak cukup dibayar: "Pemberitahuan Sistem Global: Properti life-span untuk elemen dengan kelas .citizen sedang dalam proses deprecation. Harap perbarui inline style Anda atau konsultasikan dokumentasi DTLG Bab 4, Ayat 12b, Sub-bagian Zeta. Efek berlaku dalam… 24 jam standar."

Ruangan menjadi hening. Deprecation life-span? Itu… tidak bagus. Itu sangat, sangat tidak bagus. Itu setara dengan alam semesta yang berkata, "Waktu Anda hampir habis, semoga hari Anda menyenangkan."

Barnaby merasakan keringat dingin mulai terbentuk di margin: auto; dahinya. Ia punya firasat buruk bahwa inline style miliknya tidak cukup spesifik untuk menimpa aturan global baru ini.

(Perspektif Jemima Floop)

Jemima melihat kepanikan mulai menyebar di kantor seperti properti background-color: panic; yang diterapkan secara universal. Barnaby tampak sangat pucat, seolah opacity-nya turun menjadi 0.8. Jemima sendiri tidak terlalu khawatir; z-index-nya yang rendah seringkali membuatnya kebal terhadap beberapa aturan global yang lebih mengganggu. Kadang-kadang, ia bahkan tidak muncul di spreadsheet target kinerja. Namun, melihat wajah Barnaby, ia tahu ini serius. Mungkin lebih serius daripada insiden tahun lalu ketika gravitasi secara singkat diatur ke float: right; untuk seluruh belahan bumi selatan. Ia harus membantu Barnaby, meskipun itu berarti harus menavigasi labirin DTLG yang terkenal lebih membingungkan daripada nested tables era 90-an.

## Menjelajahi Sarang Birokrasi CSS

Perjalanan ke markas DTLG adalah pengalaman tersendiri. Liftnya bergerak secara horizontal karena seseorang secara keliru menerapkan transform: translateX(100%); pada kontainernya. Koridornya dilapisi dengan formulir birokrasi rangkap tujuh yang melayang-layang di udara, diatur oleh display: flex; justify-content: space-around;.

Mereka akhirnya menemukan kantor Agravain Pootle, sebuah ruangan kecil yang penuh sesak dengan monitor-monitor kuno yang menampilkan baris-baris kode CSS yang berkedip-kedip dan tumpukan map berwarna krem yang mengancam akan runtuh di bawah beratnya sendiri. Pootle sendiri sedang duduk di mejanya, dengan cemas menyesuaikan gradien linier pada dasi kupu-kupunya (background-image: linear-gradient(to right, #FF00FF, #FFFF00);).

"Tuan Pootle?" Barnaby memulai, mencoba menjaga suaranya tetap stabil, meskipun lantai di bawah kakinya terasa sedikit skewY(-5deg).

Pootle mendongak, matanya menyipit di balik kacamata tebal yang sepertinya memiliki properti filter: blur(1px); permanen. "Ah, ya? Ada perlu apa, elemen .citizen? Sedang sibuk menerapkan pembaruan penting untuk efisiensi rendering global."

"Pembaruan Anda… tampaknya akan mendeprecate properti life-span kami," kata Barnaby.

"Tepat sekali!" seru Pootle dengan bangga. "Kami menggantinya dengan sistem animation-duration yang lebih modern dan hemat sumber daya. Jauh lebih elegan! Semua elemen akan memiliki durasi standar, kecuali ditentukan lain dengan specificity yang memadai. Efisiensi!"

"Tapi durasi standarnya berapa?" tanya Jemima, yang saat itu setengah badannya menembus lemari arsip di belakang Pootle.

Pootle melambaikan tangannya dengan acuh. "Oh, detail teknis. Sesuatu yang sangat singkat, saya kira. Untuk menghemat bandwidth eksistensial. Yang penting adalah konsistensi!"

Barnaby merasa putus asa. Berdebat dengan Pootle tentang nuansa keberadaan manusia sama gunanya dengan mencoba menjelaskan konsep padding pada seekor kucing. "Tapi ini akan mempengaruhi semua orang! Ini bukan sekadar bug visual!"

"Nonsens," dengus Pootle. "Ini adalah optimalisasi. Sama seperti ketika kami mengganti semua font serif dengan sans-serif untuk keterbacaan universal. Ada sedikit protes di awal, tapi semua orang terbiasa pada akhirnya. Anda akan lihat." Ia kembali menatap monitornya, menggumamkan sesuatu tentang !important dan selector atribut.

## Jejak Kaki Digital dan Komentar Terlupakan

Barnaby merasa dunianya runtuh. Mereka akan dioptimalkan hingga lenyap. Saat itulah matanya menangkap sesuatu di salah satu monitor Pootle yang lebih tua, yang menampilkan log perubahan stylesheet global. Ada komentar lama, tertanggal beberapa tahun lalu:

/* Temporary fix for atmospheric opacity, review later - AP */  
body::before { content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(255, 255, 255, 0.01); z-index: 9999; pointer-events: none; }

\- AP. Agravain Pootle. Komentar inilah yang Barnaby ingat pernah lihat sekilas bertahun-tahun lalu di terminal publik. Fix sementara untuk opacity atmosfer? Menggunakan pseudo-element ::before pada body dengan z-index yang sangat tinggi? Itu adalah solusi yang ceroboh dan berpotensi menimbulkan masalah.

"Tuan Pootle," kata Barnaby perlahan, sebuah ide mulai terbentuk di kepalanya yang terasa seperti font-weight: bold;. "Pembaruan life-span Anda… apakah Anda menerapkannya menggunakan selector universal *?"

Pootle tampak tersinggung. "Tentu saja! Untuk memastikan cakupan maksimal! * { animation-duration: 0.1s !important; }. Bersih, efisien!"

Barnaby menunjuk ke komentar lama di monitor. "Tapi bagaimana dengan pseudo-element body::before yang Anda buat bertahun-tahun lalu? Selector universal juga akan menargetkannya, kan? Dengan z-index setinggi itu dan !important pada durasi animasi baru..."

Wajah Pootle memucat, warna kulitnya berubah dari #F5F5DC (Beige) menjadi #E6E6FA (Lavender). Ia buru-buru mengetik di keyboardnya, memeriksa kode.

Pseudo-element body::before, yang awalnya dimaksudkan sebagai lapisan transparan tipis untuk memperbaiki masalah atmosferik minor (yang mungkin tidak pernah ada), kini akan terpengaruh oleh aturan animation-duration: 0.1s !important;. Karena z-index-nya yang absurd (9999), lapisan tak terlihat ini akan menjadi elemen teratas dalam stacking context global. Dan karena animation-duration yang sangat singkat diterapkan padanya dengan !important, lapisan ini akan berkedip masuk dan keluar dari keberadaan setiap 0.1 detik, secara efektif membuat seluruh realitas berkedip seperti lampu sorot diskotik yang rusak parah di tingkat kuantum. Itu bukan sekadar deprecation life-span, itu adalah reboot paksa setiap sepersepuluh detik.

"Oh, dear," bisik Pootle. Gradien di dasi kupu-kupunya tampak berputar panik. "Saya… saya mungkin telah mengabaikan beberapa implikasi cascading."

## Solusi Spesifik yang Aneh

"Bagaimana cara menghentikannya?" desak Jemima, yang kini sepenuhnya menyatu dengan lemari arsip.

"Kita perlu menimpa aturan * untuk pseudo-element itu!" seru Pootle, jari-jarinya terbang di atas keyboard. "Tapi specificity-nya tinggi karena !important!"

"Bagaimana jika kita menambahkan selector ID pada body?" usul Barnaby. "ID memiliki specificity lebih tinggi daripada selector universal."

"Tidak bisa!" ratap Pootle. "Elemen body dikunci oleh DTLG tingkat atas! Tidak ada yang bisa memberinya ID tanpa tiga belas formulir persetujuan dan studi dampak lingkungan!"

Waktu hampir habis. Pengumuman sistem mulai menghitung mundur menit terakhir.

"Tunggu," kata Barnaby, teringat sesuatu yang ia baca di dokumentasi CSS yang paling tidak jelas saat mencoba membuat tombol formulirnya sejajar sempurna. "Bagaimana dengan selector :where()? Itu memiliki specificity nol! Jika kita membungkus selector body::before di dalam :where(), aturan * akan menang, TAPI jika kita membuat aturan lain yang lebih spesifik tanpa !important khusus untuk body::before itu..."

Pootle menatap Barnaby seolah baru saja menemukan partikel subatomik baru. "Selector :where()... Ya Tuhan, itu sangat tidak elegan, tapi... itu mungkin berhasil!"

Dengan tangan gemetar, Pootle mengetik baris kode baru, membungkus selector bermasalah itu:  
:where(body::before) { /* Aturan asli di sini, sekarang dengan specificity 0 */ }

Dan kemudian menambahkan aturan baru yang lebih spesifik tapi tanpa paksaan:  
html body::before { animation-duration: initial; /* Override tanpa !important */ }

Ia menekan Enter tepat saat hitungan mundur mencapai nol.

Tidak ada yang terjadi. Langit tetap #F0F8FF. Kaus kaki Barnaby masih tak terlihat. Jemima masih terjebak di lemari. Tapi, yang terpenting, realitas tidak mulai berkedip-kedip seperti lampu strobo kosmik. Bencana telah dihindari oleh penggunaan cerdik selector pseudo-class dengan specificity nol.

Pootle merosot di kursinya, dasi kupu-kupunya terkulai lemas (transform: rotate(180deg);). "Berhasil. Nyaris saja."

Barnaby menghela napas lega, meskipun ia masih tidak bisa melihat kakinya. Jemima berhasil menarik lengannya keluar dari lemari. "Jadi," katanya, "bisakah seseorang memperbaiki z-index saya sekarang? Atau setidaknya memberiku overflow: visible;?"

Pootle hanya mengerang. Ternyata, memperbaiki bug CSS global jauh lebih mudah daripada menangani permintaan layanan pelanggan individu. Barnaby menduga ia harus terbiasa dengan kaki yang tak terlihat untuk sementara waktu. Setidaknya, alam semesta tidak lagi mengancam untuk melakukan reboot setiap sepersepuluh detik. Itu, pikirnya, sudah merupakan peningkatan margin yang signifikan.

---

**Illustration:** "An absurdly bureaucratic office (Departemen Tata Letak Global). Agravain Pootle, a man with thick glasses and a horribly bright linear-gradient bow tie, stares in panic at a flickering retro computer monitor displaying CSS code. Barnaby Plunkett, an average man looking stressed, points frantically at the screen. Jemima Floop, a woman, is comically half-phased into a metal filing cabinet behind Pootle due to a low z-index. Floating forms and files drift in the air around them. The floor seems slightly skewed. Style: Whimsical, slightly chaotic, Douglas Adams-esque."
