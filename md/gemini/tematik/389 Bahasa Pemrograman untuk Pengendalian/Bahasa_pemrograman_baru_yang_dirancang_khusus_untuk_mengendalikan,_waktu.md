# Insiden Pengulangan Kopi Pagi

Raditya Nugraha menatap layar komputernya dengan intensitas yang biasanya hanya ia cadangkan untuk memilih topping piza pada Jumat malam atau mengamati pergerakan semut yang mencurigakan di dekat tempat sampahnya. Di hadapannya terpampang bukan kode Python yang membosankan atau rentetan email dari manajemen menengah yang menuntut laporan tentang laporan sebelumnya, melainkan sesuatu yang jauh lebih... aneh. Kronolek.

Nama itu sendiri terdengar seperti persilangan antara merek sereal sarapan serat tinggi dan penyakit pencernaan langka. Kenyataannya, Kronolek adalah gagasan terbaru—dan mungkin paling gegabah—dari Dr. Rembulan Puspita, kepala divisi Riset & Pengembangan (yang kebetulan juga satu-satunya anggota divisi tersebut) di PT Sinkronisitas Semesta. Perusahaan ini, yang namanya terdengar jauh lebih megah daripada kenyataannya yang menempati dua lantai kusam di atas toko reparasi penyedot debu antik, memiliki misi yang samar-samar didefinisikan untuk "menyelaraskan potensi masa depan dengan ketidaknyamanan masa kini". Apa pun artinya itu.

Kronolek, menurut memo pengantar yang ditulis Dr. Rembulan di belakang serbet kertas dengan saus tomat samar di sudutnya, adalah "bahasa pemrograman intuitif untuk manipulasi temporal skala mikro". Intuitif, dalam kamus Dr. Rembulan, tampaknya berarti "hanya dapat dipahami setelah tiga cangkir kopi super pekat dan perenungan mendalam tentang sifat paradoks kausalitas sambil mendengarkan lagu paus secara terbalik".

Tugas Raditya, sebagai programmer junior yang nasibnya tampaknya selalu menempatkannya di ujung penerima proyek-proyek paling tidak masuk akal di perusahaan, adalah "mendokumentasikan dan menguji fungsionalitas dasar" Kronolek. Ini terdengar cukup sederhana, kecuali "fungsionalitas dasar" melibatkan perintah seperti REWIND(target_event, duration) dan FAST_FORWARD(process, acceleration_factor). Dokumentasi yang ada sejauh ini hanyalah serangkaian coretan tangan Dr. Rembulan yang lebih mirip diagram konspirasi tentang hubungan rahasia antara pola migrasi burung camar dan harga saham produsen penjepit kertas.

"Oke, mari kita coba sesuatu yang sederhana," gumam Raditya pada dirinya sendiri, jari-jarinya melayang di atas keyboard. "Bagaimana kalau... membatalkan email memalukan yang baru saja kukirim ke Pak Hardjanto?"

Pak Hardjanto adalah manajer departemennya, seorang pria yang mengukur nilai seorang karyawan berdasarkan ketebalan laporan status mingguan mereka dan keteraturan tepi staples pada dokumen yang diserahkan. Raditya baru saja mengirim email yang seharusnya berisi lampiran revisi anggaran kuartal, tetapi secara tidak sengaja malah melampirkan meme kucing bermain piano dengan judul "Mood Senin Pagi".

Raditya mengetik dengan hati-hati:  
REWIND(email_send_event('hardjanto.s@sinkronisitas.co.id', subject='Re: Revisi Anggaran'), duration='15s');  
CANCEL_ACTION(email_composition('hardjanto.s@sinkronisitas.co.id'));  
// Semoga berhasil.

Dia menekan Enter. Tidak ada ledakan. Tidak ada kilatan cahaya ungu. Layarnya hanya berkedip sejenak, dan email di folder "Terkirim"-nya lenyap. Sebagai gantinya, draf email yang belum selesai kembali muncul di layarnya, tanpa lampiran kucing.

