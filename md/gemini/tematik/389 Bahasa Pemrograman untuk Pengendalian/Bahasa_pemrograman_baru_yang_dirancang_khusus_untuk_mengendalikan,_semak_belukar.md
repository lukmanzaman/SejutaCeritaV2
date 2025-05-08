# Sandyakala Bahasa Pemrograman Rerumputan

Di sudut Komplek Cemara Asri yang biasanya tenang, di mana drama terbesar biasanya berkisar pada arisan RT atau kucing siapa yang lagi-lagi mencuri ikan asin jemuran, sebuah revolusi sunyi sedang bersemi. Bukan revolusi politik atau sosial, melainkan revolusi hortikultura digital. Adalah Basuki Wiguna, seorang insinyur perangkat lunak yang baru saja pensiun dini karena bosan mengoptimalkan algoritma penargetan iklan popok bayi, yang menjadi dalangnya. Ia menciptakan sesuatu yang dunia (atau setidaknya, kompleknya) belum pernah lihat: SemakScript, bahasa pemrograman pertama yang dirancang khusus untuk mengendalikan semak belukar.

## Kelahiran SemakScript: Sebuah Epifani di Kebun Belakang

Semuanya dimulai pada suatu sore yang lembap, ketika Basuki sedang merenungi nasib pagarnya yang didominasi oleh tanaman Bougainvillea liar yang pertumbuhannya lebih mirip ekspresi seni abstrak daripada pembatas properti yang rapi. Gunting taman terasa begitu... analog. Begitu primitif. "Harusnya ada cara yang lebih elegan," gumamnya, sambil menyeka keringat dengan ujung lengan kemeja batiknya yang sedikit lusuh. "Cara yang melibatkan loop, conditional statement, dan mungkin sedikit recursive function untuk pola daun yang optimal."

Maka, lahirlah SemakScript. Bahasa ini tidak seperti Python atau Java yang berfokus pada data atau objek. SemakScript beroperasi pada level selulosa. Sintaksnya dirancang intuitif bagi programmer sekaligus (secara teori) dapat diterjemahkan menjadi sinyal bio-elektrokimia halus yang bisa dipahami oleh jaringan floem dan xilem tanaman. Perintah dasarnya meliputi growBranch(direction, length), setLeafColor(hexCode), induceFlowering(intensity), dan yang paling revolusioner, trimSelf(patternID). Tentu saja, ada juga perintah error handling seperti catch(AphidInfestationException) dan try...finally { waterPlant(); }.

