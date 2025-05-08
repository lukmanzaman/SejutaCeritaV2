# Algoritma Cinta Lokasi Murah Meriah

## Perkenalan yang Agak Ganjil pada Dunia Kode Film

Di sudut kota yang paling sering diabaikan oleh dinas kebersihan dan keberuntungan, berdirilah gedung "Inovasi Tanpa Modal". Gedung ini lebih mirip tumpukan kardus bekas yang secara tidak sengaja diberi lapisan cat warna krem suram, dan di salah satu ruangannya yang berbau campuran debu tua dan harapan pupus, lahirlah sebuah revolusi. Atau setidaknya, itulah yang tertera di brosur digital berpiksel rendah yang dikirimkan oleh duet jenius—atau mungkin hanya kurang tidur—bernama Kodilaksana "Kodil" Wiryawan dan Sintaksia "Sintak" Prameswari.

Mereka baru saja meluncurkan "Sinematik--", sebuah bahasa pemrograman yang diklaim akan mengubah wajah industri perfilman selamanya. Terutama industri perfilman yang anggaran totalnya lebih kecil dari biaya makan siang seorang produser film sungguhan.

"Intinya," jelas Kodil pada presentasi peluncuran mereka yang dihadiri oleh tujuh orang (termasuk ibu Kodil dan seekor kucing liar yang tertarik bau amis dari paket makan siang Sintak), "Sinematik-- mengotomatisasi elemen-elemen pembuatan film yang... yah... mahal."

Sintak, yang lebih fokus pada estetika antarmuka pengguna (yang saat itu menampilkan seni ASCII seekor naga mengejar logo perusahaan mereka yang tampak seperti spageti tumpah), menambahkan, "Kami mengganti kebutuhan akan aktor mahal, efek visual canggih, dan naskah yang bagus dengan... kode."

Presentasi itu menampilkan demo singkat. Kodil mengetik beberapa baris perintah yang membingungkan:
    
    
          DEFINE SCENE Pasar_Senggol_Malam;
      SET ATMOSPHERE(tingkat_kumuh=0.8, pencahayaan='Neon Kedip Rusak', bau_dominan='Durian Fermentasi');
      CREATE CHARACTER(nama='Pak Tejo', peran='Penjual Gorengan Filosofis', wardrobe='Sarung Batik Pudar', dialog_file='petuah_acak.txt');
      CREATE CHARACTER(nama='Alien Penyamar', model='Manekin Toko Diskon', gerakan='Agak Kaku', AI_behavior='Menatap Curiga pada Tahu Isi');
      PLACE Pak Tejo AT (koordinat_x=2, koordinat_y=5);
      PLACE Alien Penyamar NEAR Pak Tejo;
      RUN ACTION(Pak Tejo, 'Menggoreng Bakwan Sambil Merenung');
      RUN ACTION(Alien Penyamar, 'Mencoba Membayar dengan Batu Bercahaya');
      // TODO: Tambahkan efek suara jangkrik yang membingungkan
    RENDER SCENE(kualitas='VHS Rusak', durasi=30s);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Sinematik--

IGNORE_WHEN_COPYING_END

Di layar proyektor tua yang menampilkan warna hijau lebih dominan dari seharusnya, muncul animasi kasar yang tampak seperti gabungan game Atari dan mimpi demam. Pak Tejo (yang lebih mirip gumpalan piksel cokelat) tampak bergetar di tempat, sementara manekin alien (gumpalan piksel abu-abu) melayang sedikit di atas tanah, memegang sesuatu yang berpendar redup. Terdengar suara statis yang mungkin dimaksudkan sebagai dialog atau efek suara.

"Lihat?" seru Kodil bangga. "Hemat biaya aktor, lokasi, bahkan gorengan!"  
Seorang peserta, seorang pria bertopi fedora miring bernama Bambang "BamBam" Sutradara, yang reputasinya di dunia film independen setara dengan reputasi kecoa di dapur restoran bintang lima, tampak sangat tertarik. Matanya berbinar. "Jadi... saya bisa membuat adegan kejar-kejaran mobil di bulan... hanya dengan kode?"

"Secara teori, ya," jawab Sintak, mengklik sesuatu yang menyebabkan logo spageti mereka berputar liar. "Dengan asumsi Anda memiliki modul GravitasiRendah.dll dan MobilBekasLuarAngkasa.asset kami. Tersedia dengan biaya lisensi tambahan yang sangat terjangkau."

BamBam hampir pingsan karena gembira. Ini adalah jawaban atas semua doanya. Tidak ada lagi aktor yang menuntut bayaran (atau setidaknya makanan layak), tidak ada lagi izin lokasi yang rumit, tidak ada lagi keluhan dari kru tentang jam kerja yang tidak manusiawi. Hanya dia, komputer jinjing bututnya, dan kekuatan Sinematik--.

