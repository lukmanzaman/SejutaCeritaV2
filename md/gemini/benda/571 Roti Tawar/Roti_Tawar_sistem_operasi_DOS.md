# Kasus Krusial Renyah di Terminal C

## Departemen yang Lebih Baik Dilupakan

Di sebuah sudut kota metropolitan yang sibuk dengan kesibukannya sendiri—yang sebagian besar melibatkan antrean panjang untuk kopi terlalu mahal dan perdebatan sengit tentang penempatan koma—tersembunyi sebuah bangunan pemerintah yang sengaja dirancang agar tidak mencolok. Saking tidak mencoloknya, banyak merpati bahkan menolak untuk hinggap di atapnya, mungkin karena merasa bangunan itu terlalu depresif bahkan untuk standar unggas perkotaan. Di lantai empat setengah (jangan tanya kenapa ada lantai setengah; peraturan zonasi kota adalah labirin birokrasi yang lebih rumit dari sirkuit tercetak), bersemayamlah kantor Departemen Validasi Karbohidrat dan Komputasi Arkais, atau DVKKA.

Tugas utama DVKKA, sejauh yang bisa dipahami oleh segelintir orang yang peduli (dan jumlahnya bisa dihitung dengan jari satu tangan seorang tukang kayu yang ceroboh), adalah memastikan bahwa setiap lembar roti tawar yang diproduksi di wilayah yurisdiksinya memenuhi standar tekstur, kepadatan remah, dan—ini bagian yang paling membingungkan—kompatibilitas data laten. Ya, Anda tidak salah baca. Kompatibilitas data laten.

Barnabas Pungkasan adalah roda penggerak kecil tapi berdedikasi di mesin birokrasi DVKKA. Dedikasi Barnabas sering disalahartikan sebagai kurangnya imajinasi, yang sebenarnya tidak sepenuhnya salah. Rutinitas hariannya melibatkan duduk di depan Mesin Verifikasi Roti Model 7 (MVR-7), sebuah artefak komputasi berwarna krem pudar yang masih setia menjalankan sistem operasi DOS. Tugasnya: memasukkan sampel roti tawar ke dalam slot khusus MVR-7 (yang mencurigakan mirip *floppy disk drive* 5.25 inci yang dimodifikasi), mengetikkan serangkaian perintah kriptik seperti `VALIDATE C:\ROTI\SAMPEL01.TW /TEXTURE:SOFT /CRUMB:FINE`, dan menunggu layar hijau fosfor menampilkan pesan `VALIDASI OK`.

Barnabas selalu membawa dua benda penting: sebuah disket 3.5 inci berisi salinan cadangan *driver* MVR-7 (yang tidak pernah berfungsi) dan sepotong roti tawar darurat di saku jasnya yang agak kusut, "untuk kalibrasi mendadak," katanya kepada siapa saja yang (tidak) bertanya.

Atasannya, Agnesia Lenting, memandang seluruh operasi DVKKA dengan tingkat sinisme yang biasanya hanya dimiliki oleh filsuf yang baru saja membaca tagihan kartu kredit mereka. Agnesia menghabiskan sebagian besar waktunya merencanakan kedai kopi impiannya, lengkap dengan menu bertema teknologi usang seperti "Espresso Blue Screen of Death" dan "Latte Art Command Prompt". Baginya, MVR-7 adalah monumen kebodohan birokrasi, dan Barnabas adalah pendeta setianya.

## Error yang Tidak Ada di Buku Manual

Hari itu dimulai seperti hari-hari lainnya di DVKKA: dengan aroma samar ragi dan bunyi *beep* monoton dari MVR-7. Barnabas sedang memproses kiriman roti tawar dari "Pabrik Roti Gandum Mas Sentosa", sebuah produsen lokal yang terkenal dengan roti tawarnya yang konsisten membosankan.

Lembar pertama, `VALIDASI OK`. Lembar kedua, `VALIDASI OK`. Lembar ketiga... MVR-7 mengeluarkan serangkaian bunyi *beep* yang tidak harmonis, seperti modem *dial-up* yang sedang mengalami krisis paruh baya. Lalu, layar hijau menampilkan pesan yang belum pernah dilihat Barnabas sebelumnya:

`C:\ROTI>VALIDATE C:\ROTI\SAMPEL03.TW /TEXTURE:SOFT /CRUMB:FINE`
`Membaca Struktur Gluten...`
`Menganalisis Kandungan Udara...`
`ERROR 404: CRUMB NOT FOUND`
`Validasi Gagal. Abort, Retry, Fail?_`

Barnabas membeku. *Crumb Not Found?* Bagaimana mungkin sepotong roti tawar tidak memiliki remah? Itu seperti mengatakan air tidak basah atau politisi tidak pernah berjanji. Dia mencoba lagi. Hasilnya sama. Dia bahkan mengeluarkan roti tawar daruratnya dari saku, mengipas-ngipaskannya di depan MVR-7 (sebuah prosedur tidak resmi yang dia yakini bisa "menenangkan" mesin), lalu mencoba lagi sampel ketiga. Tetap `ERROR 404: CRUMB NOT FOUND`.

