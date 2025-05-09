# Anomali Sayuran di Alam Digital

## Fenomena Sayuran Berpiksel

Bramanto "Bram" Wiguna menganggap dirinya sebagai seniman digital, seorang arsitek dunia maya, seorang... yah, seorang programmer game indie yang tinggal di apartemen studio yang lebih mirip gudang kabel daripada tempat tinggal manusia. Karyanya yang paling monumental, setidaknya menurut brosur digital yang ia desain sendiri (lengkap dengan efek kilauan berlebihan), adalah "TaniVirtual 7: Edisi Kangkung Deluxe". Sebuah game simulasi pertanian yang diklaimnya memiliki "tingkat realisme sayuran yang belum pernah ada sebelumnya". Klaim yang sebenarnya hanya berarti ia menghabiskan tiga minggu untuk membuat tekstur kubis yang tampak sedikit lebih basah dari game simulasi pertanian lainnya.

Masalah mulai muncul pada suatu Selasa pagi yang cerah dan penuh potensi bug. Agnes Puspita, satu-satunya penguji beta Bram (yang bersedia dibayar dengan voucher kopi dan kesabaran tingkat dewa), mengirim email dengan subjek: "RE: Build 0.8.17b - ADA YANG ANEH DENGAN WORTELNYA (LAGI)."

Isi emailnya, seperti biasa, adalah campuran laporan teknis yang presisi dan sarkasme kering yang bisa membekukan lahar panas.

"Bram," tulisnya, "aku tidak tahu apa yang kau lakukan semalam – mungkin mencoba mengompilasi kode sambil juggling blender – tapi ada yang sangat, *sangat* salah. Pertama, beberapa aset berwarna hijau, terutama pagar kayu dan topi petani NPC bernama Pak Bejo, sekarang memiliki tekstur... aku tidak tahu bagaimana menjelaskannya... berserat? Seperti... seledri?"

Bram mengerutkan kening. Seledri?

"Kedua," lanjut email itu, "wortelnya. Aku menanam wortel di petak C-4. Normal. Aku menyiramnya. Normal. Tapi saat aku berbalik untuk mengambil pupuk kompos virtual, wortel itu... bergerak. Aku bersumpah, Bram, wortel itu bergeser sekitar tiga piksel ke kiri. Aku memeriksanya lagi, dan dia kembali ke posisi semula. Aku mencoba mereplikasinya, tidak berhasil. Tapi kemudian, tomat di petak sebelah mengeluarkan suara... *kriuk*. Bukan suara 'plop' matang yang kau program susah payah. Tapi *kriuk*. Seperti menginjak batang seledri kering."

Bram menghela napas. Ini pasti masalah rendering. Mungkin konflik antara library grafis baru yang ia coba implementasikan dengan shader sayuran kustomnya. "Dasar Agnes," gumamnya, "selalu melebih-lebihkan. Wortel bergerak? Suara kriuk? Mungkin dia kurang tidur atau kebanyakan minum kopi dari voucher itu."

Ia membalas email Agnes dengan singkat: "Tenang, Ag. Mungkin hanya glitch visual. Sedang kuperiksa bagian rendering hijaunya. Mungkin ada masalah alokasi memori untuk tekstur berserat. Soal wortel dan tomat, coba restart game & komputermu. Mungkin cache grafisnya error."

Namun, jauh di lubuk hatinya yang dipenuhi kafein dan kode yang belum selesai, Bram merasa sedikit gelisah. Tekstur seledri? Suara *kriuk*? Itu bukan jenis bug yang biasa muncul karena salah ketik titik koma.

## Investigasi Kode Kangkung

Hari-hari berikutnya berubah menjadi mimpi buruk debugging. Masalah seledri tidak hilang, malah bertambah parah. Laporan Agnes semakin panik dan semakin penuh dengan referensi sayuran batang itu.

"Bram! Sekarang giliran jagung! Teksturnya jadi hijau berserat aneh! Dan kalau aku klik untuk panen, game-nya *freeze* selama lima detik sambil mengeluarkan suara seperti orang mengunyah dengan mulut terbuka!"

"BRAM! BANTU! NPC Pak Bejo sekarang tidak mau bicara apa-apa kecuali 'Kriuk?' dan 'Apakah Anda punya saus kacang untuk ini?' Dan topinya benar-benar terlihat seperti seikat seledri raksasa sekarang!"

"OKE, INI SUDAH KELEWATAN BATAS! Aku baru saja membuka menu skor, dan alih-alih menampilkan poin pengalaman atau koin emas, yang muncul adalah 'Jumlah Batang Seledri Terkumpul: 7.349'! Aku bahkan belum pernah menanam SELEDRI di game ini!"

Bram mulai panik. Ini bukan lagi sekadar glitch visual. Ini adalah pemberontakan sayuran digital skala penuh. Ia memeriksa kodenya baris demi baris. Algoritma pertumbuhan tanaman, sistem inventaris, rendering engine, bahkan kode suara latar belakang kicau burung virtual ia periksa ulang, takut kalau-kalau ada fungsi `playSeledriCrunch()` yang nyasar. Tidak ada.

