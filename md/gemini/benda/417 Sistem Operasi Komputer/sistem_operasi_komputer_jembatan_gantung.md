# Protokol Penyeberangan Tak Stabil

## Goyangan yang Tidak Dijadwalkan

Jembatan Gantung Citarum Megah-Lintas-Benua (atau "Jembatan CLiMB", karena para birokrat percaya akronim membuat segalanya terdengar lebih efisien dan kurang seperti seutas tali raksasa yang digantung di atas jurang maut) adalah sebuah keajaiban teknik sipil. Atau setidaknya, begitulah brosur pariwisata mengatakannya. Bagi Barnaby Tumpuan, insinyur kepala yang rambutnya mulai memutih secepat cat anti-karat di kabel penyangga utama, jembatan itu adalah sumber sakit kepala permanen yang hanya bisa diredakan oleh teh pahit dan gumaman tentang masa lalu yang indah ketika jembatan masih dibuat dari batu, keringat, dan sumpah serapah, bukan *firmware*.

Masalah terbaru dimulai pada Selasa pagi yang cerah, tepat ketika parade tahunan Klub Pecinta Unggas Air Lokal sedang melintasi jembatan. Bukan parade manusia yang membawa bendera unggas air, tetapi parade *aktual* yang terdiri dari sekitar dua ratus bebek dan angsa yang berjalan beriringan dengan kekhidmatan yang hanya bisa dicapai oleh makhluk yang tidak menyadari konsep keterlambatan atau rapat dewan. Tiba-tiba, tanpa peringatan—kecuali mungkin suara 'kwek' kolektif yang sedikit lebih panik dari biasanya—Jembatan CLiMB mulai bergoyang. Bukan goyangan anggun tertiup angin sepoi-sepoi, melainkan jenis goyangan "apakah-saya-baru-saja-minum-kopi-terlalu-banyak-atau-dunia-akan-berakhir" yang membuat para bebek berlarian tak tentu arah dan beberapa pengendara sepeda panik mempertimbangkan kembali pilihan hidup mereka.

Goyangan itu berhenti secepat dimulainya, meninggalkan keheningan canggung yang hanya dipecah oleh suara kepakan sayap bebek yang memutuskan bahwa terbang adalah opsi yang jauh lebih aman daripada mempercayai infrastruktur buatan manusia.

## Rapat Darurat dan Salinan Rangkap Tujuh

Kantor Manajemen Jembatan CLiMB segera menjadi pusat aktivitas yang hiruk pikuk, atau setidaknya, pusat pengetikan memo yang hiruk pikuk. Rapat darurat diadakan di ruang konferensi yang dindingnya dihiasi grafik kinerja jembatan yang berwarna-warni tetapi sama sekali tidak dapat dipahami.

"Ini jelas sabotase!" seru Pak Herman Wibawa, Kepala Divisi Protokol dan Pengarsipan Digital, sambil menggebrak meja dengan salinan tebal "Panduan Pengisian Formulir Laporan Insiden Tak Terduga (Revisi 7.4b)". "Atau mungkin angin. Ya, kemungkinan besar angin. Formulir untuk laporan kerusakan akibat angin ada di bagian C, lampiran 3."

Barnaby Tumpuan mendengus. "Angin? Herman, hari ini tidak ada angin sama sekali. Bahkan layang-layang pun akan menyerah dan memilih berjalan kaki. Ini masalah struktural. Saya sudah bilang berkali-kali, baut ekspansi di segmen tujuh perlu diperiksa ulang."

"Baut?" Suara itu datang dari Elara Sinar, programmer muda yang bertanggung jawab atas BridgeOS, sistem operasi canggih (baca: terlalu rumit dan baru saja di-update tadi malam) yang mengendalikan segala sesuatu di jembatan, mulai dari lampu sorot hingga sensor tegangan kabel. Dia mengetik dengan kecepatan panik di laptopnya. "Data log tidak menunjukkan adanya tekanan struktural abnormal sebelum insiden. Sensor semua hijau. Kecuali... ada lonjakan aneh di input sensor vibrasi frekuensi rendah tepat sebelum goyangan terjadi."

"Vibrasi frekuensi rendah?" Barnaby mengangkat alis. "Maksudmu... bebek?"

"Secara teknis, ya," kata Elara, tanpa mengalihkan pandangan dari layar. "Algoritma 'Deteksi Pola Getaran Tak Lazim' kami—yang merupakan bagian dari paket *update* 'Pelican Stabilizer 7.1'—mungkin salah menginterpretasikan derap langkah bebek kolektif."

Pak Herman tampak bingung. "Jadi... kita perlu formulir baru? Formulir Laporan Insiden Akibat Unggas?"

"Bukan hanya itu," Elara melanjutkan, wajahnya semakin pucat. "Tepat pada saat sensor vibrasi aktif, sistem juga mencoba melakukan sinkronisasi data cuaca dengan server Badan Meteorologi, Klimatologi, dan Geofisika Nasional."

