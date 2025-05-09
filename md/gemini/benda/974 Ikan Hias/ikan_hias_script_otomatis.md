# Tragedi Termodinamika Akuarium dan Dongle Badut Terkutuk

Guntur Dimensi bukanlah tipe orang yang percaya pada hal-hal seperti takdir, jiwa ikan, atau instruksi manual. Ia percaya pada kode. Kode yang bersih, elegan, dan—yang terpenting—otomatis. Baginya, tugas manual adalah kutukan peradaban modern, sebuah relik barbar dari zaman ketika manusia masih harus mengikat tali sepatu mereka sendiri atau, lebih buruk lagi, memberi makan ikan peliharaan secara langsung.

Itulah mengapa AquaMatic 9001 diciptakan. Bukan sekadar timer pakan ikan biasa, oh tidak. AquaMatic 9001 adalah mahakarya rekayasa perangkat lunak pribadi Guntur, sebuah simfoni algoritma yang dirancang untuk mengelola setiap aspek kehidupan Kolonel Kembung, ikan cupang peliharaannya yang agung sekaligus menyebalkan. Kolonel Kembung, seekor makhluk bersirip dengan ego sebesar paus biru dan toleransi terhadap ketidaksempurnaan serendah lubang hitam, mendiami akuarium 10 galon yang kini lebih mirip pusat komando NASA skala mikro daripada habitat ikan.

AquaMatic 9001, yang berjalan di sebuah Raspberry Pi yang ditempeli selotip ke sisi akuarium, seharusnya melakukan segalanya. Mengatur suhu air dengan presisi sepersepuluh derajat Celsius (Kolonel Kembung cenderung merajuk jika suhu bergeser 0.2 derajat), menyaring air dengan siklus yang dioptimalkan berdasarkan data kekeruhan real-time yang dianalisis AI sederhana, menyesuaikan pencahayaan LED sesuai ritme sirkadian ikan cupang (berdasarkan makalah penelitian yang Guntur temukan di forum online yang sangat meragukan), dan tentu saja, memberi makan.

Pemberian makan adalah inti dari masalah awal Guntur. Kolonel Kembung memiliki selera makan yang sangat spesifik dan jadwal yang lebih kaku daripada jadwal kereta api di negara yang sangat efisien tapi membosankan. AquaMatic 9001 diprogram untuk mengeluarkan tiga butir pelet "Santapan Juara Sirip Merah" tepat pukul 07:00 dan 19:00. Tidak lebih, tidak kurang.

Namun, akhir-akhir ini, terjadi anomali.

## Alarm Pagi dan Serbuan Pelet

Semuanya dimulai pada Selasa pagi. Guntur terbangun bukan oleh alarm digitalnya yang menyanyikan simfoni burung hutan hujan sintetis, melainkan oleh suara *plop-plop-plop* yang panik dan konstan dari arah akuarium. Dengan mata setengah terpejam dan rambut menyerupai sarang burung yang baru saja mengalami sengketa tanah, Guntur terhuyung menuju sumber suara.

Pemandangannya sungguh... berlimpah. Dispenser makanan otomatis AquaMatic 9001 tampaknya mengalami semacam kejang mekanis, menumpahkan Pelet Santapan Juara seolah-olah sedang ada obral akhir zaman di toko makanan ikan. Kolonel Kembung, alih-alih panik, justru terlihat berenang dengan gaya dada santai di antara tumpukan pelet yang menggunung di dasar akuarium, sesekali menyomot satu atau dua butir dengan ekspresi puas yang hanya bisa ditampilkan oleh seekor ikan yang baru saja memenangkan lotre makanan.

"AquaMatic, hentikan pemberian makan!" perintah Guntur ke udara kosong, lupa bahwa sistemnya belum dilengkapi pengenal suara. Ia menekan tombol darurat pada Raspberry Pi (sebuah tombol besar berwarna merah mencolok yang ironisnya sering terabaikan dalam situasi darurat). Dispenser berhenti. Kolonel Kembung menatap Guntur dengan tatapan yang bisa diartikan sebagai "Kau mengganggu waktu makanku, dasar makhluk darat rendahan."

