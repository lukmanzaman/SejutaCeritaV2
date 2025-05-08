# Kode Sumber Cuaca Buruk

Profesor Alkadri Pongsopangestu bukanlah tipe ilmuwan yang akan Anda temukan sedang membelah atom atau mencari obat untuk cegukan abadi. Tidak, ambisi Profesor Alkadri jauh lebih… lembap. Selama lima belas tahun terakhir, terkurung di laboratorium bawah tanahnya yang berbau ozon dan tanah basah, ia mendedikasikan hidupnya untuk memecahkan masalah yang, sejujurnya, tidak dianggap masalah oleh kebanyakan orang: bagaimana membuat jaket hujan lebih interaktif. Bukan sekadar interaktif, tapi dapat diprogram.

Hasilnya adalah "TirisScript", sebuah bahasa pemrograman yang begitu spesifik dan rumit sehingga membuat C++ terlihat seperti resep membuat roti panggang. TirisScript dirancang khusus untuk mengendalikan prototipe terbaru Profesor Alkadri: Jubah Basah Cerdas 3000 (JBC-3K), sebuah jaket hujan berwarna kuning mencolok yang dilengkapi dengan lebih banyak sensor, aktuator, dan port daripada rata-rata pesawat ulang-alik kecil.

"Lihat ini, Dimas!" seru Profesor Alkadri pada suatu pagi yang mendung, menyeret Dimas Pranoto, akuntan junior yang malang dari firma sebelah yang kebetulan sedang mengantarkan tagihan listrik laboratorium, ke dalam kekacauan kabel dan papan sirkuit. Dimas hanya ingin kembali ke mejanya dan berkutat dengan spreadsheet rekonsiliasi bank yang menakutkan, bukan menjadi saksi revolusi garmen.

Profesor Alkadri, dengan rambut putih acak-acakan yang menentang gravitasi dan kacamata tebal bertengger di hidungnya, mengetik dengan antusias ke terminal komputer antik yang terhubung ke JBC-3K yang tergantung di manekin. "Dengan TirisScript, kita bisa mengontrol setiap aspek pengalaman anti-air Anda!"

