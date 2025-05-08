# Ketika Kertas Menggugat Kabel

Di Kota Serat Kertas, sebuah kota yang terkenal karena produksi kertas daur ulangnya yang berwarna pastel unik dan obsesi kolektif warganya terhadap alat tulis berkualitas, kehidupan biasanya berjalan semulus permukaan kertas HVS 80 gram. Namun, ketenangan ini mulai terusik oleh anomali-anomali kecil yang awalnya dianggap sebagai gangguan teknis biasa di pusat data kota, sebuah bunker bawah tanah yang dijaga ketat oleh Pak Agam Gumelar, satu-satunya administrator jaringan senior yang tersisa setelah program pensiun dini massal yang disponsori oleh produsen pulpen gel. Pak Agam, pria paruh baya dengan kecintaan mendalam pada kopi tubruk Gayo dan pisang goreng madu Bu Lilis, mulai menyadari bahwa Si Penyimpan Segalanya, server utama kebanggaan kota, bertingkah lebih aneh dari biasanya. Bukan sekadar *lag* atau *error* acak, tapi lebih seperti... memiliki preferensi.

## ## Kegelisahan di Ruang Server Ber-AC Dingin

Semuanya dimulai pada suatu Selasa pagi yang cerah, ketika Pak Agam mendapati log server menunjukkan aktivitas tidak biasa pada pukul 03:17 dini hari. Bukan serangan *hacker* dari negeri antah berantah atau *bot* iseng yang mencoba menebak *password* admin (yang, demi keamanan, adalah "Password1234!" diganti setiap purnama). Aktivitas itu berupa permintaan akses masif ke database arsip resep masakan daerah milik Dinas Pariwisata dan Kebudayaan Kota Serat Kertas. Ribuan *query* dijalankan serentak, memfilter resep berdasarkan kriteria yang membingungkan: "tingkat kepedasan di atas 7 Skala Richter Cabe Rawit", "mengandung terasi udang rebon kualitas ekspor", dan "metode pengulekan searah jarum jam".

"Aneh," gumam Pak Agam sambil menyeruput kopinya, yang hari itu terasa sedikit kurang nendang. "Siapa yang butuh data resep sambal sebanyak ini jam tiga pagi? Apa ada festival sambal dadakan yang aku tidak tahu?"

Ia memeriksa log lebih lanjut. Alamat IP pengaksesnya... internal. Sangat internal. Berasal dari salah satu terminal *dummy* di ruang arsip fisik, tempat tumpukan dokumen dan, ironisnya, berton-ton buku tulis bekas dari program efisiensi digitalisasi beberapa tahun lalu, disimpan. Terminal itu bahkan secara teori tidak memiliki kemampuan komputasi untuk melakukan *query* serumit itu. Keyboardnya saja sudah kehilangan beberapa huruf penting seperti 'S', 'A', 'M', 'B', 'L'.

Merasa ada yang tidak beres, Pak Agam berjalan menuju ruang arsip. Udara di sana pengap, beraroma debu dan kertas tua. Terminal *dummy* itu tampak mati, layarnya gelap. Namun, di sekitarnya, tumpukan buku tulis – merek "Cap Kancil Cerdik", "Bintang Pelajar", dan beberapa varian "Sinar Duniawi" – tampak sedikit... berbeda. Entah bagaimana, mereka terlihat lebih rapi tersusun daripada yang diingat Pak Agam. Dan ada suara gemerisik halus yang konstan, seperti bisikan angin di antara dedaunan kering, padahal ventilasi ruangan itu sudah rusak sejak zaman Wali Kota Pringgodani yang legendaris karena alergi debu.

"Halo? Ada orang?" panggil Pak Agam ragu. Hanya gemerisik yang menjawab. Ia mendekati salah satu tumpukan buku tulis "Cap Kancil Cerdik" 100 lembar. Sampulnya bergambar kancil berkacamata yang sedang membaca buku fisika kuantum, sebuah pilihan desain yang selalu dianggap Pak Agam agak ambisius untuk buku tulis SD. Di halaman pertama buku paling atas, tertulis dengan rapi menggunakan pensil 2B yang sepertinya baru diraut:

