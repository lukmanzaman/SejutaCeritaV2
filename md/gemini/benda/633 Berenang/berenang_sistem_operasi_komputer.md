# Kegagalan Fungsi Apung Di Kolam Tirta Bit

Kolam Renang Umum Tirta Bit bukanlah sekadar lubang besar berisi air yang diberi kaporit secara serampangan. Oh, tidak. Tirta Bit adalah puncak, atau mungkin jurang, dari rekayasa akuatik modern. Kolam ini, menurut brosur mengkilapnya yang dicetak pada kertas anti-air dengan tinta yang bisa berubah warna sesuai pH, berjalan di atas "AquaOS 7.1: Sistem Operasi Perairan Cerdas Generasi Berikutnya". Bagi sebagian orang, ini berarti pengalaman berenang yang efisien dan terpersonalisasi. Bagi sebagian lainnya, termasuk Bambang Permadi yang dijuluki 'Buffer' Overflow oleh rekan-rekan kerjanya yang kejam di divisi IT, ini berarti sumber frustrasi digital dalam bentuk cair.

Hari itu, seperti banyak hari Rabu lainnya, Bambang mencoba menaklukkan gaya dada di bawah pengawasan Profesor Gugun Gantungan. Profesor Gugun bukanlah profesor biasa; gelar PhD-nya diraih dalam bidang "Optimalisasi Algoritma Hidrodinamika Personal" dari universitas daring yang servernya berlokasi di dasar Palung Mariana (demi pendinginan alami, katanya). Gayanya mengajar lebih mirip seorang *sysadmin* yang kesal daripada instruktur renang.

"Bambang!" seru Profesor Gugun dari tepi kolam, suaranya memantul dari ubin-ubin keramik berpola *QR code* yang konon bisa dipindai untuk tips renang instan (jika ponsel Anda cukup tahan air dan sinyal Wi-Fi kolam sedang tidak *down*). "Status eksekusi gerakan tangan Anda *pending*. Sinkronisasi dengan *thread* kaki gagal total! Kode Error: 404 - Koordinasi Tidak Ditemukan!"

Bambang, yang sedang berusaha keras untuk tidak menelan setengah isi kolam, hanya bisa mengeluarkan suara mirip modem *dial-up* yang sedang sekarat. "Tapi, Prof... airnya terasa... aneh?"

"Nonsens!" bentak Gugun, mengetuk-ngetuk tablet anti-airnya dengan stylus yang ujungnya berbentuk pelampung mini. "Sensor biometrik saya menunjukkan parameter fisiologis Anda dalam batas normal, kecuali tingkat kepanikan yang sedikit di atas *threshold*. Fokus pada *input*! `execute(gerakan_tangan_dada, power=medium, timing=sync_kaki_tendang_luar)! NOW!`"

Bambang mencoba lagi. Ia menggerakkan tangannya seperti diperintahkan, mencoba menendang kakinya. Hasilnya? Ia tidak bergerak maju. Ia juga tidak tenggelam. Ia hanya... berhenti. Seolah-olah air di sekelilingnya tiba-tiba mengental menjadi jeli transparan. Ia masih bisa bernapas, tetapi anggota badannya terasa berat, terperangkap dalam matriks tak terlihat.

"Nah, kan!" gerutu Bambang dalam hati, meskipun yang keluar dari mulutnya hanya gelembung udara kecil yang naik dengan lambat secara mencurigakan. "Pasti *lag* lagi."

"Hmm," gumam Profesor Gugun, mengernyit melihat data di tabletnya. "Terdeteksi anomali viskositas lokal di sekitar *node* Bambang. Menjalankan diagnostik `AquaOS CheckDisk` pada sektor H2O Anda..."

## Insiden di Jalur Cepat dan Keluhan Pengguna Lain

Sementara Profesor Gugun sibuk dengan diagnostiknya, kekacauan mulai menyebar seperti *malware* di jaringan yang tidak aman. Di jalur cepat, seorang wanita paruh baya yang biasanya berenang gaya bebas secepat torpedo tiba-tiba mulai berputar-putar di tempat, seolah terjebak dalam *infinite loop*. Di sudut lain, seorang remaja tanggung yang sedang berlatih gaya kupu-kupu mendadak meluncur mundur dengan kecepatan impresif, menabrak dinding dengan bunyi 'pluk' yang memuaskan sekaligus mengkhawatirkan.

"Hei! Kolam ini butuh *patch*!" teriak seorang pria berkumis tebal dari jalur tengah. "Fitur 'mengapung otomatis' saya malah mengaktifkan mode 'tenggelam perlahan'! Ini melanggar SLA!"

