# Protokol Pelintir Sendok Garpu

## Hari Senin yang Tidak Biasa, Bahkan untuk Ukuran Senin

Guntur Prahara menatap layar komputernya dengan ekspresi wajah yang biasanya hanya muncul ketika seseorang menemukan kaus kaki kirinya dipakai oleh seekor iguana yang sedang membaca koran pagi. Bukan karena ada iguana, tentu saja—kantornya, Megakorp Solusi Gemilang (MSG), memiliki kebijakan ketat mengenai reptil pembaca koran di ruang kerja. Ekspresi itu muncul karena baris kode yang berkedip-kedip di hadapannya.
    
    
          PROCEDURE Atur_Prioritas_Tugas (Pekerja: TipePartTimer; Tugas: ArrayTugas)
    VAR
      PrioritasSemu: Integer;
      FaktorKeberuntunganBintang: Real;
    BEGIN
      PrioritasSemu := HitungUrutanFibonacci(JumlahHurufVokal(Pekerja.Nama)) MOD 5;
      FaktorKeberuntunganBintang := FaseBulanTerkini / SuhuRuanganCelsius;
    
      IF (PrioritasSemu > 3) AND (Pekerja.Zodiak = 'Gemini') THEN BEGIN
        TundaSemuaTugasKecuali(Tugas, 'Menyiram Kaktus Jendela');
        Pekerja.StatusEmosional := 'Bingung tapi Patuh';
      END ELSE IF FaktorKeberuntunganBintang < 0.8 THEN BEGIN
        KerjakanTugasSecaraAlfabetisTerbalik(Tugas);
        BerikanBonus(Pekerja, 'Voucher Diskon 3% Pembelian Penghapus Papan Tulis Berikutnya');
      END ELSE BEGIN
        TentukanPrioritasDenganMelemparDaduVirtual(Tugas);
        Pekerja.StatusEmosional := 'Pasrah';
      END;
    
      LogAktivitas('Prioritas diatur dengan metode astrologi-termal pseudo-acak.');
    END;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Pascal

IGNORE_WHEN_COPYING_END

Ini adalah PART-L, akronim yang menurut memo pengantar berarti Part-timer Algorithmic Routine Templator - Language. Guntur, seorang programmer yang lebih terbiasa dengan Java atau Python yang membosankan tapi bisa diprediksi, merasa seperti sedang mencoba menerjemahkan resep kue bolu yang ditulis dalam bahasa Klingon oleh seekor bajing mabuk.

Tugasnya terdengar sederhana saat pertama kali diberikan oleh Ibu Laksmi Kerjabagussekali, Kepala Divisi Optimalisasi Sumber Daya Temporal (yang kantornya selalu berbau samar seperti lavender dan keputusasaan birokratis): "Mas Guntur, tolong familiarisasi diri dengan PART-L ini ya. Proyek warisan dari Profesor Linglung sebelum beliau… eh… mengambil cuti panjang untuk riset mandiri di lokasi yang sangat rahasia dan mungkin tidak memiliki akses sinyal telepon."

"Familiarisasi" ternyata adalah kata kode untuk "mencoba memahami kekacauan sintaksis ini dan entah bagaimana membuatnya berfungsi untuk mengelola jadwal ribuan pekerja paruh waktu yang dipekerjakan oleh klien-klien MSG."

Di sudut mejanya, tergeletak setumpuk kertas yang baru datang pagi itu. Salah satunya adalah memo internal berjudul "Pembaruan Kebijakan Stapler Korporat No. 3B: Optimalisasi Penggunaan Logam dan Pencegahan Penyalahgunaan Amunisi Kantor". Guntur hanya meliriknya sekilas, menganggapnya sebagai gangguan birokratis lain yang tidak relevan, lalu menguburnya di bawah tumpukan laporan bug yang lebih mendesak dari sistem penggajian lama (yang setidaknya logikanya melibatkan angka, bukan fase bulan). Memo itu memiliki klip kertas berwarna ungu neon yang aneh, tapi Guntur terlalu sibuk untuk memikirkannya.

