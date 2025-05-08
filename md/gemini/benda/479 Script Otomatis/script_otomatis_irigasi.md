# Lembah Subur Algoritma

## Awal Mula Kelembaban Otomatis

Pak Purnomo menatap halaman belakang rumahnya dengan kebanggaan seorang Firaun yang baru saja menyelesaikan piramida pribadinya. Bukan piramida, tentu saja, melainkan instalasi sistem irigasi tercanggih abad ini, atau setidaknya tercanggih yang bisa dibeli dengan diskon akhir tahun plus cicilan nol persen selama dua belas bulan: AquaGenius Pro Max Deluxe. Brosurnya menjanjikan "simfoni hidrasi presisi", "manajemen kelembaban berbasis awan", dan "kendali penuh di ujung jari Anda", yang sejujurnya terdengar lebih rumit daripada menerbangkan pesawat ulang-alik hanya dengan panduan IKEA.

"Ini akan merevolusi cara rumput saya tumbuh, Bu Siti," kata Pak Purnomo kepada tetangganya yang sedang memangkas bonsai dengan ketelitian seorang ahli bedah saraf. Bu Siti hanya menggumam, "Asal tidak merevolusi tagihan air saja, Pak Pur."

Di dalam rumah, di ruangan yang lebih banyak kabel daripada udara, keponakan Pak Purnomo, Wawan, sedang berjuang melawan musuh yang berbeda: kekacauan koleksi musik digitalnya. Ribuan lagu, tanpa metadata yang layak, tersimpan dalam folder bernama "Musik Bagus", "Lagu Unduhan", dan yang paling misterius, "Coba Nanti". Wawan, seorang programmer paruh waktu yang antusiasmenya seringkali melampaui kompetensinya, sedang meramu sebuah skrip Python. Tujuannya mulia: mengotomatisasi pengurutan lagu berdasarkan metrik absurd seperti "Potensi Nostalgia" (kombinasi tahun rilis dan *minor key*) dan "Tingkat Optimisme Irasional" (diukur dari *beats per minute* dibagi panjang lirik).

Skrip itu, yang diberi nama ambisius `SortirJiwaMusik.py`, hampir selesai. Tinggal satu langkah lagi: menentukan direktori target. Sialnya, karena kombinasi antara kelelahan akibat begadang, cahaya monitor yang menyilaukan, dan fakta bahwa alamat IP *smart-fridge*-nya sangat mirip dengan alamat IP unit kontrol AquaGenius Pro Max Deluxe, Wawan melakukan kesalahan ketik fatal. Satu digit salah. Ia menekan Enter. Skrip berjalan. Di luar, sistem irigasi terdiam sejenak, seolah sedang menarik napas dalam-dalam sebelum memulai sebuah pertunjukan yang tidak pernah ada dalam programnya.

## Simfoni Sprinkler yang Tak Terduga

Malam pertama berjalan lancar, setidaknya dalam artian tidak ada banjir bandang lokal. Namun, keesokan paginya, Pak Purnomo menemukan keanehan. Sebuah petak kecil di dekat pohon mangga tampak basah kuyup, seperti baru saja menjadi tuan rumah pesta kolam renang pribadi untuk semut. Sementara itu, hamparan rumput di dekat pagar benar-benar kering kerontang, menunjukkan tanda-tanda depresi botanikal akut.

"Mungkin hanya penyesuaian awal," gumam Pak Purnomo, mencoba meyakinkan dirinya sendiri sambil membaca bab "Troubleshooting Tingkat Lanjut: Ketika AI Irigasi Anda Memiliki Hari yang Buruk" di manual setebal kamus.

Hari berikutnya, polanya berubah. Sprinkler di sudut timur laut menyala tepat pukul 02:17 dini hari selama tiga menit dua puluh dua detik, menyirami hanya satu rumpun bunga krisan dengan intensitas seorang petugas pemadam kebakaran yang memadamkan puntung rokok. Lalu mati. Pukul 04:58, sprinkler di tengah halaman berputar liar selama sepuluh detik, menyemprotkan air dalam pola spiral yang membingungkan sebelum berhenti mendadak.

Pak Purnomo menelepon *hotline* dukungan teknis AquaGenius. Setelah melewati labirin menu suara ("Tekan 1 jika sistem Anda mencoba menenggelamkan pot geranium Anda, Tekan 2 jika ia mengembangkan preferensi terhadap jenis rumput tertentu..."), ia akhirnya terhubung dengan seorang teknisi bernama Dodi yang suaranya terdengar sama lelahnya dengan rumput Pak Purnomo yang tidak disiram.

"Jadi, Pak," kata Dodi setelah mendengar penjelasan panjang lebar, "Sistem Anda menyiram secara acak, tapi dengan presisi tinggi, pada waktu yang tidak terduga, dan terkadang membentuk pola geometris samar?"
"Tepat!" seru Pak Purnomo. "Apakah ini fitur tersembunyi?"
Ada jeda panjang. "Sejujurnya, Pak," jawab Dodi, "kedengarannya sistem Anda sedang mengalami semacam krisis identitas artistik. Kami belum pernah mendengar yang seperti ini. Mungkin coba matikan dan nyalakan lagi?"

Sementara itu, Wawan mulai frustrasi. Skrip `SortirJiwaMusik.py` miliknya tidak berfungsi seperti yang diharapkan. Alih-alih mengurutkan MP3, skrip itu terus menghasilkan *log error* yang samar seperti "Target tidak merespons kueri metadata", "Tipe file tidak didukung: H2O", dan "Operasi dibatalkan: Tekanan air tidak mencukupi untuk analisis genre." Wawan menganggap ini hanya *bug* biasa dan terus mencoba memperbaikinya, tanpa sadar bahwa setiap kali ia menjalankan ulang skripnya, ia mengirimkan instruksi baru yang semakin membingungkan ke AquaGenius.