"Wow," Raditya bersandar. "Ini... sebenarnya berhasil." Senyum licik mulai terbentuk di wajahnya. Potensi kemalasan dan penghindaran tanggung jawab yang baru saja terbuka di hadapannya sungguh memabukkan. Lupa tenggat waktu? FAST_FORWARD(meeting_duration, factor=3.0). Mengatakan sesuatu yang bodoh dalam rapat? REWIND(verbal_gaffe, '10s'); INSERT(intelligent_sounding_comment). Kopi paginya terlalu dingin? REWIND(coffee_cooling_process, '5m'); APPLY_HEAT(target='mug_contents', level='perfect').

Dunia, atau setidaknya kehidupan kantornya yang monoton, adalah tiram temporalnya.

## Eksperimen Pagi dan Aroma Kopi Basi

Beberapa hari berikutnya, Raditya menggunakan Kronolek dengan antusiasme seorang anak kecil yang baru diberi kunci toko permen temporal. Dia menggunakannya untuk hal-hal sepele: memundurkan waktu beberapa detik untuk menangkap pulpen yang jatuh sebelum menyentuh lantai, mempercepat proses booting komputernya yang terkenal lamban (meskipun ini menghasilkan efek samping aneh di mana jam sistemnya sekarang secara permanen tiga menit lebih cepat dari waktu universal), dan bahkan mencoba mengoptimalkan waktu seduh teh celupnya seperti yang selalu dikeluhkan Dr. Rembulan.

Perintahnya menjadi lebih berani, meskipun masih dalam skala mikro.  
OPTIMIZE_PATH(self, destination='pantry', avoid='Pak Hardjanto', priority='high');  
PREFETCH(coffee_machine_state, time='-2m'); // Cek apakah masih ada kopi.  
POSTPONE(task='laporan_status_mingguan', duration='2h', justification='mendadak_terinspirasi_inovasi_radikal');

Kehidupan kantor menjadi jauh lebih tertahankan. Dia berhasil menghindari tiga pertemuan "penyelarasan sinergi" yang membosankan dan secara ajaib selalu memiliki kopi panas yang menunggunya di pantry. Dia bahkan mulai bereksperimen dengan PREDICTIVE_TEXT_COMPLETION untuk email-emailnya, yang menghasilkan beberapa balasan yang sangat efisien tetapi agak membingungkan secara sintaksis kepada klien.

Masalah mulai muncul pada suatu Selasa pagi yang tampak biasa saja. Raditya, dalam upaya untuk mencapai tingkat efisiensi kafein puncak, mencoba menyempurnakan suhu dan waktu ekstraksi mesin kopi kantor yang rewel menggunakan Kronolek. Dia baru saja menumpahkan sedikit kopi panas ke kemeja putih favoritnya (satu-satunya yang tidak memiliki noda misterius atau lubang kecil).

"Sial!" rutuknya. "Oke, Kronolek, jangan kecewakan aku sekarang."

Dia buru-buru kembali ke kubikelnya, mengabaikan tatapan ingin tahu dari Susi, sekretaris departemen yang ceria dan efisien, yang sedang berjalan menuju mesin fotokopi dengan setumpuk dokumen. Di depan komputernya, Raditya mengetik dengan panik:

// Darurat Kopi Tumpah!  
target_spill = IDENTIFY_EVENT(type='liquid_spill', location='Raditya_shirt', time='approx -15s');  
IF (target_spill != null) {  
REWIND(target_spill, duration='20s');  
INSERT_ACTION(self, action='sidestep_clumsily', timing='T-1s_before_spill');  
} ELSE {  
LOG_ERROR('Gagal mengidentifikasi tumpahan. Kemeja mungkin memang ditakdirkan ternoda.');  
}  
// Semoga kali ini kemejaku selamat.

Dia menekan Enter, mungkin sedikit terlalu keras. Layarnya berkedip lebih lama dari biasanya. Ada suara mendengung aneh dari unit pendingin komputernya, suara yang biasanya tidak pernah terdengar di atas dengungan umum kantor. Kemejanya, secara ajaib, kembali bersih dan kering.