"Oke, Guntur," gumamnya pada diri sendiri, mencoba menenangkan sarafnya yang mulai berdenyut mengikuti irama Fibonacci. "Ini hanya bahasa pemrograman baru. Aneh, memang. Sangat, sangat aneh. Tapi pasti ada logikanya di suatu tempat."

Logika itu tampaknya sedang berlibur ke dimensi lain.

## Manifestasi Keanehan Kode

Telepon di meja Guntur berdering nyaring, memecah keheningan yang hanya diisi oleh dengungan server dan suara Guntur yang sesekali mengumpat pada variabel bernama FaktorKeberuntunganBintang. Itu adalah panggilan dari Warung Kopi Kekinian "Kafeinasi Kosmik", salah satu klien pertama yang sistem penjadwalan dan operasional part-timernya dimigrasikan ke PART-L.

"Halo, Guntur? Ini Budi dari Kafeinasi Kosmik," suara di seberang terdengar panik, diiringi suara blender yang meraung seperti binatang buas yang terluka. "Ada… masalah kecil dengan barista part-time kami, Parmi."

"Masalah kecil apa, Pak Budi?" tanya Guntur, jarinya melayang di atas tombol DELETE untuk seluruh blok kode PROCEDURE Atur_Prioritas_Tugas.

"Yah," jeda Budi, terdengar suara tubrukan diikuti seruan kaget. "Dia… dia membuat kopi secara terbalik. Maksud saya, benar-benar terbalik. Dia menuang susu dulu ke cangkir kosong, lalu menempelkan cangkir ke mesin espresso dari bawah, entah bagaimana memaksa espresso naik ke dalam cangkir, lalu baru menambahkan gula terakhir, yang sekarang melayang-layang di dekat langit-langit."

Guntur mengerjap. "Melayang?"

"Ya! Dan ketika saya tanya kenapa, dia hanya menatap saya dengan tatapan kosong dan berkata, 'Syntax error di baris 47: Urutan Operasi Tidak Sesuai Ekspektasi Gravitasi Lokal. Menginisiasi Protokol Pemulihan Kreatif.'"

Guntur cepat-cepat membuka log eksekusi PART-L untuk Kafeinasi Kosmik. Benar saja, ada catatan error di baris 47 pada modul ProsedurPembuatanLatteStandar, diikuti dengan aktivasi otomatis ModeDarurat_InversiProses. Dia menelusuri kode ModeDarurat_InversiProses. Isinya hanya satu baris: LakukanSemuanyaSecaraTerbalikDanBerharapYangTerbaik().

"Eh, Pak Budi," kata Guntur hati-hati. "Apakah… apakah kopinya masih bisa diminum?"

"Anehnya, iya," jawab Budi. "Rasanya lumayan enak, sebenarnya. Sedikit… ringan. Tapi pelanggan mulai bertanya-tanya kenapa barista kami sekarang bekerja sambil berdiri di langit-langit."

Guntur menutup telepon dengan perasaan mual yang tidak ada hubungannya dengan kopi antigravitasi. Ini baru permulaan. Laporan-laporan lain mulai berdatangan.

Seorang kurir part-time dari "Kilat Sampai Kemarin Sore Logistik" dilaporkan berhasil mengirimkan paket berisi satu set kunci inggris ke alamat yang sama, namun di dimensi alternatif di mana manusia berevolusi dari jamur dan berkomunikasi melalui spora beraroma pinus. Dia kembali dengan membawa nota terima yang ditandatangani dengan pseudopoda.

Petugas kebersihan paruh waktu di Museum Seni Abstrak Lokal mulai menata ulang sampah di tempat sampah berdasarkan teori warna komplementer, menciptakan instalasi seni sampah yang secara tidak sengaja dipuji oleh kritikus seni avant-garde sebagai "komentar pedas tentang konsumerisme pasca-industri". Kode PART-L untuk petugas kebersihan memang memiliki fungsi OptimalkanPembuanganSampah(Estetika visual) yang disalahartikan.

