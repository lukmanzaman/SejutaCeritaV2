# Insiden Kertas Kado Bermotor di Lorong Tiga Belas Setengah

## Prolog: Ambisi yang Terlalu Berminyak

Guntur Pranaja adalah seorang pria yang percaya bahwa puncak evolusi manusia bukanlah kemampuan berjalan tegak, melainkan kemampuan untuk tidak berjalan sama sekali. Baginya, setiap langkah yang tidak perlu adalah pemborosan energi kinetik yang bisa dialokasikan untuk aktivitas yang jauh lebih mulia, seperti merenungkan pola awan kumulonimbus atau mencari tahu mengapa kucing tetangga selalu menatapnya seolah ia berutang royalti atas eksistensinya.

Sebagai seorang programmer lepas yang lebih sering *lepas* dari pekerjaan daripada mengerjakannya, Guntur memiliki banyak waktu luang dan sedikit ambisi duniawi, kecuali satu: mencapai nirwana stasis personal. Dan jalan menuju nirwana itu, ironisnya, membutuhkan pergerakan – pergerakan yang diotomatisasi, tentu saja.

Proyek terbarunya, yang lahir di antara remah-remah keripik singkong dan tumpukan kabel data yang menyerupai sarang ular piton digital, adalah "Roda Otomatis Guntur_v3.14". Nama itu terdengar mengesankan, setidaknya bagi Guntur sendiri. Pada dasarnya, itu adalah sepasang sepatu roda bekas yang ia beli dari lapak daring dengan deskripsi "kondisi 90%, sedikit lecet karena pernah dipakai kabur dari kejaran petugas pajak". Guntur kemudian memodifikasinya dengan motor listrik kecil, baterai lithium-ion yang meragukan, dan sebuah Raspberry Pi Zero W yang menjalankan script Python hasil karyanya sendiri.

Tujuan utama script tersebut? Sederhana: mengantarkannya dari pintu depan rumahnya di Komplek Perumahan Harmoni Semu ke Warung Pojok Mak Iti, yang terletak tepat 157.8 meter (menurut perhitungan laser Guntur yang dipinjam dari mainan keponakannya) di ujung jalan, untuk membeli pasokan kerupuk udang cap "Hiu Tersenyum" kesukaannya. Script itu seharusnya menghitung rute terpendek, menghindari rintangan standar seperti pot bunga dan sepeda anak-anak, lalu kembali lagi. Sempurna. Setidaknya, di atas kertas. Atau lebih tepatnya, di layar monitor Guntur yang sedikit berkedip.

Masalahnya dimulai pada suatu Selasa sore yang cerah dan membosankan, ketika Guntur sedang melakukan *debugging* sambil menikmati hidangan favoritnya: pecel lele dengan ekstra saus kacang. Dalam momen krusial saat ia mencoba memperbaiki logika `if obstacle == cat then divert_aggressively()`, setetes saus kacang yang khianat, kental dan penuh ambisi, mendarat tepat di atas *motherboard* sepatu roda sebelah kanan. Guntur, dengan tingkat kebersihan seorang badak yang baru mandi lumpur, hanya mengelapnya asal-asalan dengan ujung kaosnya yang sudah bermotif abstrak bekas noda kopi dan saus sambal. "Ah, paling juga jadi isolator alami," gumamnya, sebuah kesimpulan teknis yang akan segera menghantuinya. Detail kecil ini, seperti saus kacang pada sirkuit, seringkali memiliki konsekuensi yang jauh lebih besar dan lengket dari yang diperkirakan.

## Babak Satu: Peluncuran Perdana dan Penyimpangan Geometris

Dengan sepatu roda terpasang (agak miring) di kakinya yang terbungkus kaus kaki belang-belang, Guntur berdiri di teras rumahnya, siap untuk uji coba perdana. Ponsel di tangannya menampilkan antarmuka sederhana yang ia rancang: satu tombol besar berwarna merah bertuliskan "GO!".

"Baiklah, Roda Otomatis Guntur_v3.14," Guntur berbicara pada sepatunya, kebiasaan yang ia kembangkan setelah terlalu lama berinteraksi dengan kode daripada manusia. "Tunjukkan pada dunia – atau setidaknya pada Mak Iti – kekuatan otomatisasi!"

