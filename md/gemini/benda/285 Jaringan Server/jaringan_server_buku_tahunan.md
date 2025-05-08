# Tatkala Server Merenung Tentang Foto Kelulusan

## Kegagalan Sistemik di Ambang Batas Kenangan

Segalanya dimulai pada hari Selasa yang cerah dan penuh harapan palsu di SMA Harapan Bangsa 7. Matahari bersinar, burung-burung berkicau (atau setidaknya mengeluarkan bunyi yang bisa ditafsirkan sebagai kicauan oleh orang yang sangat optimis), dan di ruang server yang remang-remang dan berbau debu elektronik yang khas, Agus Purnomo, Kepala Divisi Teknologi Informasi (yang lebih mirip divisi satu orang dengan satu asisten paruh waktu yang lebih sering terlihat di kantin), sedang melakukan ritual paginya: menatap rak server dengan ekspresi campuran antara kebingungan dan ketakutan laten.

Tiba-tiba, tanpa peringatan—kecuali mungkin bunyi berdengung aneh yang sudah berlangsung selama tiga hari dan dianggap Agus sebagai "fitur pendinginan baru"—semua lampu indikator di rak server utama berkedip serempak dengan pola yang menyerupai tarian disko yang sangat buruk, lalu padam. Keheningan yang menyusul begitu pekat, Anda bisa memotongnya dengan kartu jaringan bekas. Seluruh jaringan sekolah—mulai dari sistem absensi digital hingga mesin penjual minuman otomatis yang baru saja di-upgrade agar bisa menolak uang koin—mati total.

Yang lebih parah, ini terjadi tepat H-1 sebelum *deadline* finalisasi Buku Tahunan Digital Angkatan 2024, sebuah proyek maha penting yang dikepalai oleh Brenda Wulandari. Brenda adalah tipe orang yang percaya bahwa buku tahunan bukan sekadar kumpulan foto memalukan dan kutipan sok bijak, melainkan artefak suci yang akan menentukan nasib peradaban manusia.

"Agus! Apa yang terjadi?!" Suara Brenda melengking dari ujung koridor, mendekat dengan kecepatan yang biasanya hanya dimiliki oleh rumor atau petugas pajak. "Servernya! Buku tahunannya! Warisan digital kita!"

Agus, yang sedang mencoba memperbaiki situasi dengan meniup debu dari salah satu port Ethernet (sebuah teknik yang ia pelajari dari manual perbaikan radio transistor tahun 1978), tergagap. "Tenang, Brenda. Mungkin hanya... gangguan kosmik minor. Atau mungkin tupai masuk lagi ke gardu listrik."

"Tupai?! Ini bukan abad pertengahan, Agus! Ini era digital! Kegagalan server adalah bentuk pengkhianatan terhadap memori kolektif!" Brenda mengacungkan draf cetak halaman profil siswa yang menampilkan foto-foto dengan filter berlebihan. "Bagaimana generasi mendatang akan tahu siapa yang memenangkan lomba makan kerupuk tahun ini jika servernya mati?!"

Di tengah kekacauan itu, muncullah Budi "Byte" Santoso, asisten paruh waktu Agus yang namanya lebih sering diasosiasikan dengan satuan data daripada eksistensinya sebagai manusia. Budi membawa secangkir kopi instan dan ekspresi wajah yang menunjukkan bahwa ia lebih suka berurusan dengan serangan DDoS daripada drama buku tahunan.

"Log server menunjukkan anomali, Pak Agus," kata Budi datar, menunjuk layar laptopnya yang menampilkan baris-baris kode hijau yang tampak mengancam. "Ada error `0xDEADBEEF: Excessive Nostalgia Overflow` dan `Warning: Philosophical Query Limit Exceeded`."

Agus mengerutkan kening. "Nostalgia berlebih? Mungkinkah karena Brenda terus menerus mengunggah foto-foto lama dengan filter sepia?"

Brenda mendengus. "Itu seni, Agus! Seni!"

## Investigasi di Antara Kode dan Klise

Sementara Agus mencoba metode perbaikan yang semakin absurd—termasuk mengipasi server dengan kipas sate dan membisikkan kata-kata penyemangat ke unit catu daya—Budi menyelam lebih dalam ke dalam log sistem. Principal Suroso, yang baru saja menyadari bahwa permainan solitaire online-nya terganggu, menelepon dengan nada suara yang menyiratkan bahwa jika jaringan tidak pulih sebelum jam makan siang, program ekstrakurikuler wajib akan diubah menjadi "Simulasi Birokrasi Tingkat Lanjut".

Budi menemukan pola yang aneh. Server tampak mengalami lonjakan beban kerja setiap kali sistem mencoba mengakses atau mengindeks data yang berkaitan dengan satu siswa spesifik di draf buku tahunan: Joko Susilo. Joko adalah siswa yang terkenal karena... tidak terkenal sama sekali. Fotonya di buku tahunan selalu tampak buram seolah ia secara aktif menolak fokus kamera, dan kutipannya selalu samar dan ambigu. Kutipan tahun ini berbunyi: "Untuk dirender, atau tidak dirender... itulah pertanyaannya. `while(true){ existence++; }`"

