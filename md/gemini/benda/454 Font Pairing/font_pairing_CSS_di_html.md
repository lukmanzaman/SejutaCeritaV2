# Kode Merah Pada Baris Ke Tujuhbelas

## Pagi yang Tidak Tipografis

Budi Santosa, yang secara resmi menyandang gelar 'Koordinator Harmonisasi Tampilan Digital' di Departemen Pengarsipan Data dan Estetika Visual (DPDEV), memulai harinya seperti biasa: dengan secangkir kopi instan yang rasanya lebih mirip air bekas cucian kaus kaki dan tatapan kosong ke arah layar monitor yang menampilkan logo departemen—sebuah lingkaran biru pudar dengan tulisan DPDEV menggunakan font Arial ukuran 12pt, sebuah pilihan yang Budi anggap sebagai kejahatan terhadap kemanusiaan tipografi, namun ia terlalu lelah untuk memperdebatkannya lagi.

Namun, pagi ini berbeda. Layar monitornya tidak menampilkan logo yang membosankan itu. Sebagai gantinya, terpampang halaman depan situs resmi DPDEV yang tampak seolah baru saja muntah pelangi digital. Judul utama, yang seharusnya berbunyi "Selamat Datang di Portal Informasi DPDEV", kini menjerit dalam Comic Sans berwarna hijau neon: **"HALO DUNIA! KAMI PUNYA DATA (MUNGKIN)!"**. Paragraf di bawahnya, yang biasanya berisi penjelasan misi departemen yang panjang dan bertele-tele, kini ditulis menggunakan Papyrus berwarna jingga menyala, dengan spasi antar huruf yang begitu lebar sehingga satu kalimat membutuhkan tiga kali scroll. Seluruh tata letak CSS-nya tampak seperti seseorang melempar segenggam kode ke dinding dan berharap yang terbaik. Tombol-tombol navigasi tumpang tindih, gambar-gambar melayang entah ke mana, dan footer situs kini berada di header, menampilkan pesan hak cipta untuk tahun 1998.

Budi memijat pelipisnya. Ini bukan sekadar *error*. Ini adalah sebuah deklarasi perang terhadap estetika.

## Efek Kupu-kupu atau Sekadar Kode yang Buruk?

Telepon di meja Budi berdering tanpa henti. Bukan hanya dari internal departemen, tapi juga dari luar. Laporan-laporan aneh mulai berdatangan. Departemen Transportasi melaporkan bahwa sistem penjadwalan kereta api tiba-tiba menampilkan semua keberangkatan dalam urutan alfabetis, bukan kronologis. Departemen Pertanian mengeluh bahwa sapi-sapi perah mereka mendadak hanya mau menghasilkan susu skim, padahal sebelumnya selalu *full cream*. Bahkan ada laporan tidak resmi dari petugas kebersihan bahwa semua kucing di sekitar gedung DPDEV mulai berjalan mundur.

"Ini pasti serangan siber!" seru Pak Hardiman dari divisi keamanan, seorang pria gempal yang keyakinannya pada konspirasi hanya dilampaui oleh kecintaannya pada donat kentang. "Pasti peretas internasional yang ingin mengacaukan data kita!"

Budi ragu. Mengacaukan data dengan mengubah font menjadi Comic Sans dan Papyrus? Itu bukan gaya peretas profesional. Itu lebih mirip gaya keponakannya yang berusia 12 tahun setelah diberi akses admin selama lima menit. Fokusnya kembali pada kode sumber halaman. `style.css` terlihat normal, setidaknya pada pandangan pertama. Namun, ada sesuatu yang aneh pada cara browser me-render elemen-elemen tersebut. Seolah-olah ada kekuatan tak terlihat yang secara aktif *memaksa* situs itu untuk tampil mengerikan.

"Budi!" Suara melengking Ibu Ratna, kepala departemen yang pemahamannya tentang teknologi setara dengan pemahaman seekor ikan mas tentang teori relativitas umum, memecah konsentrasi Budi. "Website kita... warnanya... terlalu *ceria*! Tidak mencerminkan wibawa departemen! Dan hurufnya itu, seperti tulisan tangan anak TK! Ganti segera! Buat lebih... *korporat* tapi tetap *humanis*! Paham?"

Budi menarik napas panjang. Menjelaskan konsep *font pairing* atau *specificity* dalam CSS kepada Ibu Ratna sama efektifnya dengan mencoba mengajari seekor badak bermain catur. "Siap, Bu. Sedang diusahakan," jawab Budi, sambil dalam hati bertanya-tanya apakah *resign* adalah pilihan karir yang lebih menjanjikan.

## Jejak Digital yang Mencurigakan

Budi mulai menelusuri direktori file di server. Mungkin ada file CSS liar yang di-inject entah bagaimana. Pencariannya membawanya pada sebuah file usang yang tersembunyi di folder bernama `_arsip_lama_JANGAN_DIBUKA`. Nama filenya: `legacy_final_banget_serius_v2_fix.css`. Nama file seperti itu biasanya pertanda buruk. Dengan gemetar, Budi membukanya.

