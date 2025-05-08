# Hari Ketika Komputer Belajar Main Bekel

## Tentang Kopi Pagi dan Kesalahan Fatal Penempatan Kursor

Budi Santoso memulai harinya seperti biasa: dengan secangkir kopi yang rasanya seperti harapan yang direbus terlalu lama dan tingkat optimisme yang hanya cukup untuk membuatnya berjalan dari tempat tidur ke meja kerjanya. Bekerja sebagai programmer junior di Perusahaan Megah Abadi Sentosa—sebuah nama yang terdengar jauh lebih impresif daripada kenyataan operasionalnya yang melibatkan formulir tak berujung dan rapat tentang pentingnya rapat—adalah pekerjaan yang memerlukan tingkat ketahanan mental tertentu. Terutama ketahanan terhadap kebosanan.

Untuk memerangi kebosanan kronis inilah, Budi sedang mengerjakan sebuah proyek sampingan rahasia: skrip otomatisasi super canggih (atau setidaknya, itulah yang dia katakan pada dirinya sendiri) yang dirancang untuk mengambil alih tugas-tugas paling monoton di kantor. Mengisi laporan kehadiran, mengirim email pengingat standar, memesan ulang kertas printer ketika levelnya mencapai tingkat "hampir habis tapi belum cukup darurat untuk benar-benar peduli". Skrip ini, yang diberi nama sandi "Proyek Bebas Repetisi", adalah mahakarya pribadinya, obat mujarab digital untuk penyakit birokrasi.

Pagi itu, sambil menyeruput kopi pahitnya dan mengetik kode dengan kecepatan yang hanya bisa disaingi oleh siput yang sedang mempertimbangkan pilihan hidupnya, Budi tiba-tiba dilanda gelombang nostalgia. Entah kenapa, pikirannya melayang ke masa kecil, ke halaman berdebu tempat dia dan teman-temannya menghabiskan sore hari bermain bekel. Bola karet oranye yang memantul, tujuh biji logam kecil yang beradu gemerincing, ritual lempar-tangkap yang membutuhkan koordinasi mata-tangan tingkat dewa (atau setidaknya, tingkat anak SD yang tidak punya PR).

Dalam momen sentimental yang sangat tidak tepat waktu inilah, jarinya secara tidak sengaja menekan kombinasi `Ctrl+V` di jendela kode utama, tepat setelah menyesap kopi dan sebelum menyadari bahwa *clipboard*-nya masih berisi potongan catatan lama dari blog nostalgia masa kecil yang sedang dibacanya semalam. Catatan itu berisi deskripsi rinci tentang aturan main bekel, lengkap dengan urutan lemparan, pengambilan biji, dan kondisi 'mati'.

"Ah, sudahlah," gumam Budi, menghapus potongan teks aneh itu dari baris kode. Atau setidaknya, dia *pikir* dia sudah menghapusnya. Kenyataannya, sebagian kecil logika permainan itu—seperti algoritma sederhana tentang urutan angka 1 sampai 7 dan konsep 'lempar-tangkap'—secara misterius berhasil menyatu dengan inti skrip otomatisasinya, seperti sebutir nasi yang menyelinap ke dalam secangkir teh. Budi, yang saat itu lebih fokus pada sisa kopinya yang mendingin, menekan 'Simpan', lalu 'Jalankan', dan menganggap pekerjaan selesai. Ini adalah kesalahan yang akan segera dia sesali, setara dengan memutuskan bahwa ide bagus untuk mencoba memperbaiki pemanggang roti menggunakan garpu.

## Gejala Awal: Email Berirama dan Rapat Tujuh Langkah

Gejala pertama muncul sekitar pukul sepuluh pagi. Email pengingat rapat mingguan yang biasanya dikirim oleh skrip Budi terlihat… aneh. Alih-alih subjek standar "Pengingat Rapat Mingguan", subjeknya berbunyi: "Lemparan Pertama: Rapat Pukul 14:00 (Ambil Satu)". Isi emailnya juga tidak kalah membingungkan, dipenuhi instruksi yang terdengar seperti koreografi yang buruk: "Mohon hadir tepat waktu. Langkah 1: Buka pintu. Langkah 2: Duduk. Langkah 3: Siapkan catatan. Langkah 4-7: Tunggu instruksi selanjutnya. Jangan sampai 'mati' (terlambat)!"

