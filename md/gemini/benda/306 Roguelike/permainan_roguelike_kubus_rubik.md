# Algoritma Kekacauan Warna Warni

## Prolog: Di Mana Bug Bertemu Kubus

Barnaby Wiguna menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penampakan donat gratis di ruang istirahat kantor (sebuah konsep yang kini terasa asing baginya sebagai seorang *freelancer* yang ruang istirahatnya adalah sofa yang sama tempat ia tidur siang). Di layar, sebuah piksel berbentuk manusia kecil baru saja menemui ajalnya secara finansial untuk kelima belas kalinya pagi itu dalam mahakarya terbarunya: "Lorong Tak Berujung Keuangan Pribadi". Sebuah game *roguelike* yang dirancang untuk mensimulasikan keputusasaan eksist... ehm, maksudnya, tantangan menarik dalam mengelola anggaran sebagai pekerja lepas.

Masalahnya, game itu tidak terasa seperti tantangan menarik. Rasanya lebih seperti terjebak dalam putaran tanpa akhir memilah kaus kaki yang warnanya mirip tapi tidak sama persis di bawah cahaya lampu yang redup. Setiap kali pemain "mati" – biasanya karena tagihan tak terduga atau klien yang tiba-tiba memutuskan pembayaran adalah konsep opsional – levelnya akan diacak ulang. Secara teori, ini seharusnya menciptakan pengalaman baru yang segar. Secara praktik, rasanya seperti algoritma pengacakan levelnya punya dendam pribadi terhadap Barnaby. Pola jebakan utang, peluang kerja sampingan yang ternyata penipuan, dan harga kopi yang naik turun secara acak terasa... familier. Terlalu familier.

"Ini tidak benar," gumam Barnaby pada dirinya sendiri, atau mungkin pada tumpukan gelas kopi kotor di mejanya yang tampaknya mengangguk setuju. "Algoritma *pseudorandom* ini terasa lebih *pseudo* daripada *random*. Rasanya seperti..." Matanya menyapu ruangan yang lebih mirip zona bencana logistik daripada tempat tinggal manusia, dan berhenti pada sebuah objek berwarna-warni yang teronggok di sudut meja: Kubus Rubik 3x3 miliknya. Kubus terkutuk itu.

## Bab Satu: Permutasi Paralel yang Meresahkan

Kubus itu bukan sembarang kubus. Itu adalah Monumen Kegagalan Pribadi Barnaby. Sudah setahun lebih ia mencoba menyelesaikannya, mengikuti tutorial online, membaca diagram, bahkan mencoba meditasi transendental sambil memegangnya (yang hanya menghasilkan tidur siang yang sangat nyenyak dengan pola kotak-kotak di pipinya). Setiap kali ia merasa hampir berhasil, satu putaran salah akan mengembalikan semuanya ke kekacauan primordial berwarna. Pola kekacauan yang... tunggu sebentar.

Barnaby mengambil kubus itu. Sisi putihnya tampak berantakan, beberapa kotak kuning menyelinap masuk seperti mata-mata canggung. Sisi merahnya memiliki bercak oranye yang mengejek. Persis seperti konfigurasi keuangan karakter gamenya sebelum tagihan kartu kredit virtual menghantamnya. Dengan jari gemetar karena terlalu banyak kafein dan kurang tidur, Barnaby memutar satu baris. Klik.

Di layar, karakter gamenya tiba-tiba menemukan dompet berisi uang receh di jalan virtual. Tidak banyak, tapi cukup untuk membayar sewa minggu itu.

"Tidak mungkin," bisik Barnaby. Ia memutar baris lain. Klik.

Klien virtual dalam gamenya mengirim email: "Proyek dibatalkan. Kami memutuskan untuk menggunakan AI saja. Semoga berhasil!" Karakter Barnaby kembali bangkrut.

