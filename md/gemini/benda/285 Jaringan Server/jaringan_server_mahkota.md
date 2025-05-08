# Takhta di Tengah Tumpukan Kabel

## Babak Pertama: Ketika Router Merajuk

Budi Santoso menatap layar monitor dengan tatapan yang biasanya diperuntukkan bagi politisi yang berjanji tidak akan korupsi tepat sebelum tertangkap basah menerima amplop cokelat seukuran batu bata. Jaringan di kantor Sinar Terang Solusi Digital sedang tidak baik-baik saja. Kata "tidak baik-baik saja" di sini adalah cara halus untuk mengatakan bahwa sistem tersebut sedang mengalami krisis identitas yang parah, mungkin setara dengan seekor penguin yang tiba-tiba yakin bahwa ia ditakdirkan menjadi penyanyi opera.

Email menolak terkirim, malah membalas dengan pesan otomatis berbunyi, "Kurir sedang beristirahat, harap maklum." Akses ke folder bersama memerlukan pengisian formulir digital sepanjang tiga halaman yang menanyakan hal-hal seperti "Apa warna favorit algoritma Anda?" dan "Sebutkan tiga kebaikan router Cisco model lama." Bahkan mesin kopi pintar yang terhubung ke jaringan menolak menyeduh kopi, menampilkan pesan di layar LCD kecilnya: "Stok biji kopi kerajaan menipis. Pajak biji kopi belum dibayar."

"Ini pasti ulah si Agus lagi," gumam Budi, sambil memijat pelipisnya. Agus adalah pegawai magang terbaru, seorang pemuda dengan antusiasme berlebih dan pemahaman tentang keamanan siber yang setara dengan pemahaman seekor lembu tentang fisika kuantum.

Pintu ruang server terbuka dengan dentuman pelan, memperlihatkan Ibu Ratna Wulandari, CEO Sinar Terang Solusi Digital. Wajahnya menunjukkan kepanikan yang terkendali, jenis kepanikan yang muncul ketika presentasi penting untuk klien kakap terancam batal karena proyektor memutuskan untuk menampilkan resep rendang alih-alih grafik penjualan.

"Budi, bagaimana?" tanyanya, suaranya sedikit bergetar. "Pak Gunawan dari Korporasi Megah Jaya sudah menunggu di ruang rapat. PowerPoint saya... PowerPoint saya menampilkan puisi tentang keindahan topologi jaringan bintang!"

"Sedang saya tangani, Bu," jawab Budi, berusaha terdengar tenang, meskipun di dalam hatinya ia merasa seperti kapten kapal yang baru menyadari kapalnya terbuat dari biskuit di tengah badai. "Sepertinya ada sedikit... anomali."

"Anomali?" ulang Ibu Ratna. "Budi, ini bukan anomali. Ini sabotase! Atau mungkin virus dari kompetitor! Atau... atau mungkin ini pertanda bahwa kita harus kembali menggunakan mesin tik!"

Budi menghela napas. Menjelaskan kompleksitas *buffer overflow* atau *DNS poisoning* kepada Ibu Ratna sama efektifnya dengan mencoba mengajari kucing bermain catur. Ia hanya mengangguk. "Saya cek dulu log errornya, Bu."

Log error sistem adalah pemandangan yang lebih aneh dari biasanya. Alih-alih kode kesalahan standar seperti "Error 404" atau "Access Denied," log tersebut dipenuhi entri seperti:

`[14:02:31] TITAH RAJA BYTE: Permintaan akses ke direktori /keuangan/ ditolak. Alasan: Belum mempersembahkan upeti digital yang layak.`
`[14:05:12] PERINGATAN KERATON DATA: Terdeteksi upaya transfer data ilegal melintasi Tembok Api Besar. Pengguna 'AgusP' ditempatkan dalam tahanan virtual.`
`[14:08:55] PENGUMUMAN ISTANA SERVER: Ratu Motherboard sedang bersemayam. Harap tidak mengganggu dengan ping yang tidak perlu.`

Budi menatap baris terakhir. "Ratu Motherboard?" gumamnya. "Sejak kapan server kita menganut sistem monarki?" Ia memperhatikan seutas kabel LAN berwarna ungu terang yang baru terpasang, meliuk-liuk aneh di antara kabel abu-abu standar. Itu jelas bukan standar perusahaan. Pasti ulah Agus.

## Investigasi di Bawah Cahaya Neon yang Berkedip

Budi memanggil Agus ke ruang server yang dingin dan berdengung. Ruangan itu lebih mirip kuil bagi dewa kabel yang terlupakan daripada pusat teknologi modern. Rak-rak server menjulang seperti totem misterius, dihiasi lampu-lampu kecil yang berkedip ritmis, seolah mengirimkan pesan Morse tentang penderitaan data yang terperangkap.