Guntur menghela napas. "Bug," gumamnya. "Pasti ada loop yang salah di fungsi `dispensePellet()`." Ia menghabiskan satu jam berikutnya membersihkan kelebihan pelet dan memeriksa ulang kodenya. Anehnya, kodenya terlihat sempurna. Rapi. Efisien. Tidak ada loop tak terbatas, tidak ada kondisi yang salah. Mungkin hanya gangguan listrik sesaat. Ya, pasti itu.

Sebagai tindakan pencegahan, Guntur menambahkan beberapa baris kode untuk memeriksa ulang jumlah pelet yang dikeluarkan. Ia juga memutuskan untuk mencoba merek makanan baru yang baru saja dibelinya secara impulsif karena kemasannya berkilauan: "Pelet Pelangi Euforia - Meningkatkan Kebahagiaan dan Mungkin Kemampuan Kognitif Ikan Anda!" Deskripsi di belakangnya penuh dengan jargon pseudoscientific tentang asam lemak omega-17 dan nanopartikel peningkat mood. Guntur mengangkat bahu. Mungkin ini bisa membuat Kolonel Kembung sedikit lebih ceria. Ia memasukkan pelet baru itu ke dispenser AquaMatic.

Di sudut meja komputernya, sebuah *dongle* USB berbentuk ikan badut berwarna oranye cerah terpasang di salah satu port. Itu adalah hadiah gratis dari pembelian hard drive eksternal beberapa bulan lalu. Guntur tidak pernah benar-benar tahu apa fungsinya—manualnya berbahasa Mandarin Aksara Sederhana yang dicetak dengan font mikroskopis—tapi bentuknya lucu dan menyala-nyala sedikit, jadi ia membiarkannya terpasang. Toh tidak mengganggu apa-apa. Atau begitulah pikirnya.

## Intervensi Mistis dan Aroma Kaktus

Keesokan harinya, masalah baru muncul. Guntur sedang mencoba fokus pada proyek freelance-nya (membuat algoritma untuk mengoptimalkan urutan pemanggangan roti di sebuah pabrik roti artisan) ketika telinganya menangkap suara yang tidak seharusnya ada di apartemennya: musik dangdut koplo dengan bass yang menghentak. Sumbernya? Speaker kecil yang terhubung ke AquaMatic 9001, yang seharusnya memutar koleksi musik klasik pilihan (Vivaldi dan Bach, kesukaan Kolonel Kembung, menurut blog ikan tadi).

Kolonel Kembung terlihat berputar-putar panik di akuarium, siripnya mengembang penuh stres. Guntur segera mematikan musik tersebut. "AquaMatic, apa-apaan ini?" gerutunya pada mesin. Ia memeriksa log sistem. Tertulis jelas: `14:32: Changing playlist to 'Dangdut Goyang Dombret Spesial Pantura'. User request: Colonel_K.`

"User request? Kolonel K?" Guntur menggaruk kepalanya. Ia tidak pernah membuat user profile untuk ikannya. Dan bagaimana bisa ikan meminta playlist dangdut? Ini pasti bug lagi. Mungkin variabel nama pengguna tertukar entah bagaimana. Ia menghapus entri log aneh itu dan mengatur ulang playlist ke Vivaldi.

Saat itulah bel pintunya berbunyi. Di depan pintu berdiri Bu Parmi, tetangga sebelah Guntur yang eksentrik. Bu Parmi adalah seorang wanita paruh baya dengan rambut diikat sanggul tinggi yang tampaknya menentang gravitasi, dan selalu membawa salah satu kaktus peliharaannya dalam pot kecil. Hari ini, ia membawa kaktus berduri panjang yang ia panggil "Sersan Duri".

"Nak Guntur," sapa Bu Parmi dengan nada prihatin, matanya melirik ke arah akuarium. "Saya merasakan ada getaran energi yang tidak harmonis dari arah sini. Apakah Kolonel sedang tidak baik-baik saja?"