Barnaby menatap kubus di tangannya, lalu ke layar, lalu kembali ke kubus. Otaknya, yang sudah lelah mencoba memahami perbedaan antara `float` dan `double` dalam konteks anggaran virtual, mulai merasakan sensasi seperti baru saja mencoba jongkok sambil memikirkan makna kehidupan. Apakah mungkin algoritma generator level acaknya entah bagaimana, secara kosmik dan tidak masuk akal, terhubung dengan posisi kotak-kotak plastik sialan ini?

Tentu saja tidak. Itu konyol. Pasti hanya kebetulan. Atau halusinasi akibat kurang tidur. Atau mungkin sisa pizza semalam sudah melewati tanggal kedaluwarsanya lebih jauh dari yang ia kira.

Namun, sebagai seorang ilmuwan (atau setidaknya, seseorang yang pernah mengambil satu mata kuliah fisika di universitas sebelum beralih ke ilmu komputer karena lebih sedikit melibatkan perhitungan manual), Barnaby tahu bahwa hipotesis perlu diuji. Dengan tekad baru yang terasa mencurigakan seperti keputusasaan, ia mulai memutar kubus itu lagi.

Memutar sisi biru? Tiba-tiba muncul penawaran pekerjaan freelance di gamenya, tapi bayarannya dalam bentuk "eksposur" dan "pengalaman berharga". Klasik.
Memutar sisi hijau? Karakter gamenya memenangkan lotre kecil, cukup untuk membeli secangkir kopi virtual premium. Tapi kemudian ia terpeleset kulit pisang virtual dan harus menggunakan uangnya untuk biaya rumah sakit virtual.
Memutar sisi kuning? Apartemen virtual karakternya tiba-tiba mengalami serangan rayap digital yang memakan semua aset kayunya. Yang entah bagaimana termasuk uang kertasnya.

Ini bukan kebetulan. Ini adalah... sesuatu yang lain. Sesuatu yang melibatkan hukum probabilitas yang membengkok, logika pemrograman yang terdistorsi, dan kemungkinan besar, kualitas udara yang buruk di apartemennya.

## Bab Dua: Ketika Kode Bertemu Karma Kubik

Barnaby menggali lebih dalam ke dalam kode sumber *engine* game yang ia gunakan. Itu adalah *engine open-source* yang ia dapatkan dari forum pemrograman yang reputasinya agak meragukan, tempat para anggotanya lebih sering berdebat tentang jenis keyboard mekanik terbaik daripada tentang integritas kode. Ia menemukan bagian komentar yang ditinggalkan oleh programmer asli, seorang sosok misterius yang hanya dikenal sebagai "Algorithmic Alchemist".

```
// PERINGATAN KERAS: Fungsi GenerateLevelChaos() JANGAN PERNAH dijalankan 
// bersamaan dengan pemrosesan input dari artefak polikromatik permutatif
// (terutama model 3x3 standar). Efek samping deterministik non-lokal
// dapat terjadi. Saya serius. Jangan salahkan saya jika kucing Anda
// tiba-tiba mulai berbicara bahasa Swahili atau jika tagihan internet Anda 
// mulai mengikuti siklus bulan. Anda sudah diperingatkan.
// P.S. Jika Anda membaca ini, kemungkinan besar sudah terlambat. Semoga berhasil.
```

"Artefak polikromatik permutatif?" Barnaby membaca ulang. Matanya melirik ke Kubus Rubik di tangannya. "Oh, tidak."

Jadi, bukan gamenya yang meniru kubus. Bukan juga hidupnya yang secara ajaib terikat pada kubus (meskipun gagasan itu punya daya tarik puitis yang menyedihkan). Tapi *engine* gamenya, ketika berjalan, entah bagaimana berinteraksi dengan... Kubus Rubik? Di dunia nyata? Melalui semacam koneksi kuantum aneh yang hanya bisa dipahami oleh programmer eksentrik dan mungkin beberapa jenis jamur tertentu?

