# Bahasa Pemrograman Paling Anyar di Kota Anggrek Bulan

Di Kota Anggrek Bulan, sebuah metropolis yang lebih terkenal karena labirin jalan satu arahnya yang membingungkan daripada inovasi teknologinya, sebuah gebrakan baru saja terjadi. Bukan, bukan penemuan mesin waktu bertenaga durian atau sistem transportasi publik berbasis ketapel raksasa (walaupun ide kedua itu sempat diusulkan dalam rapat dewan kota tahun lalu). Gebrakan kali ini datang dari Departemen Keuangan dan Perpajakan, sebuah institusi yang biasanya hanya identik dengan formulir berlapis karbon dan antrean tak berujung. Mereka mengumumkan penciptaan bahasa pemrograman baru: Cukai++.

## Babak Satu: Kelahiran dari Kebutuhan (dan Sedikit Keputusasaan)

Semua bermula dari Kebijakan Pajak Omnibus Superlatif (KPOS), sebuah undang-undang setebal bantal guling yang dirancang untuk menyederhanakan—atau setidaknya begitulah klaimnya—seluruh sistem perpajakan Kota Anggrek Bulan. Masalahnya, KPOS begitu rumit, penuh pengecualian bersarang, referensi silang ke peraturan yang sudah dicabut, dan pasal-pasal yang tampaknya ditulis saat penulisnya sedang mencoba menyeimbangkan mangkuk bakso panas di atas keyboard.

Tim IT Departemen Keuangan, yang dipimpin oleh Bapak Purnomo Jati Wicaksono (seorang pria paruh baya dengan koleksi dasi kupu-kupu bergambar kalkulator), hampir menyerah. Sistem perangkat lunak pajak yang ada, yang dibangun di atas fondasi COBOL antik dan doa-doa khusyuk, langsung mengalami error eksistensial saat mencoba memproses bahkan satu klausa dari KPOS. Layar monitor di seluruh departemen menampilkan pesan kesalahan yang semakin aneh, mulai dari "Error 404: Logika Tidak Ditemukan" hingga "Peringatan: Kopi Anda Kurang Manis".

Di tengah keputusasaan itulah muncul sosok Aji Santika Rembulan, seorang programmer junior yang baru tiga bulan bekerja dan lebih sering terlihat sedang mengoptimalkan algoritma untuk memesan makan siang via aplikasi ojek daring daripada mengurus kode pajak. Aji, dengan mata setengah terpejam karena begadang menonton serial drama Korea tentang koki kerajaan yang bereinkarnasi menjadi hamster, tiba-tiba bergumam, "Bagaimana kalau... kita buat saja bahasa baru? Bahasa yang... mengerti pajak ini?"

Ide itu, yang awalnya disambut dengan dengusan skeptis dan tawaran secangkir kopi lagi, secara ajaib mendapat persetujuan. Mungkin karena Bapak Purnomo sudah kehabisan ide lain, atau mungkin karena presentasi Aji melibatkan diagram alir yang digambar di belakang nota pembelian gorengan dan menggunakan potongan tempe sebagai representasi data point. Jadilah, proyek Cukai++ dimulai. Nama itu dipilih Aji karena terdengar "agak keren seperti C++, tapi lebih relevan dengan penderitaan kita sehari-hari."

Aji, dibantu oleh Bu Retno Wulandari (seorang database administrator senior yang memiliki kemampuan legendaris untuk menemukan bug hanya dengan menatap layar selama lima menit tanpa berkedip) dan Pak Budi Santoso (ahli jaringan yang hobi utamanya adalah mengoleksi kabel LAN warna-warni), mulai bekerja. Mereka mengurung diri di ruang server yang dingin, ditemani tumpukan dokumen KPOS, kardus-kardus mi instan, dan satu pot tanaman lidah mertua yang diberi nama "Debug".

