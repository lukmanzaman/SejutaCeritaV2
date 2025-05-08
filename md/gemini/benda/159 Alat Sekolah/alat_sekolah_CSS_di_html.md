# Kode Merah Di Atas Kertas Polio

### Pelajaran yang Sedikit Terlalu Visual

Budi Kusuma duduk di bangku paling belakang kelas Teknologi Informasi dan Komunikasi (TIK), sebuah ruangan yang aromanya merupakan perpaduan unik antara debu kapur tulis (meskipun sudah pakai spidol), kabel terbakar samar-samar, dan keputusasaan siswa menjelang ujian. Di depan kelas, Pak Herman, guru TIK yang antusiasmenya terhadap Cascading Style Sheets (CSS) hanya bisa disaingi oleh kecintaannya pada kemeja batik bermotif disket, sedang berapi-api menjelaskan konsep penataan halaman web.

"Anak-anak," Pak Herman memulai, sambil mengacungkan sebuah penghapus berwarna merah muda mencolok, "Anggaplah penghapus ini adalah sebuah elemen `<div>` di halaman HTML kalian. Polos, membosankan, tidak menarik." Ia meletakkan penghapus itu di atas meja OHP (yang teknologinya mungkin sezaman dengan penemuan roda).

"Lalu," lanjutnya, mengambil spidol papan tulis biru, "Kita beri dia sedikit gaya! Dengan CSS! Misalnya, `color: blue;`!" Ia mencoret-coret penghapus itu dengan spidol biru, yang tentu saja tidak mengubah warna karet penghapus itu sedikit pun, hanya membuatnya tampak kotor. "Lihat? Warnanya jadi biru! Yah, anggap saja begitu."

Budi mencatat dengan tekun di buku catatannya yang sampulnya bergambar robot sedang minum es teh. *'CSS bisa mewarnai benda fisik. Penghapus -> color: blue -> jadi biru (secara konseptual)'*. Logikanya mungkin sedikit melompat, tapi Budi selalu menganggap dirinya sebagai murid yang tanggap.

Pak Herman kemudian mengambil penggaris plastik panjang. "Sekarang, posisi! Katakanlah kita ingin penggaris ini, elemen `<hr>` kita, berada tepat 5 sentimeter dari atas dan 10 sentimeter dari kiri wadahnya. Kita gunakan `position: absolute; top: 5cm; left: 10cm;`!" Pak Herman menempelkan penggaris itu ke papan tulis menggunakan selotip, kira-kira di posisi yang ia sebutkan. "Presisi!" serunya, padahal penggaris itu jelas miring.

Budi kembali mencatat: *'Penggaris -> position: absolute -> bisa ditempel di mana saja. Presisi penting (meski terlihat miring)'*.

Pelajaran berlanjut dengan properti `display: none;`. Pak Herman mengambil sebuah kertas folio berisi soal latihan TIK minggu lalu yang belum dinilai. "Dan properti favorit semua orang saat tenggat waktu mepet! `display: none;`! Jika kita terapkan ini pada elemen... voila!" Ia melipat kertas itu dan memasukkannya ke saku kemejanya. "Hilang dari pandangan! Tidak terlihat di halaman!"

*‘Kertas PR -> display: none -> hilang dari pandangan (masuk saku)’*. Catatan Budi semakin penuh dengan interpretasi yang… kreatif.

### Eksperimen Awal di Alam Nyata

Sepulang sekolah, Budi merasa tercerahkan. CSS bukan hanya kode, itu adalah filosofi hidup, cara untuk menata kekacauan alam semesta, atau setidaknya kekacauan di atas meja belajarnya. Ia mengeluarkan peralatan sekolahnya. Target pertama: penghapus merah mudanya yang membosankan.

"Oke, elemen `penghapus`," gumam Budi. "Kita mulai dengan warna. Aku ingin kau berwarna merah menyala!" Ia mengambil spidol merah biasa dan menulis `#FF0000` di sisi penghapus. Hasilnya? Hanya tulisan merah di atas penghapus merah muda. Mengecewakan.

"Mungkin spidolnya salah?" Budi mengobrak-abrik tempat pensilnya. Di bagian paling bawah, terselip sebuah spidol permanen berwarna hijau lumut aneh yang ia temukan di koridor dekat lab Fisika minggu lalu. Tutupnya bertuliskan kode hex misterius: `#B4D455`. "Ah, ini pasti spidol CSS!" pikir Budi. Dengan penuh keyakinan, ia mencoret kode `#FF0000` yang tadi dan menggantinya dengan `#B4D455` menggunakan spidol hijau aneh itu. Penghapus itu tetap merah muda, tapi kini ada coretan hijau permanen di atasnya. "Hmm, mungkin butuh waktu untuk *rendering*," Budi memutuskan.

Target kedua: penggaris plastiknya. Ia ingin penggaris itu 'melayang' sedikit di atas meja, tepat di sudut kiri atas area kerjanya. "Baiklah, elemen `penggaris`," katanya pada benda pipih itu. "Saatnya untuk `position: absolute; top: 10px; left: 10px; z-index: 99;`!" Ia menuliskan kode itu di permukaan penggaris menggunakan spidol `#B4D455` yang sama.

