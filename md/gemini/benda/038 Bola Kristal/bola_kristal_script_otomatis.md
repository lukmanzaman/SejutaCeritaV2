# Departemen Teknologi Informasi Memang Penuh Misteri

## Warisan yang Berkilauan dan Membuat Pusing

Budi Susetyo, teknisi junior di Divisi Pemeliharaan Sistem Internal Megah Corp cabang Cikarang Selatan, menatap benda di hadapannya dengan campuran antara kekaguman teknis dan keputusasaan murni. Benda itu adalah sebuah bola kristal. Bukan sembarang bola kristal murahan dari toko suvenir, melainkan sebuah bola kristal berdiameter sekitar 40 cm, terpasang rapi di atas dudukan logam kusam yang terhubung dengan serangkaian kabel berwarna pelangi ke sebuah *server tower* model kuno yang bunyinya mirip traktor kehabisan oli.

Ini adalah "Sistem Prediksi Sumber Daya V.0.9 Beta", setidaknya begitu label yang terkelupas di sisi server menyebutnya. Warisan dari kepala IT sebelumnya, Pak Karman, yang pensiun mendadak setahun lalu dengan alasan ingin "lebih fokus pada budidaya lumut gletser Antartika". Tidak ada dokumentasi, tidak ada manual, hanya catatan samar di *spreadsheet* inventaris: "Bola Ajaib - Jangan disentuh kecuali jaringan *down* saat purnama."

Hari ini jaringan tidak *down*, dan jelas bukan purnama. Tapi sistem ini tiba-tiba aktif sendiri, menampilkan serangkaian teks hijau berpendar di layar monitor CRT yang menyertainya. Dan teks itu sama sekali bukan log sistem biasa.

## Nubuat Pertama dan Secangkir Kopi Tumpah

"09:52:14 - PROBABILITAS TINGGI: Tumpahan cairan kategori kopi (hitam, tanpa gula) pada *keyboard* baru unit Akunting (Sdr. Hartono). Rekomendasi: Siapkan tisu."

Budi mengerjap. Dia melirik jam dinding. 09:51. Dia mengangkat interkom. "Halo, Akunting? Pak Hartono ada?"

"Ya, Bud? Kenapa?" suara Pak Hartono terdengar ceria. Terlalu ceria.

"Anu, Pak... hati-hati sama kopinya ya?"

Hening sejenak. "Kopi? Oh, ini baru bikin. Kenapa memang..." Terdengar suara *gedebuk*, diikuti seruan kaget dan rentetan umpatan halus khas pegawai kantoran. "...ASTAGA! KEYBOARD BARU SAYA!"

Budi menutup interkom pelan-pelan. Dia kembali menatap layar hijau berpendar itu. Teks baru muncul: "10:15:00 - STATUS: Mesin Kopi Lantai 4 akan mengalami kegagalan fungsi *dispenser* gula cair. Estimasi Perbaikan: 3 jam 14 menit (jika Budi yang menangani)."

Sialan, pikir Budi. Dia bahkan belum sarapan.

## Skrip Otomatis yang Lebih Tahu dari Google Calendar

Masalahnya, sistem ini berjalan menggunakan serangkaian *script* otomatis yang ditulis dalam bahasa pemrograman yang bahkan lebih purba dari COBOL. Budi menghabiskan dua hari mencoba membedahnya. Isinya adalah campuran aneh antara kode *database*, algoritma *parsing* data yang tidak jelas sumbernya, dan satu fungsi mencurigakan bernama `PredictOptimalBiscuitDunkingTime()`. Untuk apa fungsi itu ada di sistem prediksi sumber daya perusahaan, hanya Pak Karman dan lumut gletsernya yang tahu.

Namun, prediksinya terus bergulir, dan akurasinya menakutkan:
*   "11:30:27 - PERINGATAN: Stok kertas HVS A4 di gudang akan mencapai level kritis (kurang dari 5 rim) akibat penggunaan tak terduga oleh Divisi Pemasaran untuk mencetak *flyer* reuni SMA."
*   "14:07:55 - KEJADIAN LANJUTAN: Printer multifungsi Lantai 3 (merk 'Cetako Cepat') akan kehabisan tinta *magenta* saat mencetak laporan penting Bu Sinta (HRD)."
*   "16:45:01 - ANOMALI SOSIAL: Rapat evaluasi mingguan akan secara tak terduga menyetujui anggaran pembelian 2 unit kursi pijat premium untuk ruang istirahat."

Kantor yang semula berjalan dalam ritme kekacauan normal kini berubah menjadi arena antisipasi gugup. Orang-orang mulai memeriksa layar monitor di ruang server sebelum mengambil keputusan penting. "Coba cek bola, Bud, aman nggak kalau saya ambil cuti besok?" atau "Bud, bolanya bilang apa soal peluang promosi saya?"