"Yes!" Raditya mengepalkan tinjunya. Dia bersandar lega, menyesap kopinya yang sekarang (berkat intervensi Kronolek sebelumnya) memiliki suhu sempurna. Dia tidak menyadari bahwa di ujung lorong, Susi baru saja sampai di depan mesin fotokopi, meletakkan dokumennya, dan berbalik untuk mengambil kertas tambahan.

Lima belas detik kemudian, Susi sampai di depan mesin fotokopi lagi, meletakkan tumpukan dokumen yang sama persis, dan berbalik untuk mengambil kertas tambahan.

Lima belas detik setelah itu, Susi sekali lagi tiba di depan mesin fotokopi...

## Anomali Mesin Fotokopi dan Memo Tentang Déjà Vu

Awalnya, tidak ada yang memperhatikan. Kantor adalah tempat di mana pengulangan kecil sering terjadi tanpa disadari. Orang-orang berjalan di koridor yang sama, menggunakan mesin kopi yang sama, mengeluh tentang hal yang sama. Namun, pola Susi mulai menjadi terlalu... presisi.

Raditya pertama kali menyadarinya ketika dia pergi ke pantry untuk isi ulang kopi (dia sekarang membutuhkan lebih banyak kafein untuk mengelola potensi temporal yang baru ditemukannya). Dia melihat Susi berjalan menuju mesin fotokopi dengan ekspresi ceria yang sama, tumpukan dokumen yang sama. Aneh, pikirnya, bukankah dia baru saja dari sana?

Dia kembali ke mejanya. Lima menit kemudian, dia perlu mencetak sesuatu. Dia berjalan ke mesin fotokopi. Susi ada di sana, baru saja meletakkan dokumennya, berbalik untuk mengambil kertas.

"Pagi, Mas Radit!" sapanya dengan ceria, sama seperti lima menit yang lalu.

"Pagi, Sus," jawab Raditya, sedikit bingung. "Sibuk fotokopi, ya?"

"Iya, nih, laporan buat Pak Hardjanto," katanya sambil meraih laci kertas.

Raditya kembali ke mejanya, perasaan tidak enak mulai menjalari tulang punggungnya. Dia membuka log Kronolek-nya. Tidak ada pesan kesalahan eksplisit dari perintah terakhirnya. Hanya beberapa peringatan samar tentang "potensi ketidakstabilan kausalitas lokal minor" dan "efek samping tak terduga pada pengamat dalam radius 10 meter jika variabel target_event tidak didefinisikan secara unik".

Variabel tidak didefinisikan secara unik? Raditya berpikir keras. Perintah IDENTIFY_EVENT miliknya cukup spesifik: tumpahan cairan di kemejanya sekitar 15 detik yang lalu. Apa lagi yang mungkin terjadi sekitar waktu itu dalam radius 10 meter? Dia melirik ke lorong. Mesin fotokopi berjarak sekitar delapan meter dari kubikelnya. Dan Susi... Susi sedang berjalan menuju mesin fotokopi tepat saat dia menumpahkan kopinya.

Oh, tidak.

Kepanikan dingin mulai menggantikan kehangatan kafein. Dia tidak hanya memundurkan waktu untuk tumpahan kopinya. Dia mungkin secara tidak sengaja menangkap Susi dan mesin fotokopi dalam jaring temporalnya. Dia telah menciptakan... loop. Loop waktu lima belas detik yang sangat spesifik, hanya memengaruhi Susi dan mesin fotokopi.

Dia mengintip dari balik dinding kubikelnya. Benar saja, Susi kembali mendekati mesin fotokopi, senyum ceria, tumpukan dokumen. Dia meletakkannya, berbalik, menyapa seorang kolega yang lewat ("Pagi, Mas Agung!"), meraih kertas... lalu seolah-olah di-reset, dia kembali beberapa langkah di koridor, berjalan maju lagi, senyum ceria, tumpukan dokumen...

"Ini buruk," bisik Raditya. "Ini sangat, sangat buruk."

Lebih buruk lagi, Pak Hardjanto mulai memperhatikan. Bukan loop waktu Susi secara langsung—birokrat sejati seperti Pak Hardjanto memiliki ketahanan alami terhadap anomali temporal minor—tetapi dia memperhatikan sesuatu yang lain.

