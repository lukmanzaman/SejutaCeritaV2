# Operasi Pembersihan Skala Industri

## Kode Yang Terlalu Bersemangat

Baskoro bukan tipe orang yang suka repot. Jika ada cara untuk mengotomatiskan tugas remeh-temeh dalam hidup, dia akan melakukannya, bahkan jika waktu yang dibutuhkan untuk menulis kode otomatisasinya sepuluh kali lebih lama daripada melakukan tugas itu secara manual selama setahun penuh. Prinsipnya sederhana: efisiensi jangka panjang. Atau, lebih tepatnya, kemalasan jangka panjang yang terstruktur.

Proyek terbarunya adalah sebuah skrip Python sederhana yang brilian. Tujuannya? Memastikan dia tidak pernah kehabisan sabun cair favoritnya, "Aroma Senja di Pantai Kuta" (yang ironisnya tidak pernah dia cium di Kuta sungguhan, tapi deskripsi di botolnya terdengar menenangkan). Skrip itu terhubung ke sensor berat improvisasi di bawah botol sabun di kamar mandinya. Ketika beratnya turun di bawah ambang batas tertentu (sekitar 15% isi tersisa, plus minus margin kesalahan akibat uap air dan getaran lantai), skrip itu akan secara otomatis memesan sebotol baru dari toko online langganannya. Cerdas? Tentu saja. Berlebihan? Mungkin. Tapi yang penting, otomatis.

"Lihat ini, dunia!" gumam Baskoro pada layar laptopnya yang berpendar redup di apartemennya yang lebih mirip gudang komponen komputer daripada tempat tinggal manusia. "Inilah puncak peradaban! Aku tidak perlu lagi mengingat kapan harus beli sabun!" Dia menekan 'Run'. Skrip itu berjalan mulus, tanpa error. Sebuah email konfirmasi pesanan masuk beberapa menit kemudian. Baskoro tersenyum puas, merasa seperti dewa kecil pengatur logistik kebersihan pribadi.

## Anomali Aroma Senja

Keesokan harinya, sebotol "Aroma Senja di Pantai Kuta" tiba diantar oleh kurir bernama Pak Teguh, seorang pria paruh baya dengan ekspresi wajah yang menyiratkan bahwa dia sudah melihat terlalu banyak hal aneh dalam hidupnya. Baskoro menerima paket itu dengan anggukan puas. Sistemnya bekerja.

Namun, keesokan harinya, Pak Teguh datang lagi, membawa botol yang sama.
"Lagi, Mas?" tanya Pak Teguh, alisnya sedikit terangkat.
"Oh, mungkin ada promo beli satu gratis satu?" jawab Baskoro, sedikit bingung tapi tidak terlalu ambil pusing. Gratisan adalah gratisan.

Hari ketiga, Pak Teguh datang lagi. Kali ini dia membawa sebuah kardus kecil berisi enam botol "Aroma Senja di Pantai Kuta". Ekspresi wajahnya mulai berubah dari lelah menjadi curiga.
"Mas Baskoro ini... buka spa atau gimana?" tanyanya, menyerahkan kardus itu dengan hati-hati.
"Eh? Nggak, Pak. Mungkin... mungkin sistem mereka lagi error?" Baskoro mulai merasa ada yang tidak beres, tapi egonya sebagai programmer menolak kemungkinan bahwa kode ciptaannya yang salah. Pasti kesalahan toko online-nya. Ya, pasti itu.

Hari keempat, Pak Teguh tidak datang sendiri. Dia datang bersama rekannya, mendorong troli berisi lima kardus besar. Total tiga puluh botol "Aroma Senja di Pantai Kuta". Wajah Pak Teguh kini memancarkan aura keputusasaan yang mendalam. Rekannya hanya menggelengkan kepala.
"Mas," kata Pak Teguh dengan suara serak, "Ini alamatnya benar, kan? Apartemen Cendrawasih, lantai 7, nomor 703? Atas nama Baskoro?"
"I... iya, Pak. Benar," gagap Baskoro, matanya terpaku pada lautan botol berwarna biru senja itu. Apartemennya yang sudah sempit kini mulai terasa seperti gudang pabrik sabun. Bau harum kimiawi yang seharusnya menenangkan kini terasa menyesakkan.

## Logika Yang Licin

Kepanikan mulai merayapi Baskoro. Dia menumpuk kardus-kardus itu di setiap sudut yang memungkinkan. Di bawah meja, di atas lemari, bahkan beberapa kardus terpaksa diletakkan di balkon mungilnya, menciptakan monumen biru berkilauan yang mungkin bisa dilihat dari satelit (jika satelit itu kebetulan sedang mencari penimbun sabun cair).

