# Perintah Gagal Eksekusi di Lautan Luas

Kapal pesiar *MS Grandeur Glitch* seharusnya menjadi puncak kemewahan terapung, sebuah oase hedonisme di Samudra Silikon yang biru pekat. Brosurnya menjanjikan kolam renang dengan air terjun buatan, kasino berkilauan, dan santapan malam di bawah bintang-bintang artifisial yang berkedip sopan. Namun, ada satu detail kecil yang terlupakan dalam materi promosi: seluruh keajaiban teknologi ini, dari sistem navigasi hingga mesin pembuat es batu di bar, dijalankan oleh sistem operasi DOS versi 3.1, lengkap dengan antarmuka baris perintah dan monitor CRT berwarna hijau amber yang tersebar di seluruh kapal.

Perjalanan dimulai dengan cukup lancar, jika 'lancar' bisa diartikan sebagai Kapten Oktavianus "Okta" Byte yang harus mengetikkan `C:\NAVIGASI\BELOK KANAN 15 DERAJAT` setiap kali kapal perlu mengubah arah, atau Kepala Mesin Eugenia "Geni" Floppy yang menghabiskan paginya menyalin *patch* terbaru untuk sistem pendingin dari satu set disket 5.25 inci ke set lainnya. Para penumpang, campuran antara pensiunan kaya dan sosialita yang mudah bosan, mencoba menyesuaikan diri dengan kenyataan bahwa layar sentuh di kabin mereka hanya menampilkan prompt `C:\>`, menunggu perintah yang tidak mereka ketahui.

## ## Kesalahan Sintaks di Ruang Kemudi

Kapten Okta Byte adalah pria dengan kesabaran setipis lapisan ozon di atas pabrik pembuat semprotan rambut tahun 80-an. Ia duduk tegap di kursinya yang dilapisi beludru imitasi, jari-jarinya melayang di atas keyboard mekanik yang berbunyi *clack-clack* memuaskan setiap kali ditekan. Di depannya, layar monitor hijau menampilkan serangkaian teks yang bergerak cepat, status berbagai subsistem kapal.

"Kecepatan?" tanya Perwira Pertama, seorang pria muda bernama Aksara Mono, yang tugas utamanya adalah membacakan *output* layar kepada Kapten.

Kapten Okta mengetik: `C:\MESIN\CEK_KECEPATAN.EXE` lalu menekan Enter.
Layar berkedip, lalu menampilkan: `KECEPATAN SAAT INI: 14.7 SIMPUL LAUT. STATUS: OKE DOKEY.`

"Empat belas koma tujuh simpul, Kapten," lapor Aksara. "Status... oke dokey."

Kapten Okta mengangguk tanpa ekspresi. Istilah 'oke dokey' adalah hasil modifikasi kode oleh teknisi sebelumnya yang menganggap dirinya lucu. Kapten sudah mencoba menggantinya dengan `STATUS: NOMINAL`, tetapi setiap kali ia mengedit file `STATUS.BAT`, sistem pendingin air minum entah kenapa mulai mengeluarkan soda rasa anggur. Ia memutuskan 'oke dokey' adalah harga kecil yang harus dibayar demi air putih.

Tiba-tiba, alarm berbunyi nyaring. Bukan alarm modern yang melengking, melainkan serangkaian bunyi *beep* monoton dari *speaker* PC internal di konsol utama, seperti nada panggil modem yang sedang sekarat.

"Apa itu?" tanya Kapten Okta, jarinya menegang di atas keyboard.

Aksara menunjuk ke layar. "Peringatan, Kapten! `Error 69: File CABIN_LUXURY_TOILET_FLUSH_PROTOKOL.DLL tidak ditemukan atau korup.` Di sektor buritan dek C!"

Kapten menghela napas. Ini sering terjadi. "Geni!" panggilnya melalui interkom internal yang suaranya seperti radio AM rusak. "Masalah toilet lagi. Sektor buritan, dek C. Bawa disket cadangan `TOILETFLUSH_PATCH_V2.1.IMG`."

Terdengar suara statik, lalu suara Geni yang serak. "Siap, Kapten! Sedang memformat disket baru. Yang lama sepertinya kena bad sector... atau mungkin kecoa."

