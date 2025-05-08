# Kode Kusam Kenangan Masa Remaja

Di lorong SMA Nusa Bangsa Raya yang baunya samar-samar seperti campuran kapur barus, penghapus karet, dan keputusasaan pra-ujian, Barnabas "Barni" Widyatmoko sedang mengalami krisis skala menengah yang terasa seperti bencana kosmik pribadi. Sebagai Ketua Panitia Buku Tahunan—jabatan yang terdengar prestisius namun kenyataannya lebih mirip gembala kucing liar bermata juling—Barni bertanggung jawab atas artefak paling krusial dalam hierarki sosial sekolah: Buku Tahunan. Dan tahun ini, Buku Tahunan itu terancam oleh sesuatu yang jauh lebih mengerikan daripada foto paspor yang diambil saat rambut sedang buruk atau kutipan inspirasional yang dicomot dari lirik lagu pop murahan. Ancaman itu bernama Anakronisme++.

## Revolusi (Yang Tidak Diminta) di Ruang Redaksi

Anakronisme++ bukanlah penyakit kulit tropis langka atau nama band indie eksperimental dari Finlandia. Itu adalah bahasa pemrograman. Ya, Anda tidak salah baca. Sebuah bahasa pemrograman yang diciptakan—atau lebih tepatnya, dilahirkan dari pikiran yang mungkin terlalu banyak menghirup uap solder—oleh Pak Gunarso, guru Teknologi Informasi dan Komunikasi (TIK) sekolah itu. Pak Gunarso, seorang pria paruh baya dengan antusiasme yang berbanding terbalik dengan kepraktisan ide-idenya, memutuskan bahwa proses pembuatan buku tahunan yang selama ini mengandalkan perangkat lunak desain grafis standar dan input manual adalah "ketinggalan zaman" dan "kurang memiliki jiwa komputasional".

"Anak-anak," Pak Gunarso mengumumkan pada rapat perdana panitia buku tahunan, suaranya bergetar oleh semangat visioner (atau mungkin efek kafein dari kopi instan sachet ketiga paginya), "Kita akan merevolusi cara kita mengenang! Lupakan drag-and-drop! Lupakan template! Kita akan mengkode kenangan kita!"

Di sudut ruangan, Jelita "Jelly" Puspitasari, desainer grafis andalan tim yang kini merasa keterampilannya sama relevannya dengan mesin faksimile di era smartphone, menggumam pelan, "Saya lebih suka mengkode pintu keluar dari ruangan ini."

Barni, yang kulitnya sudah sepucat kertas HVS karena stres, mencoba tersenyum diplomatik. "Pak Gunarso, dengan segala hormat, bukankah menggunakan bahasa pemrograman untuk buku tahunan itu... sedikit... berlebihan? Maksud saya, ini kan hanya kumpulan foto dan kutipan?"

"Berlebihan?" Pak Gunarso terbelalak, kacamatanya melorot sedikit di hidungnya yang mancung. "Justru ini efisiensi tingkat tinggi! Anakronisme++ saya rancang khusus untuk menangkap esensi masa SMA. Sintaksnya intuitif!"

Intuitif, menurut Pak Gunarso, ternyata berarti serangkaian perintah yang tampak seperti campuran resep masakan nenek, manual perakitan perabot Swedia yang diterjemahkan mesin, dan dialog film fiksi ilmiah anggaran rendah. Misalnya, untuk memasukkan foto siswa, perintahnya bukan sesuatu yang logis seperti INSERT_PHOTO(nama_file, posisi), melainkan:
    
    
          PROCEDURE ABADIKAN_MOMEN (TARGET_SISWA : String; TINGKAT_KEAWKWARDAN : Integer RANGEOF 1..10)
    BEGIN
      IF (SENYUM_TERLIHAT_DIPAKSA = TRUE) AND (RAMBUT_BERANTAKAN_AKIBAT_ANGIN_KENCANG_KORIDOR = TRUE) THEN
        APLIKASIKAN_FILTER('SepiaNostalgiaRetro');
      ELSE
        UPLOAD_FOTO_STANDAR('path/ke/direktori/yang/mungkin/hilang/' + TARGET_SISWA + '.jpg');
      ENDIF;
      KOMENTARI_DENGAN_KLIBSE(RANDOM_QUOTE_GENERATOR());
    END;
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Anakronisme

