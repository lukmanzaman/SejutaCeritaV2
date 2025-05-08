# Kode Sumber Kesalahan Tafsir

## Bab Nol: Deklarasi Keputusasaan

Baskoro Wibisono menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi penemuan kecoak di mangkuk sereal paginya. Di layar, berkedip-kedip kursor jahat di akhir kalimat yang terasa sama pendeknya dengan kesabarannya: "Dia pergi." Titik. Selesai. Empat kata yang mewakili puncak karyanya selama tiga minggu terakhir.

Baskoro adalah seorang penulis cerita pendek, atau setidaknya, itulah yang tertulis di kartu namanya yang ia cetak sendiri dengan kualitas tinta yang meragukan. Masalahnya, cerita Baskoro cenderung... ringkas. Sangat ringkas. Editor terakhirnya, seorang wanita dengan kesabaran setipis kertas tisu basah, menyarankan agar ia mungkin lebih cocok menulis slogan iklan atau, mungkin, epitaf.

"Ini bukan minimalisme, B," kata editornya melalui telepon, suaranya terdengar seperti amplas menggosok kayu jati. "Ini kemalasan naratif yang disamarkan sebagai seni."

Frustrasi, Baskoro membanting keyboard-nya – sebuah tindakan yang lebih dramatis dalam imajinasinya daripada kenyataan, karena keyboard murahnya hanya mengeluarkan bunyi 'plek' yang menyedihkan. Dia butuh solusi. Dia butuh sesuatu untuk memaksanya keluar dari rawa ringkasnya ini. Dan saat itulah, di kedalaman forum internet yang didedikasikan untuk "Solusi Aneh untuk Masalah Biasa", dia menemukannya: NarratiScript.

Sebuah bahasa pemrograman yang diciptakan khusus untuk menulis cerita pendek. Idenya terdengar sangat absurd sehingga mungkin saja berhasil. Deskripsinya menjanjikan "algoritma naratif yang elegan", "struktur plot yang dioptimalkan secara komputasional", dan "variabel emosi yang dapat disetel". Kedengarannya seperti sesuatu yang dirancang oleh insinyur perangkat lunak yang baru saja membaca satu buku filsafat terlalu banyak. Sempurna.

Penciptanya adalah seorang akademisi semi-pensiunan bernama Dr. Zulfikar Pangkas, yang profil daringnya menampilkan foto buram seorang pria dengan rambut menyerupai sarang burung gereja setelah diterpa badai dan kacamata yang bertengger miring di hidungnya. Kontak emailnya adalah dr.zul.pangkas@mesinlogika.akademis.takjelas. Setelah bertukar beberapa email yang membingungkan – di mana Dr. Zulfikar lebih tertarik membahas perbedaan antara while loop dan for loop dalam konteks penyesalan karakter daripada plot sebenarnya – Baskoro mendapatkan akses beta ke NarratiScript v0.7b (Alpha Kandang Kelinci).

"Ingat, Tuan Wibisono," tulis Dr. Zulfikar dalam email terakhirnya, "NarratiScript tidak mentolerir ambiguitas semantik. Presisi adalah kunci. Kesalahan sintaksis sekecil apa pun dapat menghasilkan... hasil naratif yang tidak terduga. Anggap saja itu bagian dari proses kreatif komputasional."

Baskoro menatap layar kosong tempat NarratiScript IDE (Integrated Development Environment, atau seperti yang disebut Dr. Zulfikar, 'Inkarnasi Dramaturgi Elektronik') berkedip. Rasanya seperti menatap jurang digital yang siap menelan jiwanya. Di sudut ruangan, Klompen, hamster peliharaannya yang dinamai berdasarkan alas kaki kayu Belanda karena alasan yang kini terlupakan, berputar tanpa henti di rodanya, menghasilkan derit ritmis yang membuat saraf Baskoro semakin tegang.

"Baiklah, Klompen," gumam Baskoro pada hamster itu, yang mengabaikannya sepenuhnya. "Mari kita coba membuat sesuatu yang lebih panjang dari daftar belanjaan."

Dia mulai mengetik perintah pertama, sesuai dengan tutorial 'Memulai dengan NarratiScript dalam 72 Langkah Mudah (Perkiraan)':