Kapten Okta kembali ke konsolnya. Ia perlu menstabilkan kapal sedikit karena alarm toilet ini kadang menyebabkan getaran minor pada sistem navigasi. Ia mengetik: `C:\NAVIGASI\STABILKAN_POSISI /URGENT`

Layar menampilkan: `Kesalahan Sintaks.`

Kapten mengerutkan dahi. Ia mengetik lagi, lebih hati-hati: `C:\NAVIGASI\STABILKAN_POSISI /URGENT`

Layar menampilkan: `Perintah Tidak Dikenal atau Nama File Salah.`

"Aksara," kata Kapten dengan nada berbahaya. "Sejak kapan perintah stabilisasi diubah?"

Aksara memeriksa log perubahan sistem, sebuah buku catatan spiral tebal yang ditulis tangan. "Menurut catatan... kemarin jam 14:03, teknisi magang, si Beno, melakukan 'optimalisasi direktori'. Dia bilang dia mengganti nama beberapa file .EXE menjadi .COM karena 'lebih efisien' katanya."

Kapten Okta memejamkan mata sejenak. Beno si anak magang. Anak itu mengira ekstensi file adalah pilihan gaya hidup. "Cari tahu nama file barunya. Cepat!"

Sementara Aksara panik membolak-balik buku catatan, kapal mulai miring perlahan ke kiri. Di ruang makan utama, para penumpang yang sedang menikmati sarapan prasmanan melihat piring sereal mereka meluncur pelan melintasi meja.

## ## Drama Disket dan Debugging di Ruang Mesin

Eugenia "Geni" Floppy adalah ratu di kerajaannya yang panas, berisik, dan berbau ozon samar: ruang mesin *MS Grandeur Glitch*. Dindingnya dipenuhi rak-rak berisi komputer desktop beige model lama, masing-masing terhubung dengan kabel pita abu-abu tebal ke berbagai perangkat mekanis kapal. Kipas pendingin berdengung keras, mencoba melawan panas yang dihasilkan oleh tabung vakum (ya, beberapa sistem vital masih menggunakan tabung vakum yang dikendalikan oleh antarmuka DOS) dan prosesor 286 yang bekerja keras.

Geni sedang berlutut di depan sebuah *drive* disket 5.25 inci yang terhubung ke sistem sanitasi. Ia baru saja selesai memformat disket baru – sebuah proses yang melibatkan pengetikan `FORMAT A: /S /V:TOILETPATCH`, menunggu dengan sabar bunyi *grinding* dan *whirring* yang khas, dan sesekali meniup debu dari kepala baca/tulis *drive*.

"Oke, cantik," gumamnya pada disket itu. "Saatnya bekerja." Ia memasukkan disket berisi salinan `TOILETFLUSH_PATCH_V2.1.IMG` ke *drive* lain dan mulai mengetik perintah salin: `COPY B:\TOILETFLUSH_PATCH_V2.1.IMG A:`

Layar menampilkan: `Membaca dari drive B:... Menulis ke drive A:...`

Tiba-tiba, lampu indikator *drive* A berkedip-kedip tak menentu, diikuti bunyi *krrrk-clunk* yang mengerikan. Pesan di layar berubah: `Kesalahan Tulis Drive A: Batal, Ulangi, Gagal?`

"Oh, tidak, tidak, tidak," desah Geni. Ia memilih 'Ulangi'. Bunyi *krrrk-clunk* terdengar lagi. `Kesalahan Tulis Drive A: Batal, Ulangi, Gagal?` Ia mencoba 'Batal'.

Layar menampilkan: `Operasi Dibatalkan. File mungkin korup.`

Geni menepuk sisi komputer dengan frustrasi. "Kenapa selalu saat genting?" keluhnya pada seekor tikus putih kecil yang mengintip dari balik tumpukan manual DOS tebal. Tikus itu bernama Algoritma, dan Geni yakin ia memahami kompleksitas sistem FAT16 lebih baik daripada kebanyakan kru.

Interkom berbunyi lagi. Suara Kapten Okta terdengar tegang. "Geni! Status stabilisasi? Kami miring seperti Menara Pisa setelah makan malam terlalu banyak!"

"Sedang diusahakan, Kapten!" balas Geni, sambil panik mencari disket *boot* darurat untuk mencoba menjalankan CHKDSK pada *drive* A. "Ada sedikit... anomali I/O di sistem sanitasi. Sepertinya mempengaruhi... segalanya?"