"Dan?" tanya Barnaby, mulai merasakan firasat buruk yang biasanya muncul tepat sebelum sesuatu yang sangat mahal perlu diperbaiki.

"Server BMKG sedang *offline* untuk pemeliharaan terjadwal," jawab Elara pelan. "Memo pemberitahuannya... sepertinya masuk ke folder *spam*."

Pak Herman tersentak. "Folder *spam*? Tidak mungkin! Kami punya filter *anti-spam* terbaik yang bisa dibeli dengan anggaran tahun lalu!" (Sebuah pernyataan yang mungkin benar, jika anggaran tahun lalu cukup untuk membeli saringan teh bekas).

## Bug Bernama Kwek

Keheningan melanda ruangan. Barnaby perlahan menghubungkan titik-titik itu. "Jadi... biar saya luruskan. Sekelompok bebek berjalan melintasi jembatan. Sistem operasi baru Anda mendeteksi getaran mereka. Pada saat yang sama, sistem mencoba memeriksa cuaca, tetapi servernya mati. Dan... apa yang terjadi selanjutnya?"

Elara menelan ludah. "BridgeOS memiliki protokol darurat untuk gempa bumi. Jika terdeteksi getaran signifikan DAN komunikasi dengan server eksternal (seperti BMKG) terputus—sebuah indikasi kemungkinan kerusakan infrastruktur komunikasi akibat gempa—sistem dirancang untuk... yah... sedikit mengendurkan kabel utama. Untuk mengurangi tegangan resonansi."

"Mengendurkan... kabel... utama?" ulang Barnaby, suaranya berbahaya tenang.

"Hanya sedikit! Dan hanya sepersekian detik! Itu seharusnya manuver penyelamatan!" bela Elara. "Masalahnya, algoritma 'Pelican Stabilizer' tampaknya menganggap parade bebek setara dengan gempa skala 5 Richter jika data cuaca tidak tersedia sebagai pembanding."

Pak Herman tampak lega sesaat. "Ah, jadi bukan sabotase! Bagus. Ini berarti kita hanya perlu mengisi Formulir Laporan Kesalahan Perangkat Lunak Kritis, Bagian F, sub-bagian 12."

Barnaby memijat pelipisnya. Jadi, jembatan kebanggaan bangsa, mahakarya teknik sipil senilai triliunan rupiah, hampir runtuh bukan karena badai, bukan karena cacat material, bukan karena teroris dengan kunci inggris, tetapi karena kombinasi dari bebek yang terlalu bersemangat, pembaruan perangkat lunak yang terlalu pintar, dan filter *spam* yang kurang efektif. Ini adalah jenis masalah yang tidak pernah dibahas di sekolah teknik.

## Patch Darurat dan Pelajaran Hidup

Solusinya, tentu saja, melibatkan lebih banyak teknologi. Elara bekerja tanpa henti selama dua jam berikutnya, membuat *patch* darurat yang diberi nama kode "DuckFix 1.0". *Patch* ini pada dasarnya menambahkan satu baris kode: `IF (vibration_source == "bebek") THEN (ignore_and_make_tea);`. Itu adalah solusi yang tidak elegan, tetapi untuk saat ini, cukup.

Jembatan CLiMB kembali dibuka untuk umum keesokan harinya, dengan sebuah catatan kecil di situs web resmi yang menyebutkan adanya "penyesuaian kalibrasi sistem minor untuk meningkatkan kenyamanan pengguna". Parade bebek tahun depan disarankan untuk mengambil rute alternatif, mungkin melalui terowongan layanan bawah tanah, meskipun belum ada formulir untuk itu.

Barnaby Tumpuan kembali ke ruang kerjanya, menuangkan secangkir teh pahit ekstra, dan menatap cetak biru jembatan versi kertas yang sudah usang. Mungkin sudah waktunya mengusulkan kembali penggunaan batu dan keringat. Setidaknya batu tidak memerlukan *update firmware* atau khawatir tentang folder *spam*.

Pak Herman, sementara itu, sedang sibuk merancang formulir baru: "Formulir Pernyataan Bebas Konflik Antara Unggas Air dan Algoritma Jembatan Cerdas". Rangkap tujuh, tentu saja. Karena jika ada satu hal yang lebih stabil daripada jembatan gantung, itu adalah birokrasi.

---
**Illustration:** "A slightly panicked, old-school engineer in a hard hat futilely hitting a complex computer console controlling a suspension bridge with a large wrench. Beside him, a young, frantic programmer stares at a screen filled with scrolling error messages and rubber duck icons. In the background, oblivious ducks are casually parading across the slightly wobbling suspension bridge under a clear sky. The scene is rendered in a comical, slightly exaggerated cartoon style."