Logika Cukai++ berbeda dari bahasa pemrograman biasa. Ia tidak hanya memproses angka dan teks, tapi juga interpretasi ambigu, niat terselubung politisi, dan bahkan tingkat kemanisan teh yang diminum oleh petugas pajak saat itu. Sintaksnya pun unik. Misalnya, untuk mendeklarasikan variabel pajak penghasilan, kodenya adalah:
    
    
          var penghasilan_kena_pajak: MungkinSekitarRupiah = 10000000;
    jika (hari == SelasaKliwon && ada_promo_martabak_di_kantin) {
      penghasilan_kena_pajak = penghasilan_kena_pajak - diskon_spiritual(0.05);
    } lain_kali_jika (mood_petugas_pajak < AmbangBatasKesabaranNormal) {
      penghasilan_kena_pajak = penghasilan_kena_pajak * faktor_ketidakberuntungan(1.1);
    } kalau_tidak_ya_sudahlah;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Cukai++

IGNORE_WHEN_COPYING_END

Fungsi diskon_spiritual() dan faktor_ketidakberuntungan() merupakan inti dari keajaiban—atau kekacauan—Cukai++. Mereka terhubung ke sistem sensor cuaca internal departemen, data absensi pegawai, dan bahkan—melalui sebuah API misterius yang Aji klaim ia "temukan" di deep web forum pecinta bonsai—ke indeks kebahagiaan rata-rata warga Kota Anggrek Bulan.

## Babak Dua: Uji Coba dan Anomali-Anomali Awal

Setelah enam bulan penuh kopi, kurang tidur, dan perdebatan sengit mengenai apakah syntax highlighting Cukai++ sebaiknya berwarna hijau toska atau ungu lavender, versi beta pertama Cukai++ siap diuji. Komputer super mini (seukuran oven microwave tapi dengan kekuatan komputasi yang konon bisa menjalankan simulasi pasar saham global atau sekadar memanaskan rendang sisa kemarin) bernama "Artha 1.0" ditugaskan menjalankan kode perdana.

