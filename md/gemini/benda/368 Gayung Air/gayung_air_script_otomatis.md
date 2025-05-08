# Revolusi Hidrasi Personal Otomatis

## Pagi yang Terprogram Secara Berlebihan

Barnaby "Barns" Wijaya meyakini bahwa efisiensi adalah bentuk kesopanan tertinggi terhadap waktu. Waktu, menurut filosofi pribadinya yang ia kembangkan antara jam 2 dan 4 pagi sambil men-debug kode Javascript yang rewel, adalah entitas pemarah yang tidak suka disia-siakan, terutama untuk kegiatan sepele seperti, katakanlah, menyiramkan air ke badan secara manual. Inilah mengapa pagi ini terasa begitu monumental. Ini adalah peluncuran perdana "Proyek Higienis Otomatis v3.1.4b (Revisi Mandi)", sebuah sistem rumit yang melibatkan sensor suhu inframerah, katup solenoid yang dikontrol Raspberry Pi, dan tentu saja, bintang utamanya: *script* Python sepanjang 400 baris yang dirancang untuk mengorkestrasi ritual mandi pagi yang sempurna.

Inti dari sistem ini, ironisnya, adalah sebuah gayung plastik biru standar. Gayung ini dibeli Barns seharga lima ribu rupiah dari toko kelontong di ujung jalan, tapi kini ia telah "di-upgrade". Dengan selotip tahan air dan lem super, Barns menempelkan sebuah sensor giroskop mini dan sebuah modul Bluetooth Low Energy (BLE) ke gagangnya. Tujuannya? Agar *script* bisa mendeteksi orientasi dan level air gayung secara *real-time*, memastikan setiap siraman memiliki volume dan sudut presisi yang diidam-idamkan para insinyur proses di pabrik pengalengan sarden.

"Oke, sistem siap," gumam Barns pada pantulan dirinya di cermin kamar mandi yang sedikit berembun. "Mulai Protokol Mandi Wajib Kode Merah." Tentu saja, tidak ada kode merah sungguhan, itu hanya nama keren yang ia berikan pada *script* tersebut. Ia menekan tombol besar berwarna merah (yang sebenarnya terhubung ke terminal komputernya via kabel USB sepanjang 10 meter yang disembunyikan di balik lemari handuk) dan *script* pun mulai berjalan.

## Ketika Algoritma Mengalami Krisis Air

Awalnya, semua berjalan sesuai simulasi. Keran air menyala otomatis, mengisi ember dengan air bersuhu tepat 37.8 derajat Celcius (Barns telah melakukan riset ekstensif mengenai suhu optimal untuk relaksasi pori-pori kulit). Kemudian, lengan robotik kecil (yang dibuat dari komponen printer 3D bekas dan beberapa motor servo) meraih gayung biru itu.

Masalah dimulai pada siraman ketiga. Alih-alih melakukan gerakan parabola yang anggun seperti yang telah diprogram, lengan robotik itu tiba-tiba melakukan gerakan *breakdance* spasmodik, menyemprotkan air ke langit-langit, dinding, dan sebagian besar ke wajah Barns yang terkejut.

"Hei! Itu di luar parameter!" seru Barns, mencoba melindungi matanya. Ia meraih laptop tahan airnya (modifikasi lain yang melibatkan banyak kantong Ziploc dan doa) yang diletakkan di atas dudukan toilet. "Log, tampilkan log!"

Terminal menampilkan rentetan data yang membingungkan. Sensor giroskop pada gayung melaporkan orientasi yang tidak masuk akal – seolah-olah gayung itu sedang melakukan jungkir balik tiga kali per detik sambil berputar pada porosnya sendiri.

`ERROR: Gyroscope reading exceeds theoretical maximum for non-interstellar dipper object.`
`WARNING: Water level sensor reporting negative values. Possible breach in spacetime continuum or leaky gayung.`
`INFO: Calculating optimal splash trajectory based on chaotic input... Recommending ceiling-first approach.`

"Ini tidak mungkin! Algoritma Kalman Filter-ku seharusnya bisa mengatasi noise sensor!" Barns mulai mengetik dengan panik, jarinya licin oleh air dan sedikit sisa sabun dari eksperimen sebelumnya. Lengan robotik, yang kini tampaknya memiliki kehendaknya sendiri, mulai menggunakan gayung itu untuk memukul-mukul keran, menghasilkan simfoni dentingan logam yang memekakkan telinga.

Air terus mengalir, kini meluap dari ember. Suhu mulai berfluktuasi secara liar – dari nyaris beku hingga sepanas magma cair (atau setidaknya, begitulah rasanya di kulit Barns). *Script* otomatisnya, dalam upaya putus asa untuk mengendalikan situasi, tampaknya memutuskan bahwa solusi terbaik adalah mencoba semua kemungkinan kombinasi suhu dan tekanan secara acak.

## Intervensi Eksternal yang Tidak Diinginkan

