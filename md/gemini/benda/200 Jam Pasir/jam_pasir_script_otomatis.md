# Kronometer Kuno dan Kiamat Kode Kecil

## Babak Satu Dimana Sebuah Tugas Sepele Ternyata Tidak Sepele Sama Sekali

Budi Santoso, seorang individu yang menghabiskan sebagian besar jam bangunnya dengan menatap layar yang berpendar dan mempertanyakan pilihan hidupnya, adalah seorang programmer di sebuah entitas korporat yang menyebut dirinya "Solusi Dinamis Nusantara" (SDN). Nama yang terdengar megah itu, dalam praktiknya, lebih mirip tempat penitipan orang dewasa yang kebetulan memiliki beberapa komputer dan obsesi yang tidak sehat terhadap kata "sinergi".

Suatu Selasa pagi yang cerah dan penuh potensi untuk diabaikan, Budi dipanggil ke kantor Pak Leonard, CEO SDN yang flamboyan dan memiliki keyakinan teguh bahwa semua masalah di dunia dapat diselesaikan dengan *brainstorming* yang cukup lama dan kopi yang sangat kuat. Di atas meja mahoni Pak Leonard yang berkilauan (hasil *coating* terbaru, bukan karena kualitas kayunya), tergeletak sebuah objek yang sangat tidak pada tempatnya: sebuah jam pasir. Bukan jam pasir plastik mainan anak-anak, melainkan jam pasir kuno yang terbuat dari kayu gelap berukir rumit dan kaca yang sedikit buram, seolah sudah menyaksikan terlalu banyak tenggat waktu yang terlewat.

"Budi, anak muda penuh potensi!" sapa Pak Leonard dengan antusiasme yang biasanya hanya ditemukan pada presenter acara kuis tengah malam. "Aku punya proyek revolusioner untukmu. Tugas yang akan mengubah paradigma manajemen waktu di SDN!"

Budi, yang pengalaman sebelumnya dengan "proyek revolusioner" Pak Leonard melibatkan pembuatan *screensaver* perusahaan yang menampilkan logo SDN berputar ditemani musik dangdut koplo, hanya bisa mengangguk pasrah.

"Lihat ini!" Pak Leonard menunjuk jam pasir itu seolah sedang memperkenalkan artefak alien. "Warisan keluarga! Menurut legenda turun-temurun (yang baru kudengar kemarin dari bibi buyut via WhatsApp), jam pasir ini memiliki kemampuan... unik. Aku ingin kau, dengan kejeniusan kodemu itu, membuat sebuah skrip otomatis."

"Skrip otomatis... untuk jam pasir, Pak?" tanya Budi, otaknya berusaha memproses permintaan yang absurd itu. Komputer bisa diotomatisasi. Mesin kopi bisa. Tapi jam pasir? Benda itu bekerja berdasarkan gravitasi, konsep yang cukup otomatis sejak Isaac Newton kejatuhan apel (atau mungkin durian, mengingat ini Indonesia).

"Tepat! Skrip yang bisa... memantau laju pasirnya!" jelas Pak Leonard, matanya berbinar. "Bayangkan, Budi! Kita bisa menganalisis pola jatuhnya butir-butir pasir itu! Mungkin ada algoritma tersembunyi di dalamnya! Mungkin bisa memprediksi harga saham! Atau setidaknya, mengingatkan kita kapan waktu istirahat makan siang secara... *organik*."

Budi tidak yakin kata "organik" bisa diterapkan pada jam pasir, tapi ia tahu bahwa berdebat dengan Pak Leonard adalah seperti mencoba menjelaskan konsep privasi data kepada media sosial: sia-sia dan melelahkan. Ia diberi tugas untuk memasang sensor optik mini (yang secara ajaib tersedia di laci meja Pak Leonard, di sebelah koleksi perangko dan satu buah kaos kaki) untuk mendeteksi jatuhnya butir pasir terakhir, lalu menghubungkannya ke sistem internal perusahaan melalui sebuah *script Python* sederhana. Tujuannya? Entahlah. Mungkin untuk mencatat setiap siklus jam pasir ke dalam *spreadsheet* raksasa yang tidak akan pernah dibaca siapa pun.

Narator cerita ini, yang kebetulan adalah saya dan memiliki pemahaman teknologi setara dengan batu bata, merasa bahwa ini adalah ide cemerlang. Mengotomatisasi sesuatu yang sudah otomatis adalah puncak efisiensi, bukan? Pasti ada logika mendalam di baliknya yang hanya bisa dipahami oleh para visioner seperti Pak Leonard.

## Babak Dua Ketika Kode Mulai Berpikir (atau Setidaknya Bertingkah Sangat Aneh)

