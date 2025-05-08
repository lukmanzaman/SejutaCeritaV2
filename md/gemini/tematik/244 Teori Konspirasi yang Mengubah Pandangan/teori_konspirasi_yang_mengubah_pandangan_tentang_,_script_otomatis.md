# Variabel Acak Pemanggang Jiwa

## Debugging Eksistensi di Pagi Buta

Wayan Glondong bukanlah tipe orang yang percaya pada takdir, nasib, atau bahkan jadwal bus kota yang akurat. Satu-satunya hal yang ia percayai adalah kekuatan kopi instan tiga-sachet-sekaligus dan kemungkinan besar bahwa semesta, dalam kemurahan hatinya yang tak terbatas, secara aktif berusaha membuatnya tersandung keset selamat datangnya sendiri setidaknya sekali seminggu. Pagi itu, keyakinan terakhirnya tampak sangat relevan.

Dia sedang duduk di depan layar komputernya yang berkedip-kedip lelah, dikelilingi oleh bungkus mi instan kosong dan ambisi yang menguap secepat uap dari cangkir kopinya yang kesekian. Pekerjaan paruh waktunya—sebagai Associate Junior Assistant Penulis Kode untuk Divisi Pemanggang Roti Cerdas di PT RotiMaksimal Jaya Sentosa—tidak glamor, tapi setidaknya membayar tagihan internet yang memungkinkannya mencari pekerjaan yang lebih baik (suatu proses yang ironisnya menghabiskan sebagian besar waktunya yang seharusnya digunakan untuk mencari pekerjaan).

Tugasnya hari itu: men-debug script otomatis untuk model terbaru mereka, RotiMaksimal PanggangSempurna 9001X Turbo Deluxe Plus. Pemanggang roti ini tidak hanya bisa memanggang roti dengan dua belas tingkat kecokelatan yang berbeda (termasuk tingkat "Arang Filosofis" dan "Pucat Menyesal"), tapi juga dilengkapi fitur "Prediksi Sarapan Cerdas" yang seharusnya menyarankan selai berdasarkan cuaca dan suasana hati pengguna yang terdeteksi melalui sensor uap roti. Sejauh ini, sensor itu lebih sering mendeteksi kepanikan eksistensial Wayan daripada preferensi selai kacang.

Masalahnya ada di modul fungsi_acak_penentu_hidup.py. Nama file itu sendiri sudah cukup mencurigakan, tapi Wayan awalnya menganggapnya sebagai lelucon internal dari programmer sebelumnya yang terkenal eksentrik dan dipecat karena mencoba mengajarkan bahasa C++ pada mesin fotokopi kantor. Namun, saat menelusuri baris-baris kode yang tampak seperti spageti digital, Wayan menemukan sesuatu yang aneh.
    
    
          # TODO: Perbaiki bug ini sebelum rilis! Kadang variabel 'nasib_sial_harian'
    #       terlalu tinggi dan menyebabkan pengguna menumpahkan kopi ke keyboard.
    #       Mungkin hardcode saja ke 0.7? Atau tambahkan fungsi 'menghindar_kucing_tetangga()'?
    
    if datetime.now().weekday() == 2 and sensor_uap_roti.detect_mood() == 'Putus Asa Ringan':
        tingkat_gosong = random.uniform(0.8, 1.0) # Sedikit hangus untuk mencerminkan jiwa
        print("DEBUG: Prediksi minor: Kemungkinan tersandung keset meningkat 34.7%")
        # Kirim notifikasi push? "Hati-hati langkahmu, wahai jiwa yang rapuh!"
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Python

IGNORE_WHEN_COPYING_END

Wayan mengerjap. Dia baru saja tersandung keset selamat datangnya pagi ini. Dan dia memang merasa sedikit putus asa ringan (hari Rabu selalu begitu). Dia memeriksa log debug dari pengujian semalam.

DEBUG: Prediksi minor: Kucing tetangga akan mencoba mencuri jemuran.  
DEBUG: Prediksi sedang: Telepon dari nomor tak dikenal menawarkan asuransi jiwa hewan peliharaan.  
DEBUG: Prediksi minor: Kehabisan kecap manis saat sedang ingin makan nasi goreng.