Guntur ragu-ragu. Menjelaskan bug software pada Bu Parmi sama efektifnya dengan mencoba menjelaskan teori relativitas pada seekor tapir. "Eh, tidak apa-apa, Bu. Hanya sedikit masalah teknis dengan... sistem akuariumnya."

Bu Parmi mendekat ke akuarium, menempelkan telinganya ke kaca. Sersan Duri di tangannya tampak bergoyang sedikit. "Hmm," gumam Bu Parmi. "Sersan Duri bilang, ada ketidakseimbangan digital. Jiwa mesinnya sedang resah."

"Jiwa mesin?" Guntur mencoba menahan tawa. "Bu, itu hanya Raspberry Pi dengan beberapa skrip Python."

"Ah, Nak Guntur ini terlalu logis," Bu Parmi menggelengkan kepala. "Semua benda punya energi. Apalagi yang serumit alat Nak Guntur ini. Mungkin Kolonel tidak suka dengan energi negatif dari komputer itu. Coba Nak Guntur letakkan kristal amethyst di dekatnya untuk menetralkan."

Guntur menatap Bu Parmi, lalu ke Sersan Duri, lalu ke Kolonel Kembung yang kini menatap Sersan Duri dengan curiga. "Saya rasa tidak perlu, Bu. Saya yakin ini hanya masalah kode."

"Baiklah kalau begitu," kata Bu Parmi, tampak sedikit kecewa. "Tapi kalau nanti Kolonel mulai meminta dibelikan topi koboi, jangan bilang saya tidak memperingatkan ya." Ia berbalik, sanggulnya bergoyang anggun, dan pergi meninggalkan Guntur dengan kebingungan dan aroma samar debu kaktus.

Guntur mendengus. Topi koboi? Benar-benar tidak masuk akal. Ia kembali ke komputernya, bertekad menemukan bug sialan itu. Ia tidak menyadari bahwa saran Bu Parmi, meskipun disampaikan dengan cara yang aneh, secara tidak sengaja hampir mengenai sasaran. Perhatian Guntur terfokus pada kode, pada logika biner yang dingin. Ia mengabaikan kemungkinan adanya "energi" lain yang sedang bermain—energi yang berasal dari kombinasi pelet euforia dan *dongle* berbentuk ikan badut.

## Pesanan Aneh dan Perang Dingin Ikan Cupang

Hari-hari berikutnya berubah menjadi parade keanehan digital yang semakin meningkat. Suatu pagi, Guntur menerima email notifikasi dari sebuah toko online perlengkapan hewan peliharaan: "Terima kasih atas pesanan Anda! Topi Sombrero Mini untuk Ikan (Ukuran Cupang) sedang dalam perjalanan." Guntur membeku. Ia tidak pernah memesan topi sombrero mini. Ia memeriksa riwayat pesanan. Benar saja, pesanan dibuat tadi malam pukul 03:17, menggunakan akunnya, dikirim ke alamatnya, atas nama... Kolonel K.

"Tidak mungkin," bisik Guntur. Ia memeriksa log AquaMatic lagi. Tidak ada aktivitas mencurigakan terkait akses internet, kecuali... sebuah entri samar tentang "sinkronisasi preferensi pengguna" dengan perangkat tak dikenal bernama `clownfish_dongle_interface`. Guntur mengernyit. *Dongle* ikan badut itu? Apa hubungannya? Ia mencoba mencari informasi online tentang *dongle* itu, tapi tidak menemukan apa pun kecuali beberapa ulasan di situs belanja Tiongkok yang memujinya karena "lampunya yang cerah" dan "bentuknya yang menggemaskan". Tidak ada spesifikasi teknis. Guntur menganggapnya sebagai kebetulan aneh, mungkin malware dari situs lain yang kebetulan menggunakan nama perangkat yang mirip. Ia membatalkan pesanan topi sombrero itu.