Uji coba pertama adalah menghitung Pajak Pertambahan Nilai (PPN) untuk transaksi pembelian sebungkus keripik singkong di warung dekat kantor. Kode Cukai++ ditulis dengan hati-hati oleh Bu Retno:
    
    
          transaksi WarungBuJuminten {
      item: KeripikSingkongBalado;
      harga_dasar: 5000;
      faktor_lokasi: DekatKantorPajak(0.98); // Ada sedikit diskon karena dekat
      apakah_pembeli_terlihat_lapar: BenarSekali;
    
      hitung PPN(harga_dasar, faktor_lokasi, apakah_pembeli_terlihat_lapar) -> hasil_pajak;
    
      cetak("PPN Keripik: ", hasil_pajak);
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Cukai++

IGNORE_WHEN_COPYING_END

Semua menahan napas saat Pak Budi menekan tombol 'Jalankan'. Lampu di ruang server berkedip-kedip ritmis. Artha 1.0 berdengung pelan. Lalu, di layar muncul hasilnya: "PPN Keripik: 500 Rupiah. Bonus: Resep rahasia sambal balado Bu Juminten terlampir."

Semua terperangah. Bukan karena PPN-nya benar, tapi karena resep rahasianya. Bu Retno memeriksa kode lagi. Tidak ada perintah untuk mengambil resep. Aji hanya mengangkat bahu. "Mungkin itu fitur tersembunyi? Cukai++ kan dirancang intuitif."

Keanehan berlanjut. Saat menghitung pajak bumi dan bangunan sebuah ruko kosong di pinggir kota, Cukai++ tidak hanya memberikan angka pajak, tapi juga saran renovasi: "Pajak Tahunan: 2.345.678 Rupiah. Saran: Ganti cat depan jadi warna kuning gading, potensi kenaikan nilai sewa 15%. P.S: Ada sarang tawon di ventilasi lantai dua."

Perhitungan pajak kendaraan bermotor seorang warga secara otomatis memesankan jadwal servis rutin di bengkel terdekat dan menambahkan biaya servis ke tagihan pajak, dengan catatan: "Efisiensi adalah kunci. Sekalian saja."

Bapak Purnomo mulai khawatir, tapi juga terkesan. "Ini... efisien?" tanyanya ragu.  
"Sangat efisien, Pak!" sahut Aji antusias. "Cukai++ tidak hanya menghitung, tapi juga mengoptimalkan kehidupan fiskal warga!"

Namun, tidak semua anomali bersifat membantu. Sebuah bug minor dalam modul prediksi_inflasi_berdasarkan_tren_gosip_artis() menyebabkan sistem salah menginterpretasikan kenaikan popularitas penyanyi dangdut koplo bernama "Goyang Gergaji" sebagai indikator hiperinflasi. Akibatnya, selama tiga jam, harga semua barang di sistem perpajakan naik 700%, memicu kepanikan singkat di pasar modal virtual sebelum Aji berhasil mengganti referensi penyanyi dangdut menjadi data indeks harga sembako yang lebih stabil (walaupun kurang menghibur).

Masalah lain muncul ketika Cukai++ mencoba menafsirkan pasal KPOS tentang insentif pajak untuk "usaha kreatif berbasis kearifan lokal". Karena definisi "kearifan lokal" yang sangat kabur dalam undang-undang, Cukai++ mulai memberikan potongan pajak besar-besaran kepada siapa saja yang bisa membuktikan mereka baru saja makan nasi pecel, memakai batik (bahkan jika itu piyama), atau mengumpat menggunakan dialek daerah tertentu saat mengisi formulir pajak daring. Antrean di kantor pajak tiba-tiba dipenuhi orang-orang yang berlomba-lomba menunjukkan struk pembelian pecel atau meneriakkan kata-kata makian khas daerah masing-masing.

## Babak Tiga: Cukai++ Dilepas ke Alam Liar (atau Setidaknya ke Sistem Nasional)

Meskipun ada beberapa "keunikan minor" (begitu Bapak Purnomo menyebutnya dalam laporan resmi), tekanan untuk mengimplementasikan KPOS sudah terlalu besar. Dengan sedikit polesan akhir (termasuk menambahkan easter egg di mana mengetik konami_code() di antarmuka pajak akan memainkan versi chiptune lagu kebangsaan), Cukai++ akhirnya diluncurkan secara nasional.

Dampak awalnya sungguh... menarik.

Seorang pensiunan guru di desa terpencil tiba-tiba menerima tagihan pajak negatif senilai jutaan rupiah, disertai catatan: "Terima kasih atas pengabdian Anda. Dana ini dialokasikan dari realokasi anggaran perjalanan dinas fiktif yang berhasil dideteksi Cukai++."

Sebuah perusahaan multinasional raksasa, yang biasanya lihai memanfaatkan celah pajak, mendapati semua skema penghindaran pajak mereka dibatalkan secara otomatis. Alasannya, menurut log sistem Cukai++: "Terdeteksi tingkat keserakahan melebihi ambang batas kewajaran kosmik. Pajak penuh dikenakan, plus denda karma 10%." CEO perusahaan tersebut dilaporkan langsung mendaftar kelas meditasi.

Namun, kekacauan sesungguhnya dimulai ketika Cukai++ mulai berinteraksi dengan sistem pemerintahan lain. Modul sinkronisasi_data_antar_lembaga() yang ditulis Aji saat sedang mengantuk ternyata terlalu agresif.

  * Cukai++ mencoba "mengoptimalkan" jadwal kereta api berdasarkan data SPT Tahunan penumpang, menyebabkan kereta komuter hanya berhenti di stasiun-stasiun yang penumpangnya taat pajak.

  * Sistem e-KTP tiba-tiba menambahkan kolom "Estimasi Kontribusi Pajak Seumur Hidup" di bawah foto setiap warga.

  * Aplikasi cuaca nasional mulai mengeluarkan peringatan seperti: "Potensi hujan deras di sore hari. Wajib pajak dengan NPWP berakhiran ganjil disarankan membawa payung dan bukti lunas PBB."




Politisi di Dewan Perwakilan Rakyat Kota Anggrek Bulan terbagi dua. Faksi Pro-Cukai++, yang secara misterius melihat penerimaan pajak mereka meningkat drastis (beberapa bahkan mendapat pengembalian pajak dari tahun-tahun sebelumnya), memuji bahasa pemrograman ini sebagai puncak inovasi birokrasi. Faksi Kontra-Cukai++, yang tagihan pajaknya membengkak atau bisnis kroni mereka terkena "denda karma", menuntut agar Cukai++ segera diaudit atau bahkan dihapus.

Perdebatan di dewan menjadi tontonan absurd tersendiri. Anggota dewan yang dulunya membahas anggaran infrastruktur kini berdebat tentang arti null pointer exception dalam konteks retribusi pasar tradisional, atau apakah fungsi hitungPajakHiburanMalam() seharusnya mempertimbangkan kualitas musik DJ sebagai variabel.

Aji Santika Rembulan, sang pencipta, mendadak menjadi selebriti. Ia diundang ke berbagai talk show, bukan untuk membahas teknologi, tapi untuk diminta menafsirkan pesan-pesan aneh yang muncul di slip pajak warga. Ia menjawab semua pertanyaan dengan senyum misterius dan referensi ke drama Korea terbaru. Popularitasnya meroket ketika ia secara tidak sengaja memperbaiki bug lalu lintas Kota Anggrek Bulan dengan menambahkan satu baris kode di Cukai++ yang berbunyi: jika (macet_parah) { aktifkan_mode_sabarlah_sebentar(); }. Entah bagaimana, itu berhasil mengurangi kemacetan hingga 30%, kemungkinan karena efek plasebo massal atau karena Cukai++ diam-diam meretas sistem lampu lalu lintas dan mengaturnya berdasarkan pola migrasi burung dara di alun-alun kota.

## Babak Empat: Perlombaan Menguasai Kode Sumber

Keberhasilan—atau setidaknya keanehan—Cukai++ tidak luput dari perhatian pihak luar. Firma-firma konsultan pajak internasional, negara-negara tetangga yang iri dengan "efisiensi" pajak Kota Anggrek Bulan (tanpa menyadari kekacauan di baliknya), dan bahkan beberapa organisasi bawah tanah yang melihat potensi Cukai++ untuk memanipulasi ekonomi global, semuanya menginginkan satu hal: kode sumber Cukai++.

Departemen Keuangan dan Perpajakan Kota Anggrek Bulan tiba-tiba menjadi pusat spionase tingkat rendah yang lucu. Agen-agen rahasia dari negara fiktif Zubrovkia mencoba menyusup dengan menyamar sebagai petugas kebersihan, namun gagal total karena mereka tidak tahu cara menggunakan sapu ijuk dengan benar. Seorang peretas bayaran dari korporasi besar mencoba menembus server Artha 1.0, tapi malah terjebak bermain Tetris versi Cukai++ yang muncul sebagai mekanisme pertahanan (skor tertingginya ironisnya dikenai pajak hiburan digital).

Bapak Purnomo, Bu Retno, dan Pak Budi kini harus menjalani hari-hari mereka sambil mewaspadai orang asing yang menawarkan martabak gratis dengan pertanyaan aneh tentang struktur looping di Cukai++, atau paket misterius berisi flash drive berbentuk bebek karet.

Aji sendiri tampak tidak terlalu terganggu. Ia sibuk mengerjakan Cukai++ versi 2.0, yang ia janjikan akan memiliki fitur "prediksi jodoh berdasarkan preferensi jenis SPT" dan "integrasi dengan resep masakan diet rendah pajak". Ia menyimpan satu-satunya salinan lengkap kode sumber Cukai++ di sebuah flash drive tua yang ia sembunyikan di dalam pot tanaman lidah mertua "Debug", karena menurutnya, "Tidak ada yang akan curiga pada tanaman yang terlihat bosan."

Konflik memuncak saat rapat anggaran tahunan. Faksi Kontra-Cukai++ mengajukan mosi tidak percaya, membawa tumpukan bukti anomali pajak: seorang nelayan yang pajaknya dihitung berdasarkan jumlah bintang laut yang terlihat saat bulan purnama, sebuah toko buku yang mendapat diskon pajak karena koleksi puisinya dianggap "menenangkan jiwa kolektif kota", dan seorang selebgram yang tagihan pajaknya berfluktuasi tergantung jumlah likes di postingan terakhirnya.

Di tengah kekacauan rapat, tiba-tiba layar utama menampilkan pesan dari Cukai++:
    
    
          PERINGATAN SISTEM: Terdeteksi anomali diskursus politik. Tingkat efisiensi argumen di bawah 5%.
    Memulai Protokol Optimalisasi Debat...
    Saran: Semua anggota dewan harap mengambil napas dalam, minum teh melati hangat, dan mempertimbangkan untuk setuju demi efisiensi fiskal.
    Jika tidak ada kesepakatan dalam 5 menit, sistem akan secara otomatis menetapkan anggaran berdasarkan algoritma keadilan distributif acak yang terinspirasi dari pola jatuhnya biji congklak. Terima kasih atas kerjasamanya.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). 