IGNORE_WHEN_COPYING_END

Dan fungsi RANDOM_QUOTE_GENERATOR() tampaknya memiliki kecenderungan aneh untuk menghasilkan kutipan seperti "Hidup itu seperti sekotak baut, tidak pernah tahu kapan akan longgar" atau "Jangan menangis karena PR Matematika sudah berakhir, tersenyumlah karena Fisika menanti."

"Ini bukan intuitif, Pak," kata Jelly datar, menatap layar laptop dengan ekspresi seseorang yang baru saja diminta menjelaskan teori relativitas menggunakan boneka kaus kaki. "Ini seperti mencoba merakit pesawat ulang-alik dengan instruksi berbahasa Klingon."

Pak Gunarso hanya terkekeh. "Ah, kalian generasi instan. Kurang menghargai keindahan proses debugging kenangan. Nanti juga terbiasa. Lagipula, ini wajib. Instruksi langsung dari Ibu Kepala Sekolah."

Barni menelan ludah. Bu Endang, Sang Kepala Sekolah, adalah wanita yang keputusannya seringkali didasarkan pada kombinasi misterius antara Feng Shui kantornya, ramalan cuaca, dan brosur seminar motivasi terakhir yang diikutinya. Jika Bu Endang sudah bersabda, maka Anakronisme++ adalah takdir mereka.

## Debugging Kenangan dan Mesin Kopi Pemberontak

Hari-hari berikutnya di ruang redaksi buku tahunan (yang sebenarnya adalah gudang bekas penyimpanan alat olahraga, lengkap dengan aroma samar bola kempis dan keringat masa lalu) berubah menjadi neraka komputasional. Barni, yang kemampuan kodingnya terbatas pada membuat tulisan berkedip di HTML, kini harus memimpin tim yang sama-sama bingung. Mereka mencoba mengkompilasi halaman demi halaman, hanya untuk disambut oleh serangkaian pesan eror yang lebih puitis daripada membantu.

ERROR 404: Kenangan Tidak Ditemukan (Mungkin Terlalu Memalukan Untuk Diingat)  
WARNING: Tingkat Klise Kutipan Melebihi Batas Aman. Pertimbangkan Kembali Pilihan Hidup.  
FATAL EXCEPTION: Terjadi Konflik Paradoks Waktu Saat Mencoba Memasukkan Foto Pesta Prom Sebelum Pestanya Terjadi.

Kekacauan sesungguhnya dimulai ketika bug yang lebih aneh mulai muncul. Halaman profil siswa populer bernama Bintang tiba-tiba menampilkan foto Pak Yanto, penjaga sekolah yang terkenal dengan kumis melintangnya, dengan kutipan "Mimpiku adalah sapu ini bisa terbang." Foto tim basket putri terganti dengan gambar diagram anatomi katak dari laboratorium biologi. Lebih parah lagi, nama-nama siswa mulai berubah menjadi anagram yang membingungkan. Barnabas Widyatmoko menjadi "Mobil Doyan Bakso Atom". Jelita Puspitasari menjadi "Api Jitu Pesta Liar Sari".

"Ini bukan bug!" seru Pak Gunarso saat Barni melaporkan kekacauan ini dengan panik. "Ini adalah fitur 'Kejutan Memori Acak'! Anakronisme++ mencoba mensimulasikan ketidakpastian ingatan manusia!"

"Pak," kata Barni, suaranya bergetar, "Saya cukup yakin ingatan manusia tidak secara acak menukar wajah kapten tim sepak bola dengan alpukat."

"Mungkin ingatan Anda tidak, Barni," balas Pak Gunarso misterius, sebelum kembali mengetik kode dengan kecepatan yang mengkhawatirkan di laptop tuanya yang suaranya mirip traktor mogok.