"Raditya!" Suara Pak Hardjanto memecah keheningan kantor yang sekarang terasa tegang. "Bisa ke ruangan saya sebentar?"

Raditya menelan ludah. Dia berjalan ke kantor Pak Hardjanto, berusaha terlihat sesantai mungkin, yang sulit dilakukan ketika kau tahu sekretaris departemenmu terjebak dalam siklus fotokopi abadi karena kesalahanmu.

"Duduk," kata Pak Hardjanto, menunjuk kursi di depan mejanya yang rapi tanpa cela. Di sudut mejanya, bertengger sebuah stapler berwarna perak metalik yang tampak kokoh dan agak terlalu besar untuk kebutuhan kantor biasa. Pak Hardjanto sangat protektif terhadap stapler itu. Ada rumor bahwa itu adalah warisan dari kakek buyutnya yang merupakan seorang penemu eksentrik, tapi kebanyakan orang menganggap itu hanya stapler yang bagus.

"Ada masalah, Pak?" tanya Raditya, mencoba menjaga suaranya tetap stabil.

Pak Hardjanto menyipitkan matanya. "Saya baru saja menerima laporan status mingguan dari Susi." Dia mengangkat selembar kertas. "Dan laporan ini... identik. Kata demi kata, titik koma demi titik koma, dengan laporan yang dia serahkan lima belas menit yang lalu. Dan lima belas menit sebelum itu."

Raditya membeku. Tentu saja. Susi terjebak dalam loop sebelum dia sempat mendistribusikan laporan yang sudah difotokopi. Dia terus mencetak salinan yang sama karena itulah tugas yang sedang dia lakukan saat loop dimulai.

"Mungkin... mungkin ada kesalahan di mesin fotokopi, Pak?" Raditya mencoba berkelit. "Atau mungkin... déjà vu massal?"

Pak Hardjanto tidak tampak terhibur. "Déjà vu massal tidak menjelaskan mengapa penggunaan kertas di mesin fotokopi melonjak 300% dalam satu jam terakhir menurut sistem inventaris otomatis kita. Saya curiga ada inefisiensi operasional yang signifikan di sini, Raditya. Mungkin terkait dengan proyek 'eksperimental' yang sedang Anda kerjakan?" Tatapannya tajam.

Raditya merasa seperti tertangkap basah mencuri kue dari toples waktu. "Proyek Kronolek, Pak? Itu... itu hanya dokumentasi, Pak. Tidak ada yang operasional." Kecuali mengubah masa lalu untuk menyelamatkan kemeja dan secara tidak sengaja menjebak sekretaris dalam neraka birokrasi pribadi, tambahnya dalam hati.

"Hmm," gumam Pak Hardjanto. "Saya ingin memo penjelasan lengkap tentang fenomena laporan identik ini di meja saya sebelum jam makan siang. Dalam rangkap tiga. Dan pastikan staplesnya rapi." Dia menepuk stapler kesayangannya dengan penuh arti.

Raditya keluar dari ruangan Pak Hardjanto dengan perasaan campur aduk antara panik dan absurditas situasi. Dia harus memperbaiki loop Susi, dan dia harus melakukannya sebelum Pak Hardjanto menyadari bahwa masalahnya jauh lebih aneh daripada sekadar mesin fotokopi rusak.

## Konsultasi Temporal dengan Dr. Rembulan

Satu-satunya orang yang mungkin bisa membantunya adalah pencipta kekacauan ini sendiri: Dr. Rembulan Puspita. Raditya bergegas ke laboratorium R&D, yang lebih mirip sarang seorang ilmuwan gila yang juga seorang hoarder kompulsif. Papan tulis dipenuhi persamaan yang tampak seperti hasil perkelahian antara fisikawan teoretis dan seekor cumi-cumi. Prototipe perangkat aneh tergeletak di mana-mana, termasuk sesuatu yang tampak seperti pemanggang roti yang terhubung ke helm sepeda.

