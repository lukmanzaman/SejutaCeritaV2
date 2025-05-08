# Kode Merah Darah di Layar

## Malam Ketika Margin Memakan Kewarasan

Budi Santoso, seorang individu yang sebagian besar terdiri dari kafein, sisa-sisa harapan, dan pengetahuan mendalam tentang mengapa Internet Explorer versi 6 adalah kejahatan terhadap kemanusiaan digital, sedang menatap layar monitornya. Monitor itu, sebuah model lama yang berkedip dengan frekuensi yang mengganggu—cukup untuk membuat lalat buah mempertanyakan pilihan hidupnya—menampilkan musuh bebuyutannya malam itu: sebuah layout website yang lebih berantakan daripada rencana akhir pekan seorang mahasiswa tingkat akhir.

Kliennya, Pak Djatmiko—seorang pria yang keyakinan estetikanya tampaknya terbentuk dari campuran brosur properti tahun 80-an dan mimpi buruk geometris—menginginkan situsnya "lebih dinamis, tapi juga klasik, minimalis tapi meriah, dan yang paling penting, selesai kemarin." Permintaan standar, tentu saja, dalam profesi yang sering kali terasa seperti mencoba menjelaskan warna kepada batu.

Jam di dinding kantor—sebuah artefak plastik berbentuk kucing yang ekornya bergoyang seirama detik dengan antusiasme yang mencurigakan—menunjukkan pukul 02:17 dini hari. Di luar jendela, Jakarta sudah menyerah pada tidurnya, kecuali beberapa truk pengangkut sayur dan mungkin beberapa makhluk nokturnal lainnya yang memiliki jadwal lebih masuk akal daripada Budi. Rekan kerjanya, Wati, sudah pulang berjam-jam lalu, meninggalkan Budi sendirian dengan kode, kopi instan yang rasanya seperti kesedihan cair, dan keheningan kantor yang hanya dipecah oleh dengungan server dan kedipan monitor tadi.

Dalam keputusasaan mencari solusi cepat untuk masalah layout yang tampaknya menentang hukum fisika dan logika CSS, Budi melakukan apa yang dilakukan oleh setiap pengembang terhormat ketika terpojok: mencari kode orang lain di sudut-sudut tergelap internet. Setelah melewati beberapa forum usang yang desainnya membuat mata perih dan mengklik tautan yang seharusnya tidak pernah diklik, dia menemukan sebuah file bernama legacy_elegance.css. Deskripsinya singkat: "Solusi akhir untuk semua masalah layout. Gunakan dengan hati-hati."

"Hati-hati? Pfft," gumam Budi, tingkat kehati-hatiannya saat itu setara dengan lemming yang sedang mengikuti tur kelompok menuju tebing. Tanpa pikir panjang, dia mengunduh file itu dan menautkannya ke proyek HTML Pak Djatmiko.

Keajaiban terjadi. Atau setidaknya, sesuatu yang mendekati keajaiban dalam dunia CSS. Elemen-elemen yang tadinya saling tumpang tindih seperti penumpang KRL di jam sibuk, tiba-tiba rapi berjajar. Padding yang membengkak entah kenapa, kini sopan dan teratur. Semuanya tampak... sempurna. Terlalu sempurna.

## Div yang Menolak Mengambang ke Tempat Seharusnya

Budi bersandar di kursinya, merasa lega sekaligus sedikit curiga. Seperti menemukan dompet penuh uang di jalan yang sepi, rasanya terlalu bagus untuk menjadi kenyataan. Dia membuka file legacy_elegance.css itu untuk melihat isinya.

Isinya aneh. Sangat aneh. Selektornya panjang dan berbelit-belit, menggunakan kombinasi child combinator, adjacent sibling, dan pseudo-kelas yang tampaknya tidak masuk akal. Ada properti yang sudah usang seperti marquee-speed (yang bahkan tidak pernah didukung secara luas) dan komentar-komentar samar dalam bahasa yang tidak dikenali Budi, diselingi dengan bahasa Inggris yang patah-patah. Satu komentar menonjol: /* Warning: Adjusting 'haunt-level' property may cause unforeseen existential side-effects. Default: subtle. */

