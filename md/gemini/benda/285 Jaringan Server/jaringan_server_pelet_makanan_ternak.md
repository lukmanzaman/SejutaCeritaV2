# Operasi Pengkodean Unggas

## Sebuah Panggilan Tugas yang Agak Berbau

Budi Santoso menatap layar laptopnya dengan ekspresi yang biasanya hanya muncul ketika seseorang menyadari kopinya habis tepat saat *deadline* mendekat. Email terbaru di kotak masuknya berbunyi, "URGENT: Sinkronisasi Ayam Gagal Total - Butuh Bantuan Jaringan SEGERA!". Pengirimnya adalah Dr. Purnama Wibisono, seorang ilmuwan pangan visioner yang visi-visinya seringkali melampaui batas kewarasan dan anggaran kliennya. Budi menghela napas. Pekerjaan sebagai teknisi jaringan lepas membawanya ke tempat-tempat aneh, tapi peternakan ayam? Ini level baru dalam kategori "tidak tercantum dalam brosur karir".

Masalahnya, menurut email Dr. Purnama yang penuh jargon membingungkan tentang "optimalisasi throughput protein" dan "latensi pencernaan", sistem revolusioner "PeletNet 3000" miliknya mengalami kendala teknis parah. PeletNet 3000, sejauh yang Budi pahami dari penjelasan Dr. Purnama yang mirip kuliah fisika kuantum campur resep masakan, adalah pelet makanan ternak yang dirancang untuk... yah, terhubung ke internet. Entah bagaimana. Tujuannya adalah memantau kesehatan setiap ayam secara *real-time* melalui analisis data kotoran yang terhubung ke *cloud*. Budi curiga bagian "analisis kotoran" adalah alasan mengapa proyek ini berlokasi di peternakan Pak Bejo yang terpencil, bukan di laboratorium steril di Silicon Valley.

Dr. Purnama menyalahkan jaringan server lokal di peternakan Pak Bejo. Server itulah yang seharusnya mengumpulkan data dari... sensor pelet? Budi tidak yakin. Tugasnya adalah memastikan server itu berfungsi normal. Dengan berat hati, dan setelah memastikan asuransi kesehatannya mencakup tetanus dan gigitan unggas, Budi berangkat menuju Peternakan Unggas Jaya Sentosa.

## Kandang Ayam atau Pusat Data Alternatif?

Aroma khas peternakan menyambut Budi jauh sebelum ia melihat gerbangnya. Kombinasi amonia, tanah lembap, dan sesuatu yang tak terlukiskan yang hanya bisa disebut "esensi unggas terkonsentrasi". Di tengah halaman, berdiri Pak Bejo, seorang pria paruh baya dengan tatapan bijak yang biasanya hanya dimiliki oleh orang-orang yang sudah terlalu sering melihat ayam bertingkah aneh. Di sebelahnya, Dr. Purnama Wibisono, dengan jas lab putih bersih yang kontras dengan latar belakang berlumpur, tampak gelisah sambil mengetuk-ngetuk tabletnya.

"Ah, Pak Budi! Akhirnya!" sambut Dr. Purnama. "Situasinya kritis! Ayam-ayam ini... mereka tidak sinkron!"

Budi melirik ke arah kandang. Ayam-ayam itu tampak normal baginya. Mereka mematuk-matuk tanah, sesekali berkokok, dan umumnya melakukan hal-hal yang biasa dilakukan ayam. "Tidak sinkron bagaimana, Dok?" tanya Budi, mencoba terdengar profesional sambil menahan keinginan untuk menutup hidung.

"Lihat!" Dr. Purnama menunjuk dengan dramatis. "Mereka seharusnya membentuk formasi heksagonal sempurna saat jam makan siang untuk efisiensi penyerapan nutrisi PeletNet! Tapi lihat? Formasinya lebih mirip... trapesium ganjil! Dan kokokan pagi mereka? Terlambat 3,7 detik dari jadwal! Ini bencana data!"

Pak Bejo mendengus. "Ngaco ini dokter. Ayam ya ayam. Mana bisa disuruh baris kayak Paskibra. Ini pasti gara-gara pelet baru sampeyan itu. Rasanya aneh, kata si Jago." Pak Bejo menunjuk seekor ayam jantan besar yang tampak memandang Budi dengan curiga.

Budi memutuskan untuk mengabaikan potensi percakapan antarspesies dan fokus pada tugasnya. "Di mana servernya, Dok?"

Server itu ternyata diletakkan di sebuah gudang tua yang juga berfungsi sebagai tempat penyimpanan karung-karung PeletNet 3000. Ruangan itu panas, pengap, dan berdebu. Rak server sederhana berdiri di sudut, berdengung pelan, dikelilingi tumpukan karung pelet yang mengeluarkan aroma seperti vitamin basi dicampur serbuk gergaji. Budi membuka panel server. Secara fisik, semuanya tampak baik-baik saja, kecuali lapisan debu halus berwarna coklat muda yang menutupi setiap permukaan.

Namun, ketika ia memeriksa log sistem, alisnya terangkat. Pesan error-nya aneh. Bukan pesan standar seperti `Disk Full` atau `Network Timeout`, melainkan hal-hal seperti:
`WARN: Unexpected poultry-based packet collision detected.`
`INFO: Attempting to resolve MAC address conflict with entity identifying as 'Gallus gallus domesticus'.`
`ERROR 418: I'm a teapot (but my firmware thinks it's optimizing egg production).`
`FATAL: Chicken Algorithm Overflow. System reverting to basic clucking protocol.`