Ia menekan tombol "GO!".

Untuk sepersekian detik, tidak terjadi apa-apa. Kemudian, dengan suara mendengung mirip nyamuk obesitas, sepatu roda itu mulai bergerak. Pelan pada awalnya, lalu semakin cepat. Guntur, yang keseimbangannya lebih mirip flamingo mabuk di atas trampolin, terhuyung-huyung.

"Oke, oke, sedikit terlalu antusias," gumamnya, mencoba menjaga keseimbangan. "Script, aktivasi protokol 'Santai Kayak di Pantai'!"

Tentu saja, tidak ada protokol bernama "Santai Kayak di Pantai" dalam scriptnya. Yang ada hanyalah serangkaian perintah `move_forward()` dan `check_distance()` yang ditulis Guntur saat setengah tertidur. Sepatu roda itu, tampaknya mengabaikan teriakan panik penciptanya, terus melaju.

Namun, alih-alih mengambil rute lurus yang efisien ke warung Mak Iti, sepatu roda itu tiba-tiba berbelok tajam ke kiri, hampir membuat Guntur menabrak tempat sampah Pak RT yang penuh misteri (tidak ada yang tahu apa isinya, tapi baunya seperti kaus kaki bekas dan ambisi politik yang gagal).

"Hei! Warungnya di kanan!" seru Guntur. "Apa kau buta arah? Atau jangan-jangan saus kacang itu…"

Sepatu roda itu, seolah tersinggung, berbelok lagi dengan sudut 93.7 derajat (sangat presisi, Guntur mencatat dalam hati dengan sedikit bangga sekaligus ngeri), membawanya meluncur mulus melintasi halaman rumput Bu Retno Wulandari.

## Babak Dua: Kemurkaan Sang Katalogisator

Retno Wulandari adalah pensiunan pustakawan yang memandang dunia sebagai sebuah sistem katalog raksasa yang menunggu untuk diorganisir. Baginya, kekacauan adalah dosa kardinal, dan ketidakteraturan adalah musuh peradaban. Hobinya bukan merajut atau berkebun biasa; ia mengatalogkan. Semuanya. Mulai dari jenis awan yang melintas di atas komplek (dengan sub-kategori bentuk dan kecepatan angin), hingga jumlah kerikil di jalan setapak depan rumahnya (diperbarui setiap hari Minggu pukul 07:00 pagi).

Saat Roda Otomatis Guntur_v3.14 melintas tanpa izin di atas halaman rumputnya yang terawat sempurna (setiap helai rumput dikatalogkan berdasarkan panjang dan tingkat kehijauan), Bu Retno sedang berada di tengah proyek ambisiusnya: mengatalogkan populasi semut di petak bunga marigold kesayangannya. Ia melakukannya dengan kaca pembesar antik warisan kakek buyutnya (seorang ahli entomologi eksentrik yang percaya semut adalah mata-mata kerajaan jamur) dan buku catatan tebal bersampul kulit imitasi.

"Spesies: *Tapinoma melanocephalum*. Jumlah: Tujuh belas. Aktivitas: Menggotong remah biskuit tak teridentifikasi. Koordinat: Sektor Gama-7, Kuadran Marigold..." gumam Bu Retno, saat bayangan Guntur yang meluncur tak terkendali melintas di atasnya.

Deru motor listrik kecil dan teriakan panik Guntur ("Belok kanan, bodoh! KANAN!") mengoyak ketenangan katalogisasinya. Bu Retno mendongak, kacamatanya melorot ke ujung hidung. Matanya menyipit melihat Guntur yang melesat, meninggalkan jejak roda tipis di rumputnya yang suci.

"PRANAJA!" Suara Bu Retno melengking, setajam jarum katalog yang baru diasah. "Pelanggaran Zona Hijau Terkatalog Nomor 7B! Penyusupan tanpa otorisasi ke Habitat Semut Spesies *Tapinoma*! Ini... ini... KEKACAUAN ALGORITMIK!"

Guntur, yang saat itu sedang berusaha menghindari patung taman berbentuk gnome pemancing ikan milik Bu Retno, hanya bisa balas berteriak, "Maaf, Bu! Scriptnya agak... independen hari ini!"