"Haunt-level?" Budi tertawa kecil. "Ini pasti kerjaan orang iseng." Dia mengabaikannya, menganggapnya sebagai easter egg aneh dari programmer eksentrik. Dia menyimpan pekerjaannya, merasa puas.

Saat itulah hal-hal mulai menjadi ganjil. Bukan ganjil ala "kopi saya habis", tapi ganjil ala "mengapa bayangan kursi saya bergerak sendiri ketika saya tidak melihat?"

Pertama, suhu ruangan terasa turun beberapa derajat. Budi menggigil, menyalahkan AC kantor yang memang terkenal temperamental. Lalu, dia menyadari bahwa properti color: #3a0101; (merah sangat gelap) yang diterapkan pada beberapa heading di layar, entah bagaimana membuat sudut-sudut ruangan tampak lebih gelap, hampir seperti... basah. Dia menggosok matanya, menyalahkan kelelahan.

Dia mencoba menggerakkan sebuah gambar di layar menggunakan position: relative; top: -10px;. Anehnya, cangkir kopinya di meja bergeser sekitar 10 piksel ke arah yang sama. Dia mengerjap. Mencobanya lagi. Cangkir itu bergeser lagi. "Oke, Budi," katanya pada diri sendiri, "terlalu banyak kafein. Atau mungkin gravitasi sedang melakukan pembaruan sistem."

Dia memutuskan untuk menguji properti opacity: 0.5; pada sebuah div. Saat dia mengetiknya, tubuhnya sendiri terasa sedikit transparan. Dia bisa melihat garis samar keyboard melalui tangannya. Kepanikan mulai merayap naik di tenggorokannya seperti kode JavaScript yang salah. Dia buru-buru menghapus properti itu. Tangannya kembali solid. Jantungnya berdebar lebih kencang daripada refresh rate monitor gaming.

"Ini tidak nyata," bisiknya. "Ini hanya bug. Mungkin browser cache perlu dibersihkan." Dia mencoba membersihkan cache, me-restart browser, bahkan me-restart komputernya. Tapi efeknya tetap ada. Setiap kali dia memuat ulang halaman dengan legacy_elegance.css aktif, dunia di sekitarnya tampak merespons properti CSS tersebut.

Properti z-index: -1; membuatnya merasa seperti tenggelam ke dalam kursinya. text-shadow: 2px 2px 8px #000; membuat bayangan objek nyata di ruangan menjadi lebih panjang dan menari-nari. Dan yang paling mengerikan, properti cursor: wait; tampaknya memperlambat waktu di sekitarnya selama beberapa detik setiap kali mouse-nya melayang di atas elemen yang ditargetkan.

## Properti yang Seharusnya Tidak Pernah Di-Inherit

Budi mulai panik sungguhan. Dia mencoba menghapus tautan ke legacy_elegance.css. Tapi setiap kali dia mencoba menghapus baris <link rel="stylesheet" href="legacy_elegance.css">, tangannya akan gemetar hebat atau tiba-tiba ada error aneh muncul di editor kodenya, mencegah penghapusan. File itu sepertinya tidak ingin pergi.

Dia teringat komentar aneh: /* Warning: Adjusting 'haunt-level' property... */. Dengan tangan gemetar, dia membuka file CSS itu lagi. Dia mencari properti haunt-level. Ternyata properti itu ada di dalam selektor :root (yang berarti berlaku global), dan nilainya disetel ke subtle.

"Kalau subtle saja begini," pikir Budi, "bagaimana kalau nilainya diubah?" Rasa ingin tahu seorang programmer—dorongan berbahaya yang sama yang membuat orang mengklik tombol "Jangan Tekan Tombol Ini"—menguasainya.

