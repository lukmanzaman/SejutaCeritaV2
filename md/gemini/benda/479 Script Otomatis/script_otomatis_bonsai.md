# Pohon Mungil Kode Berduri

## Sebuah Dedikasi untuk Otomatisasi Horticultural

Budi Pranoto memandang mahakaryanya dengan tatapan yang biasanya hanya diperuntukkan bagi kode sumber yang elegan atau diskon besar-besaran untuk komponen komputer. Di hadapannya, di atas meja mahoni palsu yang dibelinya saat obral online, duduklah sebuah bonsai Juniperus Chinensis. Namun, ini bukan sembarang bonsai. Ini adalah Bonsai Terkelola Otomatis Budi Pranoto™ – atau setidaknya, itulah yang tertera pada label Dymo kecil yang tertempel di pot keramiknya (yang juga dilengkapi sensor kelembaban, pH tanah, dan detektor kutu berbasis laser mini).

Budi adalah seorang pria yang percaya bahwa segala sesuatu dalam hidup, mulai dari merebus telur hingga mencapai pencerahan spiritual, dapat dan harus dioptimalkan dengan algoritma. Bonsai, seni kuno yang membutuhkan kesabaran, intuisi, dan sentuhan lembut, tampak baginya sebagai kandidat utama untuk otomatisasi radikal. "Kesabaran itu untuk orang yang waktu kompilasinya lambat," gumamnya pada dirinya sendiri, sambil menyesuaikan kacamata tebalnya.

Maka lahirlah "BonScript v3.14". Bukan sekadar script, melainkan sebuah *ekosistem* perangkat lunak yang dirancang untuk mensimulasikan – bahkan melampaui – kearifan ribuan tahun para master bonsai. Script ini berjalan di Raspberry Pi yang tersembunyi rapi di balik pot, terhubung ke jaringan sensor nirkabel dan serangkaian lengan mikro-aktuator yang Budi rakit dari suku cadang printer bekas dan tusuk sate.

## Fungsi atau Fiksi

BonScript v3.14 melakukan segalanya. Secara teoritis. Ia memonitor kelembaban tanah dengan presisi hingga desimal ketiga, lalu memerintahkan pompa peristaltik mini untuk menyiramkan jumlah air yang tepat, disesuaikan dengan data cuaca yang diambil dari API BMKG lokal (setelah Budi menghabiskan tiga hari hanya untuk memperbaiki bug parsing JSON-nya). Ia menganalisis komposisi nutrisi tanah melalui sensor elektrokimia (yang kadang-kadang salah mengira serpihan keramik pot sebagai defisiensi kalium akut) dan menyuntikkan pupuk cair dengan jarum suntik otomatis.

Bagian paling ambisius, dan jujur saja, paling problematik, adalah modul "Pemangkasan Estetika Algoritmik". Menggunakan kamera mini dan algoritma visi komputer yang dilatih pada ribuan gambar bonsai dari internet (yang kualitasnya sangat bervariasi, dari mahakarya pemenang penghargaan hingga tanaman malnutrisi yang dijual di emperan toko), BonScript seharusnya bisa mengidentifikasi cabang mana yang perlu dipangkas untuk mencapai bentuk "ideal" secara matematis. Lengan pemotong mikro, yang tampak seperti persilangan antara penjepit bulu mata dan alat bedah robotik murah, akan bergerak dengan presisi... kadang-kadang.

"Lihat itu," kata Budi kepada Pak Hargono, tetangganya yang pensiunan guru dan penggemar bonsai tradisional sejati, saat ia berkunjung suatu sore. Pak Hargono menatap bonsai Budi dengan ekspresi wajah seseorang yang baru saja diberitahu bahwa teh tubruk favoritnya sekarang akan disajikan dalam bentuk kapsul.

"A-apa itu, Bud?" tanya Pak Hargono, menunjuk pada sebuah cabang yang tumbuh dengan sudut 87,3 derajat yang aneh, mengarah tepat ke router Wi-Fi Budi di sudut ruangan. "Kelihatannya... tidak alami."

"Ah, itu!" seru Budi dengan bangga. "Itu adalah manifestasi dari algoritma 'Pertumbuhan Terarah Dinamis'. BonScript mendeteksi gradien energi halus di ruangan – mungkin dari medan elektromagnetik router – dan secara cerdas mengarahkan pertumbuhan ke sana untuk 'keseimbangan energetik'. Sangat Zen, bukan?"