"Ini..." Budi bergumam, "agak tidak biasa."

## Sebuah Pencerahan Beraroma Dedak

Dr. Purnama mondar-mandir di belakangnya. "Sudah saya bilang! Jaringannya bermasalah! Mungkin ada *interference* dari menara BTS di desa sebelah? Atau mungkin medan magnet bumi sedang tidak stabil?"

Pak Bejo, yang ikut masuk ke gudang, menimpali, "Atau mungkin ayamnya memang nggak suka disuruh pakai internet, Dok. Mereka lebih suka gosip sama bebek di empang sebelah."

Budi mengabaikan keduanya. Dia mulai curiga. Log error ini muncul secara sporadis, tapi tampaknya berkorelasi dengan jadwal pemberian makan ayam. Dia membuka salah satu karung PeletNet 3000. Peletnya kecil-kecil, berwarna coklat kusam, dan memiliki bau yang... aneh. Dia teringat sesuatu dari email Dr. Purnama yang dia abaikan – bagian tentang "komponen bio-aktif berbasis jamur langka" untuk meningkatkan konektivitas neural unggas. Kedengarannya seperti omong kosong pemasaran saat itu, tapi sekarang...

"Dok," kata Budi pelan, "Komponen bio-aktif di pelet ini... jamur apa persisnya?"

Wajah Dr. Purnama berseri-seri. "Ah, itu rahasia dagang! Tapi intinya, jamur *Mycelium Computans*, hanya tumbuh di gua vulkanik terpencil di Sulawesi. Sangat efektif memodulasi sinapsis unggas agar responsif terhadap sinyal data frekuensi rendah!"

Budi menatap Dr. Purnama, lalu ke tumpukan pelet, lalu ke log error di layarnya. Sebuah ide gila, namun sangat masuk akal dalam konteks absurd ini, mulai terbentuk. "Frekuensi rendah... seperti... Bluetooth?"

"Kurang lebih!" kata Dr. Purnama bangga. "Kami memodifikasinya agar kompatibel dengan protokol IoT standar 802.15.4, tapi dengan sentuhan bio-elektrik!"

*Astaga*, batin Budi. Bukan servernya yang bermasalah. Ayam-ayam itu sendiri! Pelet itu, dengan jamur anehnya, entah bagaimana mengubah sistem saraf ayam menjadi semacam antena biologis. Mereka tidak sengaja menangkap dan mencoba memproses sinyal Wi-Fi dan Bluetooth dari *router* di gudang dan perangkat lain di sekitarnya. Mereka mencoba "menyinkronkan" diri, bukan ke *cloud* Dr. Purnama, tapi ke jaringan lokal Pak Bejo!

Formasi aneh itu bukan kesalahan data, tapi upaya ayam meniru topologi jaringan mesh. Kokokan yang tidak sinkron adalah *handshake* protokol yang gagal. Pesan error `I'm a teapot`? Mungkin server itu mencoba berkomunikasi dengan ayam yang secara keliru mengidentifikasi dirinya sebagai perangkat IoT lain – mungkin *smart kettle* milik istri Pak Bejo.

"Pak Bejo," kata Budi, suaranya datar karena kelelahan mental. "Punya pelet yang lama?"

## Solusi Analog untuk Masalah Digital-Biologis

Solusinya ternyata jauh lebih sederhana daripada *reboot* server atau *debugging firmware*. Budi, dengan bantuan Pak Bejo, mengganti PeletNet 3000 dengan pelet jagung biasa yang membosankan. Dr. Purnama protes keras, mengomel tentang hilangnya data berharga dan potensi publikasi ilmiah.

Dalam beberapa jam, keajaiban terjadi. Ayam-ayam itu berhenti mencoba membentuk formasi geometris. Kokokan mereka kembali normal dan tidak teratur. Mereka kembali mematuk-matuk tanah tanpa tujuan yang jelas, tampak lega karena tidak lagi dibebani tugas komputasi yang rumit. Log server kembali normal, hanya melaporkan aktivitas membosankan seperti *ping* dan *update* waktu.

Dr. Purnama akhirnya tenang, meskipun sedikit kecewa. "Yah," katanya sambil mencatat di tabletnya, "Setidaknya ini membuktikan potensi antarmuka bio-digital. Mungkin perlu sedikit penyesuaian pada algoritma jamurnya."

Budi dibayar – dengan tambahan "bonus bahaya biologis tak terduga" – dan segera meninggalkan peternakan itu, bersumpah akan memeriksa ulang setiap email pekerjaan sebelum menerimanya. Dalam perjalanan pulang, dia berhenti di warung sate. Dia memesan sate kambing. Untuk sementara waktu, dia merasa tidak nafsu makan unggas. Di suatu tempat di peternakan Pak Bejo, seekor ayam jantan besar menatap matahari terbenam, mungkin merenungkan singkatnya karirnya di dunia teknologi informasi.

---
**Illustration:** "A slightly panicked IT guy in a dirty polo shirt stands inside a dusty barn, holding a network cable with a confused expression, looking at a group of chickens arranged in a perfect Wi-Fi signal symbol shape on the barn floor. One chicken in the front wears a tiny tinfoil hat. The server rack in the corner has chickens roosting on it. The style is quirky, detailed cartoon reminiscent of low-budget sci-fi illustrations."