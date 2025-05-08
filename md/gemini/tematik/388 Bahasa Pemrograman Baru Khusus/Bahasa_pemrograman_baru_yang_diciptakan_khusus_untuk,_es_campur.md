# Kode Dingin Rasa Manis

Profesor Gunardi Plintir adalah tipe ilmuwan yang akan mencoba mengoptimalkan cara kerja pemanggang roti menggunakan teori string kuantum jika diberi cukup waktu dan kopi tubruk yang tepat. Obsesinya saat ini, bagaimanapun, jauh lebih basah dan jauh lebih manis: es campur. Bukan sekadar memakannya, oh tidak. Profesor Gunardi, dalam kebijaksanaannya yang tak terbatas dan sedikit bengkok, percaya bahwa proses pembuatan mahakarya kuliner tropis ini terlalu bergantung pada intuisi, keberuntungan, dan—yang paling mengerikan—perasaan. Ini, menurutnya, adalah ladang subur untuk inefisiensi dan variabilitas yang tidak dapat diterima. Solusinya? Bahasa pemrograman.

Maka lahirlah EsKoding.

"Ini bukan sekadar kode, Mai," Profesor Gunardi menjelaskan dengan antusiasme yang biasanya hanya diperuntukkan bagi penemuan boson baru atau diskon besar di toko perkakas. "Ini adalah simfoni sintaksis untuk sensasi segar! Algoritma untuk alpukat, looping untuk leci!"

Maimunah "Mai" Susanto, programmer muda yang baru beberapa minggu bekerja di laboratorium Profesor yang lebih mirip gudang barang bekas ilmuwan gila ketimbang pusat riset, hanya bisa mengangguk perlahan. Resume-nya menjanjikan pekerjaan di bidang machine learning mutakhir. Kenyataannya, ia kini menatap layar yang menampilkan baris-baris kode seperti:
    
    
          VAR tingkatManis : INTEGER = 7; // Skala 1-10, 10 = Gigi Rontok
    VAR teksturCendol : ENUM (KenyalSempurna, AgakLembek, Misterius);
    
    FUNCTION tambahSirupMerah (jumlahTetes : FLOAT) : BOOLEAN;
    BEGIN
      IF (jumlahTetes > 100.5) THEN
        THROW EsCampurOverflowException("Terlalu banyak sirup, berpotensi menciptakan lubang hitam rasa cocopandan!");
      ELSE
        // Logika penambahan sirup yang sangat kompleks melibatkan sudut tuang dan viskositas
        RETURN TRUE;
      END;
    END;
    
    PROCEDURE adukRata (durasiDetik : INTEGER; arah : ENUM (SearahJarumJam, Berlawanan, GayaBebasAcak));
    BEGIN
      // Implementasi algoritma pengadukan optimal berdasarkan teori chaos dan preferensi pelanggan rata-rata
      WAIT(durasiDetik);
      PRINT("Pengadukan selesai. Semoga beruntung.");
    END;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Eskoding

IGNORE_WHEN_COPYING_END

"Profesor," Mai memulai dengan hati-hati, "Apakah kita benar-benar membutuhkan exception handling untuk sirup?"

"Tentu saja!" seru Profesor Gunardi, hampir menjatuhkan sendok perak antik yang selalu dibawanya di saku jas labnya—benda pusaka keluarga yang konon pernah digunakan leluhurnya untuk mengaduk ramuan alkimia (atau mungkin hanya kopi susu, detailnya agak kabur). "Bayangkan skenario terburuk! Ketidakstabilan kuantum dalam aliran sirup! Bisa menyebabkan paradoks rasa! Kita harus siap!"

Mai memutuskan untuk tidak bertanya lebih lanjut tentang paradoks rasa. Fokus utamanya adalah pada compiler EsKoding yang diberi nama "Kulkas Logika". Benda itu benar-benar sebuah freezer industri modifikasi yang berdengung keras di sudut laboratorium, mengeluarkan hawa dingin yang membuat Mai harus memakai tiga lapis sweter bahkan di musim kemarau. Profesor Gunardi bersikeras bahwa proses kompilasi EsKoding menghasilkan begitu banyak "panas konseptual" sehingga harus didinginkan secara ekstrem agar "bit-bit rasa" tidak menguap.