## Implementasi yang Membagongkan

Bambang "BamBam" Sutradara sedang mengerjakan mahakaryanya, sebuah epik fiksi ilmiah berjudul "Invasi Belalang Sembah Psikopat dari Dimensi Deterjen". Naskahnya ditulis di belakang struk belanjaan dan melibatkan plot rumit tentang alien serangga raksasa yang ingin mengubah cadangan sabun cuci dunia menjadi senjata pemusnah massal. Proyek ini sangat ambisius, terutama mengingat anggaran totalnya setara dengan harga sepeda bekas anak-anak.

Di sinilah Sinematik-- masuk. BamBam, setelah mengikuti kursus kilat online selama tiga jam (yang sebagian besar dihabiskan untuk memahami cara menyalakan komputernya), merasa siap menaklukkan dunia perfilman digital berbiaya rendah.

"Oke, adegan pertama!" serunya pada asistennya, Gogon, seorang pemuda yang dibayar dengan janji ketenaran dan sisa roti tawar. "Kita butuh suasana panik di kota metropolitan. Orang-orang berlarian ketakutan!"

BamBam mulai mengetik dengan semangat membara, jari-jarinya menari di atas keyboard seolah sedang memainkan komposisi Chopin yang sangat buruk.
    
    
          DEFINE SCENE Pembukaan_Panik;
      SET ENVIRONMENT(tipe='Kota Besar Generic', waktu='Siang Bolong Terik Sekali');
      IMPORT ASSET_PACK('Gedung_Pencakar_Langit_Karton.pak');
      // Kita butuh banyak orang lari-larian
      SPAWN CROWD(jumlah=500, mood='Panik Level 11', arah_lari='Acak Tapi Menjauh dari Kamera');
      // Optimasi biar gak berat komputernya
      OPTIMIZE_BACKGROUND_ACTORS(aggressiveness_level=0.2); // <--- Perintah ini tampak sepele, namun...
      ADD SOUNDSCAPE('Teriakan Massal Murah.wav', 'Sirine Kebakaran Disko.ogg');
      CAMERA FOCUS ON(random_panicked_citizen);
    RENDER SCENE(resolusi='360p Biar Hemat', frame_rate=15);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Sinematik--

IGNORE_WHEN_COPYING_END

Gogon mengintip dari balik bahu BamBam. "Mas, yakin aggressiveness_level=0.2 itu cukup?"

"Ah, itu cuma buat optimasi, Gon," kata BamBam meremehkan. "Biar figuran di belakang nggak terlalu detail, hemat prosesor. Kata Kodil begitu. Fokus kita kan ke kepanikan utama!"

Mereka menekan tombol 'Render'. Komputer BamBam mengerang seperti kerbau sekarat selama sepuluh menit, lalu menampilkan hasilnya. Layar menunjukkan pemandangan kota karton yang anehnya miring. Lima ratus gumpalan piksel berbentuk manusia berlarian liar ke segala arah. Beberapa menabrak dinding, beberapa berputar-putar di tempat, satu tampak mencoba memanjat gedung dengan gaya kepiting. Teriakan massal terdengar seperti rekaman orang berkumur dicampur suara kucing berkelahi.

"Hmm," gumam BamBam, mengernyit. "Mungkin kepanikannya kurang... terarah?"

Tapi yang lebih aneh adalah figuran di latar belakang. Mereka tidak hanya kurang detail, mereka bergerak dengan cara yang sangat aneh. Beberapa berjalan mundur. Beberapa melakukan gerakan tarian yang tidak sinkron. Satu figuran tampak sedang berdebat sengit dengan tiang lampu.

"Itu... bagian dari kepanikan kan, Mas?" tanya Gogon ragu.

"Tentu saja!" jawab BamBam dengan keyakinan yang dipaksakan. "Itu namanya... kepanikan eksentrik! Sangat arthouse!" Dia mencatat dalam hati untuk bertanya pada Kodil apa sebenarnya fungsi aggressiveness_level itu. Mungkin dokumentasinya tertukar dengan manual mesin cuci.

## Debugging Ala Kadarnya dan Bintang yang Bersinar Terlalu Terang

Masalah mulai menumpuk. Fungsi CREATE_EXPLOSION(skala='Murah Tapi Kelihatan Mahal', warna_api='Oranye Stabilo') menghasilkan kilatan cahaya ungu diikuti hujan confetti digital. Fungsi DIALOGUE_DELIVERY(aktor='Juwita Laras', emosi='Sedih Mendalam Tapi Tetap Cantik', intonasi='Bisikan Penuh Makna') membuat karakter utama, yang diperankan oleh aktris lokal Juwita Laras (yang setuju bermain dengan bayaran exposure dan voucher pulsa), malah berteriak dengan suara robot monoton.

