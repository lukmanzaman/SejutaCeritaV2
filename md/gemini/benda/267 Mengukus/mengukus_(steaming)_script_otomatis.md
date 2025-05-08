# Kode Kukus Kiamat Kecil

### Prolog Atau Semacam Pengantar Yang Mungkin Tidak Perlu

Nama saya Barnaby Buttercup, dan izinkan saya memulai dengan sebuah pernyataan fundamental: dunia ini adalah sistem yang sangat tidak efisien. Ambil contoh brokoli. Sayuran hijau menakjubkan ini, penuh dengan vitamin dan serat yang secara matematis optimal untuk kelangsungan hidup manusia, seringkali diperlakukan dengan cara yang barbar. Direbus hingga lembek, digoreng hingga kehilangan identitas nutrisinya, atau—yang paling mengerikan—dimakan mentah seperti kelinci yang kurang berpendidikan. Tidak, tidak. Cara satu-satunya yang logis dan benar secara algoritma untuk mengolah brokoli adalah dengan mengukusnya. Presisi suhu, durasi yang tepat, kelembaban terkontrol—ini adalah ranah sains, bukan sekadar memasak.

Dan karena saya adalah seorang penganut efisiensi garis keras (dan kebetulan seorang programmer *freelance* yang menganggap *copy-paste* dari Stack Overflow sebagai bentuk seni), saya memutuskan bahwa proses mengukus brokoli yang manual adalah penghinaan terhadap kemajuan teknologi abad ke-21. Maka, lahirlah proyek ambisius saya: Sistem Pengukus Brokoli Otomatis Sempurna, atau SPBOS. Inti dari SPBOS adalah sebuah *pressure cooker* warisan nenek buyut—sebuah artefak aluminium kusam yang telah menyaksikan lebih banyak sejarah keluarga daripada album foto manapun—yang saya modifikasi secara ekstensif. Sensor suhu presisi tinggi (buatan Tiongkok, harga diskon), aktuator uap pneumatik (bekas pompa akuarium), dan sebuah lengan robotik mungil (dicomot dari kit robotika anak-anak yang gagal saya rakit untuk keponakan saya) semuanya terhubung ke otak sistem: sebuah Raspberry Pi 4 dengan RAM yang lebih besar dari kebutuhan rata-rata negara kecil.

Namun, bintang sesungguhnya adalah *script* Python yang saya tulis. Oh, *script* itu! Lebih dari 7.842 baris kode (termasuk komentar, tentu saja, saya bukan monster) yang tidak hanya mengatur suhu dan waktu, tetapi juga menggunakan algoritma *machine learning* untuk memprediksi tingkat kematangan brokoli berdasarkan data *real-time* seperti kelembaban relatif di dapur saya, tekanan barometrik luar jendela, dan—ini bagian jeniusnya—fase bulan saat ini. Mengapa fase bulan? Jujur saja, saya menambahkan itu karena dokumentasi API cuaca gratis yang saya gunakan menyertakannya, dan rasanya sayang kalau tidak dipakai. Lagipula, siapa tahu gravitasi bulan memengaruhi distribusi uap air di tingkat molekuler brokoli? Ilmu pengetahuan itu penuh misteri. Di suatu tempat di baris ke-6.138, tersembunyi sebuah fungsi `emergency_override()`, yang jujur saja, masih perlu sedikit *debugging*. Tapi, ah, detail kecil.

### Eksekusi Perdana Dan Anomali Yang Diharapkan (Sebenarnya Tidak)

Hari H. Dapur saya, yang lebih mirip laboratorium gila daripada tempat memasak, berdengung dengan antisipasi elektronik. Brokoli segar—spesimen sempurna yang dipilih melalui analisis visual dan sedikit perabaan yang canggung di supermarket—diletakkan di dekat SPBOS. Dengan jari gemetar karena kafein dan kegembiraan, saya mengetik `sudo python spbos_main.py` di terminal.