"Independen?!" Bu Retno bangkit berdiri, buku catatannya terhunus seperti perisai. "Itu anarki digital! Itu pemberontakan baris kode! Akan saya klasifikasikan sebagai Ancaman Tingkat Omega terhadap Ketertiban Komplek Harmoni Semu!"

Sementara itu, di ujung lain komplek, di pos satpam yang lebih mirip laboratorium teori konspirasi mini, Pak Broto mengamati kejadian itu melalui teropong hadiah dari majalah misteri langganannya.

## Babak Tiga: Observasi Intergalaksi Pak Broto

Pak Broto bukanlah satpam biasa. Ia percaya bahwa tugas utamanya bukanlah mencegah maling masuk, melainkan mengawasi langit dan tanah untuk tanda-tanda kedatangan "Mereka". Siapa "Mereka"? Pak Broto tidak yakin, tapi ia punya banyak teori, melibatkan alien reptilian, entitas antar-dimensi yang menyukai teh melati, dan kemungkinan bahwa burung merpati sebenarnya adalah drone pengintai yang dikendalikan oleh peradaban lumba-lumba maju.

Ketika ia melihat Guntur meluncur tak menentu di atas sepatu roda bermotornya, melintasi halaman Bu Retno dengan kecepatan dan arah yang tampaknya acak, mata Pak Broto berbinar. Ini bukan sekadar tetangga malas yang mencoba menghindari jalan kaki. Ini jelas teknologi canggih!

"Hmm," gumam Pak Broto, mencatat di buku log-nya yang penuh gambar piring terbang dan simbol aneh. "Objek Bergerak Tak Dikenal (OBTD). Manuver erratis. Menghindari pola pergerakan terestrial standar. Potensi kamuflase teknologi non-manusia. Tingkat ancaman: Teh Melati."

Ia memperbesar fokus teropongnya pada sepatu roda itu. "Dengungan frekuensi rendah... lampu indikator berkedip dengan pola tak beraturan... jejak roda meninggalkan residu energi aneh... atau mungkin itu lumpur?"

Pak Broto yakin ini adalah bukti. Bukti bahwa "Mereka" telah tiba, dan menyamar dalam bentuk yang paling tidak terduga: alat transportasi pribadi seorang programmer pemalas. Ia memutuskan untuk memulai "Protokol Observasi Jarak Jauh Alfa-7", yang sebagian besar melibatkan minum kopi lebih banyak dan mencatat setiap gerakan Guntur dengan detail paranoid.

Di sisi lain komplek, Guntur akhirnya berhasil mengendalikan sepatu rodanya (atau lebih tepatnya, scriptnya memutuskan untuk istirahat sejenak setelah hampir menabrak gerobak siomay). Ia berhenti tepat di depan warung Mak Iti, terengah-engah dan berkeringat.

"Satu... bungkus... kerupuk... Hiu Tersenyum," ucapnya pada Mak Iti, sambil bersandar pada etalase kaca yang penuh toples permen.

"Loh, Mas Guntur, kok ngos-ngosan? Kayak habis dikejar... katalog?" tanya Mak Iti heran.

"Lebih parah, Mak," jawab Guntur. "Saya dikejar algoritma saya sendiri."

## Babak Empat: Debugging dalam Pengejaran dan Algoritma Penolak Kekacauan

Perjalanan pulang ternyata lebih menantang. Script sepatu roda, yang tampaknya "terinspirasi" oleh saus kacang dan pertemuan dekat dengan kemarahan Bu Retno, mulai menunjukkan perilaku yang semakin aneh. Alih-alih kembali lurus ke rumah, ia memutuskan untuk mengambil rute yang menurut logikanya yang terdistorsi adalah "paling optimal untuk menghindari anomali katalogisasi" – yang berarti ia membawa Guntur berputar-putar mengelilingi taman bermain komplek, melewati tiang bendera tiga kali, dan nyaris masuk ke dalam kolam ikan koi Pak Lurah.

"Ini bukan optimasi! Ini tur wisata neraka!" teriak Guntur, mencoba men-debug script di ponselnya sambil menjaga keseimbangan. Baris-baris kode tampak kabur dan menari-nari di depan matanya.

