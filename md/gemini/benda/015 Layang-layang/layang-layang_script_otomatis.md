# Algoritma Angin Ribut Dadakan

## Di Mana Kaktus Bertemu Kedirgantaraan Amatir

Budi Wibisono adalah tipe pria yang menganggap interaksi sosial sebagai *runtime error* dalam algoritma kehidupannya. Sebagian besar waktunya dihabiskan di depan layar monitor, bukan karena pekerjaan menuntut (pekerjaannya sebagai *junior data entry specialist* di sebuah perusahaan distributor baut dan mur sebenarnya cukup longgar), melainkan karena ia lebih memilih percakapan hening dengan baris-baris kode Python daripada obrolan basa-basi tentang cuaca dengan manusia sungguhan. Proyek terbarunya, yang ia kerjakan dengan semangat setara penemu obat awet muda, adalah sistem penyiraman kaktus otomatis berbasis Raspberry Pi dan sensor kelembaban tanah seharga kopi susu kekinian. Tujuannya mulia: memastikan koleksi kaktusnya yang terdiri dari tiga pot tidak pernah lagi mengalami dehidrasi traumatis hanya karena Budi lupa jadwal siram mingguan.

Tetangganya, Pak Hartono, adalah antitesis Budi. Pensiunan guru olahraga yang kini mendedikasikan hidupnya pada seni agung penerbangan layang-layang kompetitif. Bukan layang-layang kertas minyak bergambar naga yang biasa Anda lihat di lapangan saat Agustus, oh bukan. Layang-layang Pak Hartono, terutama sang primadona bernama "Si Rajawali Senja", adalah mahakarya serat karbon, nilon ripstop, dan dilengkapi *receiver* mini serta aktuator mikro yang memungkinkannya melakukan manuver presisi tinggi. Pak Hartono sedang dalam persiapan intensif untuk Kejuaraan Layang-Layang Hias Aerodinamis Tingkat Kelurahan Mekar Asri, sebuah ajang yang tingkat keseriusannya hanya bisa disaingi oleh rapat penentuan iuran keamanan RT.

Pada suatu sore yang cerah, ketika angin berhembus dengan kecepatan ideal menurut anemometer digital Pak Hartono (7.2 knot, sedikit condong ke barat daya), Si Rajawali Senja mengangkasa dengan anggun. Pak Hartono, dengan konsentrasi seorang ahli bedah saraf, memegang remot kontrol canggihnya, bersiap melatih manuver "Elang Menukik Menyambar Mangsa Virtual". Tiba-tiba, tanpa peringatan, Si Rajawali Senja berputar tiga kali seperti balerina mabuk sebelum menukik tajam ke arah kebun mawar Bu Laksmi di seberang jalan.

"ASTAGANAGA!" raung Pak Hartono, urat lehernya menegang. "Sabotase! Ini pasti ulah Broto dari RT 05! Dia iri dengan teknologi *gyro-stabilizer* terbaru saya!"

Sementara itu, di rumah sebelah, Budi tersenyum puas. Notifikasi muncul di ponsel pintarnya: `[INFO] Kaktus Sukulen #3 'Opuntia Microdasys' terdeteksi kering. Proses penyiraman otomatis via pompa mini Delta-V3 berhasil dijalankan. Volume: 75ml.` Sensor kelembaban tanahnya bekerja sempurna. Dunia terasa harmonis.

## Teori Konspirasi dan Frekuensi Radio Liar

Insiden kebun mawar Bu Laksmi hanyalah awal dari serangkaian manuver udara yang membingungkan dan semakin liar dari Si Rajawali Senja. Terkadang, saat sedang terbang stabil, layangan itu akan tiba-tiba bergoyang ke kiri dan kanan seolah sedang menari poco-poco. Di lain waktu, ia akan melesat vertikal ke atas, berhenti sejenak, lalu jatuh bebas beberapa meter sebelum kembali normal, membuat jantung Pak Hartono serasa ikut terjun bebas.