Isinya sebagian besar adalah komentar. Baris-baris kode yang sudah tidak aktif, ditandai dengan `/*` dan `*/`. Namun, di antara lautan komentar itu, ada beberapa aturan CSS aktif yang tampak aneh. Salah satunya menargetkan elemen `body` dengan properti yang tidak dikenal: `-dpdev-reality-flux-balancer: comic-papyrus-mix !important;`.

"Apa-apaan ini?" gumam Budi. Properti CSS macam apa itu? Pasti sisa-sisa kode dari developer sebelumnya yang eksentrik. Budi pernah mendengar rumor tentang Pak Suryo, pendahulunya, seorang programmer jenius yang sedikit gila dan menghilang secara misterius setelah proyek "Optimalisasi Sinergi Data Lintas Dimensi" (nama proyek yang juga mencurigakan) dibatalkan.

Budi mencoba menghapus baris kode aneh itu. Komputernya berbunyi bip keras. Lampu di ruangan berkedip-kedip. Di luar jendela, ia bersumpah melihat seekor merpati terbang terbalik. Dengan cepat, Budi meng-undo perubahannya. Oke, mungkin baris itu lebih penting dari kelihatannya.

Pikirannya melayang pada Pak Hardiman yang ngotot soal serangan siber. Mungkin ini semacam *logic bomb* canggih? Atau mungkin servernya sendiri yang sudah lelah dengan konten DPDEV yang membosankan dan memutuskan untuk memberontak secara artistik? Semua kemungkinan terasa sama absurdnya.

## Pencerahan di Baris Komentar

Ibu Ratna kembali lagi, kali ini membawa contoh brosur bank yang menurutnya memiliki "font yang sangat meyakinkan". Budi merasa tekanan darahnya naik. Dalam keputusasaan, ia kembali membuka file `legacy_final_banget_serius_v2_fix.css`. Kali ini, ia membaca komentar-komentar di dalamnya dengan lebih teliti.

Di baris ke-17, tepat di atas properti `-dpdev-reality-flux-balancer`, ada sebuah komentar yang ditulis dengan gaya yang sangat tidak formal:

`/* PERINGATAN KERAS: Baris di bawah ini secara tidak sengaja terhubung ke output Stabilisator Kausalitas milik Departemen Sebelah (jangan tanya kenapa, panjang ceritanya, melibatkan kabel LAN yang salah colok dan petugas kebersihan yang terlalu bersemangat). Mengubah nilai properti ini dari 'comic-papyrus-mix' akan memutuskan sinkronisasi dan berpotensi menyebabkan gangguan minor pada realitas lokal, seperti perubahan preferensi susu sapi atau arah berjalan kucing. Untuk mengembalikan ke default (dan semoga memperbaiki semuanya), coba ganti nilainya jadi 'times-new-roman-safe-mode'. Semoga berhasil! -Suryo (yang mungkin sudah pindah ke dimensi lain saat kamu baca ini) */`

Budi terdiam. Jadi, bukan hacker. Bukan server error. Bukan *logic bomb*. Penyebabnya adalah kombinasi antara kabel LAN yang salah colok, petugas kebersihan yang terlalu rajin, eksperimen aneh departemen sebelah (Departemen Apa Sebenarnya yang Mereka Kerjakan?), dan kejeniusan gila pendahulunya. Dan solusi untuk kekacauan jadwal kereta, susu skim mendadak, dan kucing berjalan mundur adalah... mengganti nilai properti CSS menjadi 'times-new-roman-safe-mode'?

Dengan tangan yang sedikit gemetar, Budi mengubah nilai properti `-dpdev-reality-flux-balancer` menjadi `'times-new-roman-safe-mode'`. Ia menekan tombol simpan dan me-refresh halaman website DPDEV.

Seketika, halaman itu kembali normal. Logo DPDEV dengan font Arial 12pt yang membosankan tampil dengan sempurna. Tidak ada Comic Sans, tidak ada Papyrus, tidak ada warna neon. Semuanya kembali... biasa saja. Telepon di mejanya berhenti berdering. Dari interkom, terdengar pengumuman bahwa jadwal kereta telah kembali normal. Seorang kolega melongok dari pintu, berkata, "Aneh, kucing-kucing di luar sudah berjalan maju lagi."

Ibu Ratna muncul, tersenyum lebar. "Nah, Budi! Ini baru benar! Font-nya sangat... *andal*! Klasik! Saya suka! Pertahankan yang seperti ini!"

Budi hanya bisa mengangguk lemah. Ia menutup semua jendela kode, mematikan komputernya, dan memutuskan bahwa ia sangat, sangat membutuhkan liburan. Mungkin ke tempat yang sangat jauh dari kabel LAN dan properti CSS aneh.

---
**Illustration:** "A panicked office worker, Budi, staring wide-eyed at a computer screen displaying chaotically broken CSS code with Comic Sans and Papyrus fonts dominating the webpage. Outside his office window, surreal scenes unfold: cats walking backwards on the pavement, pigeons flying upside down, and confused people bumping into each other under a sky swirling with mismatched colors. The overall style should be humorous and slightly cartoonish, capturing the absurdity of the situation in a Douglas Adams-esque way."