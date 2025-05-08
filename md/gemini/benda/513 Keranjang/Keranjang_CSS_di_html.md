# Elegi Visual Sebuah Wadah Anyaman

## Pergolakan Estetika di Pagi Hari

Pak Purnomo Wignyosubroto, seorang pria yang menghabiskan empat puluh tahun hidupnya di antara tumpukan kertas berdebu dan sistem pengarsipan yang logikanya hanya dipahami oleh dirinya sendiri dan mungkin lumut dinding kantornya, kini menghadapi krisis yang jauh lebih personal. Pensiun seharusnya menjadi masa tenang, diisi dengan teh hangat dan teka-teki silang koran kemarin. Namun, tidak bagi Pak Purnomo. Di sudut ruang tamunya yang rapi jali, berdiri sebuah objek yang mengganggu ketenangan batinnya: keranjang belanja anyaman rotan.

Bukan sembarang keranjang, tentu saja. Ini adalah warisan dari mendiang istrinya, sebuah benda dengan nilai sentimental tinggi. Masalahnya, menurut Pak Purnomo yang baru tiga minggu mengikuti kursus daring "Dasar-Dasar HTML & CSS untuk Pemula Lansia", keranjang itu memiliki *layout* yang mengerikan.

"Lihat, Wati," keluhnya pada Bu Wati Setyaningrum, tetangga sebelah rumahnya yang sedang mampir untuk meminjam gula (lagi). Pak Purnomo menunjuk keranjang itu dengan dramatis, seolah menunjuk biang keladi segala permasalahan dunia. "Elemen ini tidak memiliki *padding* yang cukup antara konten (baca: calon belanjaan) dan *border* (tepian anyaman). Dan lihat *margin*-nya! Terlalu rapat dengan sofa. Ini melanggar prinsip *whitespace* yang baik!"

Bu Wati, seorang wanita pragmatis yang menganggap *whitespace* hanyalah ruang kosong tempat debu berkumpul, mengerutkan kening. "Tapi itu kan keranjang, Pak Pur. Fungsinya buat bawa barang dari pasar, bukan buat dipajang di galeri seni."

"Justru itu, Wati! Fungsionalitas harus sejalan dengan estetika! Bagaimana orang bisa nyaman membawa belanjaan jika *user interface*-nya saja sudah kacau begini?" Pak Purnomo tampak tulus dalam keputusasaannya. "Aku harus melakukan sesuatu. Aku akan menerapkan CSS padanya."

Bu Wati mengedipkan mata beberapa kali. "CSS? Apa itu semacam merk cat baru?"

"Bukan, Wati. CSS itu Cascading Style Sheets. Bahasa untuk mendefinisikan presentasi visual sebuah dokumen HTML." Pak Purnomo menjelaskan dengan semangat seorang misionaris yang baru menemukan ayat favoritnya. "Aku akan membuat keranjang ini responsif, menarik, dan tentu saja, *well-structured*."

Di atas meja dekat jendela, tergeletak beberapa gulungan pita perekat warna-warni cerah – sisa proyek prakarya cucunya minggu lalu. Detail yang tampaknya tidak penting saat itu.

## Implementasi Lokal dan Kegagalan Rendering

Hari berikutnya, Pak Purnomo memulai proyek ambisiusnya. Berbekal buku catatan, pensil, dan pengetahuan CSS-nya yang masih seumur jagung, ia mulai 'menulis kode'.

```css
/* keranjang-belanja-utama.css */
#keranjangWarisan {
  display: block; /* Tentu saja block, bukan inline! */
  width: 40cm; /* Perlu ukuran absolut untuk presisi */
  height: 30cm;
  padding: 2cm; /* Beri ruang napas untuk belanjaan */
  margin: 5cm auto; /* Pusatkan di alam semesta ruang tamu */
  border: 1px solid #8B4513; /* Warna alami rotan, tapi tegas! */
  border-radius: 10px; /* Sudut harus lebih halus! */
  background-color: #F5F5DC; /* Beige yang menenangkan */
  box-shadow: 5px 5px 10px rgba(0,0,0,0.2); /* Efek 3D biar modern */
}

.peganganKeranjang {
  background-color: #A0522D; /* Sienna yang gagah! */
  padding: 1cm;
}
```

Ia menulisnya dengan rapi di selembar kertas HVS, lalu dengan hati-hati menempelkannya menggunakan selotip bening ke sisi dalam keranjang. Ia mundur beberapa langkah, menyipitkan mata, menunggu keajaiban terjadi.

Tidak ada yang terjadi. Keranjang itu tetaplah keranjang anyaman rotan berwarna coklat pudar yang sama, dengan sudut-sudut yang sama kakunya dan posisi yang sama canggungnya di sebelah sofa.

"Hmm," gumam Pak Purnomo. "Mungkin *browser*-nya tidak kompatibel. Atau aku lupa me-*link stylesheet*-nya ke 'HTML' keranjangnya?" Ia menatap keranjang itu lekat-lekat, seolah mencari *tag* `<head>` yang tersembunyi di antara anyaman.

