# Perangkat Penyeduh Kode Kusut

## Babak Satu Dimana Teh Adalah Isu Serius

Kantor Solusi Semu Integrasi (SSI) adalah tempat di mana efisiensi dianggap sebagai mitos urban yang diceritakan untuk menakut-nakuti karyawan baru, dan di mana rapat bisa dijadwalkan untuk membahas penjadwalan rapat berikutnya. Di jantung kerajaan birokrasi ini, tepatnya di pantry lantai tujuh yang terlalu terang dan berbau samar disinfektan lemon, berdiri sebuah artefak yang dipuja sekaligus ditakuti: Teko Otomatis Termodinamika Model T-800, atau yang lebih dikenal sebagai "Si Pendidih".

Si Pendidih bukanlah teko biasa. Ia terhubung ke jaringan internal perusahaan, memiliki antarmuka web sendiri, dan konon bisa menyeduh empat puluh dua jenis teh berbeda, termasuk beberapa yang kemungkinan besar hanya ada dalam imajinasi departemen pemasaran. Untuk memesan secangkir Earl Grey, misalnya, seseorang harus login ke portal intranet, menavigasi tiga submenu, mengisi formulir permintaan teh digital (Formulir TEH-07b), menyetujui syarat dan ketentuan sepanjang lima halaman (yang tidak pernah dibaca siapa pun), dan mengklik tombol "Mulai Ekstraksi Aroma" yang posisinya selalu berubah-ubah tergantung fase bulan atau mungkin mood server.

Adalah Barnaby Wibisono, karyawan baru di divisi Optimalisasi Sinergi Horizontal (sebuah divisi yang tugas utamanya masih menjadi misteri bahkan bagi kepala divisinya sendiri), yang pada suatu Selasa pagi yang kelabu mendapati dirinya berhadapan dengan Si Pendidih. Barnaby hanya ingin secangkir teh melati sederhana. Dia tidak meminta banyak. Hanya kafein cair hangat untuk membantunya bertahan melewati presentasi PowerPoint sepanjang tiga jam tentang "Pentingnya Memanfaatkan Paradigma Proaktif dalam Dinamika Pasar Pasca-Modern".

## Babak Dua Dimana Sebuah Tombol Bergeser dan Alam Semesta Digital Bergetar

Antarmuka web Si Pendidih adalah sebuah mahakarya desain yang buruk. Teks tumpang tindih, gambar ikon teh terlihat seperti noda tinta acak, dan tombol-tombolnya tampak sengaja ditempatkan di lokasi paling tidak intuitif. Barnaby, yang memiliki sedikit latar belakang dalam pengembangan web dari pekerjaan sebelumnya (di mana dia pernah secara tidak sengaja membuat seluruh situs web perusahaan menampilkan teks dalam Comic Sans selama sehari penuh), memutuskan untuk mengambil tindakan.

"Ini konyol," gumamnya. "Tombol 'Mulai Ekstraksi Aroma' ini seharusnya ada di tengah, bukan tersembunyi di bawah peringatan hukum tentang potensi luka bakar akibat uap."

Dengan keberanian seorang martir kafein, Barnaby membuka *developer tools* di perambannya. Dia menemukan elemen tombol tersebut, terbungkus dalam lapisan `<div>` yang tak terhitung jumlahnya seperti mumi digital. Dia melihat sebaris kode CSS yang tampak mencurigakan: `position: absolute; bottom: -50px; left: calc(100% - 30px); /* Jangan sentuh ini! Warisan Pak Budi! */`.

"Ah, Pak Budi," pikir Barnaby. "Pasti seorang jenius desain." Sambil mengabaikan komentar peringatan itu (karena siapa yang membaca komentar dalam kode?), Barnaby dengan percaya diri mengetik: `margin: 0 auto; display: block; /* Agar lebih waras */`.

Tombol itu seketika melompat ke tengah layar antarmuka teko. Barnaby tersenyum puas. Dia mengklik tombol itu. Si Pendidih berdengung lembut, dan beberapa saat kemudian, secangkir teh melati yang tampak normal (setidaknya secara visual) tersaji. Sukses! Barnaby membawa tehnya kembali ke kubikelnya, merasa seperti pahlawan digital kecil.

Dia tidak menyadari bahwa properti CSS yang dia ubah, yang terikat pada kelas bernama `.tombol-utama-penting-sekali-jangan-diubah`, entah bagaimana, melalui serangkaian ketergantungan gaya global yang hanya bisa dipahami oleh arsitek sistem asli (yang sudah lama pensiun dan sekarang beternak alpaka di Puncak), juga digunakan untuk mengatur tata letak *setiap* elemen penting di seluruh intranet SSI.

Dalam lima menit, kekacauan meletus.

## Babak Tiga Dimana Intranet Menjadi Kanvas Abstrak

Telepon mulai berdering tanpa henti. Email panik membanjiri inbox. Laporan awal menyebutkan bahwa portal SDM kini menampilkan daftar gaji karyawan secara acak di halaman utama. Formulir pengajuan cuti berubah menjadi serangkaian kotak centang berwarna pelangi yang tidak bisa diklik. Logo perusahaan di setiap halaman tergencet menjadi satu piksel horizontal. Dashboard penjualan menampilkan grafik pai yang menyerupai ledakan pabrik kembang api.