Dr. Rembulan sendiri sedang duduk di mejanya, menatap tajam ke dalam cangkir tehnya seolah-olah mencoba membaca masa depan di daun teh basi.

"Dokter!" seru Raditya, terengah-engah. "Kita punya masalah besar!"

Dr. Rembulan mendongak, matanya yang sedikit juling tampak tidak fokus sejenak sebelum akhirnya mengenali Raditya. "Ah, Nugraha. Masalah? Jangan bilang kau menemukan bug lagi di fungsi SYNCHRONIZE_BREAKFAST_TOASTINESS? Aku hampir yakin sudah memperbaikinya."

"Bukan itu, Dok! Ini Kronolek! Saya... saya tidak sengaja menciptakan loop waktu kecil."

Dr. Rembulan mengerjap. "Loop waktu? Skala apa? Kosmik? Geologis? Atau hanya jenis 'aduh-kunciku-tertinggal-lagi'?"

"Skala Susi-dan-mesin-fotokopi, Dok! Dia terjebak mengulang lima belas detik terakhir!"

Ketertarikan Dr. Rembulan terusik. "Lima belas detik? Menarik. Interval yang sangat spesifik. Apakah kau menggunakan REWIND dengan parameter IDENTIFY_EVENT yang ambigu?"

"Saya mencoba membatalkan tumpahan kopi di kemeja saya!" Raditya mengaku.

Dr. Rembulan mengangguk perlahan. "Ah, tumpahan kopi. Musuh bebuyutan efisiensi pagi. Ya, ya, IDENTIFY_EVENT bisa jadi licik. Dia cenderung menangkap 'peristiwa signifikan terdekat dalam kerucut cahaya kausalitas'. Jika Susi sedang melakukan sesuatu yang repetitif dan cukup dekat saat kau memicu perintah... poof! Kau mendapatkan resonansi temporal lokal."

"Resonansi temporal lokal?" ulang Raditya ngeri. "Bagaimana cara menghentikannya?"

Dr. Rembulan mulai mondar-mandir di antara tumpukan jurnal ilmiah dan kabel-kabel yang berserakan. "Menghentikan loop stabil itu rumit, Nugraha. Kau tidak bisa begitu saja menggunakan REWIND lagi, itu bisa menyebabkan paradoks atau, lebih buruk lagi, membuat loopnya menjadi permanen atau tidak stabil."

"Tidak stabil?"

"Ya. Bayangkan loopnya mulai menyusut atau meluas. Atau mulai tumpang tindih dengan dirinya sendiri. Kita bisa berakhir dengan Susi yang berlipat ganda atau mesin fotokopi yang mulai mencetak dokumen dari masa depan yang belum ditulis. Berantakan sekali."

Raditya merasa mual. "Jadi, apa yang kita lakukan?"

Dr. Rembulan berhenti mondar-mandir dan menatap sebuah diagram di papan tulis yang menggambarkan sesuatu yang tampak seperti donat yang terpelintir. "Ada... ada satu fungsi eksperimental. Aku belum sepenuhnya mengujinya. Namanya STABILIZE_LOCAL_TIMELINE."

"Stabilkan? Kedengarannya bagus!" kata Raditya penuh harap.

"Ya, tapi dia membutuhkan 'jangkar temporal' yang sangat stabil dan input parameter yang sangat presisi terkait frekuensi loop dan vektor drift kausalitasnya. Salah sedikit saja..." Dr. Rembulan bergidik. "Jangan tanya."

"Jangkar temporal? Apa itu?"

Dr. Rembulan mengetuk-ngetukkan jarinya ke dagu. "Sesuatu yang memiliki... ketahanan inheren terhadap fluktuasi temporal. Sesuatu yang padat, stabil, mungkin dengan struktur atomik yang unik. Aku pernah berteori bahwa beberapa paduan logam berat tertentu..." Matanya tiba-tiba melebar. "Tunggu sebentar. Stapler Pak Hardjanto!"

Raditya menatapnya tidak percaya. "Stapler?"

