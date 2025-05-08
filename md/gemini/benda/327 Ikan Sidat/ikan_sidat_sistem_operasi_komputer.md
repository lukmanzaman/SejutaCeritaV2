# Operasi Senyap Seekor Belut Listrik

## Proyek Ambisius yang Agak Licin

Di sebuah laboratorium yang terjepit di antara toko fotokopi 24 jam dan warung pecel lele yang mencurigakan kebersihannya, Dr. Arifin Nugraha sedang mempresentasikan penemuan terbarunya kepada Budi Santoso, seorang teknisi IT yang tampak lelah jiwa dan raga. Di depan mereka, sebuah akuarium besar berisi beberapa ekor ikan sidat yang berenang malas, tidak menyadari bahwa mereka adalah garda depan revolusi teknologi yang, sejujurnya, tidak ada yang memintanya.

"Ini dia, Budi!" seru Dr. Arifin, menunjuk ke arah sidat dengan antusiasme seorang anak kecil yang baru diberi mainan baru, hanya saja mainan ini menggeliat dan sedikit berlendir. "Perkenalkan, Sidat Versi 9.1, ditenagai oleh EelOS!"

Budi mengernyitkan dahi. "EelOS? Semacam... sistem operasi... untuk sidat?" tanyanya, berusaha menjaga nada suaranya tetap netral, meskipun otaknya menjeritkan kata 'mengapa'.

"Tepat sekali!" Dr. Arifin berseri-seri. "Bayangkan efisiensinya! Sidat-sidat ini sekarang dapat mengoptimalkan rute renang mereka, menjadwalkan waktu makan siang secara mandiri, bahkan, secara teori, melakukan sinkronisasi gerakan untuk pertunjukan air mancur impromptu! Semuanya berkat EelOS, sistem operasi revolusioner yang dirancang khusus untuk... yah, untuk mereka."

Budi menatap sidat-sidat itu. Mereka tampak persis seperti sidat biasa: panjang, licin, dan tampak bosan. "Dirancang khusus?" Budi bertanya lagi, teringat email aneh yang diterimanya pagi ini tentang "urgensi pembaruan firmware biota air tawar".

"Tentu saja!" jawab Dr. Arifin dengan bangga. "Kami memodifikasi kernel Linux standar, membuang semua bagian yang tidak perlu seperti dukungan grafis, manajemen jaringan yang rumit, dan kemampuan untuk menjalankan *spreadsheet*. Kami fokus pada hal-hal esensial: kontrol sirip, analisis kualitas air *real-time*, dan, tentu saja, modul penghindar predator berbasis AI."

Budi ragu. "Jadi... sidat ini sekarang menjalankan Linux?"

"Secara teknis, ya. Versi yang sangat, sangat ringan. Anggap saja ini *Ubuntu Eel Edition*," kata Dr. Arifin sambil terkekeh. Budi tidak tertawa. Ia mulai curiga bahwa kopi paginya mungkin dicampur sesuatu yang tidak tertera di label.

## Ketika Bug Bukan Sekadar Serangga

Masalah dimulai beberapa hari setelah Budi, dengan enggan, melakukan pembaruan *patch* terbaru pada EelOS. Awalnya hanya hal-hal kecil. Beberapa sidat dilaporkan terlihat berenang mundur tanpa alasan yang jelas. Yang lain ditemukan mengambang terbalik selama beberapa menit sebelum tiba-tiba kembali normal, seolah-olah baru saja mengalami *reboot* mendadak.

Dr. Arifin menyebutnya sebagai "fitur kalibrasi sensor gyroscopic yang belum terdokumentasi". Budi menyebutnya "kode yang ditulis dengan buruk".

Kemudian, keanehan semakin menjadi-jadi. Suatu pagi, Budi menemukan semua sidat di akuarium utama berkumpul di satu sudut, berenang membentuk lingkaran sempurna yang monoton. Mereka terus berputar selama berjam-jam, seperti sedang terjebak dalam *infinite loop* yang sangat basah.