"Bagaimana bisa protokol pembilasan toilet mempengaruhi giroskop kapal?!" suara Kapten meninggi, sebuah kejadian langka.

"Arsitektur terpadu, Kapten!" seru Geni, setengah bangga, setengah putus asa. "Semua terhubung melalui file *batch* induk `AUTOEXEC.BAT` yang sangat kompleks dan, terus terang, sedikit temperamental. Jika satu bagian gagal memuat variabel lingkungan dengan benar..."

"...seluruh kapal bisa terbalik saat mencoba menyeduh kopi?" Kapten menyelesaikan kalimatnya dengan nada pasrah.

"Secara teoritis, ya," jawab Geni. "Saya sedang mencoba *boot* ulang subsistem sanitasi dari disket darurat. Beri saya lima menit... atau mungkin satu jam, tergantung berapa banyak *bad sector* yang harus saya tandai secara manual."

Di ruang kemudi, Kapten Okta menatap layar yang masih menampilkan `Perintah Tidak Dikenal`. Kapal sekarang miring sekitar 10 derajat. Beberapa penumpang mulai berteriak pelan. Aksara akhirnya menemukan catatan Beno: `Optimalisasi Navigasi: STABILKAN_POSISI.EXE -> STAB.COM`.

Kapten dengan cepat mengetik: `C:\NAVIGASI\STAB.COM /URGENT`
Layar berkedip. Lalu menampilkan: `Memulai prosedur stabilisasi... Harap tunggu.`

Perlahan, sangat perlahan, kapal mulai kembali tegak. Kapten Okta bersandar di kursinya, lega. "Aksara," katanya dengan tenang. "Setelah ini selesai, ketikkan perintah `C:\HRD\PECAT_MAGANG.BAT /NAMA=BENO /ALASAN="Efisiensi Berbahaya"`."

## ## Dialog Prompt Perintah dengan Penumpang Bingung

Sementara kru sibuk mengatasi krisis teknologi prasejarah, para penumpang mencoba menjalani liburan mewah mereka. Pak Herman Sentosa, seorang pensiunan akuntan, justru merasa sangat nyaman. Ia menemukan salah satu terminal publik di perpustakaan kapal, yang biasanya digunakan untuk mencari buku (melalui perintah `DIR C:\PERPUSTAKAAN\*.TXT | FIND "JUDUL BUKU"`).

Pak Herman duduk di depan layar hijau, senyum tipis di wajahnya. Ia berhasil menemukan salinan `AS-EASY-AS.EXE`, program spreadsheet favoritnya dari tahun 1988, yang entah bagaimana tersimpan di direktori `C:\GAMES\LAIN2`. Ia sedang asyik membuat tabel anggaran hipotetis untuk kapal pesiar impiannya sendiri.

"Permisi," sebuah suara tajam memecah konsentrasinya. Ibu Esmeralda Cakrawala berdiri di sampingnya, wajahnya menunjukkan campuran antara kebingungan dan kemarahan. Ia mengenakan gaun malam berpayet meskipun saat itu baru jam 10 pagi. "Anak muda," katanya (Pak Herman berusia 70 tahun), "Bisakah Anda bantu saya? Saya mencoba memesan pijat batu panas di kabin saya, tapi benda ini..." Ia menunjuk jijik pada layar `C:\>` di terminal lain. "...terus menanyakan 'Perintah atau nama file salah'."

Pak Herman menoleh dari spreadsheetnya. "Ah, Ibu. Anda harus mengetik perintah yang benar. Untuk layanan kamar, saya rasa perintahnya ada di direktori `LAYANAN`. Coba ketik `CD C:\LAYANAN` lalu tekan Enter."

Ibu Esmeralda menatapnya kosong. "Ketik apa? CD? Saya mau pijat, bukan mendengarkan musik!"

"Bukan, Bu. CD itu *Change Directory*," Pak Herman menjelaskan dengan sabar. "Itu cara Anda berpindah folder di sistem ini."

"Folder? Apa itu folder? Kenapa tidak ada gambar ikon spa saja yang bisa saya klik?" rengek Ibu Esmeralda.

