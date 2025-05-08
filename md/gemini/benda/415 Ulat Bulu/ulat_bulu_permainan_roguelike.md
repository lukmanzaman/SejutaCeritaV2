# Algoritma Getar Kebun Belakang

## Tentang Invasi Berbulu dan Ketidaknyamanan Eksistensial Ringan

Barnaby Butterfield adalah pria yang hidupnya terdefinisi oleh keteraturan yang membosankan. Jadwal paginya bisa diprediksi seperti gerhana matahari yang sudah dihitung NASA seratus tahun sebelumnya: bangun, menyeduh kopi yang rasanya persis sama seperti kemarin (dan kemungkinan besar besok), membaca bagian olahraga koran (meskipun tim favoritnya selalu kalah dengan cara yang kreatif dan menyakitkan), lalu berangkat kerja di sebuah kantor yang memproduksi sesuatu yang sangat penting namun tidak ada yang benar-benar tahu apa itu—kemungkinan besar klip kertas dengan varian warna baru.

Rutinitas ini, bagaimanapun, mengalami gangguan seismik skala kecil beberapa minggu lalu. Penyebabnya bukanlah asteroid yang nyasar atau invasi alien berjubah beludru (meskipun Barnaby diam-diam berharap demikian untuk sedikit variasi), melainkan seekor ulat bulu.

Ini bukan sembarang ulat bulu. Ulat bulu ini, yang oleh Barnaby dijuluki 'Si Gatal', memiliki aura ketidakpedulian kosmik yang biasanya hanya ditemukan pada petugas pajak atau kucing rumahan. Ia muncul pertama kali di daun tanaman mawar kesayangan Barnaby, melahapnya dengan ketenangan seorang filsuf Zen yang sedang menikmati camilan sore. Upaya pertama Barnaby untuk mengusirnya—dengan menyentilnya menggunakan ujung koran—berakhir dengan ulat itu mendarat dengan anggun di petak bunga lain, seolah berkata, "Terima kasih atas tumpangannya, Bung."

Hari berikutnya, Si Gatal kembali, kali ini di tanaman tomat. Barnaby, merasa sedikit lebih bertekad, mencoba menyemprotnya dengan air sabun. Ulat itu hanya bergetar sedikit, mungkin menganggapnya sebagai layanan spa gratis, sebelum melanjutkan makannya. Keesokan harinya, ia ditemukan sedang bersantai di kusen jendela dapur, seolah sedang mempertimbangkan untuk pindah ke dalam.

Yang paling mengganggu bukanlah kehadiran ulat itu sendiri, melainkan polanya. Setiap kali Barnaby berhasil (atau merasa berhasil) mengusirnya, Si Gatal akan muncul kembali di lokasi yang berbeda, sering kali tampak sedikit lebih besar, sedikit lebih *berkilau*, dan entah bagaimana, sedikit lebih *mengejek*. Rasanya seperti menghadapi musuh dalam video game yang levelnya terus meningkat setiap kali dikalahkan.

## Level Berikutnya: Persamaan yang Mencurigakan

Barnaby adalah penggemar berat—mungkin sedikit terlalu berat—sebuah permainan komputer obskur bernama *Subterranean Scramble: Permadeath Pajama Party*. Ini adalah game *roguelike*, genre yang terkenal karena tingkat kesulitannya yang brutal, kematian permanen karakter, dan level yang dibuat secara acak setiap kali dimainkan. Di dunia *Subterranean Scramble*, setiap lorong bisa berisi harta karun atau monster lendir ungu yang bisa melarutkan sepatu bot karaktermu dalam hitungan detik. Kuncinya adalah belajar pola, beradaptasi, dan menerima bahwa alam semesta game itu pada dasarnya membencimu secara pribadi.

Suatu malam, setelah sesi frustrasi di mana karakternya, seorang Ksatria-Pustakawan bernama Reginald, menemui ajal untuk ke-27 kalinya karena menginjak ubin jebakan yang menyamar sebagai kue tart, Barnaby menatap ke luar jendela. Di bawah sinar rembulan, Si Gatal sedang mengunyah daun selada dengan ritme yang metodis. Dan tiba-tiba, sebuah pikiran mengerikan melintas di benak Barnaby.

Perilaku Si Gatal... bukankah itu mirip dengan AI musuh di *Subterranean Scramble*? Setiap kali Reginald berhasil melewati jebakan tertentu, game akan 'belajar' dan menempatkan jebakan yang lebih licik di sesi berikutnya. Setiap kali Barnaby mengusir Si Gatal, ulat itu kembali dengan 'strategi' baru: muncul di tempat yang lebih sulit dijangkau, atau pada waktu Barnaby paling tidak menduganya (seperti saat dia sedang mencoba membuka stoples selai kacang yang membandel).

