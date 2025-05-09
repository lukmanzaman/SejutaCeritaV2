# Perintah Perut Kosong di Prompt C

Di sudut kota yang ramai namun entah bagaimana terlupakan oleh derap waktu dan pembaruan *firmware*, terselip sebuah warung makan yang menentang segala bentuk modernitas dengan kegigihan seorang *sysadmin* yang menolak mengakui keberadaan antarmuka grafis. Warung Ketik Pak Guntur, namanya tertera di papan kayu pudar, adalah anomali kuliner di mana pesanan tidak dicatat dengan pena atau tablet, melainkan diketik dengan khidmat ke dalam perut mesin komputer *beige* antik yang menjalankan sistem operasi legendaris, DOS.

## Bab I: Kedatangan di Antah Berantah Digital

Budi Santoso, seorang pria yang definisinya tentang petualangan kuliner biasanya terbatas pada mencoba varian sambal baru di warung langganannya, mendapati dirinya berdiri di depan Warung Ketik Pak Guntur. Perutnya berkeroncong dengan intensitas yang biasanya diasosiasikan dengan *disk fragmentation* tingkat lanjut. Ia didorong ke sini oleh rekomendasi samar dari seorang kolega yang terkenal memiliki selera humor yang agak... *off-by-one error*.

Warung itu sendiri tampak seperti museum teknologi yang salah kelola. Udara berbau campuran samar antara minyak goreng, debu komponen elektronik lawas, dan ozon dari monitor CRT. Di tempat kasir yang seharusnya ramai, duduklah sebuah unit komputer personal IBM XT atau tiruannya yang sangat meyakinkan, lengkap dengan monitor monokrom hijau dan *keyboard* mekanis yang tombolnya setinggi batu nisan kecil. Di belakang mesin itulah berdiri sang maestro, Pak Guntur.

Pak Guntur adalah perwujudan fisik dari direktori `C:\`. Rapi, terstruktur (setidaknya dalam pikirannya), dan sedikit kaku. Kemeja batiknya dihiasi *patch* bordir bergambar *prompt* `C:\>`, dan sebuah *floppy disk* 5.25 inci menggantung di lehernya seperti jimat sakral. Wajahnya mengeras oleh tahun-tahun menatap layar hijau fosfor dan berdebat tentang keunggulan baris perintah dibandingkan ikon-ikon manja.

"Selamat datang," sapa Pak Guntur, nadanya datar seperti respons `COMMAND.COM` yang sukses. "Siap untuk mengeksekusi pesanan?"

Budi, yang mengharapkan daftar menu atau setidaknya senyuman, hanya bisa mengangguk bingung. "Eh, iya, Pak. Mau pesan..."

"Tahan," potong Pak Guntur, mengangkat tangan. "Prosedur Operasional Standar berlaku. Semua input harus melalui terminal. Silakan ambil direktori menu Anda." Ia menunjuk tumpukan kertas laminasi di sebelah komputer.

Budi mengambil selembar. Itu bukan menu. Itu adalah daftar perintah DOS. `DIR C:\MAKANAN`, `TYPE NASGOR.TXT`, `ORDER [NAMA_FILE] /P:[PEDAS|NORMAL|MANIS] /T:[TELOR_CEPLOK|TELOR_DADAR|TANPA_TELOR]`, `CHKDSK /F` (yang ini diberi catatan "Hanya untuk penggunaan darurat - dapat menyebabkan indigesti sistem").

"Direktori `C:\MAKANAN` berisi daftar kategori," jelas Pak Guntur, seolah sedang memberi kuliah pengantar ilmu komputer. "Gunakan `TYPE` untuk melihat detail item. Perintah `ORDER` untuk memesan. Pastikan sintaks benar. Sistem ini tidak mentolerir ambiguitas atau kesalahan ketik. Tidak ada *undo*. Tidak ada *recycle bin* untuk pesanan yang salah."

Perut Budi berbunyi lagi, kali ini lebih mirip suara *head parking* hard disk tua. Ini akan menjadi makan siang yang panjang.

## Bab II: Perjuangan Sintaks di Medan Perut Lapar

Budi duduk di depan terminal. Layar hijau berkedip sabar, menampilkan `C:\>`. Ia menarik napas, merasakan tekanan yang sama seperti saat pertama kali mencoba menginstal Windows 95 dari belasan disket.

Ia mencoba perintah pertama: `DIR C:\MAKANAN`
Layar merespons dengan cepat:

```
Volume in drive C is PAK_GUNTUR_FOOD_OS
Volume Serial Number is BEEF-RENDANG

Directory of C:\MAKANAN

NASI      <DIR>          10-11-92  3:16p
MIE       <DIR>          10-11-92  3:17p
MINUMAN   <DIR>          01-01-80 12:01a
LAUKPAUK  <DIR>          12-25-95 11:59p
SNACK     <DIR>          04-01-93  1:00a
       0 File(s)              0 bytes
       5 Dir(s)  1,457,664 bytes free