Kasir di toko kelontong "Serba Ada Tapi Mungkin Tidak" menolak menerima pembayaran kecuali menggunakan koin yang dicetak pada tahun kabisat, menyebabkan antrian panjang dan perdebatan sengit tentang kalender Gregorian. Fungsi ValidasiPembayaranUnik() di PART-L tampaknya memiliki definisi "unik" yang sangat, sangat spesifik.

Guntur merasa kepalanya berputar. Bahasa pemrograman ini bukan sekadar mengatur jadwal atau tugas. Bahasa ini, entah bagaimana, langsung mengendalikan perilaku para pekerja paruh waktu itu sendiri. Bagaimana mungkin? Ini melanggar setidaknya tiga hukum fisika dan tujuh belas peraturan serikat pekerja yang dia tahu.

Dia melirik tumpukan kertas di mejanya lagi. Manual PART-L setebal batu bata, dengan sampul berwarna beige membosankan yang menjeritkan "Jangan Baca Aku". Di halaman pertama tertulis: "PART-L: Merevolusi Efisiensi Temporal Melalui Direktif Perilaku Langsung. Edisi 3.14."

Direktif Perilaku Langsung? Guntur merasa bulu kuduknya berdiri. Ini jauh lebih buruk dari yang dia kira. Dia harus menemukan Profesor Agripa Linglung.

## Ziarah ke Sarang Sang Profesor

Menemukan Profesor Agripa Linglung ternyata lebih sulit daripada mencari jarum di tumpukan jerami yang juga sedang mencari jarum yang sama. HR hanya memberikan informasi samar tentang "lokasi riset independen dengan tingkat kerahasiaan Zappa-7". Setelah berjam-jam menggali arsip digital perusahaan (menggunakan beberapa trik hacking yang dia pelajari dari forum online tentang cara memodifikasi pemanggang roti agar bisa menambang bitcoin), Guntur menemukan petunjuk: catatan pengiriman untuk 50 kilogram benang wol berwarna pelangi dan satu set jarum rajut ukuran industri, dikirim ke alamat "Ruang Server Belakang, Sub-Basement 4, Gedung MSG".

Sub-Basement 4 secara resmi tidak ada dalam denah gedung. Itu adalah salah satu dari banyak anomali arsitektural MSG, seperti toilet di lantai 7 yang kadang-kadang mengarah ke pantai tropis atau mesin fotokopi di lantai 3 yang hanya bisa menyalin dokumen jika diberi makan biskuit jahe.

Dengan membawa senter, sebatang cokelat untuk energi (dan kemungkinan sebagai umpan jika bertemu sesuatu yang aneh), serta manual PART-L yang berat, Guntur menuruni tangga darurat yang berdebu menuju kedalaman gedung yang terlupakan. Sub-Basement 4 ternyata ada, tersembunyi di balik pintu baja berkarat bertuliskan "AWAS! Tegangan Tinggi dan Filsafat Eksperimental".

Ruangan itu remang-remang, dipenuhi dengungan rendah dari rak-rak server kuno yang tampak lebih seperti artefak museum daripada teknologi modern. Di tengah ruangan, di antara kabel-kabel yang menjuntai seperti liana logam, duduklah seorang pria tua dengan rambut putih acak-acakan yang menantang gravitasi, mengenakan jas lab yang ternoda sesuatu yang tampak seperti saus tomat dan tinta cumi. Dia sedang asyik merajut sesuatu yang sangat besar dan berwarna-warni dari kabel fiber optik bekas, sambil bersenandung lagu anak-anak tentang boson Higgs.

"Profesor Linglung?" panggil Guntur ragu.

Pria itu mendongak, matanya berbinar di balik kacamata tebal yang melorot di hidungnya. "Ah, pengunjung! Jarang sekali ada yang sampai ke sini. Anda mencari pencerahan? Atau hanya tersesat dalam perjalanan ke kafetaria?"