Dia mencoba mengubahnya menjadi haunt-level: none;.

Layar monitor berkedip hebat. Lampu neon di langit-langit meledak dalam hujan percikan api kecil. Komputer Budi mengeluarkan suara mendengung keras, seperti seekor lebah raksasa yang terjebak dalam kaleng biskuit. Tiba-tiba, semua teks di layar berubah menjadi simbol-simbol aneh yang berdenyut, dan sebuah pesan muncul di tengah layar, ditulis dengan font yang tampak seperti tetesan darah digital:

ERROR 666: CASCADE FAILURE. REALITY STYLESHEET CORRUPTED. ATTEMPTING TO REVERT TO LAST KNOWN STABLE NIGHTMARE.

"Tidak, tidak, tidak!" teriak Budi, panik mencoba menekan Ctrl+Z, seolah-olah kombinasi tombol itu bisa membatalkan kerusakan pada struktur realitas itu sendiri.

Saat itulah dia menyadari sesuatu yang lebih mengerikan. Komentar-komentar dalam bahasa aneh di file CSS itu... dia mulai memahaminya. Itu bukan bahasa pemrograman kuno atau lelucon. Itu adalah semacam... mantra? Atau instruksi untuk entitas yang seharusnya tidak pernah dipanggil melalui stylesheet. File legacy_elegance.css bukanlah sekadar kode. Itu adalah penjara digital, atau mungkin portal, untuk sesuatu yang sangat tua dan sangat, sangat tidak senang dengan padding yang tidak konsisten.

Dia melihat ke arah pintu kantor. Bayangan di bawah pintu tampak menggeliat. Gagang pintu berputar perlahan, meskipun tidak ada orang di sana.

Budi menelan ludah, tenggorokannya kering. Dia teringat properti lain yang dia abaikan, sebuah properti kustom aneh: \--escape-hatch-visibility: hidden;. Dengan harapan terakhir yang nyaris padam, dia mencari properti itu di kode dan mengubah nilainya menjadi visible.

Tidak ada yang terjadi di layar. Tapi di dinding di belakang monitornya, sebuah garis cahaya tipis muncul, membentuk persegi panjang seukuran pintu. Pintu darurat digital? Atau jebakan lain?

Di sisi lain, suara garukan lembut terdengar dari balik pintu kantor yang asli. Sesuatu ingin masuk.

Budi tidak punya banyak waktu untuk mempertimbangkan pilihan yang jelas-jelas sama buruknya. Dengan teriakan yang lebih mirip pekikan tikus terjepit, dia melompat dari kursinya dan berlari menuju pintu cahaya di dinding. Dia tidak tahu apa yang menantinya di sana—mungkin dimensi lain yang penuh dengan bug visual dan layout tabel era 90-an—tapi itu pasti lebih baik daripada menghadapi apa pun yang sedang mencoba mendobrak pintu kantornya dengan properti force: maximum;.

Dia melompat melewati ambang cahaya itu, dan pintu itu lenyap seketika di belakangnya, meninggalkan kantor yang sunyi kembali, kecuali monitor yang masih menampilkan pesan error mengerikan dan file legacy_elegance.css yang berdenyut pelan di layar, menunggu korban berikutnya yang putus asa mencari solusi layout cepat. Mungkin Pak Djatmiko akan menyukai tampilan baru kantor Budi saat dia datang pagi nanti. Atau mungkin tidak. Sulit dikatakan dengan selera pria itu.

---

**Illustration:** "A terrified web developer, Budi, frantically typing on a glowing keyboard while his coffee cup slides unnaturally across the desk by itself. In the background, the office walls seem to ripple slightly, and shadows in the corners look suspiciously like poorly rendered CSS box-shadows. A digital error message glows ominously on his monitor: 'ERROR 666: CASCADE FAILURE'."