Ini menjelaskan banyak hal. Atau mungkin tidak menjelaskan apa-apa sama sekali, hanya menambahkan lapisan absurditas baru pada situasi yang sudah cukup absurd. Barnaby merasa seperti karakter dalam salah satu novel fiksi ilmiah yang terlalu banyak dibacanya, kecuali alih-alih pesawat luar angkasa dan alien, ia berurusan dengan bug perangkat lunak dan mainan plastik berwarna. Skalanya mungkin lebih kecil, tapi tingkat kebingungannya setidaknya setara.

## Epilog: Solusi Tak Terduga dan Efek Samping Rotasi

Keputusasaan adalah motivator yang kuat. Lebih kuat dari kafein, lebih kuat dari tenggat waktu klien, bahkan mungkin lebih kuat dari keinginan untuk akhirnya menyelesaikan satu putaran Kubus Rubik. Barnaby menatap kubus itu, lalu ke layar komputernya yang menampilkan karakter gamenya sekali lagi di ambang kehancuran finansial.

"Cukup sudah!" serunya pada alam semesta, atau setidaknya pada dinding apartemennya yang memerlukan pengecatan ulang.

Dengan gerakan dramatis yang mungkin akan terlihat bagus dalam gerakan lambat dengan musik latar yang epik, Barnaby mengangkat Kubus Rubik itu tinggi-tinggi dan melemparkannya sekuat tenaga ke dinding di seberang ruangan.

Alih-alih pecah berkeping-keping seperti yang diharapkan (dan diam-diam diharapkan) Barnaby, kubus itu terpental dari dinding dengan bunyi *'plink'* yang anehnya tidak memuaskan. Ia berputar di udara sejenak, warna-warnanya berputar kabur, lalu mendarat kembali di meja dengan bunyi *'klak'* yang lembut.

Sempurna. Setiap sisi kini memiliki satu warna solid. Kubus itu telah menyelesaikan dirinya sendiri.

Barnaby menatapnya dengan mulut ternganga. Di layar komputernya, sesuatu yang sama ajaibnya terjadi. Kode kesalahan menghilang. Karakter gamenya tiba-tiba menerima warisan tak terduga dari paman jauh virtual yang tidak pernah disebutkan sebelumnya. Semua bug lenyap. Gamenya berjalan mulus.

Sebuah notifikasi email muncul. Kliennya yang tadi membatalkan proyek kini mengirim pesan baru: "Lupakan AI! Kami sadar kami membutuhkan sentuhan manusia Anda. Anggaran dua kali lipat, tenggat waktu fleksibel!"

Barnaby berjalan ke dapur, merasa sedikit pusing. Ia membuka kulkas. Brokoli beku yang kemarin memenuhi setiap sudut kini hilang, digantikan oleh tumpukan kotak pizza hangat yang tampak menggiurkan.

Semuanya sempurna. Terlalu sempurna.

Lalu ia merasakannya. Sensasi samar seperti berada di atas komidi putar yang bergerak sangat lambat. Ia melihat ke luar jendela. Gedung-gedung di seberang jalan tampak sedikit miring. Tidak, bukan gedung-gedungnya. Apartemennya. Seluruh apartemennya kini berputar perlahan, sangat perlahan, searah jarum jam.

Dan yang lebih aneh lagi, ia merasakan dorongan yang tiba-tiba dan tak dapat dijelaskan untuk pergi ke toko mainan terdekat dan membeli Kubus Rubik 4x4. Mungkin yang 5x5 juga, untuk jaga-jaga.

---
**Illustration:** "A wide-angle, slightly distorted view of a messy programmer's apartment room slowly rotating clockwise. In the center, Barnaby Wiguna stares in bewildered horror at a perfectly solved Rubik's Cube levitating and glowing faintly above his cluttered desk, while pizza boxes mysteriously fill his open refrigerator in the background. The style is cartoonish and absurd, capturing a sense of mundane chaos meeting impossible physics."