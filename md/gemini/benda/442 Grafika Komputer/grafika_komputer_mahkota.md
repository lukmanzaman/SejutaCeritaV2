# Piksel di Kepala Yang Mulia

## Proyek Mahkota yang Sedikit Bermasalah

Budi Santoso menatap layar komputernya dengan ekspresi yang biasanya hanya diperuntukkan bagi kode yang tiba-tiba menolak untuk dikompilasi atau ketika sisa pizza semalam menghilang secara misterius dari kulkas kantor. Di hadapannya terpampang model 3D Mahkota Kerajaan Nusantara VII – sebuah artefak yang, menurut deskripsi tugasnya, "memancarkan aura keagungan dan sejarah panjang bangsa". Sayangnya, yang terpancar dari layar Budi lebih mirip tumpukan poligon acak yang dipaksa menyerupai sesuatu yang mungkin pernah dipakai oleh raja yang sangat, sangat menyukai seni abstrak atau menderita migrain parah.

"Ini bukan model 3D, ini lebih mirip hasil perkelahian antara blender dan sekumpulan vektor liar," gumam Budi, menggeser mouse-nya dengan hati-hati seolah takut model itu akan hancur berkeping-keping digital jika disentuh terlalu kasar. Budi adalah seorang spesialis grafika komputer junior di Museum Nasional Digital Interaktif (MNDI), sebuah institusi yang misinya adalah membawa sejarah ke abad ke-21, seringkali dengan cara menjejalkannya ke dalam headset VR atau membuatnya bisa di-klik kanan.

Tugas terbarunya: membuat *render* fotorealistik Mahkota Kerajaan Nusantara VII untuk pameran virtual terbaru. Masalahnya, file `.obj` asli mahkota itu tampaknya dipindai menggunakan teknologi yang melibatkan kentang dan kabel jumper, menghasilkan sebuah mesh yang penuh *non-manifold geometry*, *overlapping UVs*, dan beberapa *vertex* yang mengambang bebas di koordinat antah berantah seolah mereka baru saja memutuskan pensiun dini dari dunia geometri.

"Oke, Budi," katanya pada diri sendiri, sebuah kebiasaan yang berkembang karena rekan kerjanya lebih sering berkomunikasi melalui emoji Slack daripada kata-kata. "Mari kita terapkan sedikit sihir *retopology* dan *shader* PBR." Dia mulai bekerja, jarinya menari di atas keyboard, menjalankan algoritma pemulusan canggih, menyesuaikan peta *specular* dan *normal*, dan sesekali berdoa kepada dewa-dewa *rendering*.

Proses *rendering* dimulai. Komputer Budi mulai mengeluarkan suara dengungan yang familiar, seperti sekumpulan lebah digital yang sedang bekerja keras membangun sarang heksagonal virtual. Budi menyandarkan diri, meraih sekaleng minuman energi rasa "Neutrino Tropis" (yang rasanya lebih mirip kaus kaki basah dicampur pemanis buatan), dan menunggu.

Beberapa jam kemudian, *render* selesai. Tapi ada yang aneh. Alih-alih gambar indah di layar, Budi malah menemukan... sesuatu yang lain. Di atas mejanya, tepat di sebelah keyboard yang kini lengket karena tumpahan minuman energi, tergeletak sebuah mahkota. Mahkota Kerajaan Nusantara VII. Tapi versi ini... salah. Sangat salah.

Warnanya emas, tentu saja, tapi teksturnya berkedip-kedip antara emas mengkilap dan pola kotak-kotak ungu-hitam yang ikonik, penanda universal untuk "tekstur gagal dimuat". Beberapa permata besar di puncaknya tampak tajam dan bersudut, seolah-olah mereka menderita kekurangan poligon yang parah. Satu sisi mahkota tampak sedikit transparan, memperlihatkan kerangka *wireframe* di baliknya. Itu adalah mahkota yang baru saja selesai di-*render*, entah bagaimana caranya, menjadi objek fisik. Dan itu *glitchy*. Sangat *glitchy*.

"Oh, tidak," bisik Budi. "Ini pasti melanggar setidaknya tiga aturan fisika dan satu kebijakan penggunaan *software* kantor."

