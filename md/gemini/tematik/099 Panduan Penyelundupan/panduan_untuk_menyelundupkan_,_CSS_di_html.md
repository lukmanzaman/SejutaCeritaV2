# Kode Merah di Lantai Biru

## Departemen yang Berlebihan dan Secangkir Kopi Pahit

Budi Santoso menatap layar komputernya dengan tatapan yang biasanya hanya diperuntukkan bagi cicak yang jatuh ke dalam gelas kopinya. Hari ketiganya di Departemen Kerapian Struktur Digital Nasional (DKSDN), sebuah entitas pemerintah yang keberadaannya baru ia sadari setelah secara tidak sengaja melamar dan, lebih tidak sengaja lagi, diterima. Tugas pertamanya terdengar sederhana: membuat halaman pengumuman internal tentang jadwal baru pembuangan sampah organik divisi Akuntansi. Namun, di DKSDN, tidak ada yang namanya 'sederhana'.

Yang ada adalah 'Buku Panduan Penulisan Kode Murni Edisi ke-7 Revisi Minor ke-12', sebuah dokumen setebal bantal sofa yang isinya bisa diringkas menjadi satu kalimat: "Jangan Pernah, dalam Kondisi Apapun, Mencemari Kesucian HTML dengan CSS." Semua styling harus berada di file .css terpisah, yang kemudian akan diverifikasi, divalidasi, dianalisis secara spektral, dan mungkin direndam dalam air suci oleh Divisi Validasi Kode Murni (DVKM), sebelum akhirnya di-link ke HTML.

Masalahnya, Budi hanya ingin membuat tombol 'Baca Selengkapnya' berwarna merah. Merah cerah. Merah yang menjerit, "PERHATIKAN JADWAL SAMPAH INI ATAU KANTORMU AKAN BAU SEPERTI FERMENTASI DURIAN SELAMA SEMINGGU!" Menurut Buku Panduan, ini membutuhkan pengajuan formulir CSS-004B (Permohonan Penambahan Aturan Gaya Visual), menunggu persetujuan tiga tingkat manajerial, dan sesi konsultasi wajib dengan seorang 'Spesialis Harmoni Warna Digital'. Proses ini, menurut rumor di pantry, bisa memakan waktu antara enam minggu hingga kiamat termodinamika alam semesta, mana saja yang datang lebih dulu.

"Ini konyol," gumam Budi. "Cuma satu tombol."

"Ada yang konyol, Nak Budi?" Suara datar tanpa emosi itu datang dari belakangnya. Bapak Haryono Purnomo, Kepala DVKM, berdiri menjulang seperti monolit birokrasi. Kumisnya rapi sempurna, seolah-olah setiap helainya tunduk pada standar ISO 9001.

"Oh, tidak, Pak," Budi tergagap, buru-buru menekan Alt+Tab ke aplikasi kalkulator standar Windows. "Saya hanya... menghitung efisiensi algoritma pengurutan sampah."

Pak Haryono menyipitkan matanya. "Saya harap Anda tidak sedang mempertimbangkan... improvisasi, Nak Budi. Ingat, struktur adalah segalanya. HTML adalah tulang, CSS adalah pakaian. Kita tidak ingin tulang memakai pakaian secara internal, bukan? Itu tidak sopan. Dan tidak higienis secara semantik." Beliau berdeham. "Pastikan kode Anda bersih saat diajukan ke DVKM besok pagi." Lalu ia melenggang pergi, meninggalkan aroma samar kapur barus dan keputusasaan.

## Operasi Penyelundupan Gaya dan Petuah Tukang Pel