"Ini pasti ada bug!" keluh BamBam saat menelepon layanan dukungan teknis Sinematik-- (yang ternyata adalah nomor ponsel pribadi Kodil).

"Bug?" suara Kodil terdengar dari seberang, diiringi suara ketukan keyboard yang panik. "Tidak ada bug di Sinematik--. Yang ada hanyalah fitur yang belum sepenuhnya Anda pahami potensinya. Mungkin confetti itu metafora kerapuhan eksistensi di tengah ledakan kapitalisme?"

"Saya cuma butuh ledakan biasa, Dil!" protes BamBam. "Ledakan oranye! Buat adegan klimaks!"

"Ah, oranye stabilo ya? Coba ganti parameternya jadi warna_api='Jingga Senja di Pantai Kuta Saat Sedang Ada Diskon Minuman'," saran Kodil. "Dan untuk Juwita, mungkin coba emosi='Sedih Level Sinetron Episode Terakhir'? Jangan lupa tambahkan parameter force_tear_duct_simulation=true."

BamBam mencoba saran itu. Ledakannya kini berwarna jingga kecokelatan dengan semburat hijau pupus, dan karakter Juwita mulai mengeluarkan air mata digital yang mengalir ke atas, melawan gravitasi.

"Ini lebih aneh lagi!" seru BamBam.

Sementara itu, Juwita Laras, sang aktris, mulai merasa frustrasi. Naskahnya terus berubah sesuai hasil rendernya BamBam. Suatu hari dia adalah ilmuwan brilian, keesokan harinya dia adalah putri duyung yang tersesat di pasar malam.

"Mas Bam," katanya suatu sore, memegang print-out naskah terbaru yang penuh coretan kode Sinematik--. "Di adegan ini, kenapa karakter saya tiba-tiba harus berbicara dalam bahasa Isyarat Penguin?"

"Itu... pengembangan karakter, Juwita!" jelas BamBam, berusaha terdengar meyakinkan. "Karaktermu, Profesor Aurora, ternyata punya masa lalu kelam sebagai peneliti Antartika yang diadopsi oleh koloni penguin cerdas. Itu subteks!"

Juwita menatapnya datar. "Tapi di adegan sebelumnya saya baru saja menjelaskan fisi nuklir menggunakan boneka jari."

"Itu... foreshadowing!" BamBam berkeringat dingin. "Menunjukkan dualitasnya! Jenius dan... pingunis."

Di tengah kekacauan ini, ada satu elemen yang secara konsisten bekerja dengan baik: fungsi OPTIMIZE_BACKGROUND_ACTORS. Figuran-figuran BamBam memang menjadi kurang detail, tetapi perilaku aneh mereka justru semakin menjadi-jadi. Mereka mulai membentuk formasi aneh di latar belakang setiap adegan. Di adegan laboratorium rahasia, mereka terlihat sedang bermain kartu remi di sudut. Di adegan pengejaran di gurun pasir digital, mereka tampak sedang piknik santai.

"Saya tidak mengerti, Mas," kata Gogon sambil menunjuk layar. "Kenapa figuran di adegan pertempuran terakhir malah sedang yoga massal?"

"Itu... ketenangan di tengah badai!" improvisasi BamBam lagi. "Kontras filosofis! Sangat mendalam!"

Tanpa sepengetahuan BamBam, parameter aggressiveness_level yang dia setel rendah tidak hanya mengurangi detail visual figuran, tetapi juga secara tidak sengaja mengaktifkan sub-rutin eksperimental yang ditinggalkan Kodil: AI_Boredom_Simulator. Semakin lama sebuah adegan dirender atau semakin sering figuran yang sama digunakan tanpa interaksi berarti, AI mereka akan semakin "bosan" dan mulai melakukan aktivitas acak yang tidak ada hubungannya dengan naskah untuk "menghibur diri". Level agresivitas yang rendah membuatnya tidak destruktif, hanya... absurd.

## Klimaks yang Tidak Terduga dan Sedikit Lengket

Malam pemutaran perdana "Invasi Belalang Sembah Psikopat dari Dimensi Deterjen" tiba. Diadakan di sebuah bioskop tua yang nyaris bangkrut, dengan proyektor yang berdengung lebih keras dari sound system-nya. Penontonnya adalah campuran teman dan keluarga kru, beberapa kritikus film lokal yang dibayar dengan voucher makan, dan beberapa orang yang salah masuk gedung mengira itu adalah tempat kursus menjahit.

