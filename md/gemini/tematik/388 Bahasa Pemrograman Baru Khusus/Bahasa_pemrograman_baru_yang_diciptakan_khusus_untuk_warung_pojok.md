# Sintaks Santan dan Logika Lontong

## Babak Satu: Revolusi Digital di Ujung Gang Senggol

Warung Pojok "Barokah Jaya Abadi Selalu" milik Pak Jajang sejatinya adalah sebuah monumen ketidakberubahan. Di tengah gempuran aplikasi pesan-antar, gerai kopi berjaringan dengan nama-nama sok keren, dan tren makanan fusion yang membingungkan, warung Pak Jajang tetap setia pada pakemnya: kopi hitam kental yang bisa membangunkan arwah leluhur, Indomie dengan telur setengah matang yang konsisten kenyalnya, dan gorengan yang kadar minyaknya bisa dijadikan indikator harga minyak dunia. Satu-satunya perubahan signifikan dalam dua dekade terakhir adalah ketika Pak Jajang akhirnya mengganti kalender dinding bergambar artis dangdut tahun 1998 dengan kalender tahun 2015, itu pun karena dipaksa Bu Tutik, istrinya yang lebih mengikuti perkembangan zaman (setidaknya sampai batas siaran ulang sinetron favoritnya).

Namun, hari itu, angin perubahan berembus lebih kencang dari biasanya. Bukan angin sepoi-sepoi yang membawa aroma knalpot motor bebek atau debu jalanan, melainkan angin revolusi digital yang diembuskan oleh seorang pemuda kurus berkacamata tebal dengan rambut menyerupai sarang burung pipit yang baru saja digusur. Namanya Gunadi Geprek – bukan nama lahir, tentu saja, melainkan nama panggilan yang melekat karena obsesinya pada ayam geprek level kepedasan tak terhingga dan kemampuannya "menggeprek" logika pemrograman konvensional.

Gunadi berdiri di depan meja kasir reyot Pak Jajang, tangannya memegang sebuah perangkat aneh rakitan sendiri. Bentuknya seperti kotak sepatu yang disilangkan dengan pemanggang roti bekas, dihiasi lampu LED kelap-kelip yang polanya tampak acak, dan terhubung ke sebuah monitor CRT kuno yang layarnya sedikit cembung dan berwarna kehijauan. Di sampingnya, tergeletak sebuah dongle—semacam kunci digital—berbentuk gantungan kunci ayam jago plastik murahan yang catnya sudah sedikit terkelupas.

"Pak Jajang, Bu Tutik!" seru Gunadi dengan antusiasme yang meluap-luap, nyaris menumpahkan segelas teh tawar di meja. "Ini adalah masa depan! Ini adalah efisiensi! Ini adalah... WARUNGCODE!"

Pak Jajang, yang sedang sibuk menghitung tumpukan uang receh dengan konsentrasi seorang biksu shaolin, hanya mengangkat sebelah alisnya. "Warung kot? Opo kuwi, Le? Kode buntut togel model baru?"

"Bukan, Pak! WARUNGCODE! Akronim dari Warung Operations Routines Under New Generation Computation Ordinance & Digital Edification!" jelas Gunadi, bangga dengan akronim birokratis yang sengaja dibuatnya sepanjang mungkin. "Ini bahasa pemrograman yang saya ciptakan khusus untuk merevolusi operasional warung Bapak!"

Bu Tutik, yang sedang mengelap meja lengket bekas tumpahan kopi, berhenti sejenak. "Bahasa pemrograman? Kayak buat bikin Angry Birds itu, tah?"

"Mirip, Bu, tapi ini jauh lebih canggih! Dan lebih relevan!" Gunadi menepuk-nepuk perangkat rakitannya. "Dengan WARUNGCODE, semua bisa otomatis! Mencatat pesanan, menghitung stok, bahkan memprediksi mood pelanggan!"

Pak Jajang mendengus. "Mood pelanggan gampang ditebak, Le. Kalau dompetnya tebal ya senyum, kalau tanggal tua ya mesem kecut sambil ngutang."