## Kegemaran Kerajaan pada Kesalahan Digital

Masalah Budi bertambah rumit ketika Retno Wulandari, kurator kepala MNDI yang terkenal kaku dan alergi terhadap segala sesuatu yang berbau "piksel", menyerbu ruang kerjanya dengan kepanikan yang biasanya hanya terlihat pada orang yang baru saja menyadari mereka salah mengirim email ke seluruh perusahaan.

"Budi! Mahkota! Mahkota yang asli!" seru Retno, napasnya terengah-engah. "Mahkota yang dipinjamkan istana untuk pemindaian... hilang! Dan di tempatnya... ada... *ini*!" Dia menunjuk dengan jari gemetar ke mahkota *glitchy* di meja Budi.

Ternyata, dalam kekacauan logistik yang hanya mungkin terjadi di persimpangan antara birokrasi museum dan protokol kerajaan, mahkota *renderan* Budi yang baru saja mewujud secara misterius telah tertukar dengan mahkota asli. Dan yang lebih buruk, mahkota *glitchy* itu sudah terlanjur dikirim kembali ke Istana Negara.

Telepon Retno berdering nyaring, menampilkan nomor tak dikenal dengan prefiks kerajaan. Dengan tangan gemetar, dia menjawab. Suara berat dan sedikit sengau terdengar dari ujung sana. Itu adalah suara Raja Ferdinand XII.

"Ibu Retno? Ferdinand di sini. Hanya ingin mengucapkan terima kasih atas pengembalian mahkota kami. Dan harus saya katakan, sentuhan barunya... sungguh... *avant-garde*! Tekstur yang dinamis, sudut-sudut tegas itu... sangat *post-digital*! Saya menyukainya! Saya akan memakainya untuk Perayaan Ulang Tahun Kerajaan besok!" Klik. Telepon ditutup.

Retno menatap Budi dengan horor. "Dia... menyukainya?"

Budi menggaruk kepalanya. "Yah, secara teknis, efek *missing texture* itu memang cukup menarik perhatian, Bu. Mungkin Yang Mulia menganggapnya sebagai bentuk seni generatif?"

"Ini bukan seni, Budi! Ini artefak sejarah yang terlihat seperti properti game murahan!" pekik Retno. "Kita harus mengambilnya kembali sebelum besok! Sebelum seluruh dunia melihat raja kita memakai... *itu*!"

Maka, dimulailah misi paling absurd dalam karir Budi dan Retno: menyusup ke Istana Negara, mencuri mahkota *glitchy*, dan menukarnya kembali dengan yang asli, semua tanpa diketahui oleh raja yang sedang jatuh cinta pada estetika *rendering error*.

## Operasi Pengoptimalan Aset Kerajaan

Menyusup ke Istana Negara ternyata lebih mudah diucapkan daripada dilakukan. Mereka memutuskan untuk menyamar sebagai "Konsultan Estetika Digital Kerajaan", sebuah jabatan yang cukup meyakinkan untuk membuat penjaga gerbang mengernyit bingung tapi tidak cukup mencurigakan untuk langsung ditangkap.

Mereka disambut oleh Pak Jatmiko, Kepala Keamanan Istana, seorang pria kekar dengan kumis tebal yang tampaknya menganggap setiap bayangan sebagai potensi ancaman tingkat nasional.

"Jadi, Anda berdua adalah konsultan... digital?" tanya Pak Jatmiko, matanya menyipit curiga. "Tugas Anda apa persisnya?"

"Kami di sini untuk memastikan semua aset digital kerajaan... teroptimalisasi dengan baik," jawab Budi, mencoba terdengar profesional sambil diam-diam bertanya-tanya berapa *polygon count* kumis Pak Jatmiko. "Termasuk... eh... Mahkota Yang Mulia. Kami perlu melakukan pemeriksaan *shader* dan memastikan *texture mapping*-nya sesuai standar ISO terbaru."

Pak Jatmiko tampak semakin bingung. "Shader? Tekstur? Apakah itu semacam lapisan anti-peluru baru?"

"Bukan, Pak," sela Retno cepat, mencoba menyelamatkan situasi. "Ini lebih ke... memastikan kilaunya maksimal. Demi citra kerajaan."

