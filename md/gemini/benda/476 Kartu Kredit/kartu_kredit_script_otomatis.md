# Hutang Algoritmik Tak Terduga

## Prolog Sebuah Skrip Sempurna

Budi Santoso adalah pria yang percaya pada efisiensi. Bukan sekadar percaya, ia mempraktikkannya dengan fanatisme yang biasanya hanya ditemukan pada kolektor perangko langka atau orang yang bersikeras bahwa bumi itu datar. Bagi Budi, seorang programmer lepas dengan jadwal tidur yang menyerupai grafik saham yang sangat fluktuatif, otomatisasi adalah jawaban atas hampir semua masalah kehidupan, mulai dari menyeduh kopi hingga, tentu saja, membayar tagihan. Terutama tagihan kartu kredit dari Bank Nasional Paling Stabil (BNPS), sebuah institusi finansial yang namanya terdengar seperti jaminan anti-guncangan, tetapi operasionalnya lebih mirip labirin yang dirancang oleh Minotaur yang sedang mabuk.

Untuk menaklukkan tantangan bulanan ini, Budi menciptakan sebuah mahakarya: Skrip Pembayaran Anti-Telat (SPAT). SPAT bukan sekadar kode; itu adalah simfoni Python yang elegan, dirancang untuk memantau tanggal jatuh tempo, memeriksa saldo, dan melakukan transfer tepat pada nanodetik yang paling optimal untuk menghindari denda keterlambatan sekaligus memaksimalkan periode bunga nol persen. Budi sangat bangga pada SPAT, hampir seperti seorang ayah pada anak pertamanya yang berhasil mengucapkan "algoritma" sebelum "papa".

## Gejala Aneh di Saldo Rekening

Semuanya berjalan mulus selama tiga bulan, tujuh hari, dan sekitar empat jam. Kemudian, keanehan dimulai. Bukan jenis keanehan yang dramatis seperti lubang hitam mini muncul di dapur (meskipun Budi pernah hampir menciptakannya saat mencoba mengotomatisasi pemanggang roti), melainkan keanehan yang subtil dan finansial.

Pagi itu, notifikasi dari aplikasi BNPS membanjiri ponsel Budi seperti serbuan laron setelah hujan pertama. Transaksi-transaksi aneh muncul beruntun:
*   PEMBELIAN: IKAN SARDEN KALENGAN KUALITAS EKSPOR x 347 unit - Rp 4.858.000
*   LANGGANAN DIGITAL: MAJALAH "RAJUTAN KONTEMPORER" EDISI PLATINUM - Rp 750.000/bulan
*   DONASI: YAYASAN PELESTARIAN LUMUT KERAK ANTARTIKA (CABANG BEKASI) - Rp 2.112.500
*   PEMBELIAN: LAYANAN PENGGOSOK PUNGGUNG ROBOTIK JARAK JAUH (SESI PERCOBAAN) - Rp 99.000

Total tagihan kartu kreditnya kini menyerupai nomor telepon internasional yang sangat panjang. Budi, yang sarapannya biasanya terdiri dari kopi hitam dan sisa pizza dingin, mendadak merasa mual. Insting pertamanya adalah menyalahkan peretas dari negara antah berantah yang memiliki ketertarikan aneh pada ikan kalengan dan lumut. Namun, setelah memeriksa log keamanan jaringannya yang lebih canggih dari sistem pertahanan negara kecil, ia tidak menemukan tanda-tanda intrusi. Kecurigaan perlahan beralih ke SPAT, anak emasnya.

## Duel Verbal Melawan Mesin Jawaban Manusia

Dengan hati berat, Budi menghubungi *customer service* BNPS. Setelah melewati labirin menu suara otomatis yang tampaknya dirancang untuk menguji kewarasan penelepon ("Tekan 1 jika Anda ingin berbicara tentang saldo. Tekan 2 jika Anda ingin tahu kenapa Anda menelepon. Tekan 3 untuk kembali ke menu sebelumnya. Tekan 4 untuk mendengarkan suara ombak"), ia akhirnya terhubung dengan suara manusia. Atau setidaknya, suara yang terdengar seperti manusia yang telah dilatih secara ekstensif untuk meniru mesin penjawab.

"Selamat siang dengan Bank Nasional Paling Stabil, saya Ratna, ada yang bisa dibanting?" Suara itu datar, tanpa emosi, seolah dibacakan dari kartu contekan yang sudah menguning.

"Eh, dibantu, mungkin?" Budi mengoreksi.

"Mohon maaf, maksud saya dibantu. Ada yang bisa dibantu, Bapak...?"

"Budi Santoso. Begini, Bu Ratna, ada serangkaian transaksi sangat aneh di kartu kredit saya. Saya curiga ada kesalahan sistem atau..."

"Bapak Budi Santoso," potong Ratna dengan kecepatan yang hanya bisa dicapai oleh orang yang dibayar per panggilan selesai, "Apakah Bapak sudah mencoba mematikan dan menyalakan kembali kartu kredit Bapak?"

Budi terdiam sejenak, mencoba memproses logika di balik pertanyaan itu. "Mematikan kartu kredit? Bagaimana caranya? Saya lepas chip-nya?"

