# Unggas Pun Butuh Romansa Digital

## Di Sudut Internet yang Terlupakan

Barnaby menatap layar komputernya dengan ekspresi yang biasanya hanya terlihat pada orang yang baru saja menyadari telah salah memasukkan garam ke dalam kopi paginya selama seminggu penuh. Sebagai Teknisi Dukungan Tingkat Satu (alias "Orang yang Disalahkan Pertama Kali") di "Solusi Digital Nusantara Prima Sekali" (SDNPS), ekspresi ini adalah pemandangan sehari-hari. SDNPS adalah perusahaan penyedia layanan *hosting* dan platform *e-commerce* yang membanggakan diri karena memiliki "infrastruktur awan yang hampir tidak pernah jatuh, kecuali saat dibutuhkan".

Hari ini, tiket dukungan yang mendarat di pangkuan digital Barnaby berasal dari klien yang cukup... unik. Namanya Pak Broto, seorang visioner di bidang agrikultur modern, atau setidaknya itulah yang tertulis di profil perusahaannya, "Pelet Kasih Sayang Ternak: Karena Hewan Anda Juga Berhak Dicintai (Secara Platonis, Semoga)". Pak Broto menggunakan platform *e-commerce* premium SDNPS untuk menjual produk andalannya: pelet makanan ternak yang diformulasikan khusus untuk meningkatkan "kesejahteraan emosional" unggas, ruminansia, dan sesekali, ikan mas koki tetangga yang kebetulan ikut makan.

Masalahnya, menurut tiket dukungan yang ditulis dengan huruf kapital semua dan tanda seru berlebihan, adalah platform *e-commerce* Pak Broto tidak berfungsi. "PELANGGAN SAYA TIDAK BISA CHECKOUT!!! AYAM-AYAM MEREKA MENDERITA TANPA CINTA!!! BAGAIMANA INI SDNPS???! BERTANGGUNG JAWABLAH!!!"

Barnaby menghela napas. Ini bukan pertama kalinya platform SDNPS berulah. Arsitektur sistemnya dirancang oleh komite yang tampaknya lebih tertarik pada filosofi Zen daripada logika pemrograman, menghasilkan jaringan *backend* yang menyerupai spageti yang dimasak terlalu lama dan dilempar ke dinding.

## Investigasi Beraroma Jerami

Barnaby membuka *dashboard* admin Pak Broto. Semuanya tampak normal, dalam artian normalnya SDNPS: lambat, membingungkan, dan dihiasi pesan *error* samar yang seolah ditulis oleh penyair yang sedang putus asa. Ia mencoba melakukan simulasi pembelian "Pelet Kasih Sayang Ternak - Varian Ayam Kampung Romantis". Prosesnya berjalan mulus hingga halaman pembayaran, di mana ia disambut oleh ikon lingkaran berputar yang hipnotis dan pesan "Memproses permintaan Anda... Mungkin. Atau mungkin juga tidak. Coba saja lagi nanti."

"Klasik," gumam Barnaby. Ia membuka log sistem, berharap menemukan jejak kesalahan. Yang ia temukan adalah ribuan baris kode yang saling bertentangan, catatan dari pengembang sebelumnya yang isinya hanya "Saya menyerah", dan entri aneh tentang "modul afeksi unggas" yang tampaknya tidak terhubung ke mana pun.

Ia menghubungi Pak Broto via fitur *chat* dukungan (yang ironisnya juga sering *error*).

**Barnaby:** Selamat pagi, Pak Broto. Saya Barnaby dari Dukungan Teknis SDNPS. Saya sedang menangani tiket Anda mengenai masalah *checkout*.
**Pak Broto:** AKHIRNYA!!! Anda tahu berapa banyak ayam yang kehilangan potensi jodohnya setiap menit platform ini macet?! Ini bencana kemanusiaan... eh, kehewanan!
**Barnaby:** (Menahan keinginan untuk bertanya apakah ayam benar-benar punya konsep perjodohan) Saya sudah memeriksa, Pak. Ada sedikit gangguan pada gerbang pembayaran kami. Tim terkait sedang... eh... menyadarinya.
**Pak Broto:** Sedikit gangguan?! Pelanggan saya, Bu Menik dari Klaten, bilang kambingnya jadi murung karena tidak bisa mendapatkan suplai "Pelet Rindu Membara" edisi terbatas! Kambingnya sekarang hanya menatap tembok gudang dengan tatapan kosong! ANDA MAU TANGGUNG JAWAB KALAU DIA BUNUH DIRI??!
**Barnaby:** (Mencatat dalam hati: "Tambahkan validasi kewarasan pada formulir pendaftaran klien") Saya mengerti kekhawatiran Anda, Pak. Bisakah Anda ceritakan lebih detail sejak kapan masalah ini terjadi? Apakah ada pola tertentu?
**Pak Broto:** Sejak saya meluncurkan varian baru minggu lalu! "Pelet Cinta Segala Musim"! Mungkin sistem Anda tidak kuat menampung gelombang cinta sebesar itu!

Barnaby mengerutkan dahi. "Pelet Cinta Segala Musim". Kedengarannya seperti nama album dangdut murahan. Ia memutuskan untuk memeriksa ulasan produk di halaman Pak Broto yang (secara ajaib) masih bisa diakses.