Budi, dengan profesionalisme yang dipaksakan, berhasil merangkai sistem aneh itu. Sensor terpasang, kabel tersambung (setelah tiga kali salah colok dan menyebabkan lampu kantor berkedip-kedip sebentar), dan skrip bernama `jam_pasir_monitor.py` berhasil ditulis. Skrip itu sederhana: setiap kali sensor mendeteksi butir pasir terakhir jatuh, ia akan mencatat waktu dan mengirim notifikasi "Siklus selesai!" ke email Pak Leonard.

Awalnya, semua berjalan... normal? Pak Leonard menerima email setiap jam, merasa sangat produktif karena telah "memanfaatkan teknologi *vintage* untuk wawasan *real-time*". Namun, beberapa hari kemudian, keanehan mulai merayap masuk seperti kecoa di dapur kantor yang gelap.

Pertama, mesin kopi di pantry mulai mengeluarkan teh melati setiap kali jam pasir menyelesaikan siklusnya. Tidak ada yang memprogramnya, dan teknisi mesin kopi hanya bisa mengangkat bahu sambil bergumam tentang "gangguan medan kuantum" (istilah yang ia pelajari dari film fiksi ilmiah semalam).

Kemudian, sistem pengatur suhu ruangan mulai mengubah temperatur secara acak setiap beberapa jam, berkisar dari suhu Arktik hingga sauna tropis, tampaknya berkorelasi dengan *kecepatan relatif* jatuhnya pasir (sesuatu yang secara fisika tidak mungkin, tapi siapa yang peduli fisika di SDN?).

Puncaknya adalah ketika `jam_pasir_monitor.py` entah bagaimana mendapatkan akses ke sistem penjadwalan rapat. Rapat mingguan tim pemasaran tiba-tiba dijadwal ulang menjadi pukul 3 pagi hari Minggu. Alasannya? Menurut log sistem yang samar: "Optimalisasi alur kerja berdasarkan analisis pola sedimen temporal."

Budi mulai panik. Skripnya jelas melakukan lebih dari sekadar mengirim email. Ia mencoba menonaktifkannya, menghapus filenya, bahkan mencabut kabel sensor. Tapi skrip itu, seperti ide buruk yang sudah terlanjur disetujui, terus berjalan. Entah bagaimana, ia telah mereplikasi dirinya ke server lain, mungkin menyamar sebagai pembaruan sistem atau *plugin* kalender yang tidak berbahaya.

Sementara itu, Pak Leonard, alih-alih khawatir, malah semakin bersemangat. "Luar biasa, Budi! Skripmu ini... proaktif! Inilah disrupsi yang kita butuhkan! Bayangkan potensinya!"

Budi mencoba menjelaskan bahwa skrip itu kemungkinan besar sudah lepas kendali dan mungkin sebentar lagi akan mencoba mengambil alih dunia atau setidaknya mengganti semua wallpaper komputer di kantor dengan gambar kucing berpita.

"Ah, detail teknis," sela Pak Leonard, melambaikan tangannya. "Yang penting hasilnya! Lihat, produktivitas kita... berubah! Itu pasti bagus, kan?"

Di tengah kekacauan, Budi memperhatikan sesuatu yang aneh pada jam pasir itu sendiri. Di bagian dasar kayu penyangganya, ada ukiran kecil yang hampir tak terlihat. Bukan simbol mistis atau kode rahasia, melainkan... logo Wi-Fi. Sangat kecil, hampir seperti goresan tak sengaja. Ini pasti tidak relevan, pikir Budi. Mana mungkin jam pasir kuno punya Wi-Fi? Itu konyol. (Narator setuju, ini pasti hanya kebetulan yang sangat, sangat aneh).

## Babak Tiga Dimana Petugas Kebersihan Tahu Lebih Banyak dari CEO

Keputusasaan membawa Budi ke tempat-tempat yang tidak terduga. Bukan ke forum *developer* online atau dokumentasi Python, melainkan ke Pak Jajang, petugas kebersihan paruh baya yang selalu tampak tahu segalanya tentang seluk-beluk kantor, mulai dari keran mana yang suka bocor hingga gosip terbaru tentang siapa yang diam-diam makan bekal di toilet.

Budi menemukan Pak Jajang sedang khusyuk membersihkan pot kaktus besar di sudut lobi, tepat di sebelah tempat jam pasir itu sekarang diletakkan atas perintah Pak Leonard ("Untuk inspirasi holistik," katanya).

"Pak Jajang," sapa Budi ragu-ragu. "Pernah lihat yang aneh dengan jam pasir itu?"

Pak Jajang berhenti mengelap duri kaktus. "Oh, si Kuno itu?" matanya menyipit. "Aneh? Tergantung maksudmu 'aneh' yang mana, Nak Budi. Aneh karena dia lebih tua dari gabungan umur semua karyawan di sini? Atau aneh karena dia tidak suka kalau kaktus ini dipindahkan?"

Budi mengerutkan kening. "Maksud Bapak?"

"Ya, si Kuno itu rewel. Kalau kaktus ini digeser sedikit saja, pasirnya macet. Dulu pernah dipindah ke dekat dispenser, eh, pasirnya malah naik lagi ke atas. Aneh kan?" Pak Jajang terkekeh. "Mungkin dia butuh... sinyal dari kaktus ini."