"Tenang, tenang!" seru Profesor Gugun, mencoba mengendalikan situasi. "Ini pasti hanya *glitch* sementara! Mungkin ada *resource conflict* antara modul gaya dada Bambang dengan *background process* penyaringan klorin! Semuanya, coba `force_quit` aktivitas renang Anda dan kembali ke *default state* mengapung telentang!"

Perintah itu sama sekali tidak membantu. Wanita yang berputar malah semakin cepat putarannya. Remaja yang mundur kini terjebak di sudut, menggelepar seperti ikan yang salah *coding*. Pria berkumis malah tenggelam lebih cepat, hanya ujung kumisnya yang masih terlihat bergetar panik di permukaan.

Di tengah kepanikan yang mulai menyerupai *denial-of-service attack* pada sistem saraf kolektif perenang, muncullah Mbah Kernel. Penjaga kolam tua ini bergerak dengan ketenangan zen yang biasanya hanya ditemukan pada teknisi senior yang sudah melihat semua jenis *blue screen of death*. Ia membawa peluit perak kusam yang tergantung di lehernya dengan seutas tali kulit usang. Konon, Mbah Kernel sudah menjaga kolam ini sejak masih menggunakan sistem operasi "Air Jernih 1.0", sebuah sistem berbasis tuas dan katup manual yang legendaris karena keandalannya (dan ketidakmampuannya melakukan apa pun selain menampung air).

"Update semalam lagi," gumam Mbah Kernel pelan, lebih pada dirinya sendiri daripada orang lain. "Selalu saja ada *bug* di *release candidate*. Mereka tidak pernah belajar untuk menguji *backward compatibility* dengan benar."

Profesor Gugun mendengus. "Mbah, tolong jangan menyebarkan FUD (Fear, Uncertainty, and Doubt). Ini jelas bukan masalah *update*. Ini pasti sabotase! Mungkin dari Kolam Air Keruh Legacy Systems di seberang jalan! Saya sedang melacak alamat IP pelaku!" Fokusnya kembali ke tablet, jarinya menari liar di atas layar, mencari jejak digital penyusup di antara log suhu air dan data konsumsi kaporit.

Perhatian semua orang (yang masih bisa mengarahkan perhatian) terpusat pada teori konspirasi Profesor Gugun. Mereka membayangkan *hacker* jahat dari kolam sebelah, menyusup ke sistem AquaOS untuk mempermalukan Tirta Bit. Itu penjelasan yang jauh lebih menarik daripada sekadar *software bug* yang membosankan.

## Kode Merah di Dasar Kolam

Sementara itu, Bambang 'Buffer' Overflow, yang masih terperangkap dalam jeli air tak kasat mata, mulai panik sungguhan. Tingkat kepanikannya melampaui *threshold* Profesor Gugun dan memasuki ranah "Kernel Panic Akuatik". Dalam usahanya yang sia-sia untuk melepaskan diri, kakinya tanpa sengaja menendang keras ke bawah. Bukannya bergerak, kakinya malah mengenai sesuatu yang keras di dasar kolam. Ubin. Tapi bukan ubin biasa. Ubin ini terasa sedikit menonjol dan mengeluarkan bunyi 'klik' lembut saat ditekan.

Seketika, layar raksasa di dinding ujung kolam, yang biasanya menampilkan iklan minuman isotonik atau skor pertandingan polo air antar-kecamatan, menyala merah terang. Teks putih besar muncul:

`!!! AQUAOS CRITICAL ERROR !!!`
`EXCEPTION CODE: 0x00F10A7 (Floating Point Precision Error)`
`LOCATION: POOL COORDINATE [3.1415, 2.7182] - NEAR USER 'BAMBANG_OFLOW'`
`ATTEMPTING GRACEFUL SHUTDOWN FAILED.`
`INITIATE EMERGENCY SURFACE PROTOCOL? (Y/N)_`

Kursor berkedip-kedip mengancam di sebelah '(Y/N)\_'. Kolam yang tadinya hanya 'glitchy' kini mulai bergolak hebat. Air beriak dengan pola-pola aneh yang menyerupai artefak grafis pada kartu video yang rusak. Pusaran-pusaran kecil mulai terbentuk di tempat-tempat acak. Suara dengung rendah memenuhi udara.

"Ini buruk!" pekik Profesor Gugun, akhirnya melepaskan pandangannya dari tablet. "Ini *system crash*! Semuanya, `CTRL+ALT+DEL`! Lakukan apa saja!"

Tapi terlambat. Air sudah mulai terasa menarik para perenang ke bawah. Wanita yang berputar kini tertarik ke pusaran terdekat. Remaja di sudut mulai tersedot filter pembuangan. Bahkan kumis pria itu sudah hilang sepenuhnya.

Di tengah kekacauan total itulah Mbah Kernel mengangkat peluit peraknya ke bibir. Ia menarik napas dalam, lalu meniupnya. Bukan suara peluit biasa yang keluar, melainkan nada tinggi, jernih, dan beresonansi aneh yang seolah menembus kebisingan. Percikan cahaya biru lembut keluar dari ujung peluit.

