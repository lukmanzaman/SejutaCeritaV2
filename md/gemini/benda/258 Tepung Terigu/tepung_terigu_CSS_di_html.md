# Algoritma Adonan Semesta

## Sebuah Pagi yang Menggumpal

Budi Santoso menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi lubang hitam mini yang mengancam menelan tata surya atau, dalam kasus yang lebih sering terjadi di kantor Inovasi Dinamika Semesta (IDS), ketika mesin kopi kehabisan biji Kolombia premium. Namun, pagi ini, kengerian yang terpampang di layar jauh melampaui ketiadaan kafein. Website perusahaan, mahakarya digital yang seharusnya memancarkan aura "sinergi korporat abad ke-21" dan "solusi disruptif berbasis cloud", kini lebih mirip etalase toko kue yang sedang mengalami gangguan saraf.

Alih-alih menampilkan logo perusahaan yang berkilauan dinamis dan slogan inspiratif ("Mendorong Batas Realitas, Satu Spreadsheet Sekaligus"), bagian *header* kini dengan bangga memajang instruksi langkah demi langkah: "1. Campurkan 250gr tepung terigu protein sedang dengan 1 sdt baking powder. Ayak." Di bagian latar belakang, yang seharusnya menampilkan gradasi biru korporat yang menenangkan, kini terhampar tekstur aneh berwarna putih pudar dengan bintik-bintik, menyerupai foto close-up gumpalan… yah, Budi tidak mau memikirkannya.

"Tidak mungkin," desis Budi, jemarinya gemetar di atas keyboard yang, ironisnya, memiliki beberapa remah mencurigakan dari sarapannya. "File CSS-nya pasti rusak. *Specificity conflict*? *Inheritance cascade* yang lepas kendali? Atau mungkin... mungkin properti `background-flour: true;` yang tidak sengaja kuaktifkan?" Tentu saja properti CSS seperti itu tidak ada, tapi di dunia pengembangan web modern yang penuh dengan *framework* abstrak dan *preprocessor* misterius, siapa yang bisa benar-benar yakin?

## Interogasi Kode dan Aroma Vanila

Pintu ruangan Budi terbanting terbuka. Agnes Permata, Manajer Proyek dengan Aura Kepercayaan Diri yang Dipoles Secara Profesional™, berdiri di ambang pintu. Rambutnya tersanggul sempurna, blazer birunya tanpa cela, dan tatapannya setajam laser pemotong anggaran.

"Budi," katanya, suaranya tenang namun mengandung ancaman terselubung seperti notifikasi 'ruang penyimpanan hampir habis'. "Saya baru saja menerima *feedback* dari Divisi Pemasaran Global Interkontinental. Mereka melaporkan adanya 'anomali visual' pada portal digital kita. Bisa jelaskan mengapa *landing page* kita sekarang terlihat seperti sedang mempromosikan kursus membuat roti?"

Budi tergagap. "Saya... saya sedang menyelidikinya, Bu Agnes. Sepertinya ada masalah serius dengan *stylesheet*. Mungkin ada *selector* yang bertabrakan, atau *media query* yang salah membaca resolusi layar, atau mungkin alien mencoba berkomunikasi melalui kode kita menggunakan resep kue sebagai medium universal?"

Agnes mengangkat alis. "Alien? Budi, fokus. Kita bicara soal *brand integrity*. Citra kita sedang mengalami apa yang saya sebut 'erosi estetika akut'. Klien potensial bisa mengira kita banting setir jadi produsen bahan kue. Saya butuh solusi, *yesterday*." Istilah *yesterday* dalam jargon Agnes biasanya berarti "dalam lima menit ke depan, atau pertimbangkan karirmu sebagai sejarah".

Budi kembali menatap kodenya. Ratusan baris CSS yang biasanya rapi kini tampak mengejeknya. Ia memeriksa *inspector tool* di browser, mengklik elemen demi elemen. Semua tampak normal secara sintaksis. Tidak ada tanda merah kesalahan. Namun, hasilnya di layar adalah bencana kuliner digital.

"Mungkin ini serangan? *Cross-site scripting* yang menyuntikkan *inline style* bertema tepung?" gumam Budi.

"Sudah coba di-*refresh*?" Sebuah suara serak datang dari sudut ruangan. Pak Haryono, Kepala Departemen IT yang legendaris karena kemampuannya tidur dengan mata terbuka selama rapat dan kecintaannya pada kopi tubruk yang lebih mirip lumpur vulkanik, menyender di kusen pintu.

"Sudah, Pak," jawab Budi, sedikit putus asa. "Sudah coba *clear cache*, *hard refresh*, bahkan pakai mode *incognito*."

"Hmm," gumam Pak Haryono, menyesap kopinya. "Coba cek kabel *mouse*-nya. Kadang kalau kendor, tampilannya bisa jadi aneh."

Budi dan Agnes bertukar pandang. Saran Pak Haryono biasanya berada di spektrum antara tidak relevan hingga absurd secara kosmik.

## Penemuan di Antara Tumpukan Kertas

Budi memutuskan untuk memeriksa file CSS sumbernya langsung di server. Mungkin ada proses *deployment* yang salah? Atau mungkin file-nya terkorupsi saat di-*upload*? Dengan jari-jari gemetar, dia menavigasi direktori server melalui terminal. `cd /var/www/html/assets/css/`, lalu `ls -l`. File `main.css` ada di sana. Ukurannya... agak mencurigakan. Hanya 1 kilobyte? Seingatnya, file itu seharusnya berisi ribuan baris kode.

