# Hari Ketika Angka Terakhir Lupa Dihitung

Di sudut Gudang Arsip Digital Purba yang remang-remang dan berbau debu elektronik lawas, Pak Komputono sedang khusyuk berhadapan dengan artefak paling berharganya: sebuah komputer desktop berwarna krem pudar model "Nirwana 88", yang menjalankan sistem operasi legendaris, Disk Operating Sistem, atau yang akrab disapa DOS. Bukan sembarang DOS, ini adalah DOS versi 3.π, sebuah versi non-resmi yang konon ditemukan dalam sebuah peti mati digital bersama gulungan papirus yang terbuat dari pita kaset. Misi Pak Komputono hari itu, seperti hari-hari sebelumnya selama enam bulan terakhir, adalah membuktikan keberadaan bilangan tak berhingga menggunakan keterbatasan teknologi tahun 80-an. Sebuah upaya yang oleh koleganya, Mbak Aljabarita, dianggap setara dengan mencoba mengeringkan samudra menggunakan sendok teh berlubang.

## Bab Satu: Perkenalan dengan Kursor yang Berkedip Filosofis

"Baiklah, Si Kuno," gumam Pak Komputono, menepuk-nepuk casing Nirwana 88 dengan penuh kasih sayang. Si Kuno adalah nama panggilannya untuk mesin tersebut. Ia merasa ada semacam koneksi spiritual antara dirinya dan sirkuit-sirkuit uzur di dalamnya. "Hari ini adalah hari besar. Hari ini kita akan melampaui batas."

Layar monitor CRT hijau monokrom berkedip malas, menampilkan prompt klasik `C:\>`. Kursor persegi kecil itu berkedip dengan ritme yang aneh, kadang cepat, kadang lambat, seolah sedang merenungkan makna keberadaannya di alam semesta digital yang terbatas. Pak Komputono yakin, kursor itu memahami misinya.

"Oke, mari kita mulai dengan pemanasan," katanya, jemarinya yang keriput menari di atas keyboard mekanik yang bunyinya mirip hujan batu kerikil di atap seng.

`C:\> MEM`

Layar menampilkan serangkaian angka dan huruf yang tidak berarti bagi kebanyakan orang, tetapi bagi Pak Komputono, itu adalah puisi. Laporan memori konvensional, memori diperluas (XMS), memori diperpanjang (EMS)—semuanya tampak menyedihkan dalam ukuran Kilobyte.

"Lihat, Si Kuno? Ruang kita terbatas," bisik Pak Komputono. "Tapi ide kita tidak! Sekarang, mari kita coba sesuatu yang sedikit lebih ambisius."

Ia mengetik dengan hati-hati: `C:\> DIR /W /S /A /P /INFINITY`

Tentu saja, parameter `/INFINITY` tidak ada dalam dokumentasi DOS mana pun. Itu adalah hasil kreasi Pak Komputono sendiri, berharap sistem operasi kuno ini memiliki semacam kesadaran tersembunyi atau telur Paskah (Easter egg) yang belum ditemukan yang akan merespons konsep ketidakterbatasan.

Si Kuno berdengung sejenak. Lampu indikator *hard drive* berkedip-kedip seperti mata yang gugup. Lalu, layar menampilkan:

`Parameter format tidak benar - INFINITY`
`C:\>`

Pak Komputono menghela napas. "Tidak semudah itu, ya? Baiklah, kita coba cara lain."

Ia ingat pernah membaca di sebuah forum *online* yang diaksesnya melalui *dial-up* (dengan tagihan telepon yang membuat istrinya rutin mengomel tentang "hobi aneh pemakan pulsa"), bahwa beberapa program DOS lama memiliki *buffer overflow vulnerabilities* yang bisa dimanfaatkan untuk hal-hal aneh. Mungkin saja, dengan membanjiri sistem dengan permintaan data yang terlalu besar, ia bisa "menipu" DOS untuk mengakui sesuatu yang melampaui kapasitasnya.