Di tengah keputusasaan, Barni mencoba mencari bantuan dari Raditya "Komputer" Nugraha, satu-satunya siswa di sekolah yang dikabarkan bisa meretas sistem nilai (meskipun dia selalu menyangkalnya, sambil diam-diam mengubah nilai Fisikanya dari C- menjadi B+). Raditya ditemukan di pojok perpustakaan, bukan sedang belajar, melainkan sedang menyempurnakan algoritma kecerdasan buatan untuk memilih pasangan kaus kaki yang serasi berdasarkan pola, warna, dan "aura astrologi serat kain".

"Buku tahunan? Anakronisme++?" Raditya mendengus, tidak mengalihkan pandangan dari layar laptopnya yang menampilkan grafik kompleks hubungan antara kaus kaki motif polkadot dan konstelasi Orion. "Maaf, Barni. Aku sedang di tengah terobosan besar dalam teknologi hosiery prediktif. Masalah sepele seperti buku tahunan yang dibuat dengan bahasa purba itu tidak masuk prioritas."

"Tapi ini bencana, Dit!" rengek Barni. "Nama saya jadi 'Mobil Doyan Bakso Atom'!"

Raditya akhirnya menoleh, alisnya terangkat. "Hmm, menarik. Secara algoritmis, anagram itu punya potensi komedi yang cukup tinggi. Mungkin bisa jadi fitur di versi buku tahunan berikutnya?"

Barni menyerah dan kembali ke ruang redaksi yang semakin terasa seperti zona bencana digital. Satu-satunya penghiburan kecil adalah mesin pembuat kopi di ruang guru, sebuah monster metalik tua bernama "Berontak 3000". Mesin ini terkenal temperamental. Kadang ia menghasilkan kopi terenak di galaksi Bima Sakti, kadang hanya air panas keruh dengan aroma ban terbakar. Yang paling khas, mesin ini sering menyebabkan lampu di sekitarnya berkedip liar dan mengeluarkan serangkaian bunyi derit, letupan, dan desisan yang mirip modem dial-up sedang sekarat saat dinyalakan. Guru-guru lain menghindarinya, tapi Barni dan timnya, yang butuh kafein dosis tinggi untuk bertahan, rela berjudi setiap pagi. Mesin itu adalah satu-satunya konstanta yang aneh dalam kekacauan mereka.

Di tengah tumpukan kertas print-out kode yang gagal, Jelly menemukan selembar kertas kumal yang terjepit di bawah monitor Pak Gunarso. Itu tampak seperti nota belanjaan lama—daftar barang seperti "Sabun Colek Anti-Noda Membandel", "Mie Instan Rasa Dendam Kesumat", dan "Baterai AAA (Untuk Laser Penunjuk?)"—tapi di baliknya penuh coretan tangan Pak Gunarso yang mirip cakar ayam disko. Ada diagram aneh, rumus tidak jelas, dan komentar-komentar seperti:

// Variabel Nostalgia Global - Jangan disentuh kalau tidak mau timeline alternatif!  
// Fungsi Senyum Paksa() - TODO: Tambahkan deteksi gigi gingsul.  
// DEBUG_MODE: AKTIFKAN_DENGAN_KOPI_PAHIT

"Ini apa?" tanya Jelly, menyodorkan kertas itu pada Barni.

Barni meliriknya sekilas. "Sampah, kayaknya. Dokumentasi Anakronisme++? Lebih mirip peta harta karun orang gila. Buang saja." Mereka terlalu sibuk mencoba memperbaiki bug terbaru—di mana semua tanggal lahir siswa berubah menjadi tanggal rilis album disko tahun 70-an—untuk memperhatikan lebih lanjut kertas coretan itu.

## Klimaks Kafein dan Sirkuit Memori