MULAI_CERITA Judul = "Perjalanan Tak Terduga Menuju Toko Kelontong";  
DEKLARASI_KARAKTER Nama = "Agus Salim", Profesi = "Akuntan Gelisah", Ciri = ["Rambut Tipis", "Kumis Melintang Tak Rapi", "Alergi Debu Kertas"];

Sejauh ini, cukup mudah. Terlalu mudah. Baskoro merasa curiga. Pengalaman mengajarkan bahwa setiap kali sesuatu tampak mudah, biasanya ada jebakan berupa formulir birokrasi tak berujung atau persyaratan tersembunyi yang melibatkan pengorbanan kambing perawan di bawah bulan purnama.

## Fungsi Tanpa Pengembalian Rasa

Beberapa jam kemudian, apartemen Baskoro dipenuhi aroma kopi basi dan keputusasaan yang mengental. Layar komputernya kini menampilkan serangkaian perintah NarratiScript yang semakin kompleks dan pesan kesalahan yang semakin membingungkan.

// Adegan 1: Pagi yang Biasa Saja (Semoga)  
LOKASI.Set("Dapur Sempit Apartemen Agus");  
WAKTU.Set("Pagi, Sekitar Pukul 06:17 WIB");  
ATMOSFER.Tambahkan(["Bau Roti Gosong Samar", "Cahaya Matahari Pucat", "Keheningan Canggung"]);

KARAKTER.Posisikan("Agus Salim", Koordinat(3, 5, "Menghadap Jendela"));  
KARAKTER.LakukanTindakan("Agus Salim", "Menatap Nanar Kulkas Kosong");

// Memulai konflik internal awal  
STATUS.Karakter("Agus Salim").SetEmosi("KecemasanRingan", Level = 0.7);  
STATUS.Karakter("Agus Salim").SetMotivasi("Keinginan Akut Akan Kopi Instan");

// Kesalahan sintaksis di baris 15: 'KecemasanRingan' bukan merupakan tipe data Emosi yang valid.  
// Saran: Gunakan 'EMOSI.Primer.Cemas' atau 'EMOSI.Sekunder.Gelisah.Spesifik.Kafein'.

"Argh!" Baskoro mengacak-acak rambutnya sendiri, meniru gaya Dr. Zulfikar tanpa sadar. "Kenapa emosi harus punya tipe data primer dan sekunder? Apa bedanya Cemas dengan Gelisah Spesifik Kafein?"

Dia mencoba mengganti baris itu:  
STATUS.Karakter("Agus Salim").SetEmosi("EMOSI.Primer.Cemas", Level = 0.7);

// Kesalahan kompilasi: Level emosi primer tidak boleh melebihi 0.65 tanpa deklarasi Pemicu Eksternal.  
// Apakah Anda ingin menambahkan Pemicu.Eksternal.Acak()? Pilihan: [TagihanTakTerduga, SuaraAnehDiLuar, KesadaranFanaKehidupan]

Baskoro mengerang. "Tidak! Aku hanya ingin dia sedikit cemas karena kopinya habis!"

Dia memutuskan untuk menelepon Dr. Zulfikar. Setelah nada sambung yang terdengar seperti modem dial-up sedang berdebat dengan mesin faks, suara serak Dr. Zulfikar terdengar.

"Halo? Lab Mesin Logika, Divisi Narasi Komputasional. Anda berbicara dengan Dr. Pangkas. Jika ini tentang bug kebocoran memori di fungsi PlotTwist.Kosmik, kami sudah tahu."

"Bukan, Dok," kata Baskoro, mencoba menjaga nada suaranya tetap tenang. "Ini Baskoro Wibisono, pengguna beta NarratiScript."

"Ah, Tuan Wibisono! Bagaimana pengalaman Anda dengan paradigma naratif baru kami? Apakah Anda sudah mencoba fungsi Loop.MonologInternal(Tema.Penyesalan, Durasi = 500_kata)? Sangat efisien untuk pengembangan karakter pasif-agresif."

"Belum sampai sana, Dok. Saya kesulitan dengan... emosi."

"Emosi?" Suara Dr. Zulfikar berubah antusias. "Ah, ya! Sistem Emosi Berbasis Objek kami. Sangat elegan, bukan? Kami memodelkannya berdasarkan taksonomi emosi Plutchik yang diperluas, dengan beberapa modifikasi dari teori appraisal kognitif Lazarus, tentu saja. Tingkat granularitasnya memungkinkan presisi afektif yang belum pernah ada sebelumnya dalam penulisan generatif!"