## Crescendo Kelembaban dan Pengungkapan Kode

Puncaknya terjadi pada hari Minggu sore. Pak Purnomo sedang mencoba menikmati secangkir teh di teras ketika Bu Siti berseru dari balik pagar, "Pak Pur, lihat! Sistem irigasi Anda sedang menari!"

Benar saja. Seluruh sprinkler di halaman menyala serempak, namun dengan intensitas dan durasi yang bervariasi. Ada yang menyemprotkan air dengan lembut seperti gerimis romantis, ada yang menyembur deras seperti meriam air, ada yang berdenyut-denyut ritmis. Pola penyiraman di tanah mulai tampak seperti... not balok? Atau mungkin grafik EKG yang sangat gelisah?

"Itu aneh," kata Bu Siti sambil mendekat. "Rasanya seperti ada iramanya. Yang di sudut sana temponya cepat, seperti lagu dangdut koplo. Yang dekat mawar itu lambat, melankolis, mungkin keroncong?"

Saat itulah Pak Purnomo teringat Wawan dan proyek "musik"-nya. Ia menyerbu masuk ke rumah, menemukan Wawan sedang menatap layar komputernya dengan putus asa.
"Wawan!" bentak Pak Purnomo. "Apa yang kamu lakukan pada sistem irigasiku?!"
"Bukan apa-apa, Om! Sumpah!" Wawan tergagap. "Skripku cuma nggak mau jalan! Error terus!"
"Error apa?!"
Wawan menunjukkan log-nya. Pak Purnomo membaca pesan "Analisis genre gagal: Kelembaban tanah di luar parameter". Matanya membelalak. "Kamu... kamu menjalankan skrip musikmu... ke sistem irigasi?!"

Wawan memeriksa kembali baris kode targetnya. Wajahnya memucat. "Astaga... salah IP address, Om!"

Kepanikan melanda. Mereka mencoba menghentikan skrip, tetapi `SortirJiwaMusik.py` kini seolah memiliki kehendaknya sendiri. Setiap data sensor dari AquaGenius (kelembaban, tekanan, suhu) tampaknya diinterpretasikan sebagai 'lagu baru' yang perlu dianalisis dan dikategorikan, memicu siklus penyiraman yang semakin kacau. Halaman belakang kini menyerupai medan perang lumpur yang diiringi orkestra sprinkler yang gila.

"Harus ada cara mematikannya!" seru Pak Purnomo, meraih manual tebal itu lagi. Ia membolak-balik halaman dengan panik. "Aha! Prosedur Matikan Darurat 7B! 'Tekan tombol Optimalisasi Kelembaban dan Manual Override secara bersamaan sambil menyanyikan lagu kebangsaan dengan nada sumbang'!"
"Serius, Om?!" tanya Wawan.
"Tidak ada waktu untuk skeptis!"

Dengan halaman belakang yang kini menyerupai rawa buatan, Pak Purnomo dan Wawan berlari ke unit kontrol. Mereka menekan kedua tombol dengan gemetar. Pak Purnomo menarik napas dan mulai menyanyikan "Indonesia Raya", sengaja melewatkan beberapa nada tinggi dan menambahkan vibrato yang tidak perlu. Wawan ikut serta, suaranya lebih mirip kucing terjepit daripada penyanyi patriotik.

Untuk sesaat, tidak terjadi apa-apa. Lalu, dengan bunyi 'klik' yang antiklimaks, semua sprinkler berhenti. Keheningan yang basah menyelimuti halaman.

## Coda Lumpur dan Pelajaran Hidup

Halaman belakang Pak Purnomo membutuhkan waktu seminggu untuk mengering. Rumputnya mungkin tidak pernah sama lagi, kini menunjukkan pola-pola aneh yang samar-samar mengingatkan pada pembagian genre musik yang sangat spesifik. Investigasi lebih lanjut pada log AquaGenius yang berhasil dipulihkan mengungkapkan kategori-kategori seperti "Zona Lembab Minor Melankolis", "Area Tekanan Tinggi Agresif (Potensi Moshpit Rumput)", dan "Petak Bunga dengan Kecenderungan Pop Balada Era 90-an".

Pak Purnomo menyimpan AquaGenius Pro Max Deluxe di gudang, di samping pemanggang roti yang bisa mengirim tweet dan timbangan badan yang menghakimi pilihan gaya hidup. Ia kembali menggunakan selang air manual.

Wawan dilarang mendekati perangkat apa pun yang memiliki mikroprosesor lebih canggih dari kalkulator selama enam bulan. Ia akhirnya berhasil menyortir musiknya menggunakan metode kuno: mendengarkannya satu per satu.

Bu Siti, dari balik pagarnya yang kini dihiasi beberapa jamur liar akibat kelembaban berlebih, hanya tersenyum bijak. "Sudah saya bilang, Pak Pur," katanya sambil menyiram bonsainya dengan gembor sederhana. "Kadang, yang paling canggih itu belum tentu yang paling cerdas. Terutama kalau dia punya selera musik yang buruk."

---
**Illustration:** "A suburban backyard resembling a muddy swamp after a chaotic event. Several high-tech sprinklers are stuck in odd positions, some drooping sadly. In the center, a middle-aged man (Pak Purnomo) and a younger man (Wawan) stand ankle-deep in mud, looking exhausted and bewildered next to a complex control panel labelled 'AquaGenius Pro Max Deluxe'. Pak Purnomo holds a ridiculously thick manual titled 'Troubleshooting Your Sentient Sprinkler'. A neighbour (Bu Siti) peeks over the fence with a knowing smirk, watering a perfect bonsai tree with a simple watering can. The overall mood is absurdly disastrous yet comical."