"Hari ini," Profesor mengumumkan dengan dramatis, "Kita akan melakukan uji coba lapangan!"

## Operasi Gerobak Cerdas

Uji coba lapangan ternyata melibatkan Pak Slamet, penjual es campur legendaris di ujung jalan yang gerobaknya lebih dikenal karena gosip terkininya daripada konsistensi rasa es campurnya (yang, sejujurnya, cukup bagus tapi seringkali bergantung pada suasana hati Pak Slamet). Profesor Gunardi, dengan pesona seorang misionaris teknologi yang menawarkan solusi untuk masalah yang tidak pernah disadari Pak Slamet, berhasil meyakinkan pria paruh baya itu untuk membiarkan laboratoriumnya "meng-upgrade" gerobaknya.

Upgrade tersebut melibatkan pemasangan tablet layar sentuh tahan air di sisi gerobak, terhubung secara nirkabel ke Kulkas Logika di laboratorium. Tablet itu menjalankan antarmuka EsKoding yang disederhanakan.

"Lihat, Pak Slamet," Profesor Gunardi mendemonstrasikan. "Pelanggan datang, pesan. Bapak tinggal ketik permintaannya di sini. Misalnya, buatPesanan(pelanggan='IbuRumpiKompleksSebelah', request=['kelapaMudaBanyak', 'tapeKetanhitamMinimum', 'tanpaSusuKentalManis', 'prioritas=Tinggi']). Sistem kami akan otomatis menghitung rasio bahan optimal, urutan penambahan, bahkan teknik kerokan es serut yang paling efisien berdasarkan data kelembaban udara saat ini!"

Pak Slamet menatap tablet itu dengan ekspresi wajah seseorang yang baru saja diminta menjelaskan warna kesembilan pelangi. "Jadi... saya tidak usah pakai perasaan lagi, Prof?"

"Perasaan itu tidak terukur, Pak Slamet! Tidak bisa di-debug!" jawab Profesor Gunardi riang.

Intervensi teknologi ini, tentu saja, tidak berjalan mulus. Hari pertama, tablet itu salah menginterpretasikan permintaan "cincau secukupnya" menjadi Error 404: Cincau Not Found, lalu secara acak menggantinya dengan potongan nanas dalam jumlah yang mencurigakan. Hari kedua, fungsi aturKekentalanSantan() mulai menunjukkan gejala aneh. Beberapa pesanan menghasilkan santan yang begitu kental hingga sendok pelanggan nyaris terjebak di dalamnya seperti lalat dalam damar.

"Ini aneh," gumam Mai sambil memeriksa log Kulkas Logika di laboratorium yang dingin. "Fungsi santan ini... sepertinya ada memory leak... tapi bukan memori komputer, lebih seperti... memori kekentalan?"

Profesor Gunardi, yang sedang sibuk merancang algoritma baru untuk memprediksi keinginan pelanggan terhadap kolang-kaling berdasarkan fase bulan, hanya melambai dismissif. "Ah, mungkin hanya anomali sementara. Fokus pada gambaran besar, Mai! Efisiensi!"

Sementara itu, di gerobaknya, Pak Slamet mulai mengembangkan teorinya sendiri. "Ini pasti gara-gara tabletnya kedinginan, Mas," katanya pada seorang pelanggan yang sedang berjuang melepaskan sendoknya dari es campur super kental. "Sama kayak saya kalau masuk angin, jadinya kaku semua."

Pelanggan itu hanya mengangguk sopan, diam-diam memutuskan besok akan membeli es teh manis saja.

## Birokrasi Rasa Dingin

Kabar tentang EsKoding akhirnya sampai ke telinga Departemen Inovasi Kuliner Digital (DIKD), sebuah badan pemerintah yang baru dibentuk dengan misi yang agak kabur tetapi anggaran yang sangat jelas. Mereka mengirim seorang inspektur, pria bernama Pak Basuki Pengecek Segalanya, yang datang membawa map tebal dan ekspresi wajah yang menunjukkan bahwa senyum adalah konsep asing baginya.

"Profesor Gunardi Plintir," Pak Basuki memulai tanpa basa-basi, membuka mapnya di atas meja laboratorium yang penuh kabel dan remah roti. "Kami menerima laporan tentang... bahasa pemrograman es campur." Dia mengucapkan frasa terakhir seolah-olah itu adalah nama penyakit menular yang langka.