"Ah, tapi ini saintifik, Pak!" Gunadi mulai mengetik sesuatu di keyboard yang tombolnya beberapa sudah hilang dan diganti tutup botol limun. Layar CRT berkedip menampilkan serangkaian teks hijau yang sulit dibaca. "Lihat sintaksnya, Pak. Elegan dan intuitif, berbasis bahasa kita sehari-hari!"

Di layar tertulis:
    
    
          MULAI_PROGRAM(NAMA_WARUNG: "Barokah Jaya Abadi Selalu", MODE: "Agak_Ramai");
    
    DEFINISI_PRODUK KopiHitam {
      HARGA: 3000;
      BAHAN_UTAMA: ["Kopi Bubuk Cap Teko", "Air Mendidih", "Gula Pasir Curah"];
      EFEK_SAMPING: ["Susah Tidur", "Ide Brilian Tengah Malam", "Kebelet Pipis"];
      PERINTAH_KHUSUS: JIKA(PELANGGAN.STATUS == "Supir Truk Pantura") MAKA GULA = GULA * 2;
    }
    
    DEFINISI_PRODUK Gorengan {
      VARIAN: ["Bakwan", "Tempe", "Tahu Isi", "Pisang Goreng"];
      HARGA_SATUAN: 1000;
      ATURAN: JIKA(JAM > 16:00 && CUACA == "Mendung") MAKA PRODUKSI("Bakwan") = PRODUKSI("Bakwan") + 20;
      CATATAN: "Tingkat kerenyahan berbanding terbalik dengan waktu menunggu pembeli.";
    }
    
    FUNGSI HITUNG_KEMBALIAN(TOTAL_BELANJA, UANG_DITERIMA) {
      VARIABEL KEMBALIAN = UANG_DITERIMA - TOTAL_BELANJA;
      VARIABEL RECEH_LACI = CEK_STOK_RECEH("Laci Kasir Bawah");
      JIKA (KEMBALIAN > 0 && RECEH_LACI < KEMBALIAN) {
        PRINT("Waduh, kembaliannya permen aja ya, Mas/Mbak?");
        KEMBALIAN = AMBIL_PERMEN_DARI_TOPLES(KEMBALIAN / 500); // Asumsi 1 permen = 500
      } LAINJIKA (KEMBALIAN < 0) {
        PRINT("Bos, nambah lagi atau dicatet dulu nih?");
        CATAT_UTANG(PELANGGAN.NAMA, ABS(KEMBALIAN));
      }
      KEMBALIKAN KEMBALIAN;
    }
    
    // Fitur Eksperimental - Harap Maklum Jika Ngaco
    FUNGSI PERKIRAAN_MOOD_PELANGGAN(WAJAH_PELANGGAN) {
      JIKA (WAJAH_PELANGGAN.KERUTAN_DAHI > 5 && WAJAH_PELANGGAN.MULUT_MONYONG == BENAR) {
        KEMBALIKAN "Lapar Berat atau Baru Diputus Pacar";
      } LAINJIKA (WAJAH_PELANGGAN.SENYUM_LEBAR == BENAR && WAJAH_PELANGGAN.MATA_BERBINAR == BENAR) {
        KEMBALIKAN "Habis Gajian atau Menang Undian";
      } LAINNYA {
        KEMBALIKAN "Standar Wajah Kurang Tidur Warga +62";
      }
    }
    
    // Fungsi Penting Untuk Manajemen Stok
    FUNGSI SINKRONISASI_STOK_GUDANG_BELAKANG() {
      VARIABEL BERAT_RAK_SEMBAKO = BACA_SENSOR_BERAT("Rak Belakang Kanan");
      VARIABEL BERAT_RAK_MINUMAN = BACA_SENSOR_BERAT("Rak Belakang Kiri");
      JIKA (BERAT_RAK_SEMBAKO < BATAS_MINIMUM_SEMBAKO) MAKA PESAN_OTOMATIS("Supplier Sembako Langganan", PRODUK_YANG_HABIS());
      JIKA (BERAT_RAK_MINUMAN < BATAS_MINIMUM_MINUMAN) MAKA PESAN_OTOMATIS("Agen Minuman Sachet", PRODUK_YANG_HABIS());
      // Catatan: Sensor berat kadang error kalau ada tikus lewat. Abaikan saja.
    }
    
    AKHIR_PROGRAM;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Warungcode