Di layar, baris-baris kode yang membingungkan muncul:
    
    
          MULAI_BLOK: HUJAN_GERIMIS
      JIKA (intensitas_tetesan < 3.14) MAKA
        SETEL(warna_kerah, #A0A0FF); // Biru Pucat Menenangkan
        SETEL(frekuensi_getar_pundak, 0.5Hz); // Pijatan Lembut
        JALANKAN(fungsi_pengering_internal, 'mode_angin_sepoi');
      AKHIR_JIKA
    AKHIR_BLOK
    
    MULAI_BLOK: DETEKSI_ANGIN_KENCANG
      PARAMETER: kecepatan_angin = GET(sensor_anemometer_telinga);
      JIKA (kecepatan_angin > 25kmj) DAN (arah_angin = 'Barat Laut Menyebalkan') MAKA
        SETEL(kekakuan_bahan, 'Kaku_Level_3');
        MAIN_SUARA('klakson_kapal_kabut.wav', volume=RENDAH); // Peringatan Halus
        // TODO: Implementasi fitur perisai angin otomatis (lihat tiket #JBC-47b)
      AKHIR_JIKA
    AKHIR_BLOK
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Tiris

IGNORE_WHEN_COPYING_END

"Anda lihat?" Profesor Alkadri berseri-seri. "Elegan, bukan? Logikanya sempurna. Bahasa ini memahami nuansa kebasahan!"

Dimas hanya bisa mengangguk pelan, matanya terpaku pada baris // TODO: Implementasi fitur perisai angin otomatis. Ia membayangkan jaket hujan yang tiba-tiba berubah menjadi perisai logam, menjepit penggunanya di trotoar saat angin sepoi-sepoi bertiup. Ada juga sebuah port kecil di dekat ujung ritsleting, hampir tak terlihat, berlabel "Port Pembuangan Statis V.0.8 Beta" yang tampak sangat tidak pada tempatnya. Profesor pernah menggumam sesuatu tentang "menghilangkan listrik statis yang mengganggu saat berjalan cepat di bawah gerimis," tapi Dimas tidak terlalu memperhatikan.

"Dan bagian terbaiknya," lanjut Profesor, "adalah sistem penanganan kesalahannya yang canggih!" Ia sengaja membuat kesalahan ketik.

Layar berkedip merah. ERROR 7: KOEFISIEN KELEMBAPAN ALPAKA TIDAK VALID. Proses Dihentikan.

"Alpaka?" tanya Dimas, alisnya terangkat.

"Ah, itu," Profesor melambaikan tangannya dengan acuh. "Sedikit humor internal dari tim pengembang awal. Maksudnya, saya. Jangan khawatirkan itu. Tidak penting."

## Perjuangan Seorang Akuntan dengan Presipitasi Sintaksis

Beberapa minggu kemudian, nasib buruk menimpa Dimas. Bukan hanya tagihan listrik laboratorium Profesor Alkadri yang jatuh tempo lagi, tetapi firma akuntansinya, dalam upaya efisiensi yang absurd, memutuskan untuk melakukan "Audit Lapangan Tahan Cuaca". Ini berarti Dimas harus mengunjungi klien di lokasi konstruksi yang berlumpur selama musim hujan puncak. Dan, sebagai bagian dari "paket inovasi keselamatan" yang baru, setiap auditor lapangan diwajibkan memakai… Jubah Basah Cerdas 3000.

"Ini adalah puncak teknologi pelindung!" gembar-gembor Pak Baroto, kepala departemen yang antusiasmenya terhadap jargon korporat hanya dilampaui oleh ketidaktahuannya tentang teknologi aktual. "Dilengkapi TirisScript! Anda bisa menyesuaikannya dengan preferensi pribadi Anda!"

Dimas menatap jaket kuning neon itu dengan ngeri. Dia diberi manual setebal tiga kamus, dijilid kulit sintetis tahan air, berjudul "Pengantar Komprehensif TirisScript: Dari Tetesan Pertama hingga Badai Tropis".

Malam sebelum audit pertamanya, Dimas duduk di apartemen kecilnya, dikelilingi oleh diagram alir dan tabel konstanta kelembapan. Yang dia inginkan hanyalah agar jaket itu tetap berwarna kuning dan tidak melakukan hal-hal aneh. Dia membuka manual di halaman pertama.

Bab 1: "Filosofi TirisScript: Merangkul Keacakan Hidrometeorologi".

Dimas mengerang. Dia mencoba perintah sederhana yang dia ingat dari demo Profesor:
    
    
          MULAI_PROGRAM: JAGA_WARNA_DASAR
      SETEL(warna_jaket, #FFFF00); // Kuning Standar
    AKHIR_PROGRAM
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Tiris

IGNORE_WHEN_COPYING_END

Dia mengunggahnya ke jaket melalui kabel USB anti-air yang kikuk. Jaket itu berkedip sebentar, lalu mulai memainkan melodi polka yang nyaring dari speaker tersembunyi di tudungnya.

Dimas mencoba lagi, kali ini lebih hati-hati memeriksa sintaksnya.
    
    
          MULAI_KONFIGURASI: DIAM_DAN_KUNING
      PARAMETER: mode_operasi = 'pasif_total';
      SETEL(warna_seluruh_permukaan, KONSTANTA.WARNA_KUNING_CERAH);
      SETEL(output_audio, 'senyap');
    AKHIR_KONFIGURASI
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Tiris

IGNORE_WHEN_COPYING_END

Jaket itu berhenti memainkan polka. Sebagai gantinya, ia mulai mengembang dan mengempis perlahan di bagian bahu, mengeluarkan desisan lembut seperti balon yang bocor. Di layar laptopnya, pesan kesalahan samar muncul: Peringatan 314: Tekanan Udara Internal Tidak Konsisten Dengan Ekspektasi Fase Bulan.

Frustrasi, Dimas menghabiskan malam itu mencoba berbagai kombinasi kode. Hasilnya termasuk:

  * Jaket memproyeksikan gambar buram llama ke dinding.

  * Jaket memancarkan aroma samar acar bawang.

  * Jaket mengubah warna kerahnya menjadi pola tartan psikedelik setiap kali Dimas berkedip.

  * Jaket terus-menerus menampilkan Error 7: Koefisien Kelembapan Alpaka Tidak Valid di layar LCD kecil di lengan bajunya.




"Alpaka sialan," gumam Dimas, mengacak-acak rambutnya. Dia melirik manual raksasa itu. Di suatu tempat di halaman 947, dalam sebuah catatan kaki kecil di bawah sub-bagian berjudul "Teknik Pengawetan Sayuran dalam Kondisi Kelembapan Tinggi", ada resep acar bawang yang anehnya detail. Dimas mengabaikannya sebagai salah satu keeksentrikan Profesor Alkadri.

## Inspeksi Mendadak dan Ancaman Standardisasi

Hari audit tiba, bersamaan dengan hujan lebat yang seolah mengejek Dimas. Dia mengenakan JBC-3K dengan perasaan campur aduk antara takut dan pasrah. Jaket itu, setidaknya untuk saat ini, tampak tenang dan berwarna kuning.

Di lokasi konstruksi, Dimas disambut tidak hanya oleh mandor proyek yang bermuka masam tetapi juga oleh sosok yang lebih menakutkan: Ibu Ratna Cemplunk dari Badan Standardisasi Kegunaan Garmen Nasional (BSKGN). Ibu Ratna adalah perwujudan birokrasi yang kaku, dari rambutnya yang disanggul ketat hingga sepatunya yang mengkilap sempurna meskipun berdiri di tengah lumpur. Dia memegang clipboard dan pena dengan cengkeraman maut.

"Saudara Pranoto," kata Ibu Ratna, suaranya datar dan tanpa emosi. "Kami menerima laporan tentang penggunaan garmen non-standar di lingkungan kerja berisiko tinggi. Saya di sini untuk melakukan evaluasi kepatuhan JBC-3000 terhadap Regulasi 4B/Psi-Gamma tentang Ketahanan Warna Garmen Dalam Kondisi Presipitasi Sedang Hingga Lebat."

Jantung Dimas serasa jatuh ke sepatu botnya yang berlumpur. "I-ibu, ini hanya jaket hujan biasa..."

"Tidak ada yang 'biasa' jika menyangkut standardisasi, Saudara Pranoto," potong Ibu Ratna. "Sekarang, tolong demonstrasikan fungsi dasar penyesuaian warna sesuai Lampiran 7, Sub-ayat Delta." Dia menunjuk ke jaket Dimas. "Saya ingin melihat warna biru langit, kode hex #87CEEB."

Dimas menelan ludah. Biru langit? Dia bahkan tidak bisa membuatnya tetap kuning dengan benar. Keringat dingin mulai membasahi keningnya, bercampur dengan air hujan. Dia buru-buru mengeluarkan laptopnya yang dilindungi plastik, menyambungkannya ke jaket. Tangannya gemetar saat dia mencoba mengingat sintaks yang benar.
    
    
          // Semoga berhasil...
    MULAI_PERINTAH_INSPEKSI: WARNA_BIRU_LANGIT_PLEASSEE
      SETEL(warna_jaket, #87CEEB); // Kode dari Ibu Birokrat
      // Tolong jangan mainkan polka... tolong jangan bau acar...
    AKHIR_PERINTAH
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Tiris

IGNORE_WHEN_COPYING_END

Dia menekan Enter.

Jaket itu tidak berubah menjadi biru langit. Sebaliknya, ia mulai berkedip-kedip liar antara merah menyala, hijau neon, dan ungu tua, seperti lampu disko yang mengalami gangguan saraf. Speaker mulai mengeluarkan suara statis yang keras, diselingi dengan cuplikan acak dari siaran radio berbahasa Swahili.

"Saudara Pranoto!" Suara Ibu Ratna menajam. "Apa-apaan ini? Ini sama sekali tidak sesuai standar!"

Panik, Dimas mencoba perintah lain. Kali ini, jaket mulai bergetar hebat, dan aroma acar bawang yang kuat memenuhi udara. Mandor proyek mundur beberapa langkah, tampak khawatir.

"Saya tidak mencium adanya kepatuhan regulasi di sini!" seru Ibu Ratna, mencatat dengan marah di clipboardnya. "Garmen ini adalah ancaman bagi..."

Tiba-tiba, di tengah kekacauan, Dimas melihat pesan kesalahan yang familiar berkedip di layar LCD lengan jaket: Error 7: Koefisien Kelembapan Alpaka Tidak Valid.

## Epifani Alpaka dan Harmonik Birokrat

Putus asa, tidak tahu harus berbuat apa lagi, Dimas melakukan hal yang paling tidak logis. Dia mengetik pesan kesalahan itu langsung ke baris perintah TirisScript dan menekan Enter.

Error 7: Koefisien Kelembapan Alpaka Tidak Valid

Keheningan.

Jaket berhenti berkedip. Speaker terdiam. Getaran berhenti. Aroma acar bawang menghilang. Jaket itu kini berwarna kuning solid yang sempurna dan membosankan.

Tapi sesuatu yang lain terjadi. Port kecil di dekat ritsleting, "Port Pembuangan Statis V.0.8 Beta" yang terlupakan itu, tiba-tiba mengeluarkan dengungan bernada tinggi yang nyaris tak terdengar. Dengungan itu, secara kebetulan yang hanya mungkin terjadi dalam alam semesta yang dirancang oleh komite yang mabuk, memiliki frekuensi yang persis sama dengan frekuensi resonansi alami dari pemegang kartu nama plastik kaku yang disematkan di kerah seragam Ibu Ratna Cemplunk.

Pemegang kartu nama itu mulai bergetar. Awalnya samar, lalu semakin kuat, menghasilkan nada harmonik yang anehnya menenangkan.

Ibu Ratna berhenti mencatat. Ekspresi marahnya melunak menjadi kebingungan, lalu sedikit... senang? Dia menyentuh pemegang kartu namanya yang bergetar. "Hmm," gumamnya. "Getaran sonik yang menarik. Sesuai dengan Sub-klausa Harmonik Aksesori Birokrat 11-Gamma mengenai stimulasi frekuensi rendah untuk meningkatkan fokus..."

Sementara Ibu Ratna terganggu oleh resonansi name tag-nya, sebuah jendela bantuan kecil muncul di layar laptop Dimas, hanya terlihat olehnya:

**Bantuan Kontekstual TirisScript:**  
Anda baru saja mengaktifkan Kode Darurat Alpaka!  
Deskripsi: Memasukkan pesan Error 7 secara manual berfungsi sebagai perintah override utama untuk mengembalikan JBC-3K ke pengaturan pabrik (mode membosankan).  
Catatan: Fitur ini didokumentasikan secara samar dalam manual halaman 947, sebagai bagian dari instruksi pengawetan bawang untuk mencegah deteksi oleh auditor standar yang terlalu bersemangat.  
Peringatan: Dapat menyebabkan emisi statis frekuensi tinggi tak terduga dari port sekunder.

Dimas menatap layar, lalu ke jaket kuningnya yang sekarang tenang, lalu ke Ibu Ratna yang masih asyik dengan name tag-nya yang berdengung.

"Ya," kata Ibu Ratna akhirnya, meluruskan kembali kerahnya meskipun name tag-nya masih bergetar lembut. "Meskipun ada sedikit... anomali awal... tampaknya fungsi dasar warna solid dapat dicapai. Dan stimulasi harmonik ini... cukup inovatif. Saya akan memberikan catatan persetujuan bersyarat, menunggu tinjauan lebih lanjut terhadap potensi interferensi frekuensi pada peralatan kantor standar."

Dia memberi Dimas anggukan kaku dan berjalan pergi, meninggalkan Dimas berdiri di tengah hujan, di sebelah jaket kuning cerah yang menyimpan rahasia alpaka dan acar bawang, merasa lega sekaligus sangat, sangat bingung.

Di laboratorium bawah tanahnya, Profesor Alkadri Pongsopangestu sama sekali tidak menyadari drama yang baru saja terjadi. Dia sedang sibuk mencoba menyempurnakan fitur baru TirisScript: kemampuan jaket hujan untuk menyeduh teh chamomile suam-suam kuku secara otomatis saat tingkat stres pengguna melebihi ambang batas yang ditentukan. Bagaimanapun, inovasi tidak mengenal batas, terutama jika menyangkut menjaga pemakainya tetap kering dan sedikit bingung.

---

**Illustration:** "Anxious office worker Dimas Pranoto frantically typing on a laptop connected to a bright yellow 'Jubah Basah Cerdas 3000' raincoat which is suddenly calm and perfectly yellow. Opposite him, the stern bureaucrat Ibu Ratna Cemplunk looks momentarily distracted and slightly pleased, touching her official plastic name tag holder which is visibly vibrating intensely and humming audibly due to a subtle high-frequency noise from a tiny port on the raincoat zipper. Background shows a muddy, rainy construction site. Absurd humor, detailed, slightly surreal."
