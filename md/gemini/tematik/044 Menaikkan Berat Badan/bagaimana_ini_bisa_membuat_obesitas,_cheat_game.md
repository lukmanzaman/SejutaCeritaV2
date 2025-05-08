# Algoritma Penggembung Pinggang

## Epidemi Mendadak Berbentuk Pir

Semuanya dimulai pada hari Selasa yang sangat biasa, kecuali fakta bahwa tiba-tiba, tanpa peringatan atau undangan resmi, lingkar pinggang kolektif bangsa mulai mengembang dengan antusiasme yang biasanya hanya diperuntukkan bagi adonan roti di dekat radiator. Ini bukan jenis kenaikan berat badan yang sopan dan bertahap yang bisa Anda salahkan pada musim liburan atau nenek yang bersikeras memberi makan Anda rendang setiap dua jam. Tidak, ini adalah ekspansi berskala industri, seolah-olah seseorang telah menekan tombol 'turbo' pada metabolisme semua orang, tetapi secara terbalik.

Di kantor pusat Departemen Kesehatan Masyarakat dan Pencegahan Kegemukan Spontan (DKMPKS), suasana panik mulai merayap seperti kecoak di dapur yang gelap. Grafik di dinding, yang biasanya menunjukkan kurva Indeks Massa Tubuh (IMT) nasional yang membosankan dan sedikit menyedihkan, kini melengkung ke atas dengan sudut yang membuat para ahli statistik berkeringat dingin dan mempertanyakan pilihan karir mereka.

Di tengah kekacauan inilah Ibu Siti Rahayu, seorang pegawai negeri sipil paruh baya yang dedikasinya pada kesehatan masyarakat hanya dilampaui oleh kecintaannya pada teh melati dan formulir rangkap tiga, dipanggil ke ruang rapat darurat. Wajahnya, biasanya menampilkan ekspresi ketenangan birokratis yang terlatih, kini menunjukkan sedikit kerutan kebingungan.

"Siti," ujar Pak Harjono, kepala departemen yang rambutnya tampaknya ikut mengembang seiring dengan grafik IMT, "kita menghadapi... anomali. Skalanya belum pernah terjadi sebelumnya. Orang-orang melaporkan kenaikan berat badan lima hingga sepuluh kilogram dalam semalam. Toko pakaian kehabisan ukuran XL. Produsen timbangan badan sedang mempertimbangkan untuk IPO."

Ibu Siti mengerutkan kening. "Apakah ada wabah baru, Pak? Virus pembuat lemak? Atau mungkin... konspirasi produsen makanan ringan?"

"Kami tidak tahu, Siti," desah Pak Harjono, menyeka keringat di dahinya dengan saputangan bermotif batik. "Data mentahnya... aneh. Tidak ada pola geografis, tidak ada korelasi demografis yang jelas. Satu-satunya kesamaan adalah... yah, semua orang jadi lebih berat. Secara signifikan. Tugasmu adalah mencari tahu apa yang terjadi. Anggap saja ini seperti teka-teki silang, tapi hadiahnya adalah menyelamatkan bangsa dari keharusan membeli celana baru secara massal."

## Sang Arsitek Kalori Virtual

Jauh dari koridor ber-AC DKMPKS, di sebuah apartemen yang pencahayaannya lebih banyak berasal dari layar monitor daripada matahari, hiduplah Bambang 'Budi' Purnomo. Budi adalah seorang programmer game indie, seorang pertapa digital yang dunianya terdiri dari kode, kafein, dan sisa-sisa makanan pesan antar yang membentuk ekosistem tersendiri di sudut kamarnya.

Ciptaan terbaru Budi adalah "Langsing Instan 3000", sebuah game simulasi diet yang ironisnya ia rancang sambil mengonsumsi keripik kentang rasa barbekyu dalam jumlah yang tidak sehat. Game ini sangat realistis, mungkin terlalu realistis. Para pemain mengeluh bahwa menurunkan berat badan virtual sama sulitnya (dan sama menyebalkannya) dengan di dunia nyata. Penjualan menurun. Rating di platform game merosot.

Frustrasi dengan tingkat kesulitan ciptaannya sendiri (dan mungkin sedikit lapar), Budi memutuskan untuk melakukan apa yang akan dilakukan oleh programmer yang terhormat (atau setidaknya, programmer yang ingin gamenya dimainkan orang): dia membuat cheat code.

Kode itu sederhana namun elegan: IDDQD_EXTRA_PIZZA. Dengan mengetikkannya, pemain akan mendapatkan pasokan kalori virtual tak terbatas, memungkinkan avatar mereka melahap pizza digital seukuran ban traktor tanpa konsekuensi berat badan. Budi mengujinya, tersenyum puas melihat avatar digitalnya yang ramping melahap menara kue virtual, lalu mengunggah patch berisi cheat tersebut ke servernya. Masalah terpecahkan. Atau begitulah pikirnya.