IGNORE_WHEN_COPYING_END

Pak Jajang memicingkan mata. "Kok ada 'Ambil Permen Dari Toples'? Itu fungsi apa?"  
"Itu algoritma penyesuaian kembalian, Pak! Canggih, kan? Mengintegrasikan solusi kearifan lokal!" seru Gunadi bangga. "Dan lihat, ada SINKRONISASI_STOK_GUDANG_BELAKANG! Bapak nggak perlu lagi ngecek-ngecek ke gudang, sistem akan otomatis pesan kalau stok menipis berdasarkan berat di rak!"

Bu Tutik menunjuk catatan kecil di bawah fungsi stok. "Itu kok ada tulisan 'sensor berat kadang error kalau ada tikus lewat'? Di gudang kita kan memang banyak tikus yang suka nyolong kerupuk, Le."

Gunadi mengibaskan tangannya. "Ah, itu minor bug, Bu! Probabilitasnya kecil sekali. Saya sudah pasang filter ABAIGAN_GANGGUAN_GRANIVORA_KECIL(). Aman!"

Pak Jajang masih ragu. "Terus, kalau pakai ini, saya sama istri saya kerjanya apa? Ngalamun?"

"Justru Bapak bisa fokus ke customer relations! Membangun kedekatan emosional!" kata Gunadi, menggunakan jargon yang mungkin dia dengar dari seminar online gratis. "Biarkan WARUNGCODE menangani keruwetan teknis."

Setelah perdebatan sengit yang melibatkan janji diskon kopi seumur hidup untuk Gunadi (yang langsung disetujui Gunadi) dan tatapan pasrah dari Pak Jajang, sistem WARUNGCODE pun dipasang. Komputer rakitan diletakkan di pojok meja kasir, kabel-kabelnya menjuntai seperti akar pohon beringin, dan dongle ayam jago dicolokkan dengan bunyi 'klik' yang meragukan. Revolusi digital di Warung Pojok "Barokah Jaya Abadi Selalu" telah dimulai. Atau mungkin, kekacauan baru saja diinisiasi.

## Babak Dua: Error 404: Nalar Tidak Ditemukan

Hari-hari pertama implementasi WARUNGCODE adalah sebuah simfoni kekacauan minor yang dimainkan dengan nada sumbang. Pelanggan yang memesan es teh manis malah mendapatkan kopi pahit tubruk karena fungsi PERKIRAAN_MOOD_PELANGGAN() salah mendiagnosis wajah cemberut akibat kepanasan sebagai "keinginan akan kafein dosis tinggi".

"Saya minta es teh, Le!" protes Pak RT, seorang pria tambun yang selalu berkeringat. "Kenapa dikasih kopi panas begini? Mana pahit banget!"

Gunadi, yang bertugas sebagai helpdesk dadakan, memeriksa log sistem di layar hijaunya. "Menurut WARUNGCODE, ekspresi Bapak tadi menunjukkan 'kebutuhan stimulasi mental akut'. Kopi pahit adalah solusi optimal menurut algoritma PEMBERI_SEMANGAT_PAGI()."

"Stimulasi mental opo toh?! Saya cuma kepanasan!" gerutu Pak RT sambil mengipasi dirinya dengan peci.

Sementara itu, fungsi HITUNG_KEMBALIAN() mulai menunjukkan keanehannya. Seorang mahasiswa yang membayar Indomie dengan uang lima puluh ribu rupiah malah diberi kembalian berupa tiga permen jahe, dua permen kopi, dan secarik kertas bertuliskan "Utang Rp 500,- akan ditagih saat wisuda".

"Ini kembaliannya gimana, Mas?" tanya mahasiswa itu bingung.

Gunadi menunjuk layar. "Sistem mendeteksi stok receh kritis, jadi otomatis mengaktifkan protokol KEMBALIAN_ALTERNATIF_MANISAN(). Untuk utang 500 perak, sudah tercatat di database PIUTANG_JANGKA_PANJANG()."