Tiba-tiba, layar di depan Ibu Esmeralda berkedip dan menampilkan teks dalam kotak:

```
+------------------------------------------+
|                                          |
|  Tampaknya Anda sedang mencoba memesan   |
|  layanan mewah. Apakah Anda ingin bantuan?|
|                                          |
|  * Ketik 'HELP PIJAT' untuk info pijat.  |
|  * Ketik 'EXIT' untuk keluar.           |
|  * Ketik 'FORMAT C:' untuk... sesuatu.  |
|                                          |
|                                CLippy 2.0|
+------------------------------------------+
```

"Nah! Akhirnya!" seru Ibu Esmeralda. "Benda ini bicara padaku! Clippy 2.0? Nama yang aneh." Ia mendekat ke keyboard dan dengan satu jari mengetik: `PIJAT BATU PANAS SEKARANG DI KABIN SUITE PRESIDENSIAL`. Lalu ia menekan Enter.

Layar menampilkan: `Perintah Tidak Dikenal atau Nama File Salah.` Kotak CLippy 2.0 muncul lagi, kali ini dengan pesan: `Saya tidak mengerti 'PIJAT BATU PANAS SEKARANG DI KABIN SUITE PRESIDENSIAL'. Coba perintah yang lebih singkat, seperti 'PIJAT'. Atau mungkin 'DIR'? Semua orang suka 'DIR'.`

Ibu Esmeralda menggeram. "Mesin bodoh! Saya bayar mahal untuk ini!" Ia membanting tangannya ke keyboard secara acak.

Pak Herman tersentak. "Hati-hati, Bu! Salah ketik bisa..."

Terlambat. Di antara tombol yang terpencet acak adalah kombinasi yang entah bagaimana memicu file `TEST_ALARM_KEBAKARAN.BAT`. Sirene meraung di seluruh kapal, kali ini sirene yang benar-benar memekakkan telinga, bukan hanya bunyi *beep* PC. Air mulai menyemprot dari *sprinkler* di langit-langit perpustakaan.

CLippy 2.0 muncul lagi di layar Ibu Esmeralda, basah kuyup (secara metaforis, tentu saja): `Tampaknya Anda telah memicu alarm kebakaran. Apakah Anda ingin bantuan memadamkannya dengan mengetik 'DEL C:\WINDOWS\*.* /Q'? (Tidak direkomendasikan)`

## ## Reboot Darurat di Tengah Badai ASCII

Kekacauan melanda *MS Grandeur Glitch*. Alarm kebakaran meraung, *sprinkler* menyala di beberapa dek, kapal masih sedikit miring karena proses stabilisasi berjalan lambat, dan sistem toilet di dek C masih *offline*, menyebabkan antrian panjang dan keluhan sengit.

Di ruang kemudi, Kapten Okta berusaha mematikan alarm kebakaran. Perintah `ALARM_OFF.EXE` terus menghasilkan `File Not Found`. Rupanya Beno si magang juga sudah 'mengoptimalkan' direktori sistem darurat.

"Geni! Matikan alarm dari ruang mesin!" teriak Kapten ke interkom.

"Tidak bisa, Kapten!" balas Geni, suaranya terdengar panik di antara deru mesin dan sirene. "Keyboard konsol darurat macet! Sepertinya korslet karena... eh... tumpahan soda anggur dari sistem pendingin air minum tadi pagi."

Kapten Okta menghela napas panjang. Situasi ini membutuhkan tindakan drastis. Ia membuka laci terkunci di bawah konsolnya dan mengeluarkan sebuah kotak logam kecil. Di dalamnya, terbungkus kain beludru, ada satu disket 3.5 inci berwarna biru langit dengan label tulisan tangan: `REBOOT_DARURAT_TOTAL.BAT (HANYA GUNAKAN JIKA KAPAL AKAN TENGGELAM ATAU KEHABISAN KOPI)`.

Ini adalah pilihan nuklir. Menjalankan *batch file* ini akan me-*reboot* setiap sistem DOS di kapal secara bersamaan, memaksa semua perangkat keras untuk melakukan diagnosis mandiri dan memuat ulang konfigurasi standar dari ROM. Prosesnya memakan waktu sekitar 15 menit, di mana kapal akan sepenuhnya hanyut tanpa kendali.

