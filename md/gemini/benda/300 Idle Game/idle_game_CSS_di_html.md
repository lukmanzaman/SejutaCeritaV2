# Markup yang Menganggur Namun Produktif

## Episode Awal Keanehan Cascading

Bambang Sulistyo adalah seorang pria yang hidupnya didedikasikan untuk ketertiban. Bukan ketertiban dalam arti kamar rapi atau jadwal terstruktur—Tuhannya tahu apartemennya lebih mirip zona bencana arkeologi digital dan jadwalnya sefleksibel jeli yang lupa dimasukkan kulkas. Ketertiban yang Bambang puja adalah ketertiban dalam Kode. Khususnya, Cascading Style Sheets, atau CSS. Baginya, CSS adalah puisi; setiap properti adalah kata, setiap selector adalah bait, dan indentasi yang sempurna adalah irama yang menenangkan jiwa.

Maka, bisa dibayangkan betapa dunianya jungkir balik ketika puisi digitalnya mulai menulis ulang dirinya sendiri dengan gaya yang lebih mirip grafiti remaja hormonal daripada soneta Shakespeare.

Semuanya dimulai pada Selasa pagi yang biasa-biasa saja, yang ditandai dengan kopi yang terlalu pahit dan email dari klien terbaru Bambang, sebuah perusahaan rintisan yang menjual—dan ini benar—peluit anjing ultrasonik yang diklaim bisa melatih anjing untuk membuatkan Anda teh. Situs web mereka, mahakarya minimalis rancangan Bambang, tiba-tiba menunjukkan anomali.

"Pak Bambang," bunyi email itu, "Tombol 'Pesan Peluit Sekarang!' kami... agak... ekspansif?"

