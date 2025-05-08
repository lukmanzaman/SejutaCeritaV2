# Nasib Ditentukan Gaya Lembar Riwayat Hidup

## Departemen Sumber Daya Manusia dan Ketidakpastian Kuanta

Di lantai tujuh Gedung Menara Aspirasi Abadi, tempat Divisi Sumber Daya Manusia (SDM) PT Gemilang Raya Berkelanjutan bersarang, suasana hari itu sedikit lebih tegang dari biasanya. Bukan karena audit mendadak atau gosip pemotongan bonus akhir tahun (meski keduanya selalu menjadi kemungkinan yang menggantung seperti awan mendung rendah di atas kepala para karyawan), melainkan karena pengenalan sistem baru yang revolusioner: Roda Keberuntungan Penilaian Kinerja Digital Interaktif, atau disingkat RKPDKI.

Ide ini lahir dari kepala Bagian Pengembangan Sumber Daya Manusia, Pak Baskoro, seorang pria yang keyakinannya pada sinergi teknologi dan spiritualitas hanya dilampaui oleh kecintaannya pada akronim yang tidak perlu panjang. Menurut presentasi PowerPoint-nya yang memukau (lengkap dengan transisi *dissolve* dan *sound effect* tepuk tangan), RKPDKI akan membawa transparansi dan elemen 'kejutan menyenangkan' ke dalam proses evaluasi tahunan yang biasanya membosankan dan penuh kecemasan.

"Bayangkan," seru Pak Baskoro pada rapat divisi pagi itu, matanya berbinar antusias, "Tidak ada lagi formulir kertas yang membosankan! Tidak ada lagi bias subjektif! Nasib kenaikan gaji Anda, bonus Anda, bahkan posisi parkir Anda... akan ditentukan oleh putaran roda digital yang adil dan dikendalikan oleh algoritma canggih!"

Di sudut ruangan, Wawan, Staf Junior Pemroses Data Karyawan, merasa perutnya melilit. Bukan karena prospek kenaikan gaji yang ditentukan oleh keberuntungan semata – ia sudah lama pasrah pada ketidakpastian kosmik yang mengatur hidupnya – tetapi karena ialah yang ditugaskan untuk, meminjam istilah Pak Baskoro, "mengimplementasikan *stylesheet cascading* untuk antarmuka RKPDKI". Dalam bahasa manusia normal, Wawan harus membuat tampilan Roda Keberuntungan itu di halaman intranet perusahaan menggunakan HTML dan CSS.

Masalahnya, Wawan belajar CSS dari tutorial YouTube berdurasi 15 menit dan beberapa utas forum daring yang dipenuhi argumen sengit tentang penggunaan `!important`. Keahliannya lebih condong ke arah memastikan data tanggal lahir karyawan tidak secara misterius berubah menjadi resep kue lapis legit di database.

## Hari Implementasi dan Kekacauan Bergaya

Hari peluncuran RKPDKI tiba. Seluruh divisi SDM berkumpul di ruang rapat utama, menatap layar proyektor besar yang menampilkan halaman intranet dengan Roda Keberuntungan digital buatan Wawan. Roda itu berwarna-warni cerah, mungkin terlalu cerah, dengan gradien pelangi yang tampaknya melanggar beberapa hukum fisika optik dan estetika dasar. Di tengahnya, ada tombol besar bertuliskan "PUTAR NASIB ANDA!".

Pak Baskoro, dengan senyum lebar, mempersilakan Bu Ratna, Kepala Divisi yang tampak skeptis tapi terlalu sopan untuk menolak, mencoba pertama kali. "Silakan, Bu Ratna! Mari kita lihat kejutan apa yang alam semesta siapkan untuk Anda!"

Bu Ratna mengklik tombol itu dengan ragu. Roda berputar di layar, disertai *sound effect* kasino murahan yang dipilih Wawan dari pustaka suara gratis. Jarum digital berputar liar sebelum akhirnya melambat dan... berhenti di segmen bertuliskan "Bonus Kejutan: Voucher Pijat Refleksi Kaki Selama 10 Menit".

Ruangan hening sejenak. Pak Baskoro bertepuk tangan kikuk. "Luar biasa! Sebuah awal yang menjanjikan!"

Giliran berikutnya adalah Pak Tejo dari bagian Kompensasi dan Benefit. Ia mengklik tombol dengan semangat. Roda berputar, jarum melambat, dan berhenti di... "Penugasan Ulang: Menjadi Maskot Perusahaan (Kostum Beruang)".

Pak Tejo memucat. Pak Baskoro buru-buru menjelaskan, "Ah, ini pasti salah satu opsi 'pengembangan karakter' yang kami masukkan! Kesempatan bagus untuk keluar dari zona nyaman, Pak Tejo!"

Wawan mulai berkeringat dingin. Ia yakin tidak pernah memasukkan opsi "Maskot Perusahaan" ke dalam data roda. Ia melirik kode CSS yang ia tulis semalam suntuk. Mungkin ada yang salah dengan properti `transform: rotate()`? Atau mungkin properti `z-index` yang ia utak-atik tanpa paham betul fungsinya?

