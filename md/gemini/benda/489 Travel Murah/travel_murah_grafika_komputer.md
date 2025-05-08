# Algoritma Perjalanan Paling Murah Sedunia

## Ketika Spreadsheet Menguasai Ransel

Budi Santoso adalah pria yang percaya pada keindahan angka, terutama angka yang didahului oleh tanda minus di kolom pengeluaran pada spreadsheet keuangannya yang rapi jali. Sebagai seorang desainer grafis lepas yang menghabiskan sebagian besar waktunya mengubah imajinasi klien menjadi poligon digital, Budi menerapkan logika optimasi yang sama pada setiap aspek kehidupannya. Baginya, liburan bukanlah tentang relaksasi atau penemuan diri, melainkan tentang memaksimalkan rasio kesenangan-per-rupiah yang dihabiskan. Dan saat ini, rasio tersebut tampak sangat tidak optimal.

Harga tiket pesawat ke Pantai Pasir Putih Perawan (nama yang ironis mengingat jumlah wisatawan yang memadati pantainya setiap musim liburan) melonjak seperti grafik saham perusahaan teknologi yang baru saja menemukan cara memonetisasi kedipan mata. Budi menatap layar komputernya, bukan dengan kekecewaan seorang calon turis, melainkan dengan kemarahan seorang *optimizer* yang sistemnya sedang diganggu oleh variabel pasar yang tidak efisien.

"Tidak bisa diterima," gumamnya pada monitornya, yang menampilkan perbandingan harga tiket dari dua belas situs berbeda, semuanya menunjukkan angka yang membuatnya ingin me-render ulang anggaran bulanannya menjadi model 3D kesedihan. "Pasti ada cara yang lebih... terstruktur."

Di sinilah ide cemerlang (atau setidaknya, ide yang *terlihat* cemerlang di bawah pencahayaan redup kantor rumahannya pukul dua pagi) muncul. Jika ia bisa menggunakan algoritma untuk mengurangi jumlah poligon pada model 3D naga tanpa membuatnya terlihat seperti tumpukan batu bata, mengapa ia tidak bisa menggunakan logika serupa untuk mengurangi biaya perjalanan? Ia akan membuat algoritma optimasi rute sendiri. Bukan algoritma pencarian rute biasa yang membosankan itu, oh tidak. Ia akan memodifikasi algoritma *mesh simplification* favoritnya – yang biasanya digunakan untuk membuat aset game berjalan mulus di perangkat kentang – untuk menemukan jalur paling efisien secara finansial antara titik A (apartemennya yang sempit) dan titik B (Pantai Pasir Putih Perawan yang terlalu mahal). Ia menamainya: "RenderRute v1.0 Beta - Hemat Pangkal Kaya".

## RenderRute dan Logika Poligon Rendah

RenderRute bukanlah program yang ramah pengguna. Antarmukanya terdiri dari baris perintah dan visualisasi abstrak berupa titik-titik dan garis-garis yang merepresentasikan simpul-simpul biaya transportasi dan akomodasi. Budi memasukkan data: koordinat awal, koordinat tujuan, dan anggaran maksimal yang mendekati nol absolut.

Komputer berdengung. Algoritma mulai bekerja, menganalisis triliunan kemungkinan permutasi perjalanan. Ia tidak peduli pada kenyamanan, durasi, atau bahkan legalitas. Ia hanya peduli pada satu hal: meminimalkan 'bobot' setiap 'edge' dalam 'graf' perjalanan, di mana bobot adalah biaya dalam Rupiah.

Hasil pertama muncul setelah tiga jam komputasi intensif:
`RUTE_OPTIMAL_001: JALAN KAKI KE TERMINAL ANTAR KOTA (HEMAT RP 15.000) -> BUS EKONOMI NON-AC (18 JAM, TRANSIT 4X) -> NUMPANG TRUK SAYUR (NEGO LANGSUNG, ESTIMASI RP 50.000) -> JALAN KAKI MENYUSURI PIPA GAS NASIONAL (TERLARANG TAPI GRATIS) -> ...`

Budi mengernyit. "Agak... kasar," akunya. Tapi angka penghematannya signifikan. Ia mencoba lagi, menambahkan parameter "hindari aktivitas ilegal jika memungkinkan".

Hasil kedua:
`RUTE_OPTIMAL_002: GUNAKAN KUPON DISKON ROTI KADALUWARSA DARI MAJALAH 'INFO HEMAT' EDISI 1997 (MEMBUTUHKAN MESIN WAKTU ATAU GUDANG NENEK) UNTUK SARAPAN -> SEPEDA PINJAMAN (BAN KEMPES SEBELAH, HEMAT BIAYA ANGIN) -> MENYEBERANG SELAT DENGAN PERAHU NELAYAN PENCARI TERIPANG (BAYAR DENGAN MEMBANTU MEMILAH TERIPANG) -> ...`

"Hmm, mulai kreatif," pikir Budi, mengabaikan bagian mesin waktu sebagai *outlier* data yang bisa diabaikan. Ia merasa ada di jalur yang benar. Obsesinya pada optimasi membutakannya dari fakta bahwa RenderRute memperlakukan perjalanan seperti model 3D yang perlu disederhanakan: membuang semua detail 'tidak perlu' seperti kenyamanan, keselamatan, dan kewarasan.

## Interlude dengan Kecerdasan Buatan yang Tidak Cerdas

Untuk beberapa segmen perjalanan yang membutuhkan pemesanan formal (seperti tiket kapal feri kelas paling bawah yang biasanya diperuntukkan bagi unggas dan barang bawaan berbau menyengat), Budi terpaksa berinteraksi dengan layanan pelanggan virtual dari perusahaan travel super murah, "PaketHematMAX".