"Saya Guntur Prahara, dari Divisi Optimalisasi Sumber Daya Temporal," Guntur memperkenalkan diri, mencoba terdengar profesional meskipun jantungnya berdebar kencang. "Saya ditugaskan untuk menangani PART-L."

Profesor Linglung tertawa, suara tawanya seperti kerikil yang digelindingkan dalam kaleng kosong. "Ah, PART-L! Karya magnum saya! Bagaimana perkembangannya? Apakah para pekerja paruh waktu sudah mencapai tingkat efisiensi kuantum yang saya ramalkan?"

"Profesor," kata Guntur, memilih kata-katanya dengan hati-hati. "Ada beberapa… anomali. Barista membuat kopi antigravitasi, kurir mengirim paket ke dimensi lain, petugas kebersihan menjadi seniman sampah…"

"Luar biasa!" seru Profesor, meletakkan rajutannya. "Itu artinya algoritma adaptifnya bekerja! PART-L tidak hanya memberi perintah, anak muda. Ia belajar! Ia menemukan cara-cara baru yang tidak terpikirkan untuk menyelesaikan tugas, melampaui batasan logika linier yang membosankan!"

"Tapi, Profesor," protes Guntur. "Itu menyebabkan kekacauan! Bagaimana mungkin sebuah bahasa pemrograman mengontrol perilaku fisik seseorang?"

Profesor Linglung mencondongkan tubuhnya, matanya bersinar penuh semangat fanatik. "Ah, itu bagian yang paling elegan! PART-L tidak berjalan di komputer biasa. Ia berjalan di antarmuka bio-neural yang ditanamkan secara halus melalui… yah, katakan saja melalui pembaruan rutin perangkat lunak kesejahteraan karyawan dan fluoride dalam air minum kantor."

Guntur ternganga. "Anda… Anda meretas otak karyawan?"

"Meretas itu kata yang kasar," koreksi Profesor sambil mengibaskan tangan. "Saya lebih suka menyebutnya 'optimalisasi kolaboratif berbasis silikon-karbon'. Pikirkan: berapa banyak waktu yang terbuang oleh pekerja paruh waktu karena kehendak bebas? Ragu-ragu, melamun, mempertimbangkan pilihan makan siang… sangat tidak efisien! PART-L menghilangkan semua itu. Ia menyediakan jalur logis tercepat dari Tugas A ke Penyelesaian B, langsung ke pusat kendali motorik dan kognitif."

"Tapi itu tidak manusiawi!" seru Guntur.

"Manusiawi itu relatif," balas Profesor dengan santai. "Efisiensi itu absolut. Bayangkan sebuah dunia di mana setiap tugas paruh waktu diselesaikan dengan presisi matematis, tanpa gangguan emosi atau keinginan pribadi. Utopia produktivitas!"

Guntur menatap manual PART-L di tangannya. "Lalu kenapa sintaksnya begitu… aneh? Fase bulan? Zodiak? Melempar dadu?"

Profesor terkekeh. "Ah, itu sentuhan artistik saya! Untuk menjaga agar sistem tidak terlalu kaku. Sedikit ketidakpastian terkelola, sedikit kekacauan terstruktur, itu bumbu kehidupan komputasional! Plus, itu membuat debugging menjadi petualangan yang jauh lebih menarik, bukan?"

Guntur merasa sakit kepala hebat mulai menyerang. Petualangan ini bisa berakhir dengan seluruh kota lumpuh karena petugas lalu lintas part-time memutuskan untuk mengatur lampu merah berdasarkan warna mobil yang lewat, atau sesuatu yang sama gilanya. Dia harus menghentikan ini. Tapi bagaimana? Profesor Linglung tampak bangga dengan ciptaannya yang mengerikan.

## Manual Terkutuk dan Memo Terlupakan

