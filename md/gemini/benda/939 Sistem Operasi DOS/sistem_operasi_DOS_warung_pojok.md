# Anomali Warung Pojok Berbasis Prompt Perintah

Warung Pojok "Sumber Rejeki Digital" tidak tampak terlalu aneh dari luar. Terletak di persimpangan jalan yang ramai oleh lalu lalang knalpot batuk dan klakson sporadis, ia tampak seperti ribuan warung sejenisnya: dinding semi permanen, spanduk pudar menawarkan Indomie rebus dan es teh manis, serta aroma samar minyak goreng yang telah bertugas melebihi masa baktinya. Namun, begitu melangkah masuk, keanehan mulai merayap seperti bug dalam kode yang ditulis terburu-buru.

Alih-alih mesin kasir modern atau bahkan kalkulator sederhana, di atas meja reyot yang kakinya diganjal tumpukan koran bekas, bertengger sebuah komputer personal berwarna krem kusam. Monitor CRT-nya yang cembung menampilkan kursor hijau berkedip monoton di depan prompt `C:\>`. Inilah jantung operasional warung, sebuah relik teknologi bernama "Si Blinking Kursor", yang dijalankan dengan sistem operasi legendaris: DOS. Dan satu-satunya orang yang mengerti bahasa mesin purba ini adalah pemilik warung, Mbah Kromodisket.

## Babak Pertama: C:\> SELAMAT_DATANG

Mbah Kromodisket, seorang pria sepuh dengan kacamata tebal melorot di hidung dan peci yang sedikit miring, memandang layar dengan khusyuk. Jemarinya yang keriput menari di atas keyboard mekanik yang tombolnya sudah menguning, mengeluarkan bunyi klik-klak ritmis yang anehnya menenangkan di tengah keriuhan pagi.

"Pesan apa, Nak?" tanyanya tanpa menoleh, matanya masih terpaku pada kursor yang berkedip.

Seorang pemuda berkacamata dengan ransel menggembung, yang jelas bukan pelanggan tetap, mendekat ragu. Namanya Purnomo Byte, mahasiswa semester tiga jurusan Teknik Informatika yang tersesat mencari tempat sarapan murah. Matanya membelalak melihat setup Mbah Kromodisket.

"Eh... Nasi uduk ada, Mbah?" tanya Purnomo, lebih tertarik pada komputer daripada menu.

"Sebentar," gumam Mbah Kromodisket. Tangannya mengetik cepat: `DIR A:\MENU /P`. Layar menampilkan daftar file: `NASI_UDUK.TXT`, `LONTONG_SAYUR.DOC`, `GORENGAN.BAT`, `KOPI_HITAM.COM`. "Oh, ada. Mau pakai lauk apa?"

Purnomo menunjuk tempe orek dan telur balado di etalase kaca.

Mbah Kromodisket mengangguk. `COPY A:\MENU\NASI_UDUK.TXT C:\PESANAN\PURNOMO.NEW /V`. Komputer berderik sejenak. `APPEND C:\PESANAN\PURNOMO.NEW A:\LAUK\TEMPE_OREK.DAT + A:\LAUK\TLR_BLD.DAT`. Sebuah bunyi *bip* singkat terdengar. "Sudah masuk sistem. Mau minum apa?"

"Es teh manis saja, Mbah."

`TYPE A:\MINUMAN\ES_TEH_MANIS.PRN > LPT1`. Sebuah printer dot matrix di sudut ruangan menderu hidup, mencetak struk pesanan dengan suara khasnya yang melengking. Di struk itu tertulis: `NASI UDUK + TEMPE OREK + TLR BLD. ES TEH MANIS. TOTAL: Rp 12.000,-`.

Purnomo ternganga. "Mbah... ini... ini serius pakai DOS?"

"Loh, memangnya kenapa, Nak?" Mbah Kromodisket akhirnya menoleh, menatap Purnomo dari balik kacamatanya. "Si Blinking Kursor ini sudah menemani Mbah sejak warung ini buka. Andal, tidak rewel, asal dikasih perintah yang benar."

