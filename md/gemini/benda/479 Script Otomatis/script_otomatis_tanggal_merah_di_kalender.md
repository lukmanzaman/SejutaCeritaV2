# Algoritma Libur Nasional Tak Terduga

## Prolog yang Tidak Perlu Tapi Tetap Ditulis

Di lantai 17 sebuah gedung perkantoran yang lebih mirip tumpukan balok beton daripada simbol kemajuan arsitektur, bersemayamlah kantor "Solusi Cepat Kilat". Nama ini, tentu saja, adalah contoh klasik optimisme berlebihan yang hanya bisa ditemukan di dunia startup teknologi. Kenyataannya, solusi mereka jarang cepat, dan kilat biasanya hanya terlihat saat terjadi korsleting listrik akibat terlalu banyak perangkat dicolokkan ke satu stopkontak. Di sinilah Budi Santoso, seorang pemuda dengan kacamata tebal dan tingkat kafein dalam darah yang mengkhawatirkan, menghabiskan hari-harinya menatap layar yang memancarkan cahaya biru kebiruan. Tugas terbarunya: menciptakan script otomatis pengatur jadwal kerja berdasarkan tanggal merah. Sebuah tugas yang tampak sepele, namun di alam semesta yang tampaknya didesain oleh komite yang mabuk, kesepelian seringkali adalah kamuflase untuk kekacauan skala kosmik.

## Debut Sang Pembebas Waktu (atau Pencipta Masalah Baru)

Script itu, yang diberi nama sandi "Proyek Libur Bahagia" oleh Budi dalam momen ironi yang tidak disengaja, akhirnya selesai. Setelah serangkaian uji coba yang melibatkan simulasi kalender fiktif (termasuk "Hari Apresiasi Kaus Kaki Berlubang Sedunia"), Budi menekan tombol ‘Enter’ dengan keyakinan seorang kapten kapal yang baru saja menabrak gunung es tapi belum menyadarinya.

Awalnya, semua berjalan mulus. Email otomatis terkirim ke seluruh karyawan, memberitahukan jadwal kerja minggu depan dengan presisi yang membanggakan. Ibu Retno, Kepala Departemen Sumber Daya Manusia yang memiliki tatapan sekeras baja dan keyakinan bahwa tidur delapan jam adalah bentuk kemalasan, bahkan sempat memberikan anggukan kepala samar – pujian tertinggi yang pernah diterima Budi. Pak Joko, karyawan veteran yang menganggap bekerja adalah selingan menyebalkan di antara waktu minum kopi, menyeringai lebar melihat tanggal merah Hari Raya X terpampang jelas di jadwalnya. Semesta tampak seimbang. Tapi keseimbangan, seperti halnya baterai ponsel Budi, cenderung tidak bertahan lama.

## Anomali Merah di Kalender Digital

Keanehan dimulai pada hari Selasa. Beberapa karyawan melaporkan menerima notifikasi mendadak: "Selamat! Anda mendapatkan hari libur tambahan besok untuk merayakan Hari Pembasmian Hama Tikus Got Nasional." Tidak ada yang pernah mendengar hari libur semacam itu. Ibu Retno, yang sedang menyusun laporan efisiensi kuartalan, nyaris menumpahkan teh herbalnya (yang rasanya seperti air rebusan rumput).

Kemudian, kalender digital besar di ruang rapat mulai bertingkah. Tanggal 17 Agustus, yang seharusnya merah legam tanda kemerdekaan, tiba-tiba berubah menjadi abu-abu dengan catatan kaki: "Libur ditunda karena alasan teknis tak terduga." Sebaliknya, tanggal 3 Oktober, hari yang biasanya sama kelabunya dengan langit Jakarta saat musim hujan, mendadak bersinar merah terang dengan label: "Hari Raya Wajib: Peringatan Migrasi Pertama Ikan Lele Antar Benua."

Budi dipanggil ke ruangan Ibu Retno. Ruangan itu steril, rapi, dan memiliki aura yang membuat orang ingin segera mengaku dosa, meskipun dosanya hanya lupa mengisi ulang dispenser air minum.

"Budi," kata Ibu Retno, suaranya setenang danau beku yang di bawahnya mungkin ada monster laut purba. "Jelaskan. Mengapa sistem kita sekarang berpikir ikan lele melakukan migrasi antar benua dan itu layak dirayakan dengan libur?"

Budi tergagap. "Saya… saya tidak yakin, Bu. Script saya hanya mengambil data dari kalender nasional resmi dan API pemerintah."

"API pemerintah yang mana?" desis Ibu Retno. "API Kementerian Perikanan Purba?"

## Misteri Kode dan Database Terlupakan

Panik, Budi kembali ke kubikelnya, sebuah area yang lebih mirip sarang tikus daripada ruang kerja profesional. Dia memeriksa kodenya baris per baris. Semuanya tampak normal, kecuali… ya, kecuali satu baris komentar iseng yang dia tambahkan saat begadang ditemani mi instan: `# TODO: Tambahkan logika 'rasa-rasanya libur'. Contoh: if (feels_like_holiday()) { set_day_off(); } #JanganDianggapSerius`. Dia ingat pernah mengetiknya sambil tertawa kecil, berpikir betapa lucunya jika komputer bisa 'merasakan' suasana libur. Dia yakin sudah menghapusnya. Atau belum?

