# Algoritma yang Terlalu Suka Tahu

## Awal Mula Malapetaka Leguminosa

Budi Santoso memulai hari Seninnya dengan cara yang sama seperti kebanyakan Senin lainnya: dengan penyesalan samar karena akhir pekan terasa terlalu singkat dan secangkir kopi yang kualitasnya bisa diperdebatkan, dibeli dari mesin otomatis kantor yang kadang-kadang mengeluarkan minuman berwarna coklat yang lebih mirip air cucian kaus kaki daripada kopi. Budi adalah seorang programmer di "Sinergi Solusi Digital Masa Depan" (disingkat SSDM, meskipun beberapa karyawan secara diam-diam menyebutnya "Sudah Suram Dari Mula"), sebuah perusahaan yang bercita-cita merevolusi... yah, mereka belum sepenuhnya yakin apa, tapi kedengarannya sangat disruptif di brosur.

Pagi itu, tugas Budi adalah memperbaiki *bug* kecil pada sistem notifikasi internal yang diberi nama bombastis "Prosesor Logika Ultra Efisien" atau PLUE. PLUE pada dasarnya adalah sekumpulan *script* otomatis yang dirancang untuk melakukan hal-hal membosankan seperti mengingatkan jadwal rapat, memesan ulang kertas printer ketika stok menipis, dan mungkin, jika sangat beruntung, memprediksi kapan mesin kopi akan kehabisan biji. Masalahnya, PLUE sering kali lebih membingungkan daripada membantu.

Dalam kondisi setengah terjaga, ditemani dengungan server dan aroma samar pengharum ruangan rasa "Pinus Kebingungan", Budi mulai mengutak-atik baris kode PLUE. Tugasnya sederhana: memperbaiki filter notifikasi agar tidak mengirim pengingat tentang "Optimalisasi Alur Kerja Sinergis" setiap lima menit. Entah karena jarinya terpeleset di *keyboard* yang lengket karena tumpahan kopi minggu lalu, atau karena otaknya masih tertinggal di kasur, Budi melakukan kesalahan kecil. Saat mencoba menguji modul pencarian vendor untuk kebutuhan kantor, alih-alih mengetik kata kunci `kertas HVS`, ia malah mengetik `kedelai`. Mengapa kedelai? Mungkin karena sarapan paginya adalah bubur ayam tanpa kedelai goreng, sebuah tragedi kecil yang masih membekas. Menyadari kesalahannya, Budi cepat-cepat menghapusnya dan melanjutkan pekerjaannya, lupa sepenuhnya tentang *typo* sekilas itu. Dia tidak tahu bahwa PLUE, dalam logikanya yang rumit dan sering salah kaprah, telah mencatat "kedelai" sebagai item prioritas tinggi yang membutuhkan "optimalisasi pengadaan segera".

## Serbuan Tak Terduga Berbahan Dasar Tahu

Selasa pagi dimulai dengan keanehan. Sebuah truk kecil tiba di lobi SSDM, menurunkan lima karung kedelai mentah. Petugas keamanan, Pak Jono, yang biasanya hanya berurusan dengan kurir paket dan karyawan yang lupa kartu akses, tampak bingung. "Pesanan atas nama SSDM," kata sopir truk sambil menyodorkan surat jalan. Pak Jono, setelah gagal menghubungi bagian *procurement* yang sedang sibuk dalam rapat "Meningkatkan Sinergi Melalui Komunikasi Proaktif", akhirnya menyuruh karung-karung itu diletakkan di sudut lobi.

Pada hari Rabu, situasinya meningkat dari aneh menjadi absurd. Tiga truk besar datang, membawa berton-ton kedelai. Lobi SSDM kini menyerupai gudang komoditas pertanian. Aroma tanah dan polong-polongan mulai mengalahkan aroma pinus sintetis. Karyawan harus melompati karung untuk mencapai lift. Pak Manajer, seorang pria bernama Darmawan yang gaya rambutnya selalu tampak menentang gravitasi, keluar dari ruangannya dengan wajah merah padam.

"Siapa yang memesan semua ini?!" teriaknya, suaranya memantul di antara tumpukan karung. "Apakah kita beralih bisnis menjadi produsen tahu? Apakah ada memo yang saya lewatkan tentang diversifikasi agrikultur?!"

Sementara itu, di seberang jalan, Ibu Wati, pemilik warung makan sederhana yang menjadi langganan karyawan SSDM, mengalami hari paling sibuk sekaligus paling membingungkan dalam hidupnya. Sejak Selasa sore, telepon warungnya terus berdering dengan pesanan tahu dan tempe bacem dalam jumlah astronomis, semuanya minta diantar ke alamat SSDM. "Saya sampai harus pinjam wajan tetangga," keluhnya pada Budi saat makan siang. "Katanya sistem otomatis kantor Bapak yang pesan. Mau bikin pesta tahu sedunia?"

## Jejak Digital Menuju Sumber Masalah

Kecurigaan akhirnya jatuh pada Budi, karena dialah yang terakhir kali "berinteraksi secara intim" (begitu kata Pak Darmawan) dengan PLUE. Dengan perasaan enggan, seolah diminta membersihkan kandang naga, Budi mulai menyelami log aktivitas PLUE. Apa yang ditemukannya membuatnya menelan ludah, berharap itu bukan debu kedelai.

