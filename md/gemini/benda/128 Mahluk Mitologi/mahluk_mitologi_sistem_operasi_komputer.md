# Masalah Kecepatan Tak Terduga Departemen Tiga

## Pagi yang Normal Dengan Kecepatan Abnormal

Budi Santoso menatap layar monitornya dengan tatapan yang biasanya hanya diperuntukkan bagi formulir pajak atau undangan reuni sekolah. Indikator koneksi jaringan di sudut kanan bawah berkedip dengan ritme yang menyedihkan, seperti detak jantung pasien koma yang mencoba mengingat PIN ATM-nya. Hari Selasa di Departemen Tiga Divisi Pengembangan Sumber Daya Manusia Terpadu (D3PSDM-T) seharusnya berjalan seperti biasa: penuh dengan rapat yang bisa diselesaikan lewat email, kopi instan yang rasanya seperti air bekas cucian kaos kaki, dan tentu saja, akses internet yang stabil untuk menjelajahi situs jual-beli daring saat bos tidak melihat.

Namun, hari ini berbeda. Internetnya lambat. Bukan sekadar lambat biasa seperti saat jam makan siang ketika semua orang serentak menonton video kucing terjatuh dari tangga, tapi lambat level "mengirim email satu baris membutuhkan waktu lebih lama daripada evolusi kura-kura menjadi astronot".

"Bud! Internetnya kenapa lagi ini?" suara cempreng Rina dari bilik sebelah memecah keheningan yang hanya diselingi oleh suara ketukan keyboard yang frustrasi dan desahan kolektif. "Aku coba buka *spreadsheet* laporan kinerja triwulanan dari *cloud*, tapi yang muncul malah gambar dinosaurus Google Chrome! Ini sabotase kinerja namanya!"

Budi menghela napas. Sebagai satu-satunya orang di departemen itu yang pernah berhasil memasang ulang Windows tanpa membakar komputernya (sebuah prestasi yang entah bagaimana membuatnya dianugerahi gelar tidak resmi "Ahli IT Departemen"), keluhan semacam ini selalu mendarat di mejanya yang sudah penuh dengan tumpukan memo tak terbaca dan cangkir kopi kosong.

"Sabar, Rin. Mungkin kabelnya digigit tikus lagi," jawab Budi, sebuah jawaban standar yang biasanya cukup untuk menenangkan Rina selama lima menit.

"Tikus? Tikus sebesar apa yang bisa bikin seluruh jaringan kantor kayak siput mabuk?" balas Rina. "Jangan-jangan ini ulah Pak Herman lagi? Kemarin dia marah karena proposal anggaran timnya dipotong."

Budi meragukannya. Pak Herman, Kepala Sub-Bagian Perencanaan Strategis, memang temperamental, tapi tingkat keahlian teknologinya terbatas pada memukul-mukul monitor saat komputernya *hang*. Sabotase jaringan sepertinya di luar jangkauannya, kecuali jika dia melakukannya dengan palu godam.

Pintu ruangan Manajer Departemen, Pak Basuki, terbuka dengan derit dramatis. Pak Basuki berdiri di ambang pintu, wajahnya memerah, kontras dengan kemeja batiknya yang berwarna kalem. "Budi! Ke ruangan saya. Sekarang! Bawa peralatanmu!"

Budi mendesah lagi. "Peralatan" yang dimaksud Pak Basuki kemungkinan besar adalah obeng, senter kecil, dan doa.

## Investigasi Standar Prosedur Plus Kemenyan

Ruang server Departemen Tiga terletak di sudut belakang kantor, terjepit di antara gudang arsip dan toilet pria. Tempat itu lebih mirip lemari sapu yang kebetulan diisi dengan kotak-kotak logam berkedip daripada pusat saraf teknologi departemen. Bau apek khas ruangan jarang dibuka bercampur dengan aroma samar... kemenyan? Budi mengernyit. Mungkin salah satu petugas kebersihan baru saja melakukan ritual pengusiran debu atau semacamnya.