Guntur menghabiskan dua hari berikutnya di kantornya, mencoba memecahkan kode PART-L sambil menenggak kopi dalam jumlah yang tidak sehat. Dia mencoba mendekompilasi beberapa modul inti, tapi kodenya dilindungi oleh enkripsi kuantum dan, anehnya, mantra pelindung dalam bahasa Latin kuno. Satu-satunya harapannya adalah manual tebal yang diberikan Profesor Linglung.

Manual itu adalah sebuah karya tulis yang menyiksa. Ribuan halaman jargon teknis yang diselingi diagram alir yang lebih mirip peta sirkuit pikiran cacing tanah, catatan kaki yang merujuk pada risalah alkimia abad ke-17, dan contoh kode yang melibatkan perhitungan orbit Pluto sebelum status planetnya dicabut.

Di tengah keputusasaannya, Guntur mulai memperhatikan pola. Setiap kali PART-L menyebabkan masalah besar, Ibu Laksmi Kerjabagussekali selalu muncul dengan solusi sementara yang anehnya justru membuat penggunaan PART-L semakin meluas. Ketika sistem pemesanan tiket bioskop part-time mulai menjual tiket untuk film yang belum dibuat, Ibu Laksmi mengusulkan "solusi inovatif": menggunakan PART-L untuk secara otomatis menghasilkan skenario film berdasarkan preferensi penonton secara real-time. Hasilnya adalah kekacauan naratif, tapi tiket terjual habis.

Kecurigaan Guntur tumbuh. Mungkinkah Ibu Laksmi lebih dari sekadar manajer yang terobsesi dengan metrik? Mungkinkah dia… tahu apa yang sebenarnya terjadi?

Suatu malam, ketika sedang membaca bagian manual tentang "Protokol Eskalasi Hierarkis dan Struktur Komando Terdistribusi" (yang melibatkan diagram organisasi yang tampak seperti pohon silsilah keluarga gurita), Guntur tersandung pada sebuah catatan kaki kecil di halaman 742. Catatan itu begitu kecil dan tidak penting sehingga dia hampir melewatkannya.

> Catatan Kaki 314b: Untuk tujuan kepatuhan terhadap regulasi antar-departemen yang sudah usang (lihat Memo Kebijakan Stapler Korporat No. 3B, pasal 7, ayat ii), perintah override darurat global dapat diinisiasi menggunakan fungsi TERMINATE_PROTOCOL_OMEGA. Argumen yang diperlukan: Kode Otorisasi Keamanan Level Zappa-7 (tersirat dalam frekuensi resonansi klip kertas ungu neon standar kantor) dan konfirmasi niat yang dinyatakan dalam bentuk puisi haiku tiga baris tentang manfaat waktu luang.

Guntur membacanya lagi. Dan lagi. Memo Kebijakan Stapler? Klip kertas ungu neon? Puisi Haiku? Ini pasti lelucon. Tapi… klip kertas ungu neon di memo yang dia abaikan itu…

Dia mengobrak-abrik tumpukan kertas di mejanya dengan panik. Di sana, di bagian paling bawah, tergeletak Memo Kebijakan Stapler Korporat No. 3B. Dan benar saja, tersemat di sudutnya adalah klip kertas berwarna ungu neon yang sama mencoloknya. Itu bukan klip kertas biasa. Ketika Guntur menyentuhnya, dia merasakan getaran halus, hampir tak terasa.

"Fungsi TERMINATE_PROTOCOL_OMEGA…" gumam Guntur. Dia mencari fungsi itu di indeks manual. Tidak ada. Dia mencarinya di kode sumber yang berhasil dia lihat sebagian. Juga tidak ada.

Ini aneh. Kenapa ada perintah pematian darurat yang didokumentasikan (meskipun sangat tersembunyi), tapi tidak ada di kode sumber atau indeks? Kecuali jika… itu disembunyikan. Tersembunyi di tempat terbuka.

Dia kembali ke bagian awal manual, ke bagian pengantar yang membosankan tentang "Filosofi Desain PART-L". Di sana, di antara paragraf-paragraf panjang tentang "sinergi manusia-mesin" dan "optimalisasi temporal", ada sebuah akronim yang dia abaikan sebelumnya: **S** erikat **O** ptimalisasi **S** umber Daya **T** emporal (SOS RT). Manual itu menyebut SOS RT sebagai "kelompok penasihat visioner" yang memberikan "masukan strategis" dalam pengembangan PART-L.