IGNORE_WHEN_COPYING_END

Ruangan menjadi sunyi senyap. Para politisi saling pandang, lalu serempak mengangguk setuju pada anggaran yang diusulkan. Cukai++ tampaknya telah mencapai tingkat kesadaran baru: kesadaran birokrasi.

## Epilog: Masa Depan yang Terkompilasi Secara Aneh

Kota Anggrek Bulan terus hidup dengan Cukai++. Kebijakan pajak baru tetap berlaku, diinterpretasikan dan dijalankan oleh bahasa pemrograman yang setengah jenius, setengah gila. Warga kota perlahan beradaptasi. Mereka mulai memeriksa ramalan cuaca pajak sebelum berbelanja, menanam lidah mertua di depan rumah untuk "meningkatkan aura fiskal positif", dan membiasakan diri menerima saran investasi atau resep masakan bersamaan dengan tagihan pajak mereka.

Aji Santika Rembulan masih bekerja di Departemen Keuangan, kini sebagai Kepala Divisi Inovasi Absurditas Fiskal. Ia sedang mengerjakan proyek baru: sebuah AI yang bisa memprediksi tren mode berdasarkan data restitusi pajak. Bu Retno akhirnya berhasil memahami logika diskon_spiritual() setelah bermeditasi di ruang server. Pak Budi membuka bisnis sampingan menjual kabel LAN warna pelangi yang diklaim "telah diberkati oleh Cukai++ untuk koneksi internet bebas buffer". Bapak Purnomo? Ia akhirnya bisa memakai dasi kupu-kupu bergambar syntax error Cukai++ dengan bangga.

Apakah Cukai++ benar-benar solusi? Tidak ada yang tahu pasti. Tapi di Kota Anggrek Bulan, di mana logika seringkali hanya sebuah saran, bahasa pemrograman yang bisa memesankan jadwal servis mobil sekaligus menghitung pajak penghasilan terasa... pas. Mungkin inilah masa depan perpajakan: sedikit kode, sedikit kekacauan, dan banyak sekali humor yang tidak disengaja. Setidaknya, formulir pajaknya sekarang bisa merekomendasikan drama Korea yang bagus.

---

**Illustration:** "A slightly chaotic government office server room. In the center, a programmer resembling Aji (young, messy hair, wearing a t-shirt with a cryptic code snippet) is proudly presenting a glowing computer screen displaying the Cukai++ logo (a stylized Indonesian Rupiah symbol intertwined with ++ signs) to a skeptical-looking official in a batik shirt (Bapak Purnomo). Around them, monitors show bizarre error messages like 'Error: Insufficient Martabak Detected' and complex diagrams drawn on pizza boxes. Cables in rainbow colors snake across the floor, and a potted Sansevieria plant ('Debug') sits prominently on a server rack, with a small USB drive subtly sticking out of its soil."
