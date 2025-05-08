# Musyawarah Satu Ketukan Jari

## Perihal Tombol yang Terlalu Sopan

Budi Hartono, seorang pemuda yang baru saja lulus dari jurusan Informatika Terapan dengan spesialisasi Desain Antarmuka Pengguna yang Intuitif (dan gelar yang terdengar jauh lebih mengesankan daripada kenyataannya), mendapati dirinya berada dalam situasi yang, menurut standar Silicon Valley tempat impiannya berada, sangat tidak intuitif. Dia ditugaskan oleh sebuah LSM baik hati namun sedikit naif untuk mendigitalkan sistem administrasi Desa Sukamaju Mundur, sebuah desa yang namanya saja sudah menyiratkan ambivalensi terhadap konsep kemajuan.

Proyek pertamanya adalah Aplikasi "Lapor Pak!", sebuah platform sederhana bagi warga untuk melaporkan segala keluhan, mulai dari lampu jalan mati hingga ayam tetangga yang berkokok terlalu pagi dengan nada sumbang. Masalahnya bukan pada sistem pelaporan. Bukan. Masalahnya terletak pada satu elemen kecil yang seharusnya paling sederhana: tombol "Setuju".

Di dunia normal, tombol "Setuju" berfungsi layaknya tombol "Setuju". Anda menekannya, dan voila, persetujuan tercatat, data terkirim, proses berjalan. Sederhana, efisien, impersonal. Namun, tombol "Setuju" di aplikasi "Lapor Pak!" versi Desa Sukamaju Mundur bekerja dengan cara yang berbeda. Sangat, sangat berbeda.

Ketika seorang warga, sebut saja Pak Bejo, mencoba menyetujui pembaruan syarat dan ketentuan aplikasi (yang isinya mungkin hanya penambahan satu koma), menekan tombol "Setuju" tidak serta-merta menyelesaikan tugas. Alih-alih, aplikasi menampilkan pesan: "Permintaan persetujuan Anda sedang dalam proses Musyawarah Digital Tingkat RT. Mohon tunggu notifikasi dari Ketua RT, Hansip Jaga Malam, dan Ibu Kepala Dawis setempat. Estimasi waktu: 3-5 hari kerja, tergantung jadwal ronda dan arisan."

Budi awalnya mengira ini adalah bug paling spektakuler dalam sejarah coding. Dia menghabiskan tiga hari tiga malam (diselingi tidur ayam dan kopi pahit sisa rapat desa) untuk men-debug kode tersebut. Dia memeriksa backend, frontend, middleware, bahkan sempat curiga ada gremlin digital yang bersarang di server desa (yang ternyata adalah komputer Pentium II tua di sudut Balai Desa, dijaga oleh seekor kucing belang tiga bernama "Bandwidth"). Hasilnya nihil. Kodenya bersih. Sempurna, malah.

## Intervensi Kearifan Lokal

Pada hari keempat, dengan mata merah dan tingkat kafein yang bisa menghidupkan kembali dinosaurus kecil, Budi memutuskan untuk melakukan pendekatan radikal: bertanya langsung kepada pengguna akhir, dalam hal ini, Pak Karyo "Enter" Wicaksono, Ketua RT 03 sekaligus pemegang kunci gudang Balai Desa (dan server).

"Pak RT," Budi memulai dengan hati-hati, "Saya perhatikan ada sedikit... keunikan pada fungsi tombol 'Setuju' di aplikasi 'Lapor Pak!'."

Pak Karyo, seorang pria paruh baya dengan kumis tebal yang tampaknya memiliki kehidupan sendiri dan selalu memakai peci miring, menyesap kopinya. "Oh, tombol 'Monggo Dipun Rembag Rumiyin' itu?" tanyanya santai. (Monggo Dipun Rembag Rumiyin: Silakan Didiskusikan Dulu).

Budi mengerjap. "Maaf, Pak? Tombol apa?"

"Ya itu, tombol yang Mas Budi sebut 'Setuju'. Kami di sini merasa kata 'Setuju' itu terlalu... langsung. Kurang sopan. Kurang mencerminkan semangat gotong royong dan musyawarah mufakat," jelas Pak Karyo, seolah sedang membahas filsafat ketatanegaraan, bukan tombol aplikasi. "Jadi, kami minta pada programmer sebelumnya..."

Budi menelan ludah. Programmer sebelumnya adalah legenda desa, seorang pensiunan teknisi roket yang kembali ke kampung halaman dan menghabiskan sisa hidupnya merancang sistem irigasi berbasis Arduino dan, rupanya, tombol persetujuan yang terlalu berbudaya ini.

"...untuk membuatnya sedikit lebih... komunal," lanjut Pak Karyo. "Jadi kalau ada warga mau 'setuju', sistem akan otomatis mengirim notifikasi ke saya, Pak Hansip Sutresno 'Firewall' Hardjono, dan Bu Sri 'Cache' Lestari selaku Kepala Dawis. Kami bertiga akan rapat singkat via grup WhatsApp 'Siskamling Digital RT 03'. Kalau semua sepakat, baru saya akan memberikan 'Validasi Jempol Digital' lewat aplikasi khusus RT."

Budi terdiam. Otaknya mencoba memproses informasi ini. Sebuah tombol "Setuju" yang memicu rapat tiga orang via WhatsApp dan memerlukan validasi jempol digital dari ketua RT. Ini bukan bug. Ini adalah fitur birokrasi yang menyamar sebagai kode.