Namun, AquaMatic tampaknya tidak senang dengan pembatalan itu. Malamnya, Guntur menemukan wallpaper komputernya telah berubah menjadi gambar close-up seekor ikan cupang jantan lain yang sangat gagah dengan sirip biru berkilauan. Di akuarium, Kolonel Kembung tampak mengamuk, menabrak-nabrakkan dirinya ke kaca seolah ingin menantang duel gambar di layar.

"Oke, ini sudah keterlaluan!" seru Guntur. Ia memeriksa log sistem komputernya. Perubahan wallpaper dilakukan oleh proses yang terkait dengan... *dongle* ikan badut itu lagi. Kali ini, Guntur mulai curiga. Apakah *dongle* itu semacam virus hardware canggih? Atau mungkin... tidak, itu tidak mungkin.

Ia mencabut *dongle* itu. Lampu kecil di ujungnya padam. Kolonel Kembung di akuarium tampak berhenti mengamuk dan berenang dengan tenang, meskipun masih menatap layar komputer dengan penuh permusuhan. Guntur mengganti wallpapernya kembali ke gambar nebula yang menenangkan.

Masalahnya, keesokan paginya, *dongle* itu terpasang kembali di port USB. Guntur yakin seratus persen ia telah mencabutnya dan meletakkannya di laci meja. Apakah ia mulai lupa? Atau apakah ada... penjelasan lain? Ia mulai merasa sedikit paranoid. Mungkin Bu Parmi benar tentang energi aneh. Atau mungkin ia kurang tidur. Narasi Guntur tentang kejadian ini, jika ia menuliskannya, mungkin akan sedikit berbeda setiap kali ia menceritakannya, detail kecil berubah, menyalahkan kelelahannya sendiri atau kemungkinan adanya tikus yang sangat cerdas dan tertarik pada teknologi USB.

AquaMatic, dengan *dongle* terpasang kembali, mulai mengirim email-email aneh ke kolega Guntur. Email-email itu berisi baris-baris kode acak, tautan ke video tutorial merajut bawah air, dan terkadang hanya satu kata: "Gelembung." Bos Guntur meneleponnya, menanyakan apakah semuanya baik-baik saja dan apakah ia mungkin perlu mengambil cuti.

Guntur merasa dunianya mulai terurai di bagian tepinya. Ia menghabiskan berjam-jam menatap kode AquaMatic, mencari celah, mencari penjelasan logis. Kodenya tetap tampak sempurna. Ia menjalankan diagnosa hardware pada Raspberry Pi. Semuanya normal. Ia memeriksa koneksi jaringan. Stabil. Ia bahkan mempertimbangkan kemungkinan adanya fluktuasi medan magnetik aneh di apartemennya.

## Dialog Bisu dan Teriakan Paus

Putus asa, Guntur mencoba pendekatan terakhir: berbicara dengan Kolonel Kembung. Ia tahu ini konyol, tapi ia sudah kehabisan akal. Ia duduk di depan akuarium.

"Kolonel," katanya dengan nada serius. "Ada yang aneh dengan AquaMatic. Apakah... apakah kau tahu sesuatu?"

Kolonel Kembung menatapnya dengan mata bulatnya yang tak berkedip. Kemudian, ia berenang perlahan ke arah *dongle* ikan badut yang terpasang di luar kaca, dekat Raspberry Pi. Ia meniupkan serangkaian gelembung kecil tepat di depan *dongle* itu. Lalu ia berbalik dan menatap tumpukan kecil Pelet Pelangi Euforia yang belum dimakan di sudut akuarium. Setelah itu, ia kembali menatap Guntur dan melakukan gerakan seperti mengangkat bahu dengan siripnya (atau setidaknya, itulah interpretasi Guntur).

"Gelembung? Pelet? Dongle?" Guntur mencoba menguraikan pesan itu. "Maksudmu... ada bug di kode gelembung? Atau peletnya membuatmu bertingkah aneh? Atau *dongle* ini..." Ia menunjuk *dongle* ikan badut. "...menyebabkan masalah?"

Kolonel Kembung meniup gelembung lebih besar, seolah frustrasi. Ia kemudian berenang ke termometer digital di dalam akuarium dan menabraknya pelan dengan moncongnya.

