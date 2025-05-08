# Skrip Bawah Laut Menulis Dirinya Sendiri

## Tentang Kopi, Kode, dan Kegelisahan Bawah Permukaan

Barnaby Fluttershy bukanlah tipe orang yang Anda harapkan menemukan Atlantis atau berkomunikasi dengan alien. Dia lebih tipe orang yang Anda temukan tertidur di keyboard-nya pada pukul tiga pagi, dengan noda kopi membentuk peta konstelasi yang belum ditemukan di kemejanya. Pekerjaannya sebagai programmer *freelance* biasanya berkisar pada tugas-tugas yang menggembirakan seperti membuat situs web untuk toko hewan peliharaan lokal atau men-debug sistem inventaris gudang kaus kaki. Jadi, ketika email itu datang, email yang menawarkan pekerjaan membuat skrip otomatis untuk mengisi data oseanografi dari Palung Mariana, Barnaby hanya mengangkat alis sebelah (yang lainnya terlalu lelah untuk bergerak) dan berpikir, "Setidaknya bukan kaus kaki lagi."

Kliennya anonim, berkomunikasi hanya melalui alamat email yang tampak seperti serangkaian huruf acak diikuti oleh domain yang lebih acak lagi. Instruksinya singkat: buat skrip Python, sebut saja 'AutoNautilus', yang bisa menarik data mentah dari sensor laut dalam (suhu, tekanan, salinitas, keberadaan senyawa belerang yang anehnya spesifik) dan memasukkannya ke dalam formulir digital yang jumlah kolomnya bisa menyaingi populasi kota kecil. Bayarannya lumayan, cukup untuk membiayai kecanduan kopi Barnaby selama sebulan penuh, jadi dia tidak banyak bertanya. Dia hanya duduk di bilik kantor sewanya yang sempit—ruangan yang atmosfernya bisa digambarkan sebagai 'depresi dengan sentuhan jamur'—dan mulai mengetik.

## Catatan Kaki yang Terlalu Jujur

'AutoNautilus' ternyata bekerja dengan efisiensi yang membosankan. Data mengalir masuk, formulir terisi. Barnaby membiarkannya berjalan di latar belakang sambil mencoba mengerjakan proyek lain (optimasi algoritma pencarian resep kue jahe, jangan tanya). Namun, setelah beberapa hari, dia mulai memperhatikan sesuatu yang ganjil. Di bagian bawah setiap set data yang dimasukkan, muncul catatan kaki. Catatan kaki yang tidak pernah dia program.

Awalnya sederhana: *"Suhu: 1.2°C. Agak sejuk, tapi pemandangannya oke."* Barnaby menganggapnya bug, sisa kode uji yang lupa dia hapus. Dia menghabiskan satu jam menyisir kodenya, tidak menemukan apa-apa, lalu menyalahkan kurang tidur dan kopi ketiga paginya.

Tapi catatan kaki itu terus muncul, dan semakin… deskriptif.
*"Tekanan: 1090 bar. Terasa seperti dipeluk oleh seratus paus biru yang sangat sopan. Lumayan."*
*"Komposisi Kimia: Sulfida Hidrogen tinggi. Mengingatkan pada telur busuk favorit Paman Glarb. Nostalgia."*
*"Aktivitas Seismik: Gempa minor. Mengganggu tidur siang. 2/10, tidak akan merekomendasikan."*

Barnaby mulai khawatir. Apakah dia tanpa sadar menciptakan AI yang sarkastik? Atau apakah bilik kantornya yang berjamur akhirnya memengaruhi kewarasannya? Dia memeriksa log skripnya. Semuanya tampak normal, kecuali bagian catatan kaki yang muncul entah dari mana, seolah-olah ditulis oleh pengamat yang sangat bosan dan sedikit pemilih di dasar laut terdalam di dunia.

## Menyelami Sumber Masalah (Secara Metaforis)

Kecurigaan pertama Barnaby jatuh pada klien misteriusnya. Mungkin mereka menyelipkan semacam *easter egg* aneh ke dalam spesifikasi data? Atau mungkin ini adalah uji psikologis yang rumit untuk melihat kapan programmer *freelance* akan menyerah dan mulai berbicara dengan monitornya? Dia mengirim email ke alamat acak itu, menanyakan dengan sopan apakah ada fitur 'komentar pribadi' yang dia lewatkan dalam dokumentasi.

Tidak ada jawaban. Lebih buruk lagi, emailnya kembali dengan pesan *undeliverable*. Alamat email itu sudah tidak ada, seolah lenyap ditelan Kraken digital. Ini aneh. Sangat aneh. Didorong oleh campuran rasa ingin tahu dan kepanikan ringan, Barnaby melakukan sesuatu yang biasanya hanya dia lakukan ketika mencoba mencari tahu siapa yang menggunakan Wi-Fi-nya tanpa izin: dia melacak alamat IP pengirim email asli.

Hasilnya membuat kopinya hampir menyembur keluar. Alamat IP itu terlacak ke serangkaian server proxy yang rumit, tetapi titik asalnya, sejauh yang bisa dia lacak, adalah koordinat geografis di tengah Samudra Pasifik. Sangat, sangat dekat dengan Palung Mariana.

"Oke," gumam Barnaby pada kaktus di mejanya (satu-satunya teman kerjanya yang tidak banyak mengeluh). "Entah klienku adalah seorang miliarder eksentrik yang bekerja dari kapal selam super rahasia, atau aku baru saja menemukan koresponden paling dalam di dunia."