"Agnesia! Agnesia! Ada masalah!" panggil Barnabas, suaranya sedikit bergetar.

Agnesia muncul dari ruangannya, memegang mug bertuliskan `INSERT COFFEE DISK AND PRESS ANY KEY`. "Masalah apa lagi, Barnabas? Apa MVR-7 minta kenaikan gaji lagi?"

"Bukan, ini serius! Mesinnya bilang rotinya tidak punya remah!"

Agnesia menatap layar, lalu ke roti di slot MVR-7. "Tidak punya remah? Omong kosong. Itu roti paling standar yang pernah kulihat. Coba pukul bagian sampingnya."

Barnabas ragu-ragu. "Tapi buku manual bilang..."

"Persetan dengan buku manual! Buku manual itu mungkin ditulis di atas perkamen menggunakan tinta cumi-cumi. Pukul saja!"

Barnabas menuruti. MVR-7 mengeluarkan bunyi *clunk* yang menyedihkan, tapi pesannya tetap sama. Agnesia menghela napas panjang. "Baiklah. Situasi ini membutuhkan tindakan drastis. Kita panggil Profesor."

## Sang Profesor dan Teori Gandum Kuantum

Profesor Gembul Waskito bukanlah staf DVKKA, melainkan konsultan paruh waktu yang dipanggil hanya ketika situasi menjadi terlalu aneh bahkan untuk standar departemen itu. Profesor Gembul adalah seorang pria berperawakan... yah, gembul, dengan rambut acak-acakan yang seolah-olah baru saja berdebat sengit dengan sisir dan kalah telak. Dia memiliki teori kesayangan: bahwa roti tawar, terutama yang terbuat dari gandum kuno, menyimpan jejak "komputasi kuantum primordial" dalam struktur glutennya, dan hanya antarmuka DOS yang cukup primitif untuk tidak sengaja mengganggunya.

Setengah jam kemudian, Profesor Gembul tiba, terengah-engah, membawa tas kulit usang yang menggembung penuh dengan kabel-kabel aneh dan beberapa buku tebal berjudul seperti "DOS untuk Dummies Kuantum" dan "Semiotika Ragi".

"Ah, MVR-7 yang terhormat!" sapanya pada mesin itu. "Apa yang terjadi pada sirkuit logikamu kali ini?"

Barnabas menjelaskan error `CRUMB NOT FOUND`. Mata Profesor Gembul berbinar. "Luar biasa! Ini persis seperti yang saya prediksi dalam monograf saya yang belum terbit, 'Paradoks Pemanggang Roti Schrödinger'! Error 404, dalam konteks DOS dan validasi roti, bukanlah ketiadaan remah secara harfiah!"

Agnesia memutar matanya. "Lalu apa artinya, Profesor? Roti ini hantu?"

"Bukan, Nona Lenting! Ini berarti MVR-7 mendeteksi anomali data pada tingkat sub-atomik remah! Kemungkinan besar, roti ini bukan sekadar roti. Ini adalah... *penyimpanan data biologis*!" Profesor Gembul mendekat ke MVR-7, mengeluarkan stetoskop modifikasi dari tasnya dan menempelkannya ke *casing* mesin. "Coba perintah `CHKDSK /F C:\ROTI\SAMPEL03.TW`!" perintahnya pada Barnabas.

Barnabas mengetik dengan jari gemetar.
`CHKDSK tidak dapat dijalankan pada file roti.`
`Tipe sistem file adalah GLUTEN. Tidak didukung.`

"Aha!" seru Profesor Gembul. "Sistem file Gluten! Saya tahu itu! Coba format dengan parameter kuantum! `FORMAT A: /S /LOAF /QUANTUM:ENTANGLED`!"

"Tapi Profesor," sela Barnabas, "Slotnya bukan drive A:, dan roti ini ada di C:..."

"Detail teknis!" potong Profesor Gembul. "Intinya adalah, roti ini mungkin berisi... cetak biru alam semesta! Atau resep sup jamur yang sangat enak. Kemungkinannya tak terbatas!"

Sementara Profesor Gembul terus menggumamkan perintah DOS yang semakin absurd (`DEFRAG /ROTI /YEAST_OPTIMIZE`, `SCANDISK /SURFACETEST /CRUST_INTEGRITY`), Agnesia memperhatikan sesuatu yang lain. Petugas kebersihan departemen, Pak Bejo, yang biasanya bergerak selambat glasier yang sedang malas, tampak mondar-mandir dengan gugup di dekat pintu, sesekali melirik ke arah MVR-7 dan roti bermasalah itu.

## Klimaks di Koridor Krem

Agnesia menyipitkan matanya. Pak Bejo biasanya hanya tertarik pada noda kopi di karpet dan sisa-sisa remah *di bawah* meja, bukan remah *di dalam* mesin. Kecurigaan Agnesia terusik. Dia memberi isyarat halus pada Barnabas, tapi Barnabas terlalu sibuk mencoba menjelaskan kepada Profesor Gembul bahwa perintah `UNDELETE C:\DINOSAURUS.EGG` mungkin tidak relevan.

