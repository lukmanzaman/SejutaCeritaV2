# Deklarasi Kekacauan Terstruktur di Dasar Laut

## Tentang Formulir, Insang, dan Kebijakan Margin Bawah

Di sudut paling berdebu dari gedung pemerintahan yang paling tidak penting—Departemen Kelautan dan Penataan Estetika Pantai (DKPEP)—duduklah seorang pria bernama Agus Purnomo. Agus bukanlah pahlawan. Dia bahkan bukan karakter sampingan yang menarik. Dia adalah tipe pria yang fotonya di kartu identitas terlihat lebih bersemangat daripada dirinya yang asli. Tugas utamanya adalah memastikan bahwa formulir pengajuan cuti memiliki margin yang benar (1 inci di semua sisi, kecuali hari Selasa ketiga setiap bulan ganjil, di mana margin kiri harus 1.2 inci karena alasan historis yang tak seorang pun ingat tapi semua orang patuhi).

Suatu Senin pagi yang sama kelabunya dengan Senin pagi lainnya, Agus menerima memo. Memo itu tidak dicetak di kertas biasa. Ia dicetak di atas sejenis polimer semi-transparan yang diklaim ramah lingkungan tapi berbau samar seperti ikan basi dan ambisi yang gagal. Memo itu berasal dari Kepala Bidang Inovasi Estetika Bawah Laut, Bapak Haryono Wicaksono, seorang pria yang percaya bahwa alam semesta akan jauh lebih baik jika dijalankan dengan prinsip-prinsip spreadsheet yang rapi.

Memo itu berjudul: "Inisiatif Koral Terstruktur: Penerapan Prinsip Cascading Style Sheets untuk Harmonisasi Visual Terumbu Karang Nasional (Proyek CSS-Laut V.1.0)".

Agus membacanya tiga kali. Pertama kali, otaknya menolak memproses kombinasi kata-kata tersebut. Kedua kali, dia curiga itu adalah lelucon rumit dari departemen sebelah (Departemen Pemantauan Pasang Surut dan Keluhan Camar). Ketiga kali, dia menyadari dengan ngeri bahwa ini serius. Proyek ini bertujuan untuk "menstandardisasi" tampilan terumbu karang di beberapa lokasi percontohan menggunakan prinsip-prinsip CSS. Ya, *Cascading Style Sheets*. Untuk batu karang. Di dasar laut.

## Spesifikasi Gaya untuk Spesies yang Tidak Peduli

Seminggu kemudian, Agus menemukan dirinya duduk dalam rapat yang terasa lebih lama dari usia geologis beberapa karang yang akan mereka "rapikan". Bapak Haryono mempresentasikan slide demi slide yang menampilkan diagram karang otak dengan anotasi seperti `border-radius: 50%;` dan karang tanduk rusa dengan `padding-left: 15px; /* Untuk ruang gerak ikan badut */`.

"Intinya," kata Bapak Haryono, menunjuk sebuah diagram karang meja yang diberi label `display: table; width: 100%;`, "adalah keteraturan. Estetika. Bayangkan sebuah terumbu karang di mana setiap elemen visual tertata rapi, warnanya terkoordinasi, dan tata letaknya responsif terhadap arus laut! Ini akan merevolusi pariwisata bahari!"

Seseorang di sudut ruangan (mungkin dari divisi audit internal yang selalu curiga) bertanya dengan suara ragu, "Tapi, Pak... bagaimana kita... *menerapkan* ini? Maksud saya, karang kan... tumbuh?"

Bapak Haryono tersenyum, senyum seseorang yang baru saja menemukan tombol 'undo' untuk kekacauan alam semesta. "Ah, detail teknis! Tim lapangan kita akan dilengkapi dengan 'Alat Aplikasi Gaya Presisi'. Semacam kombinasi antara alat ukir laser mini, pistol cat berbasis alga yang ramah lingkungan, dan tentu saja, pita pengukur tahan air."

Agus, yang ditunjuk sebagai Manajer Proyek Lapangan (gelar yang terdengar jauh lebih penting daripada kenyataan bahwa dia hanya akan memastikan para penyelam mengisi formulir laporan harian dengan benar), merasakan firasat buruk yang terasa seperti menelan air laut saat mencoba minum teh.

## Implementasi: Ketika `#FFFFFF` Bertemu Lumpur

Lokasi percontohan pertama adalah sebuah gugusan karang kecil di lepas pantai Pulau Antah Berantah, sebuah pulau yang namanya saja sudah menyiratkan bahwa tidak ada yang benar-benar peduli apa yang terjadi di sana. Tim penyelam, dipimpin oleh seorang mantan instruktur selam bernama Slamet yang lebih banyak berkomunikasi dengan geraman daripada kata-kata, dilengkapi dengan tablet tahan air yang menampilkan "stylesheet" untuk area tersebut.

Hari pertama adalah bencana kecil yang bisa diprediksi. Penyelam pertama, mencoba menerapkan `margin-bottom: 5cm;` pada dua koloni karang jamur, secara tidak sengaja mematahkan salah satunya. Formulir insiden harus diisi (rangkap tiga, tentu saja). Penyelam kedua, berusaha mengecat sebuah karang otak dengan warna `#F0E68C` (Khaki Pucat Standar DKPEP), malah membuat marah seekor belut moray yang tampaknya memiliki preferensi warna yang berbeda dan memutuskan untuk menyatakan ketidaksetujuannya dengan cara yang sangat... menggigit.