"Tapi... tapi Pak," gagap Budi, "Itu kan jadi lama sekali? Bagaimana kalau ada hal darurat?"

Pak Karyo tersenyum bijak. "Mas Budi, di desa ini, tidak ada yang benar-benar darurat kecuali hajatan kehabisan beras atau dangdutan berhenti mendadak. Lagipula, proses ini memastikan tidak ada keputusan gegabah. Semua harus dirembag dulu. Itu inti demokrasi Pancasila, versi digital."

## Eskalasi Absurditas

Budi mencoba berargumen. Dia menjelaskan konsep user experience, efisiensi, real-time data processing. Pak Karyo mendengarkan dengan sabar, sesekali mengangguk, lalu menjawab dengan analogi tentang pentingnya menunggu singkong matang sempurna sebelum dicabut atau filosofi di balik kenapa rendang paling enak dimasak semalaman.

Frustrasi, Budi mencoba jalur lain. Dia menemui Pak Hansip Sutresno, berharap mendapat dukungan dari sisi keamanan. Pak Sutresno, yang sedang sibuk memoles pentungan satpamnya sambil memantau lalu lintas data desa lewat laptop tua yang layarnya bergaris-garis, hanya mengangkat bahu. "Perintah Pak RT, Mas. Lagian, bagus juga. Jadi saya tahu kalau ada warga yang aneh-aneh mau 'setuju' sama hal yang mencurigakan tengah malam. Bisa langsung saya gerebek digital."

Bu Sri, Kepala Dawis, lebih antusias. "Oh, bagus itu, Mas! Jadi kami, ibu-ibu, bisa memastikan syarat dan ketentuan aplikasi itu ramah keluarga dan tidak mengandung unsur-unsur yang bisa merusak moral generasi muda. Kemarin kami hampir menolak pembaruan karena ada gambar ikon 'suka' yang bentuknya terlalu... provokatif." Ikon yang dimaksud adalah jempol standar.

Budi merasa seperti terjebak dalam episode "Black Mirror" yang disutradarai oleh grup lawak Srimulat. Dia membayangkan rapat darurat dewan direksi di Cupertino membahas "Tingkat Konversi Persetujuan Musyawarah Mufakat di Pasar Berkembang Pedesaan Asia Tenggara".

## Penerimaan dan Inovasi Terpaksa

Akhirnya, Budi menyerah. Dia tidak bisa melawan logika kolektif Desa Sukamaju Mundur yang menganggap efisiensi sebagai bentuk ketidaksopanan. Alih-alih memperbaiki tombol "Setuju", dia malah menambahkan fitur baru berdasarkan masukan warga:

  1. **Notifikasi Kentongan Digital:** Setiap kali ada permintaan persetujuan baru, selain notifikasi WhatsApp, akan ada suara kentongan khas desa yang berbunyi dari speaker ponsel Pak RT, Pak Hansip, dan Bu Sri. Nadanya berbeda-beda tergantung tingkat urgensi (yang ditentukan oleh algoritma kompleks berdasarkan jam posting dan kata kunci seperti "penting", "darurat", atau "kucing hilang").

  2. **Fitur "Pending Kopi Pagi":** Jika permintaan persetujuan masuk sebelum jam 7 pagi, sistem akan otomatis menundanya hingga Pak RT selesai menikmati kopi paginya. Ini dianggap penting untuk menjaga kejernihan pikiran dalam mengambil keputusan.

  3. **Opsi "Titip Absen Musyawarah":** Jika salah satu dari tiga pemegang validasi berhalangan hadir rapat WhatsApp (misalnya karena sedang hajatan atau menonton sinetron favorit), mereka bisa menitipkan suara "setuju" atau "tidak setuju" kepada anggota lain, dengan syarat menyertakan alasan yang bisa dipertanggungjawabkan secara adat.




Anehnya, setelah "perbaikan" ini, tingkat kepuasan pengguna aplikasi "Lapor Pak!" di Desa Sukamaju Mundur meroket. Warga merasa lebih didengar, meskipun prosesnya jadi lebih lama. Desa-desa tetangga mulai melirik sistem ini, menganggapnya sebagai puncak inovasi teknologi yang berakar pada kearifan lokal.

Budi Hartono? Dia akhirnya dipromosikan menjadi Kepala Divisi Inovasi Kearifan Lokal Digital di LSM tersebut. Pekerjaan utamanya sekarang adalah menerjemahkan manual coding Python ke dalam bahasa Jawa Kromo Inggil dan merancang server desa yang bisa didinginkan dengan rendaman air kembang tujuh rupa. Dia tidak lagi bermimpi tentang Silicon Valley. Dia sekarang terlalu sibuk memastikan server tidak down saat malam Jumat Kliwon.

---

**Illustration:** "A slightly chaotic village meeting scene inside a traditional Indonesian 'Balai Desa' which doubles as a server room. An exasperated young programmer (Budi) in a modern tech company t-shirt gestures wildly at a laptop screen showing a button labeled 'Monggo Dipun Rembag Rumiyin'. Around him, elderly villagers in traditional attire, including a village head (Pak Karyo) with a magnificent mustache and tilted peci, a security guard (Hansip Sutresno) holding a nightstick and a smartphone, and a stern-looking woman (Bu Sri) peer intently at the screen. Wires hang like vines from the ceiling, mingling with offerings of flowers and incense near an old Pentium II computer tower guarded by a calico cat named 'Bandwidth'. The overall mood is a humorous clash of high-tech ambition and deeply ingrained local bureaucracy."