Tiba-tiba, Pak Bejo bergerak cepat. Dia menerjang ke arah MVR-7, tangannya terulur untuk merebut roti sampel ketiga. "Itu milik saya!" serunya, suara seraknya penuh kepanikan.

Profesor Gembul terkejut. "Milik Anda? Apakah Anda pencipta sistem file Gluten?"

Barnabas, dalam momen refleks yang didorong oleh kepatuhan buta pada prosedur (meskipun tidak ada prosedur untuk serangan petugas kebersihan terhadap sampel roti), melakukan satu-satunya hal yang terpikir olehnya. Dia mencabut disket 3.5 inci dari sakunya dan melemparkannya ke arah Pak Bejo seperti frisbee.

Disket itu melayang di udara dengan lintasan yang sama sekali tidak aerodinamis dan mengenai tombol `EJECT` pada slot MVR-7. Dengan bunyi *sproing* yang memuaskan, roti sampel ketiga terlontar keluar dari mesin, terbang melintasi ruangan dalam lengkungan parabola yang anggun, dan mendarat dengan sempurna di mug kopi Agnesia yang kebetulan kosong.

Pak Bejo tersandung kabel stetoskop Profesor Gembul dan jatuh tersungkur. Petugas keamanan, yang akhirnya terbangun oleh keributan itu (atau mungkin oleh aroma roti panggang imajiner), segera mengamankannya.

Di dalam mug Agnesia, roti itu tampak sedikit penyok. Saat Agnesia mengambilnya, sesuatu yang kecil dan keras terasa di dalamnya. Dia merobek roti itu dengan hati-hati. Terselip di antara lapisan lembut roti adalah sebuah *microfiche* kecil berwarna perak.

"Jadi," kata Agnesia datar, menatap Pak Bejo yang meronta. "Bukan komputasi kuantum, Profesor. Cuma penyelundupan data gaya kuno."

Profesor Gembul tampak kecewa sesaat, lalu wajahnya kembali cerah. "Tapi anomali yang dideteksi MVR-7! Itu pasti interferensi kuantum dari *microfiche* yang berinteraksi dengan matriks gluten! Ini lebih menarik!"

## Akibat yang Bisa Diprediksi

Pak Bejo ternyata adalah bagian dari jaringan spionase industri kecil-kecilan yang menggunakan roti tawar sebagai media pengiriman data rahasia antar perusahaan saingan pembuat biskuit. Pesan `ERROR 404: CRUMB NOT FOUND` rupanya adalah kode internal MVR-7 yang tidak sengaja dipicu oleh kepadatan tak biasa akibat adanya *microfiche* (sebuah penjelasan yang jauh lebih membosankan dari teori Profesor Gembul, tentu saja).

Agnesia mendapat pujian dari pimpinan departemen yang bahkan tidak tahu apa fungsi DVKKA sebenarnya, yang hanya membuatnya semakin ingin segera membuka kedai kopinya. Barnabas Pungkasan, karena "keberaniannya menggunakan aset departemen (disket) dalam situasi krisis", secara tak terduga dipromosikan menjadi Kepala Sub-Bagian Analisis Remah Lanjutan, sebuah posisi yang membuatnya semakin bersemangat menjalankan rutinitasnya yang monoton. Disket yang digunakannya kini dibingkai di dinding kantornya.

Profesor Gembul Waskito menerbitkan makalahnya, kini dengan judul yang direvisi: "Implikasi Interferensi Micro-Fiche pada Deteksi Pseudo-Kuantum dalam Matriks Gluten melalui Antarmuka DOS: Sebuah Studi Kasus Roti Tawar". Makalah itu tidak dibaca siapa pun, kecuali mungkin oleh beberapa program AI yang sedang bosan.

MVR-7 kembali bertugas seperti biasa, memvalidasi roti tawar dengan efisiensi yang membosankan. Dan roti sampel ketiga yang menjadi pusat kekacauan? Dalam kebingungan setelah penangkapan Pak Bejo, Barnabas, yang merasa lapar setelah semua kegembiraan itu, tanpa sadar memakannya sebagai camilan sore. Nasib *microfiche* itu tetap menjadi misteri kecil yang tidak penting, mungkin berakhir di tempat yang sama seperti ambisi Agnesia yang belum terwujud. Dunia terus berputar, dan di DVKKA, roti tawar terus divalidasi, satu perintah DOS pada satu waktu.

---
**Illustration:** "A cluttered, dimly lit government office in retro-futuristic style. A man in a slightly-too-small, beige suit (Barnabas) nervously holds a 3.5-inch floppy disk like a frisbee, caught mid-throw. An old, bulky, beige computer tower with a glowing green text screen (MVR-7) has just ejected a slice of white bread from its modified floppy drive slot; the bread is flying through the air towards an exasperated woman (Agnesia) holding a coffee mug with `INSERT COFFEE DISK` printed on it. A disheveled, portly professor (Gembul) with wild hair is gesturing wildly at the computer screen with a modified stethoscope. A janitor (Pak Bejo) is seen stumbling over cables in the background. Style: Humorous, absurd, slightly grungy, detailed cartoonish realism."