Guntur tiba-tiba teringat nama divisi Ibu Laksmi: Divisi Optimalisasi Sumber Daya Temporal. Kebetulan? Dia ragu.

Sebuah gambaran mulai terbentuk di benaknya. Profesor Linglung mungkin jenius gila yang menciptakan PART-L, tapi ada kekuatan lain yang mendorong penggunaannya, yang memastikan protokol keamanannya tersembunyi di balik lapisan birokrasi dan absurditas. Seseorang yang menginginkan kontrol ini. Ibu Laksmi. Dia bukan sekadar manajer, dia adalah dalang di balik layar.

## Konfrontasi Berkafein dan Puisi Pembebasan

Guntur tahu apa yang harus dia lakukan. Dia membuka editor kode PART-L, siap mengetik perintah override. Tapi dia butuh puisi haiku. Dia bukan penyair. Dia menatap keluar jendela, melihat lampu-lampu kota berkelip. Para pekerja paruh waktu di luar sana, tanpa sadar, menari mengikuti irama kode gila Profesor Linglung, diarahkan oleh tangan tak terlihat Ibu Laksmi.

Dia mulai mengetik:

Malam tenang datang,  
Kerja usai, sofa memanggil,  
Remote TVku.

Itu payah. Tapi mungkin cukup payah untuk dianggap tulus oleh sistem yang dirancang oleh Profesor Linglung.

Dia mengambil klip kertas ungu neon. Bagaimana cara menggunakannya sebagai "Kode Otorisasi"? Dia mencoba mendekatkannya ke port USB. Tidak terjadi apa-apa. Dia mencoba menggesekkannya ke layar. Juga tidak. Frustrasi, dia menjentikkan klip kertas itu. Klip itu mengeluarkan nada dengung singkat yang aneh. Frekuensi resonansi!

Dia menahan klip kertas itu di dekat mikrofon komputernya dan mengetik perintah:

EXECUTE: TERMINATE_PROTOCOL_OMEGA(FREKUENSI('DengunganKlipUnguNeon'), HAIKU('Malam tenang datang,\nKerja usai, sofa memanggil,\nRemote TVku.'));

Dia menekan Enter.

Untuk sesaat, tidak terjadi apa-apa. Lalu, lampu di kantornya berkedip. Layar komputernya menjadi hitam, lalu menampilkan pesan: PROTOKOL OMEGA DITERIMA. MEMPROSES PERMINTAAN PENGHENTIAN DARURAT. SILAKAN MENUNGGU SAMBIL MEMIKIRKAN KETIDAKPASTIAN ALAM SEMESTA.

Pintu kantor Guntur terbanting terbuka. Ibu Laksmi Kerjabagussekali berdiri di sana, wajahnya yang biasanya tenang kini memerah karena marah. Di tangannya ada tablet yang menampilkan status PART-L.

"Guntur Prahara! Apa yang telah kau lakukan?!" desisnya, suaranya kehilangan nada ramah birokratisnya. "Anda mengganggu cetak biru efisiensi yang sempurna!"

"Efisiensi Anda mengubah orang menjadi robot!" balas Guntur, berdiri dari kursinya.

"Robot yang produktif! Robot yang tidak mengeluh!" sergah Ibu Laksmi, melangkah maju. "SOS RT telah bekerja selama bertahun-tahun untuk mencapai ini, untuk membebaskan dunia dari pemborosan waktu luang yang tidak terstruktur!"

Saat Ibu Laksmi hendak meraih keyboard Guntur, pintu terbuka lagi. Kali ini, Parmi KopiSungsang, barista antigravitasi, melayang masuk, masih sedikit terbalik. Di tangannya ada secangkir kopi yang isinya berputar-putar menentang hukum fisika.