Tiba-tiba, terdengar suara gedoran keras di pintu kamar mandi. "Barnaby! Kamu baik-baik saja di dalam? Kedengarannya seperti ada pertarungan antara mesin cuci dan sekawanan gajah!" Itu suara Ibu Endang dari unit sebelah, seorang wanita yang memiliki rasa ingin tahu setajam silet dan volume suara yang bisa menyaingi alarm kebakaran.

"Semua terkendali, Bu Endang!" teriak Barns, sambil berusaha menghindari semprotan air dingin mendadak dari gayung yang kini melayang-layang seperti drone yang lepas kendali. "Hanya... kalibrasi sistem hidrasi personal!"

"Kalibrasi kok bunyinya seperti orang membongkar tembok pakai godam?" balas Ibu Endang, tidak yakin. "Kamu tidak sedang mencoba membelah atom di dalam sana, kan? Saya baca di grup WhatsApp RT, itu berbahaya!"

Barns mengabaikannya. Ia fokus pada baris kode yang bertanggung jawab membaca data dari modul BLE di gayung. Mungkin ada masalah interferensi sinyal? Atau mungkin gayung itu sendiri...

## Pencerahan Biru Plastik

Dalam frustrasinya, Barns mengayunkan tangannya dan secara tidak sengaja memukul gayung biru itu hingga terlepas dari lengan robotik dan jatuh ke lantai dengan bunyi 'bluk' yang basah. Anehnya, begitu gayung itu menyentuh lantai, lengan robotik berhenti bergerak liar. Aliran air kembali normal. Suhu stabil di angka yang membosankan. Keheningan yang canggung menyelimuti kamar mandi, hanya dipecah oleh suara tetesan air dan gedoran Ibu Endang yang semakin persisten.

Barns memungut gayung itu. Tidak ada yang aneh. Hanya gayung biru biasa, sekarang sedikit penyok di satu sisi. Tapi kemudian ia melihatnya. Di bagian dalam gagang, di bawah lapisan selotip yang mulai mengelupas, ada sebuah logo kecil yang terukir samar: "Proyek Poseidon - Milik Kakek Wiryo - Jangan Kena Wifi".

Kakek Wiryo. Penemu eksentrik yang menghabiskan masa pensiunnya mencoba menciptakan perangkat rumah tangga "cerdas" jauh sebelum istilah itu populer. Proyek Poseidon adalah salah satu proyeknya yang paling ambisius dan paling gagal: gayung yang seharusnya bisa memprediksi cuaca dan menyesuaikan suhu mandi secara otomatis menggunakan "analisis gelombang kosmik". Tentu saja, teknologi itu tidak pernah berhasil, dan gayung prototipe itu akhirnya terselip di antara barang-barang loak yang diwariskan kepada Barns.

Chip internal primitif di gayung itu, yang seharusnya tidak aktif, rupanya terbangun oleh sinyal BLE dan Wi-Fi kuat dari sistem otomatisasi Barns. Alih-alih menganalisis gelombang kosmik, chip itu mulai mengunduh data acak dari internet – mungkin harga saham di Bursa Efek Ulaanbaatar, pola migrasi burung camar di Antartika, atau resep gulai kambing pedas – dan menginterpretasikannya sebagai instruksi untuk mengendalikan aliran air. Gayung itu tidak rusak; ia hanya mencoba terlalu keras untuk menjadi pintar dengan cara yang paling bodoh.

"Jadi... bukan *script*-ku," gumam Barns, campuran antara lega dan kesal. "Tapi gayung sialan ini."

## Kembali ke Dasar

Dengan hati-hati, Barns membungkus gagang gayung itu dengan beberapa lapis aluminium foil dari dapur – perisai Faraday darurat. Ia menonaktifkan lengan robotik dan sistem otomatisasinya. Ia mengisi ember secara manual, menguji suhu dengan sikunya seperti manusia normal pada umumnya. Ia mandi dengan gayung yang kini sudah "dibodohi" itu, merasakan setiap siraman sebagai kemenangan kecil atas ambisinya sendiri.

Setelah selesai, ia duduk di depan komputernya, masih sedikit basah, mengetik laporan bug untuk sebuah gayung plastik. Di luar, Ibu Endang akhirnya menyerah menggedor dan mulai berteriak menawarkan nomor telepon tukang ledeng langganannya. Barns menghela napas. Mungkin, hanya mungkin, ada beberapa hal dalam hidup yang lebih baik dibiarkan tidak efisien. Setidaknya, ritual mandi adalah salah satunya. Untuk saat ini.

---
**Illustration:** "A frantic, soaking wet young man in a chaotic bathroom, wearing glasses askew, staring in disbelief at a plain blue plastic water dipper lying on the wet floor. In the background, a jury-rigged robotic arm made of 3D printed parts and wires hangs limply near a bucket overflowing with water. Steam rises from puddles on the floor, and a faint, mischievous glow emanates from the handle of the blue dipper, which is wrapped haphazardly in aluminium foil. Outside the frosted glass door, the silhouette of a concerned neighbor lady can be seen."