Ulasan pertama: "Bintang 1. Ayam jago saya sekarang mencoba merayu mesin pemotong rumput. Tidak rekomended."
Ulasan kedua: "Bintang 5!!! Bebek saya akhirnya berhenti mengejar tukang pos dan mulai menulis puisi cinta untuk itik betina di kolam sebelah! Terima kasih, Pak Broto!"
Ulasan ketiga: "Bintang 2. Kambing saya jadi terlalu puitis. Kemarin dia mencoba membacakan soneta tentang keindahan rumput liar kepada domba tetangga. Domba itu tampak tidak terkesan."
Ulasan keempat: "Bintang ?? Saya tidak tahu harus memberi bintang berapa. Sapi perah saya sekarang menolak diperah kecuali diputarkan lagu-lagu cinta klasik tahun 80-an. Produksi susu menurun drastis, tapi suasana kandang jadi lebih romantis."

Barnaby menutup tab ulasan dengan perasaan campur aduk antara geli dan ngeri. Ini bukan sekadar masalah gerbang pembayaran.

## Ketika Kode dan Hormon Bertabrakan

Setelah berhari-hari terjebak dalam labirin birokrasi SDNPS, rapat daring tanpa akhir tentang "Sinergi Digital Berkelanjutan", dan sesi meditasi wajib perusahaan (yang dipimpin oleh CEO melalui rekaman suara berkualitas rendah), Barnaby akhirnya mendapat secercah harapan. Seorang teknisi senior bernama Wawan, yang kabarnya sudah bekerja di SDNPS sejak zaman disket, mengiriminya pesan samar: "Cek API integrasi modul afeksi. Ada anomali feromon digital."

Feromon digital? Barnaby mengira Wawan hanya bercanda, atau mungkin terlalu banyak menghirup udara server. Tapi karena putus asa, ia menelusuri kode modul afeksi unggas yang misterius itu. Ternyata, modul itu adalah proyek sampingan iseng dari seorang *intern* yang terobsesi dengan teori bahwa cinta bisa dikuantifikasi dan ditransmisikan melalui paket data TCP/IP. Entah bagaimana, modul ini secara tidak sengaja terhubung ke sistem *checkout* Pak Broto.

Setiap kali ada upaya pembelian "Pelet Cinta Segala Musim" yang gagal karena *error* gerbang pembayaran, sistem secara otomatis mengirimkan semacam "paket data kompensasi afeksi" ke alamat IP pembeli. Paket data ini, menurut komentar kode yang membingungkan, seharusnya memberikan "sensasi kehangatan digital setara pelukan". Namun, karena interaksi tak terduga dengan formula pelet Pak Broto yang tampaknya benar-benar mujarab (terlalu mujarab), paket data ini malah memicu lonjakan hormon romantis yang tidak terkendali pada hewan ternak yang mengonsumsi pelet tersebut.

Singkatnya: Platform *e-commerce* yang rusak, dikombinasikan dengan pelet cinta yang terlalu efektif, telah menciptakan epidemi romansa antarspesies di peternakan-peternakan pelanggan Pak Broto. Kegagalan sistem justru memperparah efek peletnya.

## Solusi yang Lebih Absurd dari Masalahnya

Barnaby menatap temuannya dengan nanar. Bagaimana ia akan menjelaskan ini kepada Pak Broto? Atau kepada manajemen SDNPS yang alergi terhadap kata "kesalahan"?

Ia memutuskan untuk mengambil jalan pintas yang paling tidak masuk akal, sebuah solusi yang sangat cocok dengan budaya kerja SDNPS. Ia tidak akan memperbaiki gerbang pembayaran (itu terlalu rumit). Ia juga tidak akan menonaktifkan modul afeksi (itu bisa memicu pertanyaan). Sebaliknya, ia menambahkan satu fitur baru ke dalam platform Pak Broto: sebuah tombol *checkbox* kecil di halaman *checkout* dengan tulisan "Aktifkan Mode Penyesuaian Libido Ternak (Eksperimental)".

Tombol ini tidak melakukan apa-apa. Sama sekali. Tapi kelihatannya canggih dan memberikan ilusi kontrol kepada pelanggan.

Barnaby kemudian mengirim email ke Pak Broto: "Masalah teratasi! Kami telah mengimplementasikan fitur canggih 'Penyesuaian Libido Ternak' untuk menstabilkan efek produk Anda. Silakan informasikan kepada pelanggan Anda. Terima kasih telah memilih SDNPS!"

Anehnya, beberapa hari kemudian, tiket keluhan dari Pak Broto berhenti datang. Mungkin para peternak terlalu sibuk mengurusi drama percintaan hewan mereka, atau mungkin efek plasebo dari tombol *checkbox* itu benar-benar bekerja. Barnaby tidak mau tahu. Ia menutup tiket dukungan itu dengan status "Terselesaikan (Secara Ajaib)" dan membuka tiket berikutnya, yang mengeluhkan bahwa skema warna situs web klien tiba-tiba berubah menjadi pola polkadot setelah pembaruan sistem. Hari biasa di SDNPS.

---
**Illustration:** "A chaotic farm scene where a rooster is passionately proposing to a bewildered lawnmower, a goat is reciting poetry to an unimpressed sheep, and a cow wearing headphones blissfully ignores a farmer trying to milk it, all while a confused IT technician (Barnaby) stares helplessly at a laptop displaying nonsensical code and error messages amidst swirling digital hearts."