"Ah, ya! EsKoding! Revolusioner, bukan?" sahut Profesor Gunardi ceria.

Pak Basuki mengabaikannya. "Kami perlu memastikan inovasi Anda sesuai dengan regulasi. Formulir 7B, bagian 3, sub-bagian K: Klasifikasi Algoritma Berbasis Rasa." Dia menyodorkan selembar kertas penuh kotak centang dan pertanyaan-pertanyaan seperti:

  * Apakah fungsi tambahGulaJawa() Anda mempertimbangkan Indeks Glikemik pengguna akhir? (Ya/Tidak/Belum Ditentukan Secara Kuantum)

  * Sebutkan kompleksitas waktu (Big O notation) dari algoritma adukRata() Anda dalam kondisi beban puncak (misalnya, saat ada arisan RT).

  * Apakah compiler Anda memiliki sertifikasi Halal MUI (Majelis Ulama Informatika)?




Profesor Gunardi tampak senang. "Pertanyaan bagus! Untuk nomor tiga, kami sedang dalam proses mengajukan! Kulkas Logika kami hanya mengkonsumsi listrik bersertifikat hijau dan doa-doa efisiensi!"

Mai menyela, "Profesor, saya rasa bukan itu maksudnya..."

Pak Basuki mengangkat alis. "Dan compiler Kulkas Logika ini... Laporan menyebutkan adanya anomali suhu signifikan di sekitarnya. Bisakah Anda jelaskan?"

"Itu fitur!" seru Profesor Gunardi. "Efek pendinginan termodinamika dari komputasi rasa! Kami bahkan sedang menjajaki potensi menjual kredit karbon dingin!"

Pak Basuki hanya mencatat sesuatu di formulirnya dengan ekspresi yang semakin masam. "Kami juga menerima keluhan dari seorang pedagang... Pak Slamet... mengenai 'efisiensi yang menakutkan' dan 'santan yang berperilaku anomali'."

"Ah, itu bagian dari proses iterasi!" Profesor Gunardi meyakinkan. "Kami sedang mengerjakan patch untuk bug santan. Versi 1.1 akan jauh lebih stabil dan tidak terlalu... lengket."

Mai, bagaimanapun, merasa semakin tidak nyaman. Log Kulkas Logika menunjukkan hal yang lebih dari sekadar bug santan biasa. Ada fluktuasi energi aneh, pembacaan suhu yang turun jauh di bawah titik beku teoretis nitrogen cair, dan sesekali, pesan error samar seperti: WARNING: Potential Phase Transition Detected in CoconutSubroutine. State may become unexpectedly Solid.

Dan yang lebih aneh lagi, sejak uji coba dengan Pak Slamet dimulai, Mai kadang-kadang menemukan genangan kecil air dingin dengan aroma samar cocopandan di sudut-sudut laboratorium yang paling tidak terduga. Seolah-olah... es campur virtual mencoba bocor ke dunia nyata.

## Pembekuan Besar Santan

Masalah dengan fungsi aturKekentalanSantan() memburuk dengan cepat. Ia tidak lagi hanya membuat santan menjadi kental; ia mulai membuatnya... kristalin. Pertama, hanya kristal-kristal kecil seperti embun beku di dalam Kulkas Logika. Lalu, kristal itu mulai tumbuh, membentuk struktur rumit berwarna putih susu yang berkilauan dingin.

"Profesor, lihat ini!" Mai berseru, menunjuk layar monitor yang menampilkan visualisasi internal Kulkas Logika. Struktur kristal santan itu merambat, melapisi komponen-komponen internal compiler seperti jamur es alien.

Profesor Gunardi akhirnya terlihat khawatir. "Ini... ini tidak ada dalam spesifikasi desain. Algoritma santan seharusnya stabil secara termodinamika!"

Kulkas Logika mulai mengeluarkan suara dengungan rendah yang menggetarkan lantai. Suhu di laboratorium turun drastis, napas mereka mulai terlihat seperti kabut. Lampu neon berkedip-kedip.

"Mai, cepat! Coba jalankan diagnostic script SantanRescue.esk!" perintah Profesor.

Mai mengetik dengan jari-jari kaku karena dingin. Layar menampilkan: Executing SantanRescue.esk... Error: Cannot access CoconutSubroutine. Reason: Resource is currently undergoing Spontaneous Crystallization.