Dengan jantung berdebar, Budi membuka file itu menggunakan editor teks Vim. `vim main.css`. Dan di sanalah ia, terpampang di layar hitam dengan teks hijau:

```
/* Resep Bolu Kukus Mekar Anti Gagal Ibu */
/* Bahan: */
/* - 250gr tepung terigu protein sedang */
/* - 200gr gula pasir */
/* - 2 butir telur */
/* - 1 sdt SP/Ovalett */
/* - 150ml santan/susu cair */
/* - 1 sdt baking powder */
/* - Pasta pandan secukupnya */

/* Cara Membuat: */
/* 1. Campurkan tepung terigu & baking powder. Ayak. Sisihkan. */
/* 2. Kocok telur, gula, SP hingga putih kental berjejak (penting!). */
/* 3. Masukkan campuran tepung bergantian dgn santan/susu cair sambil dikocok kecepatan rendah. */
/* 4. Bagi adonan, beri pasta pandan. */
/* 5. Tuang ke cetakan yg sudah dialasi kertas roti. */
/* 6. Kukus 15 menit dgn api besar (pastikan kukusan sudah panas!). */

/* Catatan: Jangan buka tutup kukusan selama proses! */
/* Selamat mencoba! Salam sayang, Ibu. */
```

Budi terdiam. Ini bukan CSS. Ini adalah resep bolu kukus legendaris ibunya, lengkap dengan instruksi detail dan salam sayang. Bagaimana bisa resep ini menggantikan file CSS utama perusahaan?

Tiba-tiba sebuah ingatan melintas. Pagi tadi, saat sarapan bekal roti lapis, dia juga membawa selembar kertas berisi salinan resep ibunya itu, berniat mencobanya akhir pekan nanti. Kertas itu diletakkannya di meja... di atas tumpukan kertas lain... termasuk lembar contekan perintah Git dan... oh tidak... lembar cetakan `main.css` yang ia bawa pulang kemarin untuk diperiksa ulang.

Saat itu, Ibu Siti, petugas kebersihan yang selalu ceria dan kadang sedikit terlalu bersemangat dalam merapikan, masuk ke ruangannya. "Permisi, Mas Budi, mejanya saya rapikan sedikit ya," katanya sambil mengelap meja dan menata tumpukan kertas.

Sebuah kemungkinan mengerikan mulai terbentuk di benak Budi. Mungkinkah Ibu Siti, dalam semangat merapikannya, tidak sengaja menukar lembar CSS dengan lembar resep? Dan mungkinkah Budi, dalam kepanikan paginya karena hampir terlambat, secara tidak sadar mengambil lembar resep itu dan memasukkannya ke dalam map 'Kode Mendesak Untuk Di-upload'? Dan sistem *deployment* otomatis kantor, yang dirancang dengan logika yang hanya bisa dipahami oleh penciptanya yang sudah *resign* dua tahun lalu, menganggap kertas apa pun di map itu sebagai versi terbaru `main.css` dan langsung mengunggahnya? Kemungkinan ini begitu absurd, begitu tidak masuk akal, sehingga hampir pasti benar terjadi di IDS.

## Resolusi Rasa Pandan

Dengan tergesa, Budi membongkar tas ranselnya. Di sana, terselip di antara buku catatan dan kabel charger, adalah selembar kertas A4 yang terlipat rapi. Isinya? Ratusan baris kode CSS yang indah dan terstruktur.

Lima menit kemudian, setelah proses *upload* manual yang menegangkan diiringi tatapan tajam Agnes dan gumaman Pak Haryono tentang "perlunya enkripsi untuk resep keluarga", website IDS kembali normal. Logo berkilauan, gradasi biru menenangkan, slogan inspiratif kembali terpampang. Krisis teratasi.

Agnes menghela napas lega. "Kerja bagus, Budi. Anggap saja ini latihan *disaster recovery* yang tidak terjadwal. Akan saya catat dalam laporan sebagai 'simulasi serangan siber berbasis kuliner' yang berhasil kita tangani dengan *agility* dan *resilience*."

Pak Haryono mengangkat cangkir kopinya. "Lain kali, pastikan tepung terigu tidak masuk *firewall*."

Tepat saat itu, Ibu Siti muncul di pintu, membawa nampan berisi bolu kukus mekar berwarna hijau pandan yang tampak lezat. "Ini, Mas Budi, Bu Agnes, Pak Haryono, saya tadi pagi coba resep baru. Silakan dicicipi."

Budi menatap bolu kukus itu, lalu ke layar monitornya, lalu kembali ke bolu kukus. Sebuah senyum tipis yang aneh tersungging di bibirnya. Mungkin, hanya mungkin, ada sedikit keajaiban dalam algoritma adonan semesta ini.

---
**Illustration:** "A frantic-looking office worker (Budi) staring in horror at a computer screen displaying a messy baking recipe instead of website code, while his stern boss (Agnes) points accusingly at the screen and another older colleague (Pak Haryono) nonchalantly sips coffee nearby. Scattered flour dusts the messy desk and keyboard. The overall style should be comically exaggerated and slightly surreal."