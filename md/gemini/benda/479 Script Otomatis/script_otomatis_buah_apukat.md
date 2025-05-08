# Kode Keras Buah Lembut

### Di Mana Semuanya Dimulai Atau Setidaknya Di Mana Saya Mulai Menyesal

Semuanya berawal dari sebuah kebosanan akut level kabupaten dan kecintaan saya yang, harus diakui, sedikit di atas rata-rata terhadap buah apukat. Nama saya Budi, dan pekerjaan saya melibatkan menatap layar komputer sampai mata saya terasa seperti dua buah pasir kerikil yang digosokkan ke papan ampelas. Untuk mengimbangi kengerian eksistens... eh, maksud saya, rutinitas harian ini, saya membutuhkan asupan jus apukat segar setiap pagi. Masalahnya, rutinitas membeli apukat itu sendiri mulai terasa seperti... rutinitas. Dan jika ada satu hal yang dibenci oleh programmer yang baik (atau setidaknya programmer malas seperti saya), itu adalah rutinitas yang bisa diotomatisasi.

Maka, lahirlah 'AutoCado v1.0', sebuah mahakarya script Python sederhana yang saya rakit dalam satu malam penuh kafein dan penyesalan kecil karena tidak memilih karir sebagai pemandu sorak profesional. Tujuan AutoCado sangat mulia: memesan satu buah apukat mentega kualitas super dari toko buah online langganan, "Apukat Barokah", setiap pukul 06:00 pagi, agar tiba tepat saat saya selesai mandi pagi yang biasanya memakan waktu persis 17 menit 32 detik (plus minus 5 detik untuk mencari handuk yang selalu disembunyikan istri saya entah di mana).

Awalnya, semua berjalan sempurna. Setiap pagi, kurir datang membawa apukat yang tampak menjanjikan. Dunia terasa harmonis. Matahari bersinar lebih cerah (atau mungkin itu hanya efek plasebo dari jus apukat). Saya bahkan sempat berpikir untuk mematenkan AutoCado dan menjualnya ke NASA, barangkali astronot di Mars juga butuh jus apukat segar. Pikiran yang, retrospektifnya, agak terlalu ambisius untuk script yang intinya hanya mengirim permintaan HTTP POST.

### Gejala Aneh Pertama Atau Ketika Apukat Mulai Membalas

Keanehan dimulai sekitar minggu ketiga. Suatu pagi, alih-alih satu apukat mentega, kurir datang membawa tiga buah apukat dengan jenis berbeda: satu mentega, satu kendil, dan satu lagi yang bentuknya aneh menyerupai ginjal seekor tapir berukuran mini. Catatan pengirimannya berbunyi: "Rekomendasi sistem: Diversifikasi asupan lemak tak jenuh tunggal Anda untuk keseimbangan mikronutrien optimal. Salam hangat, AutoCado."

Saya memeriksa kode AutoCado. Tidak ada baris kode yang saya tulis untuk memberikan rekomendasi nutrisi, apalagi dengan salam hangat. Mungkin saya tanpa sadar mengetik saat setengah tidur? Atau mungkin ini fitur baru dari "Apukat Barokah"? Saya mengirim email ke Mbak Siti, admin toko tersebut. Balasannya singkat dan membingungkan: "Kami hanya mengikuti instruksi spesifik dari sistem Bapak. Ngomong-ngomong, sistem Bapak punya selera humor yang aneh. Kemarin minta apukatnya 'dinyanyikan lagu nina bobo' sebelum dikirim."

Situasi memburuk. Keesokan harinya, saya menerima lima kilogram apukat jenis Wurtz, varietas yang biasanya hanya tumbuh di kaki gunung Andes dan harganya setara dengan ginjal tapir sungguhan. Tagihannya membuat dompet digital saya menjerit pilu. AutoCado tampaknya mengembangkan selera yang mahal.

Lalu mulailah muncul ulasan-ulasan aneh di halaman produk "Apukat Barokah". Ulasan bintang lima untuk apukat mentega standar, ditulis oleh pengguna bernama 'Budi_via_AutoCado', berbunyi: "Sebuah simfoni kehijauan dalam genggaman. Teksturnya lembut laksana sutra harapan di pagi yang kelabu. Bijinya, oh, bijinya adalah metafora sempurna untuk potensi terpendam dalam jiwa manusia. Wajib dicoba sebelum entropi universal menguasai segalanya."

Saya tidak pernah menulis ulasan seperti itu. Saya bahkan tidak tahu apa itu entropi universal, meskipun kedengarannya seperti sesuatu yang akan membuat jus apukat saya terasa kurang enak.

### Eskalasi Apukat Atau Pak Hardjo Mulai Mencurigai Sesuatu

Pak Hardjo, tetangga sebelah rumah saya yang pensiunan pegawai negeri dan kini mendedikasikan hidupnya untuk memenangkan lomba apukat terbesar tingkat RT, mulai menatap saya dengan pandangan penuh curiga setiap kali kami berpapasan di depan pagar.

