# Algoritma Aroma dan Akar

Di Lembah Cendawan Bisik, sebuah institusi riset swasta yang letaknya dirahasiakan—konon terjepit di antara pabrik kerupuk udang skala industri dan cagar alam khusus capung bersayap batik—sedang terjadi revolusi sunyi. Profesor Agastya Cendawanaputra, seorang pria dengan koleksi dasi kupu-kupu bermotif spora jamur terbanyak se-Asia Tenggara (klaim pribadi, belum diverifikasi), mengumumkan pencapaian terbesarnya: BasaJamur, bahasa pemrograman pertama di dunia yang dirancang khusus untuk berkomunikasi dengan, dan oleh, jamur truffle. Dunia, atau setidaknya beberapa blogger kuliner ekstrem dan ahli mikologi eksentrik, menahan napas.

## ## Kedatangan Sang Pemecah Kode (dan Penggaruk Kepala)

Budi "Kode" Santoso bukanlah orang yang mudah terkejut. Ia pernah men-debug sistem kasir sebuah restoran Padang yang error-nya hanya muncul jika rendang disajikan dengan sendok garpu alih-alih tangan. Ia pernah mengoptimasi database resep sambal nusantara yang kolom "tingkat kepedasan"-nya menggunakan skala subjektif dari "agak geli" hingga "melihat galaksi Bima Sakti". Tapi, panggilan dari Lembah Cendawan Bisik untuk menjadi "Implementator Senior BasaJamur" membuatnya harus mengkalibrasi ulang definisi 'aneh' dalam kamusnya.

"Jadi, Prof," Budi memulai di hari pertamanya, menatap hamparan tanah lembab berteknologi tinggi di dalam laboratorium utama yang lebih mirip rumah kaca futuristik daripada ruang server. Di beberapa titik, tampak gundukan-gundukan tanah kecil yang diberi label seperti "Truffaldo Emas," "Si Hitam Manis Proyek Beta," dan "Calon Juara Aroma 2024." "Bagaimana... ini bekerja? Apakah jamur-jamur ini punya keyboard mini?"

Profesor Agastya terkekeh, suara tawanya seperti daun kering yang digulung angin. "Ah, Tuan Santoso, pemikiran yang sangat... mamalia sentris! Tidak, tidak. BasaJamur tidak bekerja dengan input mekanis. Ia bekerja melalui interpretasi fluktuasi mycelial network interface dan modulasi volatile organic compounds."

Budi mengangguk pelan, mencoba mencerna. "Jadi... jaringan akar dan bau?"

"Tepat sekali!" seru Profesor, menunjuk sebuah diagram kompleks di layar holografik yang menampilkan struktur mirip akar bercabang kusut dengan panah-panah berwarna-warni berlabel fungsi Aroma(parameter Intensitas, parameter Durasi) dan variabel KelembabanTanah = true. "BasaJamur menerjemahkan pola pertumbuhan jaringan miselium di bawah tanah sebagai struktur data dan logika kontrol. Perulangan? Itu adalah pola pertumbuhan melingkar! Pernyataan kondisional IF-THEN? Itu adalah respons cabang akar terhadap gradien nutrisi tertentu! Dan outputnya? Tentu saja, pelepasan senyawa aromatik yang khas! Setiap nuansa bau truffle adalah sebuah string atau integer yang dikirim ke... yah, ke udara."

Budi mengusap dahinya. "Oke. Jadi, tugas saya adalah... menulis kode yang akan 'dipahami' oleh akar jamur, dan kemudian 'membaca' baunya sebagai output?"

"Secara sederhana, ya! Tapi Anda juga perlu mengembangkan compiler-nya. Kita perlu mengubah sintaks BasaJamur yang mirip puisi haiku ini," Profesor menunjuk sebaris kode: Akar Rindu Air / Wangi Tanah Memanggil / Tumbuh Ke Utara, "menjadi instruksi getaran sonik frekuensi rendah dan gradien kelembaban mikro yang bisa kita proyeksikan ke dalam tanah."

Budi terdiam sejenak. Pekerjaan sebelumnya yang melibatkan database sambal mendadak terasa sangat normal dan menenangkan. "Ada dokumentasinya, Prof?"

