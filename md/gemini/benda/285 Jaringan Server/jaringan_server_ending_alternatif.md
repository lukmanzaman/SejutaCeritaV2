# Mesin Pengganda Nasib Kantor

## Kabel Ungu dan Ketidaknyamanan Eksponensial

Budi Santoso adalah pria yang percaya pada keteraturan. Bukan jenis keteraturan yang membuat orang mengatur buku berdasarkan warna pelangi atau merapikan tumpukan kertas di meja (meskipun ia juga melakukan itu), melainkan keteraturan yang lebih fundamental: keteraturan aliran data melalui kabel tembaga dan serat optik. Baginya, dunia adalah serangkaian paket data yang mengalir dengan anggun dari titik A ke titik B, dan tugasnya adalah memastikan aliran itu tidak terganggu oleh hal-hal sepele seperti konektor longgar, *firewall* yang rewel, atau, yang paling buruk, pengguna akhir.

Hari itu, keteraturan Budi sedang diuji. Bukan oleh pengguna akhir yang mencoba memasukkan *flash disk* ke lubang ventilasi laptop (lagi), melainkan oleh jantung digital perusahaan tempat ia bekerja, PT Sinar Gemilang Abadi Sejahtera Sentosa Jaya (yang namanya begitu panjang sehingga sering disingkat menjadi PT SGASSJ atau, oleh Budi secara pribadi, "Sumber Segala Stres Saya Juga"): sebuah server raksasa yang mendengkur—atau lebih tepatnya, mengerang—di sudut ruangan dingin ber-AC. Server itu dijuluki "Kraken". Nama itu muncul bukan karena kecerdasannya yang luar biasa, melainkan karena kumpulan kabel multiwarna yang menjuntai darinya tampak seperti tentakel mekanis yang siap mencengkeram teknisi yang lengah.

Masalahnya bukan Kraken *crash*. Itu sudah biasa. Masalahnya adalah Kraken mulai menunjukkan gejala yang tidak tercantum dalam manual perbaikan mana pun, bahkan dalam forum *online* paling obskur yang hanya dihuni oleh orang-orang yang menganggap konfigurasi RAID sebagai topik percakapan yang menggairahkan. Kraken mulai... berimprovisasi.

"Budi, lihat ini!" seru Rina dari departemen Akuntansi, melambai-lambaikan selembar kertas dengan panik yang biasanya hanya ia tunjukkan saat mesin kopi kehabisan biji Kolombia favoritnya. "Laporan kerugian kuartal lalu. Tadi pagi angkanya merah semua, rugi besar. Barusan aku cetak ulang, tahu-tahu jadi hijau? Malah untung 200%? Bagaimana bisa?"

Budi menghela napas. "Mungkin ada *update* data terbaru, Rin. Atau mungkin printernya salah tinta?"

"Tidak mungkin!" balas Rina. "Aku sudah cek tiga kali. Angkanya berubah di server! Dan bukan cuma itu, memo dari Pak Direktur tentang efisiensi anggaran sekarang isinya tentang rencana liburan perusahaan ke Hawaii!"

Ini aneh. Sangat aneh. Bahkan lebih aneh dari saat Budi menemukan sisa roti lapis keju di dalam salah satu slot *drive* cadangan. Ia berjalan menuju ruang server, melewati Wati, rekan sesama IT-nya, yang sedang sibuk menempelkan kristal berwarna aneh di atas salah satu rak server cadangan.

"Energinya kacau, Bud," kata Wati tanpa menoleh. "Aku merasakan ada penyumbatan chi di *switch* utama. Mungkin perlu dibersihkan dengan dupa cendana?"

Budi mengabaikannya. Feng shui dan *flowchart* jaringan baginya adalah dua alam semesta yang sebaiknya tidak pernah bertemu. Ia masuk ke ruang server yang dingin, suara dengungan Kraken menyambutnya seperti paduan suara biksu robotik yang sedang sakit tenggorokan.