Pak Hartono menjadi semakin paranoid. Ia mulai mencurigai semua orang. Pak Broto, tentu saja, tetap menjadi tersangka utama. Namun, daftar itu meluas hingga mencakup: anak-anak iseng yang mungkin memiliki *jammer* sinyal mainan, perusahaan telekomunikasi yang baru memasang menara BTS di ujung kompleks, bahkan tidak menutup kemungkinan adanya campur tangan entitas ekstraterestrial yang tertarik pada desain aerodinamis layangannya. Ia memasang kamera CCTV mini di beberapa sudut atap rumahnya, berharap menangkap basah pelaku sabotase.

"Lihat, Sri," katanya pada istrinya suatu malam sambil meninjau rekaman CCTV yang hanya menampilkan kucing tetangga berjalan santai dan daun mangga berguguran. "Tidak ada apa-apa! Ini pasti gangguan frekuensi radio yang sangat canggih. Mungkin dari satelit mata-mata negara asing?"

Bu Sri hanya menghela napas. "Sudahlah, Pak. Mungkin memang anginnya lagi aneh."

"Angin aneh tidak membuat layangan melakukan manuver *Immelmann Turn* terbalik!" bantah Pak Hartono sengit.

Di tengah kegilaan ini, Budi tetap blažen dalam ketidaktahuannya. Ia justru sedang bersemangat karena berhasil 'mengoptimalkan' script penyiram kaktusnya. Ia menemukan cara mengirim paket data status ke ponselnya menggunakan protokol UDP broadcast yang lebih 'efisien' (baca: lebih mudah di-coding daripada TCP yang butuh *handshake*). Ia merasa seperti pionir teknologi agrikultur skala mikro. Toh, hanya data teks sederhana berisi "Siram Selesai" atau "Tanah Lembab", apa ruginya di-broadcast ke seluruh jaringan lokal? Pikirnya naif. Detail kecil seperti konfigurasi alamat IP broadcast yang secara tidak sengaja mencakup rentang alamat yang lebih luas dari yang seharusnya, atau fakta bahwa *receiver* layangan Pak Hartono kebetulan menggunakan protokol komunikasi nirkabel sederhana yang rentan terhadap interferensi paket data UDP liar, sama sekali tidak terlintas di benaknya. Itu adalah jenis detail teknis membosankan yang otaknya secara otomatis klasifikasikan sebagai 'tidak relevan dengan keberlangsungan hidup kaktus'.

## Pertemuan Dua Dunia yang Tak Terhindarkan

Putus asa mencari jawaban, Pak Hartono memutuskan untuk melakukan pendekatan yang lebih sistematis. Ia mulai mencatat dengan cermat setiap kali Si Rajawali Senja bertingkah aneh: tanggal, jam, menit, bahkan perkiraan durasi manuver gilanya. Setelah seminggu, ia melihat sebuah pola samar. Kejadian-kejadian itu sering terjadi di sore hari, tetapi waktunya tidak konsisten.

Suatu sore, setelah insiden terbaru di mana Si Rajawali Senja nyaris memenggal antena TV parabola rumah Pak RT, Pak Hartono yang frustrasi melihat Budi sedang menyapu halaman. Dengan langkah berat, ia menghampiri pemuda itu.

"Nak Budi," sapa Pak Hartono, mencoba terdengar tenang meski matanya berkedut. "Saya mau tanya. Akhir-akhir ini, apakah Nak Budi pernah mengalami gangguan sinyal aneh? Atau mungkin... melihat sesuatu yang janggal di udara sekitar jam-jam segini?"

Budi, sedikit terkejut karena jarang diajak bicara, menggeleng. "Tidak, Pak. Sepertinya biasa saja. Oh, tapi saya memang sedang menguji coba sistem komunikasi nirkabel baru untuk... eh... proyek pribadi saya. Tapi rasanya tidak akan mengganggu apa-apa, kok. Hanya data kecil."

"Proyek pribadi?" alis Pak Hartono terangkat curiga. "Komunikasi nirkabel macam apa?"

"Untuk tanaman saya, Pak," jawab Budi polos. "Supaya saya tahu kapan harus menyiramnya." Ia bahkan menunjukkan aplikasi sederhana di ponselnya yang menampilkan status kelembaban tiga pot kaktusnya.