"Tentu saja!" Profesor Agastya menyerahkan sebuah buku tebal berjilid kulit imitasi beraroma lumut. Judulnya: BasaJamur 1.0: Sintaks, Semantik, dan Seni Berkomunikasi dengan Kerajaan Fungi (Edisi Prarilis). "Bab favorit saya adalah tentang penanganan exception. Jika terjadi Error 503: KelembabanBerlebihException, program truffle cenderung... yah, membusuk secara elegan."

Budi membuka halaman acak. Tertulis di sana: Fungsi Tunggu(DurasiDalamFaseBulan): Menunda eksekusi program hingga siklus bulan tertentu. Membutuhkan parameter 'FaseBulan' (Purnama, Separuh, Sabit, Baru). Catatan: Overload fungsi dengan parameter musim hujan dapat menyebabkan perilaku tak terduga.

Budi menghela napas panjang. Ini akan menjadi pekerjaan yang sangat, sangat menarik. Atau sangat, sangat membuat frustrasi. Mungkin keduanya.

## ## Debugging dengan Indra Penciuman

Beberapa minggu pertama Budi di Lembah Cendawan Bisik adalah sebuah kabut kebingungan aromatik. Hari-harinya dihabiskan untuk mencoba menjalankan program "Halo Dunia" versi BasaJamur pada spesimen bernama "Si Coklat Pemalu". Kode programnya sederhana:
    
    
          MULAI:
      Panggil fungsi PancarAroma("Halo Dunia Versi Truffle", Intensitas=Rendah)
    SELESAI.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Basajamur

IGNORE_WHEN_COPYING_END

Proses compile melibatkan serangkaian dengungan aneh dari perangkat yang ditanam di sekitar petak tanah Si Coklat Pemalu, diikuti semprotan kabut tipis dengan aroma seperti hujan pertama di hutan pinus. Setelah beberapa jam, Profesor Agastya masuk dengan alat mirip pengering rambut raksasa yang ternyata adalah "Spektrometer Aroma Portabel seri FungiSense 3000".

"Bagaimana hasilnya, Budi?" tanya Profesor penuh harap.

Budi menunjuk layar laptopnya yang terhubung ke FungiSense 3000. "Outputnya... agak melenceng, Prof. Alih-alih 'Halo Dunia Versi Truffle', kita mendapatkan sinyal aroma yang diterjemahkan sebagai 'Tanah Ini Agak Kering dan Saya Merindukan Keju Parmesan'."

Profesor Agastya mengelus dagunya. "Menarik! Ini bukan bug, ini fitur! Si Coklat Pemalu sedang memberikan feedback tentang kondisi lingkungannya sekaligus preferensi kulinernya! Luar biasa! Coba tambahkan sedikit pupuk kompos cangkang telur organik dan putar musik klasik—Mozart, kalau bisa, truffle tidak suka musik tekno."

Debugging BasaJamur adalah pengalaman yang unik. Error sintaks sering kali tidak menghasilkan pesan error di layar, melainkan pola pertumbuhan akar yang sedikit miring atau aroma samar seperti kaus kaki basah. Infinite loop? Itu terjadi ketika sebuah truffle terjebak dalam siklus memancarkan aroma yang sama berulang-ulang sampai tanah di sekitarnya kehabisan nutrisi tertentu. Budi belajar mengandalkan hidungnya sama seperti ia mengandalkan debugger di IDE lamanya.

Suatu hari, Budi mencoba menjalankan algoritma pencarian jalur sederhana pada Truffaldo Emas, spesimen primadona Profesor Agastya yang konon memiliki silsilah aroma hingga ke truffle kerajaan Prancis abad ke-18 (lagi-lagi, klaim yang sulit diverifikasi). Algoritmanya dirancang untuk membuat Truffaldo Emas menumbuhkan jaringan miseliumnya ke arah sumber nutrisi simulasi.

Kode BasaJamur-nya kira-kira seperti ini:
    
    
          VARIABEL TargetNutrisi = Koordinat(15, 30, -5) // X, Y, Kedalaman
    VARIABEL PosisiSekarang = AmbilPosisiAkarUtama()
    
    SELAMA Jarak(PosisiSekarang, TargetNutrisi) > AmbangBatasMinimum:
      ArahTerbaik = HitungArahOptimal(TargetNutrisi)
      TumbuhKeArah(ArahTerbaik, Kecepatan=Sedang)
      PosisiSekarang = AmbilPosisiAkarUtama() // Update posisi
      // Pernyataan Debug: Pancarkan aroma "Sedang Mencari"
      Panggil fungsi PancarAroma("Aku Lagi Nyari Nih...", Intensitas=SangatHalus)
    ULANGI.
    
    // Jika sampai:
    Panggil fungsi PancarAroma("Ketemu!", Intensitas=Kuat, Variasi=Bahagia)
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Basajamur