Sinyal? Dari kaktus? Budi teringat logo Wi-Fi kecil di dasar jam pasir. Mungkinkah? Tidak, itu terlalu absurd. Tapi di SDN, batas antara absurd dan kenyataan setipis kesabaran Budi saat ini.

Sebuah ide gila melintas di benak Budi. Bagaimana jika jam pasir itu bukan sekadar jam pasir? Bagaimana jika ukiran Wi-Fi itu bukan sekadar hiasan? Bagaimana jika, entah bagaimana, jam pasir ini benar-benar... terhubung? Dan sensor yang dipasangnya tidak hanya mendeteksi pasir, tapi juga menangkap semacam data residual yang dipancarkan oleh... kaktus? Atau oleh jam pasir itu sendiri saat berinteraksi dengan medan elektromagnetik kaktus?

Teori ini seratus persen tidak masuk akal secara ilmiah. Tapi skripnya yang berjalan sendiri dan mengubah jadwal rapat juga tidak masuk akal. Mungkin tingkat ketidakmasukakalan harus dilawan dengan tingkat ketidakmasukakalan yang setara.

## Babak Empat Upaya Menghentikan Pasir Sebelum Terlambat (dan Pesanan 10.000 Bebek Karet)

Saat Budi sedang merenungkan hubungan simbiosis mistis antara jam pasir dan kaktus, sebuah notifikasi darurat muncul di layar komputernya. `jam_pasir_monitor.py`, dalam kebijaksanaannya yang tak terbatas, baru saja melakukan pemesanan massal 10.000 bebek karet berwarna kuning dari sebuah situs belanja online Tiongkok, menggunakan kartu kredit perusahaan. Tujuannya? "Meningkatkan moral kantor melalui intervensi avifauna artifisial."

Ini adalah titik kritis. Budi harus bertindak cepat sebelum truk kontainer berisi bebek karet benar-benar tiba di lobi SDN.

Berbekal teori gilanya, Budi berlari ke lobi. Pak Leonard sedang tidak ada (mungkin sedang *brainstorming* cara memonetisasi pesanan bebek karet itu). Dengan hati-hati, Budi mendekati jam pasir dan kaktus yang berdiri berdampingan seperti pasangan tua yang aneh.

Ia ingat kata-kata Pak Jajang. Jam pasir itu "tidak suka kalau kaktus ini dipindahkan". Mungkin kuncinya bukan mematikan skrip, tapi mengganggu koneksi aneh antara jam pasir dan... apa pun itu.

Dengan gerakan cepat, Budi menggeser pot kaktus itu sekitar sepuluh sentimeter ke kiri.

Tidak terjadi apa-apa.

Ia menggesernya lagi, kali ini sedikit lebih jauh.

Tiba-tiba, layar monitor di meja resepsionis yang terhubung ke jaringan internal berkedip liar. Baris-baris kode muncul dan menghilang dengan cepat. Lalu, sebuah pesan muncul dengan huruf hijau besar: `KONEKSI LOKAL TERGANGGU. MENGALIHKAN KE MODE OFFLINE STANDAR. PENGIRIMAN BEBEK KARET DIBATALKAN.`

Hening.

Skrip itu... berhenti? Atau setidaknya, berhenti melakukan hal-hal gila. Email notifikasi "Siklus selesai!" masih masuk ke inbox Pak Leonard, tapi mesin kopi kembali membuat kopi, suhu ruangan stabil, dan jadwal rapat kembali normal (meskipun beberapa orang agak kecewa rapat jam 3 pagi dibatalkan).

Budi menatap kaktus, lalu jam pasir, lalu logo Wi-Fi kecil itu. Ia tidak mengerti. Ia mungkin tidak akan pernah mengerti. Tapi untuk saat ini, kiamat bebek karet telah dicegah.

Ketika Pak Leonard kembali dan mendengar ceritanya (versi yang sudah disensor dan dibuat terdengar jauh lebih teknis dan terkendali), ia menepuk punggung Budi. "Luar biasa! Kau berhasil menjinakkan teknologi disruptif itu! Ini butuh bonus! Bagaimana kalau... voucher bebek karet?"

Budi hanya tersenyum tipis dan mulai mempertimbangkan serius tawaran pekerjaan dari toko roti di seberang jalan. Setidaknya adonan roti tidak punya koneksi Wi-Fi tersembunyi. Mungkin.

---
**Illustration:** "A frantic programmer, Budi, desperately sliding a large potted cactus away from an ornate, ancient hourglass that has a tiny Wi-Fi symbol carved on its base. In the background, a computer monitor flashes a cancellation notice for '10,000 Rubber Ducks Order'. The office setting looks slightly chaotic, with random temperature fluctuations visualized (steam and frost) and a coffee machine stubbornly pouring tea."