Ajaibnya, atau setidaknya menurut Budi, ketika ia meletakkan penggaris itu di posisi yang diinginkan di atas meja kayu lapuknya, penggaris itu *menempel*. Bukan sekadar menempel biasa, tapi menempel dengan cara yang sedikit menentang gravitasi, melayang sekitar satu milimeter di atas permukaan meja, kokoh dan tak tergoyahkan. Budi menyeringai puas. "CSS memang bekerja!"

### Properti Pamungkas untuk Masalah Klasik

Malam itu, Budi dihadapkan pada musuh bebuyutannya: setumpuk soal turunan dan integral dari Bu Ida, guru Matematika yang senyumnya bisa membekukan lahar. Budi menatap kertas-kertas folio itu dengan putus asa. Lalu, sebuah bola lampu imajiner (atau mungkin hanya lampu meja belajarnya yang berkedip) menyala di atas kepalanya. *`display: none;`!*

Dengan semangat baru, Budi meraih spidol `#B4D455`. Di sudut kanan atas lembar jawaban PR Matematikanya, ia menuliskan kode sakti: `/* PR Matematika Menyebalkan */ .pr-matematika { display: none !important; visibility: hidden; opacity: 0; }`. Ia menambahkan beberapa properti lain untuk memastikan, meniru gaya penulisan kode yang ia lihat di tutorial online.

Ia menatap kertas PR itu. Tidak ada yang berubah. Kertas itu masih ada di sana, penuh dengan angka dan simbol yang mengancam kewarasannya. "Aneh," gumam Budi. "Mungkin butuh *refresh*?" Ia menutup mata, menghitung sampai sepuluh, lalu membukanya lagi. Kertas PR itu masih ada. Tapi… ada yang aneh. Kertas itu tampak sedikit… transparan? Berpendar samar? Seperti *placeholder* yang lupa diisi konten.

"Ah, mungkin ini efek *rendering browser* dunia nyata," pikir Budi, merasa cukup pintar. Ia memutuskan untuk tidur dan membiarkan CSS bekerja semalaman.

### Kekacauan Tak Terlihat di Hari Pengumpulan

Keesokan paginya, Budi dengan percaya diri memasukkan semua buku ke tasnya. Ia melirik ke meja, ke tempat PR Matematikanya semalam. Kosong. "Berhasil!" serunya dalam hati.

Di kelas Matematika, Bu Ida berkeliling mengumpulkan PR. Ketika sampai di meja Budi, Bu Ida berhenti. "Budi, mana PR kamu?"

"Sudah di sini, Bu," jawab Budi santai, menunjuk ke area kosong di atas mejanya tempat ia 'merasa' PR itu berada.

Bu Ida mengerutkan kening. "Di mana? Mejamu kosong."

"Tidak kosong, Bu. Ini PR saya. Mungkin Ibu perlu *clear cache* mata Ibu?" saran Budi polos.

Bu Ida tampak tidak terhibur. "Budi, jangan bercanda. Mana PR kamu?"

"Saya tidak bercanda, Bu! Ini ada di sini! Saya sudah menerapkan `display: none;` semalam!" jelas Budi, mulai panik. Ia bisa 'melihat' garis samar kertas PR itu, tapi tampaknya Bu Ida sama sekali tidak.

Situasi memanas. Pak Herman dipanggil untuk menengahi, karena Budi terus-menerus mengoceh tentang CSS, elemen, dan properti *rendering*. Pak Herman, yang analoginya kini berbalik menghantuinya, hanya bisa menatap bingung pada meja kosong Budi.

"Budi," kata Pak Herman hati-hati, "CSS itu untuk halaman web, bukan untuk… kertas fisik."

"Tapi Bapak bilang sendiri! Penghapus bisa diwarnai, penggaris bisa diposisi absolut!" bantah Budi. Ia menunjuk penggarisnya yang masih menempel aneh di meja belajarnya di rumah (yang tentu saja tidak bisa dilihat oleh siapa pun di sekolah).

Kekacauan ini mencapai puncaknya ketika Kepala Sekolah, Pak Broto, kebetulan lewat dan tertarik oleh keributan itu. Saat Pak Broto membungkuk untuk melihat meja kosong yang menjadi pusat perdebatan, tiba-tiba—*plop*—selembar kertas folio berisi jawaban integral muncul begitu saja di atas meja, tepat di depan hidung Pak Broto. Rupanya, efek 'Penghilang Konsep Visual Sementara' dari spidol `#B4D455` hanya bertahan 24 jam.

Budi menelan ludah. Penjelasan tentang CSS kini terdengar jauh lebih tidak meyakinkan. Hukuman membersihkan lab Fisika selama sebulan terasa seperti prospek yang tak terhindarkan. Setidaknya, mungkin ia bisa menemukan spidol dengan properti `punishment: null;` di sana.

---
**Illustration:** "A comical scene in a classroom where a panicked student named Budi is gesturing wildly at an empty spot on his desk, trying to explain his 'invisible' math homework (which has a faint, ghostly outline only he seems to see) to a bewildered math teacher and an equally confused IT teacher. Another ruler is stuck bizarrely floating slightly above Budi's desk nearby, defying gravity. The overall style should be cartoonish and absurd, capturing the essence of misunderstanding technology."