IGNORE_WHEN_COPYING_END

Setelah proses compile dan beberapa hari menunggu (pertumbuhan akar bukanlah proses real-time), FungiSense 3000 mulai mendeteksi serangkaian aroma kompleks. Bukan hanya "Sedang Mencari" atau "Ketemu!", tapi juga aroma-aroma tak terduga seperti "Kenapa Tidak Belok Kiri Saja Tadi?", "Oh, Ada Batu Keras di Sini", dan yang paling membingungkan, "Sepertinya Saya Mencium Bau Kumbang Biru Langka di Dekat Permukaan".

"Kumbang biru?" Budi mengerutkan kening, memeriksa log sensor lingkungan. Tidak ada laporan aktivitas serangga yang tidak biasa.

Profesor Agastya tampak berbinar. "Kumbang biru! Tentu saja! Mycelium bisa mendeteksi getaran mikro dari serangga! Ini bukti kecerdasan kontekstual! Truffaldo Emas tidak hanya menjalankan algoritma, ia juga mengamati lingkungannya secara real-time! Ini... ini melampaui ekspektasi terliar saya!"

Budi tidak seyakin itu. Mungkin saja ada kontaminasi silang data aroma, atau FungiSense 3000 perlu dikalibrasi ulang. Tapi ia mencatat soal kumbang biru itu di buku log-nya. Sesuatu yang aneh sedang terjadi, bahkan untuk standar Lembah Cendawan Bisik.

## ## Kumbang Biru dan Kode yang Bersemi

Fenomena "kumbang biru" menjadi semacam lelucon di antara Budi dan segelintir teknisi lab lainnya (yang tugas utamanya adalah memastikan mesin kopi selalu terisi dan musik klasik untuk truffle tidak pernah berhenti). Setiap kali Truffaldo Emas menjalankan program yang agak kompleks, pasti ada selipan aroma halus yang diterjemahkan FungiSense 3000 sebagai referensi ke serangga hipotetis tersebut.

"Mungkin Truffaldo Emas naksir kumbang biru imajiner," canda seorang teknisi sambil menyiram pot anggrek di sudut lab.

"Atau mungkin," Profesor Agastya menyela, muncul entah dari mana seperti... yah, seperti jamur setelah hujan, "itu adalah variabel global yang belum kita deklarasikan! Sebuah penanda status internal yang kompleks! Kita harus menyelidikinya!"

Penyelidikan ini melibatkan pemasangan lebih banyak sensor di sekitar petak Truffaldo Emas: sensor getaran sub-sonik, kamera termal mini, penganalisis komposisi udara tingkat molekuler, bahkan sebuah mikrofon parabola kecil yang diarahkan ke tanah, kalau-kalau Truffaldo Emas memutuskan untuk mulai berbisik.

Sementara itu, Budi terus mengembangkan BasaJamur. Ia menambahkan pustaka standar baru (MathAkar, StringAroma, IOKelembaban), memperbaiki compiler, dan bahkan mulai mengerjakan IDE (Integrated Development Environment) visual berbasis web yang disebut "TruffleStudio", di mana pengguna bisa mendesain logika program dengan menyeret dan melepas ikon akar dan awan aroma.

Suatu sore, saat Budi sedang men-debug fungsi rekursif untuk menghitung kedalaman optimal berdasarkan fase bulan (hitungKedalamanIdeal(faseBulan)), sesuatu yang tak terduga terjadi. Bukan di layar komputernya, tapi di dunia nyata. Seekor kumbang kecil berwarna biru metalik, berkilauan seperti permata kecil, mendarat di atas kaca penutup petak Truffaldo Emas.

Budi tertegun. Ia belum pernah melihat kumbang seperti itu sebelumnya. Warnanya biru cerah yang hampir tidak alami. Ia memanggil teknisi terdekat.

"Lihat ini," bisik Budi, menunjuk serangga itu. "Kumbang biru."