Bambang membuka situs itu. Tombol yang dimaksud, yang seharusnya berukuran sopan dan berwarna biru menenangkan (#3498db), kini membengkak hingga memenuhi separuh layar, berdenyut pelan dengan warna magenta yang menyilaukan mata (#ff00ff). Di atasnya, teksnya berubah menjadi "PESAAAAN SEKARAAAAANG ATAU ANJING ANDA AKAN BELAJAR MEMBUAT KOPI INSTAN!".

"Aneh," gumam Bambang, jemarinya sudah menari di atas keyboard, membuka *developer tools*. Dia memeriksa CSS-nya. Properti `width`, `height`, dan `background-color` untuk `#orderButton` tampak normal di file `style.css`-nya. Tapi di *computed styles* peramban, nilainya benar-benar kacau, seolah-olah angkanya dilempar dadu oleh dewa kekacauan yang sedang iseng.

Dia 'memperbaiki' masalah itu dengan menambahkan `!important` di beberapa tempat—sebuah tindakan yang bagi puritan CSS setara dengan mencoret-coret Mona Lisa pakai spidol—dan me-refresh halaman. Tombol itu kembali normal. Untuk sesaat. Lima menit kemudian, email lain datang. Kali ini dari bagian *footer*.

"Pak Bambang, ada tulisan aneh di bagian bawah situs kami. 'Menambang BitPiksel +0.00001/detik'? Apa itu bagian dari strategi SEO baru?"

Bambang memeriksa lagi. Benar saja, di bawah hak cipta, ada teks kecil berkedip-kedip. Itu tidak ada di HTML-nya. Itu tidak ada di CSS-nya. Itu muncul begitu saja, seperti jamur setelah hujan atau politisi saat musim pemilu.

## Progresi yang Tak Diundang

Hari-hari berikutnya menjadi spiral kewarasan yang menurun bagi Bambang. Setiap kali dia memperbaiki satu 'bug' visual, dua lagi muncul di tempat lain. Elemen `<div>` dengan kelas `.testimonial-container` mulai mendapatkan `border` yang semakin tebal setiap jam, berubah warna dari hitam solid menjadi gradasi pelangi yang norak, seolah sedang mengikuti audisi untuk kostum disko.

Warna latar situs, `#f0f0f0` (abu-abu netral yang membosankan tapi aman), mulai bergeser perlahan. `#f0f0f1`, lalu `#f0f1f1`, lalu `#f1f1f1`. Perubahannya nyaris tak terlihat, tetapi Bambang, dengan mata elangnya untuk detail piksel, melihatnya. Rasanya seperti situs itu sedang... *grinding*. Mengumpulkan sesuatu. Mungkin poin pengalaman? Atau mata uang dalam game yang tidak pernah dia setujui untuk dimainkan?

Dia mencoba segalanya. Membersihkan *cache* (seperti menyarankan minum air putih untuk patah tulang). Memeriksa *malware* (servernya sebersih peluit anjing ultrasonik yang baru dipoles). Bahkan menelepon penyedia hostingnya, yang memberinya jawaban standar yang menenangkan sekaligus tidak berguna: "Sudah coba di-restart, Pak?"

Frustrasi, Bambang mulai berbicara pada kodenya. "Ayolah, `div.container`," rengeknya pada layar pukul tiga pagi, ditemani secangkir kopi dingin dan sisa remah biskuit. "Kenapa `padding`-mu bertambah 0.1px setiap lima menit? Apa yang kau coba capai dalam hidup ini? Apakah kau bercita-cita menjadi *margin*?"

Tidak ada jawaban, tentu saja, kecuali dengungan samar dari komputernya dan suara tetangga sebelah yang sepertinya sedang berlatih opera sambil menyedot debu.

Di forum developer online, sarannya bervariasi dari yang masuk akal ("Periksa *script* JavaScript pihak ketiga") hingga yang absurd ("Mungkin situs Anda dihuni hantu digital? Coba taburkan garam di sekitar server"). Seseorang bahkan menyarankan bahwa ini adalah fitur baru dari pembaruan peramban terbaru, semacam "CSS Evolusioner" yang beradaptasi secara otomatis. Bambang menutup tab itu dengan sedikit jijik.

## Penemuan Skrip Terlupakan

Titik baliknya datang ketika Bambang, dalam keputusasaan total, memutuskan untuk meninjau *semua* kode yang pernah dia unggah ke server klien. Termasuk file-file lama di direktori `/arsip/eksperimen_gagal/jangan_dibuka/serius_lupakan_saja/`. Di sanalah dia menemukannya: sebuah file JavaScript bernama `idleDomCraft.js`.

Ingatannya samar-samar kembali. Bertahun-tahun lalu, terinspirasi oleh gelombang *idle games* yang adiktif, Bambang pernah iseng membuat prototipe *game* di mana pemain 'meningkatkan' elemen DOM di halaman web. Klik tombol untuk menambah `font-size`. Tunggu *timer* untuk menambah `border-radius`. Beli *upgrade* untuk mengubah `background-color` secara otomatis. Itu adalah proyek akhir pekan yang konyol, ditinggalkan begitu saja setelah dia menyadari betapa tidak bergunanya itu.

Entah bagaimana, dalam salah satu sesi pemindahan file larut malam yang didorong kafein, `idleDomCraft.js` ini ikut terunggah ke server klien. Dan yang lebih buruk, *script* itu tidak dirancang untuk berhenti. Ia terus berjalan di latar belakang, tanpa antarmuka pengguna, diam-diam memanipulasi properti CSS dari elemen-elemen acak di halaman, mensimulasikan progresi *idle game* yang tak berkesudahan.

Tombol yang membesar? Itu adalah *upgrade* 'Ukuran Tombol Maksimal'. Perubahan warna latar? Itu *resource gathering* pasif. *Border* pelangi? Itu *item* kosmetik langka yang 'ditemukan' secara acak. Dan 'BitPiksel' di *footer*? Itu mata uang dalam *game* yang terlupakan itu.

CSS-nya tidak rusak. CSS-nya tidak berhantu. CSS-nya hanya... bermain *idle game*. Dengan sangat, sangat serius.

## Resolusi yang Mengejutkan (dan Sedikit Menguntungkan)

Bambang, dengan campuran lega dan ngeri, siap untuk menghapus *script* terkutuk itu dan mengakhiri mimpi buruk CSS-nya. Tapi sebelum dia bisa menekan tombol `Delete`, teleponnya berdering. Itu kliennya.

"Pak Bambang! Jenius!" seru suara di seberang sana, terdengar sangat antusias. "Kami tidak tahu apa yang Anda lakukan, tapi situs kami viral! Orang-orang menyukainya! Mereka bilang ini 'interaktif', 'evolusioner', 'pengalaman web paling aneh tapi bikin ketagihan'! Tombol raksasa itu jadi meme! Pelanggan baru berdatangan! Mereka pikir 'BitPiksel' itu semacam *cryptocurrency* baru yang kami luncurkan!"

Bambang terdiam. Situs yang rusak, hasil dari kemalasan dan kecerobohan bertahun-tahun lalu, kini dianggap sebagai puncak inovasi pemasaran digital? Dunia jelas sudah gila. Atau mungkin hanya industri teknologi. Sulit dibedakan akhir-akhir ini.

"Eh... ya," jawab Bambang, mencoba terdengar seolah dia tahu apa yang dia lakukan selama ini. "Itu... uh... *Gamifikasi Dinamis Berbasis Algoritma Progresif*. Bagian dari Paket Platinum kami."

"Luar biasa! Teruskan kerja bagus Anda!" Klien menutup telepon, meninggalkan Bambang menatap layar dengan `idleDomCraft.js` yang masih terbuka.

Dia punya pilihan. Menjadi pahlawan kode yang memulihkan ketertiban, atau menjadi oportunis jenius (atau penipu, tergantung sudut pandang) yang mengklaim kekacauan acak sebagai fitur brilian.

Bambang menghela napas panjang, lalu membuka kembali `idleDomCraft.js`. Mungkin dia bisa menambahkan beberapa *upgrade* baru? Seperti... mengubah kursor menjadi anjing kecil yang menggonggong setiap kali BitPiksel 'ditambang'? Potensinya tak terbatas. Dan yang terpenting, klien akan membayarnya. Ketertiban itu bagus, tapi tagihan sewa juga perlu dibayar. Kadang-kadang, markup yang menganggur bisa menjadi sangat produktif.

---
**Illustration:** "A frantic-looking web developer, Bambang, sitting in a messy room lit only by his multiple monitors, staring in horror at a website on the main screen where a giant pulsating magenta button screams 'PESAAAAN SEKARAAAAANG!', a div element is wrapped in an absurdly thick, rainbow-colored border, and tiny text at the bottom flashes 'Mining BitPixels +0.00001/sec'. Coffee cups litter the desk."