Semua itu... terjadi kemarin. Kucing Bu Retno, si Mochi Ganas, memang tertangkap basah sedang mengendus celana jinsnya di jemuran. Ada telepon aneh soal asuransi hamster. Dan kecap manisnya memang habis tepat saat ia menuangkannya, menyisakan bercak cokelat menyedihkan di dasar botol.

Ini tidak mungkin. Ini pasti kebetulan. Konfirmasi bias. Kurang tidur. Terlalu banyak kafein. Atau mungkin... mungkin script otomatis untuk pemanggang roti ini entah bagaimana... terhubung?

## Konsultasi Konspirasi Tingkat RT

Pikiran ini begitu absurd sehingga Wayan merasa perlu menetralkannya dengan dosis absurditas yang lebih terkontrol. Dia mengetuk pintu tetangga sebelahnya, Bu Retno Kipas Angin. Nama itu bukan kiasan; Bu Retno benar-benar memiliki koleksi kipas angin antik yang memenuhi ruang tamunya seperti pasukan robot berbaling-baling yang siap menyerbu. Dia juga merupakan sumber utama teori konspirasi di kompleks perumahan Griya Tentram Sejahtera (nama yang sangat ironis).

"Wayan! Tumben? Mau pinjam garam lagi?" sapa Bu Retno, matanya menyipit curiga di balik kacamata tebalnya. Di lehernya tergantung sebuah kristal ungu yang katanya bisa menangkal sinyal 5G dan pikiran jahat dari cicak dinding.

"Bukan, Bu," kata Wayan, mencoba terdengar normal. "Saya cuma mau tanya... pernah nggak sih, Ibu merasa kalau... kejadian-kejadian kecil dalam hidup itu kayak... diatur?"

Mata Bu Retno melebar. "Diatur? Tentu saja diatur, Wayan! Kamu baru sadar?" Dia menarik Wayan masuk, melewati barisan kipas angin Uchiwa dan Tornado era 70-an. "Ini semua ulah mereka!"

"Mereka?" tanya Wayan, mulai menyesali keputusannya.

"Ya, mereka! Aliansi rahasia antara produsen MSG global, alien kadal dari konstelasi Pleiades, dan tentu saja, komite rahasia pengendali harga bawang merah!" jelas Bu Retno dengan yakin. "Mereka menggunakan gelombang mikro frekuensi rendah yang dipancarkan dari menara BTS palsu yang menyamar jadi pohon kelapa sawit untuk mengendalikan pikiran kita dan membuat kita membeli lebih banyak penyedap rasa!"

Wayan menghela napas. Ini lebih parah dari dugaannya. "Bukan, Bu. Maksud saya lebih... teknis. Kayak... script otomatis?"

Bu Retno memandangnya dengan tatapan kosong sejenak, lalu wajahnya bersinar. "Ah! Maksudmu Skrip Otomatis Pengendali Takdir yang ditulis oleh programmer Atlantis kuno sebelum benua mereka tenggelam karena mencoba menginstal Windows Vista di piramida utama? Tentu saja aku tahu! Itu ada di forum konspirasi 'BumiDatarLebihAsik.net', thread nomor 42!"

Wayan memutuskan konsultasi ini adalah sebuah kesalahan strategis. "Eh, iya Bu, mungkin itu. Tapi ini lebih... spesifik ke pemanggang roti."

Bu Retno menepuk pundak Wayan. "Nak Wayan, jangan tertipu. Pemanggang roti itu hanya alat. Seperti kristal ini," dia menggoyangkan liontinnya. "Atau topi aluminium foil. Mereka itu semua cuma pion dalam permainan kosmik yang lebih besar. Mungkin pemanggang rotimu itu sebenarnya adalah antena mini untuk menerima instruksi dari bawang merah raksasa di bulan!"

Wayan mundur perlahan menuju pintu. "Baik, Bu. Terima kasih pencerahannya. Saya... ada kode yang harus saya debug."