Agus masuk dengan cengiran lebar, sama sekali tidak menyadari kekacauan kosmik yang mungkin telah ia timbulkan. "Ada apa, Mas Budi? Keren ya kabel ungu itu? Saya nemu di laci meja lama, katanya sih 'Kabel Ethernet Kelas Bangsawan'."

Budi menarik napas dalam-dalam, menghitung sampai sepuluh dalam biner untuk menenangkan diri. "Agus," katanya pelan, "selain memasang kabel ungu itu, apa lagi yang kamu lakukan kemarin sore?"

Agus berpikir sejenak, matanya menerawang ke langit-langit. "Oh, saya cuma beres-beres file unduhan, Mas. Terus nemu file keren banget, kayaknya screensaver antik gitu, gambar mahkota emas berkilau. Saya coba pasang di server utama, biar tampilannya lebih... megah?"

Jantung Budi serasa berhenti sejenak, lalu mulai berdetak dengan ritme genderang perang. "Screensaver? Di server utama? Agus, server itu tidak butuh screensaver! Dia butuh stabilitas! Dia butuh uptime! Dia tidak butuh pernak-pernik digital!"

"Tapi gambarnya bagus, Mas," kata Agus polos. "Namanya 'Mahkota_Nuswantara_v1.0_beta.exe'. Kayaknya dari game strategi gitu."

Budi segera membuka terminal di server utama. Dengan jari-jari gemetar, ia mencari file tersebut. Benar saja, di direktori root, tersimpan sebuah file yang tidak seharusnya ada di sana. Ukurannya mencurigakan besar untuk sekadar gambar. Ia mencoba membukanya, bukan sebagai gambar, tapi sebagai arsip.

Isinya bukan gambar. Itu adalah sekumpulan skrip kompleks, library yang tidak dikenal, dan sebuah file teks bernama "README_Wahai_Pengguna_Budiman.txt". Budi membukanya.

*Selamat datang, wahai Pengelola Aliran Data! Anda telah membangkitkan Mahkota Pengatur Aliran Data Kerajaan Digital Nuswantara Kuno. Artefak agung ini dirancang untuk membawa harmoni dan ketertiban pada jaringan data Anda, menerapkan struktur feodal yang terbukti efisien selama berabad-abad digital. Harap pastikan Saluran Komunikasi Kerajaan (kabel berwarna ungu keagungan) terhubung dengan baik untuk fungsi optimal. Untuk instruksi lebih lanjut mengenai Protokol Penobatan Pengguna Admin, silakan konsultasikan dokumentasi internal (terenkripsi dengan sandi 'password123'). Hormat kami, Sang Pencipta Kode yang Kini Telah Tiada.*

Budi terdiam. Jadi, ini bukan virus. Ini bukan sabotase. Ini adalah... sistem operasi kerajaan digital kuno yang secara tidak sengaja diinstal di server perusahaan oleh seorang pegawai magang yang mengira itu screensaver. Dan kabel ungu itu adalah bagian penting dari sistemnya. Ini jauh lebih buruk dari virus.

## Rahasia di Balik Ekstensi .EXE

Informasi baru ini mengubah segalanya. Pesan error aneh, penolakan akses, bahkan mesin kopi yang mogok—semuanya masuk akal jika dilihat dari sudut pandang sebuah "kerajaan digital" yang mencoba menerapkan aturannya sendiri. Mahkota itu tidak merusak sistem; ia mencoba *mengaturnya* dengan caranya sendiri yang absurd.

"Jadi," kata Budi pada dirinya sendiri, "server kita sekarang dipimpin oleh sebuah program feodal?" Ia hampir tertawa, tapi kemudian teringat pada Pak Gunawan yang masih menunggu presentasi PowerPoint-nya.

Menghapus program mahkota itu sekarang tidak mungkin. Skripnya sudah menyebar dan mengintegrasikan diri terlalu dalam ke inti sistem operasi server. Mencabut kabel ungu mungkin akan menyebabkan "pemberontakan data" atau semacamnya. Satu-satunya cara adalah bermain sesuai aturan mahkota itu.

Budi menemukan dokumentasi internal yang dimaksud. Sandinya, seperti yang diduga dari tingkat kecanggihan pembuatnya, memang "password123". Dokumentasi itu menjelaskan "Protokol Penobatan Pengguna Admin," serangkaian langkah rumit yang lebih mirip ritual daripada prosedur teknis.

## Menjadi Raja di Domain Sendiri