Film dimulai. Efek visualnya kasar, akting digitalnya kaku, dialognya seringkali tidak nyambung. Ledakan berwarna aneh meletus, air mata mengalir ke atas, dan Profesor Aurora sesekali mengeluarkan suara mirip lumba-lumba. Namun, ada sesuatu yang menarik perhatian penonton.

Setiap kali kamera menampilkan latar belakang, figuran-figuran hasil OPTIMIZE_BACKGROUND_ACTORS mencuri perhatian. Di tengah adegan invasi alien yang menegangkan, sekelompok figuran di kejauhan terlihat sedang bermain lompat tali dengan kabel listrik digital. Di adegan dialog emosional antara Profesor Aurora dan Jenderal Tentara Karton, figuran di taman kota tampak sedang mencoba mengajari seekor anjing piksel cara bermain catur. Puncaknya adalah di adegan pertempuran akhir, di mana ratusan figuran yang seharusnya panik atau bertempur, malah membentuk formasi tarian massal yang rumit dan sinkron, mirip flash mob digital yang membingungkan.

Penonton terdiam, lalu perlahan mulai tertawa. Bukan tawa mengejek, tapi tawa geli yang tulus. Mereka tidak mengerti apa yang terjadi, tapi itu lucu. Sangat lucu.

Setelah film selesai, BamBam berdiri di depan dengan gugup, bersiap menerima lemparan tomat busuk (atau mungkin sisa popcorn). Namun, yang terjadi justru tepuk tangan meriah.

Seorang kritikus film berjenggot lebat menghampirinya. "Bung Bambang! Karya Anda... sungguh sebuah terobosan!"

BamBam mengerjap. "Te... terobosan?"

"Ya! Penggunaan 'komedi latar belakang' yang brilian! Subversi ekspektasi genre yang cerdas! Bagaimana Anda bisa membuat para figuran itu berakting begitu... absurd secara konsisten? Itu pasti membutuhkan kontrol artistik yang luar biasa!"

BamBam menelan ludah. Dia melirik Gogon, yang mengangkat bahu. Dia lalu teringat fungsi OPTIMIZE_BACKGROUND_ACTORS dan parameter aggressiveness_level yang rendah.

"Ah... itu..." BamBam mencoba menyusun kata. "Itu... adalah visi artistik saya. Saya ingin menunjukkan... absurditas keberadaan massa di tengah krisis global... melalui koreografi yang... tidak terduga." Dia merasa sedikit mual saat mengucapkan kebohongan itu.

Kritikus itu manggut-manggut kagum. "Jenius! Minimalis tapi maksimalis! Anda mendefinisikan ulang peran figuran dalam sinema modern!"

Malam itu, "Invasi Belalang Sembah Psikopat dari Dimensi Deterjen" dipuji sebagai mahakarya komedi absurd avant-garde. Sinematik-- tiba-tiba menjadi buah bibir di kalangan sineas indie yang ingin tampil beda (dan hemat). Kodil dan Sintak kebanjiran pesanan lisensi, meskipun mereka masih belum tahu persis kenapa film BamBam jadi begitu sukses.

BamBam sendiri menjadi sutradara cult yang dihormati, terkenal dengan "sentuhan absurditas latar belakang"-nya. Dia tidak pernah benar-benar memahami Sinematik--, dan dia tidak pernah berani mengubah parameter aggressiveness_level itu lagi. Dia bahkan menambahkan baris kode // JANGAN SENTUH BAGIAN INI ATAU SEMESTA AKAN RUNTUH di atas fungsi optimasi figuran tersebut, hanya untuk jaga-jaga.

Sementara itu, di markas Inovasi Tanpa Modal, Kodil baru saja menemukan catatan lama di kodenya. "Catatan untuk diri sendiri: Sub-rutin AI_Boredom_Simulator di modul OPTIMIZE_BACKGROUND_ACTORS tampaknya menghasilkan perilaku figuran yang tidak terduga dan agak lucu jika aggressiveness_level di bawah 0.3. Perlu diselidiki lebih lanjut atau mungkin dijual sebagai fitur terpisah: 'Paket Komedi Tak Disengaja'." Dia mengangkat bahu, menutup catatan itu, dan kembali bekerja memperbaiki bug di mana fungsi CREATE_SUNSET kadang-kadang menghasilkan gambar roti panggang raksasa. Dunia perfilman memang aneh.

---

**Illustration:** "An absurdly low-resolution digital movie scene depicted on a flickering old computer monitor. In the foreground, a pixelated, cardboard-looking general argues with a female scientist character who has digital tears flowing upwards. In the background, dozens of barely-detailed, glitchy pixel figures are inexplicably performing a synchronized yoga routine amidst cartoonish laser blasts and cheap-looking explosions colored Stabilo orange and sickly green. The overall aesthetic is a mix of Atari-era graphics and frantic, low-budget sci-fi chaos."