Tetangganya, Bu Wati, seorang wanita paruh baya yang hobi menyiram tanaman di balkon sebelah, mulai mengeluh. "Mas Baskoro," katanya suatu sore, "Apartemen saya kok sekarang baunya kayak pantai ya? Tapi bukan pantai yang enak, lebih kayak... tsunami parfum?"

Baskoro hanya bisa tersenyum kecut. Dia mencoba menghubungi layanan pelanggan toko online, tapi hanya disambut musik tunggu yang monoton dan janji bahwa "keluhan Anda sangat penting bagi kami". Dia mulai curiga, sangat curiga, pada skrip kecilnya yang brilian itu.

Dengan enggan, dia membuka kembali file `sabun_otomatis.py`. Dia menelusuri baris-baris kodenya, mencari kemungkinan bug. Awalnya semua tampak normal. Logika sensor berat, koneksi API ke toko online, perintah pemesanan... semuanya terlihat benar.

Lalu matanya menangkap sesuatu. Sebuah blok `try-except` yang dia tambahkan untuk menangani potensi `requests.exceptions.Timeout`. Jika permintaan ke server toko online memakan waktu terlalu lama dan *timeout*, skrip itu dirancang untuk... oh tidak.

Dia tidak hanya mencatat error itu. Dia, dalam kebijaksanaannya yang tak terbatas saat menulis kode itu larut malam sambil menahan kantuk, telah menambahkan perintah untuk *mengirim ulang permintaan pesanan* di dalam blok `except Timeout`. Logikanya saat itu adalah, "Jika gagal karena timeout, coba lagi saja."

Masalahnya, koneksi internet di apartemennya terkenal tidak stabil, sering putus-nyambung seperti hubungan remaja labil. Setiap kali koneksi internetnya goyah *tepat* saat skrip mengirim permintaan pesanan, server toko online sebenarnya *sudah* menerima pesanan itu, tetapi respons konfirmasinya tidak sampai kembali ke skrip Baskoro sebelum *timeout*. Skripnya, dengan bodohnya menganggap pesanan gagal, langsung mengirim permintaan *baru*. Jika internetnya sedang sangat buruk, ini bisa terjadi beberapa kali dalam satu menit.

Dia tidak sengaja menciptakan generator pesanan sabun otomatis tak terbatas yang dipicu oleh koneksi internet yang buruk.

## Banjir Busa Metaforis

Pada hari kelima, sebuah truk kecil berhenti di depan gedung apartemen. Pak Teguh turun dari kursi penumpang, wajahnya pucat pasi. Sopir truk membuka pintu belakang, memperlihatkan palet-palet yang menjulang tinggi, semuanya berisi botol-botol "Aroma Senja di Pantai Kuta". Jumlahnya ratusan, mungkin ribuan.

Pak Teguh berjalan lunglai ke arah lobi, memegang selembar surat. Bukan tagihan, tapi surat pengunduran diri yang tampaknya ditulis di atas kertas tisu dengan tulisan tangan gemetar.

Baskoro, yang mengintip dari jendela, merasakan dingin menjalari tulang punggungnya. Dia bergegas kembali ke laptopnya, jarinya gemetar saat mengetik perintah untuk menghentikan skrip terkutuk itu. `Ctrl+C`. Proses dihentikan. Keheningan digital yang tiba-tiba terasa begitu melegakan sekaligus menakutkan.

Dia kini duduk di tengah lautan botol biru. Persediaan "Aroma Senja di Pantai Kuta" miliknya mungkin cukup untuk membersihkan seluruh kota, atau setidaknya membuat seluruh penghuni apartemen mencium bau pantai sintetis selama dekade berikutnya. Dia menatap satu botol di tangannya. Aromanya tidak lagi terasa menenangkan, melainkan seperti bau malapetaka logistik skala kecil.

Mungkin, pikir Baskoro, sudah saatnya dia mencoba sabun batangan. Yang tidak memerlukan Python untuk membelinya.

---
**Illustration:** "A comically small apartment overflowing ridiculously with hundreds of identical blue shower gel bottles, stacked precariously high, reaching the ceiling. The apartment owner, a nerdy-looking man, sits defeated on a tiny clear spot on the floor amidst the bottles, staring blankly at his laptop screen displaying lines of code. Outside the window, a delivery truck driver looks utterly exasperated, leaning against his truck which is also full of the same blue bottles."