Log error game menunjukkan serangkaian pesan aneh yang tidak membantu: `Warning: Unexpected fibrous data stream detected at 0x7f8a2b...`, `Error: Vegetable logic matrix overflow - probable celery cascade.`, `Critical Failure: Auditory system attempting to parse 'kriuk' as valid sound event.`

"Ini tidak masuk akal!" teriak Bram pada monitornya, yang menampilkan kode berwarna-warni yang kini terasa mengejeknya. "Pasti ada yang salah dengan library pihak ketiga yang baru kuinstal! Library 'RealVegetableFeel V.2.1' itu! Pasti developernya diam-diam memasukkan easter egg seledri!"

Ia menghabiskan dua hari berikutnya mencoba menonaktifkan library itu, mengompilasi ulang seluruh proyek, dan mengorbankan waktu tidurnya demi mencari solusi di forum-forum pemrograman obskur. Hasilnya nihil. Bug seledri tetap ada, bahkan tampak semakin nyaman bercokol di dalam TaniVirtual 7.

Sementara itu, Agnes mulai mengiriminya foto-foto ruam merah di lengannya. "Aku bersumpah, Bram," tulisnya di email terakhir, "melihat begitu banyak seledri virtual ini memicu alergi seledriku di dunia nyata! Aku tidak tahu bagaimana caranya, tapi ini terjadi! Perbaiki ini dalam 24 jam, atau aku berhenti dan akan menuntutmu ganti rugi biaya krim anti-gatal!"

Situasinya genting. Satu-satunya penguji betanya mengancam mogok karena alergi virtual, game andalannya berubah menjadi salad digital yang kacau, dan ia mulai curiga bahwa secangkir kopi kelimanya pagi itu mungkin diam-diam diganti dengan jus seledri pekat oleh suatu kekuatan kosmik yang jahat.

## Konspirasi Batang Berair

Di tengah keputusasaannya, Bram teringat sesuatu yang tampak tidak relevan. Pak Kardiman, penjual sayur langganannya di pasar dekat apartemennya. Pak Kardiman adalah sosok eksentrik, selalu memakai topi bowler meskipun cuaca panas terik, dan gemar memberikan "wejangan berkebun" yang lebih terdengar seperti ramalan kiamat sayuran.

"Anak muda," kata Pak Kardiman minggu lalu sambil menyerahkan seikat seledri yang batangnya tampak lebih pucat dan lebih keriput dari biasanya, "jangan remehkan kekuatan serat. Serat itu menghubungkan segalanya. Tanah, air, udara... bahkan sinyal Wi-Fi di rumahmu."

Bram hanya tertawa saat itu, menganggapnya sebagai bagian dari persona unik Pak Kardiman. Ibunya memang suka jus seledri untuk alasan kesehatan yang meragukan, jadi Bram rutin membelinya. Tapi sekarang... *serat yang menghubungkan sinyal Wi-Fi?* Omong kosong, tentu saja. Tapi omong kosong yang anehnya beresonansi dengan masalahnya saat ini.

Ia juga teringat detail kecil lain. Beberapa malam lalu, saat sedang *coding marathon* ditemani sekantong keripik kentang dan sekaleng minuman energi rasa "Blue Raspberry Chaos", ia tidak sengaja menyenggol seikat seledri yang baru dibelinya dari Pak Kardiman. Satu batang kecil jatuh ke mejanya, dekat keyboard. Ia ingat mengibaskannya ke lantai tanpa berpikir panjang. *Ataukah ia benar-benar mengibaskannya ke lantai?* Memorinya agak kabur di bagian itu, tertutup kabut kafein dan kelelahan.

"Tidak mungkin," gumam Bram. "Tidak mungkin sebatang seledri fisik bisa menyebabkan bug digital seaneh ini. Itu melanggar hukum fisika... dan logika pemrograman... dan mungkin beberapa konvensi Jenewa tentang perlakuan terhadap sayuran."

Tapi ia sudah kehabisan akal. Kode sudah diperiksa. Library sudah dinonaktifkan. Kopi sudah diminum dalam dosis yang membahayakan. Hanya ada satu hal tersisa yang belum diperiksa: kemungkinan intervensi sayuran dunia nyata.

Dengan perasaan campur aduk antara harapan gila dan keyakinan bahwa ia sudah benar-benar kehilangan akal sehatnya, Bram mematikan komputernya. Bukan sekadar *shutdown*, tapi benar-benar mencabut kabel dayanya. Ia meraih obeng dan mulai membuka *casing* PC-nya.

## Eureka di Antara Serat

