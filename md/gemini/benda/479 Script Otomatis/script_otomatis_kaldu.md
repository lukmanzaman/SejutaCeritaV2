# Algoritma Ayam Berkuah Jiwa

## Ketika Kode Bertemu Kuah

Barnaby Wibisono menganggap dirinya seorang arsitek digital, seorang pemahat logika dalam belantara silikon. Kenyataannya, dia lebih sering menjadi tukang ledeng digital, dipanggil untuk memperbaiki kebocoran data atau menyambung pipa-pipa API yang rewel. Pekerjaan terbarunya datang dari entitas yang namanya saja sudah membuat alis Barnaby berkedut: NutriNoms Nusantara. Mereka bukan sekadar katering; mereka adalah "kurator pengalaman rasa berbasis energi holistik". Barnaby mencoba tidak memutar bola matanya terlalu keras saat *briefing* awal. Tugasnya? Membuat script otomatis untuk memesan bahan baku, terutama kaldu, langsung dari pemasok ke gudang NutriNoms. "Sepotong kue," pikir Barnaby, atau mungkin lebih tepatnya, "semangkuk kaldu." Dia belum tahu betapa profetiknya pemikiran itu.

Script itu sendiri adalah mahakarya kesederhanaan fungsional, setidaknya menurut standar Barnaby. Ia membaca level stok dari database NutriNoms, mencocokkannya dengan jadwal menu "bervibrasi tinggi" mereka, lalu secara otomatis mengirimkan pesanan ke pemasok yang terdaftar. Barnaby bahkan menambahkan beberapa baris komentar puitis dalam kodenya, seperti `# Semoga logikamu setenang aliran sungai Nil` dan `# Jangan memesan kaldu rasa penyesalan, oke?`. Itu hanya lelucon kecil untuk dirinya sendiri. Atau begitulah pikirnya.

## Anomali Aromatik dalam Log

Hari Senin pagi, script tersebut mulai aktif. Notifikasi pertama masuk ke ponsel Barnaby saat dia sedang berjuang membuka kemasan kopi instan yang tampaknya dirancang oleh insinyur spesialis frustrasi konsumen.

`PESANAN TERKIRIM: 500 Liter Kaldu Kehangatan Pelukan Nenek (Varian Rajutan Sweter)`
`PESANAN TERKIRIM: 1000 Liter Kaldu Optimisme Selasa Pagi (Rendah Kafein)`
`PESANAN TERKIRIM: 20 Drum (ukuran industri) Kaldu Ambigu Kenangan Liburan Keluarga yang Agak Canggung`

Barnaby tersedak kopinya. Ini pasti *bug*. Kesalahan fatal dalam logikanya. Mungkin ada *pointer* liar yang menunjuk ke alamat memori berisi daftar belanjaan ibunya? Atau mungkin servernya terkena radiasi kosmik aneh yang mengubah variabel `item_name` menjadi puisi surealis? Dia segera membuka laptopnya, jari-jarinya menari di atas keyboard seperti pianis panik yang dikejar lebah.

Dia menghabiskan dua hari berikutnya dalam kabut kafein dan keputusasaan. Kode itu diperiksanya berulang kali. Logikanya solid. Algoritma pengecekan stoknya sempurna. Tidak ada kebocoran memori, tidak ada *buffer overflow*, tidak ada invasi alien skala nano yang menyabotase variabelnya. Dia bahkan menjalankan diagnostik paling canggih yang bisa dia temukan di forum-forum pemrograman gelap, yang hasilnya hanya mengatakan "Sistem berjalan normal, mungkin Anda yang butuh istirahat?". Script sialan itu bersih secara klinis, namun terus memesan kaldu-kaldu yang namanya terdengar seperti judul album *folk* eksperimental.

"Mungkin... mungkin ada masalah di API pemasok?" gumam Barnaby, mencoba mencari kambing hitam eksternal. Tapi setelah memeriksa dokumentasi API pemasok (dokumen setebal batu bata yang lebih membosankan daripada menonton cat mengering), dia tidak menemukan celah. Mereka hanya menerima kode produk standar: KD001 untuk kaldu ayam, KD002 untuk kaldu sapi, dan seterusnya. Tidak ada kode untuk "Kaldu Perasaan Ketika Menemukan Uang di Saku Celana Lama".

## Dialog Dua Dunia

Dengan putus asa, Barnaby menelepon Ibu Larasati Pramudita, CEO NutriNoms yang selalu berbicara dengan nada tenang seolah baru selesai meditasi tujuh jam.

"Halo, Barnaby! Bagaimana kabar script kita? Apakah dia sudah menemukan *flow*-nya?" sapa Ibu Larasati, suaranya seperti gemericik air di taman zen.

"Ibu Larasati, ada... ada sedikit masalah," kata Barnaby hati-hati. "Scriptnya... dia memesan hal-hal yang aneh. Sangat aneh."

"Aneh seperti apa, Barnaby? Apakah dia memesan kaldu sapi untuk menu vegetarian? Itu memang sedikit tidak harmonis."