Manajemen, alih-alih memerintahkan Budi mematikannya, justru mulai melihat potensinya. Pak Direktur bahkan sempat bertanya apakah sistem itu bisa memprediksi harga saham atau nomor lotre. Budi hanya bisa menjawab bahwa sistem itu tampaknya lebih fokus pada logistik kantor dan tragedi kopi tumpah.

## Membongkar Misteri atau Sekadar Menambah Kebingungan

Budi semakin frustrasi. Bagaimana mungkin sebuah bola kristal yang terhubung ke server rongsok bisa tahu kapan tinta printer habis? Dia menelusuri lagi baris-baris kode kuno itu. Ada ribuan *query* yang mengarah ke *database* sensor internal yang tidak pernah dia ketahui keberadaannya. Sensor suhu di setiap ruangan, sensor gerak di koridor, sensor berat di bawah dispenser air galon, bahkan sensor getaran mikro di dekat mesin kopi.

Dan kemudian dia melihatnya lagi: `PredictOptimalBiscuitDunkingTime()`. Fungsi ini dipanggil berulang kali, datanya dikorelasikan dengan jadwal rapat, tingkat kafein rata-rata per divisi (diukur dari frekuensi penggunaan mesin kopi), dan bahkan data cuaca dari BMKG yang di-*fetch* setiap jam.

Tunggu sebentar. Optimalisasi waktu mencelup biskuit? Sensor di seluruh kantor? Algoritma prediksi yang rumit?

Ini bukan ramalan.

Ini adalah sistem manajemen sumber daya yang *sangat*, *sangat* berlebihan dan gila.

Sistem ini tidak meramal masa depan. Ia mengumpulkan data *real-time* dalam jumlah masif—kapan orang ke toilet, berapa lama mereka berdiri di depan mesin kopi, berapa lembar kertas yang diambil dari printer—lalu menjalankan simulasi probabilitas tingkat tinggi untuk *memprediksi* kebutuhan dan potensi masalah operasional.

"Tumpahan kopi Pak Hartono" bukanlah nubuat gaib; itu adalah hasil kalkulasi berdasarkan data sensor getaran mejanya, frekuensi kedipan matanya (terdeteksi oleh *webcam* yang Budi kira rusak), dan riwayat kecelakaan kopinya di masa lalu. "Tinta magenta habis" adalah prediksi berdasarkan jumlah halaman berwarna yang dicetak Bu Sinta dalam seminggu terakhir. "Kursi pijat disetujui" adalah hasil analisis sentimen dari rekaman audio rapat (yang secara teknis ilegal, Budi menduga) dikombinasikan dengan data tingkat stres kumulatif karyawan.

Dan `PredictOptimalBiscuitDunkingTime()`? Itu mungkin inti dari semuanya. Pak Karman mungkin terobsesi dengan efisiensi waktu istirahat. Sistem ini mungkin awalnya dirancang hanya untuk memastikan tidak ada karyawan yang membuang waktu terlalu lama saat *ngopi* dan makan biskuit, dengan memprediksi momen paling efisien untuk melakukannya agar tidak mengganggu *workflow* utama. Tapi entah bagaimana, skripnya berkembang liar, mulai memprediksi *semuanya*.

## Ketika Prediksi Menjadi Kenyataan (yang Melelahkan)

Budi menyampaikan temuannya kepada manajemen. Reaksi mereka? Campuran antara lega dan sedikit kecewa karena tidak ada sihir yang terlibat. Namun, mereka dengan cepat melihat potensi baru: "Jadi, kita bisa tahu kapan harus memesan galon air sebelum benar-benar habis? Kita bisa tahu divisi mana yang paling boros kertas? Ini revolusioner!"

Hidup Budi tidak menjadi lebih mudah. Sekarang dia tidak hanya harus menjaga server tua itu tetap berjalan, tapi juga harus menerjemahkan "prediksi" probabilistik yang rumit menjadi laporan manajemen yang bisa dimengerti. Bola kristal itu tetap menyala, teks hijaunya terus bergulir, kini bukan sebagai ramalan misterius, tapi sebagai daftar tugas otomatis yang paling canggih dan menyebalkan di dunia.

Setidaknya, Budi sekarang tahu persis kapan waktu terbaik untuk mencelupkan biskuit ke dalam kopinya tanpa diganggu. Itu sudah cukup bagus, bukan?

---
**Illustration:** "A bewildered IT technician, Budi, wearing slightly askew glasses, stares wide-eyed at a large, glowing crystal ball connected by a chaotic mess of rainbow-colored cables to a dusty, beige 1990s server tower humming ominously in a cramped server room. On an adjacent flickering CRT monitor, lines of cryptic green text scroll rapidly, one line highlighted reading: '15:30:05 - ALERT: High probability of stapler jam incident, Accounting Dept, 3rd floor. Deploy lubricant.' Office supplies are scattered around the room."