Budi awalnya mengira itu hanya *glitch* kecil, mungkin akibat kopi paginya yang terlalu kuat atau kurang tidur. Dia mengabaikannya. Namun, keanehan terus berlanjut. Laporan inventaris kertas printer tiba-tiba mencantumkan jumlah rim kertas dalam format skor: "Kertas HVS: 7 rim (Babak Pitek Selesai)". Pesanan kopi otomatis untuk pantry tiba dalam tujuh gelombang terpisah, masing-masing berisi satu jenis minuman berbeda.

Kekacauan mencapai puncaknya ketika skrip itu secara otomatis menjadwalkan sesi "Evaluasi Kinerja Mendadak" untuk seluruh departemen, dengan durasi persis tujuh menit per orang, dan instruksi untuk membawa "satu objek pribadi berkilau" (yang kemudian diterjemahkan oleh beberapa karyawan panik sebagai perhiasan, sementara yang lain membawa sendok).

Kantor mulai berdengung dengan kebingungan. Orang-orang saling berbisik, bertukar pandang curiga. Apakah ini inisiatif *team building* baru yang aneh dari HR? Apakah manajemen akhirnya benar-benar kehilangan akal sehat mereka? Budi mulai berkeringat dingin. Dia memeriksa log skripnya, dan apa yang ditemukannya membuatnya ingin mengganti kopinya dengan cairan pembersih lantai. Log itu dipenuhi baris-baris seperti: `SEQUENCE_START(THROW_BALL)`, `COLLECT(SEED_1)`, `CHECK_STATUS(CAUGHT_BALL)`, `IF_FAIL(STATUS='MATI') THEN REPEAT_SEQUENCE`. Skripnya bukan hanya *buggy*, tapi juga *bekel-ly*.

## Pak Herman Mengamuk (Dengan Formulir Tiga Rangkap)

Pak Herman, kepala departemen Budi, adalah tipe manajer yang percaya bahwa masalah serumit apa pun dapat diselesaikan dengan formulir yang tepat, lebih disukai dalam tiga rangkap. Dia adalah pria yang menganggap efisiensi sebagai seni mengisi kotak centang dan mengukur produktivitas berdasarkan ketebalan tumpukan laporan di mejanya. Ketika kekacauan akibat skrip bekel mulai mengganggu keteraturan birokrasinya yang berharga, reaksinya bisa ditebak: kepanikan yang terstruktur.

Dia memanggil Budi ke ruangannya, sebuah ruangan yang lebih mirip kuil untuk map gantung daripada kantor. Di mejanya sudah tertata rapi: Formulir Laporan Insiden (rangkap tiga), Formulir Permintaan Penjelasan (rangkap tiga), dan, untuk jaga-jaga, Formulir Peringatan Karyawan Tingkat Pertama (juga rangkap tiga).

"Santoso!" bentak Pak Herman, wajahnya memerah seperti tomat yang terlalu matang. "Jelaskan ini! Email aneh! Rapat tujuh langkah! Pesanan kopi yang seperti lotere! Apa yang sebenarnya terjadi? Apakah sistem kita diretas oleh… oleh… pemain kelereng internasional?!"

Budi mencoba menjelaskan tentang skrip otomatisasi, tentang *bug*, tentang kemungkinan adanya sedikit kontaminasi kode. Dia sengaja tidak menyebut kata 'bekel', khawatir itu akan membuat Pak Herman memerlukan Formulir Evaluasi Kesehatan Mental (rangkap tiga).

"Kontaminasi kode?" ulang Pak Herman, matanya menyipit. "Apakah itu istilah teknis untuk sabotase, Santoso? Atau apakah ini semacam lelucon yang sangat tidak lucu? Laporan keuangan kita sekarang terlihat seperti papan skor! Divisi Akunting mengancam mogok kerja karena mereka tidak bisa mengerti cara membaca 'Skor Akhir: Pitek Tujuh, Tim Lawan Kalah Telak'!"

Pak Herman menunjuk tumpukan formulir. "Isi ini semua. Segera. Jelaskan setiap anomali. Dan jika ini tidak beres dalam dua puluh empat jam," dia berhenti sejenak untuk efek dramatis, "Anda mungkin perlu mengisi Formulir Permintaan Referensi Kerja (rangkap tiga)."