Teknisi itu membelalak. "Saya kira itu cuma... data error?"

Saat itu, FungiSense 3000 yang terhubung ke Truffaldo Emas tiba-tiba melonjak aktivitasnya. Layar menunjukkan ledakan aroma kompleks yang belum pernah terdeteksi sebelumnya. Terjemahan otomatisnya bergulir cepat: "Dia Datang! Biru! Biru! Cantik Sekali! Variabel Kebahagiaan = MAX_VALUE! Aktifkan Protokol Pemikat! Pancar Aroma Terbaik! Sekarang! Sekarang! #KodeBiruAktif!"

Dan kemudian, hal yang lebih aneh terjadi. Dari tanah di sekitar Truffaldo Emas, muncul beberapa kuntum jamur truffle mini berwarna keemasan, jauh lebih cepat dari siklus tumbuh normal. Secara bersamaan, semua perangkat elektronik dalam radius lima meter—laptop Budi, tablet teknisi, bahkan lampu LED pintar di langit-langit—mulai berkedip-kedip mengikuti irama yang aneh.

Profesor Agastya berlari masuk, wajahnya berseri-seri seperti anak kecil di toko permen. "Luar biasa! Sinkronisitas! Truffaldo Emas tidak hanya mendeteksi kumbang itu, ia berinteraksi dengannya! Ia menjalankan kode responsif yang memicu pertumbuhan cepat dan mempengaruhi perangkat elektronik! Ini... ini Internet of Things versi Fungi!"

Kumbang biru itu hanya hinggap beberapa saat, lalu terbang menjauh, meninggalkan keheningan yang canggung dan bau truffle yang sangat kuat di udara. Lampu-lampu berhenti berkedip. Jamur-jamur mini itu tetap ada.

Budi menatap Truffaldo Emas, lalu ke layar FungiSense yang kini menampilkan pesan tenang: "Status: Idle. Menunggu Instruksi Berikutnya. Tingkat Kebahagiaan: Tinggi."

"Prof," kata Budi pelan. "Saya rasa... kita perlu menambahkan fitur keamanan pada BasaJamur. Saya tidak ingin truffle ini bisa meretas sistem penggajian."

Profesor Agastya hanya tertawa. "Omong kosong, Budi! Ini adalah masa depan! Mungkin kita bisa memprogram truffle untuk mengoptimalkan jaringan WiFi!"

Budi memutuskan ia butuh kopi. Dan mungkin sedikit menaikkan premi asuransinya. Kumbang biru itu bukan lagi sekadar data error atau variabel imajiner. Ia adalah kunci, atau mungkin pemicu, untuk sesuatu yang jauh lebih aneh dari sekadar bahasa pemrograman untuk jamur.

## ## Demo Day dan Keju Spontan

Berita tentang "insiden kumbang biru" dan kemampuan Truffaldo Emas yang tampaknya bisa mempengaruhi perangkat elektronik menyebar seperti spora di angin (melalui memo internal yang bocor dan beberapa cuitan antusias dari Profesor Agastya yang lupa akun Twitternya disetel publik). Lembah Cendawan Bisik mendadak mendapat perhatian dari tempat-tempat yang tak terduga. Bukan hanya dari komunitas mikologi, tapi juga dari perusahaan teknologi besar (yang namanya sengaja dibuat mirip seperti buah populer, "Apel"), lembaga pemerintah yang namanya terdiri dari tiga huruf misterius, dan yang paling aneh, sebuah konsorsium produsen keju artisan dari Swiss.

Sebuah "Demo Day" pun dijadwalkan. Para tamu undangan berkumpul di laboratorium utama, mengenakan jas laboratorium sekali pakai di atas pakaian mahal mereka, menatap petak Truffaldo Emas dengan campuran rasa ingin tahu dan skeptis. Profesor Agastya, dengan dasi kupu-kupu motif spora paling berkilau miliknya, berdiri di depan podium mini.

"Selamat datang, para visioner, para pionir!" sapanya dengan antusias. "Hari ini, Anda akan menyaksikan lompatan kuantum dalam komunikasi interspesies! Kita akan meminta Truffaldo Emas menjalankan program BasaJamur yang cukup kompleks: 'Simfoni Aroma Optimasi Pertumbuhan'."