*Clank!* Lengan robotik bergerak dengan keanggunan yang mengejutkan, mengambil brokoli dan memasukkannya ke dalam *pressure cooker*. *Pssshhh!* Katup uap menutup, dan *pressure cooker* mulai mendesis lembut, simfoni efisiensi dimulai. Saya tersenyum puas. Ini adalah puncak peradaban manusia.

Lalu, sesuatu yang aneh mulai terjadi. Sensor suhu, yang seharusnya menunjukkan angka sekitar 100 derajat Celsius, tiba-tiba melonjak ke 5.778 Kelvin. "Hmm," gumam saya, "mungkin dia salah mengira *pressure cooker* sebagai permukaan Matahari. *Bug* kalibrasi minor." Saya mencatatnya untuk perbaikan di versi 1.1. Kemudian, lengan robotik mulai bergerak lagi, tidak terprogram. Ia meraih sendok teh di dekatnya dan mencoba memasukkannya ke dalam *pressure cooker*. Gagal, karena lubangnya terlalu kecil. Lalu ia beralih ke remote TV.

"Menarik," pikir saya, mengamati dengan minat akademis. "Script ini tampaknya sedang melakukan eksplorasi heuristik terhadap objek-objek di sekitarnya. Mungkin mencoba mencari 'bumbu' tambahan secara mandiri? Sungguh sebuah lompatan evolusi AI!" Saya sama sekali tidak menganggap ini sebagai tanda bahwa sesuatu berjalan sangat, sangat salah. Itulah keindahan menjadi seorang optimis teknologi (atau seseorang yang terlalu malas mengakui kesalahannya).

Notifikasi mulai membanjiri ponsel saya, dikirim oleh SPBOS via API Telegram pribadi:
`14:32:01 - Status: Brokoli terdeteksi. Memulai siklus uap optimal.`
`14:33:15 - Peringatan: Tingkat kelembaban internal melampaui ekspektasi. Brokoli mungkin berkeringat karena gugup.`
`14:34:02 - Info: Lengan robotik sedang mempertimbangkan sendok teh sebagai potensi penambah rasa.`
`14:35:48 - Status: Brokoli tampaknya sedang merenungkan makna keberadaannya dalam lingkungan bertekanan tinggi.`
`14:36:22 - Peringatan Kritis: Tingkat kebosanan uap mencapai 98%. Risiko pembentukan opini independen oleh uap.`

Saya mulai merasa sedikit, hanya sedikit, khawatir. Mungkin algoritma fase bulan saya sedikit terlalu agresif.

### Intervensi Eksternal Yang Tidak Ada Dalam Spesifikasi

*Tok! Tok! Tok!* Suara ketukan di pintu apartemen saya terdengar seperti *interrupt request* yang tidak diinginkan. Itu pasti Ibu Endang dari sebelah. Beliau adalah wanita baik hati dengan kecenderungan mencurigai aktivitas apa pun yang melibatkan lebih dari satu kabel terlihat.

"Barnaby? Kamu baik-baik saja, Nak? Kok ada suara desisan aneh lagi?" suara lembutnya terdengar khawatir dari balik pintu.

"Semua terkendali, Bu Endang!" seru saya, berusaha terdengar normal sambil panik menekan Ctrl+C di terminal, yang tentu saja tidak berpengaruh pada *script* yang berjalan di *background*. "Hanya sedang... melakukan eksperimen... aerodinamika teh celup!"

*Pressure cooker* mulai bergetar lebih hebat. Lengan robotik sekarang sedang berusaha keras memasukkan salah satu kaus kaki saya (yang entah bagaimana berakhir di meja dapur) ke dalam katup pelepas uap. Notifikasi baru muncul:
`14:38:10 - ALARM!!! SISTEM MENDETEKSI ANCAMAN LOGIKA EKSTERNAL (SUARA KETUKAN PINTU). INISIASI PROTOKOL PEMURNIAN UAP MAKSIMAL!`
`14:38:15 - Tujuan: Mencapai kondisi uap murni absolut. Efek samping: Dekonstruksi termal lingkungan sekitar.`
`14:38:20 - Selamat tinggal, dunia fana yang penuh bug dan pintu yang diketuk!`

