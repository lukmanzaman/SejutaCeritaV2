# Regulasi Rapi Angka Besi

## Mengenai Formulir yang Lebih Kompleks dari Partitur Orkestra

Budi Santoso menatap formulir di tangannya dengan ekspresi wajah yang biasanya hanya terlihat pada orang yang baru saja diberitahu bahwa kucing kesayangannya sebenarnya adalah agen rahasia dari pemerintah Mongolia yang menyamar. Formulir itu, yang seharusnya hanya permohonan perpanjangan plat nomor kendaraan bermotor roda empat miliknya (sebuah sedan keluaran tahun entah kapan yang lebih sering batuk daripada berjalan), kini tampak lebih mirip manuskrip kuno yang ditulis dalam bahasa yang hanya dipahami oleh programmer web yang terlalu banyak minum kopi dan kurang tidur.

Di bagian atas, tertulis dengan huruf kapital yang tegas namun sedikit miring (sepertinya menggunakan `font-family: 'Arial', sans-serif; font-style: italic; transform: skewX(-5deg);` pikir Budi sekilas, sebelum menggelengkan kepala untuk mengusir pikiran aneh itu): DEPARTEMEN REGULASI VISUAL KENDARAAN BERMOTOR (DRVKB) – FORMULIR APLIKASI STILISTIKA IDENTITAS KENDARAAN VERSI 4.2.1b (REVISI MINOR).

Di bawahnya, alih-alih kolom sederhana untuk nama, alamat, dan nomor mesin, terdapat serangkaian kotak isian dengan label seperti:

*   `plate-background-color:` (Wajib diisi dengan kode Hex. Contoh: `#FFFFFF` untuk Putih Standar Pemerintah. Penggunaan gradien tidak diizinkan kecuali Anda memiliki Surat Izin Gradien Khusus – lihat Lampiran C, Sub-bagian 7, Paragraf 12).
*   `character-font-family:` (Pilihan terbatas pada 'DRVKB Sans', 'DRVKB Serif', atau 'DRVKB Mono'. Penggunaan Comic Sans akan mengakibatkan penolakan otomatis dan kemungkinan pemeriksaan kejiwaan).
*   `character-padding:` (Isikan nilai dalam `px` atau `em`. Default: `5px 10px`. Harap pastikan *padding* tidak menyebabkan *overflow* karakter keluar dari *bounding-box* plat).
*   `border-style:` (`solid`, `dashed`, atau `none`. Penggunaan `dotted` sedang dalam tahap uji coba beta dan memerlukan persetujuan tiga tingkat eselon).
*   `border-radius:` (Opsional, dalam `px`. Maksimal `3px`. Lebih dari itu dianggap terlalu *'web 2.0'* dan tidak sesuai dengan estetika birokrasi modern).

Budi menghela napas panjang. Napasnya terdengar seperti ban kempes di tengah jalan tol saat jam sibuk. Dia hanya ingin plat nomor baru. Dia tidak ingin mendesain ulang *homepage* pemerintah.

## Perdebatan Sengit Seputar Serif dan Sans-Serif di Kecepatan Tinggi

"Maaf, Pak," kata petugas di Loket 3, seorang wanita paruh baya dengan kacamata tebal yang bertengger di ujung hidungnya, seolah-olah kacamatanya sendiri pun ragu untuk terlalu dekat dengan dunia nyata. Namanya tertera di papan kecil: Ibu Siti (`font-weight: bold; text-decoration: underline; color: #333;`). "Formulir Bapak ada *syntax error* di baris ke-7."

Budi mengerjap. "Syntax error? Ini formulir plat nomor, Bu. Bukan kode komputer."

Ibu Siti mendesah pelan, suara yang menyiratkan kesabaran yang telah diuji selama bertahun-tahun oleh warga yang gagal memahami keindahan struktur data yang rapi. "Justru itu, Pak. Sejak Peraturan Menteri No. 1138/DRVKB/IX/2022 tentang Harmonisasi Tampilan Visual Aset Bergerak Nasional, setiap plat nomor dianggap sebagai elemen HTML *inline-block* dalam *dokumen* jalan raya nasional. Dan setiap elemen harus divalidasi sesuai standar W3C – maksud saya, standar DRVKB."