Bu Wati yang kebetulan lewat saat menyiram tanaman, melihat Pak Purnomo berbicara pada keranjang. "Masih soal keranjang, Pak Pur?"

"Iya, Bu Wati. Sepertinya ada masalah *rendering*. CSS-nya tidak ter-*apply* dengan benar." Pak Purnomo tampak frustrasi. "Mungkin aku harus mencoba pendekatan yang lebih... *hands-on*."

Dan di sinilah gulungan pita perekat warna-warni itu mulai berperan.

## Debugging Fisik dan Konflik Elemen

Pak Purnomo memutuskan bahwa jika keranjang tidak bisa membaca CSS, maka ia yang akan 'menerapkan' CSS itu secara manual. Ia mengambil penggaris dan spidol permanen.

"*Padding* 2cm," gumamnya sambil mengukur dari tepi dalam dan membuat garis spidol. "*Margin* 5cm dari sofa," ia menggeser keranjang sedikit, lalu menandai lantai dengan kapur tulis.

Untuk `border-radius: 10px`, ia mengambil amplas kasar dan mulai menggosok sudut-sudut keranjang. Suara serutan kayu memenuhi ruang tamu yang biasanya tenang. Hasilnya? Sudut yang sedikit lebih compang-camping, bukan membulat mulus. "Mungkin perlu *prefix vendor* `-webkit-` atau `-moz-`?" tanyanya pada dirinya sendiri.

Lalu datanglah bagian warna. Ia teringat pita perekat warna-warni milik cucunya. "Ah, ini dia! Kita bisa atur `background-color` dan `color` untuk `peganganKeranjang`!"

Dengan semangat baru, Pak Purnomo mulai melapisi bagian dalam keranjang dengan pita perekat warna krem (`#F5F5DC`), bagian luar dengan pita coklat (`#8B4513`), dan pegangannya dengan pita oranye terang (Sienna `#A0522D` sedang tidak tersedia di koleksi pita cucunya, jadi oranye harus cukup). Untuk `box-shadow`, ia dengan cerdik menempelkan lapisan pita abu-abu sedikit miring di bawah salah satu sisi keranjang.

Hasilnya adalah sebuah monstrositas visual. Keranjang rotan yang tadinya sederhana kini tampak seperti korban kecelakaan di pabrik kado, dibalut pita perekat warna-warni secara acak dan tidak merata. Anyaman aslinya nyaris tak terlihat.

Bu Wati, yang datang lagi (kali ini meminjam garam), ternganga melihat pemandangan itu. "Pak Pur... itu... keranjangnya... kenapa jadi begitu?"

"Ini CSS, Wati! Lihat, `background-color`-nya sudah terpasang, `padding` sudah ditandai, `border` sudah dipertegas dengan pita coklat!" Pak Purnomo menjelaskan dengan bangga, meskipun napasnya sedikit tersengal karena usaha mengamplas. "Tinggal *border-radius* ini yang agak bandel. Mungkin perlu properti `overflow: hidden`?"

Narator cerita ini, yang pengetahuannya tentang CSS mungkin setara dengan pemahaman kucing tentang aljabar linear, hanya bisa mencatat bahwa Pak Purnomo tampak sangat yakin dengan metodenya. Siapa tahu, mungkin ada logika tersembunyi di balik kegilaan ini yang hanya bisa dipahami oleh pensiunan arsiparis dan keranjang belanja.

## Eskalasi Birokratis dan Tukang Reparasi yang Bingung

Masalah muncul ketika Pak Purnomo membawa 'keranjang ber-CSS'-nya ke pasar. Para pedagang menatapnya aneh. Anak-anak kecil menunjuk-nunjuk. Bahkan kucing pasar yang biasanya cuek pun tampak mengangkat alis (jika kucing punya alis yang bisa diangkat).

Puncaknya, Pak Purnomo ditegur oleh petugas ketertiban pasar karena membawa "wadah yang tidak sesuai standar estetika dan berpotensi membahayakan keselamatan visual publik". Rupanya, Kelurahan Mekar Jaya Sentosa baru saja mengeluarkan Peraturan Daerah No. 7 Tahun Ini tentang "Penyeragaman Wadah Bawaan di Ruang Publik", yang isinya ambigu dan bisa ditafsirkan sesuka hati oleh petugas lapangan.

Pak Purnomo, alih-alih tersinggung, malah melihat ini sebagai validasi. "Tuh kan, Wati! Estetika itu penting! Mereka pasti melihat potensi desain keranjangku, hanya saja belum *fully rendered*!"

Namun, proses 'CSS fisik' yang brutal itu akhirnya memakan korban. Anyaman rotan mulai lepas di beberapa bagian akibat amplasan. Pita perekat mulai mengelupas karena sering tergesek. Keranjang itu kini tidak hanya aneh secara visual, tapi juga rusak secara struktural.