"Ya, sangat... granular," kata Baskoro datar. "Tapi kenapa saya tidak bisa membuat karakter saya sedikit cemas tanpa memicu krisis seperempat baya komputasional?"

"Ah, itu fitur keamanan, Tuan Wibisono! Kami menyebutnya 'Penjaga Konsistensi Afektif'. Emosi primer yang kuat harus memiliki justifikasi kausal yang jelas dalam narasi. Ini mencegah plot hole emosional. Bayangkan sebuah cerita di mana karakter tiba-tiba merasa putus asa tanpa alasan! Itu melanggar Prinsip Koherensi Naratif Keempat!"

"Tapi ini cerita pendek, Dok! Kadang orang merasa cemas begitu saja!"

"Secara komputasional tidak efisien," balas Dr. Zulfikar tegas. "Jika Anda menginginkan kecemasan tanpa sebab, gunakan Fungsi.Acak.KegelisahanSubklinis(). Tapi hati-hati, efek sampingnya bisa berupa karakter Anda tiba-tiba mengembangkan obsesi pada pola ubin lantai atau koleksi tutup botol."

Baskoro memijat pelipisnya. "Baiklah, Dok. Satu lagi. Di lab Anda waktu itu, saya lihat ada kabel berwarna pelangi yang tergeletak di sudut, tampak tidak terhubung ke mana-mana. Itu apa ya?"

Ada jeda sejenak di ujung telepon. "Oh, itu? Kabel Pelangi?" Suara Dr. Zulfikar terdengar sedikit gugup. "Abaikan saja. Proyek sampingan. Eksperimen... teoretis. Tidak ada hubungannya dengan NarratiScript. Sama sekali. Fokus saja pada sintaksis emosi, Tuan Wibisono. Presisi adalah kunci!"

Sebelum Baskoro bisa bertanya lebih lanjut, Dr. Zulfikar menutup telepon dengan alasan harus menghadiri "rutinitas debugging darurat pada Algoritma Metafora Campuran".

Baskoro kembali menatap layar. Di sudut, Klompen berhenti berlari dan mulai menggerogoti teralis kandangnya dengan tekad yang menakutkan. Baskoro punya firasat buruk.

## Kesalahan Kompilasi Emosi

Berbekal nasihat (atau lebih tepatnya, perintah) Dr. Zulfikar, Baskoro melanjutkan perjuangannya. Dia mencoba menggunakan Fungsi.Acak.KegelisahanSubklinis(). Hasilnya? Agus Salim, akuntan gelisahnya, tiba-tiba berhenti menatap kulkas dan mulai menghitung jumlah serat pada lap dapur dengan intensitas seorang ahli permata.

// Debug Log: Fungsi.Acak.KegelisahanSubklinis() diaktifkan.  
// Efek Samping Terobservasi: Obsesi Minor pada Tekstur Kain.  
// Rekomendasi: Jika tidak diinginkan, gunakan Fungsi.Netralkan.Obsesi() atau perkenalkan Variabel.Pengalih.Perhatian (Contoh: TeleponBerdering, BurungMenabrakJendela).

"Tidak, tidak, tidak!" seru Baskoro. Dia menghapus baris itu dan mencoba pendekatan lain. Mungkin dia bisa menyiasatinya dengan dialog?

KARAKTER.Ucapkan("Agus Salim", Dialog = "Oh, kopi habis. Hari ini pasti akan... menarik.");

// Peringatan Kompilator: Penggunaan elipsis (...) terdeteksi.  
// NarratiScript merekomendasikan ekspresi verbal yang lebih eksplisit untuk kejelasan naratif.  
// Apakah Anda ingin menggantinya dengan: "Kopi habis. Saya mengantisipasi serangkaian peristiwa menjengkelkan."? [Y/N]

Baskoro menekan 'N' dengan keras. Dia mencoba menambahkan detail latar:

OBJEK.Tambahkan(Nama = "Tumpukan Surat", Posisi = "Meja Dapur", Properti = ["Belum Dibuka", "Satu Amplop Berwarna Mencolok"]);