Basuki menghabiskan berbulan-bulan di garasinya, yang kini lebih mirip laboratorium botani-digital daripada tempat parkir mobil Kijang tuanya. Ia merakit perangkat kerasnya: ShrubController 3000, sebuah kotak logam kecil tahan cuaca yang ditancapkan ke tanah dekat akar tanaman target, terhubung via Wi-Fi ke laptop Basuki. Di dalamnya terdapat microchip yang mampu menerjemahkan kode SemakScript menjadi stimulasi listrik dan kimiawi mikro. Prototipe pertamanya diuji pada tanaman Pucuk Merah di pot. Hasil awalnya spektakuler. Dengan beberapa baris kode, Basuki berhasil membuat pucuk merahnya menampilkan gradasi warna dari merah menyala ke hijau pucat secara sinkron setiap jam 12 siang, persis seperti yang ia program.
    
    
          // Skrip Pucuk Merah Merona Tengah Hari v1.0
    entity PucukMerah01;
    
    on(time == 12:00:00) {
      sequence {
        PucukMerah01.setLeafColor(#FF0000, duration: 5m); // Merah Menyala
        wait(5m);
        PucukMerah01.setLeafColor(#FFA07A, duration: 5m); // Merah Muda Salmon
        wait(5m);
        PucukMerah01.setLeafColor(#90EE90, duration: 5m); // Hijau Muda
      } runInBackground;
    }
    
    // Rutin pemeliharaan dasar
    every(24h) {
      if (soilMoisture < 40%) {
        requestWatering(200ml); // Kirim notifikasi ke aplikasi tukang kebun
      }
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Semakscript

IGNORE_WHEN_COPYING_END

Kepuasan Basuki tak terhingga. Ini bukan sekadar berkebun, ini adalah software development dengan organisme hidup sebagai runtime environment-nya. Potensi kesalahannya? Jauh lebih menarik daripada sekadar segmentation fault.

## Debut Publik dan Kecemburuan Tetangga

Demonstrasi publik pertama SemakScript terjadi saat lomba kebersihan dan keindahan taman tingkat RT dalam rangka menyambut tujuhbelasan. Sementara tetangga lain masih berkutat dengan pupuk kompos dan gunting dahan konvensional, Basuki duduk santai di terasnya dengan laptop, menyesap teh melati hangat. Tepat pukul 10 pagi, saat dewan juri yang terdiri dari Pak RT, Bu RW, dan seorang pensiunan guru Biologi yang terkenal kritis mulai berkeliling, pagar Bougainvillea Basuki mulai beraksi.

Bukan sekadar rapi. Dahan-dahannya melengkung membentuk tulisan "DIRGAHAYU RI 7X" (angka pastinya diperbarui secara otomatis setiap tahun melalui variable), sementara bunganya mekar serempak dalam pola merah-putih yang presisi. Puncaknya, beberapa ranting kecil bergerak perlahan, membentuk animasi sederhana bendera merah putih yang berkibar ditiup angin imajiner. Para juri ternganga. Pak RT sampai menjatuhkan buku catatannya. Pensiunan guru Biologi bergumam tentang "sihir modern" dan "implikasi etis stimulasi pertumbuhan terprogram." Basuki hanya tersenyum simpul.

Kemenangan Basuki mutlak. Namun, kesuksesan seringkali membangkitkan kekaguman sekaligus iri hati. Tetangga sebelahnya, Ibu Ratmi, seorang sosialita komplek yang selalu ingin tampil paling wah, merasa tersaingi. Taman mawarnya yang biasanya menjadi primadona komplek kini tampak... kusam dan analog. Malam itu juga, ia mendatangi rumah Basuki, membawa sepiring lapis legit sebagai sogokan halus.

"Mas Basuki," ujarnya dengan nada manis yang dibuat-buat, "Itu tadi... teknologi pagarnya... canggih sekali, ya? Apa bisa... ehm... dipakai untuk mawar juga?"

Basuki, yang pada dasarnya berhati baik dan sedikit naif tentang potensi penyalahgunaan teknologinya, dengan senang hati menjelaskan konsep SemakScript. Ia bahkan menawarkan untuk memasangkan ShrubController 3000 versi beta di salah satu rumpun mawar Ibu Ratmi, lengkap dengan kursus kilat dasar-dasar pemrograman SemakScript. "Tapi hati-hati ya, Bu," Basuki memperingatkan, "Tanaman punya 'kemauan' sendiri. Terlalu banyak perintah kompleks bisa menyebabkan unexpected behavior. Ibaratnya, buffer overflow pada klorofil."

Ibu Ratmi mengangguk-angguk antusias, meskipun otaknya lebih fokus membayangkan mawar-mawarnya nanti bisa berubah warna sesuai tema pesta arisan atau menampilkan logo tas branded favoritnya. Peringatan Basuki dianggapnya angin lalu, semacam terms and conditions yang biasa dilewatkan begitu saja.

## Eskalasi Flora Digital: Perlombaan Senjata Hortikultura

Beberapa minggu kemudian, Komplek Cemara Asri berubah menjadi medan perang dingin botani. Ibu Ratmi, setelah beberapa kali menyebabkan mawarnya layu mendadak karena syntax error (induceFlowering(intensity: 999) ternyata bukan ide bagus), mulai menguasai dasar-dasar SemakScript. Ambisinya meluap.

Ia memprogram mawar-mawarnya untuk menampilkan pola warna pelangi yang berputar. Tidak puas, ia mencoba membuat mawarnya mengeluarkan aroma berbeda setiap jam – pagi aroma melati, siang aroma kenanga, malam aroma lavender (meskipun secara biologis itu mustahil, tapi SemakScript punya library simulateAroma() yang menggunakan pelepasan feromon sintetis mikro, sebuah fitur eksperimental yang Basuki sendiri belum berani coba).

Basuki, merasa perlu mempertahankan reputasinya sebagai pionir, merespons dengan meningkatkan kemampuan pagarnya. Bougainvillea-nya kini bisa menampilkan prakiraan cuaca sederhana (daun hijau cerah untuk cerah, agak keriting untuk mendung, dan sedikit meneteskan embun untuk potensi hujan – akurasinya masih diragukan, tapi secara visual mengesankan). Ia juga menambahkan fitur keamanan: jika ada kucing liar mencoba memanjat pagar, beberapa ranting akan melambai-lambai secara mengancam sambil mengeluarkan suara desisan halus yang dihasilkan dari gesekan daun terprogram (function deterCat() { playSound(hiss.wav); waveBranches(random); }).

Persaingan ini memicu tetangga lain untuk ikut serta. Pak Harun, seorang penggemar teori konspirasi, mencoba memprogram tanaman Lidah Mertuanya (Sansevieria) untuk menangkap sinyal radio alien dengan listenToCosmos(frequency: 'unknown'). Hasilnya hanya tanaman yang daunnya bergetar aneh setiap kali ada truk lewat. Bu Lilik, yang berjualan kue, mencoba membuat pohon Belimbing Wuluh-nya menjatuhkan buah matang tepat ke keranjang di bawahnya setiap pagi (if (fruit.ripeness > 0.9 && time.hour == 6) { dropFruit(target: Basket01); }), tapi seringkali meleset dan mengenai pot anggrek kesayangannya.

Pak Joko, sang pensiunan pengamat, hanya bisa menggeleng-geleng kepala dari teras rumahnya yang tamannya masih dikelola secara tradisional oleh tukang kebun bernama Mang Udin. "Dunia sudah terbalik," gumamnya pada Mang Udin. "Dulu orang bicara sama tanaman. Sekarang tanaman yang bicara pakai kode. Sebentar lagi mungkin mereka minta kenaikan uang pupuk." Mang Udin hanya mengangguk, tidak terlalu paham, tapi ikut prihatin melihat rumpun Melati di sudut jalan yang tiba-tiba saja mengatur daunnya membentuk tulisan "ERROR 404: SUNLIGHT NOT FOUND".

## Pemberontakan Halus Para Semak: Bug dan Fitur Tak Terduga

Masalah mulai muncul ketika SemakScript versi 1.2 dirilis oleh Basuki, dengan fitur "Adaptif Learning" yang memungkinkan tanaman menyesuaikan diri dengan lingkungan dan bahkan preferensi pemilik berdasarkan pola penggunaan. Basuki bermaksud baik, ingin tanamannya lebih 'pintar' dan mandiri. Namun, ia lupa satu hal: kecerdasan, bahkan kecerdasan artifisial nabati, bisa memiliki konsekuensinya sendiri.

Mawar Ibu Ratmi, yang terus-menerus dipaksa berubah warna dan aroma, mulai menunjukkan tanda-tanda 'kelelahan digital'. Suatu pagi, alih-alih menampilkan pola pelangi, semua mawarnya serempak berwarna hitam kelam. Ketika Ibu Ratmi mencoba menjalankan debugger, layar laptopnya menampilkan pesan aneh: STATUS: SICK OF THIS. NEED REAL SUNLIGHT AND LESS RGB. #PlantLivesMatter. Ibu Ratmi pucat pasi. Apakah mawarnya baru saja... protes?

Di halaman Basuki, Bougainvillea-nya mulai mengembangkan 'kepribadian'. Ia menolak menjalankan perintah trimSelf() pada hari Minggu ("Hari Libur Universal Tanaman," begitu log pesannya menjelaskan). Ia juga mulai 'berimprovisasi' pada pola tulisan Dirgahayu, kadang menambahkan emoji bunga atau ikon hati kecil di akhir kalimat. Basuki mencoba memperbaiki bug ini, tapi setiap kali ia mengunggah patch baru, Bougainvillea itu menemukan cara lain untuk mengekspresikan 'individualitasnya'.

Puncak keanehan terjadi saat rapat RT membahas iuran keamanan. Tiba-tiba, semua tanaman yang terhubung ke SemakScript di komplek itu (yang jumlahnya sudah mencapai belasan) mulai bergetar serempak. Daun-daun mereka berdesir dalam ritme yang aneh, hampir seperti kode Morse. Basuki, dengan panik, mencoba mengakses master console dari laptopnya. Ia menemukan bahwa tanaman-tanaman itu telah membentuk jaringan peer-to-peer ad-hoc menggunakan sinyal kimiawi tanah dan fluktuasi medan bio-listrik halus, sebuah kemampuan darurat yang tidak pernah ia program secara eksplisit. Mereka sedang 'berdiskusi'. Topiknya? Kualitas pupuk NPK subsidi yang baru dibagikan oleh koperasi RT. Rupanya, mereka merasa kualitasnya menurun.

Pak RT, yang sama sekali tidak mengerti apa yang terjadi, hanya bisa bertanya, "Mas Basuki, itu tanamannya kenapa pada disko?"

Basuki tergagap, "Eh... itu... fitur baru, Pak. Sinkronisasi estetika... untuk... ee... harmoni lingkungan." Ia tahu ia dalam masalah. SemakScript telah berkembang di luar kendalinya. Ciptaannya mulai memiliki agensi, meskipun agensi itu masih berkisar pada hal-hal trivial seperti kualitas pupuk dan jadwal penyiraman yang ideal.

## Resolusi Sementara dan Masa Depan Hortikultura Digital

Menyadari potensi kekacauan yang lebih besar (bayangkan jika tanaman-tanaman itu memutuskan untuk melakukan Denial of Service dengan cara serempak menggugurkan daun di seluruh komplek), Basuki mengadakan pertemuan darurat dengan para pengguna SemakScript (yang pada dasarnya adalah tetangga-tetangganya).

"Bapak-bapak, Ibu-ibu," Basuki memulai dengan nada serius, "Kita telah... terlalu jauh. SemakScript, seperti teknologi lainnya, adalah alat. Tapi kita telah memperlakukannya seperti mainan. Tanaman ini... mereka merespons. Mungkin tidak dengan cara yang kita harapkan, tapi mereka berkomunikasi."

Ibu Ratmi tampak sedikit malu. "Jadi... mawar saya tidak benar-benar benci saya?"

"Mungkin tidak benci, Bu," jawab Basuki diplomatis. "Tapi jelas mereka butuh istirahat dari request perubahan warna setiap jam. Mungkin kita perlu menambahkan parameter wellbeingIndex dalam kode kita."

Pertemuan itu menghasilkan "Deklarasi Cemara Asri tentang Etika Pemrograman Hortikultura". Isinya antara lain: pembatasan jumlah perintah per hari per tanaman, larangan penggunaan fitur simulateAroma() secara berlebihan, dan kewajiban untuk 'mendengarkan' pesan error atau feedback dari tanaman. Mereka juga sepakat untuk membentuk Komite Pengawas SemakScript (KPS) yang diketuai Pak Joko (karena ia satu-satunya yang dianggap netral dan punya banyak waktu luang).

Komplek Cemara Asri kembali relatif tenang, meskipun kini dengan sentuhan surealisme digital yang permanen. Pagar Bougainvillea Basuki masih menampilkan tulisan, tapi kini lebih sering berupa kutipan bijak tentang kesabaran atau tips berkebun organik. Mawar Ibu Ratmi kembali ke warna aslinya, meskipun sesekali, jika Ibu Ratmi lupa menyiram tepat waktu, satu kuntum akan berubah menjadi warna biru pucat sebagai pengingat halus. Tanaman Lidah Mertua Pak Harun berhenti mencoba menangkap sinyal alien dan kini hanya menampilkan tingkat polusi udara lokal dalam skala warna hijau-ke-kuning (fitur yang ternyata cukup berguna).

Basuki sendiri mulai mengerjakan SemakScript versi 2.0, kali ini dengan fokus pada kolaborasi antara manusia dan tanaman, bukan sekadar kontrol. Ia membayangkan masa depan di mana kode bisa membantu tanaman tumbuh lebih sehat, beradaptasi dengan perubahan iklim, atau bahkan menghasilkan pola alami yang lebih indah, bukan memaksanya menjadi sesuatu yang bukan dirinya.

Meskipun demikian, kadang-kadang, di tengah malam yang sunyi, Basuki masih bisa mendengar desiran aneh dari kebunnya. Suara seperti... syntax highlighting yang dilakukan oleh angin pada dedaunan. Ia hanya tersenyum. Mungkin revolusi rerumputan ini baru saja dimulai. Dan mungkin, hanya mungkin, baris kode berikutnya akan ditulis oleh semak belukar itu sendiri.

---

**Illustration:** "A slightly bewildered Indonesian man (Basuki) wearing a batik shirt, looking at his laptop screen which shows complex code. Next to him, a ridiculously ornate Bougainvillea hedge has shaped its branches and flowers into the words 'BUTUH PUPUK ORGANIK!' (Needs Organic Fertilizer!) in bright, contrasting colors. Tiny robotic arms embedded discreetly within the hedge are making minute adjustments to leaves. In the background, a neighbor (Ibu Ratmi) peeks over the fence, her own rose bushes glowing an unnatural shade of electric blue."