Kekacauan kecil ini, meskipun merepotkan, masih dianggap sebagai "tahap penyesuaian". Pak Jajang mulai terbiasa menjelaskan kepada pelanggan bahwa pesanan mereka sekarang diproses oleh "kecerdasan buatan level kelurahan", sementara Bu Tutik lebih sering terlihat menggeleng-gelengkan kepala sambil menggumamkan doa.

Namun, perhatian semua orang segera teralihkan pada fitur yang tampaknya paling tidak penting: CETAK_STRUK_DENGAN_PANTUN(). Awalnya, fitur ini dimaksudkan sebagai gimmick lucu. Struk pembayaran akan diakhiri dengan pantun acak yang dihasilkan sistem.

Contoh pantun awal:

> Ada kerupuk di atas nampan,  
> Dimakan lima tinggal delapan.  
> Terima kasih sudah jajan,  
> Semoga rezeki makin berlimpahan.

Masalahnya, algoritma generator pantun Gunadi, yang dia latih menggunakan kumpulan syair lagu dangdut koplo dan komentar pedas netizen di media sosial, mulai menghasilkan pantun yang... unik.

Seorang ibu-ibu sosialita yang mampir membeli air mineral kemasan dingin mendapat struk dengan pantun:

> Tas Hermes warnanya coklat,  
> Dipakai kondangan biar kelihatan ningrat.  
> Bayar air mineral jangan telat,  
> Nanti dikira gak punya surat.

Seorang bapak-bapak berperut buncit yang memesan gorengan selusin mendapat pantun:

> Jalan-jalan ke pasar malam,  
> Lihat komedi putar bikin pusing.  
> Makan gorengan jangan banyak-banyak, Om,  
> Nanti kolesterolnya tambah sinting.

Fitur pantun ini sontak menjadi viral lokal. Orang-orang mulai sengaja jajan hanya untuk melihat pantun apa yang akan mereka dapatkan. Ada yang tertawa, ada yang tersinggung, ada yang menganggapnya ramalan nasib. Warung Pak Jajang mendadak ramai, tapi bukan karena kopi atau Indomie-nya, melainkan karena mesin pantun otomatisnya.

Gunadi, melihat ini sebagai "umpan balik pengguna yang berharga", justru semakin terobsesi menyempurnakan algoritma pantun. Dia menghabiskan waktu berjam-jam men-debug parameter TINGKAT_SARKASME_PANTUN() dan FILTER_POTENSI_MENIMBULKAN_PERKELAHIAN().

"Ini tantangan komputasional yang menarik, Pak!" seru Gunadi pada Pak Jajang, matanya merah karena kurang tidur. "Bagaimana menciptakan pantun yang lucu, relevan, tapi tidak menyinggung secara hukum? Ini bisa jadi paper ilmiah!"

Pak Jajang hanya bisa menghela napas. Dia sibuk menenangkan pelanggan yang tersinggung oleh pantun tentang berat badan atau status jomblo mereka. Perhatian semua orang, termasuk si programmer jenius, terfokus pada kekonyolan pantun di struk. Tak ada yang menyadari bom waktu digital yang sedang berdetak di gudang belakang.

## Babak Tiga: Serbuan Logistik dan Dongle Ayam Jago

Di tengah hiruk-pikuk pantunisasi struk, di sudut gelap gudang belakang yang lembap dan beraroma kapur barus campur debu, seekor tikus gembul sedang menikmati pesta pora. Tikus itu, yang oleh Bu Tutik dijuluki "Si Koruptor" karena kebiasaannya menggigiti kemasan kerupuk tanpa permisi, sedang asyik menari-nari di atas rak sembako paling bawah. Gerakannya yang lincah, dikombinasikan dengan berat badannya yang di atas rata-rata tikus warung, ternyata cukup untuk mengganggu sensor berat super sensitif yang dipasang Gunadi di bawah rak.

Setiap kali Si Koruptor melompat atau berlari melintasi rak, sensor berat mengirimkan data fluktuatif ke komputer WARUNGCODE. Algoritma ABAIGAN_GANGGUAN_GRANIVORA_KECIL() yang dibanggakan Gunadi ternyata tidak cukup canggih untuk membedakan antara stok yang benar-benar menipis dengan gangguan tikus hiperaktif.