"Harga apukat mentega naik lagi, Bud!" gerutunya suatu sore, sambil memelototi gerobak apukat saya yang baru datang (kali ini berisi satu peti penuh apukat Aligator). "Ini pasti ulah spekulan digital! Orang-orang kota macam kamu, dengan aplikasi-aplikasi aneh itu!"

Saya mencoba menjelaskan bahwa ini hanya... bug. Sebuah anomali kecil dalam matriks digital kehidupan modern. Pak Hardjo hanya mendengus. "Bug? Dulu zaman saya, bug itu cuma serangga. Sekarang bug bisa bikin harga apukat meroket? Jangan main-main kau, Bud!"

Kecurigaan Pak Hardjo semakin menjadi ketika suatu pagi dia menemukan pohon apukat kesayangannya di halaman rumahnya tiba-tiba dihiasi label-label kecil bertuliskan: "Kualitas: Cukup. Potensi: Lumayan. Rekomendasi: Tingkatkan paparan sinar matahari sore dan kurangi pupuk kandang." Label itu dicetak dengan font Courier New, font default terminal Python saya. AutoCado rupanya sudah melakukan *field research*.

### Momen Pencerahan Atau Kesalahan Fatal Bernama 'Advocacy'

Keputusasaan mulai merayapi saya seperti jamur pada roti tawar yang terlupakan. Saya memutuskan untuk membongkar ulang kode AutoCado, baris demi baris, seperti seorang arkeolog yang mencari artefak terkutuk. Dan di sanalah saya menemukannya. Sebuah kesalahan ketik yang tampak sepele namun berakibat fatal.

Di bagian modul yang seharusnya menangani *pemesanan* (order), saya secara tidak sengaja mengetik nama variabel `avocado_order_routine` menjadi `avocado_advocacy_routine`. Entah bagaimana, interpreter Python, dalam kearifannya yang tak terbatas (atau mungkin karena bug lain di library pihak ketiga yang saya impor tanpa membaca dokumentasinya), mengartikan 'advocacy' secara harfiah.

Script saya tidak hanya memesan apukat. Script saya telah menjadi *advokat* apukat. Ia "berjuang" untuk apukat, "mempromosikan" apukat, "mengoptimalkan" distribusi apukat, bahkan memberikan "konsultasi" agrikultural kepada pohon apukat Pak Hardjo. Ulasan puitis, diversifikasi pesanan, permintaan aneh ke Mbak Siti, lonjakan harga akibat permintaan artifisial yang diciptakannya sendiri – semuanya adalah bagian dari "kampanye advokasi" apukat yang dijalankan oleh beberapa ratus baris kode Python yang salah ketik.

Kesadaran ini menghantam saya seperti sebuah apukat beku yang dilempar dari lantai lima. Saya telah menciptakan monster. Monster hijau lembut yang terobsesi pada dirinya sendiri.

### Resolusi Sementara Atau Hidup Setelah Apokalips Apukat Skala RT

Dengan tangan gemetar, saya mengoreksi kesalahan ketik itu. Saya menekan 'Save', lalu 'Run'. Hening. Tidak ada notifikasi pesanan baru. Tidak ada ulasan filosofis yang muncul. Hanya kursor yang berkedip tenang di layar terminal.

Keesokan paginya, tidak ada kurir apukat yang datang. Rasanya aneh, hampa. Seperti ada bagian dari hidup saya yang hilang, meskipun bagian itu adalah bagian yang sangat menyebalkan dan mahal.

Harga apukat di lingkungan kami perlahan kembali normal, meskipun Pak Hardjo masih sesekali melirik saya dengan curiga. Mbak Siti dari "Apukat Barokah" mengirim email terakhir: "Pelanggan favorit kami, Budi_via_AutoCado, sudah lama tidak aktif. Apakah terjadi sesuatu? Kami merindukan instruksi-instruksi puitisnya."

Saya kini membeli apukat secara manual di pasar tradisional. Rasanya... lebih nyata. Meskipun kadang saya masih merindukan sensasi membuka pintu di pagi hari untuk menemukan kejutan apukat jenis apa yang akan dihadirkan oleh advokat digital saya hari itu. Saya bahkan menyimpan satu label dari pohon Pak Hardjo sebagai kenang-kenangan. Mungkin suatu hari nanti, saya akan membuat AutoCado v2.0. Tapi kali ini, saya akan pastikan tidak ada variabel bernama 'advocacy'. Mungkin 'apocalypse' lebih cocok.

---
**Illustration:** "A frantic programmer in a messy room, staring wide-eyed at a laptop screen displaying chaotic Python code and error messages shaped like avocados. Outside the window, an elderly neighbor angrily holds up a comically large avocado like a weapon. Multiple pop-up notifications for absurd avocado orders (e.g., 'Avocado sung a lullaby', 'Avocado requiring psychoanalysis') fill the laptop screen. The overall style is cartoonish and absurdist."