Anehnya, penjelasan itu berhasil. Pak Jatmiko, yang tampaknya lebih memahami konsep "kilau" daripada "shader", mengantar mereka ke ruang penyimpanan pusaka, tempat mahkota *glitchy* itu disimpan dalam kotak kaca antipeluru (yang, menurut Budi, mungkin memiliki *refraction index* yang kurang akurat).

Mahkota itu masih berkedip-kedip dengan pola ungu-hitam yang menyebalkan. "Lihat?" bisik Budi pada Retno. "Itu jelas *mipmapping error*. Mungkin resolusi teksturnya tidak sesuai dengan *UV space*."

"Berhenti bicara seperti itu dan pikirkan cara membukanya!" desis Retno.

Saat itulah Budi menyadari sesuatu. Di sudut kotak kaca, ada sebuah panel kecil dengan slot USB. Sebuah peninggalan dari upaya modernisasi keamanan istana yang setengah matang. "Bu Retno," kata Budi, matanya berbinar. "Saya punya ide. Tapi ini sedikit... tidak konvensional."

Ide Budi melibatkan menghubungkan laptopnya ke panel kontrol kotak kaca (yang ternyata tidak terenkripsi sama sekali, sebuah detail yang membuat Pak Jatmiko sedikit pucat ketika diberitahu nanti), dan mencoba "me-render ulang" mahkota itu kembali ke bentuk digital menggunakan *script* terbalik yang dia tulis semalam suntuk sambil menenggak tiga kaleng "Neutrino Tropis" lagi.

"Apakah ini aman?" tanya Retno cemas.

"Secara teori," jawab Budi, jarinya melayang di atas tombol 'Enter'. "Tapi teori seringkali punya cara lucu untuk tidak bekerja di dunia nyata. Seperti hukum termodinamika ketiga saat Anda mencoba mencari kaus kaki yang serasi di pagi hari."

Dia menekan 'Enter'. Komputer berdengung. Mahkota di dalam kotak kaca mulai berkedip lebih cepat, warnanya berubah-ubah liar, poligonnya tampak meregang dan menyusut. Pak Jatmiko mencengkeram pistolnya erat-erat.

Tiba-tiba, dengan suara *pop* yang aneh, mahkota itu lenyap. Di layar laptop Budi, sebuah file baru muncul: `Mahkota_Nusantara_VII_fixed_maybe.obj`.

"Berhasil!" seru Budi.

"Mahkotanya hilang!" seru Pak Jatmiko panik.

"Tenang, Pak," kata Retno, mengeluarkan mahkota asli yang dibawanya diam-diam dalam tas jinjing berlapis timah (untuk mencegah "interferensi digital", katanya). "Ini penggantinya. Yang... lebih stabil secara visual."

Mereka berhasil menukar mahkota tepat waktu. Perayaan Ulang Tahun Kerajaan berjalan lancar. Raja Ferdinand XII memakai mahkota asli dengan sedikit kekecewaan di wajahnya ("Yang kemarin rasanya lebih... *edgy*," keluhnya pada ajudannya), tapi tidak ada yang menyadari pergantian itu.

Budi kembali ke mejanya di MNDI, kini dengan sebuah apresiasi baru terhadap stabilitas fisika klasik. Dia membuka file `Mahkota_Nusantara_VII_fixed_maybe.obj`. Model 3D itu tampak sempurna sekarang. Tapi saat dia memutarnya, dia melihat sesuatu yang kecil di bagian dalam lingkar mahkota. Sebuah ukiran samar yang tidak ada di pemindaian asli. Ukiran itu terlihat seperti... serangkaian kode *debug*.

`// TODO: Fix gravity bug before final deployment. - G.S.`

Budi menutup file itu perlahan. Mungkin beberapa misteri lebih baik dibiarkan dalam format digital.

---
**Illustration:** "A slightly bewildered middle-aged king, wearing a glitchy, pixelated crown that flickers with purple and black missing texture squares and has visible low-polygon facets. He stands proudly in a lavish palace hall, unaware of the visual errors, while a nervous computer programmer and a horrified museum curator try to subtly swap the crown from behind a pillar, avoiding the gaze of a very literal security guard."