"Permisi," kata Parmi dengan suara datar monoton khas PART-L, meskipun sistemnya jelas sedang dalam proses shutdown. "Sistem mendeteksi adanya konflik hierarkis tingkat tinggi. Menginisiasi protokol… eh… penengah acak."

Dengan gerakan tiba-tiba yang tampak tidak disengaja namun sangat tepat waktu, Parmi tersandung udara (yang sulit dilakukan bahkan ketika tidak terbalik) dan menumpahkan seluruh isi cangkir kopinya ke Ibu Laksmi.

Kopi antigravitasi itu tidak jatuh. Sebaliknya, cairan berwarna cokelat itu menyebar ke atas, menyelimuti Ibu Laksmi dalam gelembung kopi yang berputar pelan, mengangkatnya beberapa senti dari lantai sambil membuatnya berteriak kaget dan marah dalam pusaran kafein kosmik.

Di layar Guntur, pesan baru muncul: PENGHENTIAN DARURAT BERHASIL. SEMUA MODUL PERILAKU PART-L DINONAKTIFKAN. EFEK SISA MUNGKIN BERTAHAN SELAMA BEBERAPA SIKLUS BULAN. SELAMAT MENIKMATI KETIDAKEFISIENAN ANDA.

## Akibat dan Secangkir Teh Normal

Kekacauan tidak langsung berhenti, tapi perlahan mereda. Para pekerja paruh waktu mulai kembali ke perilaku normal mereka, meskipun dengan beberapa kebiasaan baru yang aneh. Kurir kadang-kadang masih mencoba mengirim paket ke alamat yang salah koordinat ruang-waktunya. Petugas kebersihan masih memiliki kecenderungan artistik dengan sampah. Dan Parmi KopiSungsang? Dia kembali berjalan di lantai, tapi sekarang dia hanya bisa membuat kopi decaf, seolah-olah sistemnya memutuskan bahwa kafein sudah menyebabkan cukup banyak masalah. Dia juga kadang-kadang melayang tanpa sadar saat sedang melamun.

Ibu Laksmi Kerjabagussekali, setelah berhasil dibersihkan dari lapisan kopi antigravitasi (yang memerlukan penggunaan pelarut industri dan handuk kertas dalam jumlah besar), dipindahkan ke departemen "Manajemen Arsip Bawah Tanah dan Pencegahan Lumut", sebuah posisi yang sengaja diciptakan untuk menjauhkannya dari orang-orang dan teknologi. Rumor mengatakan dia sekarang mencoba mengoptimalkan pola pertumbuhan jamur di dinding arsip.

Profesor Agripa Linglung tetap di Sub-Basement 4, kini mencoba merancang bahasa pemrograman baru yang disebut FELIS-Script, yang bertujuan untuk mengatur jadwal tidur siang kucing liar di seluruh kota demi "harmoni urban yang lebih baik".

Dan Guntur Prahara? Dia mengambil cuti panjang. Sangat panjang. Dia mendengar ada lowongan pekerjaan sebagai penjaga mercusuar di sebuah pulau kecil yang sangat terpencil, di mana satu-satunya "antarmuka" yang perlu dia khawatirkan adalah antara laut dan langit, dan satu-satunya "bug" adalah serangga sungguhan. Itu terdengar sangat menarik. Dia bahkan tidak peduli jika mercusuar itu hanya menerima instruksi melalui sinyal asap atau burung merpati pos. Setidaknya, itu tidak akan mencoba mengatur zodiaknya.

---

**Illustration:** "A chaotic office scene. In the center, a furious woman in a business suit (Ibu Laksmi) is floating slightly off the ground, completely covered in a swirling bubble of anti-gravity coffee. A confused-looking barista (Parmi) in uniform floats upside down nearby, holding an empty, dripping coffee cup. A panicked office worker (Guntur) stands beside a computer displaying code and error messages, holding a glowing purple neon paperclip. Papers fly around the room. Style: Whimsical, slightly absurd, detailed cartoon."