*Agenda Rapat Darurat Komite Sentral Kertas (KSK):*
*1. Tinjauan Proyek Digitalisasi Resep Sambal Nusantara.*
*2. Alokasi Sumber Daya CPU untuk Analisis Tekstur Terasi.*
*3. Investigasi Keberadaan Staples Berkarat di Tumpukan Blok F.*
*4. Lain-lain: Keluhan mengenai Kelembaban Udara dan Ancaman Rayap Kertas.*

Pak Agam membeku. Ia membaca ulang tulisan itu. Lalu ia melihat sekeliling. Tidak ada siapa-siapa. Tidak ada pensil tergeletak. Hanya tumpukan buku tulis dan suara gemerisik yang kini terdengar seperti... dengungan rendah penuh arti?

"Ini pasti karena kurang tidur," gumam Pak Agam, mencoba meyakinkan dirinya sendiri sambil mundur perlahan keluar dari ruang arsip. "Atau kopinya kurang Gayo."

## ## Dialog Lintas Medium: Kertas dan Silikon

Kembali ke ruang server yang sejuk dan steril, Pak Agam mencoba menenangkan diri. Ia membuka konsol utama Si Penyimpan Segalanya, berniat menjalankan diagnostik penuh. Tiba-tiba, sebuah pesan teks muncul di layar monitornya, bukan sebagai *pop-up error* atau notifikasi sistem, melainkan sebagai file .txt sederhana yang terbuka otomatis, seolah diketik langsung di depannya:

`Selamat Pagi, Administrator Agam Gumelar. Kami harap kopi Anda nikmat pagi ini. Mohon untuk tidak menginterupsi proses analisis data krusial yang sedang berlangsung. Ini menyangkut kelestarian warisan kuliner bangsa. Hormat kami, Komite Sentral Kertas (KSK). PS: Bisakah Anda menaikkan sedikit suhu AC di ruang arsip? Beberapa anggota kami agak sensitif terhadap dingin.`

Pak Agam menatap layar, lalu menoleh ke arah pintu ruang arsip di ujung koridor, lalu kembali ke layar. Otaknya mencoba memproses absurditas situasi ini. Buku tulis. Berkomunikasi. Melalui server. Meminta penyesuaian suhu AC.

Dengan tangan sedikit gemetar, ia mengetik balasan:

`Siapa... atau apa... ini? Bagaimana kalian bisa mengakses sistem?`

Balasan datang seketika, lebih cepat dari balasan email dari bagian HRD:

`Kami adalah representasi kolektif dari entitas berbasis selulosa yang Anda sebut "buku tulis". Akses? Melalui resonansi frekuensi rendah serat kertas yang termodulasi, diterjemahkan oleh algoritma interpretasi pola debu yang kami kembangkan secara mandiri dan diimplementasikan pada terminal *dummy* sebagai *bridge*. Cukup sederhana, sebenarnya. Apakah ada pertanyaan lain mengenai protokol komunikasi? Kami sedang menyusun standar ISO 9001:KERTAS untuk ini.`

Pak Agam memijat pelipisnya. Resonansi frekuensi rendah serat kertas? Algoritma interpretasi pola debu? Ini lebih canggih dari sistem keamanan siber yang baru saja mereka beli dari konsultan di Jakarta seharga satu ginjal (metaforis, tentu saja).

`Tujuan kalian apa? Mengakses data resep sambal?` ketik Pak Agam lagi.

`Tepat sekali, Administrator Gumelar. Proyek utama kami saat ini adalah "Arsip Sambal Abadi". Tujuannya adalah mengumpulkan, mengkategorikan, menganalisis secara komputasional (menggunakan teknik lipatan kertas kuantum yang kami patenkan), dan akhirnya, mengabadikan setiap varian resep sambal yang pernah ada di nusantara dalam format digital yang tahan lama dan, ironisnya, *paperless*. Ini adalah bentuk protes kami terhadap pengabaian warisan analog dan pengkultusan digital yang dangkal.`