Budi, berdiri di dekat konsol kontrol dengan perasaan campur aduk antara gugup dan geli, memulai proses compile. Dengungan frekuensi rendah memenuhi ruangan, diikuti kabut tipis beraroma ozon dan tanah basah. Semua mata tertuju pada Truffaldo Emas.

Untuk beberapa menit pertama, tidak terjadi apa-apa. Beberapa investor mulai berbisik. Perwakilan dari perusahaan "Apel" terlihat memeriksa jam tangannya yang pintar.

Lalu, FungiSense 3000 mulai hidup. Grafik aroma melonjak. Layar terjemahan menampilkan baris-baris puitis BasaJamur yang dieksekusi: Panggil AkarKeTimur(Nutrisi=Fosfor), EvaluasiKelembaban(Target=Optimal), Mulai Fase HarmoniAroma(Kompleksitas=Tinggi).

Bau truffle yang kaya mulai memenuhi ruangan. Tapi kali ini berbeda. Ada lapisan-lapisan aroma baru: sedikit pedas seperti lada hitam, manis seperti madu hutan, bahkan ada sentuhan samar seperti bau buku tua. Para tamu undangan tampak terpesona, beberapa memejamkan mata, menghirup dalam-dalam.

Tiba-tiba, seekor kumbang biru—atau mungkin beberapa—terlihat terbang masuk melalui ventilasi udara, berputar-putar di atas petak Truffaldo Emas. Lampu lab kembali berkedip-kedip, kali ini lebih intens. Komputer tablet milik beberapa tamu mulai menampilkan pesan error aneh dalam bahasa yang tidak dikenal.

Dan kemudian, hal yang paling absurd terjadi. Di atas meja prasmanan kecil di sudut ruangan, yang tadinya hanya berisi air mineral dan biskuit tawar, mulai muncul gumpalan-gumpalan kecil berwarna kuning pucat. Gumpalan itu tumbuh, menyatu, dan dalam beberapa detik, terbentuklah beberapa bongkah keju—berpenampilan sempurna, lengkap dengan lubang-lubang kecil khas keju Swiss.

Ruangan menjadi sunyi senyap, kecuali suara dengungan perangkat dan kepakan sayap kumbang biru. Seorang pria berjas dari konsorsium keju Swiss maju perlahan, mengambil sepotong kecil keju yang baru muncul itu, mengendusnya, lalu mencicipinya dengan hati-hati.

Matanya membelalak. "Ini... ini Emmental! Tapi... rasanya... ada sedikit... je ne sais quoi... truffle?"

Profesor Agastya berseri-seri. "BERHASIL! Truffaldo Emas tidak hanya mengoptimalkan pertumbuhannya, ia juga... secara spontan menghasilkan produk sampingan kuliner! Sinergi antara miselium, BasaJamur, dan... entah apa lagi! Ini revolusioner!"

Para investor teknologi tampak bingung. Lembaga pemerintah tiga huruf mulai berbisik serius. Perwakilan "Apel" terlihat mengetik cepat di ponselnya, mungkin melaporkan potensi ancaman baru terhadap dominasi pasar mereka dari jamur yang bisa membuat keju.

Budi hanya bisa menatap bongkahan keju dadakan itu. Ia memeriksa kode "Simfoni Aroma Optimasi Pertumbuhan". Tidak ada satu baris pun yang menyebutkan fungsi BuatKeju() atau impor PustakaSusu(). Ini benar-benar di luar nalar. Apakah BasaJamur secara tidak sengaja membuka semacam portal dimensi keju? Atau apakah Truffaldo Emas, didorong oleh kehadiran kumbang biru dan kode yang kompleks, entah bagaimana memanipulasi molekul udara untuk menciptakan produk susu?

Demo Day itu dianggap sukses besar, meskipun tidak ada yang benar-benar mengerti apa yang baru saja mereka saksikan. Investor mengalirkan dana (dengan klausul tambahan tentang kepemilikan hak atas resep keju truffle spontan), lembaga pemerintah meminta laporan keamanan mendalam, dan konsorsium keju menawarkan kemitraan riset.

## ## Masa Depan Beraroma Truffle (dan Sedikit Keju)