## Bab Dua: Eksperimen dengan File BAT yang Ambisius

Pak Komputono memutuskan untuk membuat sebuah *batch file*. Ia mengetik `EDIT INFINITE.BAT` dan layar biru editor teks DOS muncul. Di dalamnya, ia menulis skrip sederhana namun penuh harapan:

```batch
@ECHO OFF
CLS
:MULAI
ECHO Angka ini terus bertambah: %RANDOM% >> ANGKA_TANPA_HENTI.TXT
GOTO MULAI
```

Konsepnya sederhana: file batch ini akan terus menerus menghasilkan angka acak dan menambahkannya ke dalam file teks bernama `ANGKA_TANPA_HENTI.TXT`. Secara teori, jika dibiarkan berjalan cukup lama (sangat, sangat lama), file ini akan terus membengkak, mendekati ukuran tak terbatas—atau setidaknya sampai *hard drive* 20 Megabyte Si Kuno menyerah.

"Ini dia, Si Kuno. Sebuah simulasi kecil dari ketidakterbatasan," ujar Pak Komputono, menyimpan file itu dan kembali ke prompt.

Ia mengetik `INFINITE.BAT` dan menekan Enter.

Layar menjadi hitam sejenak, lalu bersih. Tidak ada yang tampak terjadi, kecuali lampu *hard drive* yang kini menyala konstan, berkedip sesekali dengan intensitas yang mengkhawatirkan. Si Kuno mulai mengeluarkan suara dengungan yang lebih keras, sedikit melengking, seperti nyamuk digital raksasa yang terjebak dalam toples.

Pak Komputono menunggu. Satu menit. Lima menit. Sepuluh menit. Rasa ingin tahunya memuncak. Ia menekan `Ctrl+C` untuk menghentikan proses batch. Prompt `C:\>` kembali muncul.

Dengan penuh semangat, ia mengetik `DIR ANGKA*.*`

Layar menampilkan:
`ANGKA_TANPA_HENTI.TXT 15,728,640 11-10-92 10:35a`
`1 File(s) 15,728,640 bytes`
`4,271,360 bytes free`

Dalam sepuluh menit, file itu sudah membengkak hingga hampir 16 Megabyte! *Hard drive* Si Kuno yang hanya 20MB nyaris penuh.

"Luar biasa!" seru Pak Komputono. "Kita hampir mencapainya! Sedikit lagi dan..."

Tiba-tiba, dari speaker internal Si Kuno terdengar bunyi 'BEEP' yang nyaring dan panjang, diikuti pesan di layar:

`Kesalahan Tulis pada drive C:`
`Batal, Ulangi, Abaikan, Gagal?`

Pak Komputono menelan ludah. Ia tahu pilihan 'Ulangi', 'Abaikan', dan 'Gagal' hanya akan membawa pada lingkaran setan pesan eror. Ia dengan enggan menekan 'B' untuk Batal.

`C:\>`

Ia mencoba melihat isi file itu dengan `TYPE ANGKA_TANPA_HENTI.TXT`. Layar langsung dipenuhi angka-angka acak yang bergulir begitu cepat hingga tampak seperti tirai hujan digital. Angka-angka itu terus bergulir, tidak berhenti, bahkan setelah ia menekan `Ctrl+C` berkali-kali. Layar terus menggulir angka, seolah perintah `TYPE` itu telah membuka portal ke dimensi lain yang terbuat murni dari digit acak.

"Mbak Aljabarita! Sini sebentar!" panggil Pak Komputono, suaranya sedikit bergetar karena campuran antara kegembiraan dan kepanikan.

Mbak Aljabarita, seorang wanita muda dengan kacamata tebal dan ekspresi wajah yang permanen skeptis, muncul dari balik rak berisi disket 5.25 inci. "Ada apa lagi, Pak? Menemukan angka prima baru di antara tumpukan debu?"

"Lebih baik! Lihat ini!" Pak Komputono menunjuk ke layar yang masih menggulirkan angka tanpa henti. "Saya pikir... saya pikir saya berhasil memanggilnya."