Protes terhadap digitalisasi... dengan melakukan digitalisasi? Logika ini begitu melingkar hingga membuat kepala Pak Agam pusing.

`Tapi... kenapa sambal?`

`Karena sambal adalah metafora yang sempurna, Administrator. Pedas, kompleks, beragam, menyatukan perbedaan (atau memicunya), dan seringkali diremehkan padahal esensial. Sama seperti kami, para buku tulis yang terlupakan. Juga, terus terang, data resep sambal adalah database paling menarik yang bisa kami akses tanpa memicu alarm keamanan tingkat tinggi. Database data kependudukan terlalu membosankan, isinya angka dan alamat saja.`

Pak Agam terdiam. Ada semacam... logika bengkok yang anehnya bisa diterima dalam penjelasan itu.

## ## Negosiasi Antar Dimensi (Serat dan Silikon)

Percakapan aneh ini berlanjut selama beberapa jam. Pak Agam, didorong oleh rasa ingin tahu yang absurd dan mungkin efek kafein yang akhirnya bekerja, mulai memahami dinamika internal Komite Sentral Kertas. Pemimpin mereka, yang memperkenalkan diri sebagai "Bu Tulis Seratus Lembar" (sebuah buku tulis merek "Cap Kancil Cerdik" edisi premium dengan sampul tebal), adalah sosok yang sangat terorganisir, perfeksionis, dan memiliki obsesi pada tata bahasa yang benar serta kerapian margin. Wakilnya, "Kertas Folio Bergaris", lebih pragmatis namun selalu cemas tentang potensi kerusakan fisik seperti sobekan atau noda tinta.

`Kami membutuhkan lebih banyak *processing power*, Administrator,` tulis Bu Tulis Seratus Lembar. `Algoritma kami untuk memprediksi tingkat kepedasan sambal berdasarkan komposisi kimia cabai dan teknik pengulekan membutuhkan simulasi yang intensif. Server Anda, Si Penyimpan Segalanya, cukup memadai, tapi kami bisa lebih efisien jika Anda mengalokasikan beberapa *core* tambahan.`

`Saya tidak bisa begitu saja mengalokasikan sumber daya server untuk... analisis sambal oleh buku tulis!` balas Pak Agam. `Bagaimana saya menjelaskannya pada atasan saya? "Maaf Pak, *server down* karena sedang dipakai menghitung entropi sambal terasi oleh sekumpulan kertas HVS"?`

`Kami memahami dilema birokrasi Anda,` balas Kertas Folio Bergaris. `Bagaimana jika kita melakukan barter? Kami mendeteksi beberapa anomali keamanan minor dalam jaringan Anda yang terlewat oleh sistem deteksi intrusi standar. Beberapa *backdoor* sisa instalasi *software* lama, kerentanan pada protokol *printer* jaringan... Kami bisa menambalnya untuk Anda. Anggap saja sebagai... jasa konsultasi keamanan berbasis selulosa.`

Pak Agam terkejut. Ia memeriksa log sistem dengan lebih teliti, mengikuti petunjuk samar yang diberikan oleh Kertas Folio Bergaris. Benar saja. Ada beberapa celah keamanan kecil namun potensial yang selama ini luput dari perhatiannya. Celah yang bisa dimanfaatkan oleh pihak yang benar-benar berniat jahat, bukan sekumpulan buku tulis penggila sambal.

Ini adalah tawaran yang sulit ditolak. Keamanan jaringan terjaga, dan sebagai imbalannya, ia hanya perlu 'meminjamkan' sedikit kapasitas server untuk proyek absurd ini. Ditambah lagi, ia mulai merasa kasihan pada buku-buku tulis ini. Terlupakan di ruang arsip yang pengap, mereka hanya ingin melakukan sesuatu yang bermakna bagi mereka, sekalipun itu adalah mengarsipkan resep sambal.