**Budi:** Halo, saya ingin memesan tiket feri termurah sesuai rekomendasi RenderRute, yaitu dek kargo bagian belakang, dekat ruang mesin.
**PaketHematMAX (AI):** Selamat datang di PaketHematMAX! Apakah Anda tertarik dengan paket liburan kami ke Bulan dengan diskon 99% (syarat & ketentuan berlaku, termasuk membawa oksigen sendiri)?
**Budi:** Tidak, saya hanya butuh tiket feri dek kargo.
**PaketHematMAX (AI):** Dek kargo kami saat ini sedang dioptimalkan untuk pengalaman perjalanan yang lebih... berkesan. Bagaimana dengan upgrade ke kabin kelas 'hampir tidak ada tikus' dengan sedikit tambahan biaya?
**Budi:** Berapa biaya dek kargo? RenderRute bilang Rp 23.547,-
**PaketHematMAX (AI):** RenderRute? Apakah itu model baru penyedot debu? Kami memiliki penawaran khusus untuk penyedot debu jika Anda memesan paket wisata 'Menyaksikan Matahari Terbit dari Puncak Gunung Sampah'.
**Budi:** (Menutup jendela chat dengan frustrasi)

## Petualangan Low-Poly Dimulai

Berbekal ransel berisi pakaian seminimal mungkin (karena berat adalah biaya tersembunyi), sekotak biskuit energi kedaluwarsa (ditemukan saat 'merender' tekstur gudang tua untuk klien), dan printout rute dari RenderRute setebal novel fantasi, Budi memulai perjalanannya.

Hari pertama melibatkan naik angkot yang rutenya menyerupai *UV map* yang buruk – berbelit-belit dan tumpang tindih tanpa alasan jelas. Hari kedua dihabiskan di atas truk pengangkut ayam potong, di mana ia belajar banyak tentang filosofi hidup dari sudut pandang unggas yang pasrah (spoiler: tidak terlalu optimis). Hari ketiga, sesuai instruksi RenderRute untuk "memanfaatkan gravitasi sebagai alat transportasi gratis", ia menemukan dirinya menggelinding menuruni lereng bukit berlumpur di dalam ban bekas yang ia temukan di dekat tempat pembuangan akhir.

"Ini... efisien," katanya pada dirinya sendiri, sambil mencoba mengeluarkan lumpur dari telinganya. Algoritma tidak pernah salah. Mungkin hanya interpretasinya yang perlu di-debug.

Salah satu instruksi paling aneh adalah: "Menyamar sebagai bagian dari instalasi seni 'Refleksi Konsumerisme' di pusat perbelanjaan kota transit untuk mendapatkan tumpangan gratis truk logistik galeri seni." Budi, dengan ragu, berdiri mematung selama tiga jam di antara manekin-manekin lain yang mengenakan pakaian diskon, memegang papan bertuliskan "Diskon 70%". Anehnya, itu berhasil. Sopir truk logistik, mengira ia bagian dari pameran keliling, dengan hati-hati memuatnya ke dalam truk bersama karya seni lainnya.

"Topologi sosial kadang tidak terduga," gumam Budi dari dalam peti kayu bertuliskan 'Mudah Pecah: Patung Eksistensial No. 3'.

## Tiba di Tujuan (Atau Semacamnya)

Setelah serangkaian manuver yang melibatkan rakit darurat dari botol plastik bekas, menumpang gerobak sapi pengangkut tebu, dan secara tidak sengaja memenangkan lomba lari karung tingkat desa (hadiahnya: seminggu pasokan singkong rebus), Budi akhirnya tiba di sebuah pantai.

Pasirnya... tidak seputih gambar promosi. Warnanya lebih ke arah abu-abu kecoklatan, seperti tekstur beton yang belum selesai di-render. Lautnya berombak ganas, lebih cocok untuk selancar ekstrem daripada berenang santai. Dan 'penginapan murah' yang direkomendasikan RenderRute ternyata adalah sebuah pondok nelayan tua yang separuh ambruk, dihuni oleh seekor kepiting pertapa yang tampak curiga.

Budi duduk di pasir abu-abu, menatap pondok reyot dan kepiting pemarah. Ia mengeluarkan ponselnya, membuka spreadsheet keuangannya. Total biaya perjalanan: Rp 97.350,- plus beberapa kilogram berat badan yang hilang dan kemungkinan besar martabatnya. Secara teknis, ini adalah kemenangan optimasi. Sukses besar.

Ia lalu membuka aplikasi grafis di ponselnya, mulai membuat model 3D kasar dari pondok dan kepiting itu. Ia memberi nama file itu: "Liburan_Render_Kasar_v0.1".

Apakah ia bahagia? Sulit dikatakan. Algoritma tidak memiliki variabel untuk 'kebahagiaan'. Tapi ia berhasil mencapai tujuannya dengan biaya minimal. Dan bagi Budi Santoso, sang *optimizer*, mungkin itulah satu-satunya metrik yang penting. Atau mungkin, hanya mungkin, ia mulai menyadari bahwa beberapa hal dalam hidup tidak seharusnya di-render dengan poligon serendah mungkin. Mungkin lain kali ia akan mencoba kelas ekonomi plus. Mungkin.

---
**Illustration:** "A comical scene where a man, Budi, looking utterly exhausted and covered in mud and chicken feathers, sits on a greyish beach next to a dilapidated shack occupied by a grumpy-looking hermit crab. He's intently focused on his phone, which displays a complex spreadsheet with tiny numbers and a crude 3D model of the shack. In the background, a ridiculously overloaded, low-poly styled local bus is trying to navigate a bumpy dirt road. The overall style is absurd and slightly surreal, reminiscent of low-polygon video game graphics from the 90s."