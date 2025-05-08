# Algoritma Kacau Balau Warung Pojok

### Tentang Sebuah Obsesi dan Latensi Lontong

Bagi Budi Santoso, seorang insinyur jaringan yang hidupnya didedikasikan untuk membasmi *latency* dan mengoptimalkan *throughput*, dunia adalah serangkaian *bottleneck* yang menunggu untuk diperbaiki. Mulai dari antrian toilet umum (yang jelas kurang *load balancing*) hingga cara ibunya melipat baju (yang menurut Budi, bisa di-*parallel processing*), semuanya adalah masalah efisiensi. Namun, tidak ada yang lebih menguji kesabarannya, keyakinan profesionalnya, dan kesehatan mentalnya selain Warung Gado-Gado Pak Slamet.

Warung itu sendiri adalah anomali arsitektur—sebuah struktur semi-permanen yang tampaknya menentang hukum gravitasi dan tata ruang kota, terjepit di antara toko ban vulkanisir dan salon kecantikan bernama "Cetar Membahana". Tapi bukan bangunannya yang menjadi fokus Budi. Bukan pula rasa gado-gadonya, yang secara objektif (setelah Budi melakukan *blind test* dengan tiga merek lain dan membuat *spreadsheet* perbandingan rasa-tekstur-aroma) adalah yang terbaik dalam radius lima kilometer. Masalahnya adalah kecepatan penyajian. Atau lebih tepatnya, kelambatan katastropik yang menyertainya.

Proses pembuatan gado-gado oleh Pak Slamet memiliki *latency* yang, dalam istilah teknis Budi, setara dengan mencoba men-download film definisi tinggi menggunakan modem *dial-up* dari era prasejarah melalui kabel telepon yang digerogoti tikus purba. Setiap langkah—mulai dari pengambilan lontong (yang tampaknya memerlukan kontemplasi mendalam), pemotongan tahu (dengan presisi seorang ahli bedah saraf yang sedang tidak buru-buru), hingga pengulekan bumbu (sebuah ritual yang melibatkan gerakan lambat dan tatapan menerawang ke arah kalender bergambar pemandangan gunung)—memakan waktu yang terasa seperti satuan geologi.

### Fase Analisis dan Proposal Optimisasi yang Disalahpahami

Suatu Selasa siang yang terik, ketika Budi menunggu pesanannya yang ke-17 menit (dia mencatatnya di aplikasi *stopwatch* khusus analisis performa warung), dia memutuskan bahwa cukup sudah. Ini bukan lagi sekadar makan siang; ini adalah tantangan profesional. Warung Pak Slamet adalah *network* yang rusak, dan Budi adalah teknisinya.

"Pak Slamet," Budi memulai, membersihkan tenggorokannya, siap mempresentasikan temuannya. "Saya sudah melakukan observasi mendalam terhadap *workflow* Bapak."

Pak Slamet, yang sedang menatap selembar daun selada seolah sedang membaca masa depan di urat-uratnya, hanya bergumam, "Oh, gitu, Mas?"

"Betul, Pak. Dan saya menemukan beberapa area inefisiensi kritis. Misalnya, urutan pengambilan sayuran. Secara teoritis, jika Bapak menerapkan sistem *First-In, First-Out* untuk tauge dan kangkung, lalu menggunakan *batch processing* untuk kentang rebus, kita bisa mengurangi *processing time* setidaknya 12%." Budi mengeluarkan ponselnya, menampilkan diagram alir rumit yang dia buat semalam suntuk.

Pak Slamet mengernyit. "Oh, jadi kangkungnya diduluin, Mas?"

"Bukan hanya itu, Pak! Bumbu kacangnya. Saya melihat Bapak mengulek setiap pesanan secara individual. Ini seperti menjalankan *single-thread process* untuk *multiple requests*. Kenapa tidak menerapkan *caching*? Buat *cache* bumbu dalam jumlah besar di pagi hari, lalu tinggal *retrieve* saat ada pesanan. *Response time* akan meningkat drastis!"

Pak Slamet manggut-manggut pelan. "Tapi, Mas," katanya sambil mulai mengulek kacang dengan kecepatan glasial, "nanti rasanya beda. Kacangnya itu harus kenalan dulu sama cabenya pas diulek. Biar mesra."

Budi menghela napas. Ini lebih buruk dari menjelaskan konsep subnetting pada manajer pemasaran. "Pak, ini bukan soal perjodohan kacang dan cabe. Ini soal *throughput*! Bayangkan Bapak bisa melayani tiga pelanggan dalam waktu yang sama Bapak melayani satu pelanggan sekarang!"