Dengan berat hati, Pak Purnomo memanggil Mas Bejo Slamet Riyadi, tukang reparasi serba bisa langganan kompleks yang konon bisa memperbaiki apa saja, mulai dari keran bocor hingga antena TV yang ngambek kalau mendung.

Mas Bejo datang dengan tas peralatannya, siap menghadapi masalah anyaman biasa. Tapi yang ia temukan adalah Pak Purnomo yang menjelaskan masalahnya dengan istilah-istilah aneh.

"Jadi, Mas Bejo," Pak Purnomo memulai, menunjuk bagian yang rusak, "Saya rasa ada *bug rendering* di bagian *border-bottom-right-radius*. Mungkin ada konflik dengan properti `box-shadow` yang saya terapkan secara manual. Atau jangan-jangan ini masalah *z-index*? Elemen pitanya menutupi anyaman asli."

Mas Bejo mengerjap. "Maaf, Pak? *Z-index*? *Rendering*?"

"Iya! Dan lihat `padding`-nya ini," Pak Purnomo menunjuk garis spidol di dalam keranjang. "Sepertinya terjadi *collapsing margins* antara *padding* ini dengan isi keranjang kalau saya masukkan kubis terlalu besar. Saya sudah coba `overflow: auto` tapi tidak berhasil."

Mas Bejo memijat pelipisnya. Ia pernah memperbaiki mesin cuci yang korslet karena dimasuki tikus, toilet mampet karena mainan dinosaurus, bahkan pernah diminta membetulkan jam dinding yang katanya berjalan mundur saat hujan. Tapi ini... ini level kebingungan yang baru.

"Pak Purnomo," kata Mas Bejo pelan, memilih kata-katanya dengan hati-hati. "Ini keranjang anyaman biasa. Rusaknya ya karena... di-anu... ditempeli pita banyak sekali dan digosok amplas. Kalau mau dibetulkan, ya pitanya dilepas semua, anyaman yang rusak diganti."

"Dilepas? Tapi itu *stylesheet*-nya, Mas Bejo! Nanti keranjangnya kembali ke *default browser style*, tidak menarik sama sekali!" protes Pak Purnomo. "Tidak bisakah Mas Bejo melakukan *hotfix* saja pada *rendering engine* keranjang ini?"

Mas Bejo menatap Pak Purnomo, lalu menatap keranjang penuh pita itu, lalu kembali menatap Pak Purnomo. Ia menghela napas panjang. "Maaf, Pak. Sepertinya ini di luar spesialisasi saya. Mungkin Bapak perlu konsultan... *desain interior*?" Dengan itu, Mas Bejo membereskan peralatannya dan pamit undur diri, meninggalkan Pak Purnomo sendirian dengan keranjang 'bermasalah'-nya.

## Refactoring Tanpa Akhir

Pak Purnomo duduk termenung di ruang tamunya, keranjang warna-warni yang rusak tergeletak di pangkuannya. Gulungan pita perekat sisa teronggok di sebelahnya. Ia tidak marah pada Mas Bejo. Ia hanya merasa tukang reparasi itu tidak mengerti kompleksitas *front-end development* untuk objek fisik.

Bu Wati datang lagi (kali ini tidak meminjam apa-apa, hanya penasaran). "Bagaimana, Pak Pur? Sudah benar keranjangnya?"

Pak Purnomo menggeleng pelan. "Belum, Wati. Sepertinya ini bukan sekadar masalah CSS. Mungkin keranjangnya kurang interaktif. Aku rasa... aku rasa aku perlu belajar JavaScript."

Bu Wati hanya bisa menepuk pundak Pak Purnomo dengan simpatik sebelum kembali ke rumahnya, bertanya-tanya apakah ada kursus daring "Memahami Tetangga Pensiunan yang Aneh".

Di sudut ruang tamu, keranjang belanja warisan itu duduk diam, sebagian besar anyamannya tertutup pita perekat warna-warni yang mulai mengelupas, beberapa bagiannya compang-camping akibat amplas. Bagi dunia, itu hanyalah keranjang rusak yang aneh. Tapi bagi Pak Purnomo, itu adalah proyek *refactoring* yang menantang, sebuah kanvas digital yang secara misterius terjebak dalam medium fisik, menunggu *update* berikutnya. Ia mulai mencoret-coret di buku catatannya, merancang fungsi `onClick` untuk pegangan keranjang. Siapa tahu?

---
**Illustration:** "A confused, middle-aged Indonesian repairman (Mas Bejo) scratching his head, looking utterly bewildered at an old rattan shopping basket that has been haphazardly covered in brightly colored sticky tapes (pink, yellow, blue, green) and permanent marker lines inside. An elderly Indonesian man (Pak Purnomo) is earnestly pointing at a slightly sanded, frayed corner of the basket, explaining something with technical web development gestures. The scene is set in a modest Indonesian living room. The overall mood is absurdly comical."