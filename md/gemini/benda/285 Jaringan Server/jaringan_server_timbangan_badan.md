# Skala Bencana Digital

## Kebijakan Berat di InfoLabil Tech

InfoLabil Tech bukanlah jenis perusahaan yang namanya akan Anda ingat setelah membacanya tiga kali, kecuali jika Anda kebetulan bekerja di sana, dalam hal ini Anda mungkin mencoba melupakannya setiap malam Jumat dengan bantuan minuman beralkohol kadar sedang. Perusahaan ini bergerak di bidang… yah, sesuatu yang melibatkan data, cloud, dan kata kunci populer lainnya yang terdengar mengesankan di brosur tapi sulit dijelaskan kepada nenek Anda. Yang lebih penting, InfoLabil Tech dipimpin oleh seorang CEO bernama Pak Prapto, seorang pria yang keyakinannya pada korelasi antara indeks massa tubuh karyawan dan pendapatan kuartalan perusahaan hanya bisa disaingi oleh keyakinannya pada warna keberuntungan kemejanya (selalu biru langit pada hari Selasa).

Kebijakan terbaru Pak Prapto, yang diumumkan melalui memo internal sepanjang empat halaman dengan diagram pai yang membingungkan, adalah pemasangan "Stasiun Kesejahteraan Terpadu" di lobi utama. Stasiun ini, pada dasarnya, adalah sebuah timbangan badan digital mengkilap dengan layar sentuh yang lebih besar dari yang diperlukan dan konektivitas Wi-Fi yang tidak diminta siapa pun. Setiap karyawan *dihimbau keras* (baca: diwajibkan secara halus) untuk menimbang diri setiap pagi. Hasilnya, menurut memo itu, akan "dianonimkan dan diagregasi untuk analisis tren kesehatan perusahaan secara holistik". Tidak ada yang tahu apa artinya itu, tapi kedengarannya cukup mengganggu privasi untuk membuat semua orang tidak nyaman.

Budi Santoso, Teknisi Jaringan Senior sekaligus Kepala Departemen "Biar Saya Saja yang Kerjakan", memandang memo itu dengan tatapan mata lelah yang hanya bisa dihasilkan oleh kombinasi tiga malam tanpa tidur, tujuh liter kopi hitam, dan kesadaran bahwa printer jaringan di lantai tiga masih mencetak halaman kosong secara acak. "Analisis tren kesehatan holistik," gumamnya pada monitornya yang berkedip-kedip. "Paling-paling kita cuma bakal tahu siapa yang kebanyakan makan gorengan pas makan siang."

## Anomali Kecepatan Siput Kuantum

Seminggu setelah Stasiun Kesejahteraan Terpadu mulai beroperasi—dan secara aktif dihindari oleh sebagian besar karyawan kecuali Schrödinger, kucing kantor semi-liar yang tampaknya menikmati sensasi angka-angka berubah di layar—masalah dimulai. Bukan masalah moral atau etika tentang pengawasan berat badan, tapi masalah yang jauh lebih konkret dan jauh lebih mengganggu bagi Budi: jaringan perusahaan mulai melambat.

Awalnya hanya gangguan kecil. Email butuh beberapa detik ekstra untuk terkirim. Halaman intranet memuat dengan keengganan seorang remaja yang disuruh merapikan kamar. Tapi dalam 48 jam, situasinya memburuk secara eksponensial. Mengunduh lampiran 1MB terasa seperti mencoba menyedot semangka melalui sedotan kopi. Akses ke server utama menjadi latihan kesabaran yang bisa membuat seorang biksu Zen mempertanyakan pilihan karirnya.

"Ini pasti serangan DDoS!" seru Joko, teknisi junior yang antusiasmenya hanya dilampaui oleh ketidakpahamannya tentang cara kerja jaringan. "Atau mungkin peretas dari Korea Utara mencoba mencuri data resep rahasia kantin kita!"

Budi menghela napas panjang, aroma kopi basi menguar dari pori-porinya. "Joko, satu-satunya resep rahasia kantin kita adalah 'tambahkan lebih banyak micin'. Dan kalaupun ada serangan DDoS, *firewall* kita seharusnya sudah berteriak seperti ditusuk garpu panas."

Mereka memeriksa log *firewall*. Hening. Mereka memeriksa lalu lintas eksternal. Normal, kecuali lonjakan trafik ke situs video kucing yang biasa terjadi setiap jam makan siang. Mereka bahkan memeriksa kabel-kabel fisik, sebuah tugas yang melibatkan merangkak di bawah meja yang penuh remah keripik dan kabel kusut yang tampak seperti spaghetti karya seniman abstrak yang sedang depresi. Tidak ada yang aneh. Server itu sendiri tampak sehat, meskipun sedikit hangat, seperti anjing golden retriever yang baru saja berlari mengejar tupai imajiner.

Pak Prapto, tentu saja, punya teorinya sendiri. "Ini pasti karena produktivitas menurun!" katanya dalam rapat darurat yang diadakan di ruang rapat yang terlalu dingin. "Lihat data timbangan minggu lalu? Rata-rata berat badan naik 0,2 kilogram! Ini jelas mempengaruhi kecepatan sinapsis otak dan, akibatnya, kecepatan jaringan! Kita perlu program detoks jus kolektif!"

Budi menahan keinginan untuk membenturkan kepalanya ke meja proyeksi. "Pak, dengan segala hormat, saya cukup yakin serat optik tidak peduli dengan kadar kolesterol kita."