Kekacauan benar-benar dimulai saat giliran Marni, staf administrasi yang terkenal sering salah mengirim email ke seluruh perusahaan. Ia mengklik tombol, roda berputar, dan berhenti di segmen yang... kosong. Sama sekali tidak ada teks.

"Hmm," gumam Pak Baskoro, "Mungkin ini berarti... status quo? Atau mungkin... pencerahan?"

Tiba-tiba, layar proyektor berkedip. Warna roda berubah menjadi abu-abu monoton. Tombol "PUTAR NASIB ANDA!" menghilang, digantikan oleh tulisan kecil: `Error 404: Nasib Not Found. Trying again with default parameters...`

Lalu, roda itu mulai berputar lagi dengan sendirinya, kali ini dengan kecepatan mengerikan. Segmen-segmennya berubah menjadi kode-kode aneh: `#FF00FF`, `font-family: 'Comic Sans MS'`, `border-radius: 50% !important;`, `display: none;`.

"Wawan!" bentak Pak Baskoro, "Apa yang terjadi dengan *stylesheet* ini?!"

Wawan panik. Ia membuka laptopnya, mencoba mengakses kode sumber halaman intranet. Dan saat itulah ia melihatnya. Di bagian paling bawah file `style.css`, di bawah ratusan baris kode coba-coba yang ia tulis, ada satu baris komentar yang ia tambahkan dini hari tadi sebagai pengingat:

`/* TODO: Hapus bagian ini sebelum live. Ini terhubung ke database penilaian lama Pak Joko IT yang isinya aneh-aneh karena dia iseng. Jangan tanya kenapa bisa terhubung, ini warisan kode spaghetti. */`

Pak Joko dari Divisi IT adalah sosok legendaris di perusahaan. Ia percaya bahwa sistem *firewall* terbaik adalah kombinasi dari doa, kabel LAN berwarna keberuntungan, dan database SQL rahasia tempat ia menyimpan pemikirannya tentang konspirasi alien, resep sambal terasi terpedas di galaksi, dan, rupanya, daftar hukuman absurd untuk karyawan yang menurutnya kurang kompeten.

Entah bagaimana, dalam kelelahan dan keputusasaannya dengan CSS, Wawan secara tidak sengaja membuat *selector* CSS yang sangat spesifik (`div#roda-keberuntungan > span.segmen[data-value^="karyawan-"]:nth-child(odd):hover`) yang entah bagaimana terhubung langsung ke database *legacy* Pak Joko tersebut setiap kali seseorang mengarahkan kursor ke segmen ganjil. Roda Keberuntungan yang seharusnya adil dan modern itu ternyata secara berkala mengambil data 'hukuman' dari database paling kacau di seluruh perusahaan. Segmen kosong Marni? Itu terjadi karena namanya tidak ada di database Pak Joko (Pak Joko menyukai Marni karena sering membawakannya gorengan). Voucher pijat Bu Ratna? Kebetulan nama Bu Ratna mirip dengan nama terapis pijat langganan Pak Joko. Kostum beruang Pak Tejo? Jangan ditanya.

## Resolusi Gaya Lembar yang Tidak Terduga

Saat Wawan menjelaskan penemuannya dengan tergagap, roda di layar proyektor akhirnya berhenti berputar. Kali ini mendarat di segmen baru yang muncul entah dari mana, menampilkan foto Pak Baskoro dengan tulisan besar: `PROMOSI: Menjadi Kepala Divisi Eksperimen Absurditas Korporat (Gaji Tetap)`.

Pak Baskoro menatap layar, lalu ke Wawan, lalu kembali ke layar. Senyum perlahan terkembang di wajahnya. "Saya selalu tahu," katanya dengan nada penuh kemenangan, "Bahwa inovasi sejati terkadang datang dari tempat yang paling tidak terduga! Wawan, Anda baru saja membuktikan nilai *serendipity* dalam manajemen sumber daya manusia! Dan Pak Joko... pria itu jenius!"

Sejak hari itu, RKPDKI tidak pernah digunakan lagi untuk penilaian kinerja sungguhan. Namun, halaman intranet itu tetap ada, sesekali diakses oleh karyawan yang bosan untuk melihat 'nasib' acak apa yang akan muncul dari database Pak Joko. Wawan tetap pada posisinya, meski kini ia dikenal sebagai "Penyihir CSS yang Memanggil Roh Database Kuno". Dan Pak Tejo? Ia tidak pernah benar-benar harus memakai kostum beruang, tapi ia menyimpan ketakutan irasional terhadap maskot perusahaan seumur hidupnya. Semua berkat kekuatan *stylesheet cascading* yang disalahpahami dan warisan kode seorang teknisi IT eksentrik.

---
**Illustration:** "A brightly colored, slightly garish digital wheel of fortune displayed on an old projector screen in a drab office meeting room. Around it, office workers in bland attire react with comical horror and confusion. One man is pale seeing a bear costume icon on the wheel. Another man in the corner (Wawan) is sweating profusely over a laptop displaying chaotic CSS code. The wheel itself shows bizarre options like '#FF00FF', 'Comic Sans MS', and a tiny picture of a man being assigned to wear a bear costume. The overall style is cartoonish and absurd."