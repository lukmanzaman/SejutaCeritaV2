# Kasus Kusut Kode Pembersih Papan

Di sudut sebuah gedung perkantoran yang warnanya lebih mirip puding karamel yang dibiarkan terlalu lama di bawah sinar matahari tropis, terdapat Departemen Inovasi Alat Tulis Minor (DIATM). Departemen ini, yang sering dianggap sebagai lelucon administratif atau tempat pembuangan bagi mereka yang karirnya mandek secepat lem super kering, sebenarnya adalah rumah bagi beberapa pemikiran paling... tidak biasa di perusahaan. Salah satunya adalah Raden Mas Algorhythm van der Smudge.

Raden Mas, seorang pria yang kacamatanya selalu sedikit miring dan dasinya tampak berdebat sengit dengan kemejanya, bukanlah programmer biasa. Spesialisasinya bukan kecerdasan buatan yang akan menaklukkan dunia atau algoritma perdagangan yang bisa memprediksi harga saham dengan akurasi menakutkan. Tidak, Raden Mas memiliki panggilan yang lebih tinggi, lebih... berserat. Dia adalah pencipta FELT++ (Fibrous Erasing Language Technology, plus plus karena, terus terang, kedengarannya lebih mengesankan di laporan anggaran). Bahasa pemrograman pertama di dunia yang dirancang khusus untuk satu tujuan mulia: mengendalikan penghapus papan tulis.

"Ini bukan sekadar penghapus, Ibu Jenggot," jelas Raden Mas suatu Selasa pagi yang lembap, sambil memegang prototipe terbarunya, sebuah balok felt abu-abu yang terhubung ke serangkaian kabel kusut dan sebuah Raspberry Pi yang tampak gugup. "Ini adalah... agen pemurnian konseptual."

Ibu Jenggot, Kepala Departemen Kebersihan Metafisik (sub-divisi dari DIATM yang keberadaannya terus-menerus dipertanyakan dalam rapat dewan), menyipitkan matanya. Namanya sebenarnya bukan Ibu Jenggot, tapi sebuah insiden malang melibatkan lem super, kostum Sinterklas palsu, dan rapat penting telah menempelkan julukan itu padanya lebih erat daripada label peringatan pada bahan kimia industri. Rambut di dagunya memang tidak ada, tapi tatapannya bisa membuat beton merasa minder.

"Agen pemurnian konseptual, Raden?" tanyanya, suaranya kering seperti roti panggang yang terlupakan. "Terakhir kali Anda mendemonstrasikan 'agen' Anda ini, dia menghapus rencana anggaran triwulanan dari papan tulis saat saya sedang mempresentasikannya. Dan entah bagaimana menggantinya dengan gambar bebek mengenakan topi bowler."

Raden Mas tersipu. "Ah, itu... itu bug minor dalam modul interpretasi artistik v0.2 Alpha. Saya jamin, Erasmo—itu nama prototipenya—sekarang jauh lebih stabil. FELT++ versi 1.5 'Lap Bersih' memiliki protokol keamanan berlapis."

Erasmo, sang penghapus cerdas, bergetar sedikit di tangan Raden Mas, seolah merasakan tekanan.

"Baiklah, Raden," kata Ibu Jenggot, mencondongkan tubuh ke depan. Meja kerjanya, sebuah artefak baja peninggalan era Perang Dingin, memiliki noda kopi legendaris di sudut kanannya. Noda itu sudah ada di sana begitu lama sehingga beberapa karyawan baru mengira itu adalah bagian dari desain asli meja. "Saya beri Anda satu kesempatan lagi. Konferensi Internasional Alat Tulis Cerdas (KIAS) dua minggu lagi. Jika Erasmo tidak bisa melakukan sesuatu yang... yah, cerdas dan tidak memalukan di sana, dana Anda akan saya alihkan ke proyek spons cuci piring berbicara itu. Setidaknya spons itu bisa mengingatkan saya kapan harus membeli susu."

Raden Mas menelan ludah. Ancaman dialihkan ke proyek spons berbicara, yang dipimpin oleh rival abadinya, Dr. Anastasia Klip, adalah pukulan telak. "Siap, laksanakan, Ibu Jenggot! Erasmo akan membuat dunia alat tulis terpukau!"