"Tapi... kan sudah ada Windows, Mbah? Atau sistem kasir Android? Lebih praktis, ada antarmuka grafis..."

Mbah Kromodisket terkekeh pelan. "Antarmuka grafis itu bikin pusing. Terlalu banyak gambar, terlalu banyak klik. Lebih enak begini, langsung ke intinya. `C:\>` itu jelas, lugas. Mau apa, ketik. Selesai."

Purnomo ingin membantah, menjelaskan tentang efisiensi, multitasking, dan kemudahan penggunaan, tapi kata-kata itu tersangkut di tenggorokannya saat melihat Mbah Kromodisket menepuk-nepuk casing komputer dengan sayang. Ada sesuatu yang... fundamental dalam hubungan antara pria tua itu dan mesin kuno tersebut. Sesuatu yang melampaui sekadar utilitas.

Sementara Purnomo menyantap nasi uduknya (yang ternyata enak luar biasa), ia mengamati Mbah Kromodisket melayani pelanggan lain. Seorang ibu-ibu memesan lontong sayur dengan perintah `LOADHIGH A:\MENU\LONTONG_SAYUR.DOC /KERUPUK=BANYAK`. Seorang bapak-bapak meminta kopi hitam pekat: `EXEC KOPI_HITAM.COM /GULA=SEDIKIT /PANGGILAN=MAS_BRO`. Semuanya berjalan lancar, meski dengan jeda bunyi *bip*, *derik*, dan *klak* yang konstan.

Namun, Purnomo, dengan jiwa teknisi mudanya yang bergelora, melihat potensi masalah. Bagaimana jika disket A: rusak? Bagaimana jika terjadi `Bad sector` di hard drive C:? Bagaimana dengan backup data pesanan?

"Mbah," Purnomo memberanikan diri setelah selesai makan, "Pernah kepikiran untuk backup data resep atau data pelanggan?"

Mbah Kromodisket tersenyum misterius. "Si Blinking Kursor punya caranya sendiri, Nak. Kadang dia kasih pesan `Abort, Retry, Fail?` kalau ada yang tidak beres. Itu tandanya Mbah harus istirahat sejenak, minum kopi dulu."

"Bukan itu maksud saya, Mbah. Maksudnya salinan data..."

"Oh, salinan?" Mbah Kromodisket meraih sebuah kotak kardus usang dari bawah meja. Isinya penuh dengan floppy disk 3.5 inci berlabel aneh: `RESEP_RAHASIA_PART1.IMG`, `DAFTAR_UTANG_PAK_RT.BAK`, `RAMALAN_CUACA_SAMBAL.DAT`, `CHKDSK_REPORT_JAN98.TXT`. "Ini, Nak. Salinan. Setiap purnama, Mbah jalankan perintah `XCOPY C:\*.* A: /S /E /V`. Aman terkendali."

Purnomo menelan ludah. Metode backup manual ke floppy disk di era cloud storage. Ini bukan sekadar warung kuno, ini adalah museum teknologi interaktif yang menyajikan makanan enak. Dan ada satu disket yang menarik perhatiannya, sedikit terpisah dari yang lain, dengan label tulisan tangan yang rapi: `JGN_DIJALANKAN_KECUALI_DARURAT.EXE`.

## Babak Kedua: Error 404: Sambal Not Found

Kehidupan di Warung Pojok "Sumber Rejeki Digital" berjalan dalam ritme DOS-nya yang unik selama beberapa minggu. Purnomo menjadi pelanggan semi-tetap, lebih karena rasa penasaran teknologinya daripada kebutuhan sarapan. Ia mencoba memahami logika Mbah Kromodisket dan Si Blinking Kursor. Ia belajar bahwa perintah `FORMAT C:` bukan berarti menghapus hard drive, tapi membersihkan meja pelanggan. `DELTREE /Y C:\SAMPAH` digunakan untuk membuang sisa makanan. Dan `SCANDISK` dijalankan Mbah Kromodisket setiap pagi sambil menyeruput kopi, seolah memeriksa kesehatan warung itu sendiri.

