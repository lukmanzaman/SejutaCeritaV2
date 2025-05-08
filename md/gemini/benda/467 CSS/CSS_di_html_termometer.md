# Temperatur Kode Merah

## Sebuah Termometer dan Ambisi Digital Perusahaan

Semua bermula dari sebuah termometer. Bukan sembarang termometer tentu saja. Ini adalah TermoTron 9000X, sebuah gawai berkilauan dengan layar LCD yang lebih besar dari ponsel pintar kebanyakan dan tombol-tombol yang jumlahnya cukup untuk mengendalikan stasiun luar angkasa kecil. Pak Hardiman, Manajer Divisi Teknologi Informasi (dan Apapun Yang Berhubungan Dengan Kabel) di PT Maju Mundur Sejahtera, memboyongnya ke kantor dengan ekspresi wajah seseorang yang baru saja menemukan obat untuk kebotakan sekaligus memenangkan lotre.

"Budi!" panggilnya, meletakkan kotak TermoTron 9000X di meja Budi Sanjaya dengan bunyi gedebuk yang membangkitkan debu arsip dari tahun fiskal sebelumnya. "Lihat ini! Teknologi terkini! Akan kita pasang di *header* situs web internal kita. Menampilkan suhu kantor secara *real-time*. Bayangkan, Bud! Klien datang, lihat situs kita, langsung terkesan. 'Wow,' kata mereka, 'perusahaan ini bukan hanya canggih, tapi juga peduli suhu ruangan karyawannya!'"

Budi, yang sedang khusyuk berperang dengan sebuah *bug* JavaScript yang membuat tombol 'Simpan' kadang berfungsi sebagai tombol 'Hapus Semua Data Penting', hanya mengangguk samar. Menampilkan suhu dari termometer ke HTML? Seberapa sulit memangnya? Sedikit API *call*, sedikit HTML, mungkin percikan CSS agar tampak manis. Pekerjaan sepuluh menit, pikirnya naif. Oh, betapa naifnya.

Pak Hardiman, sementara itu, sudah merobek kotak seperti anak kecil di pagi Natal, mengeluarkan TermoTron yang mengilat. "Ada colokan USB-C, Bluetooth 5.2, Wi-Fi 6E, bahkan NFC! Manualnya setebal kamus, tapi tenang, saya sudah baca bagian 'Quick Start'-nya." Dia menancapkan kabel USB ke komputer Budi. "Nah, sekarang tinggal kamu tampilkan di web, ya? Yang keren, Bud! Pakai gradasi warna mungkin? Biru kalau dingin, merah kalau panas?"

Budi menghela napas. Gradasi warna berdasarkan suhu. *Real-time*. Tentu saja. Kenapa tidak sekalian menambahkan efek partikel salju jika suhu di bawah 20°C dan api berkobar jika di atas 30°C?

## Perang Salib Melawan Cascading Style Sheets

Integrasi data dari TermoTron ternyata semudah membalik telapak tangan – jika telapak tangan Anda terbuat dari jeli dan dilapisi minyak pelumas. Setelah berjibaku dengan *driver* yang sepertinya ditulis dalam bahasa pemrograman alien dan dokumentasi API yang lebih samar dari puisi surealis, Budi berhasil mendapatkan angka suhu mentah. Angka itu muncul di sebuah elemen `<div>` sederhana di *header*. Sukses? Belum.

Angka itu menari liar. 22°C, lalu sedetik kemudian melompat ke 85°C, turun ke -10°C, lalu stabil sejenak di 42.17°C sebelum melesat lagi ke 150°C. Bukan hanya angkanya, elemen `<div>` itu sendiri seolah kerasukan. Warnanya berubah-ubah dari biru Arktik ke merah vulkanik dalam kedipan mata. Posisinya? Kadang di kanan atas, kadang melayang di tengah halaman menutupi logo perusahaan, kadang menyusut jadi titik kecil di pojok kiri bawah.