"Tidak berhasil, Profesor! Ia terkunci!"

Tiba-tiba, pintu laboratorium terbuka dan Pak Slamet masuk, wajahnya merah karena marah dan dingin. "Prof! Tablet saya sekarang cuma menampilkan gambar tapai singkong beku! Pelanggan saya kabur semua! Katanya gerobak saya berhantu!"

Saat itulah mereka melihatnya. Kristal santan aneh itu tidak lagi terbatas di dalam Kulkas Logika. Kristal itu mulai merambat keluar dari celah-celah mesin, menyebar di lantai laboratorium, membekukan apa pun yang disentuhnya. Genangan air cocopandan misterius kini membeku menjadi es batu mini beraroma tropis.

"Kita harus mematikannya!" seru Mai.

"Tidak bisa!" balas Profesor Gunardi panik. "Mematikan daya secara paksa saat fase transisi ini bisa menyebabkan... yah, saya tidak yakin, tapi dokumentasi teoretisnya menyebutkan 'singularitas kuliner'!"

Pak Basuki dari DIKD, yang kebetulan datang untuk inspeksi lanjutan, berdiri terpaku di ambang pintu, mapnya terlepas dari genggamannya. "Ini... ini tidak sesuai dengan formulir 7B!" pekiknya lemah.

Kristal santan merambat semakin cepat, mengubah laboratorium menjadi gua es yang aneh dan beraroma manis. Udara semakin dingin membekukan. Mereka terjebak.

Di tengah kepanikan, mata Mai tertuju pada sesuatu di tangan Profesor Gunardi. Sendok perak antik itu. Benda itu tampak tidak terpengaruh oleh hawa dingin yang menusuk, bahkan tidak ada embun beku sedikit pun di permukaannya.

"Profesor! Sendok Anda!" Mai menunjuk. "Kenapa tidak beku?"

Profesor Gunardi menatap sendok di tangannya seolah baru pertama kali melihatnya. "Oh, ini? Warisan keluarga. Dibuat dari paduan logam yang tidak diketahui dari... yah, ceritanya panjang dan melibatkan meteorit serta resep rahasia nenek buyut."

Sebuah ide gila melintas di benak Mai. Sendok antik. Bug santan. Kulkas Logika yang menggila. "Profesor, algoritma adukRata()... bisakah kita menjalankannya secara manual? Di inti Kulkas Logika?"

"Manual? Dengan apa?"

"Dengan sendok itu!"

Profesor Gunardi ragu sejenak, lalu matanya berbinar. "Secara teori... jika kita bisa mencapai inti prosesor rasa dan mengganggu pola kristalisasi dengan frekuensi adukan yang tepat... mungkin bisa membalikkan prosesnya! Tapi itu berbahaya!"

Sementara itu, Pak Slamet, yang lebih praktis, melihat panel kontrol Kulkas Logika yang sebagian sudah tertutup kristal es. "Ini tombolnya kayak buat ngatur suhu freezer jualan saya dulu, Prof," katanya sambil menunjuk tombol besar bertanda 'Defrost Darurat'. "Biasanya kalau macet, saya pukul dikit pakai sendok es."

Profesor Gunardi dan Mai saling pandang. Pukul pakai sendok? Itu... sangat tidak ilmiah. Tapi mereka kehabisan pilihan.

"Baiklah!" putus Profesor Gunardi. "Mai, arahkan saya ke titik akses inti! Pak Slamet, siapkan... eh... teknik perkusi Anda!"

Dengan panduan Mai yang gemetar membaca diagram teknis dari tablet yang hampir beku, Profesor Gunardi menggunakan sendok peraknya untuk mencongkel panel akses darurat Kulkas Logika. Di dalamnya terlihat jantung mesin yang berdenyut dengan cahaya dingin, dikelilingi kristal santan yang mengancam.

"Sekarang, Pak Slamet!" teriak Profesor.

Pak Slamet, dengan pengalaman bertahun-tahun menghadapi peralatan dapur yang rewel, mengambil ancang-ancang dan mengetuk titik tertentu di inti Kulkas Logika dengan sendok es campur biasa yang selalu dibawanya. Bukan pukulan keras, hanya ketukan mantap dan penuh keyakinan.

Tuk!