Pak Hartono menatap layar ponsel Budi, lalu menatap catatan waktunya yang kusut. Sebuah ide gila mulai terbentuk di benaknya. "Nak Budi, bisa tolong tunjukkan kapan saja sistem... eh... penyiram tanaman otomatis itu bekerja selama seminggu terakhir?"

Dengan enggan, Budi membuka *log file* sederhana di laptopnya. Pak Hartono mendekat, membandingkan waktu-waktu di *log* Budi dengan catatan waktu manuver aneh Si Rajawali Senja miliknya.

Detik-detik berlalu dalam keheningan yang menegangkan. Lalu, wajah Pak Hartono berubah pucat pasi. Waktu-waktu itu... cocok. Sempurna. Setiap kali script Budi mengirim notifikasi "Siram Selesai" via UDP broadcast, beberapa detik kemudian Si Rajawali Senja menggila di udara.

Budi sendiri butuh beberapa saat lebih lama untuk mencerna implikasinya. Kalkulasi cepat tentang alamat IP broadcast yang salah konfigurasi, protokol UDP yang tidak aman, dan kemungkinan interferensi frekuensi rendah berputar di kepalanya. Wajahnya memerah. Oh. Oh, tidak.

## Rekonsiliasi Aerodinamis yang Canggung

Penjelasan Budi yang terbata-bata tentang bagaimana hasratnya untuk menjaga kaktus tetap terhidrasi secara tidak sengaja telah mengubah layangan kesayangan Pak Hartono menjadi penari udara epileptik, diterima dengan campuran antara kemarahan, kebingungan, dan sejumput rasa geli yang tak tertahankan oleh Pak Hartono.

"Jadi... setiap kali kaktusmu haus... Rajawali Senja-ku... menari poco-poco?" tanya Pak Hartono pelan, mencoba memproses absurditas situasi tersebut.

Budi hanya bisa mengangguk pasrah.

Setelah beberapa menit hening yang sangat canggung, di mana satu-satunya suara adalah desiran angin dan detak jantung Budi yang terasa seperti genderang perang, Pak Hartono tiba-tiba tertawa. Bukan tawa mengejek, tapi tawa lega seseorang yang akhirnya menemukan penjelasan, betapapun gilanya, untuk sebuah misteri yang telah menghantuinya.

"Anak muda," kata Pak Hartono sambil menepuk pundak Budi, "Kamu ini... benar-benar unik. Tapi setidaknya saya tahu sekarang bukan Pak Broto atau alien yang mengganggu saya."

Kejuaraan Layang-Layang Tingkat Kelurahan mungkin tidak dimenangkan oleh Si Rajawali Senja tahun itu (Pak Hartono memutuskan untuk memberinya 'istirahat teknis'), tapi sebuah aliansi aneh telah terbentuk. Beberapa minggu kemudian, Budi terlihat di halaman Pak Hartono, bukan untuk menyiram kaktus, tapi untuk mendiskusikan kemungkinan mengintegrasikan sensor angin mini dan *script* Python sederhana untuk membantu Pak Hartono menganalisis pola angin secara *real-time*. Ternyata, algoritma yang awalnya dirancang untuk gurun mini di pot bisa juga menemukan aplikasi tak terduga di angkasa luas halaman belakang. Dan kaktus-kaktus Budi? Mereka tetap terhidrasi, kini dengan protokol komunikasi yang jauh lebih sopan dan tidak mengganggu kedirgantaraan lokal.

---
**Illustration:** "A whimsical scene where a man in a stereotypical suburban dad outfit (Pak Hartono, looking flustered) is struggling to control a high-tech kite that's doing wild acrobatic loops in the sky. Next door, a nerdy young man (Budi) is calmly watering a small cactus with a tiny automated water pump connected to a Raspberry Pi, oblivious to the chaos he's causing. The kite string seems metaphorically tangled with the wires coming from the Raspberry Pi. The overall style should be cartoonish and absurdly humorous."