"Cek semuanya, Budi!" perintah Pak Basuki sambil melipat tangan di dada, seolah kehadirannya saja bisa mempercepat proses diagnosis. "Saya ada telekonferensi penting dengan kantor pusat jam sepuluh! Kalau sampai gagal, bisa-bisa anggaran kita dipotong lagi!"

Budi mulai melakukan ritual standarnya: memeriksa lampu indikator *router*, mencabut dan memasang kembali kabel-kabel yang tampak longgar (walaupun tidak ada), me-restart *switch* utama, dan menatap log server dengan intensitas seorang filsuf yang mencoba memahami arti kehidupan.

Semuanya tampak normal, setidaknya secara teknis. Tidak ada lonjakan trafik yang mencurigakan, tidak ada peringatan *hardware failure*. Hanya saja... data mengalir seperti madu beku di kutub utara. Lalu Budi melihatnya. Di antara baris-baris kode dan alamat IP yang monoton, ada anomali kecil. Beberapa paket data tercatat "dialihkan" ke alamat yang tidak dikenal, bukan hilang atau rusak, tapi seperti sengaja disedot ke lubang hitam digital. Dan log akses menunjukkan aktivitas *upload* masif pada jam-jam ganjil dini hari, padahal kantor seharusnya kosong.

"Aneh," gumam Budi.

"Apanya yang aneh?" tanya Pak Basuki tidak sabar. "Sudah ketemu masalahnya?"

"Belum, Pak. Tapi ada pola transfer data yang tidak wajar. Seperti ada yang... menyedot *bandwidth* kita secara ilegal pada malam hari."

"Menyedot *bandwidth*? Siapa? Jangan bilang si anak magang lagi? Saya sudah bilang jangan biarkan dia mengunduh film bajakan di jam kantor!"

"Bukan, Pak. Ini terjadi saat tidak ada siapa-siapa. Dan... baunya makin aneh di sini." Budi mengendus udara. Aroma kemenyan itu kini lebih kuat, bercampur dengan bau tanah basah yang tipis. Dia melihat ke lantai. Di sudut dekat rak server paling bawah, ada jejak kecil seperti... tapak kaki? Tapi terlalu kecil untuk manusia, dan jelas bukan tikus. Bentuknya agak aneh, seperti... babi kecil? Tapi berlumpur. Di ruang server yang bersih?

Lalu Budi teringat sesuatu. Beberapa minggu terakhir, ada tren aneh di kantor. Beberapa rekan kerjanya, terutama yang duduk di dekat jendela, mulai meletakkan lilin-lilin kecil berwarna aneh di meja mereka. Katanya untuk "meningkatkan aura positif" atau semacamnya. Budi juga ingat keluhan Rina tempo hari bahwa pisang goreng kesukaannya yang dia simpan di *pantry* tiba-tiba hilang tanpa jejak.

## Teori Liar dan Konsultasi Tidak Resmi

Budi kembali ke mejanya dengan kepala pusing. Teori konvensional tidak membuahkan hasil. Kabel bagus, *hardware* berfungsi, tidak ada virus terdeteksi. Dia butuh perspektif lain. Satu-satunya orang di kantor yang mungkin punya perspektif "lain" adalah Pak Bejo, petugas keamanan malam yang terkenal suka bercerita hal-hal di luar nalar.

Saat jam istirahat, Budi mencegat Pak Bejo di dekat dispenser air.

"Pak Bejo," Budi memulai dengan hati-hati, "semalam ada kejadian aneh di kantor?"

Pak Bejo menyesap kopinya, matanya menyipit. "Aneh gimana, Mas Budi? Paling ya suara-suara biasa. Ketukan keyboard dari ruangan kosong, suara kursi geser sendiri... standar lah."

"Bukan, Pak. Maksud saya... ada lihat sesuatu yang tidak biasa? Mungkin... binatang kecil?"