"Bukan, Bu. Lebih aneh lagi. Dia memesan... eh... 'Kaldu Ambigu Kenangan Liburan Keluarga'." Barnaby merasa konyol hanya dengan mengatakannya.

Hening sejenak di ujung telepon. Barnaby menahan napas, menunggu reaksi kaget atau marah.

"Oh, yang itu!" sahut Ibu Larasati cerah. "Memang agak canggung ya rasanya? Tapi Chef Budi bilang itu sempurna untuk menyeimbangkan energi hidangan 'Risotto Refleksi Diri'. Jangan khawatir, Barnaby, pesanannya sudah benar. Apakah hanya itu?"

Barnaby terdiam. Otaknya mencoba memproses informasi ini, tapi rasanya seperti mencoba memasukkan gurita ke dalam botol selai. "Jadi... 'Kaldu Ambigu Kenangan Liburan Keluarga' itu... nyata?"

"Tentu saja nyata, Barnaby," kata Ibu Larasati dengan nada heran, seolah Barnaby baru saja mempertanyakan keberadaan gravitasi. "Itu salah satu profil rasa inti kami. Dibuat dari sari pati nostalgia, sedikit garam laut ekspektasi yang tak terpenuhi, dan sejumput lada hitam ironi. Sangat kompleks. Script Anda hebat bisa mendeteksinya!"

## Menyelami Database Absurditas

Jantung Barnaby berdebar kencang, bukan karena kafein, tapi karena kesadaran yang mengerikan mulai merayapinya. Dia meminta akses (setelah melalui tiga lapis formulir persetujuan digital yang meminta "intensitas niat" dan "warna aura saat ini") ke sistem inventaris internal NutriNoms.

Apa yang ditemukannya membuatnya ingin menyerah pada pemrograman dan beralih profesi menjadi peternak alpaka di pegunungan terpencil. Database itu bukanlah daftar bahan baku biasa. Itu adalah perpustakaan emosi cair. Setiap entri kaldu memiliki kolom seperti `Nama_Profil_Rasa`, `Frekuensi_Resonansi_Jiwa` (dalam Hertz, tentu saja), `Sumber_Inspirasi_Emosional`, dan `Kompatibilitas_Cakra`. Di sanalah mereka semua berada: "Kaldu Kelegaan Setelah Berhasil Membuka Toples Selai Keras", "Kaldu Kekecewaan Ringan Saat Hujan di Hari Piknik", bahkan ada entri untuk "Kaldu Murni Esensi Kebingungan Membaca Manual Instruksi".

Komentar iseng yang dia tulis di kodenya `# Jangan memesan kaldu rasa penyesalan, oke?` tiba-tiba terasa seperti peringatan yang dia abaikan. Scriptnya tidak pernah rusak. Scriptnya bekerja dengan *sempurna*, menerjemahkan kebutuhan menu "bervibrasi tinggi" dari database "berperasaan mendalam" ini menjadi pesanan nyata. Dia telah berhasil mengotomatisasi kegilaan.

Salah satu baris kode yang dia anggap hanya placeholder generik: `fetch_data(inventory_db.get_emotional_profile(menu_item))` ternyata adalah kunci segalanya. Dia telah menginstruksikan scriptnya untuk mengambil *profil emosional* dari database, bukan nama bahan standar. Dokumentasi API internal NutriNoms yang dia lewati karena terlalu banyak kata seperti "sinergi" dan "aktualisasi" ternyata menjelaskan ini semua, tersembunyi di antara diagram aliran energi dan kutipan filsuf timur.

## Epilog Cair

Barnaby duduk termangu di depan laptopnya. Dia telah menciptakan monster, sebuah algoritma yang fasih berbahasa kaldu emosional. Dia bisa saja "memperbaikinya", memaksanya memesan "Kaldu Ayam Biasa" (kode produk KD001). Tapi dia tahu Ibu Larasati akan menganggapnya sebagai tindakan sabotase terhadap "integritas rasa".

Akhirnya, dia menambahkan satu fitur terakhir: sebuah *flag* kecil di antarmuka admin NutriNoms berlabel "Aktifkan Filter Kewarasan Konvensional". Dia tahu itu tidak akan pernah dicentang.

Pembayaran dari NutriNoms datang tepat waktu, ditambah bonus berupa sebotol kecil berlabel "Esensi Terima Kasih Tanpa Syarat". Barnaby menatap botol berisi cairan bening itu dengan curiga. Dia membukanya. Aromanya... anehnya menenangkan. Seperti campuran bau buku lama, rumput basah setelah hujan, dan... kepuasan samar karena telah menyelesaikan pekerjaan yang sangat aneh. Dia bertanya-tanya, apakah ini yang dirasakan oleh script otomatisnya setiap hari?

---
**Illustration:** "A frantic-looking programmer (Barnaby) staring in horror at a computer screen displaying bizarre soup names like 'Broth of Mild Tuesday Disappointment' and 'Essence of Finding Money in Old Jeans', while in the background, serene-looking chefs in a hyper-modern kitchen are carefully ladling shimmering, strangely colored liquids from huge vats labeled with equally absurd emotional names. The overall mood is brightly lit chaos."