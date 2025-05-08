# Kode Merah Putih di Layar Biru Kematian

## Dekrit Digitalisasi Jiwa Bangsa

Di sebuah negara yang lebih terkenal karena jumlah hari liburnya yang membingungkan daripada kemajuan teknologinya, pemerintah tiba-tiba memutuskan bahwa cara terbaik untuk meningkatkan nasionalisme adalah melalui Cascading Style Sheets (CSS). Bukan dengan parade militer, bukan pula dengan pidato berapi-api di alun-alun, melainkan dengan memastikan bahwa setiap tag <div> di situs web pemerintah memancarkan aura patriotisme yang tak terbantahkan.

Dekrit nomor 42/SK/MENPAN-RB/III/TAHUN-FISKAL-YANG-SELALU-KURANG ini, yang dikenal secara informal sebagai "Proyek Digitalisasi Jiwa Bangsa," menetapkan bahwa seluruh tampilan situs web lembaga pemerintah harus dirombak total. Tujuannya mulia: agar warga negara, saat mengurus KTP online atau sekadar mencari nomor telepon kantor kelurahan, bisa merasakan getaran cinta tanah air meresap melalui pori-pori digital mereka. Inti dari dekrit ini adalah implementasi "NasionalisCSS", sebuah standar gaya baru yang, demi alasan efisiensi birokrasi yang hanya dipahami oleh pembuatnya, harus disematkan langsung di dalam file HTML. Ya, lupakan file .css eksternal yang rapi. Semangat kebangsaan, tampaknya, paling baik diekspresikan melalui tag <style> yang bertebaran seperti ranjau darat di antara kode <body>.

## Panggilan Tugas untuk Seorang Ksatria Kode

Di sinilah Bambang Purnomo, seorang programmer lepas yang hidupnya lebih sering diisi dengan debugging kode orang lain daripada menulis kode karyanya sendiri, masuk ke dalam cerita. Bambang, yang puncak pencapaian nasionalismenya adalah hafal lirik lagu "Gebyar-Gebyar" saat karaoke kantor, tiba-tiba mendapat kontrak dari sebuah Direktorat Jenderal yang namanya terlalu panjang untuk diingat (sesuatu tentang Optimalisasi Sumber Daya Alam Non-Migas Berbasis Kearifan Lokal). Tugasnya: mengimplementasikan NasionalisCSS di situs web mereka.

"Intinya sederhana, Mas Bambang," kata Bapak Drs. Suhardiman Wijaya, M.Si., M.Hum., Ph.D. (candidate), kepala bagian Tata Kelola Digital direktorat tersebut, sambil menyerahkan setumpuk dokumen setebal kamus Oxford. "Kita ingin website kita ini... berbicara pada rakyat. Menyatakan, 'Hei, kami ini Indonesia!' begitu."

Bambang mengangguk sopan, berusaha keras menyembunyikan fakta bahwa satu-satunya hal yang ingin ia bicarakan saat ini adalah tagihan internetnya yang jatuh tempo.

## Aturan Main yang Lebih Absurd dari Rapat RT