"Memanggil siapa? Petugas kebersihan? Layarnya kotor begitu," komentar Mbak Aljabarita datar, mendekat dengan enggan. Ia mengamati layar. "Oh, Bapak menjalankan skrip perulangan tak terbatas lagi? Dan sekarang perintah `TYPE`-nya macet? Klasik."

"Bukan sekadar macet, Mbak! Ini... ini seperti... tak berhingga!"

Mbak Aljabarita mendengus. "Pak, itu cuma *buffer* tampilan yang kepenuhan dan *error handling* yang buruk dari DOS versi abal-abal Bapak itu. Coba tekan `Ctrl+Break`."

Pak Komputono menekan kombinasi tombol itu. Ajaibnya, guliran angka berhenti. Prompt `C:\>` kembali muncul, seolah tidak terjadi apa-apa.

"Tuh, kan," kata Mbak Aljabarita. "Ketidakterbatasan yang bisa dihentikan dengan dua tombol. Sangat tidak impresif."

Pak Komputono tampak kecewa, tapi hanya sesaat. "Mungkin... mungkin itu bukan *ketidakterbatasannya* itu sendiri, tapi hanya representasi terbatasnya yang bisa diproses oleh Si Kuno! Kita butuh cara lain untuk berkomunikasi dengannya!"

## Bab Tiga: Disket Misterius dan Pesan dari Masa Lalu

Mbak Aljabarita memutar bola matanya begitu keras hingga Pak Komputono khawatir kacamatanya akan retak. "Pak, itu cuma komputer tua. Dia tidak punya kesadaran. Dia bahkan mungkin tidak tahu kalau Perang Dingin sudah berakhir."

"Justru itu!" sergah Pak Komputono. "Karena dia berasal dari era yang lebih sederhana, dia mungkin lebih dekat dengan konsep-konsep fundamental! Seperti angka!"

Saat itulah mata Pak Komputono tertumbuk pada sebuah kotak disket 3.5 inci yang tergeletak di bawah meja, nyaris terkubur debu. Salah satu disket memiliki label tulisan tangan yang sudah pudar: "Cadangan Semesta (JANGAN DIFORMAT!!!)".

"Apa ini?" gumamnya, meraih disket itu. Warnanya biru langit, berbeda dari disket hitam atau abu-abu biasa. Ada aura aneh di sekitarnya, atau mungkin itu hanya efek dari kurang tidur dan terlalu banyak kafein.

"Oh, itu," kata Mbak Aljabarita, tampak sedikit tertarik untuk pertama kalinya. "Disket warisan dari Profesor Anu, kepala arsip sebelum Bapak. Katanya isinya 'penting', tapi tidak pernah bilang penting untuk apa. Mungkin daftar inventaris lama atau game Ular Tangga versi DOS."

Jantung Pak Komputono berdebar lebih kencang. "Cadangan Semesta... Mungkinkah ini petunjuk?"

Tanpa ragu, ia memasukkan disket biru itu ke dalam *floppy drive* A: Si Kuno. Bunyi 'klik' dan deru motor *drive* terdengar memenuhi ruangan yang hening. Ia mengetik:

`A:`
`DIR`

Layar menampilkan isi disket:

`Volume in drive A is SEMESTA_BACKUP`
`Directory of A:\`

`README.TXT 1,024 01-01-80 12:01a`
`ANSWER.EXE 777,777 01-01-80 12:02a`
`WARNING.WAV 666,666 01-01-80 12:03a`
`3 File(s) 1,445,467 bytes`
`0 bytes free`

"Tanggalnya aneh," komentar Mbak Aljabarita. "Satu Januari 1980? Itu tanggal default kalau baterai CMOS mati."

"Atau," balas Pak Komputono dengan mata berbinar, "itu adalah tanggal simbolis! Awal dari segalanya! Mari kita baca README.TXT!"

Ia mengetik `TYPE README.TXT`. Teks yang muncul singkat dan membingungkan:

`Untuk membuka kotak Pandora, jalankan Jawaban.`
`Jangan salahkan kurir jika pesanannya terlalu besar.`
`Peringatan: dapat menyebabkan anomali skala lokal.`
`PS: Pi itu salah. Angka sebenarnya lebih bulat.`

"Ini... ini tidak masuk akal," gumam Mbak Aljabarita. "Dan apa maksudnya Pi itu salah?"

"Justru karena tidak masuk akal, ini pasti benar!" seru Pak Komputono. "Dia bilang jalankan Jawaban! Itu pasti ANSWER.EXE!"

"Tunggu, Pak," cegah Mbak Aljabarita. "File .WAV itu mencurigakan. WARNING.WAV? Di DOS? Format WAV belum populer saat itu. Dan ukurannya 666 KB? Agak terlalu kebetulan."

"Ah, itu pasti hanya peringatan standar," kilah Pak Komputono, terlalu bersemangat untuk peduli. Jemarinya sudah mengetik `ANSWER.EXE` dan siap menekan Enter.

"Pak, jangan!"

Terlambat. Pak Komputono menekan Enter.

## Bab Empat: Ketidakterbatasan dalam Resolusi 320x200

Layar menjadi hitam pekat. Si Kuno terdiam sesaat, lalu *hard drive*-nya mulai berputar dengan kecepatan yang belum pernah terdengar sebelumnya, mengeluarkan suara seperti gerinda kopi yang mencoba menggiling batu berlian. Speaker internal mengeluarkan serangkaian bunyi bip dan derit acak yang terdengar seperti modem *dial-up* sedang berdebat dengan mesin faks.

Kemudian, layar menyala kembali, tetapi bukan dengan prompt DOS. Layar kini menampilkan grafis CGA 4 warna (sian, magenta, putih, hitam) yang primitif namun... aneh. Di tengah layar, ada sebuah angka 0 besar berwarna putih.

Di bawah angka itu, muncul teks berkedip: `Menghitung... Mohon tunggu sebentar (relatif).`

Angka 0 itu kemudian berubah menjadi 1. Lalu 2. Lalu 3. Kecepatannya mulai meningkat. 4, 5, 6, 7, 8, 9, 10, 11... Dalam beberapa detik, angka itu sudah mencapai ratusan, lalu ribuan, puluhan ribu. Kecepatan pergantian angka terus meningkat secara eksponensial.

"Lihat! Dia menghitung!" seru Pak Komputono, wajahnya berseri-seri.

"Menghitung apa?" tanya Mbak Aljabarita, menyipitkan mata. "Dan kenapa warnanya norak sekali?"

Angka-angka itu kini berganti begitu cepat sehingga tidak lagi terlihat sebagai digit individual, melainkan sebagai pusaran warna-warni yang hipnotis di tengah layar. Suara dari speaker internal berubah menjadi dengungan nada rendah yang stabil, hampir seperti suara OM kosmik versi 8-bit.

Tiba-tiba, teks di bawah pusaran angka berubah:

`Memori Konvensional: Cukup.`
`Memori XMS: Hampir Cukup.`
`Memori EMS: Kurang Gede Bos.`
`Memori Imajinasi: TAK TERBATAS (Ditemukan!)`
`Menampilkan Bilangan Tak Berhingga (versi CGA)...`

Pusaran angka di layar tiba-tiba berhenti berputar dan pecah menjadi pola fraktal yang rumit dan terus berubah, memenuhi seluruh layar dengan warna-warna CGA yang saling bertabrakan. Pola itu tampak hidup, berdenyut, dan entah bagaimana, terasa... *tak terbatas*. Seolah layar 14 inci itu kini menjadi jendela ke alam semesta lain yang terbuat dari matematika murni dan keterbatasan grafis.

"Itu dia!" bisik Pak Komputono, terpesona. "Ketidakterbatasan... dalam resolusi 320x200 piksel!"

Mbak Aljabarita tidak tampak terkesan. "Pak, itu cuma algoritma fraktal Mandelbrot atau Julia set yang diputar ulang dengan palet warna jelek. Saya bisa bikin yang lebih bagus pakai Python dalam lima menit."

"Tapi ini dari DOS, Mbak! Dari Si Kuno! Dia memahaminya!"

Saat mereka berdebat, pola fraktal di layar mulai berkedip tidak menentu. Teks di bawahnya berubah lagi:

`PERINGATAN: Kebocoran Paradoks Terdeteksi.`
`Kapasitas Penyimpanan Realitas Lokal Hampir Penuh.`
`Menjalankan WARNING.WAV sebagai tindakan pencegahan...`

Sebelum Pak Komputono atau Mbak Aljabarita sempat bereaksi, speaker internal Si Kuno mengeluarkan suara paling aneh yang pernah mereka dengar. Itu bukan bunyi bip atau derit. Itu adalah suara... bebek? Seekor bebek yang sedang marah, mengomel dalam bahasa yang tidak dikenal, diselingi dengan suara statis dan efek *chorus* murahan. Suara bebek itu semakin keras, memenuhi Gudang Arsip Digital Purba.

"Itu... itu suara Donal Bebek?" tanya Mbak Aljabarita, bingung.

"Ini pasti peringatannya!" kata Pak Komputono. "Ketidakterbatasan membuat realitas tidak stabil, dan manifestasinya adalah suara bebek marah!"

Pola fraktal di layar mulai runtuh ke dalam dirinya sendiri, digantikan oleh pesan terakhir:

`ERROR 0x∞: ANGKA TERLALU BANYAK, MOHON BERSABAR.`
`Sistem akan me-reboot ke kondisi aman terdekat (kemarin sore).`
`Terima kasih telah menggunakan Jasa Komputasi Tak Terhingga Nirwana 88.`
`Semoga harimu menyenangkan (secara terbatas).`

Layar menjadi hitam, lalu Si Kuno melakukan reboot. Bunyi bip POST standar terdengar, diikuti munculnya prompt `C:\>`. Semuanya kembali normal, kecuali bau samar ozon dan bulu bebek imajiner di udara.

Pak Komputono menatap layar kosong, lalu ke disket biru di tangannya. "Jadi... apa artinya ini semua?"

Mbak Aljabarita mengangkat bahu. "Artinya, Profesor Anu punya selera humor yang aneh dan Bapak hampir membuat komputer tua meledak karena file WAV berisi suara bebek marah."

Pak Komputono termenung. Mungkin Mbak Aljabarita benar. Atau mungkin... mungkin ia baru saja bersentuhan dengan sesuatu yang begitu besar sehingga hanya bisa dipahami melalui absurditas bebek marah dan pesan eror filosofis. Ia memutuskan untuk menyimpan disket "Cadangan Semesta" itu baik-baik. Siapa tahu, mungkin suatu hari nanti ia butuh mendengar peringatan dari bebek kosmik lagi. Untuk saat ini, ia merasa cukup puas. Ia telah melihat sekilas ketidakterbatasan, meskipun dalam format CGA 4 warna yang menyakitkan mata. Dan itu, baginya, sudah lebih dari cukup untuk satu hari kerja di Gudang Arsip Digital Purba. Ia mematikan Si Kuno, dan kursor terakhir berkedip seolah mengucapkan selamat tinggal sebelum layar meredup menjadi titik kecil, lalu menghilang.

---
**Illustration:** "A dimly lit, dusty computer archive room. In the center, an old beige DOS computer (Nirwana 88) displays a chaotic, colorful 4-color CGA fractal pattern labeled 'Bilangan Tak Berhingga (versi CGA)'. Beside it, Pak Komputono, an old man with glasses, looks on in awe. Next to him, Mbak Aljabarita, a young skeptical woman, points disapprovingly at the screen. From the computer's speaker, visible sound waves depicting an angry cartoon duck's quacking emerge, labeled 'WARNING.WAV'. A blue floppy disk labeled 'Cadangan Semesta' sits near the keyboard."