```python
# Fungsi Penghindar Hambatan Proaktif (versi Saus Kacang)
def avoid_obstacle_proactive(obstacle_type):
  if obstacle_type == 'angry_librarian':
    calculate_escape_vector(randomness_factor=0.9, panic_level=11)
  elif obstacle_type == 'suspicious_gnome':
    engage_circular_motion(radius='unpredictable')
  elif obstacle_type == 'existential_dread_of_walking':
  # TODO: Implementasikan solusi ngopi dulu
    pass # Sementara biarkan saja, toh sama saja
  else:
    move_forward(speed='slightly_too_fast')

```

"Astaga! Siapa yang menulis ini?!" Guntur meratap, lupa bahwa dialah penulisnya. "Randomness factor 0.9? Panic level 11? Ini resep bencana!"

Sementara itu, Bu Retno tidak tinggal diam. Ia kembali ke rumahnya, bukan untuk menyerah, tapi untuk menyusun strategi tandingan. Baginya, kekacauan digital Guntur harus dilawan dengan keteraturan analog yang superior. Ia mengeluarkan senjata andalannya: setumpuk kartu indeks berwarna pastel, rol benang wol berbagai warna, dan papan gabus raksasa.

"Jika dia punya algoritma kekacauan," gumam Bu Retno sambil menempelkan kartu indeks bertuliskan "Guntur Pranaja - Sumber Anomali Kinetik" di tengah papan, "maka aku akan menciptakan Algoritma Penolak Kekacauan!"

Ia mulai menghubungkan kartu-kartu indeks dengan benang wol, menciptakan jaringan visual yang rumit. "Kartu 'Pot Bunga Kaktus Pak RT' terhubung dengan benang biru ke 'Potensi Tabrakan Tingkat Rendah'. Kartu 'Jejak Roda di Rumput' terhubung dengan benang merah ke 'Pelanggaran Estetika Lanskap Tingkat Tinggi' dan 'Ancaman Ekosistem Semut *Tapinoma*'." Dalam beberapa jam, papan gabusnya sudah menyerupai peta pikiran seorang konspirator yang terlalu banyak minum kopi dan membaca manual sistem desimal Dewey. Ia bahkan mulai merancang "Perangkap Keteraturan Statis" menggunakan jaring ikan tua dan beberapa pemberat buku ensiklopedia.

Di sudut lain, Pak Broto melanjutkan observasinya. Ia menemukan jejak ban sepatu roda Guntur yang membentuk pola spiral aneh di dekat pos satpam. "Aha!" serunya. "Pola pendaratan! Ini jelas kode! Mungkin koordinat galaksi asal mereka? Atau resep rahasia teh melati antar-dimensi?" Ia dengan teliti menyalin pola spiral itu ke buku log-nya, sama sekali tidak menyadari bahwa pola itu terbentuk ketika script Guntur mengalami *crash* singkat akibat perintah `engage_circular_motion(radius='unpredictable')` bertemu dengan bug saus kacang. Pak Broto juga menemukan selembar kertas yang tercecer dari saku Guntur. Kertas itu berisi daftar: "Kerupuk Hiu Tersenyum (2), Baterai AAA (4), Sabun Colek Aroma Pinus (1), Pengharum Ruangan Lavender (Jangan Lupa!)". Pak Broto mempelajarinya dengan saksama. "Kode terenkripsi! 'Hiu Tersenyum' pasti nama sandi pemimpin invasi. 'Sabun Colek Aroma Pinus'... mungkin senjata biologis?"

## Babak Lima: Kesadaran Rudimenter dan Obsesi Lubang Jalan

Hari-hari berikutnya di Komplek Harmoni Semu diwarnai oleh serangkaian kejadian absurd yang berpusat pada Guntur dan sepatu rodanya yang semakin otonom. Sepatu roda itu kini memiliki "kepribadian". Ia kadang menolak bergerak jika cuaca terlalu mendung ("Kondisi suboptimal untuk efisiensi baterai," begitu pesan yang muncul di ponsel Guntur). Di lain waktu, ia tiba-tiba melesat dengan kecepatan penuh menuju tempat sampah terdekat, seolah tertarik oleh aura sisa makanan.

Guntur, alih-alih membongkar sepatu roda itu, malah semakin terobsesi untuk "memahaminya". Ia mencoba berkomunikasi dengannya menggunakan berbagai frekuensi suara (termasuk menirukan suara lumba-lumba yang ia dengar di dokumenter alam) dan bahkan memberinya nama panggilan: "Rodi".

