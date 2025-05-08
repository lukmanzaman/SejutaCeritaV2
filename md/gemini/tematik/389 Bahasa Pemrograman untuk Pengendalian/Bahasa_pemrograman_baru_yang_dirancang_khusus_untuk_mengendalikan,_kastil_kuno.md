# Algoritma Amburadul Batu Bata Kuno

## Prolog: Ambisi Digital di Era Batu Ukir

Jatmiko Wibisono, pria yang pernah menggemparkan jagat startup dengan aplikasi "NgopiYuk!"—sebuah mahakarya notifikasi tak berkesudahan yang membuat separuh populasi urban mempertimbangkan detoks digital permanen—kini berdiri di depan tantangan baru. Tantangan ini tidak berbentuk kode Swift atau Kotlin, melainkan batu andesit berlumut dan sejarah feodal yang kental. Ia baru saja mewarisi Kastil Kembang Goyang dari Bibi buyutnya, seorang wanita eksentrik yang koleksi hobinya meliputi merajut selimut dari jaring laba-laba dan berkomunikasi dengan tupai melalui siulan ultrasonik.

Warisan itu datang dengan satu syarat aneh: Jatmiko harus 'memodernisasi' kastil tersebut, namun "tanpa menghilangkan karakter aslinya yang rewel dan suka bikin ulah". Bagi Jatmiko, yang otaknya terlanjur terkalibrasi pada logika biner dan kafein dosis tinggi, 'memodernisasi' hanya berarti satu hal: kode. Maka lahirlah KASTIL++, sebuah bahasa pemrograman revolusioner yang dirancangnya sendiri dalam tiga minggu penuh delirium, didorong oleh semangat inovasi dan sisa-sisa roti gambang basi peninggalan bibi buyut.