Agus, mengamati dari atas kapal melalui monitor bawah air yang gambarnya lebih banyak noise daripada tayangan TV rusak, merasa pusing. Dia mencoba menghubungi Bapak Haryono melalui radio satelit.

"Pak, ada sedikit... *ketidaksesuaian implementasi* di lapangan," lapor Agus hati-hati.

"Ketidaksesuaian?" suara Bapak Haryono terdengar tajam. "Apakah properti `z-index` tidak berfungsi? Pastikan elemen latar depan memiliki nilai yang lebih tinggi! Dan jangan lupa gunakan `!important` jika ada gaya bawaan karang yang menolak dioverride!"

Agus tidak tahu bagaimana menjelaskan bahwa masalahnya bukan pada `z-index`, melainkan pada fakta bahwa mereka mencoba menerapkan aturan penataan website pada ekosistem hidup yang kompleks dan sama sekali tidak peduli pada konsep `padding` atau `hex codes`.

## Debugging Ekosistem

Hari-hari berikutnya tidak lebih baik. Upaya untuk membuat formasi karang staghorn sesuai dengan `float: left;` mengakibatkan kekacauan arus mikro yang membuat plankton berputar-putar seperti di pesta dansa yang buruk. Alat ukir laser mini, yang seharusnya digunakan untuk "menghaluskan tepi" karang agar sesuai `border-style: solid;`, ternyata menarik perhatian sekelompok ikan buntal yang penasaran dan mulai menganggap sinar laser itu sebagai mainan baru, memantulkannya ke segala arah, termasuk ke arah pantat selam salah satu penyelam.

Puncaknya adalah ketika tim mencoba menerapkan skema warna komplementer pada sebuah area anemon laut. Sesuai stylesheet: anemon di kiri harus berwarna `#FF7F50` (Coral standar) dan di kanan `#6495ED` (Cornflower Blue). Tentu saja, anemon tidak bisa dicat. Jadi, tim menggunakan lampu LED berwarna yang ditanam di dasar laut. Hasilnya? Ikan-ikan badut yang tinggal di anemon itu menjadi sangat bingung. Mereka mulai berenang zig-zag, menabrak karang, dan beberapa bahkan terlihat mencoba bersembunyi di dalam spons laut, yang jelas-jelas melanggar aturan `habitat-specificity: required;` (meskipun aturan itu mungkin hanya ada di kepala Bapak Haryono).

Slamet, sang kepala penyelam, akhirnya naik ke permukaan, melepaskan maskernya, dan menyatakan dengan geraman paling ekspresif yang pernah Agus dengar, "Ini. Gila." Dia kemudian menyerahkan tablet stylesheet kepada Agus, yang layarnya sekarang menampilkan pesan error aneh: `Error 404: Common Sense Not Found`. Anehnya, pesan error itu tampak ditulis dengan font Comic Sans.

## Resolusi yang Tidak Terduga (atau Mungkin Tidak)

Proyek CSS-Laut V.1.0 diam-diam dihentikan seminggu kemudian. Laporan resmi menyebutkan "tantangan teknis yang tidak terduga" dan "perlunya kajian ulang metodologi". Tidak disebutkan tentang belut moray yang marah, ikan badut yang disorientasi, atau pesan error Comic Sans di dasar laut.

Bapak Haryono dipromosikan ke posisi baru: Kepala Divisi Penamaan Awan dan Standardisasi Formasi Cirrus. Dia tampak cukup bahagia di sana.

Agus Purnomo kembali ke mejanya, ke formulir cuti dan margin yang bisa diprediksi. Namun, sesuatu telah berubah. Kadang-kadang, ketika melihat kode CSS di layar komputernya (dia mengambil kursus web desain online di malam hari, ironisnya), dia akan membayangkan seekor kepiting mencoba menyesuaikan `padding`-nya atau sekelompok ikan sersan mayor berdebat tentang `font-family` terbaik untuk pola sisik mereka. Dan dia akan tersenyum tipis, senyum seseorang yang telah melihat absurditas murni dan selamat untuk menceritakannya, meskipun tidak ada yang akan percaya.

Di dasar laut lepas pantai Pulau Antah Berantah, batu karang terus tumbuh, berantakan, tidak terstruktur, dan sama sekali tidak peduli pada Cascading Style Sheets. Dan entah bagaimana, itu terasa sangat benar. Seekor ikan badut, yang baru pulih dari kebingungan warna, berenang santai melewati anemonnya, mungkin merenungkan betapa anehnya dunia di atas sana yang mencoba memaksakan `border-radius` pada segala sesuatu.

---
**Illustration:** "A bewildered scuba diver underwater, holding a dripping waterproof tablet displaying CSS code (`coral { color: #FA8072 !important; }`), while trying to 'apply' the style with a tiny paintbrush to an indifferent brain coral. Around him, clownfish are swimming erratically in zig-zags near brightly colored (but unnatural looking LED-lit) sea anemones. A grumpy moray eel peeks out from a rock nearby, looking disapprovingly at the diver's color choices. The overall mood is chaotic, colorful, and comically absurd."