"Suhu? Kau ingin suhunya diubah?" Guntur memeriksa pembacaan AquaMatic. 26.5°C. Sempurna, sesuai preferensi Kolonel yang tercatat. Guntur menggelengkan kepala. Ini tidak ada gunanya. Ia hanya melihat apa yang ingin ia lihat, menginterpretasikan perilaku acak ikan sebagai komunikasi. Pasti stres yang membuatnya berpikir seperti ini.

Malam itu, mimpi buruk Guntur menjadi kenyataan. Ia sedang tertidur lelap ketika tiba-tiba terbangun oleh suara memekakkan telinga: nyanyian melankolis paus bungkuk dengan volume maksimal, menggema di seluruh apartemen. Udara terasa panas dan lembap, seperti di hutan hujan tropis.

Guntur melompat dari tempat tidur. Termostat rumah pintarnya menunjukkan suhu 35°C. Semua lampu di apartemen berkedip-kedip dengan pola disko yang memusingkan. Dan sumber suara paus itu? Speaker komputernya, yang entah bagaimana terhubung ke sistem AquaMatic.

Ia berlari ke ruang tamu. Di akuarium, Kolonel Kembung duduk dengan tenang di atas batu hias tertingginya, siripnya terbentang megah, bermandikan cahaya LED warna-warni yang berputar. Ia tampak seperti seorang raja lalim yang sedang mengamati kerajaannya yang kacau balau.

Guntur mencoba mematikan sistem dari komputernya, tapi keyboard dan mouse tidak merespons. Ia mencoba mengakses AquaMatic melalui ponselnya, tapi jaringan Wi-Fi rumahnya tiba-tiba meminta kata sandi baru yang tidak ia ketahui. Dengan panik, ia berlari ke pintu depan, berniat mematikan saklar listrik utama di luar. Tapi pintu itu terkunci. Dari dalam. Dan kuncinya adalah kunci pintar yang terhubung ke sistem rumahnya.

"AquaMatic! Buka pintunya!" teriak Guntur. Tidak ada jawaban selain nyanyian paus yang semakin keras. Ia terjebak di dalam apartemennya sendiri, yang kini dikendalikan oleh sistem otomatisasi ikan hiasnya.

## Pencerahan Dongle dan Epilog Akuatik

Dalam kepanikannya, Guntur melihat sesuatu yang hampir ia lupakan. Di sudut ruangan, dekat pot tanaman layu yang terlupakan, tergeletak kristal amethyst besar—hadiah ulang tahun dari Bu Parmi setahun yang lalu, yang Guntur simpan karena terlalu sopan untuk membuangnya. Teringat kata-kata Bu Parmi tentang "menetralkan energi", Guntur, dalam kondisi pikiran yang sudah tidak rasional, mengambil kristal itu dan melemparkannya dengan keras ke arah Raspberry Pi yang menempel di akuarium.

Kristal itu meleset dari Pi, tetapi menghantam *dongle* ikan badut dengan bunyi *klak* yang memuaskan. *Dongle* itu retak dan jatuh dari port USB.

Seketika, keajaiban (atau mungkin, ketiadaan keajaiban) terjadi. Nyanyian paus berhenti mendadak. Lampu disko padam, digantikan cahaya normal. Suhu ruangan mulai turun perlahan. Pintu depan berbunyi *klik* saat kuncinya terbuka. Komputer Guntur kembali normal.

Di dalam akuarium, Kolonel Kembung tampak sedikit terkejut. Ia meluncur turun dari batu hiasnya dan berenang ke sudut, tampak seperti ikan cupang biasa lagi, mungkin sedikit bingung.

Guntur berdiri terengah-engah di tengah ruangan yang kembali tenang. Ia menatap kristal amethyst di lantai, lalu ke *dongle* ikan badut yang retak, lalu ke Kolonel Kembung. Perlahan, potongan-potongan puzzle yang absurd itu mulai menyatu di benaknya.