Agatha Puspita, Kepala Sinergi Digital dan Keamanan Siber Holistik (gelar jabatan yang lebih panjang dari rata-rata novel), melangkah keluar dari kantor kacanya dengan aura seorang jenderal yang baru saja kehilangan benteng terakhirnya karena serangan merpati pos yang salah alamat. Matanya menyipit, meneliti layar monitor karyawan yang menampilkan kekacauan warna-warni.

"Kode Merah!" serunya, suaranya membelah kepanikan. "Karantina jaringan! Tim Tanggap Insiden CSS, berkumpul di Ruang Kendali Krisis Digital sekarang! Bawa donat!"

Investigasi dimulai dengan kecepatan glasial yang menjadi ciri khas SSI. Teori-teori liar bermunculan: serangan peretas dari Korea Utara, sabotase industri dari pesaing mereka (Perusahaan Solusi Ilusi Terpadu), atau mungkin hanya server yang lelah dengan eksistensinya. Barnaby, menyeruput teh melatinya dengan gugup, berusaha terlihat sibuk dengan mengatur ulang posisi stapler di mejanya.

Agatha, seorang wanita yang bisa menemukan *typo* dalam kode biner, memimpin penyelidikan dengan ketelitian seorang ahli bedah saraf yang sedang memisahkan atom. Dia menelusuri log akses, menganalisis *firewall*, bahkan mewawancarai petugas kebersihan tentang aktivitas mencurigakan di dekat rak server.

"Ini aneh," kata Agatha kepada timnya, menunjuk log perubahan CSS terbaru. "Ada modifikasi kecil pada file `gaya-global-utama-warisan.css` sekitar pukul 09:17 pagi ini. Tepat sebelum... *ini* terjadi." Dia menunjuk layar yang menampilkan logo perusahaan yang kini berbentuk seperti amuba yang sedang sakit perut. "Perubahannya... astaga... hanya menambahkan `margin: 0 auto;` pada kelas `.tombol-utama-penting-sekali-jangan-diubah`."

Keheningan melanda ruangan. Semua mata tertuju pada Agatha.

"Kelas itu," lanjutnya pelan, "digunakan oleh... antarmuka Si Pendidih."

Pandangan kolektif tim beralih ke arah pantry. Di sana, Si Pendidih berdiri dengan angkuh, tidak menyadari kekacauan kosmik digital yang telah dipicunya.

## Babak Empat Dimana Pahlawan Secara Tidak Sengaja Diciptakan

Penelusuran cepat log akses antarmuka teko mengarah langsung ke workstation Barnaby Wibisono. Agatha dan dua petugas keamanan siber bertubuh besar (yang tampaknya direkrut dari klub gulat lokal) mendekati kubikel Barnaby.

Barnaby, melihat mereka datang, hampir menumpahkan sisa tehnya. Dia memutuskan bahwa kejujuran adalah kebijakan terbaik, terutama ketika salah satu petugas keamanan bisa menggunakan lengannya sebagai tusuk gigi.

"Eh, iya, Bu Agatha," katanya tergagap. "Saya hanya... saya mencoba memindahkan tombol itu. Di antarmuka teko. Agak... mengganggu posisinya."

Agatha menatap Barnaby lama, ekspresinya tak terbaca. Lalu, sudut bibirnya sedikit terangkat, sesuatu yang jarang terjadi dan biasanya menandakan penemuan bug kritis atau diskon besar di toko kue favoritnya.

"Wibisono," katanya. "Anda baru saja, secara tidak sengaja, melakukan *stress test* paling komprehensif terhadap infrastruktur CSS global kita. Anda telah mengekspos kerentanan sistemik yang telah kita abaikan selama bertahun-tahun karena... yah, karena Pak Budi."

Sebelum Barnaby bisa bertanya siapa Pak Budi ini sebenarnya, CEO perusahaan, Pak Herman Kertanegara (seorang pria yang percaya bahwa *buzzword* bisa menggantikan strategi bisnis), muncul entah dari mana.

"Luar biasa! Inovatif! Disruptif!" seru Pak Herman, menepuk punggung Barnaby cukup keras hingga paru-parunya bergetar. "Ini adalah jenis pemikiran *out-of-the-box* yang kita butuhkan! Wibisono, Anda telah menunjukkan kepada kita betapa rapuhnya sistem lama kita! Sebagai ganjarannya, Anda saya promosikan menjadi Kepala Proyek Revitalisasi Antarmuka Intranet Total! Si Pendidih akan kita museumkan. Selamat!"

Barnaby menatap kosong. Dia datang pagi ini hanya untuk secangkir teh. Kini dia bertanggung jawab untuk memperbaiki kekacauan digital yang dia ciptakan, sebuah tugas yang kemungkinan akan memakan sisa masa mudanya. Dia melirik Si Pendidih di pantry, yang kini tampak menyeringai padanya. Atau mungkin itu hanya pantulan lampu neon. Dengan Si Pendidih, sulit untuk memastikannya. Setidaknya, dia berhasil mendapatkan tehnya. Itu harus dihitung sebagai sesuatu, bukan?

---
**Illustration:** "A frantic office scene in chaos. Computer monitors display wildly broken website layouts with clashing colors and oversized fonts. In the center, a sleek, overly complex teapot sits on a pedestal, glowing faintly. A nervous-looking employee (Barnaby) holds a teacup, looking terrified as a stern woman in a suit (Agatha) points accusingly at the teapot's web interface displayed on a nearby tablet, showing highlighted CSS code with '!important' tags everywhere. The CEO beams proudly in the background amidst the digital mayhem."