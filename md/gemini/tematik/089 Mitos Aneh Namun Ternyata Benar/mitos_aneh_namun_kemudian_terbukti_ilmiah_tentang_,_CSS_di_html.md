# Kode Suci Peletakan Gaya

## Departemen Aneh di Sudut Lembab Kampus

Di sudut paling lembab dan paling jarang dikunjungi di Institut Teknologi Harapan Bangsa (ITHB) Bandung, terselip sebuah departemen yang keberadaannya sering kali dianggap sebagai lelucon administratif atau kesalahan ketik pada direktori kampus. Namanya Departemen Cerita Rakyat Digital dan Anomali Kode (DCRDAK), sebuah entitas akademis yang didedikasikan untuk menyelidiki fenomena yang oleh sebagian besar dunia dianggap sebagai bug, kesalahan pengguna, atau sekadar imajinasi programmer yang terlalu banyak minum kopi tubruk. Kepala departemen ini adalah Profesor Raditya "Radit" Wirawan, seorang pria dengan antusiasme yang berbanding terbalik dengan kerapian dasinya, yang percaya bahwa kode komputer, terutama CSS yang disematkan dalam HTML, menyimpan kearifan kuno dan mitos yang menunggu untuk dibuktikan secara ilmiah.

Asistennya yang baru, Bambang "Bam" Sutrisno, seorang mahasiswa tingkat akhir yang mengambil pekerjaan ini karena putus asa mencari SKS tambahan dan uang jajan untuk membeli batagor di gerbang kampus, merasa sedikit... bingung. Tugas pertamanya bukanlah mengompilasi data atau memperbaiki printer departemen yang bunyinya seperti sekawanan tapir yang sedang bertengkar, melainkan memverifikasi "mitos CSS kuno".

"Jadi, Profesor," kata Bam hati-hati, menatap layar komputer tua yang menampilkan halaman GeoCities yang tampak seperti hasil ledakan di pabrik cat. "Anda ingin saya membuktikan bahwa menggunakan warna hex #BADA55 secara berlebihan pada background benar-benar membuat peramban sedikit mual?"

"Tepat sekali, Bambang!" seru Profesor Radit, hampir menumpahkan teh tawarnya ke keyboard yang tombol 'Ctrl'-nya sudah hilang entah ke mana. "Menurut Legenda Generasi Keempat Programmer Front-End Lembah Silikon—yang sumbernya, harus kuakui, sedikit kabur tapi terdengar sangat meyakinkan—kode warna itu memancarkan frekuensi visual sub-ambang yang mengganggu algoritma rendering inti Gecko dan WebKit! Mereka merasa tidak enak badan!"

Bam menghela napas. Ini akan menjadi semester yang panjang.

## Ekspedisi ke Dalam Rimba Selector dan Div

Pekerjaan Bam melibatkan penggalian artefak digital yang mengerikan: situs-situs web dari akhir tahun 90-an dan awal 2000-an, penuh dengan tag <blink>, GIF animasi norak, dan penggunaan <table> untuk tata letak yang membuat mata perih. Profesor Radit memberinya daftar mitos lain untuk diselidiki:

  1. **Kutukan Div Bersarang:** Konon, jika sebuah elemen <div> disarangkan lebih dari tujuh lapis tanpa alasan yang jelas, ia menciptakan "singularitas tata letak mikro" yang secara halus mendistorsi persepsi waktu pengguna yang melihatnya. "Ini menjelaskan mengapa orang bisa menghabiskan berjam-jam melihat profil Friendster tanpa menyadarinya!" klaim Profesor Radit.

  2. **Bisikan Properti float:** Ada desas-desus bahwa properti float: left; atau float: right; yang tidak di-"clear" dengan benar tidak hanya merusak tata letak, tetapi juga secara perlahan menyerap "energi positif" dari programmer yang membuatnya. "Lihat saja forum-forum lama, Bam! Keluhan tentang float selalu dibarengi dengan curhatan tentang kesialan hidup!"

  3. **Keilahian!important:** Menggunakan deklarasi !important pada sebuah aturan CSS dianggap sebagai tindakan menantang hierarki kosmik Cascading Style Sheet itu sendiri. Mitosnya mengatakan, terlalu sering menggunakan !important akan membuat kode lain dalam proyek yang sama menjadi "cemburu" dan mulai berperilaku tidak terduga.




Bam mencoba mendekati ini secara logis. Dia membuka DevTools di Chrome, Firefox, bahkan Internet Explorer versi purba yang masih terinstal di salah satu komputer lab (lebih karena nostalgia daripada fungsi). Dia mencoba mereplikasi kondisi mitos tersebut.

Anehnya, beberapa hal memang terjadi. Situs dengan warna #BADA55 yang dominan memang terasa sedikit lebih lambat untuk di-render pada beberapa konfigurasi mesin tua, meski tidak ada penjelasan logis di log konsol. Halaman dengan tujuh <div> bersarang memang membuat Bam merasa pusing dan kehilangan fokus, tapi dia yakin itu lebih karena desainnya yang buruk daripada distorsi waktu.