```

"Oke, oke, ini masuk akal," gumam Budi. Ia ingin nasi goreng. Logikanya, itu ada di direktori `NASI`.
`CD NASI`
`C:\MAKANAN\NASI>`

"Berhasil!" serunya pelan.
`DIR`

```
NASGOR.EXE
NASIUDUK.BAT
NASIKUNING.COM
NASIPUTIH.SYS
       4 File(s)         65,536 bytes
       0 Dir(s)  1,457,664 bytes free
```

`.EXE? .BAT? .COM? .SYS?` Budi mengernyit. Kenapa nasi goreng adalah *executable*? Apakah dia harus menjalankannya? Atau memesannya? Dia melirik lembar perintah lagi. `ORDER [NAMA_FILE]`.

"Baiklah," Budi mengetik dengan hati-hati: `ORDER NASGOR.EXE`
`Bad command or file name`

Budi mencoba lagi: `ORDER NASGOR`
`Bad command or file name`

Pak Guntur, yang sedari tadi mengawasi dari balik bahu Budi seperti *debugger* yang waspada, mendecakkan lidah. "Parameter, Nak! Sistem butuh parameter! Baca dokumentasinya!" serunya, menunjuk lembar laminasi dengan disket di lehernya.

Budi membaca lagi: `/P:[PEDAS|NORMAL|MANIS] /T:[TELOR_CEPLOK|TELOR_DADAR|TANPA_TELOR]`. Ah, *switches*. Tentu saja. Dunia DOS adalah dunia *switches*.

Ia mengetik: `ORDER NASGOR.EXE /P:PEDAS /T:TELOR_DADAR`
`File not found - NASGOR.EXE`

"Argh!" Budi hampir membenturkan kepalanya ke keyboard. Kenapa tidak ditemukan? Tadi jelas ada di `DIR`!

"Anda berada di direktori yang salah untuk perintah `ORDER`!" suara Pak Guntur terdengar lagi, kali ini dengan nada superioritas teknis yang tak tertahankan. "Perintah `ORDER` harus dijalankan dari *root directory* `C:\` atau direktori `C:\BIN` yang tersembunyi! Anda harus menyertakan *path* lengkap ke *file* menu!"

Budi merasa otaknya mulai mengalami *segmentation fault*. Ia mengetik `CD ..` untuk kembali ke `C:\MAKANAN`, lalu `CD ..` lagi untuk ke `C:\`.
`C:\>`

Dengan jari gemetar, ia mengetik perintah lengkapnya:
`ORDER C:\MAKANAN\NASI\NASGOR.EXE /P:PEDAS /T:TELOR_DADAR`

Layar berhenti sejenak. Terdengar bunyi *beep* konfirmasi dari *speaker* internal komputer. Lalu muncul pesan:
`Processing order... NASI GORENG (PEDAS, TELOR DADAR). Estimated execution time: 720 seconds.`

"Berhasil!" pekik Budi lega. 720 detik? Itu 12 menit. Cukup standar untuk nasi goreng, meskipun cara penyampaiannya agak... digital.

Pak Guntur mengangguk puas. "Lihat? Efisien. Jelas. Tidak ada ruang untuk kesalahan interpretasi manusia. Sekarang, sistem sedang mengkompilasi pesanan Anda. Harap tunggu." Ia kemudian menghilang ke dapur, yang dari suaranya terdengar seperti kombinasi wajan panas dan suara *dot matrix printer* yang sedang bekerja keras.

## Bab III: Eksekusi Kuliner dan Ancaman Kernel Panic

Sambil menunggu, Budi mencoba menjelajahi sistem lebih jauh, meskipun dengan rasa gentar. Ia mengetik `HELP` dan disambut dengan daftar perintah DOS standar, diselingi beberapa entri aneh seperti `SAMBAL.COM (Applies chili paste overlay)` dan `KERUPUK.SYS (Loads background crunchiness driver)`. Ia bahkan menemukan file `AUTOEXEC.BAT` di *root directory* dan iseng mengetik `TYPE AUTOEXEC.BAT`.

```
@ECHO OFF
PROMPT $P$G
PATH=C:\DOS;C:\BIN;C:\MAKANAN\UTILS
SET TEMP=C:\TEMP
LOADHIGH C:\DRIVERS\WOKHEAT.SYS /OPTIMAL
LOADHIGH C:\DRIVERS\SPICECHK.EXE /LEVEL:MEDIUM
REM Initialize taste buffer
CACHE C:\FLAVORS /SIZE:1024
ECHO Warung Ketik Pak Guntur - Ready to compute your hunger!
```

"Luar biasa," gumam Budi. "Warung ini benar-benar berjalan di atas DOS."

Tiba-tiba, terdengar suara berderit aneh dari komputer, diikuti serangkaian bunyi *beep* yang tidak harmonis. Lampu *hard drive* berkedip-kedip tak menentu. Di layar, muncul pesan:
`Warning: Low system resources. Consider closing unused applications or ingredients.`

Budi tidak sedang menjalankan apa pun. Pak Guntur muncul dari dapur, wajahnya tegang. "Ada apa ini? Penggunaan memori tidak terduga?" Ia mendekati terminal.

Tepat saat itu, nasi goreng Budi tiba. Disajikan di atas piring seng klasik, namun penampilannya entah bagaimana terasa... terstruktur. Butiran nasinya tampak terpisah dengan presisi matematis, potongan ayamnya seperti *sprite* 8-bit, dan telur dadarnya terlipat dengan sudut siku-siku yang sempurna.

"Pesanan Anda telah dirender," kata Pak Guntur, meletakkan piring itu. "Silakan mulai proses I/O (Input/Output) Anda."

Budi mencicipi. Rasanya... enak. Sangat enak, malah. Pedasnya pas, bumbunya meresap. Tapi ada sesuatu yang aneh. Setiap suapan terasa definitif, seolah-olah setelah ditelan, tidak ada jalan kembali, persis seperti perintah `DEL *.*`.

Saat Budi sedang menikmati suapan kelima, komputer mengeluarkan suara *clunk* keras, diikuti bunyi *beep* panjang bernada tinggi yang menyayat hati. Layar menjadi hitam, lalu muncul pesan mengerikan berwarna putih pucat di atas latar belakang hitam pekat:

`Non-System disk or disk error`
`Replace and strike any key when ready`

Warung hening seketika. Bunyi *dot matrix* dari dapur berhenti. Hanya suara desisan samar dari monitor yang mati dan degup jantung Budi yang menggema.

Pak Guntur membeku. Wajahnya pucat pasi. Disket di lehernya bergetar. "Tidak... tidak mungkin..." bisiknya. "Kernel... *kernel* kulinernya *crash*!"

## Bab IV: DEBUG Mode dan Floppy Disk Penyelamat

Pak Guntur melompat ke arah komputer seperti seorang dokter UGD menyambut pasien serangan jantung. "Tenang! Jangan panik!" serunya, meskipun jelas dia yang paling panik. "Ini pasti *sector* rusak di *partition table* resep! Atau mungkin konflik IRQ antara penggorengan dan pemanggang!"

Ia mulai menekan kombinasi tombol acak di keyboard – Ctrl+Alt+Del, F8, Shift+F5 – berharap memicu *safe mode* atau menu *boot* rahasia. Komputer hanya merespons dengan *beep* marah. Pesan error tetap terpampang, menantang.

"Disk sistem! Aku butuh disk sistem!" raung Pak Guntur, matanya liar mencari-cari. Ia memeriksa laci-laci di bawah meja komputer, mengeluarkan tumpukan disket 3.5 inci dan 5.25 inci berlabel "GAME LAWAS", "PAJAK 1998", "KOLEKSI ANSI ART". Tidak ada yang bertuliskan "BOOT DISK".

Budi, yang nasi gorengnya mulai mendingin di tengah krisis eksis... eh, krisis *sistem* ini, tiba-tiba teringat sesuatu. Disket yang menggantung di leher Pak Guntur. Ia tidak bisa membaca labelnya dari jauh.

"Pak," kata Budi hati-hati, "disket yang di leher Bapak itu..."

Pak Guntur berhenti membongkar laci. Ia menyentuh disket di lehernya. Matanya melebar. "Astaga! Benar juga! Jimat keberuntungan ini!" Ia buru-buru melepas kalung disketnya. Di labelnya tertulis tangan dengan spidol permanen yang agak luntur: `BOOT DARURAT V.6.22 - KHUSUS GULAI OTAK ERROR`.

"Semoga saja *driver* gulai otak kompatibel dengan *kernel* nasi goreng!" gumam Pak Guntur penuh harap. Dengan tangan gemetar, ia memasukkan disket keramat itu ke dalam *drive* A:. Terdengar suara mekanis yang melegakan saat *drive* mulai membaca disket.

Layar berkedip. Pesan error hilang. Muncul logo energi bintang versi DOS, lalu baris-baris teks mulai bergulir cepat:
`Starting MS-DOS...`
`HIMEM.SYS loaded.`
`EMM386.EXE active.`
`Loading CULINARY.SYS... Parameter /GULAI_MODE detected.`
`Checking sambal integrity... OK.`
`Optimizing wok temperature... OK.`
`Restoring flavor buffer from C:\TEMP\FLAVOR.BCK... Done.`

Akhirnya, *prompt* yang familiar muncul: `A:\>`.

Pak Guntur menghela napas lega yang begitu dalam hingga Budi khawatir ia akan mengalami *stack overflow*. "Selamat," katanya dengan suara serak. "Sistem kembali *online*. Maaf atas ketidaknyamanan ini. Kadang kala, fluktuasi tegangan listrik bisa menyebabkan *buffer overflow* pada matriks rasa."

Budi hanya bisa menatap nasi gorengnya yang kini tampak kurang menarik. Pengalaman makan ini mulai terasa seperti sesi *debugging* yang panjang dan melelahkan.

## Bab V: Transaksi Akhir dan Pelajaran Perintah Baris

Budi menghabiskan sisa nasi gorengnya dalam diam, ditemani suara *beep* sporadis dari komputer yang kini berjalan dalam mode darurat berbasis gulai otak. Ketika tiba saatnya membayar, Budi sudah siap mental menghadapi prosedur yang rumit.

"Baik, Pak. Berapa totalnya?" tanya Budi.

Pak Guntur kembali ke terminal. Ia mengetik beberapa perintah yang tidak bisa dibaca Budi dari tempat duduknya. Terdengar suara *printer dot matrix* berdengung hidup kembali dari dapur, kali ini mencetak sesuatu dengan kecepatan rendah.

"Total transaksi Anda sedang dikompilasi," kata Pak Guntur. Beberapa saat kemudian, ia keluar dari dapur membawa secarik kertas *continuous form* yang ujungnya bergerigi.

Itu bukan struk biasa. Itu adalah *dump* memori atau semacamnya, penuh dengan kode heksadesimal, alamat memori, dan di bagian paling bawah, tercetak:

```
=== TRANSACTION SUMMARY ===
PROCESS ID: 47B2
ITEM: C:\MAKANAN\NASI\NASGOR.EXE
PARAMETERS: /P:PEDAS /T:TELOR_DADAR
BASE_COST: 15000.00
TAX_KERNEL_OVERHEAD: 1500.00 (10%)
ERROR_RECOVERY_SURCHARGE: 2500.00 (Kernel Panic Incident #386)
TOTAL_BYTES_CONSUMED: 21350.00
PAYMENT_COMMAND: PAY C:\BILLING\INV_47B2.DAT /METHOD:[CASH|DEBIT|IOU]
```

"Dua puluh satu ribu tiga ratus lima puluh?" Budi terbelalak. "Ada biaya tambahan pemulihan eror?"

"Tentu saja," jawab Pak Guntur, seolah itu hal paling wajar di dunia. "Sumber daya sistem digunakan untuk memulihkan dari *crash*. Ada ongkos komputasinya. Anda beruntung saya tidak menagih biaya *defragmentasi* jiwa."

Budi terlalu lelah untuk berdebat. Ia mengeluarkan uang tunai. "Ini, Pak."

Pak Guntur mengambil uang itu, lalu kembali ke terminal. Ia mengetik:
`PAY C:\BILLING\INV_47B2.DAT /METHOD:CASH /AMOUNT:21350`

Komputer berbunyi *beep* puas. Pesan muncul: `Transaction complete. Closing file handle. Thank you for using Warung Ketik Pak Guntur. Have a nice day cycle.`

Budi bangkit, merasa sepuluh tahun lebih tua dan jauh lebih menghargai tombol *undo* di kehidupan nyata. Saat ia berjalan keluar, ia mendengar Pak Guntur bergumam pada komputernya, "Kerja bagus, sobat tua. Mungkin sudah saatnya kita mempertimbangkan *upgrade* ke QBasic untuk manajemen menu..."

Melangkah kembali ke jalanan yang ramai dengan *smartphone* dan aplikasi pesan-antar, Budi Santoso merenung. Ia baru saja makan nasi goreng yang dipesan dengan perintah DOS, menyaksikan *kernel panic* kuliner, dan membayar biaya pemulihan sistem. Mungkin rekomendasi koleganya tidak sepenuhnya salah. Itu memang sebuah pengalaman. Pengalaman yang sangat, sangat absurd. Dan entah kenapa, ia merasa sedikit rindu pada bunyi *beep* sederhana dari *prompt* `C:\>`. Atau mungkin itu hanya efek samping dari *driver* gulai otak yang masih berjalan di sistem pencernaannya.

---
**Illustration:** "A dimly lit, old-fashioned Indonesian eatery (warung). Center stage is a vintage beige IBM PC with a green monochrome screen displaying 'C:\>'. An elderly man (Pak Guntur) with a floppy disk necklace frantically types on the keyboard. A bewildered customer (Budi) stares at a plate of precisely arranged Nasi Goreng next to the computer. The screen flickers with a cryptic DOS error message like 'Non-System disk or disk error'. The atmosphere is a strange mix of nostalgic tech and culinary chaos, low-poly food sprites glitching near the plate."