Pak Bejo terdiam sejenak, lalu mendekat dan berbisik, "Mas Budi percaya nggak sama yang namanya... *pesugihan*?"

Budi tersedak air mineralnya. "Pesugihan, Pak?"

"Iya. Beberapa malam ini saya sering dengar suara aneh dari arah ruang server. Kayak suara... *ngepet-ngepet* gitu. Dan kadang saya lihat kayak ada bayangan item kecil lari cepet banget di koridor. Saya kira mata saya siwer atau hantu OB lama, tapi kalau Mas Budi juga curiga..."

Jantung Budi berdebar sedikit lebih cepat. *Ngepet?* Dia teringat jejak kaki kecil berlumpur di ruang server. Dia teringat log transfer data malam hari yang masif. Dia teringat lilin-lilin aneh dan pisang goreng Rina yang hilang. Sebuah teori gila mulai terbentuk di benaknya, sebuah teori yang melibatkan makhluk mitologi dan protokol TCP/IP.

## Ketika Bit Bertemu Ilmu Hitam Digital

Teorinya begini: seseorang di kantor (atau mungkin di luar kantor tapi menargetkan kantor ini) sedang melakukan ritual pesugihan jenis Babi Ngepet. Namun, karena ini era digital dan mungkin si dukun baru belajar *online*, atau si pelaku salah membaca mantra dari tutorial YouTube, targetnya meleset. Bukannya menyedot uang dari brankas (yang mana Departemen Tiga bahkan tidak punya), makhluk itu malah menyedot aset paling berharga di era informasi: *bandwidth* internet.

Babi Ngepet Digital. Makhluk mitologi yang beradaptasi dengan zaman, mencuri Gigabyte alih-alih Rupiah. Ini menjelaskan semuanya: aktivitas *upload* malam hari (mengirim data curian ke 'majikan'), kelambatan jaringan (sumber daya disedot), bau kemenyan dan lilin (bagian dari ritual), jejak kaki berlumpur (efek samping makhluk halus), bahkan pisang goreng yang hilang (mungkin dianggap sesajen oleh si makhluk).

Ini benar-benar absurd. Tapi di dunia di mana rapat bisa berlangsung delapan jam untuk memutuskan warna map laporan, mungkin ini tidak lebih absurd dari biasanya.

"Pak Basuki," kata Budi setelah kembali ke ruangan manajernya. "Saya rasa saya tahu masalahnya. Tapi Bapak mungkin tidak akan percaya."

"Coba saja, Budi. Saat ini saya bersedia percaya kalau jaringan kita lemot karena alien sedang mengunduh resep rendang pakai Wi-Fi kita."

Budi menarik napas dalam-dalam. "Pak, saya curiga jaringan kita disabotase oleh... Babi Ngepet."

Hening. Pak Basuki menatap Budi. Budi menatap Pak Basuki. Lalat buah yang entah bagaimana berhasil masuk ke ruangan ber-AC itu berdengung canggung.

"Babi... Ngepet?" ulang Pak Basuki pelan.

"Digital, Pak. Versi update," tambah Budi, mencoba terdengar meyakinkan.

Pak Basuki tidak tertawa. Dia juga tidak marah. Dia hanya mengangguk pelan. "Baiklah. Apa solusinya?"

Budi terkejut. "Bapak percaya?"

"Budi," kata Pak Basuki lelah, "Setelah berurusan dengan birokrasi kantor pusat selama lima belas tahun, saya belajar untuk tidak terkejut pada apapun. Jadi, apa yang harus kita lakukan? Memanggil dukun IT? Menginstal antivirus gaib?"

## Solusi Non-Konvensional untuk Masalah Spektral

Ternyata, solusi untuk Babi Ngepet Digital tidak melibatkan garam kasar atau bambu kuning. Budi, setelah melakukan riset kilat di forum-forum *online* yang membahas "Persilangan Teknologi dan Metafisika" (sebuah sudut internet yang lebih aneh dari biasanya), menemukan sebuah solusi potensial.