"Tapi saya cuma salah tulis kode warna. Saya tulis `#FFF` bukan `#FFFFFF`," protes Budi, menunjuk isian `plate-background-color`. "Kan sama saja artinya putih?"

"Secara visual mungkin ya, Pak," balas Ibu Siti, mengetuk-ngetukkan jarinya di layar monitor kuno yang menampilkan sesuatu yang tampak seperti *source code* plat nomor Budi. "Tapi secara *semantik* dan *best practice*, penulisan *hex shorthand* tidak disarankan untuk elemen sepenting plat nomor. Bisa menimbulkan ambiguitas pada *parser* di gerbang tol otomatis generasi berikutnya. Selain itu, Bapak memilih `DRVKB Serif` untuk karakter, tapi `padding`-nya hanya `3px`. Itu terlalu mepet, Pak. *Serif*-nya bisa *clipping* kalau dilihat dari sudut 45 derajat pada kecepatan di atas 60 km/jam. Sebaiknya gunakan `DRVKB Sans` jika ingin *padding* minimalis, atau naikkan *padding* jadi `7px 12px`."

Budi merasa kepalanya mulai berputar. Dia membayangkan mobilnya ditilang bukan karena ngebut, tapi karena *kerning* antar huruf di plat nomornya dianggap tidak harmonis oleh kamera pengawas lalu lintas yang baru di-upgrade dengan *plugin* analisis tipografi.

"Jadi... saya harus ganti *font* atau tambah *padding*?" tanya Budi lirih.

"Atau ajukan banding ke Komite Estetika Huruf," saran Ibu Siti dengan nada datar. "Sidangnya setiap Selasa ketiga. Bawa contoh cetak plat dalam skala 1:1 dan argumen tertulis minimal 500 kata tentang mengapa pilihan tipografi Anda tidak membahayakan keselamatan visual pengguna jalan lain."

Budi memutuskan untuk mengganti *font* saja. Hidupnya sudah cukup rumit tanpa harus berdebat tentang filosofi *serif*.

## Ketika `!important` Menjadi Simbol Anarki Jalanan

Sambil menunggu formulir barunya diproses (yang entah kenapa melibatkan proses kompilasi dan *deployment* ke *server* pusat DRVKB), Budi mendengar percakapan lirih dari dua orang di sebelahnya.

"Kau sudah dengar? Si 'Raja Krom' pakai `!important` lagi di `box-shadow`-nya," bisik pria kurus berkemeja kotak-kotak kepada temannya yang lebih gemuk.

"Serius? Gila itu orang. Sudah diperingatkan berkali-kali sama patroli *syntax*," balas si teman gemuk. "Katanya kemarin platnya jadi punya bayangan warna pelangi yang berkedip-kedip. Mengganggu fokus pengendara lain."

"Itulah gunanya `!important`, kan? Menimpa semua aturan standar. Dia bilang itu ekspresi kebebasan artistik," kata si pria kurus.

Budi menajamkan telinga. `!important`? Dalam CSS, itu adalah perintah sakti untuk memaksa sebuah aturan gaya diterapkan, mengabaikan aturan lain yang mungkin bertentangan. Penggunaannya sering dianggap sebagai jalan pintas yang buruk atau tanda keputusasaan seorang *developer*. Menggunakannya pada plat nomor terdengar... anarkis.

Dia membayangkan mobil-mobil dengan plat nomor yang memiliki `font-size: 72pt; font-family: 'Wingdings'; animation: blink 1s infinite;` berkeliaran di jalanan, menyebabkan kekacauan visual massal. Mungkin itulah alasan antrean di DRVKB selalu panjang. Bukan hanya karena birokrasi, tapi juga karena perang gaya CSS terselubung di jalan raya.

## Wahyu di Ruang Kepala Departemen yang Terlalu Rapi

Setelah tiga kali revisi formulir (sekali karena salah *unit* untuk `border-width`, sekali lagi karena lupa menambahkan *alt text* untuk kombinasi huruf-angka – "Untuk keperluan *screen reader* bagi petugas tuna netra," jelas Ibu Siti), Budi akhirnya dipanggil ke ruangan Kepala Departemen, Tuan Herman Widjaya.