Bagian dalam komputer Bram adalah pemandangan yang... sibuk. Kabel warna-warni berkelindan seperti ular piton digital, kipas pendingin berdengung pelan, dan lapisan debu tipis melapisi beberapa komponen. Ia mulai memeriksa dengan saksama, menyinari setiap sudut dengan senter ponselnya. Motherboard, kartu grafis, RAM, power supply... semuanya tampak normal. Kotor, tapi normal.

Lalu, matanya menangkap sesuatu yang aneh di dekat slot PCIe tempat kartu grafisnya terpasang. Sesuatu yang kecil, berwarna hijau pucat, dan tampak... berserat. Dengan tangan gemetar, ia menggunakan ujung obeng untuk menyingkirkan kabel SATA yang menghalangi.

Di sana, terjepit di antara heatsink kartu grafis dan motherboard, adalah sebatang seledri kecil yang sudah layu dan agak kering. Batang seledri yang sama dengan yang ia ingat jatuh ke mejanya beberapa malam lalu. Entah bagaimana, batang itu berhasil menyelinap masuk ke dalam casing, mungkin melalui celah ventilasi atau saat ia sedang sibuk mengumpat pada compiler.

"Tidak... mungkin..." bisik Bram.

Ia mencabut batang seledri itu dengan hati-hati. Rasanya agak lembap dan mengeluarkan bau samar... seperti bug komputer yang terfermentasi.

Apakah ini benar-benar penyebabnya? Apakah 'bio-elektrik aneh' dari seledri layu ini, seperti yang mungkin akan didalilkan Pak Kardiman dengan senyum penuh rahasia, benar-benar mengganggu medan elektromagnetik halus di sekitar chip grafis, menyebabkan kesalahan interpretasi data tekstur hijau dan memicu serangkaian kekacauan logika sayuran di TaniVirtual 7? Apakah 'serat' yang dibicarakan Pak Kardiman adalah kiasan untuk... gangguan perangkat keras literal?

Itu adalah penjelasan paling absurd, paling tidak masuk akal, paling bertentangan dengan semua yang ia pelajari tentang ilmu komputer. Tapi itu juga satu-satunya penjelasan yang tersisa.

Dengan harapan yang membuncah (dan sedikit rasa mual), Bram membersihkan area tempat seledri itu ditemukan, menutup kembali casing komputernya, menyambungkan semua kabel, dan menahan napas saat menekan tombol power.

Komputer menyala. Windows boot tanpa masalah. Ia mengklik ikon TaniVirtual 7. Game loading...

Ia langsung masuk ke petak C-4 tempat Agnes melaporkan wortel berjalan. Wortelnya diam di tempat. Ia memeriksa pagar kayu dan topi Pak Bejo. Teksturnya kembali normal, kayu dan kain, bukan serat seledri. Ia mencoba memanen jagung. Game tidak freeze, dan suara panennya adalah 'pluk' yang memuaskan, bukan 'kriuk' yang mengerikan. Ia membuka menu skor. Poin pengalaman dan koin emas kembali ditampilkan dengan benar.

Bug seledri itu... hilang.

Bram tertawa. Tawa lega yang bercampur dengan histeria. Masalah paling rumit dalam karir pemrograman game-nya, ancaman eksistensial bagi TaniVirtual 7, penyebab alergi virtual penguji betanya... disebabkan oleh sebatang seledri nyasar.

Ia segera mengetik email balasan untuk Agnes.

"Subjek: RE: RE: Build 0.8.17b - MASALAH TERSELESAIKAN (JANGAN TANYA BAGAIMANA)"

Isinya singkat saja: "Bug sudah diperbaiki. Build baru segera menyusul. Dan mungkin sebaiknya kau kurangi konsumsi seledri untuk sementara waktu. Dunia ini lebih aneh dari yang kita kira."

Narator cerita ini, yang mungkin adalah AI game itu sendiri yang baru saja pulih dari pengalaman mendekati kematian akibat sayuran, hanya bisa menyimpulkan bahwa ironi adalah bumbu terbaik dalam algoritma kehidupan. Siapa sangka, di era kecerdasan buatan dan realitas virtual, ancaman terbesar bagi kemajuan digital bukanlah peretas super atau virus canggih, melainkan sayuran rendah kalori yang biasa dijadikan lalapan? Mungkin Pak Kardiman benar. Mungkin serat memang menghubungkan segalanya, termasuk kewarasan seorang programmer dan integritas sebuah dunia virtual. Dan mungkin, hanya mungkin, update TaniVirtual 8 akan memiliki fitur baru: "Mode Pertahanan Terhadap Sayuran Pengganggu".

---
**Illustration:** "A bewildered indie game developer, Bramanto Wiguna, peering inside his open computer case with a screwdriver, discovering a small, withered stalk of celery jammed near the graphics card. His face shows a mix of horror and disbelief. On his nearby monitor, the screen displays a chaotic scene from his farming simulation game, 'TaniVirtual 7', overrun with bizarre celery textures on random objects and glitchy graphics. The style should be slightly cartoonish and absurdly humorous."