"Tidak mungkin," gumam Barnaby pada dirinya sendiri, lalu pada pot kaktusnya yang tampak tidak peduli. "Itu hanya ulat. Ulat tidak punya *pathfinding algorithm*. Mereka tidak melakukan *A/B testing* pada metode pertahanan tanaman."

Tapi keraguan itu sudah tertanam. Keesokan paginya, Barnaby memutuskan untuk menguji teorinya. Dia ingat sebuah strategi dari *Subterranean Scramble* yang disebut 'agro-kiting'. Idenya adalah memancing musuh ke area terbuka lalu menyerangnya dari jarak aman. Barnaby mengisi pistol air supernya dengan campuran cuka dan air perasan lemon (ramuan yang menurut forum online sangat dibenci serangga, atau setidaknya membuat mereka bau aneh).

Dia mendekati Si Gatal, yang sedang asyik di tanaman basil. "Baiklah, Makhluk Kecil Berbulu," bisik Barnaby, merasa konyol. "Mari kita lihat bagaimana kau menangani *ranged attack*."

Dia menyemprot. Si Gatal berhenti mengunyah, mengangkat kepalanya (jika ulat bisa dikatakan memiliki kepala), lalu, dengan kecepatan yang mengejutkan untuk makhluk tanpa tulang belakang yang jelas, ia *menghindar*. Ulat itu meluncur ke bawah batang basil, melintasi tanah dengan gerakan bergelombang yang efisien, dan menghilang di bawah semak azalea. Persis seperti bagaimana monster level rendah di *Subterranean Scramble* akan mundur jika HP mereka rendah untuk mencari *health potion* (atau dalam kasus ini, mungkin daun yang lebih tidak asam).

Barnaby terpaku. Pistol airnya terkulai lemas. "Dia... dia punya *dodge roll*?"

## Memecahkan Kode Prosedural Kebun

Situasi ini berkembang dari gangguan kecil menjadi obsesi penuh. Barnaby mulai mencatat setiap penampakan Si Gatal dalam sebuah spreadsheet. Lokasi, waktu, jenis tanaman yang dimakan, metode pengusiran yang dicoba, dan 'respons' ulat tersebut. Datanya mulai menunjukkan pola yang semakin aneh. Ulat itu tidak pernah muncul di tempat yang sama dua kali berturut-turut. Pilihan tanamannya tampak mengikuti urutan Fibonacci jika dilihat dari sudut tertentu dan sambil menyipitkan mata.

Barnaby mencoba berbagai 'strategi'. Dia menempatkan 'umpan' (daun selada yang paling segar) di satu sudut taman, sambil memasang 'jebakan' (selotip dua sisi) di sudut lain. Si Gatal mengabaikan keduanya dan malah memanjat gagang sekop yang bersandar di dinding. Dia mencoba 'memblokir jalurnya' dengan serbuk kopi, yang menurut internet adalah penghalang alami. Si Gatal tampaknya membangun jembatan miniatur menggunakan ranting kecil untuk menyeberanginya.

"Ini tidak masuk akal," keluh Barnaby pada layar komputernya, di mana Reginald baru saja tewas lagi, kali ini karena mencoba membaca gulungan terkutuk yang mengubahnya menjadi ayam. "Bagaimana bisa seekor ulat... *belajar*?"

Lalu dia teringat sesuatu tentang game roguelike: *seeds*. Setiap dunia yang dihasilkan secara prosedural di *Subterranean Scramble* dimulai dengan sebuah 'seed'—serangkaian angka atau huruf—yang menentukan tata letak level, lokasi musuh, dan item. Mungkinkah... mungkinkah kebun belakangnya juga memiliki 'seed'?

Dengan semangat seorang konspirator gila, Barnaby mulai memeriksa tamannya lebih teliti. Dia mengabaikan gulma dan fokus pada detail-detail kecil: pola kerikil di jalan setapak, susunan pot bunga yang tampaknya acak, bahkan cara lumut tumbuh di batu bata. Setelah berjam-jam merangkak (dan mendapat tatapan aneh dari Nyonya Higgins di sebelah), dia menemukannya. Di sudut terjauh taman, tersembunyi di balik semak hydrangea yang merana, ada lima batu datar kecil yang tersusun dalam pola pentagram yang tidak sempurna. Itu jelas bukan hasil alam. Itu terlalu... *disengaja*.