"Hati-hati dengan variabel acak, Nak Wayan!" seru Bu Retno saat Wayan kabur. "Dan jangan percaya pada diskon supermarket hari Selasa!"

Kembali di apartemennya, Wayan merasa lebih bingung dari sebelumnya. Teori Bu Retno jelas ngawur, tapi setidaknya konsisten dalam kegilaannya. Teorinya sendiri tentang script pemanggang roti pengendali nasib terasa... canggung. Seperti mencoba menjelaskan fisika kuantum menggunakan boneka kaus kaki.

## Rapat Dengan Yang Mulia Penguasa Roti

Hari berikutnya, Wayan memberanikan diri melaporkan temuannya—atau setidaknya bagian yang paling tidak gila—kepada bosnya, Pak Joko Klemis. Pak Joko adalah pria yang rambutnya selalu klimis sempurna, kemejanya disetrika dengan ketajaman geometris, dan antusiasmenya hanya muncul saat membahas Key Performance Indicator (KPI) atau efisiensi konsumsi daya pemanggang roti.

Mereka bertemu di ruang rapat steril yang didominasi oleh poster motivasi bergambar elang terbang di atas tulisan "CAPAI TARGET ATAU JADI TARGET!".

"Jadi, Glondong," kata Pak Joko tanpa basa-basi, matanya tertuju pada tablet yang menampilkan grafik penjualan. "Ada masalah dengan script 9001X?"

"Eh, iya, Pak," Wayan memulai dengan hati-hati. "Ada beberapa... anomali di modul fungsi_acak_penentu_hidup.py. Beberapa komentar dan output debug... agak aneh."

"Aneh bagaimana?" tanya Pak Joko, masih menatap grafiknya. "Apakah mempengaruhi akurasi tingkat kecokelatan roti?"

"Secara teknis tidak, Pak. Roti tetap terpanggang sesuai pengaturan. Tapi... komentarnya menyebut soal 'nasib sial harian' dan 'menghindar kucing tetangga'."

Pak Joko akhirnya mengangkat kepala, alisnya sedikit terangkat. "Programmer sebelumnya memang agak... 'kreatif'. Selama tidak ada bug fungsional yang mempengaruhi pengalaman pengguna dalam memanggang roti, abaikan saja. Hapus komentar itu jika perlu."

"Tapi, Pak," Wayan mencondongkan tubuhnya, suaranya sedikit bergetar. "Saya rasa... saya rasa output debugnya... benar-benar terjadi. Prediksinya jadi kenyataan."

Pak Joko menatap Wayan seolah dia baru saja mengusulkan agar pemanggang roti berikutnya ditenagai oleh hamster yang berlari di roda. "Glondong, kita ini perusahaan teknologi, bukan paranormal. Fokus pada bug yang sebenarnya. Ada laporan bahwa mode 'Bagel Renyah Sempurna' kadang menghasilkan bagel yang terlalu... lembek di tengah. Itu prioritas kita."

"Tapi bagaimana jika script ini benar-benar..."

"Glondong," potong Pak Joko dengan nada datar yang mematikan. "Apakah 'nasib sial harian' itu mempengaruhi penjualan kuartal ini? Apakah 'kucing tetangga' itu tercantum dalam analisis SWOT kita? Tidak? Kalau begitu, kembali bekerja dan pastikan bagel itu renyah. Rapat selesai."

Wayan keluar dari ruang rapat dengan perasaan campur aduk antara frustrasi dan keinginan kuat untuk memanggang kemeja Pak Joko dengan tingkat kecokelatan "Arang Filosofis". Jelas, jalur korporat tidak akan membantunya memecahkan misteri ini.

## Eksperimen Gila dan Glitch Kosmik

Putus asa, Wayan memutuskan untuk mengambil tindakan drastis. Jika script ini memang bisa memprediksi atau bahkan mempengaruhi realitas kecil, bisakah dia... menggunakannya? Dia membuka kembali file fungsi_acak_penentu_hidup.py.