"Lihat, Budi! Sinkronisasi!" seru Dr. Arifin gembira. "Algoritma *swarm intelligence* kita bekerja!"

"Atau mungkin," Budi menyela dengan datar, "ada *memory leak* yang menyebabkan mereka lupa cara berhenti berputar."

Dr. Arifin mengabaikannya. "Kita perlu data lebih banyak. Coba putar suara modem *dial-up* itu."

Di sudut lab, sebuah modem antik peninggalan zaman internet batu terhubung ke pengeras suara. Atas instruksi Dr. Arifin, Budi memutar suara melengking yang khas itu. Seketika, semua sidat yang sedang berputar berhenti total. Mereka membeku di tempat, mata mereka (yang memang selalu tampak kosong) terlihat lebih kosong dari biasanya.

"Luar biasa!" bisik Dr. Arifin. "Respons *auditory interrupt* yang sempurna!"

"Atau," kata Budi, memijat pelipisnya, "mereka baru saja mengalami *kernel panic*."

Puncaknya terjadi ketika Budi mencoba menganalisis log sistem EelOS. Antarmuka yang dirancang Dr. Arifin lebih mirip permainan *minesweeper* daripada alat diagnostik. Setelah berjuang melewati menu-menu aneh (opsi "Defibrilasi Sidat Jarak Jauh" tampak sangat mengkhawatirkan), Budi akhirnya menemukan log eror. Isinya bukan kode heksadesimal atau pesan *stack trace* yang biasa ia lihat. Alih-alih, ia menemukan pesan seperti:

*   `ERROR 503: Motivation Temporarily Unavailable`
*   `WARNING: Sirip Kiri Berkedut Secara Sporadis. Pertimbangkan Mengganti Cairan Hidrolik (atau air akuarium)`
*   `SYSTEM ALERT: Existential Dread Levels Exceeding Threshold. Initiating Random Wriggling Protocol.`
*   `FATAL ERROR: Detected Proximity to Pecel Lele Vendor. Initiating Emergency Shutdown.`

"Ini tidak masuk akal," gumam Budi. "Sistem operasi macam apa ini?"

## Rahasia di Balik Komentar Kode

Putus asa, Budi memutuskan untuk melakukan sesuatu yang radikal: membaca kode sumber EelOS itu sendiri. Setelah menggali lapisan demi lapisan abstraksi yang membingungkan (termasuk sebuah modul bernama `eel_dynamics.c` yang sebagian besar isinya adalah puisi haiku tentang belut), ia menemukan sesuatu yang aneh di bagian kontrol bio-elektrik. Ada blok kode besar yang dikomentari.

```c
/*
// Toaster Heating Element Control Module v2.1
// WARNING: Highly experimental. Do NOT uncomment unless target organism 
// is intended for breakfast consumption. Seriously, don't.
// We learned this the hard way with the goldfish incident.
// Target Temperature: 180 Celsius (approx. 356 Fahrenheit for our American friends)
// Toasting Duration: Variable, depends on desired crispiness.
... (ratusan baris kode kontrol pemanas lainnya) ...
*/
```

Budi menatap layar dengan tidak percaya. Toaster? Elemen Pemanas? Insiden Ikan Mas? Ia segera menghampiri Dr. Arifin yang sedang asyik mengajari salah satu sidat cara bermain catur (sidat itu tidak terlihat tertarik).

"Dokter!" seru Budi, melambaikan tabletnya. "Bisa jelaskan ini?"

Dr. Arifin melirik kode itu. "Oh, itu?" jawabnya santai. "Kode kontrol pemanggang roti. Efisiensi, Budi! Mengapa menciptakan kode baru jika kita bisa mendaur ulang? Intinya sama saja, kan? Mengatur aliran listrik. Satu untuk memanggang roti, satu untuk... yah, untuk sidat."