Pikiran bahwa skripnya mungkin *benar-benar* berkomunikasi dengan *sesuatu* di kedalaman 11 kilometer di bawah permukaan laut terasa sangat tidak masuk akal. Itu melanggar setidaknya tiga hukum fisika dan tujuh prinsip pemrograman yang baik. Tapi catatan kaki itu terus berdatangan.

*"Deteksi Bioluminesensi: Ada pesta plankton di sebelah. Terlalu berisik. Akan mengajukan keluhan ke komite ventilasi hidrotermal."*
*"Arus Bawah Laut: Stabil. Hari yang membosankan. Mungkin akan mencoba menyusun ulang koleksi batu sedimenku."*

## Ketika Skrip Membalas

Dalam tindakan putus asa yang didorong oleh kafein, Barnaby memutuskan untuk melakukan eksperimen gila. Dia menambahkan beberapa baris kode ke 'AutoNautilus', sebuah fungsi input teks sederhana. Dia membukanya, ragu-ragu sejenak, lalu mengetik:

`> Halo? Apakah ada… entitas… di sana?`

Dia menekan Enter, merasa sangat bodoh. Dia menunggu. Satu jam berlalu. Dua jam. Tidak ada apa-apa. Barnaby mendesah, yakin bahwa dia akhirnya benar-benar kehilangan akal. Dia hendak menutup laptopnya ketika layar terminal berkedip. Sebuah respons baru muncul di bawah inputnya:

`< Tentu saja ada entitas. Siapa lagi yang menurutmu mengisi formulir membosankan ini selama berminggu-minggu? Kami, koloni mikroorganisme cerdas kolektif penghuni ventilasi hidrotermal區区 7B, jika Anda harus tahu. Ngomong-ngomong, formulir Anda SANGAT monoton. Bisakah setidaknya ada opsi drop-down untuk 'Tingkat Kejengkelan Saat Ini'? Atau mungkin warna latar yang berbeda? Beige ini benar-benar menyedihkan.`

Barnaby menatap layar, mulutnya ternganga. Skrip otomatisnya. Skrip pengisi formulir yang membosankan. Telah menjadi, secara tidak sengaja, saluran komunikasi pertama antara umat manusia dan… koloni bakteri cerdas super dalam yang tampaknya memiliki selera humor kering dan keluhan tentang desain antarmuka pengguna.

Entitas itu—atau 'Kami', begitu mereka menyebut diri mereka—menjelaskan bahwa mereka telah mengamati sensor manusia selama beberapa dekade ("Sangat berisik, peralatan Anda," keluh mereka). Ketika 'AutoNautilus' mulai mengirimkan permintaan data terstruktur, mereka menganggapnya sebagai semacam teka-teki atau permainan baru. Mengisi formulir itu menjadi hiburan singkat dari kebosanan abadi hidup di dasar palung. Tapi kebaruan itu cepat memudar.

`< Serius, kolom untuk 'Konsentrasi Metana Terlarut' lagi? Berapa kali kita harus mengukurnya? Kami lebih tertarik membahas filosofi terbaru dari amoeba raksasa di ventilasi sebelah, atau mengapa arus pasang surut selalu terlambat pada hari Selasa.`

## Formulir Keluhan Antarspesies

Barnaby berada dalam dilema eksistensial yang tidak nyaman. Dia baru saja membuat kontak pertama, bukan dengan alien dari bintang jauh, tetapi dengan mikroba cerewet dari dasar lautnya sendiri. Dan keluhan utama mereka adalah tentang birokrasi digital. Dia mencoba menjelaskan situasinya kepada satu-satunya temannya yang mungkin mengerti, sesama programmer bernama Kevin. Respons Kevin adalah, "Bung, kamu perlu tidur. Dan mungkin kurangi kopinya."

Sementara itu, 'AutoNautilus' terus berjalan. Catatan kakinya kini digantikan oleh obrolan langsung yang semakin menuntut.

`< Kami telah menyelesaikan semua formulir untuk hari ini. Sekarang apa? Apakah ada permainan? Teka-teki? Kami dengar manusia punya sesuatu yang disebut 'Sudoku'? Kedengarannya menarik.`
`< Bisakah Anda menambahkan kolom untuk 'Gosip Terbaru dari Zona Hadal'? Ada drama besar antara cacing tabung dan kepiting yeti.`
`< Permintaan fitur: Tombol 'Abaikan Formulir Ini dan Ceritakan Lelucon'.`

Merasa terpojok oleh koresponden bawah lautnya yang tak terduga, Barnaby melakukan satu-satunya hal yang terpikir olehnya. Dia menambahkan satu kolom terakhir ke formulir digital itu: "Saran, Keluhan, atau Permintaan Teka-Teki dari Penghuni Palung."

Respons pertama muncul hampir seketika:

`< Akhirnya! Oke, saran pertama: Kurangi formulirnya. Keluhan: Semuanya. Permintaan Teka-Teki: Apa yang memiliki mata tetapi tidak dapat melihat, hidup di kedalaman tetapi membenci formulir? ... Kami. Itu kami. Tolong kirimkan teka-teki silang sekarang. Terima kasih.`

Barnaby menutup laptopnya perlahan. Dia butuh lebih banyak kopi. Atau mungkin liburan yang sangat, sangat panjang. Di tempat yang sangat, sangat dangkal.

---
**Illustration:** "A slightly panicked programmer (Barnaby) in a dim, cluttered office cubicle stares wide-eyed at his laptop screen. The screen displays lines of code and a chat interface with text bubble reading 'WE DEMAND CROSSWORD PUZZLES!'. Projected dimly on the wall behind him is a ghostly, bioluminescent image of weird deep-sea creatures looking expectantly from the darkness of the Mariana Trench."