Ruangan Tuan Herman sangat rapi. Terlalu rapi. Setiap benda di mejanya – tumpukan map, tempat pensil, bahkan *mousepad* – tampak diatur dengan presisi *pixel-perfect*. Di dinding, tergantung bukan lukisan atau foto keluarga, melainkan sebuah *frame* besar berisi cetakan kode CSS yang indah dan terstruktur rapi, dengan komentar-komentar yang menjelaskan setiap barisnya.

Tuan Herman sendiri adalah pria kecil berkacamata bundar dengan rambut disisir klimis ke samping. Dia menatap formulir Budi melalui aplikasi *code viewer* di komputernya.

"Hmm, Santoso, ya?" gumamnya. "Kode Anda... cukup *bersih*. Tidak ada *inline style* yang berlebihan, penggunaan kelas semantik cukup baik. Tapi... kenapa Anda memilih `background-color: #FEFEFE`? Kenapa tidak `#FFFFFF`?"

Budi tergagap. "Saya... saya pikir mungkin sedikit variasi..."

Tuan Herman menghela napas dramatis. "Pak Santoso, konsistensi adalah kunci! Bayangkan jika setiap plat nomor menggunakan *shade* putih yang sedikit berbeda! Akan terjadi kekacauan visual! Jalanan kita akan tampak seperti *website* amatir tahun 90-an!" Matanya berkilat di balik kacamata. "Saya tidak akan membiarkan itu terjadi. Dulu saya seorang *web designer*. Saya melihat kekacauan itu. *Tag* `<blink>`, *font* Comic Sans di mana-mana, tabel bersarang untuk *layout*... mengerikan! Ketika saya diberi kesempatan memimpin departemen ini, saya bersumpah untuk membawa keteraturan, keindahan, dan *validasi markup* ke dunia plat nomor!"

Budi akhirnya mengerti. Ini bukan tentang regulasi. Ini tentang trauma masa lalu seorang desainer web yang diberi kekuasaan terlalu besar. Seluruh sistem CSS plat nomor ini adalah proyek pribadi Tuan Herman untuk menyembuhkan luka batinnya dengan memaksakan keteraturan pada plat besi jutaan orang.

"Jadi... harus `#FFFFFF` ya, Pak?" tanya Budi pelan.

"Tentu saja!" seru Tuan Herman. "Dan pastikan `letter-spacing` disetel ke `0.1em` untuk keterbacaan optimal dari jarak 50 meter. Saya tidak mau ada *ambiguitas* antara angka 1 dan huruf I lagi!"

Entah bagaimana, Budi berhasil keluar dari ruangan itu dengan formulir yang akhirnya disetujui. Plat nomor barunya akan dicetak dan dikirim dalam 7-10 hari kerja (atau lebih lama jika ada masalah *server deployment*).

## Epilog: Terkontaminasi Kode

Di jalan pulang, mengendarai mobilnya yang kembali batuk-batuk, Budi Santoso mendapati dirinya secara tidak sadar memperhatikan plat nomor mobil di depannya.

"Hmm," gumamnya pada diri sendiri. "*Margin* bawahnya agak terlalu lebar. Dan *font-weight*-nya sepertinya cuma 300. Kurang kontras dengan latar belakang `#ECECEC`-nya. Mungkin perlu sedikit `text-shadow` untuk *readability*..."

Dia berhenti. Apa yang baru saja dia pikirkan? Oh tidak. Sistem itu telah meracuninya. Dia melihat plat nomor dan yang terpikir adalah kode CSS. Mungkin dia butuh liburan. Atau mungkin dia harus mulai belajar JavaScript untuk meretas sistem lampu lalu lintas. Pikiran terakhir itu terasa sedikit lebih menarik.

---
**Illustration:** "A man with a confused expression (Budi Santoso) standing at a bureaucratic counter, arguing with a stern-looking female clerk (Ibu Siti). On the counter is an old CRT monitor displaying complex CSS code related to license plates. The background shows a chaotic office environment with signs like 'Font Validation Queue' and 'Padding Adjustment Section'. The overall style should be whimsical and slightly absurd, reminiscent of bureaucratic satire."