Deadline tinggal 24 jam lagi. Kepanikan mencapai level baru ketika Barni mencoba menjalankan perintah COMPILE_FINAL_VERSION(). Alih-alih menghasilkan pratinjau buku tahunan, layar monitor seluruh komputer di ruang redaksi tiba-tiba menampilkan gambar yang sama: sebuah diagram sirkuit elektronik yang rumit dan membingungkan. Garis-garis dan simbol-simbol itu berkelok-kelok, menghubungkan komponen-komponen aneh berlabel "Kondensator Kenangan", "Resistor Realita", dan "Transistor Trauma Remaja". Dan tepat di tengah diagram, sebagai pusat dari semuanya, adalah gambar skematik yang tidak salah lagi: Mesin Kopi Berontak 3000.

"APAAA INIIII?!" jerit Barni, rambutnya kini benar-benar menyerupai sarang burung yang baru diterpa badai.

Pak Gunarso mendekat, matanya berbinar. "Luar biasa! Ini... ini adalah manifestasi visual dari arsitektur memori kolektif sekolah! Anakronisme++ berhasil memetakan psyche siswa melalui..."

"Pak Gunarso!" potong Bu Endang, yang tiba-tiba muncul di ambang pintu dengan aura membekukan. Wajahnya menunjukkan ekspresi seseorang yang baru saja diberitahu bahwa dana pensiunnya diinvestasikan pada peternakan ubur-ubur darat. "Saya dengar ada... sedikit masalah teknis. Jika buku tahunan ini tidak siap besok pagi, saya pribadi akan memastikan karir Anda di bidang pendidikan berakhir di bagian pengarsipan dokumen jamur."

Ancaman itu menggantung di udara seperti bau kaus kaki Raditya yang belum dicuci. Pak Gunarso mulai panik, mengetik serangkaian perintah acak yang hanya membuat diagram sirkuit di layar berkedip semakin liar.

Saat itulah Raditya "Komputer" Nugraha muncul, membawa secangkir minuman berwarna coklat lumpur. "Algoritma kaus kakiku mencapai dead end. Aku butuh kopi. Mesin Berontak 3000 sedang berulah lagi?"

Matanya tertuju pada layar yang menampilkan diagram sirkuit. Dia mendekat, mengamati dengan intensitas yang biasanya hanya dia tunjukkan pada kode Python yang elegan atau diskon game terbaru. Lalu, dia melihat kertas coretan Pak Gunarso yang tergeletak di meja, yang belum sempat dibuang Barni. Raditya mengambilnya.

"Tunggu sebentar," gumamnya. "Ini bukan sekadar coretan. Ini... ini kuncinya!" Jarinya menunjuk pada baris // DEBUG_MODE: AKTIFKAN_DENGAN_KOPI_PAHIT. "Ini bukan komentar! Ini adalah switch! Dan lihat diagram ini," dia menunjuk layar. "Anakronisme++ tidak hanya membuat buku tahunan. Pak Gunarso merancangnya untuk terhubung ke jaringan listrik sekolah melalui fluktuasi daya dari mesin kopi itu!"

Keheningan melanda ruangan, hanya dipecahkan oleh suara desisan mengancam dari Berontak 3000 di ruang guru sebelah.

"Dia pikir dia bisa 'menyerap energi nostalgia kolektif' dari siswa melalui lonjakan listrik mesin kopi untuk menghasilkan kutipan dan layout yang 'otentik secara emosional'," lanjut Raditya, menggelengkan kepala tak percaya. "Jenius gila. Atau hanya gila. Diagram ini adalah blueprint interaksi itu. Ini bukan bug, ini fitur paling absurd yang pernah kulihat!"

"Jadi... bagaimana kita menghentikannya?" tanya Barni, secercah harapan muncul di matanya.

"Kita harus memutus koneksinya," kata Raditya. "Menurut 'dokumentasi' ini," dia menunjuk coretan Pak Gunarso, "Satu-satunya cara mematikan 'mode nostalgia' ini adalah dengan menyebabkan crash total pada sumber dayanya—mesin kopi itu—tepat saat kita mengeksekusi perintah RESET_REALITY_MATRIX()."

## Resolusi Rasa Soda

