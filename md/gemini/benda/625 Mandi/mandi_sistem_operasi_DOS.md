# Kegagalan Sintaksis di Kamar Mandi

Probo Setyawan menatap panel kontrol di dinding kamar mandinya dengan ekspresi yang merupakan campuran kompleks antara kebingungan, kekaguman yang enggan, dan keinginan kuat untuk membanting sesuatu yang mahal dengan sesuatu yang keras. Panel itu, yang terbuat dari plastik krem ​​yang sudah mulai menguning di tepinya, menampung layar monokrom hijau fosfor kecil dan sebuah slot untuk disket floppy 5.25 inci. Di bawah layar, berkedip dengan kesabaran yang menjengkelkan, adalah prompt klasik: `C:\MANDI>_`. Ini adalah SIMBIOSIS – Sistem Mandi Berbasis Operasi Sintaksis – warisan paling membingungkan dari mendiang Paman Hardjono, seorang pria yang keyakinannya pada keandalan MS-DOS hanya dilampaui oleh ketidakpercayaannya pada tombol fisik.

Pagi itu, seperti banyak pagi lainnya, Probo hanya ingin mandi air hangat yang menenangkan. Tidak lebih. Bukan petualangan arkeologi digital, bukan sesi debugging sebelum sarapan. Hanya air hangat yang mengalir deras dari kepala shower futuristik berlapis krom yang ironisnya tampak sangat kontras dengan antarmuka prasejarahnya.

"Baiklah, SIMBIOSIS," gumam Probo, jemarinya melayang ragu di atas keyboard membran yang terpasang di bawah layar. "Mari kita coba lagi. Jangan buat masalah hari ini."

Dia menarik napas dalam-dalam, seperti seorang penjinak bom yang mendekati perangkat yang sangat tidak stabil, dan mengetik perintah yang seharusnya paling dasar: `MULAI AIR HANGAT`.

Enter.

Layar berkedip sejenak. Kemudian, muncul pesan yang sudah terlalu familiar:

`Syntax error near 'AIR'. Expected 'DERAS' or 'PELAN'.`
`C:\MANDI>_`

Probo mengerang. "Tentu saja. Aku lupa urutannya." Dia mencoba lagi, kali ini lebih hati-hati: `MULAI HANGAT AIR`.

Enter.

`Parameter 'AIR' ambiguous. Specify VOLUME=HIGH/MEDIUM/LOW or consult MANUAL.PDF (requires separate reader, sold separately, probably discontinued).`
`C:\MANDI>_`

"Aku tidak punya pembaca PDF untuk DOS!" seru Probo ke arah panel yang tidak peduli itu. "Dan tidak ada parameter VOLUME dalam perintah MULAI!" Dia yakin Paman Hardjono telah memodifikasi shell `COMMAND.COM` standar dengan sesuatu yang ditulisnya sendiri setelah terlalu banyak minum kopi dan membaca novel fiksi ilmiah kelas B.

Probo menghela napas lagi, mencoba mengingat kombinasi ajaib dari minggu lalu. Mungkin itu melibatkan `SET TEMP=38` terlebih dahulu? Atau `LOADHIGH SHOWER_DRIVER.SYS /WARM`? Memorinya tentang ini sama andalnya dengan prediksi cuaca jangka panjang.

## Intervensi Tak Diundang dan Saran Berbahaya

Tiba-tiba, terdengar ketukan keras di pintu kamar mandi, diikuti suara melengking yang khas milik Bu Retno, tetangga sebelah yang memiliki keyakinan tak tergoyahkan pada keahliannya di segala bidang, terutama yang melibatkan kabel dan layar.

"Mas Probo? Kedengeran kok ngomel-ngomel sendiri?" suara itu bertanya, nadanya penuh rasa ingin tahu yang nyaris menginterogasi. "Komputernya rewel lagi, ya?"

Probo tergoda untuk pura-pura tidak mendengar, mungkin dengan menyalakan keran wastafel sekencang-kencangnya. Tapi dia tahu Bu Retno memiliki kegigihan seekor luwak yang mencium bau durian matang. Lebih baik dihadapi saja.