Suatu pagi, Purnomo datang dan mendapati suasana warung sedikit berbeda. Mbah Kromodisket tampak gelisah, mengetik perintah demi perintah dengan kerutan dalam di dahinya. Si Blinking Kursor hanya merespons dengan serangkaian bunyi *bip* yang melengking dan pesan `File not found` berulang kali.

"Ada masalah, Mbah?" tanya Purnomo khawatir.

"Sambal, Nak. Resep sambal andalan Mbah... hilang dari sistem," jawab Mbah Kromodisket, suaranya serak. "Mbah ketik `TYPE C:\RESEP\SAMBAL_ANDALAN.TXT`, jawabnya `File not found`. Padahal kemarin masih ada."

Purnomo mendekat. "Coba Mbah ketik `DIR C:\RESEP`. Mungkin namanya salah ketik?"

Mbah Kromodisket mencoba. Hasilnya muncul: `GULAI_NANGKA.DAT`, `RENDANG_SAPI.CFG`, `OPOR_AYAM.SYS`... tapi tidak ada `SAMBAL_ANDALAN.TXT`.

"Wah, gawat ini, Mbah," kata Purnomo. "Sambal itu kan jiwa warung ini."

"Tepat sekali, Nak! Tanpa sambal itu, nasi goreng jadi hambar, ayam penyet kurang nendang. Ini bukan sekadar bumbu, ini... ini *kernel* dari rasa masakan Mbah!" seru Mbah Kromodisket panik.

Pelanggan mulai berdatangan dan kecewa mendengar kabar ketiadaan sambal legendaris. Bu Surtini yang biasa memesan `FORMAT A: /NASI_UDUK /SAMBAL=LEVEL_NERAKA` tampak murung. Pak Broto, si pemesan `EXEC KOPI_HITAM.COM /PANGGILAN=MAS_BRO`, bahkan menolak kopinya karena dianggap kurang 'greget' tanpa aroma sambal yang biasa menguar di udara.

Purnomo merasa terpanggil. Ini kesempatannya membuktikan keunggulan pengetahuan teknologinya. "Tenang, Mbah. Mungkin filenya tidak sengaja terhapus. Kita bisa coba pakai perintah `UNDELETE`."

Ia mengambil alih keyboard. `UNDELETE C:\RESEP\SAMBAL*.*`. Komputer berpikir sejenak, lalu menampilkan: `No deleted files found matching SAMBAL*.*`.

Purnomo mencoba lagi. `CHKDSK C: /F`. Proses berjalan lambat, menampilkan peta cluster hard drive yang penuh dengan simbol-simbol aneh. Setelah beberapa menit, hasilnya: `No errors found`.

"Aneh," gumam Purnomo. "Filenya tidak terhapus, hard drive tidak error. Kemana perginya file resep sambal itu?"

Mbah Kromodisket menggeleng lemah. "Mbah tidak tahu, Nak. Mungkin Si Blinking Kursor sedang... ngambek?"

"Komputer tidak bisa ngambek, Mbah. Pasti ada penjelasan logis." Purnomo berpikir keras. Ia teringat sesuatu. "Mbah, disket-disket backup itu! Mungkin resepnya ada di salah satu disket?"

Mbah Kromodisket menunjuk kotak kardus di bawah meja. Purnomo mulai memeriksa label-label disket satu per satu. `RESEP_RAHASIA_PART1.IMG` terdengar menjanjikan, tapi setelah dimasukkan dan diperiksa (`DIR A:`), isinya hanya file-file gambar resolusi rendah tak jelas. `RAMALAN_CUACA_SAMBAL.DAT` ternyata berisi data temperatur dan kelembaban acak.

Mata Purnomo tertuju pada disket yang dulu menarik perhatiannya: `JGN_DIJALANKAN_KECUALI_DARURAT.EXE`.

"Mbah, disket ini... isinya apa?" tanya Purnomo, memegangnya dengan hati-hati.