Dokumen spesifikasi NasionalisCSS ternyata lebih merupakan sebuah karya sastra surealis daripada panduan teknis. Beberapa aturan di dalamnya antara lain:

  1. **Semangat Garuda di Setiap Header:** Setiap tag <h1> harus memiliki text-shadow berwarna emas (#FFD700) dan perak (#C0C0C0), dengan blur radius yang nilainya sama dengan jumlah provinsi di Indonesia saat ini (angka ini harus diperbarui manual setiap ada pemekaran wilayah). Implementasi wajib menggunakan style inline.

  2. **Warna Daerah yang Dinamis:** Latar belakang setiap <div> yang berisi konten tentang daerah tertentu harus menggunakan kode warna hex yang diturunkan dari algoritma kompleks berdasarkan rata-rata curah hujan tiga tahun terakhir dan populasi capung endemik di daerah tersebut. Algoritma ini, tentu saja, hanya tersedia dalam bentuk lampiran tulisan tangan di halaman 247 dokumen.

  3. **Animasi Kebangkitan Nasional:** Setiap tombol ( <button> ) harus memiliki animasi :hover yang mensimulasikan ombak laut sedang pasang, melambangkan semangat maritim bangsa. Durasi animasi harus tepat 1.945 milidetik. Penyimpangan 1 milidetik saja akan dianggap sebagai tindakan subversif.

  4. **Tipografi Persatuan:** Hanya font "Seragam Sans" (sebuah font proprietary yang hanya bisa diunduh melalui jaringan intranet pemerintah setelah mengisi formulir F-17b rangkap lima) yang boleh digunakan. Penggunaan Comic Sans atau Papyrus akan dikenakan sanksi pemotongan honorarium sebesar 17%.

  5. **Pesan Kesalahan Berjiwa Besar:** Semua pesan error (misalnya, 404 Not Found) harus ditampilkan dengan latar belakang gambar batik mega mendung dan disertai kutipan inspiratif dari pahlawan nasional secara acak. Terdapat API khusus untuk mengambil kutipan ini, namun endpoint-nya sering down karena servernya kebetulan dipakai juga untuk sistem absensi sidik jari nasional.




Bambang menatap dokumen itu dengan nanar. Ia mulai curiga bahwa "Digitalisasi Jiwa Bangsa" ini sebenarnya adalah program rahasia untuk menguji batas kewarasan para programmer di negeri ini.

## Pertarungan Melawan Logika (dan Validator)

Proses implementasi adalah mimpi buruk. Bapak Suhardiman sering menelepon hanya untuk memberi masukan "kreatif".

"Mas Bambang," katanya suatu pagi, "Saya lihat tombol 'Kirim' ini animasinya kok kurang greget, ya? Kurang terasa gelora samudranya. Bisa ditambahkan efek percikan air digital tidak?"

Bambang menarik napas panjang, menghitung sampai sepuluh dalam bahasa Jawa Kuno (satu-satunya cara ia bisa menenangkan diri), lalu menjelaskan dengan sabar bahwa CSS standar tidak memiliki properti splash-effect: true;.

Masalah terbesar adalah "GarudaCheck", alat validator resmi NasionalisCSS. Program ini memiliki kecerdasan buatan setara dengan kalkulator rusak. Ia sering menolak kode Bambang dengan pesan-pesan samar seperti: "ERROR 0x1708: Tingkat Keindonesiaan pada tag <footer> di bawah ambang batas minimum (kurang 3.4% Bhinneka Tunggal Ika)" atau "WARNING: Penggunaan float: left; terdeteksi. Mohon pertimbangkan penggunaan metode layout yang lebih mencerminkan semangat gotong royong, seperti display: flex; dengan properti justify-content: space-around;."

Suatu ketika, setelah semalaman begadang mencoba membuat dropdown menu yang warnanya berubah sesuai fase bulan (salah satu permintaan revisi terbaru dari Bapak Suhardiman), GarudaCheck menolak seluruh file HTML dengan pesan fatal: "SYSTEM HALT: Jiwa Nasionalisme script tidak terdeteksi. Mohon lakukan upacara bendera virtual sebelum mencoba lagi."

## Pencerahan di Tengah Keputusasaan

Di puncak keputusasaannya, saat mempertimbangkan untuk beralih profesi menjadi peternak lele dumbo, Bambang menemukan sebuah footnote kecil di halaman terakhir dokumen spesifikasi. Ditulis dengan font ukuran 6pt, bunyinya: "Spesifikasi ini dihasilkan secara otomatis oleh program 'Pembuat Presentasi Patriotik v.2.1b' yang dikembangkan oleh mahasiswa magang Departemen Komunikasi dan Informatika. Segala kemiripan dengan standar web development yang logis adalah murni kebetulan."

Semuanya menjadi jelas. NasionalisCSS bukanlah sebuah standar teknis yang canggih, melainkan hasil copy-paste serampangan dari kode output sebuah software presentasi yang buruk. Bapak Suhardiman dan seluruh jajaran birokrasi tidak pernah benar-benar memahaminya; mereka hanya terpukau oleh jargon-jargon bombastis. GarudaCheck kemungkinan besar hanyalah generator angka acak yang dipicu oleh fluktuasi harga saham perusahaan kerupuk milik negara.

Dengan pencerahan ini, Bambang menemukan solusi jenius. Ia membuat halaman HTML utama yang penuh dengan tag <style> inline, <span> bersarang, dan animasi ombak laut yang absurd, hanya untuk memuaskan GarudaCheck. Namun, seluruh konten sebenarnya ia muat dalam sebuah <iframe> raksasa yang disembunyikan (display: none; visibility: hidden; width: 0; height: 0;), yang menunjuk ke versi situs web yang normal, waras, dan dibuat dengan praktik terbaik menggunakan file CSS eksternal.

GarudaCheck, yang jelas tidak cukup pintar untuk memeriksa konten <iframe>, langsung memberikan centang hijau bertuliskan: "SELAMAT! Website Anda 100% Indonesia!"

Bapak Suhardiman sangat gembira. "Luar biasa, Mas Bambang! Ini baru namanya inovasi digital berjiwa Pancasila! Anda berhasil menangkap esensi NasionalisCSS!"

Bambang hanya tersenyum tipis. Honornya akhirnya cair (meski dipotong 17% karena ia lupa mengganti font di halaman error <iframe>), cukup untuk membayar tagihan internet dan mungkin sisa sedikit untuk membeli obat sakit kepala. Situs web direktorat itu kini secara teknis memenuhi standar NasionalisCSS, meski tidak ada yang tahu bahwa di balik fasad kode merah putih yang absurd, bersembunyi sebuah situs web normal yang menunggu untuk diakses, seperti akal sehat di tengah lautan birokrasi. Dan nasionalisme? Mungkin ia tetap tumbuh subur di tempat lain, jauh dari jangkauan tag <style> dan properti animation-duration: 1.945s;.

---

**Illustration:** "A stressed Indonesian web developer (Bambang) looking horrified at a computer screen displaying a chaotic government website with pulsating Indonesian flag colors, overly complex batik patterns as backgrounds, and nonsensical error messages in Comic Sans. Beside him, a beaming, clueless bureaucrat in a batik shirt (Bapak Suhardiman) proudly points at the screen, while a small, absurd 'GarudaCheck' validation logo with a green checkmark glows in the corner. The overall style should be colorful, slightly surreal, and capture bureaucratic absurdity in the vein of Douglas Adams."