"Kita perlu mengatur ulang *firewall* kita, Pak," jelas Budi. "Tapi bukan dengan aturan standar. Kita perlu menambahkan protokol khusus untuk memblokir 'trafik anomali berbasis entitas spektral'. Semacam... *firewall* anti-makhluk halus."

Pak Basuki hanya mengangguk. "Lakukan apa yang perlu kamu lakukan, Budi. Asal telekonferensi saya jam sepuluh lancar."

Maka, Budi menghabiskan satu jam berikutnya mengetikkan baris-baris perintah yang aneh ke dalam sistem konfigurasi *firewall*. Dia menambahkan filter untuk alamat MAC yang tidak terdaftar secara fisik, membatasi *bandwidth upload* pada jam-jam non-kerja ke nol mutlak, dan bahkan memasukkan beberapa baris kode yang dia salin dari situs Geocities tua yang mengklaim sebagai "Mantra Pengusir Digital". Dia tidak tahu apakah itu akan berhasil, tapi setidaknya dia mencoba sesuatu. Sebagai tindakan pencegahan ekstra, dia menaburkan sedikit serbuk kopi di sekitar *router* utama – versi IT dari menabur garam.

## Laporan Akhir dan Voucher Makan Siang

Pukul 09:55, Budi menekan tombol 'Apply Configuration'. Lampu indikator jaringan berkedip liar sejenak, lalu stabil menjadi hijau terang. Dia membuka browser, mengetikkan alamat situs berita acak. Halaman itu muncul seketika. Dia mencoba tes kecepatan internet. Angkanya kembali normal, bahkan sedikit lebih cepat dari biasanya.

Tepat jam sepuluh, telekonferensi Pak Basuki dimulai tanpa hambatan.

Setelah konferensi selesai, Pak Basuki memanggil Budi lagi. "Kerja bagus, Budi. Apapun yang kamu lakukan, berhasil." Dia menyodorkan selembar kertas. "Ini, sebagai ucapan terima kasih."

Itu adalah voucher makan siang senilai lima puluh ribu rupiah di kantin karyawan.

Budi menerima voucher itu dengan perasaan campur aduk antara lega dan bingung. Dia melirik ke arah ruang server. Bau kemenyan dan tanah basah sudah hilang. Dia bertanya-tanya ke mana perginya si Babi Ngepet Digital. Mungkin mencari jaringan lain yang *firewall*-nya kurang waspada secara spiritual? Mungkin pindah ke departemen sebelah yang baru saja memasang Wi-Fi gratis tanpa *password*?

Dia kembali ke mejanya, membuka email, dan mulai mengetik laporan insiden. Dia memutuskan untuk melewati bagian tentang makhluk mitologi dan hanya menulis tentang "anomali trafik tak teridentifikasi yang berhasil diisolasi dan diblokir melalui rekonfigurasi *firewall* tingkat lanjut". Itu cukup dekat dengan kebenaran, setidaknya kebenaran yang bisa diterima oleh akal sehat korporat.

Saat dia menyeruput kopi instannya yang dingin, Budi merenung. Mungkin sudah saatnya Departemen Tiga mempertimbangkan pembentukan divisi baru: Pusat Operasi Jaringan Paranormal. Setidaknya itu akan membuat hari Selasa jadi sedikit lebih menarik.

---
**Illustration:** "A stressed Indonesian IT guy named Budi, wearing a batik shirt, frantically typing on a server rack keyboard in a dim, cramped server room. A faint, muddy piglet footprint is visible on the floor near him. In the background, subtly visible behind blinking server lights, is the tiny, shadowy silhouette of a miniature pig gnawing on a thick network cable. The overall mood is a mix of mundane office life and absurd supernatural interference, rendered in a slightly comical, exaggerated style."