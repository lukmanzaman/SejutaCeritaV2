# Algoritma Adonan Getas

## Prologue Penuh Tepung

Di sudut kota yang lebih sering dilupakan daripada diingat oleh dinas kebersihan, berdirilah sebuah bangunan yang tampak seperti hasil persilangan paksa antara toko kue tradisional Jepang dan laboratorium fisika partikel yang kehabisan dana. Di sinilah Profesor Alif Klepon, seorang pria yang antusiasmenya terhadap makanan penutup kenyal hanya bisa disaingi oleh ketidakpeduliannya pada tren mode terkini (dia bersikeras bahwa rompi rajut di atas kemeja batik adalah puncak gaya), sedang merevolusi dunia—atau setidaknya, dunia adonan ketan.

Profesor Klepon baru saja menciptakan KETAN++, sebuah bahasa pemrograman yang dirancang khusus, dan hanya khusus, untuk memanipulasi sifat-sifat kue mochi. Bukan untuk mengatur inventaris toko mochi, bukan untuk mendesain situs web penjual mochi, tetapi untuk secara aktif mengendalikan perilaku molekuler mochi itu sendiri saat masih berupa adonan hingga menjadi produk akhir yang siap santap.

"Lihat ini, Budi!" seru Profesor Klepon kepada asistennya yang tampak gugup, Budi Cilok. Budi adalah seorang pemuda yang melamar pekerjaan sebagai "Asisten Laboratorium Kue" dengan harapan bisa mencicipi banyak sampel gratis, namun malah terjebak dalam pusaran sintaks aneh dan pesan error yang berbunyi seperti keluhan dewa pencernaan.