Maka, fungsi SINKRONISASI_STOK_GUDANG_BELAKANG() mulai bekerja lembur. Menginterpretasikan data sensor yang kacau sebagai indikasi bahwa stok sembako dan minuman menipis drastis, sistem dengan patuh menjalankan perintah PESAN_OTOMATIS(). Berkali-kali. Sepanjang malam.

Keesokan paginya, saat Pak Jajang baru saja membuka warung dan Gunadi masih terlelap di depan komputernya (bermimpi tentang struktur data pantun yang sempurna), sebuah truk kontainer besar berhenti tepat di depan gang senggol, memblokir akses sepenuhnya. Disusul oleh dua truk engkel dan sebuah mobil pick-up. Para sopir dan kenek turun, membawa lembaran-lembaran delivery order.

"Permisi, Pak! Pesanan atas nama Warung Barokah Jaya Abadi Selalu!" seru sopir truk kontainer, menyodorkan kertas pada Pak Jajang yang melongo. "Total lima puluh karung beras cap Tiga Jempol, seratus dus Indomie berbagai rasa, dua ratus renceng kopi sachet instan..."

Sopir truk engkel menimpali, "Lima puluh krat minuman bersoda, Pak. Ditambah tiga puluh dus teh celup dan dua puluh lima pak biskuit kaleng."

Sopir pick-up menambahkan, "Dan ini pesanan khususnya, Pak. Lima ratus bungkus kerupuk udang super, katanya untuk antisipasi serangan tikus."

Pak Jajang hampir pingsan. Jumlah pesanannya melampaui kapasitas gudang, bahkan kapasitas gang senggol itu sendiri. Tagihannya? Cukup untuk membeli motor baru atau membiayai kuliah Gunadi sampai lulus (jika Gunadi memang kuliah).

"Saya nggak pesan sebanyak ini!" pekik Pak Jajang panik. "Pasti ada kesalahan!"

"Nggak mungkin salah, Pak. Ini pesanannya otomatis dari sistem komputer Bapak," kata sopir kontainer sambil menunjuk komputer WARUNGCODE yang lampunya masih kelap-kelip ceria. "Canggih juga warung Bapak, pakai sistem pesan otomatis segala."

Gunadi terbangun oleh keributan itu. Melihat tumpukan barang dan wajah pucat Pak Jajang, dia langsung tahu ada yang tidak beres. Tapi dia masih berpikir masalahnya ada di algoritma pantun. "Jangan-jangan pantunnya salah kirim ke supplier? Saya cek dulu log PANTUN_INTERCOMPANY_MESSAGING() nya!"

"Bukan pantunnya, Le! Ini lho! Barang segambreng!" bentak Pak Jajang frustrasi.

Saat itulah Bu Tutik, yang lebih tenang dan observatif, masuk dari gudang belakang. Di tangannya tergenggam dongle ayam jago yang tampak mengenaskan. Sebagian plastiknya terkelupas, dan ada bekas gigitan kecil di ujung konektor USB-nya.

"Pak, Le Gunadi," kata Bu Tutik pelan. "Kayaknya Si Koruptor semalam mainan ini di gudang. Ditemukan di dekat rak beras."

Gunadi merebut dongle itu. Matanya membelalak. "Astaga! Dongle otentikasi! Kalau ini rusak atau koneksinya nggak stabil, bisa jadi sistem salah membaca input sensor! Termasuk sensor berat itu!"

Dia segera berlari ke komputer, mengabaikan para sopir yang mulai tidak sabar dan Pak Jajang yang hampir menangis. Dengan tangan gemetar, dia mencoba menjalankan diagnostik. Layar hijau menampilkan pesan error baru:
    
    
          WARNING: AUTHENTICATION_DONGLE_SIGNAL_INTEGRITY = 12% (CRITICAL!)
    WARNING: SENSOR_INPUT_TRUST_LEVEL = LOW (SUSPECTED_RODENT_INTERFERENCE)
    SYSTEM_LOG: Function PESAN_OTOMATIS() executed 147 times between 01:00 - 05:00.
    CURRENT_STATUS: Menunggu konfirmasi pengiriman 1000 batang lilin aromaterapi (bug pesanan acak terpicu?)
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