"Ya! Aku selalu curiga ada sesuatu yang aneh dengan benda itu. Beratnya tidak sesuai dengan ukurannya. Dan kilauannya... itu bukan baja tahan karat biasa. Aku bertaruh itu terbuat dari paduan Chrononium-Iridium yang sangat langka! Itu bisa menjadi jangkar temporal yang sempurna!"

Raditya tidak tahu harus tertawa atau menangis. Nasib sekretaris departemen mereka, dan mungkin kewarasan seluruh kantor, sekarang bergantung pada stapler manajernya.

## Operasi Penyelamatan Stapler dan Debugging Kausalitas

Rencananya sederhana dalam konsepnya, tetapi mengerikan dalam pelaksanaannya. Mereka perlu:

  1. Meminjam (baca: mengambil diam-diam) stapler Pak Hardjanto.

  2. Membawanya ke dekat Susi dan mesin fotokopi yang terjebak loop.

  3. Menggunakan komputer Raditya (satu-satunya yang terhubung ke Kronolek) untuk menjalankan perintah STABILIZE_LOCAL_TIMELINE dengan stapler sebagai jangkar.

  4. Berdoa agar tidak ada yang meledak atau berubah menjadi puding temporal.




Langkah pertama adalah yang paling sulit. Pak Hardjanto menjaga stapler-nya seperti naga menjaga harta karun. Raditya harus menciptakan pengalihan.

"Dokter," kata Raditya, "Bisakah Anda... bisakah Anda menelepon Pak Hardjanto dan menanyakan sesuatu yang sangat rumit dan birokratis tentang formulir pengajuan dana riset terbaru? Sesuatu yang akan membuatnya sibuk selama setidaknya lima menit?"

Dr. Rembulan tampak ragu. "Formulir? Aku benci formulir. Mereka menyedot jiwa." Tapi melihat kepanikan di mata Raditya, dia menghela napas. "Baiklah. Demi ilmu pengetahuan... dan menghindari Susi berlipat ganda."

Sementara Dr. Rembulan melibatkan Pak Hardjanto dalam percakapan telepon yang menyiksa tentang perbedaan antara lampiran sub-bagian C dan adendum klausa 4b, Raditya menyelinap ke kantor Pak Hardjanto. Stapler itu ada di sana, berkilauan di bawah lampu neon. Rasanya memang anehnya berat. Dia mengambilnya dengan hati-hati, merasa seperti mencuri artefak kuno.

Dia bergegas kembali ke lorong, di mana Dr. Rembulan sudah menunggunya dengan laptop Raditya. Susi masih mengulang siklusnya: jalan, letakkan dokumen, balik badan, sapa kolega (kali ini Mas Budi dari Akunting), ambil kertas, reset. Mesin fotokopi berdengung monoton, mengeluarkan salinan laporan yang sama.

"Cepat, Nugraha!" bisik Dr. Rembulan. "Aku hanya bisa membuatnya membahas peraturan ukuran font margin selama ini!"

Raditya meletakkan stapler di atas mesin fotokopi. Dia membuka antarmuka Kronolek di laptopnya. Layar terminal berkedip menantang.

"Parameter, Dokter! Apa parameternya?"

Dr. Rembulan mengamati Susi dengan intens. "Frekuensi loop... sekitar 0.067 Hertz. Vektor drift... tampaknya minimal, syukurlah. Radius... coba 5 meter untuk amannya. Durasi stabilisasi... hmm, buat saja tak terbatas untuk sekarang, kita bisa menonaktifkannya nanti. Kode alasan... '001: Kesalahan Pengguna Akibat Kafein'."

Raditya mengetik secepat mungkin:  
STABILIZE_LOCAL_TIMELINE(anchor='Hardjanto_stapler_obj', frequency='0.067Hz', drift_vector='<0.001, 0, 0>', radius='5m', duration='infinite', reason_code='001');  
// Tolong jangan meledak.

Dia menekan Enter.

Tidak ada ledakan. Sebaliknya, stapler itu mulai bersenandung lembut, mengeluarkan cahaya keperakan samar. Mesin fotokopi tiba-tiba berhenti berdengung. Susi, yang baru saja akan menyapa Mas Budi lagi, berhenti di tengah langkah, mengerjap beberapa kali seolah baru bangun tidur.