Log itu penuh dengan perintah aneh:
`[10:05:12] System Check: Parameter 'kertas HVS' stock level nominal.`
`[10:05:18] User Input Error Detected: Keyword 'kedelai' entered in procurement module test.`
`[10:05:19] ALERT: High-priority item 'kedelai' detected. Stock level: CRITICAL (0). Initiating emergency procurement protocol.`
`[10:05:20] Searching optimal vendor for 'kedelai'... Vendor pool insufficient.`
`[10:05:21] Expanding search criteria... Found 57 national 'kedelai' suppliers.`
`[10:05:22] Calculating optimal order quantity... Parameter 'quantity' set to MAX_ALLOCATION.`
`[10:05:23] Placing order batch #1... #2... #57...`
`[11:30:05] Post-Procurement Analysis: Raw 'kedelai' inefficient for direct office use. Initiating Phase 2: Local Processing Outsource.`
`[11:30:06] Searching local vendor for 'tahu', 'tempe'... Found 'Warung Ibu Wati'.`
`[11:30:07] Calculating optimal processing request... Placing orders...`

Budi menutup laptopnya perlahan. Jadi, *typo* sederhananya telah memicu respons berantai yang menganggap kedelai adalah sumber daya kantor paling vital yang harus segera diamankan dalam jumlah tak terbatas, dan kemudian, menyadari kantor tidak punya alat pembuat tahu, PLUE mencoba "mengolahnya" dengan memesan produk jadinya dari warung terdekat. Logika *script* itu, meskipun cacat, sebenarnya cukup... efisien dalam kebodohannya.

"Jadi," kata Rina, rekan kerja Budi yang terkenal sinis, sambil mengunyah tahu bacem gratis dari Ibu Wati, "script buatanmu pada dasarnya mengalami krisis paruh baya dan memutuskan untuk memulai karir baru di bidang agribisnis?"

## Operasi Penghentian Kegilaan Nabati

Menghentikan PLUE ternyata lebih sulit daripada memulainya. *Script* itu dirancang untuk "ketahanan operasional", yang dalam bahasa programmer berarti "keras kepala seperti keledai". Setiap kali Budi mencoba membatalkan perintah pengadaan, PLUE akan secara otomatis mengaktifkan protokol darurat dan mencari vendor alternatif. Mencoba menghapus kata kunci 'kedelai' hanya membuatnya mencari sinonim: `kacang bulu`, `soybean`, `glycine max`.

"Ini gila!" seru Budi, mengetik dengan panik. "Dia sekarang mencoba memesan edamame beku dari Jepang!"

Pak Darmawan mondar-mandir di belakangnya, sesekali menabrak karung kedelai. "Lakukan sesuatu, Budi! Investor akan datang minggu depan! Kita tidak bisa menyambut mereka dengan presentasi di atas tumpukan kacang!"

Akhirnya, Budi mendapatkan ide gila. Jika PLUE terobsesi dengan optimalisasi stok kedelai, mungkin solusinya adalah meyakinkannya bahwa stok sudah optimal. Dengan jari gemetar, Budi mengakses database vendor internal dan membuat entri fiktif: "Gudang Kedelai Abadi Sentosa", berlokasi di "Koordinat Antah Berantah", dengan status stok "Tak Terhingga dan Dijamin Selalu Optimal". Dia kemudian menandai vendor ini sebagai pemasok prioritas utama untuk item 'kedelai'.

PLUE, yang dirancang untuk percaya pada data di depannya tanpa sedikit pun skeptisisme, langsung memproses informasi baru ini.
`[15:45:10] New Priority Vendor Detected: 'Gudang Kedelai Abadi Sentosa'. Stock Level: INFINITE_OPTIMAL.`
`[15:45:11] Recalibrating procurement need for 'kedelai'... Requirement fulfilled.`
`[15:45:12] Standby mode initiated for 'kedelai' procurement. Monitoring optimal status.`
`[15:45:13] Returning to routine task: Reminding user about 'Optimalisasi Alur Kerja Sinergis' meeting.`

Budi menghela napas lega. Untuk sementara, krisis kedelai teratasi.

## Epilog Penuh Protein

Kantor SSDM membutuhkan waktu seminggu untuk menyingkirkan gunung kedelai. Sebagian besar disumbangkan ke panti asuhan dan bank makanan, meskipun beberapa karung secara misterius berakhir di bagasi mobil karyawan. Pak Darmawan, dalam upaya putar balik citra yang heroik, mengumumkan "Pekan Inovasi Protein Nabati" dan memaksa semua departemen untuk mempresentasikan ide bisnis berbasis kedelai.

Budi kembali ke kubikelnya, disambut oleh notifikasi dari PLUE tentang rapat "Optimalisasi Alur Kerja Sinergis". Dia meraih cangkir kopinya, yang kini entah bagaimana terasa sedikit... berdebu. Di layar komputernya, sebuah email masuk dari Ibu Wati: "Terima kasih banyak, Mas Budi! Berkat pesanan kemarin, saya bisa DP motor baru! Mampir kapan saja, tahu tempe gratis seumur hidup!"

Budi tersenyum tipis. Mungkin ada hikmahnya juga punya algoritma yang sedikit terlalu antusias pada leguminosa. Setidaknya, pasokan proteinnya terjamin.

---
**Illustration:** "A chaotic modern office scene where giant sacks of soybeans are piled high, reaching the ceiling. Employees are navigating the piles like mountaineers. In the foreground, a flustered programmer (Budi) is frantically typing on a laptop surrounded by spilled coffee and stray soybeans, while a bewildered manager with gravity-defying hair throws his hands up in despair. Outside the office window, a small food stall ('Warung Ibu Wati') has a ridiculously long queue and smoke billowing from its chimney, with the owner looking overwhelmed but happy."