Apa yang Budi tidak sadari, atau mungkin lupa dalam kabut kafein larut malam, adalah fitur "inovatif" yang dia tambahkan beberapa bulan lalu. Untuk membuat leaderboard online yang benar-benar kompetitif, Budi telah menemukan cara (melalui serangkaian dokumentasi API yang membingungkan dan beberapa tebakan beruntung) untuk menghubungkan variabel player_calorie_intake gamenya dengan Database Metabolisme Nasional (DMN). Tujuannya, yang mulia pada saat itu, adalah untuk "menskalakan" skor pemain berdasarkan data metabolik real-time yang (secara teoritis) anonim. Dia membayangkan grafik leaderboard yang dinamis dan selalu berubah.

Masalahnya, DMN, sebuah proyek pemerintah yang dibangun oleh konsorsium kontraktor yang penawarannya paling murah dan dokumentasinya paling tipis, memiliki beberapa... keunikan. Salah satunya adalah API-nya, yang dirancang dengan asumsi optimis bahwa tidak ada seorang pun di luar lingkaran birokrat kesehatan yang akan pernah mencoba berinteraksi dengannya, apalagi mengirimkan string teks acak seperti IDDQD_EXTRA_PIZZA. Ternyata, format unik dari cheat code Budi, secara kebetulan yang luar biasa, meniru perintah tersembunyi untuk "menimpa data input kalori pengguna dengan nilai maksimum absolut". Pada dasarnya, Budi baru saja memberi seluruh negeri akses tak terbatas ke prasmanan kalori virtual yang entah bagaimana diterjemahkan menjadi konsekuensi fisik yang sangat nyata.

## Jejak Digital Roti Bakar

Ibu Siti, bersenjatakan laptop dinasnya yang agak lamban dan tekad baja seorang birokrat yang menghadapi formulir yang tidak lengkap, memulai penyelidikannya. Dia meneliti laporan konsumsi makanan (tidak ada perubahan signifikan), data aktivitas fisik (relatif stabil), bahkan pola cuaca (tidak relevan, tapi dia harus mencentang kotaknya). Semuanya buntu.

Kemudian, seorang analis data junior yang pemalu bernama Agus, yang biasanya bertugas memastikan mesin fotokopi tidak memakan dokumen penting, menemukan sesuatu yang aneh. Ada lonjakan lalu lintas data yang tidak biasa ke server DMN, berasal dari satu alamat IP yang sama, dan polanya... aneh. Bukan seperti data medis biasa, lebih mirip... log aktivitas game?

"Lihat ini, Bu," kata Agus, menunjuk layar penuh angka dan kode yang bagi Ibu Siti tampak seperti resep kue yang ditulis dalam bahasa alien. "Ada ribuan permintaan masuk ke API DMN, semuanya mengirimkan string yang sama... IDDQD_EXTRA_PIZZA. Apa itu semacam suplemen diet baru?"

Ibu Siti menyipitkan mata. Nama itu membunyikan bel samar di benaknya, seperti sesuatu yang pernah dia dengar dari keponakannya yang terobsesi dengan komputer. Dia mengeluarkan ponselnya dan melakukan pencarian cepat. Hasilnya adalah tautan ke forum game online yang membahas cheat untuk... "Langsing Instan 3000".

"Agus," kata Ibu Siti perlahan, "Saya rasa kita perlu melakukan kunjungan lapangan. Siapkan mobil dinas dan brosur tentang bahaya gaya hidup kurang gerak. Kita akan mengunjungi... seorang desainer game."

## Pertemuan Dua Dunia (dan Banyak Kebingungan)

Apartemen Budi persis seperti yang dibayangkan Ibu Siti, hanya saja dengan lebih banyak kabel dan lebih sedikit cahaya matahari. Budi sendiri, ketika akhirnya membukakan pintu setelah serangkaian ketukan yang semakin keras, tampak seperti seseorang yang baru saja dibangunkan dari hibernasi digital.

"Ya?" tanyanya, menyipitkan mata pada cahaya dari koridor.

"Bapak Bambang Purnomo?" tanya Ibu Siti dengan nada resmi. "Saya Siti Rahayu dari Departemen Kesehatan Masyarakat dan Pencegahan Kegemukan Spontan."

Mata Budi melebar sedikit. "Oh. Apakah ini tentang... lisensi perangkat lunak simulasi kesehatan? Saya yakin saya sudah mengirim formulirnya..."

"Bukan, Pak Budi," potong Ibu Siti dengan sabar. "Ini tentang kode ini." Dia menunjukkan layar ponselnya yang menampilkan string IDDQD_EXTRA_PIZZA.