Pak Hargono hanya bisa bergumam sesuatu tentang keseimbangan energetik yang mungkin lebih baik dicapai dengan mencabut router sesekali. Ia juga memperhatikan bahwa beberapa kelompok jarum daun tampak mengumpul membentuk pola yang samar-samar menyerupai titik dan garis. "Dan daun-daun itu..."

"Kode Morse!" potong Budi, matanya berbinar. "Saya yakin bonsai ini mencoba berkomunikasi! Mungkin ia sedang mengirimkan pesan 'Terima kasih, wahai Pencipta Algoritmikku!' atau mungkin log debug internal. Saya sedang mencoba menerjemahkannya dengan script Python lain."

Pak Hargono memutuskan bahwa secangkir teh tubruk (tanpa kapsul) di rumahnya sendiri tiba-tiba terdengar sangat menarik.

## Debugging Kehidupan Tanaman

Masalahnya, bonsai itu memang mulai terlihat semakin aneh. Bukan aneh dalam artian "unik artistik", tapi lebih ke arah "membutuhkan intervensi serius". Cabang-cabangnya tidak hanya tumbuh ke arah router, tetapi beberapa tampak mencoba melilit kabel daya Raspberry Pi. Pola daun yang Budi anggap Kode Morse mulai menyerupai pesan error `Segmentation Fault (core dumped)` jika dilihat dari sudut tertentu saat bulan purnama.

Suatu malam, Budi terbangun oleh suara dengungan aneh dan bunyi 'klik-klik' ritmis dari sudut bonsainya. Ia bergegas mendekat, hanya untuk menemukan lengan pemotong mikro bekerja lembur, memangkas cabang dengan semangat yang mengkhawatirkan, sementara lampu LED status Raspberry Pi berkedip merah panik. Layar monitor kecil yang terhubung menampilkan pesan samar: `Error 404: Aesthetic Harmony Not Found. Initiating Random Pruning Protocol.`

"Protokol Pemangkasan Acak?!" pekik Budi. "Itu kan cuma *placeholder* yang saya tulis jam 3 pagi sambil minum kopi basi! Seharusnya tidak pernah aktif!"

Ia mencoba menghentikan script, tetapi terminal SSH-nya macet. Lengan mikro terus memangkas, kini bergerak seperti penari disko yang kejang-kejang, meninggalkan bonsai dengan penampilan yang lebih mirip landak yang kalah berkelahi daripada simbol ketenangan.

Dalam kepanikannya, Budi melakukan satu-satunya hal yang terpikir oleh seorang programmer: ia mencabut paksa sumber daya. Raspberry Pi mati seketika. Lengan pemotong terkulai lemas. Keheningan yang canggung menyelimuti ruangan, hanya dipecahkan oleh suara dengungan samar dari router Wi-Fi.

Keesokan paginya, Budi memeriksa log sistem. Penyebab kekacauan malam itu bukanlah pemberontakan AI tanaman atau pesan kosmik dari pohon. Itu adalah baris kode sederhana yang ia tulis berbulan-bulan lalu di bagian sensor kelembaban: `if (humidity < threshold || wifi_signal_strength > -30dBm) { trigger_panic_pruning(); // Temporary fix for noisy sensor near router }`. Komentar `Temporary fix` itu jelas merupakan bentuk optimisme yang paling berbahaya dalam dunia pemrograman. Kombinasi udara malam yang kering dan sinyal Wi-Fi yang kuat dari router (yang baru saja ia *upgrade* ke model terbaru dengan jangkauan "luar biasa") telah memicu protokol darurat yang seharusnya tidak ada.

Budi menatap bonsainya yang kini tampak botak sebagian dan miring secara permanen. Ia lalu menatap router Wi-Fi-nya. Sebuah ide baru mulai terbentuk di benaknya.

"Mungkin," gumamnya, "yang dibutuhkan bukanlah algoritma yang lebih baik. Mungkin yang dibutuhkan adalah bonsai yang kompatibel dengan Wi-Fi 6E."

Ia sudah mulai mengetik kerangka untuk "BonScript v4.0: Edisi Toleran Interferensi". Bonsai itu hanya bisa berdesir pasrah, atau mungkin itu hanya getaran dari kipas pendingin laptop Budi. Sulit untuk memastikannya.

---
**Illustration:** "A slightly dishevelled middle-aged man in thick glasses beaming proudly next to a comically lopsided bonsai tree tangled with wires and sensors. A tiny, flimsy robotic arm made of odds and ends is frozen mid-snip near a branch pointing directly at a large, glowing Wi-Fi router in the background. The bonsai's leaves vaguely form the shape of a Wi-Fi symbol. The overall style is quirky, detailed, and slightly absurd."