Wajah Mbah Kromodisket berubah serius. "Itu... itu program khusus, Nak. Dibuat oleh teman Mbah dulu, seorang programmer nyentrik. Katanya, ini untuk 'reset' kalau ada masalah yang tidak bisa diatasi perintah biasa. Tapi Mbah belum pernah berani menjalankannya."

"Darurat kan, Mbah? Sambal hilang ini darurat!" desak Purnomo, adrenalin teknologinya memuncak. "Kita tidak punya pilihan lain!"

Mbah Kromodisket ragu sejenak, memandang Si Blinking Kursor yang masih menampilkan prompt `C:\>`. Akhirnya, ia mengangguk pelan. "Baiklah, Nak. Coba saja. Tapi hati-hati."

Purnomo memasukkan disket itu ke drive A:. Bunyi *krek-krek* khas floppy drive terdengar. Ia mengetik: `A:`. Prompt berubah menjadi `A:\>`. Lalu, dengan jari sedikit gemetar, ia mengetik nama file itu: `JGN_DIJALANKAN_KECUALI_DARURAT.EXE` dan menekan Enter.

## Babak Ketiga: Reboot Jagat Persambalan

Layar monitor berkedip liar. Teks-teks aneh dalam bahasa pemrograman yang tidak Purnomo kenali bergulir cepat. Bunyi *bip* berubah menjadi serangkaian nada minor yang mengganggu. Printer dot matrix mulai mencetak karakter acak tanpa henti. Lampu neon di warung berkedip-kedip seperti dalam film horor kelas B.

"Nak Purnomo! Apa yang terjadi?!" seru Mbah Kromodisket panik.

"Saya tidak tahu, Mbah! Sepertinya ini bukan program reset biasa!" balas Purnomo, berusaha membaca teks di layar yang bergulir terlalu cepat. Ia menangkap beberapa kata: `INITIALIZING SPICE MATRIX...`, `CALIBRATING CAPSAICIN CORE...`, `DEFRAGMENTING FLAVOR SECTORS...`, `WARNING: REALITY DISTORTION IMMINENT...`.

Tiba-tiba, semuanya berhenti. Layar kembali menampilkan prompt `C:\>`, seolah tidak terjadi apa-apa. Lampu neon stabil. Printer diam.

Purnomo dan Mbah Kromodisket saling pandang, napas mereka terengah.

"Sudah selesai?" bisik Mbah Kromodisket.

"Sepertinya begitu," jawab Purnomo ragu. "Coba Mbah cek lagi resep sambalnya."

Mbah Kromodisket mengetik `TYPE C:\RESEP\SAMBAL_ANDALAN.TXT`.

Layar menampilkan:

```
===================================
RESEP SAMBAL ANDALAN VERSI 7.12b
(Patch Notes: Penyesuaian Realitas Minor)
===================================

Bahan:
- 1 Genggam Cabai Rawit Merah (dari dimensi pedas alternatif)
- 5 Siung Bawang Merah (yang telah merenungkan arti keberadaan)
- 3 Siung Bawang Putih (yang kebal terhadap argumen logis)
- 1 Buah Tomat (yang matang karena tekanan sosial)
- Terasi Secukupnya (hasil fermentasi paradoks waktu)
- Garam Laut Purba (mengandung jejak Big Bang)
- Gula Jawa Cair (diekstraksi dari pohon konsep manis)
- Minyak Goreng Jelantah Kosmik (opsional, untuk rasa otentik)

Instruksi:
1. Ulek semua bahan dengan tingkat kesabaran di atas rata-rata.
2. Jangan mempertanyakan asal-usul bahan. Ini akan menyebabkan error komputasi rasa.
3. Tumis hingga aroma menyebabkan tetangga sebelah mempertanyakan pilihan hidup mereka.
4. Sajikan dengan peringatan: Dapat menyebabkan pergeseran persepsi sementara terhadap warna primer.

PERHATIAN: Jangan pernah mencoba mengganti terasi dengan `NULL`. Hasilnya tidak dapat diprediksi dan kemungkinan melibatkan entitas non-Euclidean.

(c) 199X - Divisi Kuliner Absurd - Hak Cipta Dilindungi Undang-Undang Kausalitas
```