Rencana gila pun disusun. Jelly bertugas mengawasi kode RESET_REALITY_MATRIX() di laptop utama. Barni, dengan keberanian yang dipicu keputusasaan, berlari ke ruang guru membawa sebotol besar soda rasa jeruk yang dia sita dari siswa kelas satu kemarin. Raditya akan memberi aba-aba berdasarkan pola fluktuasi diagram sirkuit di layar.

"SEKARANG!" teriak Raditya, saat diagram mencapai puncak kerumitannya yang paling liar.

Barni, dengan teriakan perang yang lebih mirip pekikan tupai terjepit, menyiramkan seluruh isi botol soda ke atas mesin Berontak 3000.

Ada percikan api spektakuler. Bau ozon bercampur aroma jeruk sintetik memenuhi udara. Lampu di seluruh koridor berkedip hebat sekali, lalu padam total selama beberapa detik sebelum menyala kembali dengan cahaya redup. Di ruang redaksi, layar komputer menjadi hitam, lalu perlahan menampilkan kembali interface Anakronisme++, tapi kali ini... normal. Atau setidaknya, senormal mungkin untuk bahasa pemrograman buku tahunan. Diagram sirkuit hilang, digantikan layout standar. Nama Barnabas Widyatmoko kembali utuh. Foto Pak Yanto menghilang dari profil Bintang.

Jelly menjalankan perintah COMPILE_FINAL_VERSION(). Sebuah file PDF muncul. Buku tahunan itu selesai. Memang masih ada beberapa keanehan kecil—beberapa kutipan yang agak terlalu filosofis untuk anak SMA, satu foto tim debat yang semua pesertanya tampak memakai kacamata hitam secara misterius—tapi setidaknya tidak ada lagi anagram aneh atau diagram mesin kopi.

Buku Tahunan SMA Nusa Bangsa Raya akhirnya dicetak tepat waktu. Anehnya, keanehan-keanehan kecil yang tersisa justru membuatnya populer. Para kritikus seni lokal (yaitu, ibu-ibu komite sekolah) memujinya sebagai karya "post-modernis yang berani" dan "refleksi otentik dari kekacauan jiwa remaja".

Pak Gunarso dipindahkan. Bukan ke bagian pengarsipan dokumen jamur, tapi untuk mengajar mata pelajaran baru yang diciptakannya sendiri: "Seni Ukir Sabun Batangan Dengan Pendekatan Algoritmik". Barni Widyatmoko, setelah trauma dengan kode dan deadline, memutuskan untuk mengambil jeda dari teknologi dan mendaftar kuliah jurusan Filsafat Peradaban Sungai Nil. Jelly Puspitasari membuka jasa desain grafis independen dengan slogan "Dijamin Bebas Anakronisme++".

Dan mesin kopi Berontak 3000? Ia selamat dari insiden soda jeruk, meskipun sedikit penyok dan selamanya berbau samar seperti Fanta gosong. Mesin itu kini disimpan di gudang terdalam sekolah, di sebelah tumpukan piala lomba lari karung tahun 1987. Kadang-kadang, di malam hari yang sunyi, penjaga sekolah bersumpah masih mendengar suara desisan dan letupan pelan dari arah gudang, seolah-olah mesin itu sedang mencoba mengkompilasi kenangan yang terlupakan, atau mungkin hanya sedang bermimpi tentang kopi dan sirkuit listrik. Tidak ada yang tahu pasti, dan mungkin memang lebih baik begitu.

---

**Illustration:** "A chaotic high school yearbook committee room. In the center, a stressed teenage boy (Barni) stares in horror at a laptop screen displaying a complex circuit diagram centered around a ridiculously old, sputtering coffee machine. Another teenage girl (Jelly) with sarcastic expression shrugs beside him. An overly enthusiastic middle-aged teacher (Pak Gunarso) gestures wildly at the screen. In the corner, another nerdy teenager (Raditya) ignores the chaos, intensely focused on a pair of mismatched socks and his own laptop displaying sock-related graphs. The room is messy with papers, empty coffee cups, and a faint smell of ozone and burnt sugar."