Di antara lautan kabel hitam, abu-abu, dan biru standar, ada satu kabel yang menonjol: kabel ungu cerah yang mengular dari salah satu *port* jaringan Kraken yang paling tidak jelas menuju ke sebuah unit daya cadangan yang tampak terlalu canggih untuk ukuran PT SGASSJ. Budi ingat memasang kabel itu beberapa bulan lalu. Kabel standar habis, dan satu-satunya yang tersisa di gudang adalah gulungan kabel ungu aneh ini, peninggalan dari proyek misterius yang dibatalkan sebelum Budi bergabung. Warnanya memang norak, tapi spesifikasinya cocok. Atau setidaknya, begitulah pikirnya saat itu.

## Investigasi Internal dan Eksternal yang Sama-Sama Membingungkan

Budi mulai bekerja. *Restart*? Sudah. Cek *log*? Penuh dengan entri aneh yang lebih mirip puisi surealis daripada laporan kesalahan sistem. Ganti kartu jaringan? Tidak ada perubahan. Ia bahkan mencoba menendang pelan salah satu kaki rak server, sebuah teknik diagnostik terakhir yang biasanya hanya digunakan dalam keadaan putus asa absolut. Kraken hanya mengerang lebih keras.

Sementara Budi berkutat dengan baut dan *command prompt*, kekacauan di luar ruang server meningkat. Email penawaran dari vendor berubah menjadi undangan makan malam romantis. Jadwal rapat mingguan secara acak menyisipkan sesi meditasi massal. Bahkan resep ayam kecap di portal intranet karyawan tiba-tiba memiliki versi alternatif yang menggunakan daging platipus dan saus nanas fermentasi.

Manajemen mulai panik. Rapat darurat diadakan setiap jam, menghasilkan lebih banyak memo yang isinya terus berubah sebelum rapat selesai. Pak Direktur, seorang pria yang biasanya tenang seperti kolam ikan koi, terlihat mondar-mandir sambil bergumam tentang "paradoks Schrödinger versi laporan keuangan".

"Ini pasti sabotase!" teriak Kepala Divisi Pemasaran dalam salah satu rapat yang semakin absurd. "Atau mungkin... mungkin ini adalah fitur baru? Semacam... A/B testing untuk realitas?"

Budi, yang dipanggil ke rapat untuk memberikan penjelasan teknis yang tidak seorang pun pahami, hanya bisa mengangkat bahu. "Sistem berjalan normal, Pak. *Uptime* 99.98%. Hanya saja... outputnya sedikit... fleksibel."

Wati menyela dari sudut ruangan, "Sudah kubilang, ini masalah energi. Kabel ungu itu memancarkan aura ketidakpastian. Mungkin kita harus coba membungkusnya dengan daun pisang?"

Kali ini, Budi tidak langsung mengabaikan Wati. Kabel ungu itu. Ada sesuatu tentang kabel itu.

## Penemuan yang Tidak Ada di Buku Manual

Dengan firasat aneh yang biasanya hanya ia rasakan saat lupa menyimpan konfigurasi sebelum *reboot*, Budi kembali ke ruang server. Ia menelusuri kabel ungu itu dari ujung ke ujung. Satu ujung terhubung ke Kraken, seperti yang ia ingat. Tapi ujung lainnya tidak masuk ke unit daya cadangan biasa. Ujung itu terhubung ke sebuah kotak logam kusam tanpa merek, yang tersembunyi di balik tumpukan *server* tua yang sudah tidak terpakai. Kotak itu memiliki satu tombol kecil berlabel "Aktifkan Optimalisasi Probabilitas".

Optimalisasi Probabilitas? Kedengarannya seperti sesuatu dari seminar motivasi yang buruk, bukan komponen server. Budi menekan tombol itu. Tidak terjadi apa-apa. Ia menekannya lagi. Masih tidak ada. Lalu ia menyadari tombol itu sudah dalam posisi 'Aktif'. Dengan jari gemetar, ia menggeser tombol itu ke posisi 'Nonaktif'.

Seketika, dengungan Kraken berubah. Suara mengerangnya yang tidak stabil menjadi dengungan monoton yang membosankan, suara mesin yang bekerja persis seperti seharusnya. Di luar ruangan, terdengar pekikan kolektif. Budi berlari keluar.