"Pagi, Bu Retno," kata Probo, sedikit membuka pintu. "Bukan apa-apa, cuma SIMBIOSIS ini lagi… agak sensitif pagi ini."

Mata Bu Retno langsung berbinar melihat panel DOS. "Oh, si mesin ketik pintar itu! Saya dulu jago sekali pakai yang beginian, Mas. Zaman WordStar dulu, wah, saya paling cepat ngetiknya se-kelurahan!"

Probo menahan keinginan untuk memutar bola matanya. Pengalaman Bu Retno dengan WordStar tampaknya memberinya kualifikasi universal untuk semua hal berbau teknologi pra-Windows 95.

"Iya, Bu," kata Probo sopan. "Saya cuma mau mandi air hangat, tapi sepertinya lupa perintahnya."

Bu Retno mendekat, mengamati layar dengan ekspresi seorang ahli bedah yang memeriksa pasien yang menarik. "Hmm, `C:\MANDI>` ya? Coba ketik `DIR`, Mas. Lihat dulu isinya apa saja."

Probo ragu. Perintah `DIR` di direktori `C:\MANDI` biasanya hanya menampilkan daftar file konfigurasi yang namanya sama kriptiknya dengan hieroglif Mesir kuno (`SABUN_CFG.DAT`, `ALIRAN.EXE`, `SUHU_TBL.BIN`), tapi jarang membantu menyalakan air. Namun, untuk menenangkan Bu Retno, dia mengetiknya.

`DIR`
Enter.

Layar menampilkan daftar file seperti yang diduga Probo, ditambah beberapa file `.BAT` dengan nama-nama aneh seperti `BILAS_CEPAT.BAT` dan `MODE_HEMAT_AIR_MINGGUAN.BAT`. Tidak ada yang terlihat seperti solusi instan.

"Nah, kan banyak filenya!" seru Bu Retno penuh kemenangan, seolah penemuan ini adalah kunci segalanya. "Coba, Mas, coba ketik `CHKDSK /F`. Siapa tahu ada *sector* yang rusak di *hard disk* mandinya!"

Probo tersentak. "Bu Retno, ini bukan *hard disk* biasa. Saya tidak yakin `CHKDSK` aman untuk sistem shower. Bisa-bisa malah menghapus konfigurasi suhu!"

"Ah, tidak apa-apa!" Bu Retno melambaikan tangannya dengan acuh. "Dulu kalau komputer kantor *hang*, saya `CHKDSK` langsung beres. Atau coba `FORMAT C:`, itu membersihkan semuanya, jadi seperti baru lagi!"

Mata Probo melebar ngeri. Menformat drive C sistem shower? Itu sama saja dengan melakukan lobotomi pada keran air. "Terima kasih sarannya, Bu," kata Probo cepat, mencoba mengarahkan pembicaraan kembali ke jalur yang tidak terlalu destruktif. "Tapi mungkin ada perintah spesifik untuk air hangat yang Ibu ingat?"

Bu Retno mengetuk-ngetukkan jarinya di dagu, berpikir keras. "Hmm, air hangat ya... Dulu kalau mau cetak tebal di WordStar itu pakai Ctrl+P+B. Mungkin ada hubungannya? Coba ketik `CTRL P B`?"

Probo menatap Bu Retno, lalu ke layar, lalu kembali ke Bu Retno. Dia mulai curiga bahwa 'keahlian' Bu Retno lebih banyak didasarkan pada ingatan yang kabur dan imajinasi yang subur daripada pengetahuan teknis aktual. Kesaksiannya tentang cara kerja komputer jelas tidak bisa diandalkan.

"Mungkin tidak, Bu," kata Probo selembut mungkin. "Saya rasa sistem ini tidak pakai kombinasi tombol WordStar."

"Oh, ya sudah kalau Mas Probo tidak percaya," kata Bu Retno, sedikit tersinggung. "Tapi jangan salahkan saya kalau nanti airnya keluar dingin terus atau malah keluar tinta printer!" Dengan gerutuan terakhir tentang generasi muda yang tidak menghargai kearifan orang tua, Bu Retno akhirnya pergi, meninggalkan Probo sendirian lagi dengan monstermandi DOS-nya.