Wajah Budi berubah dari bingung menjadi sedikit panik, lalu menjadi defensif. "Itu cuma cheat code buat game saya! Untuk bersenang-senang! Tidak mungkin itu..."

"Pak Budi," kata Ibu Siti, nadanya setenang mungkin, "apakah Anda sadar bahwa sejak Anda merilis patch yang berisi kode itu, Indeks Massa Tubuh rata-rata nasional telah meningkat sebesar... yah, mari kita sebut saja 'jumlah yang mengkhawatirkan secara statistik'?"

Terjadilah percakapan yang paling aneh dalam karir Ibu Siti. Dia mencoba menjelaskan konsep epidemiologi dan dampak kesehatan masyarakat, sementara Budi membalas dengan jargon tentang floating-point variables, server load balancing, dan unintended API exploits. Ibu Siti menggunakan analogi tentang menyeimbangkan piring makan; Budi menggunakan analogi tentang men-debug loop tak terbatas. Mereka berbicara dalam bahasa yang berbeda, meskipun keduanya menggunakan Bahasa Indonesia.

Akhirnya, setelah Agus berhasil memvisualisasikan aliran data antara server game Budi dan server DMN menggunakan diagram alir yang penuh warna (dan sedikit membingungkan), Budi mulai mengerti. Atau setidaknya, dia mulai melihat kemungkinan bahwa cheat sederhananya telah, dalam istilah teknis, "merusak keseimbangan kalori skala nasional".

"Tapi... tapi bagaimana?" gagap Budi. "API itu seharusnya read-only! Dokumentasinya bilang begitu!"

"Ah, dokumentasi," gumam Ibu Siti dengan nada seseorang yang telah melihat terlalu banyak proyek pemerintah. "Pak Budi, tampaknya API itu memiliki apa yang keponakan saya sebut sebagai 'fitur tersembunyi'. Atau mungkin lebih tepatnya, 'lubang keamanan seukuran truk gandeng'."

## Operasi Salad Penyelamat

Solusinya, seperti masalahnya, ternyata absurd. Menonaktifkan cheat saja tidak cukup; data yang salah sudah masuk ke sistem DMN dan terus menyebabkan kekacauan metabolik. Mereka perlu mengirimkan sinyal koreksi.

"Kita perlu membuat... patch untuk cheat ini," kata Budi, jari-jarinya sudah terbang di atas keyboard. "Cheat baru. Sesuatu yang akan mengirimkan nilai kalori negatif atau setidaknya netral ke DMN."

"Sebut saja IDKFA_SAYUR_MAYUR," usul Agus dari sudut ruangan, yang ternyata diam-diam adalah penggemar game klasik.

Budi mengangguk serius. "Atau mungkin IDDQD_SALAD_ONLY. Lebih... sesuai tema."

Maka, dimulailah kampanye kesehatan masyarakat paling aneh dalam sejarah. DKMPKS, bekerja sama dengan Budi (yang kini menjadi konsultan tidak resmi mereka), meluncurkan kampanye "Update Cheat Anda Demi Kesehatan Bangsa!". Gamer di seluruh negeri dibujuk, dipaksa, dan mungkin sedikit ditipu untuk mengunduh patch baru untuk "Langsing Instan 3000", yang diam-diam mengganti cheat IDDQD_EXTRA_PIZZA dengan IDDQD_SALAD_ONLY.

Anehnya, kampanye itu berhasil. Perlahan tapi pasti, grafik IMT nasional mulai kembali ke tingkat kebosanan normalnya. Orang-orang berhenti membeli celana baru setiap minggu. Produsen timbangan badan menunda rencana IPO mereka.

Ibu Siti menerima penghargaan untuk "Manajemen Krisis Data Metabolik Inovatif", sebuah plakat yang dia pajang di kantornya di sebelah poster piramida makanan. Budi kembali mengembangkan game, kali ini sebuah simulasi tentang menavigasi birokrasi pemerintah, yang menurut pengujian awal, memiliki tingkat kesulitan yang brutal dan hampir mustahil untuk dimenangkan, bahkan dengan cheat. Dan di suatu tempat di server DMN, sebuah string teks aneh tentang salad kini duduk diam, menunggu bug atau fitur tak terduga berikutnya untuk memicu kekacauan nasional sekali lagi.

---

**Illustration:** "A frantic government health official (Ibu Siti) wearing a formal batik shirt, pointing confusedly at a wildly fluctuating line graph labeled 'Indeks Massa Tubuh Nasional', while next to her, a nerdy game developer (Budi) wearing headphones sheepishly holds up a pizza box with the cheat code 'IDDQD_EXTRA_PIZZA' scribbled on it. In the background, computer screens show lines of code and statistical anomalies. The style should be cartoonish and absurd."