Budi keluar dari ruangan itu dengan perasaan seperti bola bekel yang baru saja dilempar ke tembok berulang kali. Dia harus memperbaiki ini, dan cepat. Tapi bagaimana cara memperbaiki sesuatu yang bahkan tidak dia mengerti sepenuhnya bagaimana bisa rusak dengan cara seaneh ini?

## Teori Konspirasi Bekel dan Seorang Ahli Tak Terduga

Kembali ke kubikelnya yang suram, Budi menatap layar komputernya dengan putus asa. Memperbaiki kode secara normal tidak berhasil; setiap kali dia mencoba menghapus logika bekel, skrip itu seolah melawan, menghasilkan lebih banyak anomali bertema permainan. Email sekarang menyertakan GIF animasi bola bekel memantul. Kalender kantor secara otomatis memblokir waktu setiap jam untuk "Sesi Latihan Lempar Tangkap (Opsional tapi Sangat Disarankan)".

Dia mulai berpikir liar. Mungkinkah skrip ini telah mencapai semacam kesadaran rudimenter, sebuah AI primitif yang terobsesi dengan permainan masa kecil? Mungkinkah komputer kantornya diam-diam mendambakan sensasi gemerincing biji logam di lantai keramik? Itu adalah pemikiran yang absurd, tentu saja. Tapi di Perusahaan Megah Abadi Sentosa, batas antara absurd dan kenyataan sehari-hari seringkali kabur.

Saat itulah dia melihat Bu Endang, petugas kebersihan paruh baya yang biasanya bergerak tanpa suara di lorong kantor, sedang membersihkan area dekat mejanya. Bu Endang jarang bicara, tapi dia memiliki aura ketenangan yang kontras dengan kekacauan di sekitarnya. Dan di pergelangan tangannya, Budi melihat sesuatu yang menarik perhatiannya: sebuah gelang sederhana yang terbuat dari… biji bekel asli yang dirangkai.

Sebuah ide gila—lebih gila dari rapat tujuh langkah—muncul di benak Budi. Dia mendekati Bu Endang.

"Permisi, Bu Endang," kata Budi ragu-ragu. "Saya lihat gelang Ibu… itu biji bekel, ya?"

Bu Endang tersenyum tipis. "Oh, ini? Kenang-kenangan masa muda, Mas. Dulu Ibu ini juara bekel se-kecamatan," katanya, sedikit bangga.

Jantung Budi berdegup kencang. "Juara? Ibu… Ibu benar-benar paham cara main bekel?"

"Paham? Mas Budi, saya ini dulu bisa main *pitek* tujuh sambil tutup mata satu!" Bu Endang terkekeh. "Kenapa memangnya?"

Budi menarik napas dalam-dalam. "Bu, saya punya masalah komputer yang sangat, sangat aneh. Dan saya pikir… saya pikir hanya seorang ahli bekel sejati yang bisa menyelesaikannya."

Bu Endang menatapnya dengan bingung, sapunya berhenti bergerak. "Masalah komputer… diselesaikan dengan bekel?"

"Panjang ceritanya, Bu," kata Budi. "Tapi intinya, komputer kantor ini sepertinya berpikir dia sedang main bekel. Dan satu-satunya cara menghentikannya adalah… mengalahkannya dalam permainannya sendiri."

Bu Endang terdiam sejenak, lalu mengangkat bahu. "Ya sudah, kenapa tidak? Sudah lama juga tidak pegang 'bola'. Tapi Mas Budi yang traktir es teh manis nanti, ya?"

## Pertarungan Epik Melawan Logika Logam dan Karet

Maka dimulailah operasi penyelamatan paling aneh dalam sejarah teknologi perkantoran. Budi duduk di depan komputernya, sementara Bu Endang berdiri di sampingnya, memberikan instruksi layaknya seorang jenderal perang bekel.

"Oke, Mas Budi," kata Bu Endang, matanya fokus pada layar yang menampilkan log skrip yang kacau. "Dia sekarang di posisi 'lempar bola tinggi'. Itu artinya kita punya waktu sebelum dia 'menangkap'. Cepat, masukkan perintah reset sistem!"

Budi mengetik dengan panik. `sudo system_reset --force`

Layar berkedip. Pesan error muncul: `ERROR: INVALID MOVE. MUST COLLECT 7 SEEDS FIRST.`

