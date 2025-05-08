# Langit Memang Penuh Kejutan Algoritmik

## Tentang Sebuah Skrip dan Ambisi yang Tidak Seberapa

Budi Santoso adalah jenis pegawai yang keberadaannya hanya signifikan saat absen, itu pun hanya karena tumpukan kertas di mejanya mulai mengundang perhatian bagian pengendalian hama. Pekerjaannya di Lembaga Pemantauan Iklim Lokal (LPIL)—sebuah institusi yang namanya terdengar jauh lebih penting daripada fungsinya—adalah merangkai kode. Bukan kode nuklir atau algoritma pasar saham, melainkan skrip-skrip kecil yang tugasnya seperti menyuruh mesin fotokopi untuk tidak macet saat jam makan siang, atau dalam kasus hari ini, mengambil data suhu dari sensor di atap gedung setiap lima belas menit sekali.

Tugas ini, seperti kebanyakan tugas Budi, memiliki tingkat urgensi seekor kungkang yang sedang mempertimbangkan untuk menyeberang jalan. Namun, Budi mengerjakannya dengan tingkat konsentrasi yang biasanya ia cadangkan untuk memilih menu makan siang promo. Ia menamai skripnya `updater_data_harian.py`, sebuah nama yang menunjukkan puncak kreativitasnya hari itu. Dengan beberapa ketukan jari yang lebih mirip tarian acak di atas keyboard daripada pemrograman terstruktur, skrip itu selesai. Masalahnya, dalam hiruk-pikuk memilih antara nasi goreng atau mi ayam untuk makan siang nanti, Budi secara keliru mengarahkan output skripnya bukan ke pencatat data suhu, melainkan ke `/dev/ttyACM0`. Perangkat ini, secara kebetulan kosmik yang hanya bisa terjadi di dunia yang dirancang oleh komite, adalah port kontrol untuk teleskop tua di observatorium lantai atas. Budi menekan 'Run', bersendawa pelan aroma kopi pagi, dan menganggap tugasnya selesai. Dunia, atau setidaknya data suhu LPIL, kini otomatis.

## Ketika Optik Tua Belajar Gerakan Baru

Di lantai atas, di bawah kubah yang sedikit bocor saat hujan deras, Dr. Arifin Wibowo sedang menikmati momen tenangnya. Dr. Arifin adalah tipe ilmuwan yang fotonya di buku tahunan universitas mungkin berwarna sepia meskipun dicetak kemarin. Ia mengabdikan hidupnya pada bintang-bintang variabel, objek langit yang kerlipnya berubah-ubah seperti mood remaja. Teleskop besarnya, peninggalan era pra-digital yang entah bagaimana masih berfungsi, adalah sahabat karibnya.

Namun, sore itu, persahabatan mereka diuji. Teleskop itu, yang seharusnya dengan setia melacak bintangpsilon Persei, tiba-tiba berputar dengan keanggunan seekor gajah yang mencoba balet. Ia mengarahkan moncong optiknya ke jendela apartemen Bu Wati di seberang jalan, lalu seolah bosan, melirik tajam ke arah papan reklame raksasa yang mempromosikan mi instan rasa rendang terbaru.

Dr. Arifin mengucek matanya. Mungkin efek kurang tidur, atau sandwich telur basi dari kantin. Tapi teleskop itu melakukannya lagi. Berputar, berhenti, menatap intens pada target-target non-astronomis. Selama beberapa hari berikutnya, teleskop itu mengembangkan repertoar gerakan yang semakin aneh. Kadang ia tampak mengangguk setuju pada barisan jemuran di atap gedung sebelah, kadang menunduk seolah memberi hormat pada kucing liar yang melintas di halaman. Ibu Retno, petugas kebersihan yang bekerja lembur, melaporkan dengan suara gemetar bahwa ia melihat teleskop itu "menari pelan di bawah sinar bulan" saat ia mengepel lantai koridor. Dr. Arifin mulai curiga. Bukan pada Ibu Retno, tapi pada kewarasan teleskopnya, atau mungkin kewarasannya sendiri. Ia mulai mencatat "anomali perilaku teleskopik" ini dalam jurnalnya, di antara data magnitudo bintang dan catatan pengingat untuk membeli obat kumur.

## Anomali Angka yang Lebih Mirip Kode Pos

Sementara itu, di lantai bawah, sistem pencatatan suhu LPIL mulai menghasilkan data yang, katakanlah, unik. Alih-alih angka seperti "28.5°C" atau "31.2°C", log harian kini berisi baris-baris seperti:

```
14:15:02 - Suhu: Azimuth 112.4, Elevasi 45.1
14:30:01 - Suhu: Bergerak ke Koordinat Jendela Bu Wati
14:45:03 - Suhu: Fokus pada Promo Mi Instan Terbaru
15:00:00 - Suhu: Sedang Mengamati Kucing Oranye
```

Kepala bagian Budi, Pak Hardiman—seorang pria yang menganggap grafik batang adalah puncak seni visual—menatap laporan ini dengan kerutan di dahi yang lebih dalam dari Palung Mariana. "Budi," panggilnya suatu pagi, suaranya datar seperti permukaan meja kerjanya. "Sensor suhu kita tampaknya sedang mengalami krisis identitas. Sejak kapan suhu diukur dalam satuan 'Azimuth' atau, lebih mengkhawatirkan lagi, 'Promo Mi Instan'?"

Budi, yang sedang asyik mengoptimalkan algoritma untuk menebak kapan tukang siomay lewat, hanya mengangkat bahu. "Mungkin update firmware baru, Pak? Atau... fluktuasi medan magnetik?" ia menawarkan penjelasan yang ia dengar dari film fiksi ilmiah murahan semalam. Pak Hardiman tidak terkesan.