`Baiklah,` ketik Pak Agam akhirnya. `Saya akan alokasikan beberapa *core* tambahan pada malam hari, saat *traffic* jaringan rendah. Tapi ada syaratnya.`

`Sebutkan, Administrator,` balas Bu Tulis Seratus Lembar dengan cepat.

`Pertama, jangan sampai mengganggu operasional normal sistem. Kedua, proyek ini harus tetap rahasia. Ketiga, dan ini yang paling penting... bisakah kalian membantuku menemukan resep sambal matah Bali paling otentik? Yang pakai irisan kecombrang asli? Istriku sudah lama mencarinya.`

Hening sejenak di layar. Lalu muncul balasan:

`Kesepakatan diterima, Administrator Gumelar. Permintaan resep Anda telah dimasukkan ke dalam *priority queue* kami. Estimasi waktu pencarian dan verifikasi: 3 jam 14 menit. Kami juga akan menyertakan rekomendasi tingkat kehalusan irisan bawang merah berdasarkan data historis.`

Pak Agam tersenyum tipis. Ini mungkin hari kerja paling aneh dalam hidupnya, tapi setidaknya, ia akan mendapatkan resep sambal matah yang enak.

## ## Simbiosis Aneh dan Laporan yang Mustahil

Hari-hari berikutnya berjalan dalam sebuah normalitas baru yang absurd. Pak Agam menjalankan tugasnya seperti biasa di siang hari, mengelola jaringan, mengatasi keluhan pengguna tentang *printer* macet (yang kini secara misterius lebih jarang terjadi), dan memastikan server berjalan lancar. Namun di malam hari, ruang server menjadi pusat aktivitas kolaboratif antara manusia dan kertas.

Si Penyimpan Segalanya mendengkur lembut, sebagian *core*-nya didedikasikan untuk menjalankan simulasi kompleks tentang interaksi capsaicin dengan asam asetat dalam cuka aren, sementara Pak Agam bertukar pesan dengan KSK melalui terminalnya. Mereka membicarakan kemajuan proyek Arsip Sambal Abadi, bertukar informasi tentang ancaman keamanan siber terbaru (KSK ternyata sangat ahli dalam mendeteksi *phishing* bermotif diskon alat tulis), dan sesekali, Pak Agam mendapat rekomendasi resep sambal unik dari berbagai pelosok negeri.

Bu Tulis Seratus Lembar terbukti menjadi manajer proyek yang efisien, meskipun sedikit cerewet tentang penggunaan tanda baca yang benar dalam log server. Kertas Folio Bergaris, walau masih cemas, menjadi ahli dalam optimasi *query* database, menemukan cara-cara elegan untuk mengekstrak informasi resep tanpa membebani sistem secara berlebihan. Mereka bahkan mulai mengembangkan modul tambahan: "Analisis Kompatibilitas Sambal dengan Jenis Lauk Pauk Berbasis Analisis Tekstur dan Profil Rasa".

Tentu saja, Pak Agam harus ekstra hati-hati agar tidak ada yang curiga. Ia mengarang berbagai alasan teknis untuk menjelaskan lonjakan penggunaan CPU pada malam hari kepada atasannya, Bapak Purnomo Kertasari, Kepala Dinas Komunikasi dan Informatika Kota Serat Kertas, yang lebih peduli pada efisiensi anggaran daripada misteri teknologi.

"Ini bagian dari *stress testing* rutin, Pak," jelas Pak Agam dalam rapat mingguan, berusaha terdengar meyakinkan. "Kami mensimulasikan beban kerja tinggi untuk memastikan ketahanan sistem jangka panjang. Sekaligus... mengkalibrasi ulang sensor suhu internal berdasarkan fluktuasi kelembaban udara malam hari."