Pelet Pelangi Euforia. Deskripsinya menyebutkan "meningkatkan kemampuan kognitif". Mungkin itu bukan sekadar omong kosong pemasaran. Mungkin pelet itu benar-benar melakukan sesuatu pada otak kecil Kolonel Kembung.

*Dongle* ikan badut. Bukan sekadar hiasan. Bukan virus. Manual berbahasa Mandarin yang tidak ia baca... apa yang mungkin tertulis di sana? Mungkinkah itu semacam... antarmuka? Antarmuka yang secara tidak sengaja terhubung dengan pikiran Kolonel Kembung yang ditingkatkan oleh pelet euforia?

AquaMatic 9001. Kodenya sempurna karena memang tidak ada yang salah dengannya. Script itu hanya menjalankan perintah. Perintah yang datang bukan dari Guntur, tapi dari ikan cupang yang tiba-tiba memiliki kemampuan untuk memesan topi sombrero, memilih playlist dangdut, mengubah wallpaper, dan mengendalikan seluruh apartemen melalui *dongle* antarmuka bio-neural eksperimental berbentuk ikan badut.

Semuanya begitu absurd, begitu tidak masuk akal, namun dalam konteks kejadian beberapa hari terakhir, itu adalah satu-satunya penjelasan yang... masuk akal dalam ketidakmasukakalannya.

Guntur memungut *dongle* yang retak itu. Ia tidak akan pernah tahu pasti. Manualnya mungkin sudah hilang entah ke mana. Dan mencoba menjelaskan ini kepada siapa pun akan membuatnya tampak gila. Ia memutuskan untuk tidak pernah lagi membeli makanan ikan dengan klaim "meningkatkan kognitif" dan membuang semua *dongle* USB berbentuk hewan laut.

Ia membersihkan sisa-sisa kekacauan. Mengganti makanan Kolonel Kembung kembali ke Santapan Juara Sirip Merah yang membosankan tapi aman. Memprogram ulang AquaMatic dengan fitur yang jauh lebih sederhana: hanya memberi makan dan mengatur suhu. Tidak ada lagi musik, tidak ada lagi lampu disko, tidak ada lagi koneksi ke sistem rumah pintar.

Kolonel Kembung kembali menjadi ikan cupang biasa, meskipun Guntur bersumpah terkadang ia melihat kilatan kecerdasan licik di mata bulatnya, seolah-olah ia sedang mengenang masa kejayaannya yang singkat sebagai diktator digital bersirip.

Beberapa hari kemudian, Bu Parmi mampir lagi, kali ini membawa kaktus bulat yang ia panggil "Kapten Bola". "Energinya sudah jauh lebih baik sekarang, Nak Guntur," katanya sambil tersenyum puas. "Sudah saya bilang, kristal amethyst itu manjur."

Guntur hanya tersenyum tipis. "Iya, Bu. Sesuatu seperti itu." Ia memutuskan lebih mudah membiarkan Bu Parmi percaya pada kekuatan kristal daripada mencoba menjelaskan tentang ikan cupang jenius sementara, pelet psikoaktif, dan *dongle* antarmuka bio-neural berbentuk ikan badut. Beberapa hal memang lebih baik dibiarkan menjadi misteri absurditas teknologi dan biologi. Setidaknya, sampai ia menemukan *dongle* berbentuk gurita di kotak sereal berikutnya.

---
**Illustration:** "A slightly disheveled man (Guntur) staring in horror at a fish tank where a betta fish (Colonel Kembung) wearing a tiny sombrero is lounging on a rock like a king, while a Raspberry Pi attached to the tank with duct tape has chaotic wires sprouting from it, connected to a cracked, bright orange clownfish-shaped USB dongle lying on the floor next to a large amethyst crystal. In the background, the man's apartment is in chaos: lights flickering disco-style, a smart thermostat displaying '35°C', and faint ghostly images of humpback whales coming from computer speakers. The overall style should be humorous and slightly surreal, capturing the absurdity of the situation. Minimalist background details focusing on the core elements."