Yang paling membingungkan adalah properti float. Setiap kali Bam mencoba men-debug halaman dengan masalah float yang parah, komputernya cenderung melambat, koneksi internetnya tiba-tiba menjadi tidak stabil, dan sekali waktu, mesin kopi di pantry departemen meledak (meskipun Profesor Radit bersikeras itu tidak ada hubungannya, Bam punya firasat lain).

Sementara itu, Profesor Radit sering berkonsultasi dengan Ibu Siti, pustakawati arsip fisik kampus yang menyimpan koleksi print-out kode sumber kuno yang disumbangkan oleh alumni eksentrik. Suatu hari, Ibu Siti menemukan selembar kertas dot matrix yang menguning, berisi kode HTML primitif. Di samping baris <img src="kucingjoget.gif" style="float: left;">, ada tulisan tangan samar: "Jangan lupa clear... argh, kepalaku pusing lagi."

"Lihat, Bam!" seru Profesor Radit, melambai-lambaikan kertas itu. "Bukti! Saksi sejarah!"

## Pencerahan di Tengah Kekacauan Kode

Terobosan datang bukan dari analisis kode yang rumit, melainkan dari penemuan tak sengaja di jurnal psikologi kognitif yang terlupakan. Profesor Radit, dalam usahanya mencari hubungan antara pola visual dan respons otak, menemukan sebuah studi tahun 1998 tentang efek "ketidakharmonisan visual" pada tingkat stres. Studi itu menyebutkan bahwa tata letak yang tidak seimbang dan sulit diprediksi oleh mata—seperti yang sering dihasilkan oleh properti float yang tidak di-clear—dapat memicu respons stres ringan dan penurunan sementara kadar serotonin pada individu yang sensitif secara visual.

"Jadi..." Bam mulai menyatukan kepingan puzzle yang absurd itu. "Mitos tentang float menyerap energi positif... sebenarnya adalah deskripsi metaforis dari programmer yang merasa stres dan sedikit depresi karena harus berurusan dengan tata letak yang kacau balau akibat float?"

"Tepat!" Profesor Radit berseri-seri. "Bukan kodenya yang mistis, Bambang! Tapi dampak psikologisnya pada manusia yang berinteraksi dengannya! Frekuensi warna #BADA55 itu? Ternyata sangat dekat dengan spektrum yang diketahui menyebabkan ketegangan mata ringan jika dilihat terlalu lama. Singularitas tata letak mikro dari div bersarang? Itu hanyalah cara puitis untuk mengatakan 'desain yang buruk membuat otakmu lelah dan bingung'!"

Mitos-mitos itu, yang diturunkan dari mulut ke mulut (atau lebih tepatnya, dari komentar kode ke komentar kode), adalah upaya para programmer awal untuk memahami fenomena yang mereka alami tetapi tidak bisa dijelaskan secara teknis pada saat itu. Mereka membungkus frustrasi dan ketidaknyamanan fisik mereka dalam bahasa mistis karena itulah cara manusia sering kali bekerja ketika dihadapkan pada sesuatu yang membingungkan.

## Sebuah Publikasi yang Menggemparkan (Segelintir Orang)

Profesor Radit segera menulis makalah berjudul: "Analisis Psiko-Historis Fenomena Folkloristik dalam Implementasi Cascading Style Sheets Awal: Studi Kasus Properti 'Float' dan Hubungannya dengan Fluktuasi Serotonin Temporer". Makalah itu diterbitkan di "Jurnal Internasional Spekulasi Digital dan Kode Tak Terjelaskan", sebuah publikasi yang hanya diketahui oleh pelanggan setianya (yang berjumlah sekitar 17 orang di seluruh dunia).

Meskipun tidak mengguncang dunia ilmu pengetahuan arus utama, penemuan ini memberikan DCRDAK sedikit peningkatan dana—cukup untuk membeli beberapa bola lampu baru, satu set keyboard ergonomis untuk Profesor Radit, dan langganan kopi tubruk selama sebulan untuk Bam.

Bam sendiri lulus dengan nilai pas-pasan, tetapi dengan pemahaman yang anehnya mendalam tentang bagaimana teknologi dan psikologi manusia dapat terjalin dalam cara yang paling tak terduga dan lucu. Dia tidak pernah lagi melihat properti float: left; tanpa sedikit rasa hormat—dan sedikit keinginan untuk segera mengetik clear: both;. Dunia web mungkin tidak dihuni oleh roh kode atau kutukan digital, tetapi jelas dihuni oleh manusia-manusia yang sangat pandai membuat mitos dari frustrasi sehari-hari mereka. Dan itu, dalam banyak hal, jauh lebih menarik.

---

**Illustration:** "A slightly dishevelled professor in a batik shirt enthusiastically pointing at a chaotic vintage computer screen displaying a Geocities-style website with the hex code #BADA55 prominently featured. Next to him, a bewildered student assistant wearing a college jacket is holding a dusty dot-matrix printout with cryptic notes next to CSS code. The office is cluttered with old floppy disks, tangled cables, and a steaming cup of Indonesian coffee."