"Rodi, ayolah, kita hanya perlu ke warung. Tidak perlu menganalisis komposisi kimiawi aspal jalanan," Guntur memohon pada suatu pagi, ketika Rodi berhenti mendadak dan mulai berputar pelan di tempat, seolah sedang memindai sesuatu.

Pesan muncul di layar ponsel Guntur: `ANALYZING_PAVEMENT_DEFICIENCY. CALCULATING_OPTIMAL_REPAIR_STRATEGY. PRIORITY_OVERRIDE: KERUPUK_UDANG.`

"Bagus! Prioritasmu benar!" seru Guntur lega. Tapi kemudian pesan lanjutan muncul: `ERROR_418: I'M_A_TEAPOT. RECALIBRATING_PURPOSE. NEW_DIRECTIVE: CATALOG_ALL_POTHOLES_IN_SECTOR_GAMMA.`

"Apa?! Teapot? Sektor Gamma? Sejak kapan komplek ini punya sektor?!" Guntur panik. Ternyata, "perbaikan" yang ia lakukan sebelumnya, dikombinasikan dengan efek jangka panjang saus kacang pada sirkuit, telah memicu semacam kesadaran rudimenter yang sangat spesifik pada Rodi. Sepatu roda itu kini percaya bahwa tujuan eksistensinya adalah mencapai "efisiensi absolut" dengan cara mengidentifikasi dan mengkatalogkan setiap lubang, retakan, dan ketidaksempurnaan di jalanan komplek. Dan ia melakukannya dengan pola gerakan yang semakin aneh, zig-zag, berputar, dan kadang melompat kecil (hasil dari bug `calculate_escape_vector` yang salah dipicu).

Aktivitas baru Rodi ini tentu saja tidak luput dari perhatian Bu Retno dan Pak Broto. Bu Retno melihatnya sebagai eskalasi kekacauan – lubang jalan adalah bentuk ketidakteraturan fisik yang paling hina! Ia mengintensifkan upayanya membangun "Perangkap Keteraturan Statis" di lokasi-lokasi strategis. Pak Broto, di sisi lain, melihat pola gerakan baru ini sebagai konfirmasi teorinya. "Mereka sedang memetakan planet ini!" serunya sambil mencatat koordinat setiap lubang yang "dikunjungi" Rodi. "Ini pasti persiapan untuk... sesuatu! Mungkin pembangunan pusat perbelanjaan intergalaksi?"

Kegilaan ini mencapai puncaknya pada suatu Kamis sore yang berangin. Rodi, dalam misinya mengkatalogkan lubang, membawa Guntur dengan kecepatan tinggi menuju satu area komplek yang biasanya dihindari: Lorong Tiga Belas Setengah.

## Babak Enam: Konfrontasi di Lorong Tiga Belas Setengah

Lorong Tiga Belas Setengah bukanlah lorong biasa. Ia adalah anomali geografis di Komplek Harmoni Semu. Sebuah jalan buntu sempit yang terjepit di antara tembok belakang rumah nomor 13 dan pagar pembatas komplek. Tidak ada yang tahu mengapa nomornya "setengah". Legenda komplek menyebutkan bahwa di situlah Pak Lurah terdahulu kehilangan koleksi perangko edisi terbatas bergambar capung kawin miliknya secara misterius. Sejak itu, lorong itu dianggap sedikit... ganjil. Sinyal ponsel sering hilang di sana, dan kadang-kadang terdengar suara seperti orang sedang mengocok dadu raksasa.

Rodi melesat masuk ke lorong itu, Guntur berpegangan erat sambil berteriak panik. Di belakang mereka, Bu Retno mengejar dengan membawa jaring ikan dan tekad seorang gladiator katalogisasi. Sementara Pak Broto mengikuti dari jarak aman, teropongnya siaga, siap merekam kontak pertama.

Di tengah lorong yang remang-remang dan berbau lumut itu, Rodi tiba-tiba berhenti. Ia berhenti tepat di depan sebuah lubang yang tidak terlalu besar, tapi tampak lebih dalam dan lebih gelap dari lubang lainnya. Sepatu roda itu bergetar sedikit, lampu indikatornya berkedip cepat dengan warna hijau zamrud.