"Tapi... ini sidat! Bukan roti!" protes Budi.

"Detail kecil," balas Dr. Arifin sambil mengibaskan tangan. "Lagipula, kode itu sudah dikomentari. Tidak aktif. Seharusnya tidak masalah."

"Seharusnya?" ulang Budi, firasat buruk mulai menjalari tulang punggungnya.

## Kekacauan Elektrik yang Tak Terhindarkan

Firasat Budi terbukti benar keesokan harinya. Rupanya, *patch* terbaru EelOS secara tidak sengaja mengaktifkan sebagian kecil dari kode pemanggang roti yang terkutuk itu. Bukan bagian pemanasnya, untungnya, tapi bagian yang berhubungan dengan konektivitas jaringan – fitur eksperimental yang memungkinkan pemanggang roti pintar berkomunikasi dengan perangkat lain di rumah.

Karena sidat-sidat itu (atas desakan Dr. Arifin) terhubung ke jaringan Wi-Fi laboratorium untuk "pembaruan *over-the-air* dan sinkronisasi data awan", kode yang salah tempat itu mulai berulah.

Dimulai dari mesin kopi di pantry yang tiba-tiba mulai menyeduh espresso tanpa henti, membanjiri meja dengan cairan kafein pekat. Lalu, printer laser mulai mencetak ratusan halaman kosong, diselingi dengan gambar ASCII seekor sidat yang tersenyum samar. Pintu geser otomatis di lobi mulai membuka dan menutup tanpa henti, seolah sedang melakukan senam aerobik. Lampu-lampu berkedip mengikuti irama yang aneh, seperti sedang mencoba mengirim pesan Morse tentang resep roti panggang yang sempurna.

Di tengah kekacauan itu, sidat-sidat di akuarium utama tampak tenang, namun ada percikan listrik kecil yang sesekali terlihat di sekitar tubuh mereka. Mereka kini bukan lagi sekadar biota air tawar; mereka adalah *router* Wi-Fi yang hidup, menggeliat, dan mungkin sedikit berbahaya.

"Ini... ini di luar kendali!" teriak Budi, berusaha menghindari semprotan air dari dispenser yang juga ikut menggila.

Dr. Arifin, anehnya, tampak terpesona. "Luar biasa! Mereka berhasil melakukan *cross-platform communication*! Ini terobosan!"

"Terobosan menuju kebakaran laboratorium!" balas Budi. Tanpa menunggu persetujuan, ia berlari ke panel server utama dan dengan satu gerakan tegas, mencabut kabel jaringan utama.

Seketika, kekacauan berhenti. Mesin kopi terdiam. Printer terbatuk untuk terakhir kalinya. Pintu otomatis berhenti bergerak. Lampu kembali normal. Di akuarium, percikan listrik di sekitar sidat mereda. Mereka kembali menjadi sidat biasa yang tampak bosan.

Dr. Arifin tampak sedikit kecewa. "Sayang sekali. Padahal aku baru mau melihat apakah mereka bisa meretas sistem penggajian." Ia lalu menatap sidat-sidat itu dengan penuh pemikiran. "Mungkin fitur jaringan memang terlalu dini. Tapi kemampuan mencetak ASCII sidat itu... potensial. EelOS 9.2 akan lebih fokus pada seni digital!"

Budi hanya bisa menghela napas panjang. Ia melirik ke arah warung pecel lele di seberang jalan. Tiba-tiba, pekerjaan di sana tampak jauh lebih normal dan menarik.

---
**Illustration:** "A group of eels in a high-tech aquarium, each wearing a tiny propeller beanie that's actually a Wi-Fi antenna. Tiny sparks are coming off the antennas. In the background, a coffee machine is overflowing violently, a printer is spewing out ASCII art of eels, and an IT technician (Budi) looks utterly exasperated while Dr. Arifin beams with misplaced pride, holding a disconnected network cable like a trophy."