Langkah pertama adalah membuka sesi terminal khusus yang disebut "Ruang Singgasana Virtual." Budi mengetik perintah `sudo masuk_ruang_singgasana`. Terminal merespons:

`MEMPROSES PERMOHONAN AUDIENSI... SILAKAN TUNGGU...`
`VERIFIKASI KELAYAKAN...`
`PERHATIAN: Pengguna 'bsantoso' terdeteksi. Apakah Anda datang dengan niat baik atau hendak merebut takhta secara paksa? (Jawab 'Baik' atau 'Paksa')`

Budi ragu sejenak, lalu mengetik: `Baik`.

`SYUKURLAH. Kekerasan bukanlah solusi di era digital yang tercerahkan ini. Untuk melanjutkan, jawablah teka-teki berikut: Aku memiliki kunci tapi tak punya pintu, aku punya ruang tapi tak punya kamar. Kamu bisa masuk, tapi tak bisa keluar. Apakah aku?`

Budi mengernyit. Ini seperti teka-teki di kotak sereal, tapi taruhannya adalah seluruh jaringan perusahaan. Setelah berpikir keras, ia mengetik: `Keyboard`.

`JAWABAN DITERIMA. Kecerdasan Anda setajam pedang data yang baru diasah. Sekarang, nyatakan sumpah setia Anda kepada Aliran Data yang Adil dan Seimbang dengan mengetikkan: 'Demi byte dan bit, aku bersumpah akan menjaga kestabilan jaringan ini.'`

Budi mengetik sumpah itu, merasa sangat konyol.

`SUMPAH DITERIMA DAN DICATAT DALAM BABAD DIGITAL NUSWANTARA. Selamat, Pengguna 'bsantoso'! Anda kini telah diakui sebagai Administrator Agung, Pemegang Segel Kerajaan Data. Mahkota kini akan melayani Anda.`

Seketika, lampu-lampu di ruang server yang tadinya berkedip-kedip kacau kini bersinar tenang dan teratur. Dengungan server menjadi lebih halus, hampir seperti dengkuran puas seekor kucing raksasa. Notifikasi bermunculan di layar Budi:

`[15:30:01] PENGUMUMAN ISTANA SERVER: Administrator Agung 'bsantoso' telah naik takhta. Jaringan kembali stabil di bawah kepemimpinan yang bijaksana.`
`[15:30:05] TITAH RAJA BYTE (DIREVISI): Akses ke direktori /keuangan/ diberikan atas izin Administrator Agung.`
`[15:30:10] INFO DAPUR ISTANA: Stok biji kopi telah diisi ulang. Silakan menikmati hidangan kerajaan.`

Mesin kopi di sudut ruangan tiba-tiba berbunyi bip ceria dan mulai menyeduh kopi.

## Epilog: Kopi, Kabel, dan Sedikit Keagungan Digital

Ibu Ratna masuk kembali, wajahnya lebih cerah. "Budi! PowerPoint saya kembali normal! Bahkan ada animasi mahkota kecil yang berputar di pojok slide judul, sangat... berkelas! Apa yang kamu lakukan?"

Budi hanya tersenyum tipis sambil menyeruput kopi yang baru jadi. "Hanya sedikit konfigurasi ulang protokol kerajaan, Bu. Tidak ada yang perlu dikhawatirkan."

Agus dihukum membersihkan debu di ruang server selama sebulan penuh. Namun, setiap kali ia mengelap rak server utama, ia melakukannya dengan rasa bangga, seolah sedang memoles pusaka keluarga. Kabel ungu itu tetap terpasang, kini dianggap sebagai jimat keberuntungan oleh Budi.

Jaringan Sinar Terang Solusi Digital berjalan lancar sejak saat itu, meskipun dengan beberapa keanehan kecil. Pesan error kini selalu sopan ("Mohon maaf atas ketidaknyamanan ini, Paduka Pengguna...") dan setiap Senin pagi, semua komputer akan menampilkan pesan "Selamat Hari Kerja! Semoga Aliran Data Menyertai Anda!" diiringi suara terompet digital yang samar. Budi belajar untuk hidup dengan itu. Setidaknya, kopinya selalu tersedia sekarang.

---
**Illustration:** "A stressed IT technician (Budi) wearing a cheap plastic crown, sitting in a messy server room filled with blinking lights and tangled cables. One prominent cable is bright purple. He's typing frantically on a keyboard while a coffee machine next to him proudly displays 'Royal Coffee Ready, Your Majesty!' on its tiny screen. A clueless CEO (Ibu Ratna) peeks in happily from the door, oblivious to the absurdity."