"Wah," kata Pak Slamet, tampak terkesan sejenak. "Nanti saya jadi capek dong, Mas?"

### Implementasi Gagal dan Kekacauan Berbasis Protokol

Kegagalan diplomasi verbal hanya memicu Budi ke fase berikutnya: intervensi langsung. Berbekal keyakinan seorang martir teknologi, Budi datang keesokan harinya saat jam makan siang puncak, waktu di mana *traffic* di warung Pak Slamet mencapai level *Denial-of-Service*.

"Permisi, Pak!" seru Budi, melompati antrian (sebuah pelanggaran etika *queueing* yang dia benci, tapi ini darurat). "Biar saya bantu optimalisasi!"

Sebelum Pak Slamet sempat bertanya apa itu 'optimalisasi' dan mengapa itu terdengar seperti nama obat pencahar, Budi sudah berada di belakang meja saji. Dengan kecepatan seorang *sysadmin* yang panik menangani *server down*, dia mulai mengatur ulang wadah-wadah bahan.

"Lontong di sini, ini *primary data storage*! Tahu dan tempe di *secondary storage*! Sayuran ini *input buffer*!" teriaknya, menggeser baskom-baskom dengan antusiasme yang mengkhawatirkan. "Bumbu kacang kita taruh di *dedicated server* ini!" Dia menunjuk cobek besar.

Pak Slamet hanya bisa melongo, ulekan tergantung di udara. Para pelanggan yang mengantri bertukar pandang bingung. Seorang bapak berkumis tebal bertanya pada istrinya, "Dia bilang apa tadi? Mau masang wifi di gado-gado?"

Kekacauan tak terhindarkan. Dalam usahanya menerapkan *parallel processing* (memotong lontong sambil mengaduk bumbu dan melempar tauge ke piring secara bersamaan), Budi malah menciptakan gado-gado abstrak: lontong gepeng, bumbu yang lebih banyak menempel di celemek Budi daripada di piring, dan sepotong tahu goreng mendarat dengan menyedihkan di dalam gelas es teh pelanggan terdekat.

"Stop!" Pak Slamet akhirnya bersuara, nadanya tenang namun tegas seperti bunyi *firewall* yang memblokir *malware*. "Mas Budi, sudah cukup."

### Epifani Kacang atau Kegagalan Sistemik Total?

Dengan gerakan yang masih lambat namun efisien dalam caranya sendiri, Pak Slamet mengembalikan tatanan alam semesta warungnya. Baskom kembali ke posisi semula, ritme pengulekan kembali normal. Dia kemudian membuatkan Budi sepiring gado-gado, meletakkannya di depan Budi yang kini duduk lesu di bangku pelanggan, dikelilingi puing-puing ambisi teknologinya.

"Mas Budi," kata Pak Slamet sambil menyeka keringat dengan handuk kecil yang tersampir di bahu. "Gado-gado itu bukan cuma soal cepat. Ada rasanya, ada jiwanya. Kalau terlalu cepat, nanti jiwanya ketinggalan."

Budi menatap piring gado-gadonya. Entah karena lapar, lelah, atau mungkin jiwanya Pak Slamet benar-benar meresap ke dalam bumbu kacang itu, rasanya luar biasa enak. Mungkin lebih enak dari biasanya. Dia mengambil sesendok. *Latency*-nya memang parah, *throughput*-nya menyedihkan, tapi *Quality of Service*-nya... tidak terlukiskan oleh metrik apa pun.

Dia masih tidak mengerti bagaimana warung ini bisa bertahan dengan model operasi yang begitu "primitif". Mungkin ada algoritma tersembunyi yang tidak bisa dipetakan oleh diagram alir paling canggih sekalipun. Algoritma kacau balau warung pojok. Atau mungkin, pikir Budi sambil mengunyah kerupuk (sebuah *legacy hardware* yang surprisingly efektif), tidak semua hal di dunia perlu dioptimalkan kecepatannya. Beberapa hal, seperti gado-gado Pak Slamet, memang lebih baik dinikmati dengan kecepatan penuh kesabaran—seperti menunggu *update software* besar selesai di-download.

---
**Illustration:** "A frantic, nerdy man wearing a messy network engineer uniform trying to 'optimize' a chaotic Indonesian gado-gado food stall. He's wildly rearranging bowls of vegetables like server racks, pointing frantically at a complex flowchart drawn on a napkin, while the calm, elderly stall owner slowly grinds peanuts with a stone pestle, looking utterly unfazed amidst the flying tofu and scattered bean sprouts. The scene is humorous, cluttered, and slightly surreal."