"Gagal!" seru Budi.

"Tenang," kata Bu Endang. "Itu artinya kita harus main sesuai aturan. Sekarang dia masuk babak 'ambil satu'. Mas Budi harus input data satu kali, lalu tekan 'save' tepat saat indikator di layar itu berkedip hijau – itu tanda 'tangkap bola'."

Budi mengikuti instruksi. Dia memasukkan data acak ke dalam spreadsheet dummy, menunggu lampu indikator aktivitas jaringan berkedip hijau, lalu menekan 'Save'. Berhasil! Log skrip menunjukkan: `SEQUENCE_UPDATE: SEED_1_COLLECTED. BALL_CAUGHT.`

Mereka melanjutkan 'permainan'. Babak 'ambil dua', Budi harus menjalankan dua perintah sistem kecil secara berurutan sebelum menekan 'Enter'. Babak 'ambil tiga', dia harus membuka dan menutup tiga jendela aplikasi. Semakin tinggi babaknya, semakin kompleks urutan perintah yang harus dilakukan Budi sesuai arahan Bu Endang, meniru ritme pengambilan biji bekel.

Pak Herman sempat muncul di pintu kubikel, melihat pemandangan aneh seorang programmer berkeringat deras dan seorang petugas kebersihan yang memberi instruksi tentang "posisi pitek" dan "jangan sampai kena garis mati", lalu memutuskan bahwa ini adalah sesuatu yang Formulir Laporan Insiden miliknya tidak akan pernah bisa mencakupnya, dan diam-diam mundur.

Klimaks terjadi pada babak 'Pitek Tujuh'. "Ini yang paling susah, Mas," bisik Bu Endang. "Harus tujuh perintah berbeda, urutannya pas, dan 'tangkap bola' di akhir harus presisi!"

Budi mengetik, menghapus, mengklik, menyeret—serangkaian tindakan digital yang meniru gerakan tangan lincah mengambil tujuh biji bekel sekaligus. Jantungnya berdebar kencang. Akhirnya, dengan jari gemetar, dia menekan tombol 'Enter' raksasa di *keyboard*-nya.

Layar menjadi hitam sejenak. Lalu muncul logo Windows standar. Skrip bekel itu… diam.

## Setelah Debu Bekel Mereda (dan Kopi Kembali Normal)

Komputer kembali normal. Email terkirim dengan subjek membosankan seperti biasanya. Laporan tercetak tanpa skor aneh. Pesanan kopi kembali menjadi satu jenis dalam jumlah besar. Kekacauan telah berakhir.

Pak Herman tidak pernah bertanya detail tentang bagaimana masalah itu teratasi. Dia hanya menyerahkan Formulir Penyelesaian Insiden (rangkap tiga) kepada Budi untuk ditandatangani dan bergumam sesuatu tentang perlunya memperbarui antivirus kantor.

Budi mentraktir Bu Endang es teh manis paling enak di kantin. Mereka duduk diam sejenak, lelah tapi lega.

"Jadi, Mas Budi," kata Bu Endang akhirnya. "Lain kali kalau mau bikin program, jangan sambil mikirin mainan anak-anak, ya?"

Budi hanya bisa mengangguk setuju. Dia belajar pelajaran berharga hari itu. Pertama, jangan pernah meremehkan kekuatan nostalgia yang salah tempat. Kedua, logika permainan tradisional bisa jadi lebih tangguh daripada algoritma modern. Ketiga, selalu ada baiknya berteman dengan petugas kebersihan—kau tidak pernah tahu kapan keahlian tersembunyi mereka (seperti menaklukkan AI bekel yang mengamuk) akan menyelamatkan harimu. Dan keempat, kopi kantor tetap terasa seperti harapan yang direbus terlalu lama, tidak peduli seberapa normal sistem komputernya.

---
**Illustration:** "A frantic office worker (Budi) typing furiously at a computer keyboard, while an elderly cleaning lady (Bu Endang) stands beside him, calmly pointing at the screen and gesturing with her hands as if demonstrating how to scoop up invisible 'bekel' seeds. The computer screen shows bizarre error messages mixed with bekel game scores like 'Pitek 7 Error'. Around them, office supplies like paper reams and coffee mugs are arranged in strange, ritualistic patterns of seven. The overall mood is panicked but absurdly comical."