"Aksara," kata Kapten dengan nada serius. "Siapkan pengumuman ke seluruh kapal. Kita akan melakukan *reboot* total sistem."

"Tapi Kapten," Aksara ragu. "Prosedur mengatakan itu hanya untuk..."

"Apakah kita punya kopi?" tanya Kapten.

Aksara memeriksa teko di sudut. "Kosong, Kapten."

"Apakah kapal hampir tenggelam?" tanya Kapten, melirik indikator kemiringan yang masih menunjukkan 2 derajat. "Mungkin tidak secara harfiah, tapi secara metaforis, kita sudah di dasar Samudra Silikon. Laksanakan perintah."

Kapten Okta memasukkan disket biru itu ke *drive* A: di konsol utamanya. Ia mengetik: `A:\REBOOT_DARURAT_TOTAL.BAT` dan menekan Enter.

Layar menjadi hitam sejenak, lalu serangkaian teks putih mulai bergulir cepat:
`Memulai Urutan Reboot Darurat Total...`
`Memeriksa Memori Dasar: 640K OK`
`Memeriksa Memori Diperluas: 1024K OK`
`Mendeteksi Drive C: (Sistem Utama)... OK`
`Mendeteksi Drive D: (Navigasi)... OK`
`Mendeteksi Drive E: (Mesin)... OK`
`Mendeteksi Drive F: (Sanitasi)... ERROR 31: Drive Tidak Siap (Mungkin masih basah)`
`Mengabaikan Drive F: Lanjutkan Booting...`
`Memuat MS-DOS versi 3.1...`
`Menjalankan AUTOEXEC.BAT...`

Di seluruh kapal, layar-layar menjadi hitam lalu menampilkan teks *booting* serupa. Lampu berkedip-kedip. Mesin-mesin terbatuk lalu mati sejenak sebelum hidup kembali. Alarm kebakaran berhenti. *Sprinkler* berhenti menyemprot. Kapal terombang-ambing diam di lautan.

Di perpustakaan, layar Pak Herman dan Ibu Esmeralda juga melakukan *reboot*. Pak Herman menghela napas kecewa karena spreadsheet anggarannya hilang. Ibu Esmeralda menatap layar kosong dengan bingung. CLippy 2.0 sempat muncul sesaat sebelum layar gelap dengan pesan terakhir: `Selamat tinggal, dan terima kasih untuk semua ikan... eh, maksud saya, semua perintahnya!`

Lima belas menit kemudian, sistem kembali *online*. Layar Kapten Okta menampilkan prompt `C:\>` yang segar.

"Status?" tanya Kapten.

Aksara memeriksa output awal. "Semua sistem kembali normal, Kapten. Kecuali sanitasi Dek C, masih gagal deteksi. Tapi setidaknya kapal lurus dan tidak terbakar."

Kapten Okta mengangguk. "Bagus. Aksara, ketik `C:\HIBURAN\MAIN_ULAR.EXE`. Saya butuh relaksasi sejenak."

Sementara Kapten mulai memainkan game ular versi ASCII di layar hijaunya, *MS Grandeur Glitch* kembali berlayar perlahan melintasi Samudra Silikon, sebuah keajaiban teknologi modern yang entah bagaimana terjebak dalam pesona baris perintah masa lalu. Di suatu tempat di dek bawah, Geni Floppy sedang mencoba mengeringkan *drive* disket sistem sanitasi menggunakan pengering rambut, sementara Algoritma si tikus mengawasinya dengan penuh minat. Perjalanan masih panjang, dan masih banyak perintah yang bisa salah ketik.

---
**Illustration:** "A chaotic scene inside the bridge of a luxurious cruise ship. A stoic captain (Kapten Okta) frantically types on a bulky keyboard connected to a glowing green CRT monitor displaying DOS commands. The ship is visibly tilted. Beside him, a female engineer (Geni Floppy) with grease smudges tries to insert a giant, comically oversized 5.25-inch floppy disk into a sparking disk drive built into the console. Nearby, an elderly male passenger (Pak Herman) sits calmly at another terminal, trying to run an old spreadsheet program amidst the chaos. A text box resembling the old Microsoft Clippy (labeled 'CLippy 2.0') pops up on the main screen with unhelpful text like 'It looks like you're experiencing slight turbulence. Have you tried turning it off and on again?'."