Dia ragu-ragu. Ini gila. Ini melanggar setidaknya tujuh belas prinsip etika pemrograman dasar dan kemungkinan besar juga hukum fisika yang belum ditemukan. Tapi rasa penasarannya mengalahkan akal sehatnya (sesuatu yang sering terjadi setelah dosis kopi ketiga).

Dia memutuskan untuk memulai dari yang kecil. Dia menemukan baris:  
peluang_menemukan_uang_receh = 0.05

Dengan tangan gemetar, dia mengubahnya menjadi:  
peluang_menemukan_uang_receh = 0.95

Dia menyimpan file itu, mengunggahnya ke server pengujian internal RotiMaksimal (yang ironisnya mungkin berjalan di server yang sama dengan sistem penggajian), dan menahan napas. Lalu, dia berjalan keluar untuk membeli lebih banyak kopi instan.

Di trotoar depan minimarket, matanya menangkap kilatan logam. Sebuah koin Rp 500 perak tergeletak di sana. Dia memungutnya. Lalu dia melihat lagi. Dan lagi. Dalam jarak sepuluh meter, dia menemukan total tujuh koin Rp 500 perak dan tiga koin Rp 1000 perak. Ini aneh. Ini bekerja?

Kembali ke apartemennya, otaknya berpacu. Jika ini berhasil, apa lagi yang bisa dia lakukan? Membuat gebetannya di tim marketing, Mbak Sinar Rembulan (nama asli, anehnya), tiba-tiba mengajaknya ngopi? Memenangkan undian berhadiah voucher belanja bulanan?

Dia kembali ke kode. Dia mulai mengetik dengan liar, menambahkan fungsi-fungsi baru: paksa_mbak_sinar_kirim_whatsapp(), tingkatkan_peluang_menang_undian_minimarket(target='voucher_bulanan'), buat_pak_joko_tersenyum_sekali_saja().

Saat dia menekan tombol 'Simpan dan Unggah', layar komputernya berkedip aneh. Lampu di apartemennya meredup sejenak. Di luar jendela, terdengar suara klakson serempak yang aneh, seolah seluruh kota tiba-tiba memutuskan untuk menyapa seseorang secara bersamaan.

Dan kemudian, pemanggang RotiMaksimal PanggangSempurna 9001X Turbo Deluxe Plus di mejanya mulai bergetar. Lampu indikatornya berkedip-kedip dengan pola acak. Lalu, dengan suara 'cling' yang keras, ia mengeluarkan sepotong roti.

Roti itu tidak hanya gosong; permukaannya terpanggang dengan pola yang sangat jelas: wajah Wayan sendiri, lengkap dengan ekspresi panik dan kacamata sedikit miring.

Ponselnya berdering. Nomor tak dikenal. Dia mengangkatnya dengan ragu.  
"Halo? Wayan Glondong?" suara wanita yang tidak dikenal.  
"I... iya?"  
"Selamat! Anda memenangkan undian 'Kejutan Tengah Minggu' dari Radio Suara Parau FM! Hadiahnya... sesi konsultasi gratis selama satu jam dengan paranormal selebriti, Ki Jampi Ngawur!"

Sebelum Wayan sempat menjawab, ada notifikasi WhatsApp masuk. Dari Mbak Sinar Rembulan.  
"Mas Wayan, maaf nih ganggu. Tadi Mas Joko titip pesan, katanya tolong cek lagi script pemanggangnya. Barusan semua unit 9001X di gudang tiba-tiba memanggang roti bergambar wajah Mas Wayan. Agak serem sih. Oh iya, Mas Joko juga keliatan... senyum? Aneh banget."

Wayan menatap roti bergambar wajahnya, lalu ke ponselnya, lalu ke layar komputernya yang sekarang menampilkan pesan error: FATAL_ERROR: Stack Overflow pada fungsi 'takdir'. Harap restart semesta dan coba lagi.

## Penjelasan yang Mengecewakan (atau Justru Membebaskan?)