Terdengar bunyi 'KLAK!' mekanis yang keras, seolah sebuah saklar raksasa baru saja dipindahkan di suatu tempat di ruang mesin kolam.

Dan kemudian... sunyi.

Air kembali tenang seketika. Riak-riak aneh menghilang. Pusaran lenyap. Para perenang yang tadinya ditarik ke bawah tiba-tiba terdorong ke permukaan. Bambang merasakan jeli tak kasat mata yang memerangkapnya lenyap, dan ia terlempar dengan keras ke tepi kolam, terbatuk-batuk mengeluarkan air (dan mungkin beberapa baris kode error).

## Patch Notes dan Gaya Punggung Tak Terduga

Para perenang yang basah kuyup dan terguncang berkumpul di tepi kolam, menatap Mbah Kernel dengan campuran rasa takut dan terima kasih. Profesor Gugun memeriksa tabletnya dengan panik. "Sistem... sistem kembali normal. Log menunjukkan... *unexpected hard reset*?"

Mbah Kernel menyeka peluitnya dengan kain lap yang entah diambil dari mana. "Ini Kunci Induk Warisan," jelasnya dengan tenang. "Dibuat oleh pengembang AquaOS pertama, kalau-kalau sistemnya jadi terlalu pintar untuk kebaikannya sendiri. Satu tiupan, *reboot* paksa dari level *firmware*."

Profesor Gugun tampak tidak yakin. "Pasti hanya kebetulan. Mungkin ada *power surge* yang memicu *reset*." Ia menolak mengakui bahwa peluit analog kuno bisa mengalahkan sistem operasi bernilai miliaran rupiah.

Bambang, setelah berhasil mengatur napasnya, mencoba berdiri. Anehnya, ia merasa berbeda. Rasa kaku dan kikuk di air yang selama ini menghantuinya seolah lenyap. Iseng, ia menceburkan diri kembali ke kolam. Tanpa berpikir, tubuhnya langsung mengambil posisi telentang dan mulai melakukan gerakan gaya punggung yang sempurna dan efisien. Ia meluncur mulus di air, sesuatu yang sebelumnya mustahil ia lakukan.

"Luar biasa!" seru Profesor Gugun, lupa sejenak pada egonya yang terluka. "Data telemetri Anda menunjukkan efisiensi gaya punggung 98.7%! Bagaimana Anda melakukannya?"

Bambang hanya bisa mengangkat bahu saat ia meluncur melewati Mbah Kernel. "Tidak tahu, Prof. Rasanya... otomatis?"

Mbah Kernel tersenyum tipis, senyum seseorang yang tahu lebih banyak daripada yang ia katakan. Apakah peluit itu hanya melakukan *reset*, atau apakah ia diam-diam meng-install *patch* pribadi untuk 'memperbaiki' bug Bambang? Mengingat pengalaman traumatisnya dan keadaan 'setengah beku' saat kejadian, kesaksian Bambang tentang apa yang sebenarnya terjadi di dasar kolam sangat tidak bisa diandalkan.

Beberapa jam kemudian, sebuah notifikasi kecil muncul di sudut layar raksasa kolam, di bawah iklan minuman isotonik terbaru:

`AquaOS 7.1.1 - Patch Notes:`
`- Memperbaiki bug minor kalkulasi daya apung yang menyebabkan anomali viskositas sporadis.`
`- Memperbaiki isu sinkronisasi thread gerakan multi-gaya.`
`- Menghapus modul 'Mengapung Otomatis' (Deprecated).`
`- [BARU] Memperkenalkan fitur eksperimental 'Auto-Backstroke Recovery' untuk pengguna yang mengalami peristiwa submersi berulang.`
`- Peningkatan stabilitas sistem secara keseluruhan.`

Profesor Gugun membaca catatan itu dengan kening berkerut, sementara Bambang terus melatih gaya punggung barunya yang misterius. Mbah Kernel? Ia kembali menyapu lantai di sekitar loker, yang baru saja mendapat *update firmware* dan kini membutuhkan pemindaian retina serta sampel DNA untuk membuka pintu. Semuanya kembali normal di Kolam Renang Tirta Bit. Atau setidaknya, senormal mungkin di tempat di mana berenang lebih terasa seperti men-debug kode program yang ditulis oleh gurita mabuk.

---
**Illustration:** "Eccentric swimming instructor with thick glasses and an antenna swim cap standing poolside, holding a waterproof tablet displaying error codes. In the pool, a panicked beginner swimmer is partially frozen in digitally glitching water ripples, while an old pool janitor blows a mysterious silver whistle emitting soft blue sparks. Absurd, humorous, slightly chaotic scene. Digital art style."