"Lilin aromaterapi?!" pekik Gunadi. "Sistemnya sudah ngaco total!"

## Babak Empat: Patch Darurat dan Kearifan Lokal Digital

Situasi genting. Para supplier menuntut pembayaran atau setidaknya kepastian. Tumpukan barang menggunung, menarik perhatian warga sekampung. Pak Jajang mondar-mandir seperti setrikaan rusak. Gunadi menatap layar komputernya dengan horor seorang pencipta yang melihat kreasinya mengamuk.

"Gimana caranya batalin pesanan ini, Le?!" desak Pak Jajang. "Terutama yang lilin aromaterapi itu! Mau jualan lilin kita?!"

Gunadi menggaruk kepalanya yang tidak gatal, menyebarkan beberapa helai rambut lagi. "Membatalkan perintah PESAN_OTOMATIS() yang sudah dieksekusi itu rumit, Pak. Apalagi dengan dongle yang rusak begini. Kita perlu override manual, tapi... sintaksnya agak... non-konvensional."

"Apapun itu, lakukan saja!"

Gunadi menarik napas dalam-dalam. Dia mulai mengetik dengan kecepatan panik, jemarinya menari di atas keyboard tutup botol limun. Sintaks yang muncul di layar bahkan lebih aneh dari biasanya:
    
    
          // PATCH DARURAT PEMBATALAN PESANAN OVERLOAD - JANGAN DITIRU DI RUMAH
    
    MULAI_PATCH(KODE_DARURAT: "ADUH_GUSTI_KEBANYAKAN_ORDER");
    
    // Coba Rayu Supplier Dulu
    VARIABEL SUPPLIER_TARGET = ["Supplier Sembako Langganan", "Agen Minuman Sachet", "Pabrik Lilin Wangi Entah Dari Mana"];
    VARIABEL TINGKAT_KERAMAHAN_AWAL = DAPATKAN_MOOD_SUPPLIER(SUPPLIER_TARGET); // Mungkin akan error, abaikan
    
    ULANGI UNTUK SETIAP S DI SUPPLIER_TARGET {
      VARIABEL ALASAN_PEMBATALAN = PILIH_ACAK(["Salah Pencet", "Tikusnya Iseng", "Dapat Ilham Gaib", "Komputernya Kesurupan"]);
      VARIABEL TINGKAT_KEIKHLASAN_PENJUAL = ESTIMASI_KEIKHLASAN(PAK_JAJANG.WAJAH_MELAS); // Fungsi Beta
    
      HASIL_RAYUAN = KIRIM_PESAN_RAYUAN(
        TUJUAN: S,
        ISI_PESAN: "Mohon maaf Bapak/Ibu Supplier yang baik hati dan tidak sombong, terjadi kekeliruan teknis akibat gangguan kosmik minor (dan mungkin seekor tikus). Dengan segala kerendahan hati dan tingkat keikhlasan penjual sebesar " + TINGKAT_KEIKHLASAN_PENJUAL + "%, kami mohon pembatalan pesanan dengan alasan: " + ALASAN_PEMBATALAN + ". Bonus doa selamat dunia akhirat.",
        LAMPIRAN: FOTO_PAK_JAJANG_PASANG_MUKA_MEMELAS()
      );
    
      JIKA (HASIL_RAYUAN == "BERHASIL_DIRAYU" || HASIL_RAYUAN == "KASIHAN_LIHAT_MUKANYA") {
        PRINT("Alhamdulillah, supplier " + S + " luluh!");
        BATALKAN_PESANAN_PAKSA(S);
      } LAINJIKA (HASIL_RAYUAN == "TETAP_HARUS_BAYAR_DP") {
        PRINT("Supplier " + S + " minta DP. Coba nego lagi pakai jurus Bu Tutik.");
        NEGO_ALOT(S, BU_TUTIK.KEMAMPUAN_NAWAR_HARGA_PASAR());
      } LAINNYA {
        PRINT("Gagal merayu supplier " + S + ". Siap-siap jual warung.");
        // Mungkin perlu implementasi fungsi JUAL_GINJAL() di versi berikutnya.
      }
    }
    
    // Reset Sensor dan Usir Tikus Secara Digital (Semoga Berhasil)
    RESET_SENSOR_BERAT("Semua Rak");
    AKTIFKAN_SUARA_PENGUSIR_TIKUS("Frekuensi Dangdut Koplo Remix Volume Maksimal");
    
    AKHIR_PATCH;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Warungcode