"CSS," gumam Budi pada dirinya sendiri. "Pasti masalah CSS."

Maka dimulailah perang salib Budi melawan Cascading Style Sheets. Dia mengerahkan seluruh arsenalnya. `position: relative;` dilawan dengan `position: absolute;`. `z-index: 1;` dinaikkan menjadi `z-index: 9999;`. `margin: auto;` diganti dengan kalkulasi `calc()` yang rumit melibatkan persentase, piksel, dan satuan `vw` yang misterius. Dia mencoba `float`, lalu beralih ke `flexbox`, kemudian menyerah dan mencoba `grid`. Setiap baris kode diakhiri dengan `!important`, sebuah teriakan putus asa dalam sintaks komputer.

Dia membuka dua belas *tab browser* berisi dokumentasi MDN, artikel Stack Overflow, blog desainer web terkenal, dan forum-forum tempat para *coder* berdebat sengit tentang apakah *padding* sebaiknya diukur dalam `em` atau `rem` seolah itu adalah persoalan hidup dan mati peradaban.

"Mungkin ini masalah *specificity*," pikirnya pada hari kedua, matanya merah dikelilingi lingkaran hitam seperti panda yang kurang tidur. "Atau *inheritance*? Atau jangan-jangan *box model*-nya berbeda di peramban ini?" Dia menginstal lima peramban berbeda, termasuk satu yang namanya terdengar seperti penyakit kulit langka. Hasilnya sama: elemen suhu itu tetap menari-nari seperti sedang disko di bawah pengaruh zat terlarang.

## Pak Hardiman dan Filosofi Deadline

"Gimana, Bud? Sudah stabil suhunya?" tanya Pak Hardiman setiap dua jam sekali, muncul di kubikel Budi seperti hantu penasaran.

"Belum, Pak. Ini sepertinya ada konflik antara *stylesheet* bawaan *framework* dengan kode kustom saya. Ditambah lagi, ada kemungkinan *rendering engine* peramban tertentu..."

"Ya, ya, teknis," potong Pak Hardiman, matanya melirik jam tangan yang lebih besar dari TermoTron. "Intinya, kapan beres? Klien dari Jepang mau presentasi lusa. Mereka sangat detail soal suhu, katanya."

Budi ingin sekali menjelaskan bahwa masalahnya mungkin bukan sekadar detail CSS, melainkan ada anomali fisika kuantum yang terjadi di dalam elemen `<div>`-nya. Tapi dia tahu itu percuma. Bagi Pak Hardiman, semua masalah komputer bisa diselesaikan dengan me-*restart* atau, paling banter, memanggil "orang IT" (yaitu Budi).

"Saya usahakan secepatnya, Pak," jawab Budi diplomatis, sambil dalam hati menambahkan `@media (max-width: 1px) { display: none !important; }` pada elemen suhu itu, hanya untuk kepuasan sesaat.

## Misteri Fluktuasi Angka dan Warna

Di tengah keputusasaan CSS-nya, Budi mulai menyadari pola aneh. Angka suhu yang melonjak gila-gilaan dan warna merah menyala sering kali berbarengan dengan suara dengungan keras yang datang dari ruang server di sebelah kubikelnya. Suara itu kadang intens, kadang mereda. Ketika suara mereda, angka suhu di web cenderung lebih 'normal' (sekitar 35-45°C, yang masih terlalu panas untuk kantor ber-AC) dan warnanya menjadi oranye atau kuning.

"Ilusi optik," Budi meyakinkan dirinya. "Stres dan kurang kafein membuat otakku menghubungkan hal-hal yang tidak berhubungan." Dia menyeduh cangkir kopinya yang ketujuh belas hari itu, mengabaikan dengungan server dan kembali menatap baris-baris kode CSS yang kini sudah lebih panjang dari naskah undang-undang.