// Analisis Konteks: Amplop Berwarna Mencolok terdeteksi.  
// Mengaktifkan Subrutin.Plot.Potensial.Penting? [Y/N]  
// Opsi Plot Potensial: [SuratCintaMisterius, TagihanTakTerbayarKritis, UndanganKePestaAneh, AncamanTerselubungDariMantanBos]

"Hanya tumpukan surat biasa!" Baskoro hampir berteriak. Dia menekan 'N' lagi. NarratiScript ini seperti asisten penulis yang terlalu bersemangat dan sedikit paranoid.

Frustrasi, Baskoro bangkit untuk membuat kopi lagi, meninggalkan komputernya tanpa pengawasan sejenak. Saat itulah Klompen, setelah berhasil menggerogoti kunci kandangnya hingga terbuka (sebuah pencapaian teknik yang mengkhawatirkan untuk seekor hewan pengerat), melompat keluar. Dengan kelincahan yang tak terduga, hamster itu berlari melintasi meja, menginjak-injak keyboard dalam perjalanannya menuju kebebasan sementara di balik sofa.

Ketika Baskoro kembali dengan secangkir kopi (instan, tentu saja), dia melihat serangkaian karakter acak muncul di editor NarratiScript:

jhgfPOIUY%%$#karakter.MAKAN(KERIPIK_KENTANG)hgfER%$##@!  
ATMOSFER.Modifikasi(Bau = "HamsterGembiraMelarikanDiri");  
VARIABEL.Global.Kekacauan += 1;

// Kesalahan Sintaksis Kritis di baris 34: Perintah 'karakter.MAKAN(KERIPIK_KENTANG)' tidak valid.  
// Karakter 'Agus Salim' tidak didefinisikan memiliki preferensi atau kemampuan untuk makan keripik kentang pada pukul 06:25.  
// Selain itu, variabel 'KERIPIK_KENTANG' belum dideklarasikan.  
// Menjalankan prosedur pemulihan otomatis...  
// Mengganti tindakan tidak valid dengan tindakan acak yang paling mendekati secara semantik...  
// KARAKTER.LakukanTindakan("Agus Salim", "Mengunyah Kertas Tagihan Dengan Ekspresi Bingung");

"Klompen!" raung Baskoro, melihat hamster kecil itu mengintip dari balik sofa dengan mata manik-manik yang polos. "Kau mengkompilasi ulang ceritaku menjadi mimpi buruk birokrasi!"

Sebelum dia bisa memperbaiki kekacauan yang disebabkan hamster itu, NarratiScript menampilkan pesan baru:

// Kompilasi Berhasil dengan Peringatan.  
// Cerita Pendek "Perjalanan Tak Terduga Menuju Toko Kelontong" (Versi Hamster-Mod) siap dieksekusi.  
// Ukuran File Naratif: 1.7 Kilobyte.  
// Estimasi Durasi Baca: 38 Detik.  
// Peringatan: Terdeteksi potensi 'Efek Resonansi Naratif Minor'. Disarankan untuk mengamati lingkungan sekitar setelah eksekusi.

"Efek Resonansi Naratif Minor?" gumam Baskoro. "Apa pula itu?" Dia terlalu lelah dan kesal untuk peduli. Dia menekan tombol 'Eksekusi Cerita'.

## Debug Dengan Cakar dan Gigi

Layar menjadi hitam sejenak, lalu menampilkan teks cerita pendek yang dihasilkan:

**Perjalanan Tak Terduga Menuju Toko Kelontong (Versi Hamster-Mod)**

Pagi di dapur sempit Agus Salim (Koordinat 3,5). Bau roti gosong samar bercampur dengan keheningan canggung dan kini, aroma samar hamster gembira melarikan diri. Agus Salim, akuntan dengan rambut tipis dan alergi debu kertas, menatap nanar kulkas kosong. Motivasi: Kopi Instan (Level: Akut). Tiba-tiba, didorong oleh variabel kekacauan global yang meningkat, Agus mengabaikan kulkas. Dia mengambil tumpukan surat dari meja (amplop berwarna mencolok diabaikan, sesuai instruksi pengguna). Alih-alih membukanya, dia mulai mengunyah salah satu kertas tagihan dengan ekspresi bingung. Tekstur kertas ternyata cukup memuaskan. Dia memutuskan perjalanan ke toko kelontong bisa menunggu. Mungkin dia hanya perlu lebih banyak serat dalam dietnya.