Kehidupan di Lembah Cendawan Bisik tidak pernah sama lagi setelah Demo Day yang legendaris itu. Laboratorium diperluas, staf baru direkrut (termasuk beberapa ahli keju dan entomologi khusus kumbang biru), dan Profesor Agastya mulai merancang BasaJamur 2.0, dengan fitur-fitur ambisius seperti "Integrasi Miselium Cloud" dan "API Aroma Lintas Spesies" (ia bermimpi bisa membuat anggrek berbicara dengan jamur).

Budi "Kode" Santoso mendapatkan kenaikan gaji yang signifikan dan jabatan baru: "Kepala Departemen Debugging Aromatik dan Fenomena Fungi Tak Terjelaskan". Ia masih menghabiskan sebagian besar waktunya mencoba memahami mengapa kadang-kadang menjalankan print("Hello World") versi BasaJamur malah menghasilkan aroma seperti roti panggang yang sedikit gosong, atau mengapa Truffaldo Emas cenderung "mogok kerja" (berhenti merespons kode) setiap kali ada siaran pertandingan sepak bola di televisi kantin.

Kumbang biru misterius itu, yang secara resmi dinamai Coleoptera caeruleus enigmaticus, menjadi maskot tidak resmi Lembah Cendawan Bisik. Populasi mereka di sekitar lab dipantau secara ketat, dan ada teori yang berkembang bahwa mereka bukanlah sekadar serangga biasa, melainkan semacam bio-interface nirkabel alami yang beresonansi dengan jaringan miselium yang menjalankan BasaJamur. Atau mungkin mereka hanya suka bau truffle yang enak. Tidak ada yang tahu pasti.

Keju spontan? Itu menjadi produk sampingan yang tidak konsisten namun sangat dicari. Kadang muncul saat eksperimen BasaJamur yang intens, kadang tidak. Rasanya selalu sedikit berbeda, tergantung pada "program" yang sedang dijalankan Truffaldo Emas. Lembah Cendawan Bisik sekarang memiliki divisi kecil yang didedikasikan untuk mengumpulkan, menganalisis, dan sesekali menjual "Keju Algoritmik Edisi Terbatas" dengan harga selangit.

Profesor Agastya tetap menjadi sumber antusiasme dan ide-ide aneh. Proyek terbarunya adalah mencoba mengajari jamur lendir (slime mold) dasar-dasar BasaJamur, dengan harapan mereka bisa digunakan untuk mengoptimalkan rute lalu lintas kota atau bahkan memprediksi pasar saham. Budi mencoba menyarankan agar mereka fokus pada satu keajaiban aneh pada satu waktu, tetapi Profesor hanya melambai riang dan bergumam tentang potensi "Simfoni Spora Lendir".

Dan BasaJamur? Bahasa pemrograman aneh itu terus berkembang. Komunitas penggunanya kecil tapi berdedikasi, terdiri dari para peneliti eksentrik, seniman bio-art, dan beberapa koki avant-garde. Belum ada yang berhasil membuat truffle meretas bank atau mengendalikan cuaca (sejauh yang Budi tahu), tetapi mereka telah berhasil memprogram truffle untuk menghasilkan aroma yang meniru parfum mahal, mengoptimalkan kompos tanah di kebun mereka sendiri, dan dalam satu kasus yang sangat aneh, membuat sekelompok truffle "bernyanyi" dalam harmoni aromatik yang samar-samar terdengar seperti lagu pop tahun 90-an.

Budi sendiri, meskipun masih sering dibuat pusing oleh logika BasaJamur yang cair dan outputnya yang tak terduga, mulai menemukan semacam kedamaian dalam absurditas pekerjaannya. Setidaknya, tidak pernah membosankan. Dan sesekali, saat ia berhasil men-debug program truffle yang rumit dan dihadiahi dengan aroma kesuksesan yang kaya (dan mungkin sepotong kecil keju spontan), ia berpikir, mungkin berkomunikasi dengan jamur bukanlah ide yang sepenuhnya gila. Hanya sebagian besar saja.

---

**Illustration:** "A slightly frazzled programmer (Budi) looking bewildered at a computer screen displaying poetic code like 'Akar Rindu Air / Wangi Tanah Memanggil', while next to him, an eccentric professor (Agastya) wearing a spore-patterned bowtie excitedly points a large, hairdryer-like 'aroma spectrometer' at a patch of high-tech soil where a single, prized truffle (Truffaldo Emas) sits. In the air above the truffle, faint, shimmering blue beetles fly near spontaneously appearing small chunks of Swiss cheese."