## Tabrakan Tak Terhindarkan Antara Bit dan Bintang

Keluhan Dr. Arifin tentang teleskopnya yang eksentrik akhirnya sampai ke telinga manajemen gedung, sebuah entitas birokrasi yang bergerak dengan kecepatan glasial. Secara bersamaan, keluhan Pak Hardiman tentang data suhu yang puitis juga mendarat di meja yang sama. Setelah rapat selama tiga jam yang sebagian besar dihabiskan untuk membahas kualitas kopi instan di pantry, manajemen mencapai kesimpulan brilian: mungkin ada hubungan antara dua masalah ini.

Maka, Budi dipanggil. "Budi," kata manajer personalia, seorang wanita yang senyumnya tampak diprogram, "ada sedikit masalah dengan... uh... *throughput* data di lantai atas. Tolong cek sistem sensor suhu yang terhubung ke sana."

Dengan enggan, Budi naik ke lantai atas, membawa laptopnya yang stikernya lebih banyak dari kode yang pernah ia tulis. Ia bertemu Dr. Arifin di depan teleskop yang saat itu sedang menatap tajam pada pot tanaman layu di sudut ruangan.

"Ah, anak muda dari bagian IT ya?" sapa Dr. Arifin, matanya lelah. "Teleskop saya ini... agak... ekspresif belakangan ini."

"Saya dari bagian data cuaca, Pak," koreksi Budi. "Katanya sensor suhu di sini agak aneh?"

Dr. Arifin menatapnya bingung. "Sensor suhu? Satu-satunya sensor di sini adalah detektor foton di ujung teleskop ini, dan saya jamin ia tidak sedang mengukur suhu pot tanaman."

## Penyingkapan Melalui Kesalahan Pengetikan

Budi membuka laptopnya, duduk di kursi kayu reyot yang berderit seperti sedang mengeluhkan masa lalunya. Ia membuka skrip `updater_data_harian.py`. Dr. Arifin mengintip dari balik bahunya, mencoba memahami simbol-simbol aneh di layar.

"Nah, ini dia skripnya, Pak," kata Budi dengan bangga kasual. "Setiap lima belas menit, dia kirim perintah baca ke perangkat di... oh."

Jari Budi berhenti di atas baris `device_path = '/dev/ttyACM0'`.

"Seharusnya ini `/dev/temp_sensor_roof`," gumam Budi, lebih pada dirinya sendiri. Ia menunjuk ke baris itu. "Lihat, Pak? Salah ketik sedikit."

Dr. Arifin membeku. Matanya melebar perlahan, seperti nebula yang baru terbentuk. Kesadaran menerpanya dengan kekuatan supernnova kecil di otaknya. Semua gerakan aneh. Semua tatapan ke objek non-astronomis. Semua "tarian di bawah sinar bulan". Itu bukan kerasukan. Itu bukan medan magnetik. Itu adalah skrip polling suhu sederhana yang salah alamat. Setiap kali skrip Budi mencoba 'membaca suhu', ia secara tidak sengaja mengirimkan serangkaian koordinat atau perintah gerak ke teleskop. Koordinat yang, karena format data yang berbeda, diterjemahkan oleh kontroler teleskop sebagai perintah untuk menunjuk ke arah yang benar-benar acak, seperti jendela Bu Wati atau billboard mi instan.

"Jadi..." Dr. Arifin memulai, suaranya serak. "Selama ini... teleskop saya... menari... karena... data suhu?"

Budi mengangguk polos. "Sepertinya begitu, Pak. Maaf ya." Ia dengan cepat mengoreksi path di skripnya dan menyimpannya. "Nah, sudah benar sekarang."

Hening sejenak. Teleskop itu berhenti menatap pot tanaman dan perlahan mengarahkan dirinya kembali ke langit, ke posisi standarnya yang membosankan. Dr. Arifin menatap Budi, lalu ke teleskopnya yang kini diam, lalu kembali ke Budi. Ekspresinya adalah campuran kompleks antara kelegaan absolut dan keinginan samar untuk menggunakan Budi sebagai pemberat kertas raksasa. Akhirnya, ia hanya menghela napas panjang. "Mau... kopi?" tawarnya, menunjuk ke teko berisi cairan hitam pekat yang mungkin sudah ada di sana sejak Komet Halley terakhir terlihat.

Budi, tentu saja, menerima tawaran itu. Sementara teleskop kembali pada tugasnya mengamati bintang variabel yang jauh dan tidak menarik, Budi dan Dr. Arifin duduk dalam keheningan canggung, menyeruput kopi dingin, merenungkan betapa tipisnya batas antara otomatisasi brilian dan kekacauan kosmik skala kecil yang disebabkan oleh kesalahan pengetikan sederhana. Budi kemudian dipindahkan tugasnya ke bagian pengarsipan digital, sebuah pekerjaan yang dianggap cukup aman dari potensi menyebabkan insiden antar-departemen yang melibatkan peralatan optik presisi. Langit malam kembali tenang, mungkin sedikit terlalu tenang bagi Dr. Arifin sekarang.

---
**Illustration:** "A bewildered old astronomer in a dusty observatory stares wide-eyed at a large, antique telescope which is stubbornly pointing directly at a brightly lit billboard advertising 'Mie Rasa Rendang Nikmat!' across the city skyline, while a clueless young programmer in a cheap batik shirt nearby proudly points at a laptop screen displaying confusing lines of Python code amidst a clutter of instant noodle cups."