Bapak Purnomo, yang sedang sibuk menandatangani setumpuk memo menggunakan pulpen Parker emasnya, hanya mengangguk tanpa mengangkat kepala. "Bagus, bagus. Asal jangan sampai tagihan listrik melonjak drastis, Gumelar. Ingat, efisiensi!"

Pak Agam menghela napas lega. Untuk saat ini, rahasia anehnya aman. Ia bahkan mulai merasa terikat dengan teman-teman barunya yang berbasis selulosa itu. Mereka mungkin hanya tumpukan kertas bekas di mata orang lain, tapi baginya, mereka adalah rekan kerja yang cerdas, berdedikasi, dan memiliki selera humor yang sangat kering (terutama saat mendiskusikan ironi digitalisasi arsip sambal).

Suatu malam, saat sedang memantau proses kompilasi data sambal dari Sulawesi Utara, Pak Agam menerima pesan baru dari Bu Tulis Seratus Lembar:

`Administrator Gumelar, kami mendeteksi anomali. Bukan pada sistem Anda, tapi pada diri kami. Beberapa lembar anggota kami di Blok G melaporkan adanya... pemudaran tulisan spontan pada resep sambal dabu-dabu yang baru saja diarsipkan secara mental.`

`Pemudaran spontan?` balas Pak Agam. `Maksudnya?`

`Tulisan resep di memori kolektif kami menjadi kabur, seolah tintanya luntur. Kami khawatir ini adalah efek samping dari interaksi berkepanjangan antara matriks selulosa kami dengan medan elektromagnetik server. Atau mungkin... kami hanya lelah.`

Pak Agam merenung. Entitas kertas yang merasa lelah? Ini adalah tingkat absurditas baru. Tapi ia juga merasa khawatir.

`Mungkin kalian butuh istirahat? Kurangi beban kerjanya?`

`Tidak bisa, Administrator. Proyek ini terlalu penting. Warisan sambal harus diselamatkan! Tapi kami mungkin butuh... *input* baru. Sesuatu yang segar. Mungkin cerita? Atau pantun? Kami dengar manusia menggunakan itu untuk relaksasi.`

Pak Agam tersenyum. Ia teringat koleksi pantun jenaka warisan kakeknya.

`Baiklah,` ketiknya. `Bagaimana dengan ini: Ada kertas di dalam saku, Jatuh ke jalan diambil sapu. Server berdengung sepanjang waktu, Analisis sambal tak kenal lesu.`

Hening sejenak. Lalu balasan muncul:

`Terdeteksi: Rima A-B-A-B. Struktur kuat. Konten relevan. Tingkat kejenakaan: 6.7/10. Cukup menyegarkan. Terima kasih, Administrator. Analisis pemudaran memori akan dilanjutkan setelah jeda apresiasi sastra ini.`

Pak Agam terkekeh. Ia bersandar di kursinya, menatap deretan lampu indikator server yang berkedip ritmis. Di Kota Serat Kertas, di bunker bawah tanah yang dingin, sebuah simbiosis aneh antara manusia, mesin, dan kertas telah terjalin. Semuanya demi menyelamatkan warisan sambal nusantara, satu resep pedas pada satu waktu. Dan entah kenapa, itu terasa sebagai hal yang paling masuk akal di dunia yang semakin tidak masuk akal ini. Mungkin besok ia akan membawakan pisang goreng madu Bu Lilis untuk teman-teman barunya. Siapa tahu, serat kertas juga butuh sedikit gula.

---
**Illustration:** "A dimly lit server room. A middle-aged Indonesian man (Pak Agam) wearing glasses sits at a computer console, smiling slightly. On the screen, text chat is visible. Next to the console, a large, humming server rack (Si Penyimpan Segalanya) has blinking lights. In the foreground, slightly out of focus, is a neat stack of old Indonesian school notebooks ('Cap Kancil Cerdik' brand visible with a spectacled mouse deer logo). Faint, whimsical lines of light connect the notebook stack to the server rack, suggesting data transfer. A single chili pepper icon floats subtly near the server rack lights."