"Ini dia!" seru Barnaby. "Seed-nya!"

Tapi apa yang harus dilakukan dengan 'seed' ini? Di *Subterranean Scramble*, pemain bisa memasukkan seed tertentu untuk memainkan ulang level yang sama. Bisakah dia 'memasukkan' seed ini ke kebunnya? Bagaimana caranya? Menari-nari sambil melantunkan nama-nama dewa taman kuno?

Dia mencoba pendekatan yang lebih logis (setidaknya menurut logikanya yang sudah terdistorsi game). Pola batu itu menyerupai konstelasi bintang yang samar-samar dia ingat dari buku astronomi masa kecilnya. Dia mengambil lima biji bunga matahari—yang kebetulan ada di sakunya dari camilan kemarin—dan menanamnya di tanah tepat di depan batu-batu itu, meniru pola pentagram/konstelasi tersebut.

Tidak ada yang terjadi. Tidak ada kilat menyambar. Tidak ada portal terbuka. Hanya Barnaby yang berlutut di tanah kotor, memegang sekop kecil, merasa sangat, sangat bodoh. Si Gatal bahkan tidak terlihat. Mungkin dia sedang cuti.

## Patch Realitas dan Kupon Pupuk

Barnaby menyerah. Dia kembali ke dalam, membuat secangkir teh (yang rasanya sedikit seperti kekecewaan), dan duduk di depan komputernya. Mungkin sudah waktunya menghapus *Subterranean Scramble* dan mencoba hobi baru. Merajut, mungkin?

Saat itulah dia melihatnya. Sebuah email baru muncul di kotak masuknya, dari alamat yang belum pernah dia lihat sebelumnya: `reality_patch_notes@universal.admin.net`. Subjeknya: "Pembaruan Eksperimen Lapangan Z-7: Sektor Kebun Belakang".

Dengan tangan gemetar, Barnaby membukanya. Isinya adalah serangkaian poin-poin teknis yang membingungkan:

*   **Pembaruan v. 3.14159b (Kode: 'Si Gatal')**
    *   Memperbaiki bug di mana subjek uji (ID: Barnaby_Butterfield_7734) menunjukkan tingkat adaptasi tak terduga terhadap *procedurally generated pest algorithm*.
    *   Menyesuaikan parameter *learning curve* pada entitas Tipe-U (Ulat Bulu, Varian Kebun Belakang). Kemampuan *dodge roll* dikurangi 15%.
    *   *Hotfix*: Input 'seed' manual (penanaman biji bunga matahari dalam pola spesifik) oleh subjek uji secara tidak sengaja memicu *event* 'Kesadaran Tingkat Rendah'. Event dibatalkan.
    *   Entitas Tipe-U ditarik dari lapangan untuk analisis lebih lanjut.
    *   Sebagai kompensasi atas ketidaknyamanan dan penggunaan sumber daya tanaman secara tidak sah, sebuah kupon diskon 20% untuk pupuk organik premium telah dikreditkan ke akun subjek uji (lihat lampiran).
    *   Terima kasih telah berpartisipasi (secara tidak sadar) dalam program peningkatan realitas kami. Harap jangan mencoba mereplikasi input 'seed' lagi. Kami tidak bertanggung jawab atas *glitch* temporal atau kemunculan spontan flamingo taman.

Barnaby menatap layar, lalu ke kebun belakangnya yang sunyi. Si Gatal benar-benar lenyap. Yang tersisa hanyalah daun-daun yang setengah dimakan dan rasa bingung yang luar biasa. Apakah dia baru saja menjadi *beta tester* untuk alam semesta? Dan apakah diskon pupuk itu benar-benar sepadan dengan stres menghadapi ulat bulu berkemampuan AI? Dia tidak yakin. Satu hal yang pasti, dia mungkin akan tetap bermain *Subterranean Scramble*. Setidaknya di sana, kematian permanen terasa sedikit lebih bisa diprediksi.

---
**Illustration:** "A bewildered man in pajamas, Barnaby Butterfield, kneeling in his messy backyard garden, holding a tiny shovel. He stares wide-eyed at five sunflower seeds planted in a pentagram pattern in front of five flat stones. Floating in the air around him are faint, glowing UI elements reminiscent of a roguelike game: a small health bar above where a caterpillar used to be (now empty), a blinking 'Quest Complete!' notification, and a pop-up window showing a 20% off coupon for fertilizer. The overall mood is absurdly mundane yet technologically bizarre."