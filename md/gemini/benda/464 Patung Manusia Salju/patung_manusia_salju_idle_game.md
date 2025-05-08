# Operasi Nol Derajat

## Algoritma Pembekuan yang Meresahkan

Barnaby Button adalah seorang pria yang hidupnya diatur oleh dua hal: kafein murah dan keyakinan teguh bahwa jika suatu masalah tidak bisa diselesaikan dengan *copy-paste* kode dari proyek lama, masalah itu mungkin tidak layak diselesaikan. Suatu Selasa pagi yang muram, didorong oleh tenggat waktu yang diciptakannya sendiri dan secangkir kopi instan ketiga yang rasanya seperti keputusasaan cair, Barnaby meluncurkan mahakarya terbarunya ke dunia maya: "Benteng Beku Baron," sebuah *idle game* di mana pemain secara pasif membangun kerajaan manusia salju.

Konsepnya sederhana, bahkan cenderung membosankan: klik untuk membuat manusia salju, beli peningkatan agar manusia salju muncul lebih cepat, beli topi dan syal virtual dengan mata uang dalam game yang disebut "Serpihan Salju." Barnaby, dalam kejeniusannya yang dipicu kafein, telah "meminjam" sebagian besar kode *rendering* cuaca dari proyek simulasi iklim global yang ditinggalkannya setahun lalu – proyek yang ditinggalkan karena secara konsisten memprediksi hujan katak beku di Sahara setiap hari Kamis ketiga bulan ganjil. "Ini hanya grafis," gumamnya pada layar yang berkedip-kedip, "Apa ruginya?"

Rupanya, ruginya cukup signifikan.

## Fenomena Patung Putih Misterius

Hari pertama peluncuran "Benteng Beku Baron" berjalan lancar, setidaknya dalam arti tidak ada server yang meledak. Beberapa ribu unduhan terjadi, sebagian besar didorong oleh ikon aplikasi yang menampilkan manusia salju mengenakan kacamata hitam dan menyeringai – sebuah detail yang Barnaby tambahkan pada pukul 3 pagi dan tidak ingat mengapa.

Keanehan dimulai pada hari kedua. Nyonya Higgins, tetangga sebelah Barnaby yang menghabiskan sebagian besar waktunya mengamati dunia melalui celah tirai dapurnya, menelepon dengan nada panik.

"Barnaby? Ada... benda putih di halaman saya," lapornya, suaranya bergetar. "Bentuknya seperti... yah, seperti manusia salju. Tapi ini bulan Agustus, Barnaby! Dan dia punya wortel untuk hidung! Siapa yang menaruh wortel di halaman saya?"

Barnaby, yang sedang sibuk mencoba mencari tahu mengapa *upgrade* "Tombol Beku Otomatis" menyebabkan *lag* server setiap kali pemain mencapai seribu manusia salju, hanya bergumam, "Mungkin tupai yang ambisius, Nyonya Higgins," lalu menutup telepon.

Namun, laporan serupa mulai berdatangan. Sebuah manusia salju muncul di tengah air mancur balai kota. Satu lagi ditemukan bertengger dengan anggun di atas mesin fotokopi di kantor pajak daerah. Yang paling mengganggu adalah manusia salju yang muncul entah dari mana di dalam lemari pendingin supermarket lokal, lengkap dengan senyum kancing dan syal rajutan (yang tidak dijual di toko itu).

Semua manusia salju itu identik: tinggi persis satu meter, proporsi sempurna, wortel hidung yang seragam, dan ekspresi kosong yang sama, seolah-olah mereka baru saja menyadari absurditas keberadaan mereka di tengah musim panas.

## Debugging Realitas

Barnaby awalnya mengabaikan berita itu sebagai serangkaian lelucon rumit atau fenomena histeria massal yang dipicu oleh cuaca panas. Namun, ketika seorang pemain "Benteng Beku Baron" memposting tangkapan layar di forum game dengan judul "LOL, game ini membuat manusia salju sungguhan muncul di bak mandi saya!", Barnaby mulai curiga.

Dia membuka kode sumber game-nya, menelusuri ribuan baris kode yang sebagian besar dia salin dari forum pemrograman obskur dan proyek-proyek gagalnya sendiri. Di sana, terkubur di bawah logika *upgrade* topi dan algoritma perolehan Serpihan Salju, dia menemukan bagian kode cuaca yang dia pikir hanya bertanggung jawab untuk efek visual salju turun di layar. Ternyata, karena kesalahan pengetikan yang fatal (dia mengetik `RealWorld.SpawnSnowman()` alih-alih `VirtualWorld.SpawnSnowmanEffect()`), setiap kali server game mencatat pembuatan manusia salju virtual ke-sejuta, sebuah *subroutine* tersembunyi yang terhubung ke... yah, dia tidak yakin terhubung ke mana... secara aktif mencoba memanipulasi kondisi atmosfer lokal mini untuk membentuk struktur kristal es padat dalam bentuk antropomorfik.