KASTIL++ bukanlah bahasa pemrograman biasa. Sintaksnya merupakan perpaduan ganjil antara Pascal, Jawa Kuno, dan instruksi manual perakitan furnitur Swedia yang diterjemahkan bolak-balik melalui lima bahasa. Variabel harus dideklarasikan menggunakan pantun empat baris (VARIABEL pintuDepan STATUS TERBUKA; // Jika ingin tamu menyapa, // Pintu depan janganlah lupa, // Terbuka lebar penuh gaya, // Sambutlah dengan sukacita.), dan setiap blok IF-THEN-ELSE wajib diakhiri dengan komentar yang berisi minimal satu pujian tulus terhadap arsitektur kastil (// Sungguh menara yang menjulang gagah perkasa!). Debugging melibatkan ritual membakar kemenyan sambil membacakan log error dengan intonasi Gregorian chant. Dokumentasinya? Terukir di atas lempengan timah yang beratnya minta ampun dan hanya bisa dibaca saat bulan purnama menggunakan kacamata khusus berlensa kecubung.

Jatmiko, dengan keyakinan seorang visioner (atau seseorang yang terlalu banyak minum kopi instan), merasa KASTIL++ adalah kunci untuk menaklukkan Kastil Kembang Goyang. Kastil itu sendiri, sejujurnya, memang butuh sedikit penyesuaian. Ia memiliki jembatan angkat bernama 'Si Dengkur' yang hanya mau turun jika dibujuk rayu dengan benar, sebuah perpustakaan di mana buku-buku secara berkala menyusun ulang diri mereka berdasarkan tingkat kesombongan penulisnya, dan satu set baju zirah di aula utama yang kadang-kadang terdengar sedang bermain catur sendiri di malam hari. Belum lagi Gundal-Gandul, hantu residen yang keluhannya tentang kualitas sinyal Wi-Fi di menara barat sudah menjadi legenda lokal.

"Ini akan jadi proyek abad ini!" seru Jatmiko pada satu-satunya penghuni kastil lainnya, Mbok Sri. Mbok Sri, seorang wanita paruh baya yang telah mengabdi pada kastil (dan keanehannya) lebih lama dari usia Jatmiko dikalikan dua, hanya mendengus pelan sambil mengelap gagang pintu perunggu berbentuk gargoyle menyeringai dengan kemoceng bulu burung yang tampak luar biasa antik dan berornamen.

"Kastil ini punya kemauannya sendiri, Den," gumam Mbok Sri, lebih ditujukan pada gagang pintu daripada Jatmiko. "Jangan coba-coba mengaturnya pakai 'klik-klik' aneh itu. Nanti malah ngambek."

Jatmiko hanya tertawa. "Ah, Mbok Sri ini kolot. Ini namanya efisiensi! Bayangkan, mengatur suhu ruang bawah tanah, jadwal patroli hantu, bahkan frekuensi derit lantai koridor timur, semua dari laptop saya!" Ia menepuk laptopnya yang sudah terpasang stiker "I <3 KASTIL++".

Mbok Sri tidak menjawab, hanya terus mengelap. Kemoceng di tangannya bergerak dengan ritme yang aneh, hampir seperti sedang mengirimkan pesan rahasia pada debu-debu kuno. Jatmiko, terlalu sibuk membayangkan diagram alur untuk fungsi AturKelembabanRuangPenyimpananAnggur(), sama sekali tidak memperhatikan.

## Iterasi Pertama: Teror Lampu Disko dan Kode Morse Memalukan

Proyek perdana Jatmiko adalah sesuatu yang relatif sederhana: mengotomatisasi sistem pencahayaan kastil. Menggunakan KASTIL++, ia menulis sebuah skrip elegan (menurut standarnya) yang seharusnya menyalakan lampu lorong saat senja dan mematikannya saat fajar, dengan bonus efek redup dramatis saat ada yang berjalan di bawahnya.

Kode awalnya terlihat menjanjikan:
    
    
          PROSEDUR AturCahayaSenja()
    MULAI
      // Waktu beranjak petang, mentari mulai tenggelam,
      // Kastil Kembang Goyang bermandi cahaya temaram.
      // Sungguh pilar-pilar ini kokoh menantang zaman!
      SET SemuaLampuLorong.Status = MENYALA;
      SET SemuaLampuLorong.Intensitas = 0.6;
    AKHIR_PROSEDUR;
    
    // ... dan seterusnya ...
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Kastilplusplus

IGNORE_WHEN_COPYING_END

Namun, saat dieksekusi, hasilnya jauh dari harapan. Alih-alih cahaya temaram yang syahdu, lampu-lampu kastil mulai berkedip-kedip liar seperti sedang berada di diskotek tahun 80-an yang kelebihan gula. Warna cahaya berubah-ubah acak dari merah menyala ke hijau neon lalu biru kobalt, disertai bunyi dengung aneh dari saklar-saklar kuno. Lebih parah lagi, beberapa jam kemudian, pola kedipan itu mulai membentuk ritme yang dapat dikenali.

Mbok Sri, yang sedang menyeruput teh jahe di dapur, adalah yang pertama menyadarinya. "Den Jatmiko," panggilnya dengan nada datar, "itu lampu di lorong depan kok kayak lagi ngirim sandi?"

Jatmiko buru-buru membuka laptopnya, memeriksa log KASTIL++. Tidak ada error. Semuanya tampak normal. Ia berlari ke lorong, mengamati kedipan lampu dengan seksama. Ritmenya... titik-titik dan garis-garis... Morse? Dengan ngeri, Jatmiko mulai menerjemahkan pesan yang dikedipkan oleh sistem pencahayaannya sendiri:

J-A-N-G-A-N L-U-P-A B-E-L-I S-A-M-P-O K-E-T-O-M-B-E

Wajah Jatmiko memucat. Itu adalah pengingat pribadi yang ia ketik sebagai komentar di baris kode yang benar-benar berbeda, yang ia pikir hanya akan terlihat olehnya. Rupanya, KASTIL++ memiliki fitur tak terdokumentasi (atau bug kolosal) yang menganggap komentar pribadi sebagai pesan prioritas tinggi yang harus disiarkan ke seluruh kastil melalui media apa pun yang tersedia.

Malam itu, Jatmiko begadang, berusaha menghapus semua komentar memalukan dari kodenya, sementara lampu-lampu kastil terus berkedip, kali ini menyiarkan draf awal presentasi NgopiYuk! yang gagal total, lengkap dengan kesalahan ketik dan ide-ide buruk tentang 'gamifikasi loyalitas kopi'. Mbok Sri hanya bisa menggelengkan kepala sambil menyiapkan seember air dingin untuk mengompres dahi Jatmiko.

## Modul Jembatan Angkat: Diplomasi Puitis dan Ancaman Terselubung

Setelah insiden lampu disko Morse, Jatmiko memutuskan untuk beralih ke tantangan yang lebih mekanis: mengendalikan jembatan angkat legendaris, Si Dengkur. Si Dengkur adalah struktur kayu dan besi masif yang, menurut legenda (dan Mbok Sri), memiliki kepribadian yang sangat sensitif dan mudah tersinggung. Secara manual, ia hanya mau turun jika operatornya menyanyikan lagu pujian tiga bait tentang kekokohannya.

Jatmiko yakin KASTIL++ bisa mengatasi ini. Ia merancang modul KontrolJembatanAngkat dengan fungsi-fungsi canggih seperti TurunkanPerlahan(), NaikkanDenganCepat(), dan TahanPosisiUntukInspeksiKurir(). Namun, saat pertama kali mencoba fungsi TurunkanPerlahan(), Si Dengkur hanya berderit keras sekali, lalu diam membisu. Log KASTIL++ menampilkan pesan error yang belum pernah Jatmiko lihat sebelumnya:

ERROR 418: Aku adalah Teko... eh, Jembatan Angkat. Sedang tidak mood. Harap sertakan argumen pujian_spesifik: Puisi dalam fungsi PanggilJembatan(). Minimal 1 Soneta atau 2 Pantun Berkait.

Jatmiko tercengang. Bahasa pemrogramannya menuntut puisi? Ini absurditas di level baru. Dengan enggan, ia mulai mengetik:
    
    
          // Wahai Si Dengkur, jembatan perkasa nan megah,
    // Engkau penghubung dunia, pemisah sejarah.
    // Turunlah kini, wahai struktur gagah,
    // Agar paket mi instan ini tak tertumpah ruah.
    // Strukturmu kokoh, engselmu kuat sentosa!
    PanggilJembatan(pujian_spesifik: "
      Wahai Dengkur yang kokoh bak benteng baja,\n
      Urat kayumu sekuat tekad para raja.\n
      Engsel besimu berkilau diterpa surya,\n
      Turunlah kini, kami mohon dengan manja.\n
      Beban dunia kau pikul tanpa keluh kesah,\n
      Engkaulah pahlawan infrastruktur yang tak kenal lelah.\n
      Sungguh, engkau adalah mahakarya rekayasa yang wah!
    ");
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Kastilplusplus

IGNORE_WHEN_COPYING_END

Setelah menekan 'Enter' dengan perasaan campur aduk antara geli dan putus asa, terdengar bunyi klank keras dari luar. Si Dengkur perlahan turun, tapi hanya setengah jalan, lalu berhenti lagi. Kali ini, log menampilkan: FEEDBACK: Pujian diterima, namun kurang metafora orisinal. Turun 50%. Coba lagi dengan simile yang melibatkan fauna lokal.

Jatmiko hampir membanting laptopnya. Ia menghabiskan dua jam berikutnya berdebat dengan jembatan angkat melalui kode KASTIL++, merangkai pujian-pujian semakin absurd ("Engkau seanggun bangau putih yang sedang mencari jodoh!", "Kekuatanmu melampaui kerbau menanduk bukit!"). Si Dengkur, tampaknya, adalah kritikus sastra yang sangat pemilih.

Sementara itu, Mbok Sri keluar membawa sepiring pisang goreng. Melihat Jatmiko yang frustrasi, ia berjalan ke tepi parit, berdehem, lalu berseru dengan suara lantang namun penuh hormat, "Wahai Si Dengkur yang baik hati, penjaga setia Kastil Kembang Goyang! Sudilah kiranya engkau merendahkan diri sejenak, agar rezeki hari ini bisa masuk."

Ajaibnya, dengan bunyi derit yang terdengar hampir seperti helaan napas puas, Si Dengkur turun sepenuhnya.

Jatmiko menatap Mbok Sri, lalu ke laptopnya, lalu kembali ke Mbok Sri. "Bagaimana...?"

"Si Dengkur itu cuma butuh disapa dengan sopan, Den," kata Mbok Sri sambil menawari pisang goreng. "Bukan pakai puisi aneh-aneh dari mesin kotak itu." Ia menunjuk laptop Jatmiko dengan dagunya.

"Tapi... tapi kodenya..." Jatmiko tergagap.

"Kode alam lebih manjur kadang-kadang, Den," jawab Mbok Sri misterius, sebelum kembali ke dalam kastil, meninggalkan Jatmiko merenungkan kegagalan diplomasi digitalnya di tepi parit yang berbau lumut dan sedikit seperti harapan yang pupus.

## Bug Hantu dan Balet Baju Zirah

Masalah tidak berhenti di situ. Semakin banyak fungsi KASTIL++ yang diaktifkan Jatmiko, semakin aneh perilaku Kastil Kembang Goyang. Set baju zirah di aula utama, yang seharusnya hanya menjadi pajangan statis, mulai bergerak sendiri. Awalnya hanya pergeseran kecil – helm yang miring, sarung tangan baja yang terangkat sedikit. Namun, suatu malam, Jatmiko terbangun oleh suara dentingan logam berirama. Ia mengintip ke aula utama dan mendapati baju-baju zirah itu sedang melakukan gerakan balet yang kikuk namun sinkron, lengkap dengan putaran pirouette yang membuat engsel-engsel tua mereka menjerit protes.

Pada saat yang sama, Gundal-Gandul, si hantu residen, tampaknya semakin aktif. Pesan-pesan spektral mulai muncul di cermin-cermin berdebu dan jendela-jendela berkabut. Bukan pesan menyeramkan seperti "PERGI!" atau "MATI KAU!", melainkan laporan bug yang sangat teknis.

BUG REPORT #001: Fungsi AturKelembabanRuangPenyimpananAnggur() menyebabkan fluktuasi suhu ektoplasma yang tidak nyaman di Koridor Barat Daya. Prioritas: Medium.

BUG REPORT #002: Rutin PatroliHantu.Malam() berkonflik dengan jadwal meditasi pribadi saya. Mohon tambahkan opsi 'Jangan Ganggu' antara pukul 02:00 - 04:00. Prioritas: Tinggi.

BUG REPORT #003: Konstanta GRAVITASI_LOKAL dalam modul FisikaKastil.dll terasa sedikit... rendah. Saya hampir melayang ke langit-langit saat mencoba menembus dinding kemarin. Prioritas: Kritis (bagi saya).

Jatmiko semakin yakin bahwa Gundal-Gandul adalah biang keladi semua masalah ini. Hantu itu pasti sengaja mengacaukan sistem KASTIL++ karena tidak suka 'dimodernisasi'. Ini adalah misdirection klasik, pikir Jatmiko, merasa seperti detektif dalam novel misteri. Hantu ini mencoba mengalihkan perhatian dari sabotase sebenarnya dengan berpura-pura menjadi beta tester yang cerewet.

"Pasti dia!" gumam Jatmiko sambil menatap tajam ke arah sudut ruangan yang tampak kosong namun terasa dingin. "Dia melakukan spectral packet injection atau semacamnya!"

Maka, Jatmiko menghabiskan hari-hari berikutnya mencoba 'men-debug' Gundal-Gandul. Ia menulis modul GhostHandler yang kompleks, mencoba mengisolasi 'proses hantu' dan menetralisir 'gangguan spektral'. Ia bahkan mencoba menambahkan fitur TanyaHantuBaikBaik():
    
    
          FUNGSI TanyaHantuBaikBaik(pertanyaan: String) RETURNS String
    MULAI
      // Wahai entitas halus nan bijaksana,
      // Sudilah menjawab tanya hamba.
      // Janganlah marah atau murka,
      // Ini demi kastil kita tercinta.
      // Sungguh langit-langit berkubah ini artistik sekali!
      KirimPesanSpektral(pertanyaan, Mode.SANGAT_SOPAN);
      TungguJawabanEktoplasma(timeout = 300); // Tunggu 5 menit
      JIKA JawabanDiterima MAKA
        RETURN JawabanDiterima.Teks;
      LAINNYA
        RETURN "Hantu sedang tidak mood atau sinyal gaibnya jelek.";
      AKHIR_JIKA;
    AKHIR_FUNGSI;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Kastilplusplus

IGNORE_WHEN_COPYING_END

Hasilnya? Gundal-Gandul mulai mengirimkan laporan bug tentang fungsi TanyaHantuBaikBaik() itu sendiri (BUG REPORT #004: Pertanyaan terlalu formal, bikin canggung. Parameter Mode.SANGAT_SOPAN terasa sarkastik. Prioritas: Rendah (tapi menyebalkan)). Sementara itu, baju-baju zirah kini telah menguasai grand jeté dan sedang mencoba koreografi pas de deux.

Di tengah kekacauan ini, Jatmiko menemukan sebuah fungsi aneh dalam dokumentasi KASTIL++ yang tampaknya merupakan peninggalan dari versi beta awal, atau mungkin dari programmer sebelumnya yang sama eksentriknya dengan bibi buyutnya. Fungsi itu bernama Defenestrate(target: ObyekTeridentifikasi, vektor_kecepatan: String = 'seenaknya'). Deskripsinya singkat: "Untuk keperluan relokasi paksa objek atau individu yang tidak diinginkan dari jendela terdekat. Gunakan dengan sangat hati-hati. Atau tidak usah sama sekali." Jatmiko mencatatnya sebagai fitur warisan yang aneh dan mungkin berguna suatu hari nanti jika ada tamu yang benar-benar menyebalkan, lalu melupakannya.

## Klimaks Kurir: Puncak Kebingungan Kode dan Kearifan Lokal

Krisis memuncak pada suatu Selasa malam yang hujan. Jatmiko, setelah seharian berjibaku dengan hantu pengirim bug dan baju zirah penari balet, merasa sangat lapar. Solusi modern untuk masalah kuno kelaparan: pesan pizza via aplikasi. Masalahnya, kurir pizza tidak akan bisa masuk jika Si Dengkur masih dalam mode 'ngambek sastra'.

"Oke, Si Dengkur," gumam Jatmiko pada laptopnya. "Kali ini aku serius." Ia mengetikkan puisi terpanjang dan paling berbunga-bunga yang pernah ia tulis, memuji setiap baut dan papan di jembatan itu, menggunakan simile yang melibatkan kunang-kunang, badak bercula satu, dan bahkan durian montong.

Hasilnya? ERROR 503: Layanan Puitis Sementara Tidak Tersedia. Sedang melakukan introspeksi mendalam mengenai makna keberadaan jembatan angkat di era digital. Coba lagi nanti (mungkin minggu depan).

Sementara itu, lampu-lampu lorong kembali berulah. Kali ini, mereka menyiarkan riwayat pencarian internet Jatmiko yang paling memalukan dari seminggu terakhir dalam kode Morse super cepat. Di aula utama, baju-baju zirah sedang mencapai puncak pertunjukan mereka, melakukan formasi 'air mancur' yang rumit tepat di depan pintu masuk utama, secara efektif memblokir akses sepenuhnya. Gundal-Gandul mengirimkan pesan baru di jendela dapur: SUGGESTION: Mungkin coba matikan dan nyalakan lagi seluruh kastil? #Klasik.

Di luar, hujan semakin deras. Di aplikasi ponselnya, Jatmiko bisa melihat ikon kurir pizza semakin mendekat. Kepanikan mulai melanda. Ia mencoba segala macam perintah KASTIL++: override darurat, mode diagnostik, bahkan fungsi PaksaKerjaSama() yang terdengar agak fasis. Tidak ada yang berhasil. Kastil itu, tampaknya, telah mencapai tingkat kesadaran kolektif yang memutuskan bahwa malam ini adalah waktu yang tepat untuk mogok kerja total.

Tepat ketika ikon kurir pizza berhenti di gerbang depan, Mbok Sri muncul dari ruang cuci, membawa kemoceng bulu burung antik kesayangannya. Wajahnya tampak lelah namun penuh tekad. Ia melihat Jatmiko yang hampir menangis di depan laptopnya, melihat lampu Morse yang menyiarkan "cara menghilangkan noda kopi di kemeja putih", melihat baju zirah yang sedang melakukan bow penutup, dan mendengar bunyi klakson putus asa dari luar.

Tanpa berkata apa-apa, Mbok Sri berjalan ke sebuah panel batu yang tampak biasa saja di dekat aula utama. Ia mengangkat kemocengnya, bukan untuk mengelap debu, tapi untuk menekan sebuah tonjolan kecil yang nyaris tak terlihat di gagang ornamennya. Terdengar bunyi klik pelan dari dalam dinding.

Di luar dugaan Jatmiko, tindakan itu tidak memperbaiki apa pun. Malah, sebuah jendela di menara terdekat tiba-tiba terbuka dengan keras. Sesaat kemudian, terdengar bunyi whizz aneh, dan drone pengiriman pizza yang baru saja dibeli Jatmiko (karena kurir biasa menyerah dan meninggalkan paket di gerbang) melesat keluar dari jendela itu seperti dilontarkan ketapel raksasa. Drone itu terbang dalam parabola sempurna sebelum mendarat dengan selamat—di atas salah satu menara benteng tertinggi, sangat utuh, namun sama sekali tidak terjangkau. Fungsi Defenestrate() rupanya aktif, dengan parameter target secara keliru teridentifikasi sebagai 'paket terbang mencurigakan di dekat jendela' dan vektor_kecepatan disetel ke 'lumayan jauh tapi aman'.

Jatmiko ternganga.

Mbok Sri menghela napas panjang. "Sudah saya bilang, Den. Kastil ini punya caranya sendiri." Ia kemudian menjelaskan. Kemoceng itu bukan sekadar alat pembersih. Gagangnya menyembunyikan sistem tuas mini, warisan turun-temurun para caretaker untuk mengendalikan mekanisme kastil secara manual melalui titik-titik tersembunyi. Titik-titik inilah yang sensor KASTIL++ Jatmiko anggap sebagai gangguan acak. Lebih buruk lagi, bulu kemoceng itu berasal dari 'Burung Pengacau Sinyal' yang sangat langka, spesies yang secara alami memancarkan interferensi frekuensi rendah yang membuat sistem nirkabel Jatmiko kacau balau setiap kali Mbok Sri berada di dekat sensor. Seluruh kekacauan ini—lampu disko, jembatan puitis, balet zirah, bahkan mungkin bug hantu—disebabkan oleh konflik antara teknologi abad ke-21 yang rapuh dan sistem kontrol manual abad pertengahan yang tersembunyi, diperparah oleh kemoceng pengacau sinyal.

## Epilog: Kearifan Analog di Dunia Digital

Malam itu, Jatmiko menghapus seluruh kode KASTIL++ dari sistem kastil. Ia menggantinya dengan satu skrip Python sederhana berisi lima baris:
    
    
          import time
    
    def tanya_mbok_sri(permintaan):
      print(f"Mbok Sri, tolong {permintaan}.")
      # Logika sebenarnya ada di Mbok Sri
    
    while True:
      # Loop utama menunggu instruksi (yang tidak akan pernah datang via kode)
      time.sleep(3600)
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Python

IGNORE_WHEN_COPYING_END

Secara teknis, kastil itu masih 'terdigitalisasi', tapi otaknya sekarang adalah Mbok Sri dan kemoceng ajaibnya. Jembatan Si Dengkur kembali normal (jika disapa dengan sopan). Lampu-lampu menyala dan mati sesuai jadwal (karena Mbok Sri menekan saklar tersembunyi). Baju zirah kembali diam (setelah Mbok Sri mengencangkan beberapa baut longgar).

Gundal-Gandul mengirimkan satu pesan terakhir di cermin kamar mandi Jatmiko: REVIEW SISTEM BARU: ⭐️⭐️⭐️☆☆. Fungsional, tapi kurang fitur. Tidak ada lagi update firmware spektral? Kecewa.

Jatmiko akhirnya bisa memesan makanan menggunakan aplikasi ponsel biasa, meminta kurir menelepon Mbok Sri setibanya di gerbang. Dokumentasi KASTIL++ yang terukir di lempengan timah kini berfungsi sebagai tatakan gelas paling mahal dan paling membingungkan di dunia.

Kadang-kadang, di malam hari, Jatmiko masih mendengar suara dentingan samar dari aula utama. Mungkin hanya angin, pikirnya. Atau mungkin baju zirah itu sedang latihan diam-diam, menunggu kesempatan berikutnya untuk tampil. Ia tidak berani memeriksa. Beberapa hal lebih baik dibiarkan analog dan sedikit misterius, terutama jika melibatkan batu bata kuno dan logika pemrograman yang terlalu ambisius.

---

**Illustration:** "An ancient, slightly grumpy-looking stone castle drawbridge (named 'Si Dengkur') is only halfway down, refusing to lower completely. Standing before it is a flustered young man in a modern tech-company hoodie (Jatmiko) frantically typing on a laptop that glows with bizarre, overly ornate code syntax (KASTIL++). Floating nearby, a translucent, slightly annoyed ghost (Gundal-Gandul) is pointing at a spectral bug report etched onto a dusty mirror. In the background, several suits of armor are awkwardly attempting ballet poses in the main hall. An elderly Indonesian woman (Mbok Sri) stands calmly to the side, holding an ornate feather duster like a scepter, looking knowingly at the chaotic scene. A pizza delivery drone is seen comically stuck high up on a castle battlement."