Dia bahkan sempat mencoba teori gila: mungkin TermoTron menangkap panas dari monitornya sendiri? Atau panas dari *chip* grafis komputernya saat me-*render* animasi CSS yang rumit? Dia mematikan monitor, menurunkan resolusi, bahkan mencoba *coding* dengan mode teks murni. Elemen suhu itu tetap berulah.

## Pencerahan di Balik Stiker Garansi

Malam ketiga. Kantor sudah sepi. Hanya Budi, ditemani suara dengungan server yang kini terdengar seperti raungan mesin jet, dan tumpukan gelas kopi kosong. CSS-nya sudah menjadi monster Frankenstein, tambal sulam dari berbagai solusi *online*, penuh komentar `// Jangan tanya kenapa ini berhasil` dan `// Semoga Tuhan mengampuni saya`. Tapi elemen suhu itu masih menggila.

Frustrasi mencapai puncaknya. Budi, dalam gerakan impulsif yang tidak biasanya, menendang pelan unit komputer di bawah mejanya. Tendangan itu tidak berpengaruh pada komputer, tapi sedikit menggeser TermoTron 9000X yang tergeletak pasrah di sudut meja. Sesuatu yang kecil menarik perhatiannya di bagian belakang perangkat itu, sesuatu yang selama ini tertutup stiker garansi hologram berkilauan.

Dengan jari gemetar karena kafein dan kelelahan, Budi mengelupas stiker itu. Di baliknya, ada sebuah saklar geser mungil. Sangat mungil sehingga perlu kuku untuk menggesernya. Di samping saklar itu ada tulisan kecil, nyaris tak terbaca:

**MODE:** `[ Lingkungan | Server ]`

Saklar itu sedang berada di posisi "Server".

Jantung Budi berhenti sejenak, lalu berdegup kencang. Server? Mungkinkah? Dengan harapan yang membuncah seperti gelembung sabun, dia menggeser saklar itu ke posisi "Lingkungan".

Dia menatap layar monitornya. Elemen `<div>` suhu itu berhenti menari. Warnanya stabil menjadi biru sejuk. Angkanya? 23.5°C. Posisi? Tepat di kanan atas *header*, rapi dan sopan. CSS yang dia tulis tiga hari lalu, sebelum semua `!important` dan `z-index` gila-gilaan, ternyata berfungsi sempurna.

## Kemenangan yang Terasa Agak Hambar

Jadi, selama tiga hari tiga malam, Budi tidak sedang melawan CSS. Dia sedang mencoba membuat *styling* yang 'masuk akal' untuk visualisasi *real-time* suhu inti prosesor di ruang server sebelah, yang sepertinya sedang bekerja rodi – mungkin, pikir Budi getir, menambang mata uang digital untuk membiayai liburan eksotis seseorang. Dengungan keras itu adalah kipas pendingin server yang meraung-raung.

Pintu ruangan terbuka. Pak Hardiman masuk dengan senyum lebar, membawa sekotak donat. "Pagi, Bud! Lembur lagi? Wah, lihat! Sudah beres ya! Keren sekali tampilannya! Biru sejuk, angkanya pas. Tuh kan, apa saya bilang? Kamu memang jagonya CSS! Pasti cuma masalah kecil kemarin, kan?"

Budi menatap Pak Hardiman, lalu ke layar, lalu ke TermoTron 9000X yang kini tampak begitu polos dan lugu. Dia mengambil satu donat meses. Rasanya hambar.

"Iya, Pak," jawab Budi pelan. "Cuma masalah CSS."

---
**Illustration:** "A stressed programmer with wild hair and multiple empty coffee cups surrounding him, staring intensely at a computer screen showing wildly fluctuating temperature readings (`-50°C` in icy blue, `150°C` in fiery red, element positioned erratically). Next to the computer, a ridiculously oversized, shiny digital thermometer (TermoTron 9000X) sits innocently, with a tiny, almost hidden switch on its back labeled 'Mode: Environment / Server', currently pointing to 'Server'. In the background, visible through a doorway, is a server rack glowing ominously."