## Petunjuk di Tempat yang Salah

Setelah tiga hari yang terasa seperti tiga minggu di dimensi lain di mana waktu berjalan mundur dan semua orang berbicara dalam bahasa pemrograman COBOL, Budi mencapai titik putus asa. Dia telah mencoba me-reboot setiap server, switch, dan router di gedung itu. Dia telah menjalankan setiap perangkat lunak diagnostik yang dia tahu. Dia bahkan sempat mempertimbangkan untuk melakukan ritual pengusiran roh jahat digital menggunakan dupa dan mantra dari buku manual Linux kuno.

Duduk di depan konsolnya pada pukul tiga pagi, dengan mata merah dan pikiran yang berkeliaran di antara keinginan untuk tidur dan keinginan untuk membakar seluruh infrastruktur IT perusahaan, Budi tanpa sadar menelusuri log lalu lintas internal yang paling membosankan. Baris demi baris data mengalir monoton. Alamat IP dari departemen Akuntansi berkomunikasi dengan server database. Server HR mengirim email pengingat ulang tahun. Komputer di lobi… tunggu sebentar.

Ada satu alamat IP lokal, yang tidak terdaftar di inventaris mana pun, yang terus-menerus mengirimkan paket data kecil ke server utama. Sangat kecil, hanya beberapa byte setiap kali. Tapi frekuensinya luar biasa. Setiap detik. Tanpa henti. Seperti ketukan nyamuk digital yang gigih di gendang telinga jaringan.

"192.168.1.237…" gumam Budi. "Alamat IP ini seharusnya tidak ada. Ini range DHCP untuk tamu, tapi tidak ada tamu yang terhubung saat ini." Rasa ingin tahu yang samar, seperti percikan api di tumpukan jerami kelelahan, mulai menyala. Dia melacak lokasi fisik alamat IP itu berdasarkan port switch tempatnya terhubung. Port 37, Switch Lantai Dasar, kluster B. Itu… di dekat lobi. Sangat dekat dengan…

Oh tidak.

Budi bangkit dengan energi baru yang didorong oleh firasat buruk. Dia setengah berlari, setengah tersandung menuju lobi, melewati potret-potret karyawan teladan yang tersenyum kaku dan tanaman plastik yang mengumpulkan debu. Di sana, berdiri megah di bawah sorotan lampu neon, adalah Stasiun Kesejahteraan Terpadu. Timbangan badan sialan itu.

Di bagian belakang timbangan, tersembunyi di balik panel plastik yang rapi, ada sesuatu yang seharusnya tidak ada di sana: sebuah port Ethernet dengan kabel jaringan yang terhubung rapi dan menghilang ke dalam dinding.

## Wahyu Berat dan Ringan

Dengan tangan gemetar karena campuran kafein, kurang tidur, dan kengerian yang membuncah, Budi mencabut kabel jaringan itu. Terdengar bunyi 'klik' yang memuaskan, seolah-olah alam semesta digital baru saja menghela napas lega.

Dia kembali ke ruang server. Keajaiban. Grafik lalu lintas jaringan di monitornya yang tadinya menyerupai grafik EKG pasien serangan jantung, kini mulai tenang, turun drastis seperti harga saham perusahaan dot-com yang terlalu ambisius. Kecepatan jaringan kembali normal. Email terkirim seketika. Halaman intranet terbuka dengan gesit. Video kucing di server lokal bisa di-streaming dalam resolusi 4K tanpa buffering.

Penyebabnya? Timbangan badan itu. Rupanya, vendor yang memasangnya, dalam upaya 'inovasi' yang salah arah, telah mengkonfigurasinya untuk mengirim data berat badan setiap kali ada perubahan—sekecil apa pun, termasuk getaran lantai atau Schrödinger yang melompat naik turun—langsung ke server utama melalui jaringan kabel, *setiap detik*. Bukan melalui Wi-Fi seperti yang tertera di brosur. Dan bukan data agregat anonim, tapi data mentah lengkap dengan timestamp presisi nanodetik. Selama seminggu penuh, server utama InfoLabil Tech tanpa sadar telah dibanjiri oleh tsunami data berat badan yang tidak berguna, menyumbat pipa digital perusahaan seperti lemak jenuh menyumbat arteri.

Keesokan paginya, Budi menjelaskan temuannya kepada Pak Prapto. Sang CEO tampak bingung. "Jadi… timbangannya terlalu efisien? Bukankah itu bagus?"

"Pak," kata Budi, dengan kesabaran yang dipinjam dari santo pelindung para teknisi IT, "timbangan itu mengirim data berat kucing kita ke server ribuan kali sehari. Itu bukan efisiensi, itu kegilaan digital."

Pak Prapto mengerutkan kening. "Tapi bagaimana dengan program kesehatan holistik kita?"

"Mungkin kita bisa mulai dengan menyediakan kopi yang layak diminum?" saran Budi, sebelum memutuskan dia benar-benar butuh libur. Sangat panjang. Dan mungkin timbangan analog tua yang bagus di rumah.

---
**Illustration:** "A frantic IT technician, looking utterly sleep-deprived with messy hair and coffee stains on his shirt, yanking a network cable out of the back of a ridiculously sleek, futuristic-looking bathroom scale standing in a brightly lit office lobby. A confused-looking cat (Schrödinger) is sitting on the scale, watching the technician with detached curiosity. Network traffic graphs displayed on a nearby monitor are dramatically plummeting from chaotic spikes to a flat line. The overall style should be humorously chaotic and slightly surreal."