## Eksperimen Sintaksis dan Kebangkitan Floppy Ungu

Probo memutuskan untuk mencoba pendekatan yang lebih sistematis, meskipun sistematis dalam konteks SIMBIOSIS seringkali berarti mencoba semua permutasi kata yang mungkin terkait dengan mandi sampai salah satunya secara ajaib berhasil.

Dia mencoba `SET AIR=HANGAT`.
`Invalid variable 'AIR'. Did you mean 'AMBIENCE_LIGHTING_LEVEL'?`

Dia mencoba `EXECUTE SHOWER SEQUENCE ALPHA-7`.
`Sequence ALPHA-7 requires security clearance level GAMMA. Please authenticate using retinal scan (module not installed).`

Dia mencoba `DEBUG SHOWER.EXE`.
Layar dipenuhi dengan heksadesimal yang tidak berarti, membuat Probo semakin pusing. Dia menekan Ctrl+C dengan panik.

Frustrasi, dia menendang pelan kabinet di bawah wastafel. Sebuah benda kecil jatuh dari rak tersembunyi di dalamnya, mendarat dengan bunyi plastik lembut di lantai keramik. Itu adalah sebuah disket floppy 5.25 inci berwarna ungu cerah yang tampak sangat tidak pada tempatnya di antara botol sampo dan sabun cadangan. Probo memungutnya. Tidak ada label, kecuali simbol aneh yang digambar tangan dengan spidol permanen: gambar bebek karet yang tersenyum.

Probo samar-samar ingat Paman Hardjono pernah memberinya disket ini bersama setumpuk manual SIMBIOSIS yang sebagian besar sudah hilang dimakan waktu atau dijadikan alas gelas. Pamannya berkata, "Simpan ini baik-baik, Probo. Ini... uh... *defragmenter* khusus. Atau mungkin... resep rahasia keluarga. Lupa persisnya. Pokoknya penting!"

*Defragmenter* khusus? Resep? Kenapa Paman Hardjono menyimpan resep di floppy disk? Atau mungkin ini adalah kunci terakhir, sebuah *easter egg* yang sengaja ditinggalkan oleh pembuatnya yang eksentrik? Probo menatap slot drive A: di panel SIMBIOSIS. Itu tampak seperti sebuah undangan yang absurd.

"Tidak ada salahnya mencoba," gumam Probo pada dirinya sendiri, meskipun bagian rasional otaknya berteriak bahwa memasukkan disket tak dikenal ke dalam sistem kontrol air adalah ide yang sangat buruk. Tapi keputusasaan adalah motivator yang kuat.

Dengan tangan sedikit gemetar, Probo memasukkan disket ungu itu ke dalam drive A:. Drive berputar dengan suara mekanis yang keras dan serak, suara yang belum pernah didengar Probo dari mesin itu sebelumnya. Lampu akses drive berkedip-kedip hijau.

Setelah beberapa saat yang menegangkan, prompt kembali muncul: `C:\MANDI>_`. Tidak ada pesan error. Tidak ada ledakan. Hanya keheningan yang penuh antisipasi.

Probo mengetik: `A:`
Enter.

Prompt berubah menjadi: `A:\>_`.

Dia mengetik: `DIR`
Enter.

Layar menampilkan satu file saja: `DUCK.EXE`.

"Duck?" Probo mengerutkan kening. "Bebek?" Apa hubungannya bebek dengan mandi air hangat? Apakah ini semacam virus? Atau lelucon Paman Hardjono yang paling rumit?

Dia teringat kembali pada perjuangannya yang sia-sia, pada saran Bu Retno yang menyesatkan, pada keinginan sederhananya untuk mandi. Rasa ingin tahu dan keputusasaan mengalahkan kehati-hatiannya.

Dia mengetik: `DUCK`
Enter.

## Kwek Kwek Kwek Air Hangat