Untuk sesaat, tidak terjadi apa-apa. Lalu, dengungan Kulkas Logika berubah nada, menjadi lebih tinggi, hampir seperti... desahan lega? Kristal santan berhenti merambat. Perlahan, sangat perlahan, kristal-kristal itu mulai menyublim, berubah menjadi uap dingin beraroma kelapa yang lembut. Suhu di laboratorium perlahan kembali normal. Kulkas Logika kembali berdengung dengan nada standar sebuah freezer industri yang puas.

Di layar monitor, pesan baru muncul: System Recovery Complete. EsKoding v1.1 compilation successful. Warning: Unforeseen side-effects may occur due to percussive debugging.

Mereka selamat. Pak Basuki pingsan di ambang pintu.

## Hujan Es Campur Lokal

Beberapa hari kemudian, suasana di laboratorium Profesor Gunardi jauh lebih tenang, meskipun sedikit lebih lembap. Kulkas Logika berfungsi normal, meskipun sekarang ada penyok kecil di panel intinya akibat "debugging perkusi" Pak Slamet. EsKoding versi 1.1 berjalan stabil. Bug santan telah diperbaiki.

Namun, ada satu hal aneh.

"Profesor," kata Mai sambil menatap layar besar yang menampilkan peta kota. "Lihat ini."

Peta itu dipenuhi titik-titik merah kecil yang muncul secara acak di seluruh penjuru kota. Setiap titik mewakili laporan tentang kemunculan tiba-tiba semangkuk es campur yang sempurna. Di halte bus, di taman kota, di atap gedung perkantoran, bahkan satu dilaporkan muncul di tengah rapat dewan direksi sebuah bank. Semuanya identik: rasio bahan sempurna, suhu ideal, rasa yang luar biasa nikmat.

"Sepertinya," Profesor Gunardi bergumam, mengelus dagunya sambil memegang sendok perak antiknya. "Kompilasi darurat saat insiden pembekuan itu... ditambah dengan intervensi kinetik tak terduga dari Pak Slamet... tampaknya telah menambahkan fitur baru ke EsKoding."

"Fitur apa?" tanya Mai waspada.

"Setiap kali sebuah program EsKoding—program apa pun, tampaknya—berhasil dijalankan di mana saja di jaringan kita," Profesor menjelaskan sambil menunjuk titik-titik di peta, "Sistem sekarang secara otomatis... yah... mematerialisasikan satu porsi es campur gratis sebagai semacam... reward komputasi?"

Mai menatap horor pada peta yang semakin penuh titik merah. "Jadi... kita baru saja menciptakan mesin pembuat es campur acak skala kota?"

Profesor Gunardi tersenyum lebar. "Bukan sekadar mesin, Mai! Ini adalah Distributed Dessert Delivery Network! Sedikit tidak terduga, memang. Tapi pikirkan potensinya! Kita bisa menyebutnya... Layanan Es Campur Awan!"

Pak Slamet, yang datang untuk mengambil tabletnya (yang sekarang berfungsi normal, meskipun ia bersumpah kadang-kadang mencium bau nangka darinya), hanya bisa menggelengkan kepala. "Saya sih tetap jualan pakai perasaan saja, Prof. Lebih jelas untung ruginya."

Mai menghela napas panjang, menatap peta hujan es campur yang tak terduga itu. Masalah mereka mungkin belum selesai. Malah, sepertinya baru saja dimulai, hanya saja kali ini dengan rasa manis, dingin, dan sedikit membingungkan. Dan entah kenapa, dia punya firasat buruk tentang apa yang akan terjadi jika seseorang mencoba menjalankan DELETE ALL dalam EsKoding.

---

**Illustration:** "A chaotic laboratory scene. In the center, a large, modified industrial freezer labeled 'Kulkas Logika' is partially covered in strange, glowing white coconut-milk crystals that are spreading onto the floor. An eccentric, frazzled professor (Profesor Gunardi) holding an antique silver spoon, and a young, worried programmer (Mai) looking at a flickering monitor, stand before the freezer. Nearby, a bewildered, middle-aged street vendor (Pak Slamet) in an apron is hesitantly tapping a component inside the open freezer panel with a regular ice cream scoop. In the doorway, a panicked bureaucrat (Pak Basuki) in a suit has fainted, dropping a thick folder. The air is visibly cold with condensation."