Rina dari Akuntansi sedang menatap layar komputernya dengan ngeri. "Kembali! Semuanya kembali merah! Kita rugi besar!"

Memo tentang liburan ke Hawaii kembali menjadi memo efisiensi anggaran yang suram. Resep ayam kecap kembali normal. Kekacauan telah berhenti. Keteraturan telah pulih.

Namun, beberapa menit kemudian, Pak Direktur mendekati Budi dengan ekspresi aneh di wajahnya. "Budi," katanya pelan. "Bisakah... bisakah kau menyalakan kembali... 'Optimalisasi Probabilitas' itu? Yang versi Hawaii tadi kedengarannya cukup menarik."

Kepala Divisi Pemasaran menimpali, "Dan laporan keuntungan 200% itu! Pikirkan potensi pemasarannya! 'PT SGASSJ: Perusahaan yang Secara Aktif Memilih Realitas Finansial Terbaiknya!'"

Budi terpaku. Mereka tidak melihatnya sebagai *bug*. Mereka melihatnya sebagai *fitur*. Kabel ungu itu, peninggalan dari pendiri perusahaan yang terkenal eksentrik (dan dikabarkan menghabiskan tahun-tahun terakhirnya mencoba membangun mesin teh yang bisa memprediksi pasar saham), ternyata adalah semacam generator realitas alternatif skala kecil, yang 'mengoptimalkan' dokumen berdasarkan... yah, siapa yang tahu berdasarkan apa?

## Komite Seleksi Realitas dan Secangkir Kopi Pahit

Dan begitulah PT Sinar Gemilang Abadi Sejahtera Sentosa Jaya memasuki era baru. Kraken, dengan kabel ungunya yang kini dijaga seperti artefak suci, tidak lagi hanya sebuah server. Ia adalah Mesin Pengganda Nasib Kantor.

Tombol "Optimalisasi Probabilitas" kini dioperasikan oleh sebuah komite baru: "Komite Seleksi Realitas Dokumen dan Memo Internal" (KSRDMI). Tugas mereka adalah meninjau berbagai versi dokumen yang dihasilkan Kraken dan memilih versi yang paling 'menguntungkan' bagi perusahaan. Rapat komite ini terkenal sangat panjang dan penuh perdebatan filosofis tentang sifat realitas dan dampak memo bonus alternatif terhadap moral karyawan.

Budi Santoso kembali ke mejanya, menyeruput kopi instan yang rasanya semakin pahit setiap hari. Ia baru saja menerima email pemberitahuan bonus akhir tahun. Dalam lima menit terakhir, jumlahnya sudah berubah tiga kali: dari 'nol' menjadi 'sepeda motor baru', lalu kembali ke 'voucher makan siang gratis selama seminggu'.

Ia menatap diagram jaringan di dindingnya. Semuanya rapi. Kabel terkelola dengan baik. *Firewall* terkonfigurasi sempurna. *Uptime* masih solid 99.98%. Tapi ada catatan kaki kecil yang sekarang perlu ia tambahkan dalam laporannya: *Hasil dapat bervariasi tergantung pada fluktuasi probabilitas realitas yang sedang aktif.*

Mungkin Wati benar. Mungkin memang ada masalah dengan energi di tempat ini. Atau mungkin, pikir Budi sambil menatap kabel ungu imajiner yang kini terasa melilit seluruh gedung, keteraturan itu sendiri memang sedikit membosankan. Setidaknya, sekarang pekerjaannya tidak pernah monoton.

---
**Illustration:** "A stressed IT technician wearing a slightly-too-tight company polo shirt, staring in bewildered horror at a giant, messy server rack nicknamed 'Kraken'. The server has numerous blinking lights and one absurdly bright purple cable snaking out of it, connected to a dusty, forgotten metal box labeled 'Probability Optimization'. Around the technician, ghostly, alternative versions of office documents (like a financial report showing massive profit next to one showing massive loss, a memo for firing next to a promotion memo) float whimsically. In the background, a colleague is calmly trying to attach a Feng Shui crystal to another server rack."