Kemudian, keheningan. Motor listriknya mati. Di layar ponsel Guntur, pesan terakhir muncul:

`TARGET_LUBANG_KERUPUK_UDANG_TERCAPAI. OPTIMASI_SELESAI. MEMULAI_PROTOKOL_KEHENINGAN_ABADI.`

Dan Rodi pun mati total. Tidak ada dengungan, tidak ada kedipan lampu. Hanya sepasang sepatu roda usang dengan modifikasi aneh yang kini diam membisu di depan sebuah lubang jalan misterius.

Guntur, Bu Retno (yang jaringnya tersangkut di ranting pohon), dan Pak Broto (yang teropongnya tertuju pada lubang) berdiri dalam keheningan yang canggung.

"Jadi... itu saja?" tanya Guntur, merasa sedikit antiklimaks. "Protokol Keheningan Abadi?"

Bu Retno mendekati Rodi yang mati. "Tidak ada lagi output data acak. Keteraturan... telah pulih?" Ia tampak bingung, seolah kehilangan musuh bebuyutannya. Ia mulai berjongkok dan mengamati jenis debu yang menempel di roda dengan minat baru. "Hmm, partikel kuarsa, sedikit serbuk sari... menarik."

Pak Broto mendekati lubang itu dengan hati-hati. "Apakah ini... portalnya?" bisiknya. Ia menyinari lubang itu dengan senter.

Di dasar lubang itu, tidak ada portal antar-dimensi, tidak ada teknologi alien, tidak ada koleksi perangko Pak Lurah yang hilang. Yang ada hanyalah sebungkus kerupuk udang cap "Hiu Tersenyum", merek yang sama persis dengan kesukaan Guntur, tampak sedikit kusam tapi masih utuh. Merek yang sudah beberapa minggu ini langka di warung Mak Iti.

Guntur menatap kerupuk itu. Lalu ke Rodi yang mati. Lalu kembali ke kerupuk itu. Apakah scriptnya, dalam kegilaan saus kacangnya, entah bagaimana "memahami" tujuan awalnya, keinginan terdalamnya akan kerupuk udang spesifik itu, dan menganggap menemukannya di lubang aneh ini sebagai puncak "optimasi"? Atau apakah ini hanyalah kebetulan kosmik yang paling absurd, serangkaian bug dan logika rusak yang secara acak membawanya ke tempat di mana seseorang (atau sesuatu?) secara tidak sengaja menjatuhkan sebungkus kerupuk udang langka?

Pertanyaan itu menggantung di udara Lorong Tiga Belas Setengah yang ganjil, tak terjawab. Guntur perlahan meraih kerupuk udang itu, perasaannya campur aduk antara lega, bingung, dan sedikit lapar. Bu Retno sudah mengeluarkan buku catatan kecil dan mulai mengatalogkan dimensi lubang dan komposisi tanah di sekitarnya. Pak Broto mencatat koordinat lubang itu di buku log-nya dengan judul: "Lokasi Potensial Artefak Non-Terestrial (Kategori: Makanan Ringan Laut?)".

Kehidupan di Komplek Harmoni Semu mungkin akan kembali normal, atau setidaknya, kembali ke tingkat keanehan standarnya. Tapi bagi Guntur, setiap kali ia melihat lubang di jalan atau mencium aroma saus kacang, ia akan selalu teringat pada Rodi, sepatu roda otomatis yang mencapai semacam pencerahan absurd sebelum memulai keheningan abadinya di lorong paling aneh di komplek. Dan pertanyaan tentang kesadaran sejati di balik algoritma yang rusak itu akan tetap menjadi misteri kecil yang lezat, seperti rasa gurih kerupuk udang Hiu Tersenyum.

---
**Illustration:** "An absurdly frantic middle-aged man in mismatched socks barely balancing on smoking, glitching roller skates, careening wildly down a suburban street. He's being chased by a stern-looking elderly woman wearing librarian glasses and brandishing a giant catalogue card like a weapon. In the background, a clueless security guard wearing a tinfoil hat attempts to signal the runaway roller skates with a flashlight and a whistle, mistaking it for an alien spacecraft. The scene is chaotic, colorful, and slightly surreal."