Untuk sesaat, tidak terjadi apa-apa. Probo menahan napas. Apakah sistemnya *hang*? Apakah dia baru saja mengaktifkan protokol penghancuran diri SIMBIOSIS?

Kemudian, terdengar bunyi 'klik' lembut dari dalam dinding, diikuti desisan air yang familiar. Kepala shower di atasnya mulai mengalirkan air. Probo mengulurkan tangannya dengan ragu. Hangat! Airnya hangat sempurna, persis seperti yang dia inginkan.

Dia hampir bersorak gembira, tetapi kemudian dia mendengarnya. Suara 'kwek' kecil yang lembut, seperti bebek karet yang dipencet pelan, terdengar dari arah shower setiap tiga detik sekali.

Kwek.
(Air mengalir)
Kwek.
(Air mengalir)
Kwek.

Probo berdiri terpaku, mendengarkan ritme absurd antara air hangat dan suara bebek digital. Dia mencoba mengetik `STOP DUCK` di panel, tapi perintah itu tidak dikenali. Dia mencoba mengeluarkan disketnya, tapi airnya langsung berhenti. Rupanya, `DUCK.EXE` harus tetap berjalan di drive A: agar shower berfungsi.

Dia menatap layar lagi. Prompt `A:\>_` masih berkedip. Iseng, dia mengetik: `QUACK`.
Enter.

Seketika, suhu air meningkat beberapa derajat, menjadi sedikit terlalu panas.

Dia mencoba mengetik: `PADDLE`.
Enter.

Tekanan air sedikit menurun.

Dia mencoba mengetik: `BATH TIME`.
Enter.

`Invalid command during DUCK sequence. Try 'MORE BUBBLES' (requires optional SOAP_DISPENSER.SYS, not found).`

Probo tertawa. Tawa yang lelah, lega, dan benar-benar bingung. Paman Hardjono, si jenius gila, telah mengunci fungsi dasar shower di balik program bebek karet konyol yang berjalan dari floppy disk ungu. Ini bukan bug, ini fitur. Fitur yang sangat, sangat aneh.

Mungkin ini adalah bentuk komentar Paman Hardjono tentang kompleksitas teknologi modern yang tidak perlu. Atau mungkin dia hanya sangat menyukai bebek karet. Probo tidak akan pernah tahu pasti.

Dia akhirnya melangkah masuk ke bawah shower, membiarkan air hangat (dengan iringan 'kwek' ritmis) membasuh sisa-sisa frustrasinya. Mandi pagi ini terasa seperti kemenangan kecil yang aneh melawan tirani sintaksis dan logika yang dipelintir. Dia bahkan mulai merasa suara 'kwek' itu cukup menenangkan setelah beberapa saat.

Saat sedang mengeringkan badan, dia mendengar suara Bu Retno dari balik pintu lagi. "Mas Probo? Sudah beres mandinya? Airnya jadi hangat, kan? Itu pasti karena tadi saya sarankan `CHKDSK`! Kan saya bilang juga apa!"

Probo hanya tersenyum tipis. Biarlah Bu Retno mengklaim kemenangannya. Hanya Probo, SIMBIOSIS, dan floppy disk ungu itu yang tahu kebenaran yang sebenarnya. Kebenaran yang berbunyi 'kwek'. Dia melirik panel kontrol DOS itu sekali lagi. Mungkin besok dia akan mencoba perintah `FLY SOUTH FOR WINTER` dan melihat apa yang terjadi. Siapa tahu, mungkin itu akan mengaktifkan mode sauna.

---
**Illustration:** "A middle-aged man, Probo, stands bewildered in a bathroom. He's wearing a towel. In front of him is a highly advanced, chrome shower head spraying warm water. However, mounted on the tiled wall next to the shower is an old, beige 1980s computer terminal with a green monochrome screen displaying `A:\>_`. A bright purple 5.25-inch floppy disk is sticking out of the disk drive. Tiny, comical rubber duck sound effects ('Kwek!') are visibly emanating from the shower stream along with the water. The overall mood is absurdly technological yet mundane."