"Lho?" katanya, melihat sekeliling dengan bingung. "Kok saya di sini? Bukannya tadi saya mau ambil kertas?" Dia melihat tumpukan dokumen di mesin fotokopi. "Oh iya, laporan Pak Hardjanto." Dia mengambil dokumen-dokumen itu dan berjalan pergi menuju kantor Pak Hardjanto, seolah tidak terjadi apa-apa.

Raditya dan Dr. Rembulan saling pandang, lega luar biasa.

"Berhasil!" bisik Raditya.

"Sepertinya begitu," kata Dr. Rembulan, menepuk stapler yang cahayanya mulai redup. "Paduan Chrononium-Iridium memang tidak pernah mengecewakan."

Mereka buru-buru mengembalikan stapler ke meja Pak Hardjanto tepat saat dia menutup telepon dengan Dr. Rembulan, wajahnya tampak lelah karena birokrasi.

## Akibat dan Stapler yang Bersiul

Kehidupan di PT Sinkronisitas Semesta kembali normal. Atau setidaknya, senormal mungkin di tempat seperti itu. Susi tidak ingat apa-apa tentang terjebak dalam loop waktu, meskipun dia kadang-kadang mengeluh merasa sedikit pusing setiap kali melewati mesin fotokopi. Pak Hardjanto menerima memo penjelasan Raditya (yang ditulis dengan sangat samar tentang "anomali sementara pada sistem pemrosesan dokumen akibat fluktuasi daya tak terduga") dan tampaknya puas, meskipun dia terus mengamati penggunaan kertas kantor dengan cermat.

Kronolek, atas rekomendasi bersama Raditya dan Dr. Rembulan (yang diam-diam setuju bahwa bahasa itu terlalu berbahaya untuk digunakan oleh siapa pun yang pernah menumpahkan kopi), secara resmi "ditangguhkan untuk tinjauan keamanan lebih lanjut". Kode sumbernya disimpan di server yang aman, dienkripsi dengan kata sandi yang hanya diketahui Dr. Rembulan (yang kemungkinan besar sudah lupa).

Raditya kembali ke tugas pemrograman Python-nya yang membosankan, meskipun sekarang dia melakukannya dengan apresiasi baru terhadap linearitas waktu yang dapat diandalkan. Dia menyimpan kemeja putihnya yang ternoda sebagai pengingat akan bahaya bermain-main dengan masa lalu, terutama sebelum sarapan.

Namun, ada satu hal aneh yang tersisa.

Beberapa hari kemudian, saat Raditya melewati kantor Pak Hardjanto yang kosong saat jam makan siang, dia mendengar suara samar. Suara siulan lembut, hampir tidak terdengar. Dia berhenti, mendengarkan. Suara itu datang dari meja Pak Hardjanto.

Dari stapler itu.

Stapler perak metalik itu duduk diam di tempatnya, tetapi Raditya bisa bersumpah dia mendengarnya bersiul nada pendek yang aneh, nada yang entah kenapa terdengar familier, seperti melodi yang terdistorsi dari lagu tema acara TV fiksi ilmiah lama.

Raditya bergidik dan buru-buru berjalan pergi. Mungkin dia hanya terlalu banyak bekerja. Atau mungkin... mungkin jangkar temporal itu tidak sepenuhnya diam setelah digunakan. Mungkin masih ada sedikit... resonansi. Dia memutuskan lebih baik tidak memikirkannya. Beberapa pintu temporal lebih baik dibiarkan tertutup. Dan beberapa stapler lebih baik dibiarkan sendiri.

---

**Illustration:** "An overly large, strangely heavy-looking metallic office stapler sitting on a messy desk. The stapler is glowing faintly with a silvery light and emitting subtle musical notes visualized as wavy lines. In the background, slightly out of focus, a nervous-looking office worker (Raditya) is peeking around a cubicle wall, looking alarmed at the whistling stapler. The overall style is comedic, slightly absurd, reminiscent of bureaucratic sci-fi."