## Debugging Eksistensial dan Spageti Sabotase

Kembali di labnya—sebuah ruangan yang lebih mirip sarang burung dara raksasa yang memiliki ketertarikan pada komponen elektronik dan debu kapur—Raden Mas mulai bekerja. Pemrograman di FELT++ bukanlah tugas sepele. Sintaksnya intuitif hanya bagi mereka yang pernah menghabiskan masa kecilnya berdebat dengan dinding tentang cara terbaik menghilangkan noda krayon.
    
    
          // Inisialisasi Penghapus Cerdas Erasmo v1.5
    INITIATE Erasmo WITH personality_quirk = slightly_melancholic;
    
    // Fungsi Utama Penghapusan
    FUNCTION wipe_surface(target_area, intensity, pattern, emotional_context) {
      VALIDATE target_area EXISTS; // Hindari menghapus kekosongan
      IF board.smudge_type == "stubborn_chalk_ghost" THEN {
        SET intensity = HIGH;
        SET pattern = CIRCULAR_MOTION_OF_DOOM;
        APOLOGIZE(level=moderate) TO board FOR the necessary force;
      } ELSE IF board.content == "monday_meeting_reminder" THEN {
        // TODO: Implementasi penghapusan konsep (Fitur v2.0 'Nihilisme Praktis')
        // Sementara: Hapus dengan penyesalan mendalam
        SET intensity = LOW;
        SET pattern = SLOW_DIAGONAL_SWEEP_OF_RESIGNATION;
        EMIT(sound="soft_sigh.wav");
      } ELSE {
        // Penghapusan standar
        SET intensity = MEDIUM;
        SET pattern = ZIGZAG_OF_EFFICIENCY;
      }
      PERFORM_WIPE(target_area, intensity, pattern);
      SELF_CLEAN(duration=5_seconds, method=vigorous_shake);
      RETURN status="mostly_clean";
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Felt++

IGNORE_WHEN_COPYING_END

Raden Mas bergumam pada dirinya sendiri, mengetik dengan kecepatan panik. "Perintah APOLOGIZE harusnya bisa mencegah insiden bebek tempo hari... mungkin perlu parameter sincerity_level?"

Tantangan terbesarnya adalah serat. Raden Mas sangat yakin bahwa kunci kesuksesan Erasmo terletak pada jenis serat yang digunakannya. Dia telah menghabiskan sebagian besar anggaran risetnya untuk mengimpor sejumlah kecil serat "Ambrosia-7", sebuah polimer sintetik ultra-langka yang dikabarkan ditenun oleh biarawan robot di bulan Titan. Serat ini, menurut brosur penjualnya (yang ditulis dalam bahasa yang tampak seperti campuran antara Swahili dan kode biner), memiliki kemampuan unik untuk berinteraksi dengan "lapisan semi-fisik dari informasi residual". Dengan kata lain, Raden Mas berharap serat ini bisa menghapus tidak hanya tulisan, tapi juga 'hantu' tulisan yang kadang tertinggal. Dan mungkin, hanya mungkin, konsep abstrak yang mengganggu seperti hari Senin. Ini adalah obsesinya, detail kecil yang dia yakini akan membuat perbedaan besar.

Di tengah kesibukannya, pintu labnya berdesir terbuka. Dr. Anastasia Klip masuk, senyumnya setajam sudut penjepit kertas yang baru. Dia memegang sebuah prototipe penjepit kertas cerdas, "Klippy 3000".

"Ah, Raden Mas sayang," sapanya, suaranya semanis sirup jagung fruktosa tinggi. "Masih bermain dengan kain pel berteknologi tinggi? Kudengar presentasimu terakhir... cukup menghapus harapan karirmu?"

Raden Mas mendengus. "Penghapus ini akan merevolusi KIAS, Anastasia. Tidak seperti penjepit kertasmumu yang, paling banter, bisa mengingatkan orang bahwa mereka kehabisan kertas."

"Oh, Klippy 3000 jauh lebih dari itu," balas Dr. Klip, matanya berbinar licik. "Dia bisa menganalisis tulisan tangan untuk mendeteksi tingkat stres, menyortir dokumen berdasarkan urgensi implisit, dan bahkan mengeluarkan suara 'jepret' yang memuaskan secara psikologis. Kami sedang mengerjakan fitur untuk menjepit jari orang yang mengambil penjepit kertasmumu tanpa izin."

Mereka bertukar beberapa sindiran lagi, masing-masing lebih pasif-agresif dari yang sebelumnya. Setelah Dr. Klip pergi, Raden Mas melihat sekeliling labnya dengan curiga. Dia selalu merasa Anastasia akan melakukan apa saja untuk melihat proyek FELT++ gagal. Dia memeriksa kabel serat optik yang menghubungkan Erasmo ke komputernya. Tampak sedikit... kenyal? Ah, mungkin hanya perasaannya saja. Dia terlalu stres.

Beberapa hari kemudian, saat melakukan tes penghapusan intensif pada rumus relativitas umum Einstein (yang dia salin dengan susah payah dari Wikipedia), Erasmo tiba-tiba berhenti dan mulai mengeluarkan suara dengungan rendah. Layar diagnostik Raden Mas menunjukkan lonjakan aneh pada input sensor serat.

"Apa ini?" gumamnya. Dia memeriksa Erasmo. Di sela-sela serat Ambrosia-7 yang berharga, terselip seutas... spageti? Spageti dingin yang sudah agak keras.

"ANASTASIA!" raung Raden Mas. Sabotase! Jelas ini ulah Dr. Klip. Untungnya, dia bisa dengan mudah melepaskan pasta itu. Dia semakin bertekad untuk sukses di KIAS, kalau perlu hanya untuk melihat ekspresi masam di wajah rivalnya itu. Dia tidak menyadari bahwa spageti itu, meskipun merupakan tindakan sabotase yang jelas, bukanlah penyebab sebenarnya dari perilaku aneh Erasmo yang akan datang. Itu hanyalah gangguan kecil, umpan palsu dalam drama alat tulis yang semakin absurd ini.

Sementara itu, di sudut lab, sekotak kapur tulis berwarna tampak berkumpul dalam formasi defensif. Salah satu kapur biru berbisik kepada kapur kuning, "Kau dengar? Dia ingin menghapus 'konsep'. Apa selanjutnya? 'Warna'? Aku tidak ingin menjadi transparan!"

## Puncak Pertunjukan Perkakas Pintar

Konferensi Internasional Alat Tulis Cerdas (KIAS) diadakan di aula serbaguna sebuah hotel yang interiornya tampak didesain oleh seseorang yang sangat menyukai warna beige dan pola geometris yang membingungkan. Udara dipenuhi dengungan antusiasme yang diredam dan aroma samar kertas baru serta disinfektan industri. Di panggung utama, sorotan lampu menimpa podium yang tampak gugup. Di sudut kanan podium itu, terlihat jelas noda kopi legendaris yang telah menjadi maskot tidak resmi KIAS selama bertahun-tahun.

Raden Mas berdiri di belakang podium, mencoba merapikan dasinya yang sepertinya punya agenda sendiri. Erasmo diletakkan dengan hati-hati di atas meja kecil di sebelahnya, kabelnya terhubung rapi (kali ini tanpa spageti) ke laptop presentasi. Di barisan depan, Ibu Jenggot duduk tegak, ekspresinya campuran antara harapan tipis dan persiapan untuk mengevakuasi diri. Beberapa kursi darinya, Dr. Anastasia Klip duduk dengan senyum puas, seolah sudah tahu akhir cerita ini.

"Selamat datang, para inovator, penggemar alat tulis, dan... orang-orang yang tersesat mencari toilet!" Raden Mas memulai, suaranya sedikit bergetar. "Hari ini, saya mempersembahkan masa depan kebersihan papan tulis. Masa depan... adalah FELT++!"

Dia melanjutkan dengan penjelasan teknis yang melibatkan banyak akronim yang terdengar penting dan grafik yang menampilkan gelombang sinus berwarna cerah. Penonton, yang sebagian besar terdiri dari insinyur penjepit kertas, desainer pulpen ergonomis, dan beberapa filsuf stapler, mengangguk sopan, meskipun beberapa jelas sedang memeriksa email di bawah meja.

"Tapi cukup teorinya!" seru Raden Mas. "Mari kita lihat Erasmo beraksi!"

Dia mengetik perintah pada laptopnya. Di papan tulis digital besar di belakangnya, muncul persamaan diferensial parsial yang sangat rumit, tampak seperti coretan marah seekor laba-laba yang mabuk tinta.

"ERASMO, WIPE(target='persamaan_mimpi_buruk', intensity=surgical, pattern=elegant_sweep)," perintah Raden Mas.

Erasmo meluncur mulus di atas meja, lalu dengan presisi menakjubkan, mulai menghapus persamaan itu dari layar. Gerakannya halus, efisien, nyaris baletis. Dalam hitungan detik, papan tulis kembali bersih sempurna. Terdengar gumaman kagum dari penonton. Bahkan Ibu Jenggot tampak sedikit terkesan. Dr. Klip sedikit mengernyit.

"Luar biasa!" kata Raden Mas, mulai merasa percaya diri. "Tapi Erasmo bisa lebih dari sekadar menghapus tulisan. Dia bisa... berinteraksi dengan konsep!"

Di sinilah segalanya mulai berjalan ke selatan, atau mungkin lebih tepatnya, ke dimensi tetangga yang sedikit aneh.

"Sekarang, permintaan yang lebih menantang," ujar Raden Mas, seringai lebar di wajahnya. Dia mengetik perintah baru, yang paling ambisius. "ERASMO, TARGET_CONCEPT(name='Rapat Hari Senin Pagi', scope=immediate_vicinity, severity=maximum_annoyance). EXECUTE WIPE(intensity=definitive, pattern=obliteration_vortex, emotional_context=pure_liberation)!"

Keheningan menyelimuti aula. Erasmo bergetar hebat. Lampu di atas panggung mulai berkedip-kedip tak menentu. Papan tulis digital mengeluarkan suara dengungan bernada rendah yang mengganggu.

"Eh... Raden?" suara Ibu Jenggot terdengar tegang.

Erasmo mulai bergerak lagi, tapi kali ini gerakannya tidak menentu, liar. Ia tidak hanya menghapus area target di papan tulis, tapi seolah mencoba mengikis permukaan digital itu sendiri. Piksel-piksel mulai berputar membentuk pusaran aneh. Lalu, hal-hal aneh mulai terjadi. Logo sponsor KIAS di sudut layar mulai memudar, seolah dilupakan oleh alam semesta. Jadwal makan siang yang ditampilkan di layar samping tiba-tiba kosong. Seseorang di barisan belakang berteriak bahwa arlojinya berjalan mundur.

"Astaga!" pekik Raden Mas, panik. "Bukan ini yang seharusnya terjadi! ABORT! ABORT!"

Tapi Erasmo tidak merespons. Ia meluncur tak terkendali di atas meja, lalu—dalam sebuah gerakan yang tampaknya acak—ia meluncur dari meja dan mendarat tepat di atas podium. Dalam lintasannya, sisi berserat Ambrosia-7 miliknya secara tidak sengaja menggesek noda kopi legendaris yang telah menghiasi podium itu selama bertahun-tahun.

Dan noda itu... lenyap.

Bukan memudar. Bukan tersamarkan. Lenyap. Seolah-olah kopi itu tidak pernah tumpah, seolah-olah fisika dasar tentang noda permanen pada laminasi murahan hanyalah saran, bukan aturan.

## Kesimpulan yang Agak Bersih

Seluruh aula terdiam. Kekacauan konsep terhenti. Lampu berhenti berkedip. Satu-satunya suara adalah dengungan lembut dari proyektor dan napas kolektif yang tertahan. Semua mata tertuju pada sudut podium yang kini bersih tanpa cela.

Seorang pria tua di barisan depan, yang kemudian diketahui sebagai kurator Museum Noda Terkenal Sedunia, berdiri dan mulai bertepuk tangan perlahan. Lalu yang lain ikut bergabung. Dalam beberapa saat, seluruh aula bergemuruh dengan tepuk tangan meriah.

Ibu Jenggot menatap podium, lalu ke Raden Mas, lalu kembali ke podium. Ekspresinya perlahan berubah dari panik menjadi kebingungan, lalu menjadi sesuatu yang mirip... kebanggaan?

"Raden Mas," katanya, suaranya penuh kekaguman yang tak terduga. "Anda... Anda berhasil! Anda menghapusnya!"

Raden Mas mengerjap. "Tapi... tapi konsep hari Senin..."

"Siapa peduli hari Senin!" seru seorang delegasi dari Asosiasi Pembuat Tinta Permanen dengan putus asa. "Anda menghapus Noda Kopi Konferensi! Ini... ini keajaiban!"

Dr. Anastasia Klip tampak sangat kesal. Rencana sabotasenya (spageti itu memang hanya menyebabkan Erasmo perlu di-boot ulang sekali pagi itu) jelas tidak ada hubungannya dengan hasil akhir yang aneh ini. Penghapus sialan itu telah gagal secara spektakuler, namun entah bagaimana berhasil secara tidak sengaja.

Ternyata, serat Ambrosia-7 yang langka itu (detail kecil yang begitu dipuja Raden Mas) memang memiliki properti kuantum aneh. Meskipun gagal memahami atau menghapus konsep abstrak seperti 'hari Senin', interaksinya dengan struktur molekuler unik dari kafein yang teroksidasi dalam noda kopi tua itu menciptakan efek 'pembatalan noda lokal'. Itu adalah fitur yang sama sekali tidak terdokumentasi dan tidak disengaja, hasil dari bug dalam algoritma penghapusan agresif yang dipicu oleh perintah 'obliteration_vortex'.

Raden Mas van der Smudge, meskipun benar-benar bingung mengapa dia dipuji, mendapati dirinya dielu-elukan sebagai pahlawan alat tulis. FELT++ mungkin gagal dalam misi utamanya, tapi ia telah memecahkan masalah yang jauh lebih konkret dan, bagi komunitas KIAS, jauh lebih penting. Dana risetnya aman, bahkan ditingkatkan. Ibu Jenggot memberinya bonus dan meja kerja baru (yang bebas noda, untuk saat ini).

Malam itu, kembali di labnya yang sunyi, Raden Mas menatap Erasmo yang kini terdiam di meja kerjanya. Dia masih belum sepenuhnya mengerti apa yang terjadi. Apakah ini keberhasilan? Kegagalan yang beruntung? Apakah serat Ambrosia-7 benar-benar ajaib, atau hanya kebetulan fisika yang aneh?

Saat dia hendak mematikan lampu, matanya menangkap sesuatu di papan tulis kecil di sudut lab, tempat dia biasa mencoret-coret ide. Ada tulisan baru di sana, ditulis dengan gaya kapur yang rapi namun tegas, yang jelas bukan tulisan tangannya:

"Memo Internal Papan Tulis: Rapat evaluasi kinerja hari Senin depan dibatalkan hingga pemberitahuan lebih lanjut. Harap fokus pada penghapusan sisa-sisa paradigma lama. Tertanda, Manajemen."

Raden Mas menatap tulisan itu, lalu pada Erasmo yang diam. Senyum tipis dan bingung tersungging di bibirnya. Mungkin, hanya mungkin, Erasmo telah berhasil sedikit. Atau mungkin, hanya mungkin, dia tidak sendirian di lab ini selama ini. Ambigu, seperti noda yang baru saja dihapus, jawabannya menggantung di udara, berbau samar kapur dan kemungkinan yang tidak terbatas.

---

**Illustration:** "An absurdly complex flowchart titled 'FELT++ Logic for Monday Obliteration' is displayed on a flickering digital whiteboard. In front of it, a panicked programmer in a crooked tie (Raden Mas Algorhythm van der Smudge) frantically types on a laptop connected by messy wires to a sentient-looking felt whiteboard eraser (Erasmo). The eraser, glowing slightly, is attempting to 'wipe' a calendar icon showing 'Monday Meeting' off the digital screen, causing pixels to swirl into a vortex and nearby objects (like a coffee mug and a stapler) to look distorted and faded. In the background, a woman with an expression of administrative horror (Ibu Jenggot) watches, while a rival scientist (Dr. Anastasia Klip) holding a smart paperclip smirks maliciously, unaware that a single strand of spaghetti is stuck in Erasmo's wiring. Style: humorous, slightly chaotic, cartoonish sci-fi."