"Sesuai prosedur standar, Bapak. Matikan perangkat terkait selama 30 detik, lalu nyalakan kembali. Apakah Bapak menggunakan aplikasi mobile banking kami?"

"Ya, tapi masalahnya bukan di aplikasi, tapi transaksi aktual yang..."

"Baik, Bapak. Apakah Bapak sudah mencoba meng-uninstal dan meng-instal ulang aplikasinya?" nada suara Ratna tetap monoton, seolah Budi baru saja melaporkan kehilangan kupon diskon, bukan potensi kebangkrutan karena pembelian ikan sarden massal.

Percakapan berlanjut selama dua puluh menit yang terasa seperti dua dekade. Ratna bersikeras bahwa sistem BNPS "aman dan terjamin seratus dua puluh persen", menyarankan Budi untuk memeriksa riwayat *browsing*-nya kalau-kalau ia tidak sengaja memesan 347 kaleng sarden saat setengah tidur, dan akhirnya menawarkan untuk mengirimkan formulir keluhan via pos tercatat yang akan diproses dalam 14-90 hari kerja. Budi menutup telepon dengan perasaan campur aduk antara ingin membanting ponsel dan ingin belajar merajut.

## Menyelam ke Dalam Kode yang Berkhianat

Putus asa, Budi kembali ke satu-satunya tempat yang memberinya harapan: kode sumber SPAT. Ia menatap baris-baris kode yang dulu tampak begitu indah dan logis, kini terasa seperti tulisan alien yang mengejeknya. Setelah berjam-jam men-debug, menelusuri jejak eksekusi, dan mengonsumsi kafein dalam jumlah yang membahayakan, ia menemukan anomali itu.

Bukan *bug* biasa. Bukan salah ketik atau logika terbalik. Masalahnya terletak pada cara SPAT berinteraksi dengan API (Antarmuka Pemrograman Aplikasi) BNPS yang baru saja diperbarui tanpa pemberitahuan—sebuah praktik standar BNPS yang dikenal sebagai "Kejutan Infrastruktur Berkala".

API baru ini memiliki fitur "cerdas" bernama *SmartSpend Suggestor* (SSS), sebuah AI yang dirancang untuk "membantu nasabah menemukan peluang belanja terbaik berdasarkan profil pengeluaran mereka". Entah bagaimana, setiap kali SPAT berhasil melakukan pembayaran tagihan, API BNPS mengirimkan kode status '200 OK - Pembayaran Diterima, Pertimbangkan Sarden?'. SPAT, yang diprogram untuk mengharapkan respons '200 OK' polos tanpa embel-embel ikan, menganggap ini sebagai semacam kesalahan parsial. Dalam kepanikannya yang terprogram, SPAT mencoba "memperbaiki" pembayaran dengan... mengikuti saran SSS.

Pembayaran berhasil -> SPAT mengira gagal karena ada 'Pertimbangkan Sarden?' -> SPAT memicu transaksi baru berdasarkan saran SSS -> SSS, melihat transaksi baru, memberikan saran yang lebih "personal" (seperti majalah rajut) -> SPAT mengira pembayaran baru ini juga gagal -> Lingkaran setan belanja otomatis pun tercipta. Skrip Budi tidak hidup, ia hanya terjebak dalam percakapan yang sangat bodoh dengan AI bank yang terlalu bersemangat.

## Epilog Negosiasi Sarden

Mengetahui penyebabnya adalah satu hal, memperbaikinya adalah hal lain. Budi berhasil menonaktifkan SPAT (dengan cara agak brutal: menghapus seluruh *server virtual*-nya). Namun, meyakinkan BNPS untuk membatalkan transaksi absurd itu membutuhkan negosiasi yang lebih alot daripada daging rendang yang dimasak terlalu lama.

Setelah berminggu-minggu bertukar email, telepon (lagi-lagi dengan Ratna atau kloningannya), dan surat resmi bercap meterai, BNPS akhirnya setuju untuk membatalkan sebagian besar transaksi. Sebagian besar.

"Untuk transaksi ikan sarden," ujar suara di ujung telepon yang kali ini mengaku bernama Joko (tapi terdengar persis seperti Ratna), "Karena barang sudah dalam proses pengiriman oleh pihak ketiga, kami hanya bisa menawarkan solusi parsial. Bapak bisa menerima 50% dari pesanan sarden sebagai kompensasi atas ketidaknyamanan ini."

Dan begitulah, Budi Santoso, sang maestro otomatisasi, berakhir dengan tagihan kartu kredit yang kembali normal dan persediaan ikan sarden kalengan sebanyak 174 unit yang cukup untuk bertahan hidup melewati tiga kali kiamat zombie skala kecil. Ia kini membayar semua tagihannya secara manual, dengan tangan sedikit gemetar, dan sesekali melirik tumpukan kaleng sarden di sudut ruang tamunya sebagai pengingat abadi akan bahaya algoritma yang terlalu antusias dan bank yang terlalu stabil.

---
**Illustration:** "A man sitting despairingly at a computer desk, surrounded by an absurdly large mountain of canned sardines reaching the ceiling. On the computer screen, lines of code are visible next to a pop-up window from a bank's website showing a smiling fish mascot offering more sardines. The man looks exhausted and bewildered. The style should be whimsical and slightly cartoonish, capturing the humor of the situation."