Purnomo membaca resep itu dengan mulut ternganga. "Mbah... ini... ini bukan resep biasa."

Mbah Kromodisket malah tersenyum lebar. "Ah, syukurlah! Resepnya kembali! Sedikit... diperbarui, sepertinya. Tapi intinya masih sama." Ia menoleh ke Purnomo. "Terima kasih, Nak. Kamu sudah menyelamatkan *kernel* warung ini."

Tiba-tiba, aroma sambal yang luar biasa kuat dan kompleks mulai menguar dari arah dapur, padahal belum ada yang memasak. Aromanya pedas, gurih, sedikit manis, dengan hint aneh yang mengingatkan Purnomo pada bau ozon setelah badai petir dan perpustakaan tua.

Bu Surtini yang masih menunggu di luar berseru, "Nah! Itu dia baunya! Akhirnya!"

Purnomo masih bingung. "Tapi... bagaimana bisa? Kita belum masak apa-apa."

Mbah Kromodisket menunjuk Si Blinking Kursor. "Program tadi, Nak. Sepertinya bukan cuma mengembalikan file resep. Dia... dia *mengkompilasi* sambalnya langsung ke realitas."

Purnomo merasa otaknya butuh di-defrag. Komputer DOS yang menjalankan program misterius dari disket darurat, yang ternyata bisa memanifestasikan sambal dari resep absurd yang melibatkan bahan dari dimensi lain? Ini sudah melampaui batas mata kuliah Struktur Data dan Algoritma manapun.

Sejak hari itu, Warung Pojok "Sumber Rejeki Digital" kembali normal, atau senormal mungkin untuk warung yang dijalankan dengan DOS dan kini menyajikan sambal hasil kompilasi realitas. Sambalnya memang terasa sedikit berbeda – lebih nendang, lebih kompleks, dan kadang-kadang membuat orang yang memakannya melihat warna ungu kehijauan selama beberapa menit – tapi pelanggan menyukainya.

Purnomo masih sering datang, bukan lagi untuk 'memperbaiki' sistem, tapi untuk belajar. Ia sadar bahwa ada jenis logika lain di dunia ini, logika yang tidak selalu bisa dijelaskan dengan `IF THEN ELSE` atau loop `FOR`. Logika Mbah Kromodisket dan Si Blinking Kursor, logika di mana `Bad command or file name` bisa berarti "coba tambahkan sedikit terasi lagi", dan di mana program dari disket usang bisa 'memasak' sambal paling enak (dan paling aneh) di alam semesta yang diketahui. Ia bahkan mulai mencatat perintah-perintah Mbah Kromodisket, berharap suatu hari bisa menulis disertasi tentang "Etnokomputasi Kuliner Berbasis Command Line Interface". Disket `JGN_DIJALANKAN_KECUALI_DARURAT.EXE` disimpan Mbah Kromodisket di tempat yang sangat aman, di dalam kaleng biskuit Khong Guan kosong, di sebelah tumpukan disket backup lainnya. Mungkin suatu hari nanti dibutuhkan lagi, siapa tahu? Dunia, seperti halnya sistem operasi tua, penuh dengan kemungkinan error dan kejutan yang tak terduga.

---
**Illustration:** "A humorous scene inside a cramped Indonesian corner food stall (warung pojok). An old man (Mbah Kromodisket) with thick glasses sits intensely focused on a very old, beige DOS computer monitor displaying a green C:\> prompt. He's typing on a clunky keyboard. Next to him, a young, bewildered student (Purnomo Byte) stares wide-eyed at the screen. In the background, visible ingredients like chili peppers and onions are inexplicably glowing faintly, and a dot matrix printer is spewing out a long scroll of random characters. The overall atmosphere is a chaotic yet oddly mundane blend of traditional Indonesian stall and bizarre retro-tech."