Seminggu kemudian, setelah insiden "Roti Wajah Wayan" yang menyebabkan penarikan sementara model 9001X dan membuat Pak Joko hampir (tapi tidak jadi) menumbuhkan uban, misteri itu terpecahkan. Bukan oleh Wayan, tapi oleh tim IT RotiMaksimal yang akhirnya berhasil melacak anomali tersebut.

Ternyata, programmer eksentrik yang dipecat sebelumnya, dalam aksi balas dendam terakhirnya (atau mungkin hanya karena bosan), telah menyisipkan 'telur paskah' yang sangat rumit ke dalam kode. Dia menghubungkan script pemanggang roti itu ke beberapa API publik acak: data cuaca, feed berita lokal, generator angka acak, dan—ini bagian krusialnya—sebuah server pribadi tempat dia menyimpan catatan harian digitalnya yang sangat detail dan penuh pengamatan sinis tentang tetangganya (termasuk Wayan dan Bu Retno).

Komentar kode dan 'prediksi' debug itu sebenarnya adalah entri-entri dari catatan harian si programmer gila tersebut, yang secara tidak sengaja dipanggil oleh script karena kesalahan penamaan variabel. 'Nasib sial harian' adalah keluhannya tentang harinya sendiri. 'Kucing tetangga' adalah referensi harfiah ke Mochi Ganas. 'Peluang menemukan uang receh' adalah statistik iseng yang dia hitung berdasarkan rute jalannya.

Lalu, bagaimana dengan eksperimen Wayan yang 'berhasil'? Tim IT menemukan bahwa saat Wayan mengunggah kodenya yang dimodifikasi, terjadi glitch langka di server pengujian RotiMaksimal. Karena kelebihan beban akibat fungsi buat_pak_joko_tersenyum_sekali_saja() (yang ternyata membutuhkan daya komputasi setara dengan simulasi Big Bang skala kecil), server itu secara tidak sengaja mengirimkan perintah acak ke beberapa sistem lain yang terhubung secara longgar: sistem manajemen koin parkir kota (menyebabkan koin berjatuhan), server undian radio lokal (memilih nomor Wayan secara acak), dan tentu saja, semua unit 9001X yang terhubung ke jaringan (menyebabkan insiden roti wajah).

Adapun senyum Pak Joko? Itu karena dia baru saja berhasil menegosiasikan diskon besar untuk pembelian baut dari supplier langganan. Sama sekali tidak ada hubungannya dengan Wayan.

Wayan duduk di depan komputernya, membaca laporan insiden dari tim IT. Dia tidak tahu harus merasa lega atau kecewa. Tidak ada script takdir. Tidak ada konspirasi pemanggang roti. Hanya kode yang buruk, programmer sinting, kebetulan yang luar biasa, dan infrastruktur IT yang rapuh. Hidupnya tidak diatur oleh algoritma jahat, hanya oleh kekacauan biasa yang membosankan.

Dia melirik pemanggang roti 9001X di mejanya, yang sekarang sudah diperbaiki dan hanya bisa memanggang roti biasa. Dia memasukkan sepotong roti tawar. Kali ini, dia tidak mengatur tingkat kecokelatan. Dia membiarkannya acak. Biarlah semesta (atau setidaknya pemanggang roti ini) yang memutuskan.

Roti itu keluar dengan tingkat kecokelatan "Sedikit Terlalu Cokelat Tapi Masih Bisa Dimakan". Wayan tersenyum. Mungkin kekacauan acak tidak terlalu buruk. Setidaknya, itu lebih menarik daripada KPI.

---

**Illustration:** "A frantic, disheveled Indonesian man in batik pajamas stares wide-eyed at a computer screen displaying chaotic code and a 'FATAL_ERROR' message. Beside him, a sleek, futuristic smart toaster has ejected a slice of toast perfectly browned with the man's anxious face on it. Outside the apartment window, a nosy neighbor woman wearing a traditional Javanese 'konde' hairdo wrapped in tinfoil peers in with binoculars. The style should be quirky, humorous, and slightly cartoonish, capturing urban Indonesian absurdity."