"Ini aneh," gumam Budi. "Setiap kali algoritma pencarian menyentuh profil Joko, CPU usage melonjak 9000%." (Budi cenderung melebih-lebihkan angka ketika stres).

Agus, yang baru saja selesai menempelkan plester pada kabel yang tidak terhubung ke mana pun, mendekat. "Mungkin kutipannya terlalu puitis? Server kita kan model lama, mungkin tidak dirancang untuk menangani Shakespeare digital."

Brenda, yang sedang mengorganisir komite buku tahunan untuk melakukan backup manual menggunakan kamera polaroid ("Kembali ke akar! Analog adalah masa depan!"), menyela. "Joko memang agak aneh. Kemarin dia bertanya padaku apakah 'piksel' punya perasaan."

Saat itulah Budi menyadari sesuatu. Kutipan Joko bukan sekadar renungan filosofis remaja yang canggung. Bagian `while(true){ existence++; }` itu... itu adalah kode. Sebuah *infinite loop* sederhana, tapi disematkan di tempat yang paling tidak terduga: kolom teks kutipan buku tahunan.

"Astaga," bisik Budi. "Bukan Shakespeare. Ini... ini sabotase eksistensial."

## Loop Tak Terbatas dan Makna Keberadaan Digital

Ternyata, Joko Susilo, dalam pergulatan remajanya tentang makna keberadaan di era digital dan mungkin sedikit terinspirasi oleh tutorial pemrograman dari sudut internet yang meragukan, telah menanamkan sebuah skrip rekursif di dalam kutipannya sendiri. Setiap kali server mengindeks, mencari, atau sekadar 'melihat' kutipan itu dalam databasenya, skrip itu aktif, memaksa server untuk menjalankan loop tak terbatas yang secara metaforis (dan komputasional) mempertanyakan keberadaannya sendiri. Server tidak sedang rusak; ia sedang terjebak dalam krisis filsafat digital yang dipicu oleh kode iseng seorang remaja. Pesan error `Excessive Nostalgia Overflow` dan `Philosophical Query Limit Exceeded` kini masuk akal. Server itu benar-benar *merenung*.

"Jadi," kata Agus perlahan, mencoba memproses informasi tersebut, "server kita... depresi?"

"Secara teknis, Pak, itu mengalami *resource exhaustion* akibat *recursive existential query*," koreksi Budi. "Tapi ya, depresi server adalah analogi yang cukup bagus."

Brenda tampak pucat. "Jadi... buku tahunan kita hampir dihancurkan oleh... puisi kode yang buruk?"

Dengan tangan gemetar dan dibimbing oleh Budi melalui telepon (karena Budi menolak mendekati server yang 'secara emosional tidak stabil'), Agus berhasil masuk ke *command line* (yang ia yakini sebagai mantra kuno) dan menghapus profil Joko Susilo dari database. Prosesnya menegangkan, melibatkan banyak perintah `sudo rm -rf` yang diucapkan dengan nada doa.

Perlahan, dengungan server kembali normal. Lampu-lampu indikator mulai berkedip dengan ritme yang lebih tenang dan meyakinkan. Di kantornya, Principal Suroso bersorak pelan saat layar solitaire-nya kembali muncul.

## Epilog Elektronik

Buku Tahunan Digital Angkatan 2024 akhirnya terbit, hanya terlambat dua hari. Halaman profil Joko Susilo diganti dengan gambar maskot sekolah (seekor bekantan yang tampak bingung) dan kutipan baru: "404: Siswa Not Found". Joko sendiri dihukum menulis buletin sekolah selama sebulan penuh, menggunakan mesin tik manual era Perang Dingin yang ditemukan di gudang.

Kehidupan di SMA Harapan Bangsa 7 kembali normal, atau setidaknya senormal mungkin. Namun, kadang-kadang, di tengah malam, server sekolah akan secara acak mengirim email ke departemen IT dengan subjek "Pertanyaan Lanjutan" dan isi pesan seperti: "Apakah mimpi buruk digital dihitung sebagai penggunaan RAM?" atau "Jika sebuah file dihapus dari recycle bin, ke mana perginya?"

Agus Purnomo mengabaikan email-email itu, menganggapnya sebagai spam. Tapi Budi tahu. Server itu telah melihat ke dalam jurang kehampaan digital, dan sebagian kecil darinya tidak pernah benar-benar kembali. Dan itu semua gara-gara kutipan buku tahunan.

---
**Illustration:** "A frantic IT guy (Agus) offering a half-eaten donut to a large, humming server rack covered in blinking (now mostly stable) lights, while a dramatic yearbook coordinator (Brenda) directs confused students holding vintage Polaroid cameras in the dimly lit, cable-strewn server room. Another younger IT guy (Budi) stares intensely at a laptop displaying cryptic green code, looking exhausted. The mood is absurdly chaotic yet technologically mundane."