"Oh, tidak," bisik Barnaby pada monitornya. "Ini bukan *bug*. Ini... *feature* yang tidak terdokumentasi dengan konsekuensi dunia nyata yang sangat tidak nyaman."

Kode simulasi iklim yang gagal itu, ternyata, tidak sepenuhnya gagal. Itu hanya bekerja pada skala yang sangat, sangat kecil dan spesifik, dipicu oleh kondisi yang sangat arbitrer dalam *idle game* manusia salju.

## Komite Penanganan Anomali Beku

Sementara Barnaby panik mencoba menulis *patch* darurat ("Patch 1.0.1: Memperbaiki bug di mana game secara tidak sengaja menyebabkan manifestasi fisik objek beku di lokasi dunia nyata yang tidak terduga"), pemerintah kota membentuk Komite Darurat Penanganan Anomali Beku (KDPAB).

Pertemuan pertama KDPAB adalah sebuah mahakarya birokrasi yang membingungkan. Ketua komite, Tuan Wibisono, seorang pria yang tampaknya percaya bahwa semua masalah dapat diselesaikan dengan formulir yang tepat dan rapat yang cukup panjang, membuka pertemuan dengan pidato selama dua puluh menit tentang pentingnya prosedur standar dalam menghadapi fenomena yang tidak standar.

"Pertama," katanya sambil mengetuk-ngetuk tumpukan kertas, "kita perlu mengklasifikasikan entitas-entitas ini. Apakah mereka properti kota? Benda hilang? Limbah beku? Atau, seperti yang disarankan oleh Departemen Pariwisata, instalasi seni gerilya?"

Seorang anggota komite dari Departemen Sanitasi menyela, "Yang penting, apakah kita perlu menyediakan tempat sampah khusus untuk mereka? Dan apakah wortelnya bisa didaur ulang?"

Perdebatan sengit terjadi mengenai apakah manusia salju itu memiliki hak hukum, apakah mereka merupakan ancaman bagi keselamatan publik (seseorang khawatir mereka bisa mencair dan menyebabkan lantai licin), dan apakah pajak properti harus dikenakan pada mereka.

## Solusi Sementara yang Tidak Memuaskan

Barnaby akhirnya berhasil mengunggah *patch* tersebut. Kemunculan manusia salju baru tiba-tiba berhenti. Namun, masalah manusia salju yang sudah ada tetap ada. Mereka tidak mencair secepat yang diharapkan di musim panas, tampaknya berkat anomali termodinamika sisa dari kode yang rusak.

KDPAB, setelah tiga pertemuan lagi dan menghabiskan anggaran teh dan biskuit selama setahun, akhirnya memutuskan solusi: manusia salju yang ada akan secara resmi diklasifikasikan sebagai "Elemen Lanskap Sementara yang Tidak Dijelaskan" dan dibiarkan di tempatnya sampai alam memutuskan untuk mengambil jalannya. Sebuah plakat kecil dipasang di dekat setiap manusia salju, bertuliskan: "Objek ini sedang dalam penyelidikan. Mohon untuk tidak memberi makan atau mencoba berkomunikasi."

Barnaby, lega namun sedikit trauma, memutuskan untuk beralih profesi. Dia mendengar ada lowongan di pabrik biskuit lokal. Setidaknya di sana, satu-satunya hal yang dia khawatirkan akan muncul secara tak terduga adalah rasa jahe ekstra dalam adonan. Dia menghapus "Benteng Beku Baron" dari semua toko aplikasi, berharap dunia akan melupakan kontribusinya yang dingin dan membingungkan pada lanskap perkotaan. Namun, kadang-kadang, ketika melewati air mancur balai kota, dia bersumpah melihat manusia salju itu sedikit mengedipkan mata kancingnya. Tapi itu mungkin hanya efek sisa kafein murah. Mungkin.

---
**Illustration:** "A perfectly formed snowman wearing sunglasses sitting nonchalantly inside a supermarket freezer aisle display case, surrounded by frozen pizzas and ice cream tubs. Beside it, a small official sign reads: 'Object under investigation. Do not feed.' A bewildered shopper stares at it."