Di layar monitor tua yang berkedip-kedip, terpampang baris-baris kode KETAN++:
    
    
          VAR kekenyalan_ideal = 0.87; // Skala Klepon-Cilok, 1.0 = Memantul ke Bulan
    VAR rasa_dominan = "PANDAN_SURGAWI";
    VAR suhu_penyajian_optimal = 22.5; // Celcius, jangan tanya kenapa koma lima
    
    FUNCTION atur_tekstur (VAR target_kekenyalan) {
      WHILE (get_kekenyalan_aktual() < target_kekenyalan) {
        APPLY_PijatanLembut(intensity=0.05, duration=2s);
        IF (molecules.complaining > THRESHOLD_REWEL) {
          SING_Lullaby("Nina_Bobo_Versi_Ketan.wav");
          WAIT(5s);
        }
      }
      LOG("Kekenyalan tercapai! Mochi tampak bahagia.");
    }
    
    // Panggil fungsi utama
    BEGIN_MOCHI_TRANSFORMATION {
      SELECT_INGREDIENTS("BERAS_KETAN_CIANJUR_GRADE_AAA+", "GULA_AREN_ASLI_GUNUNG_KIDUL");
      MIX_WITH_LOVE(level=HIGH); // Penting!
      atur_tekstur(kekenyalan_ideal);
      SET_FLAVOR(rasa_dominan);
      RENDER_TO_EDIBLE_FORM(shape="BULAT_SEMPURNA_TAPI_AGAK_PEMALU");
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Ketan++

IGNORE_WHEN_COPYING_END

"Profesor," kata Budi ragu, sambil menggaruk kepalanya yang tidak gatal, kebiasaan yang ia kembangkan sejak mulai bekerja di sini. "Apakah bagian SING_Lullaby itu benar-benar... perlu? Maksud saya, secara teknis?"

"Tentu saja perlu, Budi!" balas Profesor Klepon dengan semangat, matanya berbinar di balik kacamata tebalnya. "Molekul ketan itu sensitif! Mereka butuh perhatian, apresiasi! Kamu pikir kekenyalan sempurna itu muncul begitu saja? Tidak! Itu adalah hasil dialog harmonis antara kode dan karbohidrat!"

Di sudut ruangan, sebuah mesin aneh berdengung pelan. Mesin itu tampak seperti gabungan antara mixer adonan industri, pemutar piringan hitam antik, dan sesuatu yang mungkin Anda temukan di ruang mesin pesawat ruang angkasa rongsokan. Ini adalah "Kompilator Adonan Getas" (KAG) Mark IV, alat yang menerjemahkan kode KETAN++ menjadi instruksi fisik—getaran sonik, perubahan suhu mikro, pijatan mekanis halus—yang diterapkan langsung ke dalam mangkuk adonan mochi yang terletak di jantung mesin. Di sebelah mangkuk itu, terdapat sebuah benda kecil, berkilauan, tampak seperti palu mini perak dengan ukiran spiral rumit di kepalanya. Profesor Klepon menyebutnya "Palu Resonansi", dan ia selalu meletakkannya di sana saat KAG beroperasi, meskipun tidak pernah terlihat menyentuh adonan secara langsung.

"Tapi, Profesor," lanjut Budi, "Kemarin, saat kita coba debug fungsi AVOID_STICKINESS, mochinya malah... yah... mengembangkan semacam kesadaran kolektif dan menolak keluar dari mangkuk. Mereka meneriakkan slogan tentang 'hak-hak adonan'."

"Ah, itu hanya bug minor!" kilah Profesor Klepon sambil melambaikan tangannya. "Iterasi selanjutnya akan memperbaiki masalah kesadaran diri itu. Fokus kita sekarang adalah demo besar besok! Dunia harus melihat keajaiban KETAN++!"

## Persiapan Demo yang Mencurigakan

Keesokan harinya, aula serbaguna Balai Kota yang biasanya digunakan untuk rapat RT atau lomba karaoke tingkat kecamatan, disulap menjadi arena pamer teknologi kuliner. Spanduk besar bertuliskan "KETAN++: Masa Depan Mochi Ada di Tangan Anda (dan Kode Anda!)" tergantung sedikit miring di atas panggung. Para tamu undangan mulai berdatangan: beberapa investor teknologi berwajah masam yang sepertinya lebih tertarik pada potensi valuasi daripada kekenyalan, beberapa food blogger dengan kamera lebih besar dari kepala mereka, dan Ratna Roti, seorang jurnalis investigasi dari majalah "Kuliner & Konspirasi" yang terkenal sinis.

Ratna Roti mendekati Budi yang sedang panik mengatur kabel di belakang panggung. "Jadi," katanya dengan nada datar, sambil menunjuk ke arah KAG Mark IV yang kini tampak lebih mengintimidasi di bawah sorotan lampu panggung, "Mesin itu yang akan membuat mochi 'pintar'?"

"Eh, bukan pintar, Bu," koreksi Budi gugup. "Lebih ke... terkontrol secara presisi. Kekenyalannya, rasanya, bahkan... uh... tingkat keramahannya saat digigit."

"Tingkat keramahan saat digigit?" Ratna mengangkat alis. "Apakah mochi sebelumnya dikenal tidak ramah?"

"Yah, tidak secara aktif, tapi KETAN++ bisa memastikan pengalaman mengunyah yang optimal. Profesor bilang ini tentang 'empati tekstural'," jelas Budi, mengutip frase yang sering didengarnya dari Profesor Klepon. Tiba-tiba, ponsel Budi bergetar. Sebuah pesan masuk dari nomor tak dikenal: Pastikan Palu Resonansi TEPAT di posisi jam 3 relatif terhadap mangkuk adonan. PENTING. -Pengagum Rahasia Tekstur.

Budi mengerutkan kening. Pesan aneh. Ia melirik ke arah KAG. Palu Resonansi perak itu memang ada di tempat biasa, di sebelah mangkuk adonan, tapi posisinya lebih ke arah jam 2. Menganggapnya sebagai instruksi aneh dari Profesor Klepon yang mungkin terlalu sibuk untuk memberitahunya langsung, Budi dengan hati-hati menggeser palu kecil itu ke posisi jam 3. Benda itu terasa dingin dan anehnya berat saat disentuh. Ia tidak tahu bahwa tindakan kecil ini baru saja menyetel sebuah simfoni kekacauan.

Sementara itu, di barisan depan, seorang pria berkacamata hitam (di dalam ruangan) dengan setelan jas terlalu mengkilap tampak menyeringai tipis. Dia adalah Tuan Licin, perwakilan dari KenyalKorpora, konglomerat mochi raksasa yang merasa terancam oleh inovasi Profesor Klepon. Di tangannya, sebuah tablet menampilkan antarmuka yang tampak rumit dengan tombol berlabel "AKTIFKAN PROTOKOL: KEJUTAN KENYAL".

## Momen Kebenaran (atau Kekenyalan)

Profesor Alif Klepon naik ke panggung dengan penuh percaya diri, rompi rajutnya tampak lebih mencolok dari biasanya. "Selamat datang, para visioner kuliner dan pionir teknologi!" sapanya dengan suara menggelegar. "Hari ini, Anda akan menyaksikan sebuah lompatan kuantum dalam seni pembuatan mochi!"

Ia mulai menjelaskan filosofi di balik KETAN++, menggunakan metafora-metafora yang semakin absurd tentang dialog antara silikon dan gluten, tentang algoritma rasa, dan tentang bagaimana IF-THEN-ELSE bisa menentukan tingkat kemanisan yang pas. Para investor tampak bosan, food blogger sibuk memotret sepatu Profesor Klepon, dan Ratna Roti mencatat sesuatu di buku catatannya dengan ekspresi skeptis.

"Dan sekarang," kata Profesor Klepon, mencapai puncak presentasinya, "Mari kita lihat KETAN++ beraksi! Budi, jalankan skrip 'Mahakarya Mochi Mangga'!"

Budi menelan ludah, jemarinya gemetar di atas keyboard laptop yang terhubung ke KAG. Ia mengetik perintah RUN Mahakarya_Mochi_Mangga.ketanpp dan menekan Enter.

Mesin KAG mulai berdengung lebih keras. Lampu-lampu berkedip dalam pola yang aneh. Di dalam mangkuk kaca transparan di jantung mesin, adonan mochi berwarna kuning pucat mulai berputar dan meregang dengan cara yang hampir hipnotis. Di layar besar di belakang Profesor Klepon, baris-baris kode KETAN++ dieksekusi secara real-time.
    
    
          LOG("Memulai proses 'Mahakarya Mochi Mangga'...")
    SET_FLAVOR("MANGGA_HARUM_MANIS_DENGAN_SEDIKIT_MELANKOLIA");
    // Memastikan kekenyalan pas untuk kontemplasi
    FUNCTION atur_kekenyalan_puitis (VAR target_pantulan) {
      VAR pantulan_aktual = get_pantulan_saat_jatuh(from_height=10cm);
      WHILE (pantulan_aktual != target_pantulan) {
        ADJUST_MOLECULAR_TENSION(mode=SUBTLE);
        // Cek intervensi eksternal, mungkin dari palu aneh itu?
        IF (sensor_frekuensi_aneh.detected() && sensor_frekuensi_aneh.source == "PALU_PERAK_MISTERIUS") {
           LOG_ERROR("Anomali terdeteksi! Frekuensi Palu Resonansi tidak sesuai ekspektasi!");
           // Mungkin ini saatnya untuk... improvisasi?
           OVERRIDE_SAFETY_PROTOCOLS(reason="BOSAN_JADI_MOCHI_BIASA");
           INITIATE_SEQUENCE("Tarian_Kenyal_Kosmik"); // Fungsi ini seharusnya tidak ada!
        }
        pantulan_aktual = get_pantulan_saat_jatuh(from_height=10cm);
      }
    }
    
    // Memanggil fungsi dengan target pantulan agak filosofis
    atur_kekenyalan_puitis(target_pantulan=0.618); // Golden Ratio kekenyalan?
    ... // Kode berlanjut
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Ketan++

IGNORE_WHEN_COPYING_END

Tiba-tiba, dengungan KAG berubah menjadi raungan bernada tinggi. Adonan mochi di dalam mangkuk mulai berdenyut dengan cahaya kuning yang intens. Palu Resonansi perak di sebelahnya mulai bergetar hebat, memancarkan dengungan rendah yang hampir tak terdengar.

"Profesor?" panggil Budi cemas. "Ada pesan error aneh... OVERRIDE_SAFETY_PROTOCOLS? Dan... INITIATE_SEQUENCE("Tarian_Kenyal_Kosmik")? Fungsi itu tidak ada dalam dokumentasi!"

Profesor Klepon memucat. "Tidak mungkin! Itu... itu adalah modul eksperimental yang kusembunyikan! Kode untuk... yah, untuk sesuatu yang sedikit lebih ambisius!"

Sebelum Profesor sempat menjelaskan lebih lanjut, adonan mochi di dalam mangkuk itu melesat keluar seperti proyektil kenyal, melayang sejenak di udara, lalu mulai... menari.

## Balada Adonan Berdansa

Bukan menari dalam arti metaforis. Adonan mochi itu benar-benar menari. Ia meregang, memilin, membentuk spiral, melompat-lompat kecil di udara dengan irama yang hanya bisa didengarnya sendiri (atau mungkin irama dengungan Palu Resonansi). Warnanya berubah-ubah dari kuning mangga ke hijau pandan, lalu merah muda stroberi, bahkan sempat menampilkan pola kotak-kotak biru yang membingungkan.

Para penonton ternganga. Para food blogger menjatuhkan kamera mereka. Para investor tampak bingung apakah ini bagian dari rencana atau alasan untuk menarik investasi mereka. Tuan Licin dari KenyalKorpora menyeringai semakin lebar, jarinya melayang di atas tombol "ESKALASI: MODE DISKO KENYAL" di tabletnya.

"Apa... apa yang terjadi?" bisik Ratna Roti kepada Budi, matanya terpaku pada mochi yang sedang melakukan gerakan pirouette di udara.

"Saya... saya tidak tahu!" jawab Budi panik. "Seharusnya hanya mengatur kekenyalan dan rasa!"

Profesor Klepon berlari ke arah KAG, mencoba membatalkan perintah. "Hentikan tariannya! Hentikan! Kode ini tidak stabil!"

Tapi terlambat. Mochi yang menari itu tiba-tiba berhenti, melayang diam sejenak, lalu membelah diri menjadi lusinan mochi kecil berukuran kelereng. Mochi-mochi mini ini kemudian mengatur diri mereka di udara, membentuk formasi yang rumit.

"Oh tidak," gumam Profesor Klepon. "Itu... itu konstanta Pi!"

Benar saja, mochi-mochi mini itu membentuk angka 3.14159... melayang di atas panggung, sebelum kemudian berubah bentuk lagi menjadi rumus E=mc², lalu logo KenyalKorpora (yang ini disambut dengan anggukan puas dari Tuan Licin), dan akhirnya, wajah Profesor Klepon sendiri, lengkap dengan ekspresi kaget dan rompi rajutnya.

"Ini... ini di luar ekspektasi!" seru Profesor Klepon, campuran antara ngeri dan sedikit bangga.

Kemudian, situasi memburuk. Mochi-mochi mini itu mulai mengeluarkan suara. Bukan teriakan hak-hak adonan seperti kemarin, tapi dengungan kolektif yang semakin keras, beresonansi dengan getaran Palu Resonansi perak. Dengungan itu mulai memengaruhi benda-benda lain di ruangan. Gelas-gelas air di meja VIP mulai bergetar. Lampu gantung bergoyang. Gigi palsu salah satu investor mulai bergemeletuk mengikuti irama.

"Palu itu!" teriak Ratna Roti tiba-tiba, menunjuk Palu Resonansi yang kini bersinar redup. "Sejak benda itu digeser, semuanya jadi aneh!"

Budi tersentak. Pesan misterius itu! Pergeseran palu! Dia tanpa sadar telah mengaktifkan... sesuatu.

"Geser kembali palunya!" perintah Profesor Klepon.

Budi merangsek maju, menghindari mochi-mochi mini yang kini terbang acak seperti lebah kenyal. Ia meraih Palu Resonansi yang terasa panas dan bergetar hebat, lalu dengan susah payah menggesernya kembali ke posisi semula, sekitar jam 2 relatif terhadap mangkuk.

Seketika, dengungan berhenti. Mochi-mochi mini itu jatuh ke lantai panggung dengan bunyi 'plop' yang menyedihkan, kehilangan kilaunya dan kembali menjadi gumpalan adonan biasa, meskipun kini tersebar di mana-mana. Keheningan canggung menyelimuti aula.

## Epilog yang Lengket

Di tengah kekacauan—lantai panggung yang lengket, tamu undangan yang terguncang, dan Profesor Klepon yang mencoba menjelaskan fenomena "resonansi kuantum adonan" kepada polisi yang tampak bingung—Ratna Roti mendekati Tuan Licin yang berusaha menyelinap keluar.

"Permisi," kata Ratna, menghalangi jalan Tuan Licin. "Ekspresi Anda tadi saat mochi membentuk logo perusahaan Anda... cukup menarik."

Tuan Licin membetulkan dasinya. "Hanya kebetulan yang... menguntungkan. Jelas teknologi Profesor ini belum matang."

"Atau mungkin," lanjut Ratna, matanya menyipit, "Ada pihak luar yang sengaja memicu 'ketidakmatangan' itu? Seseorang yang tahu tentang modul tersembunyi Profesor dan bagaimana memicunya menggunakan frekuensi tertentu, mungkin melalui... katakanlah... palu resonansi yang dimanipulasi dari jauh?" Ia melirik tablet yang coba disembunyikan Tuan Licin.

Tuan Licin tertawa gugup. "Teori yang sangat... kreatif, Nona Roti. Tapi tidak berdasar. Sekarang permisi, saya ada rapat penting tentang standarisasi global tingkat kekenyalan mochi." Ia bergegas pergi.

Ratna memperhatikan Tuan Licin menghilang, lalu menoleh ke Profesor Klepon yang sedang diinterogasi oleh Budi.

"Profesor," kata Budi, masih sedikit gemetar. "Tentang modul 'Tarian Kenyal Kosmik' itu... dan Palu Resonansi... apa sebenarnya fungsi asli benda itu? Dan mengapa posisi jam 3 memicu kekacauan?"

Profesor Klepon menghela napas panjang, menatap sisa-sisa adonan di lantai. "Palu itu, Budi, bukan sekadar alat. Itu adalah... kunci. Semacam antena untuk frekuensi yang sangat spesifik. Dulu kupikir bisa kugunakan untuk... yah, berkomunikasi. Bukan dengan molekul, tapi sesuatu yang lebih... tua. Sesuatu yang tertidur di dalam struktur fundamental beras ketan."

"Berkomunikasi dengan... beras ketan?" Budi tampak ingin pingsan.

"Posisi jam 3," lanjut Profesor, mengabaikan kepanikan Budi, "Seharusnya menyetel palu ke frekuensi harmonik aman untuk kalibrasi. Tapi sepertinya... seseorang dari luar sana mengirimkan sinyal berbeda melalui frekuensi itu. Sinyal yang membajak protokol daruratku." Ia menatap tajam ke arah pintu tempat Tuan Licin menghilang. "Modul 'Tarian Kenyal Kosmik' itu... itu kode yang kutulis berdasarkan pola aneh yang kutemukan dalam manuskrip kuno tentang upacara panen padi legendaris. Aku tak pernah menyangka itu bisa benar-benar aktif, apalagi dikendalikan."

Ratna Roti mendekat. "Manuskrip kuno? Upacara panen? Profesor, sepertinya cerita KETAN++ ini jauh lebih dalam dari sekadar mochi yang bisa menari."

Profesor Klepon tersenyum tipis, senyum seseorang yang menyadari bahwa masalahnya baru saja berevolusi dari debugging kode menjadi mungkin mencegah kebangkitan entitas berbasis karbohidrat kuno. "Kau tidak tahu setengahnya, Nona Roti. Dunia mochi... jauh lebih kompleks dan misterius dari yang pernah dibayangkan siapa pun."

Di sudut ruangan, tak terlihat oleh siapa pun, sebutir mochi kecil yang terlewat dari pembersihan, berkedip sekali dengan cahaya redup sebelum kembali diam. Pertunjukan mungkin sudah berakhir, tapi algoritma adonan getas baru saja dimulai. Dan di suatu tempat, seseorang masih memegang remote control untuk kekacauan kenyal berikutnya.

---

**Illustration:** "A chaotic scene on a stage. In the center, a bizarre machine resembling a mix of a dough mixer and a spaceship console is malfunctioning. Dozens of small, anthropomorphic mochi balls (some yellow, some green, some pink) are inexplicably dancing and floating in the air, forming mathematical equations and corporate logos. An eccentric professor in a knitted vest over a batik shirt looks horrified. His nervous assistant is trying to adjust a small, ornate silver hammer placed next to the machine. A cynical female journalist is taking notes, while a shady businessman in sunglasses inside the room is smirking and holding a tablet displaying complex controls. The audience looks stunned and confused. Style: detailed, slightly absurd, cartoonish realism with a Douglas Adams vibe."