Budi mencoba jalur resmi. Ia mengisi formulir CSS-004B dengan detail warna merah yang spesifik (#FF0000, karena ia merasa sedikit pemberontak hari itu). Jawabannya datang keesokan paginya dalam bentuk memo merah jambu (ironis) yang menyatakan permohonannya ditolak karena 'Warna Merah Menyala Dianggap Terlalu Emosional untuk Pengumuman Sampah'. Disarankan menggunakan 'Biru Tenang' (#ADD8E6) atau 'Abu-abu Profesional' (#808080).

Frustrasi, Budi menuju pantry untuk membuat kopi paling pahit yang bisa ia racik. Di sana, ia bertemu Pak Slamet, petugas kebersihan senior yang sepertinya sudah bekerja di gedung itu sejak zaman batu fondasi pertama diletakkan. Pak Slamet sedang mengepel lantai dengan gerakan ritmis yang menghipnotis.

"Pagi yang berat, Mas Budi?" tanya Pak Slamet tanpa menoleh. Indra keenamnya untuk mendeteksi pegawai baru yang stres sudah terasah selama puluhan tahun.

"Begitulah, Pak. Aturan di sini... aneh."

Pak Slamet terkekeh pelan. "Aneh itu relatif, Mas. Yang penting itu bukan aturannya, tapi bagaimana Mas Budi membacanya." Ia berhenti mengepel sejenak, menatap Budi dengan mata yang seolah menyimpan rahasia alam semesta (atau setidaknya tata letak pipa air gedung). "Sistem itu seperti tembok, Mas. Kelihatannya kokoh, tapi selalu ada retakan kecil. Sistem validasi kode itu canggih, tapi dia hanya memeriksa apa yang diajarkan untuk diperiksa. Dia pintar, tapi tidak punya perasaan."

Budi mengerutkan kening. "Maksud Bapak?"

"Dia cari tag <style>, dia cari atribut style=. Itu yang dia tahu. Tapi kalau gayanya disembunyikan di tempat yang tidak dia sangka... yah, kadang tembok bisa dilewati tanpa harus mendobraknya." Pak Slamet tersenyum misterius, lalu kembali mengepel, seolah baru saja membahas pola cuaca.

Sebuah ide mulai terbentuk di benak Budi. Ide yang bodoh, nekat, dan mungkin akan membuatnya dipecat sebelum masa percobaannya berakhir. Ide tentang 'menyelundupkan' CSS.

## Kode di Balik Layar dan Kecurigaan yang Salah Sasaran

Budi menghabiskan sore itu bereksperimen. Mencoba menyisipkan CSS di dalam komentar HTML? Ditolak. Menggunakan nama kelas super panjang seperti tombol-merah-penting-sekali-jangan-diabaikan-demi-kebaikan-bersama? Ditolak (dan mendapat peringatan tentang 'polusi namespace'). Mencoba menyamarkan kode CSS sebagai bagian dari teks alt gambar transparan? Nyaris berhasil, tapi sistem mendeteksinya sebagai 'anomali piksel'.

Saat hampir menyerah, ia teringat kata-kata Pak Slamet: "Dia hanya memeriksa apa yang diajarkan untuk diperiksa." Sistem DVKM diprogram untuk mencari sintaks CSS standar di tempat-tempat yang jelas. Bagaimana jika CSS itu tidak terlihat seperti CSS?

Budi teringat sesuatu yang pernah ia baca di forum online yang meragukan: menggunakan atribut data-* HTML5. Atribut ini dirancang untuk menyimpan data kustom, dan sistem validasi DVKM mungkin mengabaikannya karena dianggap 'data non-struktural'. Budi menciptakan atribut data-gaya-tersembunyi dan memasukkan properti CSS-nya di sana, tapi bukan sebagai teks biasa. Ia mengonversinya menjadi format Base64, membuatnya terlihat seperti sekumpulan karakter acak yang tidak berarti. Kemudian, ia menambahkan sejumput kecil JavaScript (yang anehnya kurang diawasi ketat, asalkan tidak menggunakan alert()) untuk membaca data Base64 tersebut saat halaman dimuat, mendekodenya, dan menerapkannya ke tombol target.

Itu adalah solusi yang rumit, tidak efisien, dan sedikit jahat. Budi menyukainya.

Tepat saat ia menekan tombol 'Simpan', pintu ruangannya terbuka. Bapak Haryono berdiri di sana, tatapannya tajam. "Nak Budi," katanya dengan nada serius. "Saya mencium adanya... pelanggaran."

Jantung Budi serasa melorot ke perutnya. Ketahuan! Karirnya berakhir! Ia akan dimasukkan daftar hitam DKSDN!

"Bau apa ini?" tanya Pak Haryono sambil mengendus-endus udara. "Apakah Anda... membawa bekal dari rumah? Nasi uduk, mungkin? Anda tahu kan, peraturan F-17 melarang aroma makanan non-kantin di area kerja antara pukul 09:00 hingga 16:00?"

Budi ternganga. Bukan kode? Tapi nasi uduk? (Yang sebenarnya tidak ia bawa). "Ti-tidak, Pak! Saya tidak bawa bekal!"

Pak Haryono menginspeksi sudut ruangan, mengintip ke bawah meja, bahkan memeriksa tempat sampah (yang hanya berisi kertas bekas dan bungkus permen). "Hmm," gumamnya setelah tidak menemukan bukti. "Baiklah. Mungkin hanya imajinasi saya. Teruskan pekerjaan Anda. Ingat, kode bersih, pikiran bersih, kantor bersih." Ia pun pergi.

Budi menghela napas lega, lalu tertawa kecil. Ia hampir ketahuan karena kejahatan nasi uduk imajiner, bukan karena penyelundupan CSS berteknologi tinggi.

## Kemenangan Merah Kecil di Lautan Abu-abu

Keesokan paginya, Budi mengajukan kode HTML-nya (yang tampak polos dan murni) beserta file CSS eksternal kosong (sebagai formalitas). Sistem validasi DVKM memberikan lampu hijau dalam hitungan detik. Tidak ada tag <style>, tidak ada atribut style=, tidak ada pelanggaran terdeteksi.

Ketika halaman pengumuman sampah itu akhirnya tayang di intranet DKSDN, tombol 'Baca Selengkapnya' bersinar merah menyala. Merah yang menantang. Merah yang berbisik, "Aku di sini, meskipun seharusnya tidak."

Tidak ada yang memperhatikan. Tidak ada yang peduli. Jadwal sampah tetaplah jadwal sampah. Tapi bagi Budi, tombol merah itu adalah monumen kecil bagi akal bulus manusia dalam menghadapi birokrasi yang membingungkan. Di sudut koridor, Pak Slamet, yang sedang mengganti bohlam lampu, menangkap mata Budi dan memberinya kedipan samar. Mungkin tembok itu memang punya banyak retakan.

---

**Illustration:** "A nervous-looking young office worker in a batik shirt (Budi) frantically typing on a computer, while behind him, a stern, mustachioed manager (Pak Haryono) is sniffing the air suspiciously, ignoring the brightly glowing red button on Budi's monitor that has CSS code subtly radiating from it like heat waves. In the background, a janitor (Pak Slamet) nonchalantly mops the floor, giving a knowing wink towards Budi. The office setting is bland and bureaucratic grey, contrasting sharply with the rebellious red button."