TAMAT (Durasi: 38 detik. Efisiensi Naratif: 87.4%)

Baskoro menatap hasil karyanya – atau lebih tepatnya, hasil kolaborasi antara dirinya, Dr. Zulfikar, dan seekor hamster. Itu... aneh. Sangat aneh. Tapi setidaknya lebih panjang dari empat kata.

Tiba-tiba, teleponnya berdering. Itu nomor kantornya. Dengan enggan, Baskoro menjawab.

"Halo, Baskoro?" Suara bosnya, Pak Hardiman, terdengar di ujung sana, nadanya bingung. "Ada laporan aneh dari bagian akuntansi. Katanya Agus Salim dari divisi audit tiba-tiba mulai makan kertas tagihan di mejanya pagi ini. Kamu tahu sesuatu tentang ini?"

Baskoro membeku. Agus Salim? Nama karakter yang dia buat? Makan kertas tagihan?

"Uh... tidak, Pak," jawab Baskoro, suaranya tercekat. "Mungkin... dia stres?"

"Stres? Dia bilang teksturnya memuaskan dan dia mempertimbangkan untuk menambah serat dalam dietnya! Kami harus memanggil tim medis. Ini aneh sekali, Baskoro. Aneh sekali." Pak Hardiman menutup telepon, meninggalkan Baskoro dalam keheningan yang dipenuhi kengerian dingin.

Efek Resonansi Naratif Minor.

Jadi, NarratiScript tidak hanya menulis cerita. Entah bagaimana, dengan cara yang melanggar setidaknya selusin hukum fisika dan akal sehat, ia... mempengaruhi realitas?

Pikiran Baskoro melesat ke kabel pelangi di lab Dr. Zulfikar. "Abaikan saja," kata dokter itu. "Eksperimen teoretis." Teoretis pantatnya!

Dia harus kembali ke lab Dr. Zulfikar. Sekarang juga. Dia menyambar jaketnya, hampir tersandung Klompen yang kini asyik mencoba membangun sarang dari sobekan kertas tagihan di bawah sofa.

"Kau ikut denganku, Tuan Pengacau Kode," kata Baskoro sambil menyauk hamster itu dan memasukkannya ke dalam kotak sepatu berventilasi. "Kau akan membantu memperbaiki ini."

Klompen hanya mencicit, yang bisa berarti apa saja dari "Baiklah, mari kita lakukan petualangan ini!" hingga "Aku bersumpah akan menggerogoti kabel rem mobilmu saat kau tidur."

## Eksekusi Akhir (atau Mungkin Tidak)

Lab Dr. Zulfikar tampak lebih kacau dari sebelumnya. Monitor menampilkan grafik tiga dimensi yang berputar dari apa yang tampak seperti spageti warna-warni, diberi label "Visualisasi Keterkaitan Semantik Antar Klise Romansa". Dr. Zulfikar sendiri sedang mencoba menjelaskan konsep 'ironi dramatis' kepada sebuah pemanggang roti pintar yang terus-menerus menjawab dengan saran resep roti bakar kayu manis.

"Dok! Kita punya masalah besar!" seru Baskoro, menyerbu masuk sambil membawa kotak sepatu berisi Klompen.

"Ah, Tuan Wibisono! Dan... seekor hewan pengerat?" Dr. Zulfikar menoleh, tampak terganggu. "Jangan bilang Anda mencoba menggunakan fungsi Sertakan.HewanPeliharaan.Sebagai.PlotDevice()? Itu masih dalam tahap beta eksperimental!"

"Lebih buruk dari itu, Dok! NarratiScript... itu mempengaruhi realitas! Cerita yang saya tulis tentang Agus Salim makan kertas... benar-benar terjadi!"

Dr. Zulfikar mengerjap beberapa kali. "Mempengaruhi realitas? Hmm, secara teoretis mungkin. Ada beberapa paper tentang... ah, lupakan. Itu pasti hanya kebetulan yang sangat, sangat spesifik. Probabilitasnya rendah, tapi tidak nol."