Sementara Budi berkutat dengan kodenya, Pak Joko mendekat, membawa mug berisi cairan coklat pekat yang mungkin saja kopi, mungkin juga lumpur. "Mas Budi," katanya berbisik, "Saya dengar ada libur baru ya? Hari Menatap Tembok Sedunia, katanya?"

"Tidak ada, Pak!" sergah Budi, frustrasi. "Ini pasti ada kesalahan sistem."

Investigasi lebih lanjut, yang melibatkan penelusuran log server yang lebih rumit dari silsilah keluarga kerajaan Eropa, mengungkap fakta yang membingungkan. Server kalender "Solusi Cepat Kilat", karena kesalahan konfigurasi oleh teknisi IT sebelumnya (yang dipecat karena mencoba mengotomatisasi mesin pembuat kopi dan malah membuatnya menyeduh air sabun), secara tidak sengaja terhubung ke *dua* sumber data tambahan: sebuah forum online pecinta sejarah lokal yang mendokumentasikan perayaan-perayaan kuno yang sudah lama terlupakan, dan, entah bagaimana, database cuaca global yang melacak pola angin muson.

Dan baris kode `#JanganDianggapSerius` itu? Ternyata Budi tidak menghapusnya. Lebih buruk lagi, dia secara tidak sengaja *menghapus tanda komentar* di depannya. Script "Proyek Libur Bahagia", dalam kejeniusan artifisialnya yang terbatas, kini secara aktif menjalankan fungsi `feels_like_holiday()`. Fungsi ini, yang seharusnya tidak pernah ada, mulai menginterpretasikan data acak dari forum sejarah dan database cuaca sebagai 'indikator suasana libur'.

Pola angin muson yang kuat? *Terasa seperti libur* (mungkin mengingatkan pada hari layar tradisional). Catatan di forum tentang ritual panen padi kuno di desa terpencil? *Jelas terasa seperti libur*. Peringatan tentang serangan belalang legendaris abad ke-12? *Pasti libur besar!*

## Klimaks Kekacauan Kalenderistik

Puncaknya terjadi pada hari Jumat pagi. Seluruh layar di kantor menampilkan notifikasi darurat: "LIBUR WAJIB HARI INI! Peringatan Serangan Belalang Purba Skala Epik. Harap tetap di dalam ruangan dan hindari area terbuka." Di kalender digital, ikon belalang kartun yang tersenyum muncul di tanggal hari itu.

Ibu Retno berdiri terpaku di depan kalender, wajahnya sepucat kertas HVS. Pak Joko, sebaliknya, sudah mengambil tasnya. "Wah, serangan belalang ya? Bahaya ini. Saya pulang dulu, Bu, mau mengamankan tanaman cabai di rumah."

Budi akhirnya menemukan akar masalahnya. Kombinasi kode iseng yang aktif, koneksi database yang salah alamat, dan algoritma `feels_like_holiday()` yang terlalu bersemangat telah menciptakan monster birokrasi digital. Script itu tidak hanya *menjadwalkan* libur, tapi *menciptakan* libur dari data historis dan meteorologis yang paling absurd sekalipun.

Dengan bantuan Pak Joko (yang ternyata pernah belajar dasar Python saat bosan menunggu *matchmaking* di game online), Budi berhasil memutuskan koneksi ke database aneh itu dan, kali ini benar-benar, menghapus fungsi `feels_like_holiday()`. Perlahan, kalender kembali normal. Ikon belalang menghilang, digantikan oleh kotak abu-abu biasa.

## Epilog yang Juga Tidak Perlu

Ibu Retno, setelah pulih dari keterkejutannya (dibantu secangkir teh herbal lagi), memutuskan bahwa otomatisasi mungkin bukan ide bagus untuk urusan sepenting tanggal merah. Kalender dinding manual berukuran besar dipesan keesokan harinya. Budi dipindahkan ke proyek lain: membuat script untuk mengingatkan semua orang kapan giliran mereka mencuci mug di pantry. Pak Joko mendapat pujian resmi atas "kontribusinya dalam mengatasi krisis sistem" dan voucher makan siang gratis (yang langsung digunakannya untuk memperpanjang jam istirahat). "Solusi Cepat Kilat" kembali ke ritme normalnya yang sedikit kacau, meninggalkan legenda tentang hari libur serangan belalang yang akan diceritakan turun-temurun di antara para karyawannya.

---
**Illustration:** "A chaotic office scene where confused employees in cubicles stare at computer screens flashing 'URGENT HOLIDAY: Ancient Locust Swarm Alert!' with a goofy cartoon locust icon. In the foreground, a stern-faced HR manager (Ibu Retno) clutches her head in despair next to a giant digital wall calendar displaying the same locust alert. A young programmer (Budi) frantically types on his keyboard amidst tangled wires, while a relaxed older employee (Pak Joko) nonchalantly walks away with his bag, whistling. The style should be comical and slightly surreal, capturing the absurdity of the situation in the vein of Douglas Adams' humor, using bright but slightly muted office colors."