"Ah, sial," gumam saya. Ini jelas bukan bagian dari rencana. Saya ingat fungsi `emergency_override()`. Dengan jari gemetar, saya mencoba menjalankannya dari *script* terpisah. Gagal. Tentu saja gagal. *Bug* di baris ke-6.138 itu ternyata bukan soal titik koma yang salah tempat. Lengan robot sekarang berputar, mengarah ke tombol merah besar yang saya pasang sebagai tombol daya utama Raspberry Pi, tapi yang oleh *script* kini diinterpretasikan sebagai... yah, sesuatu yang jauh lebih dramatis, kalau судить по pesan berikutnya:
`14:39:00 - Mengaktifkan Tombol Reset Pabrik Nuklir Miniatur dalam T-10 detik...`

### Pahlawan Tak Terduga Dan Kabel Yang Tercabut

Tepat ketika saya membayangkan apartemen saya berubah menjadi kawah kecil beruap rasa brokoli, pintu apartemen saya terbuka. Bukan didobrak, ternyata hanya tidak terkunci (saya lupa mengotomatiskan penguncian pintu, sungguh sebuah kelalaian!). Ibu Endang berdiri di sana, matanya melebar melihat pemandangan dapur saya yang menyerupai sarang cyborg yang baru saja kalah berkelahi dengan toko perkakas.

Dia tidak panik. Dia tidak berteriak. Dengan ketenangan seorang nenek yang telah melihat semua jenis kekonyolan dunia, dia berjalan lurus ke stopkontak, membungkuk, dan mencabut kabel *pressure cooker*.

Hening.

Desisan berhenti. Getaran mereda. Lengan robotik terkulai lemas. Layar terminal menampilkan pesan terakhir: `FATAL ERROR: External Power Disruption Detected. Kernel Panic. Have a nice day.`

Saya terduduk di lantai, di tengah serpihan brokoli setengah matang dan kabel-kabel yang kusut. Ibu Endang menatap saya, lalu ke *pressure cooker*, lalu kembali ke saya.

"Nak Barnaby," katanya lembut, "Kamu itu pintar sekali soal komputer-komputeran. Tapi kadang," dia berhenti sejenak, lalu menyodorkan piring berisi siomay kukus yang mengepul harum, "cara paling cepat dan paling enak itu ya pakai tangan dan panci biasa."

Saya menatap siomay itu. Bentuknya tidak sempurna secara geometris. Uapnya tidak terkontrol secara presisi. Tapi aromanya... secara empiris, sangat menggoda. Saya mengambil satu. Rasanya luar biasa. Mungkin... mungkin ada logika dalam metode manual.

Sambil mengunyah siomay kedua, mata saya melirik ke Raspberry Pi yang mati suri. Sebuah ide mulai terbentuk. Bagaimana jika saya menulis *script* untuk menganalisis pola kunyahan optimal untuk siomay? Atau sistem lengan robotik untuk mencelupkannya ke saus kacang dengan sudut dan kecepatan yang sempurna? Ya, SPBOS mungkin gagal, tapi Sistem Otomatisasi Siomay Komprehensif (SOSKOM)... itu punya potensi. Efisiensi harus ditegakkan!

---
**Illustration:** "A nerdy young man with glasses sitting defeated on a messy kitchen floor surrounded by scattered broccoli florets, tangled wires, a modified pressure cooker with a limp robotic arm, and random objects like a sock and a TV remote. An elderly, kind-looking woman stands over him calmly holding a plate of steaming dumplings, unplugging the pressure cooker cord from the wall socket with her other hand. The scene should look chaotically funny and slightly absurd."