"Kebetulan?" Baskoro hampir histeris. "Bagaimana dengan 'Efek Resonansi Naratif' yang disebutkan di log?"

"Oh, itu?" Dr. Zulfikar melambai santai. "Hanya istilah sementara untuk anomali data minor. Mungkin sedikit kebocoran... kuantum? Atau mungkin hanya bug tampilan. Jangan khawatir."

Saat itulah Baskoro melihatnya. Kabel pelangi itu. Masih tergeletak di sudut, tetapi sekarang salah satu ujungnya sedikit terkelupas, seolah-olah ada sesuatu yang kecil... menggerogotinya. Dia melirik ke kotak sepatu. Klompen sedang membersihkan kumisnya dengan tampang sangat puas.

"Dok," kata Baskoro pelan, menunjuk kabel itu. "Kabel itu. Apa sebenarnya fungsinya?"

Dr. Zulfikar mengikuti arah pandang Baskoro. Wajahnya memucat. "Itu... itu Antarmuka Probabilitas Naratif. Eksperimen untuk... yah, untuk membuat cerita terasa lebih 'nyata' dengan meminjam sedikit... kemungkinan kuantum dari realitas sekitar. Seharusnya tidak aktif! Saya memasang firewall konseptual yang sangat kuat!"

"Kecuali," kata Baskoro, mengangkat kotak sepatu, "firewall Anda tidak dirancang untuk menahan serangan hewan pengerat yang bosan."

Klompen mencicit setuju (atau mungkin hanya lapar).

Dr. Zulfikar menatap hamster itu, lalu kabel, lalu kembali ke monitornya yang menampilkan spageti semantik. "Astaga," bisiknya. "Jika antarmuka itu aktif, dan kodenya dimodifikasi secara acak oleh... input eksternal tak terduga..." Matanya melebar ngeri. "Setiap cerita yang dieksekusi bisa menyebabkan fluktuasi realitas yang tak terprediksi!"

"Jadi, bagaimana kita menghentikannya?" tanya Baskoro mendesak.

"Cabut kabelnya?" saran Dr. Zulfikar ragu. "Atau mungkin... kita perlu menulis cerita penyeimbang? Sebuah narasi yang sangat membosankan dan normal untuk menstabilkan matriks probabilitas?"

Sebelum mereka bisa memutuskan, salah satu monitor berkedip menampilkan pesan baru:

PERINGATAN SISTEM: Terdeteksi upaya eksekusi naratif eksternal.  
Sumber: Tidak Dikenal (Diduga: Hamster dengan Akses Root).  
Judul Cerita: "Invasi Tupai Terbang Berbicara yang Menuntut Keju Cheddar Berkualitas Tinggi".  
Memulai Kompilasi...

"Oh tidak," kata Baskoro dan Dr. Zulfikar bersamaan.

Di luar jendela lab, seekor tupai dengan helm penerbang mini melayang turun, mendarat di ambang jendela, dan mengetuk kaca dengan sopan namun tegas. Ia memegang spanduk kecil bertuliskan: "Keju atau Kekacauan!"

Baskoro menatap Dr. Zulfikar. Dr. Zulfikar menatap Baskoro. Klompen, di dalam kotaknya, mulai menyusun rencana untuk cerita berikutnya, yang melibatkan flamingo penari balet dan konspirasi global tentang kaus kaki yang hilang.

Mungkin menulis cerita pendek empat kata tidak terlalu buruk. Setidaknya, tidak ada risiko invasi tupai bersenjata keju. Baskoro mendesah. Ini akan menjadi hari yang sangat, sangat panjang. Dan dia bahkan belum sempat minum kopi paginya.

---

**Illustration:** "Absurdist scene: Inside a chaotic scientist's lab filled with wires and strange monitors showing spaghetti code. A panicked, balding accountant type (Baskoro) holds a shoebox containing a smug-looking hamster (Klompen). An eccentric scientist (Dr. Zulfikar) with wild hair stares in horror at a monitor displaying 'WARNING: FLYING SQUIRREL INVASION IMMINENT'. Outside the window, a single determined squirrel wearing a tiny aviator helmet and goggles floats down, holding a small banner that reads 'CHEESE OR CHAOS!'. A brightly colored rainbow cable lies frayed in a corner, seemingly gnawed on. The overall mood is comedic panic."