IGNORE_WHEN_COPYING_END

Ajaibnya, entah karena algoritma ESTIMASI_KEIKHLASAN() yang secara tak terduga akurat, foto wajah melas Pak Jajang yang memang sangat meyakinkan, atau para supplier yang sudah lelah berdebat di gang senggol yang panas, sebagian besar pesanan berhasil dibatalkan atau dinegosiasi ulang. Hanya sebagian kecil barang yang terlanjur dibongkar yang harus diterima Pak Jajang (termasuk selusin lilin aromaterapi rasa melati).

Warung Pojok "Barokah Jaya Abadi Selalu" selamat dari kebangkrutan digital. Sistem WARUNGCODE segera dinonaktifkan. Komputer rakitan Gunadi kini lebih sering digunakan untuk memutar lagu-lagu lawas atau sekadar menjadi ganjal pintu gudang saat Bu Tutik bersih-bersih. Dongle ayam jago disimpan di laci sebagai pengingat akan bahaya otomatisasi yang terlalu ambisius (dan tikus yang terlalu rakus).

Kehidupan di warung kembali normal. Pak Jajang kembali menghitung receh secara manual, Bu Tutik kembali mengelap meja dengan sabar, dan pelanggan kembali mendapatkan pesanan sesuai yang mereka inginkan (biasanya).

Namun, beberapa minggu kemudian, Pak Jajang menemukan sesuatu yang aneh saat memeriksa buku catatan utang pelanggan. Di antara tulisan tangannya yang rapi, terselip beberapa lembar kertas hasil cetakan printer dot matrix tua (yang entah kenapa masih terhubung ke komputer Gunadi). Cetakan itu berisi daftar nama pelanggan yang berutang, namun jumlahnya membengkak secara misterius, dan jenis hurufnya tampak seperti font "Comic Sans" yang sedikit mabuk. Di bagian bawah salah satu lembar cetakan, terdapat catatan kecil:

CATATAN SISTEM: Fungsi CATAT_UTANG_ABADI() berjalan di background. Bunga berbunga harian 0.1%. Untuk menonaktifkan, harap hubungi administrator sistem (yang mungkin sedang sibuk memperbaiki bug pantun). ERROR 404: MIE_INSTAN_NOT_FOUND. COBA_LAGI_PAS_GAJIAN?

Pak Jajang menatap cetakan itu, lalu ke arah komputer yang teronggok di pojok. Layarnya mati, tapi sebuah lampu LED kecil di casing kotak sepatunya masih berkedip lemah dengan pola yang tidak bisa dia mengerti. Apakah ini sisa-sisa WARUNGCODE yang masih gentayangan? Ulah iseng Gunadi? Atau memang pelanggannya yang kolektif amnesia soal utang? Pak Jajang menghela napas panjang, merasa bahwa revolusi digital di warungnya mungkin belum benar-benar berakhir, hanya sedang mengambil jeda untuk menyeduh kopi.

---

**Illustration:** "An incredibly cluttered Indonesian roadside stall ('warung pojok') interior. In the corner sits a bizarre homemade computer built from old shoe boxes and toaster parts, with blinking random LEDs and wires everywhere. A cheap plastic chicken keychain dongle is plugged into it, slightly chewed. The exasperated middle-aged male owner (Pak Jajang) is staring in horror at a massive stack of instant noodle boxes and rice sacks delivered by bewildered truck drivers outside. A skinny young programmer with messy hair (Gunadi) is frantically typing on a keyboard with missing keys, ignoring the chaos, focused on the green text on an old CRT monitor displaying absurd code like FUNGSI HITUNG_KEMBALIAN() and ESTIMASI_KEIKHLASAN(). The overall mood is chaotic, absurd, and humorous."
