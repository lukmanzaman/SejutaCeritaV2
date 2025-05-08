# Pergulatan Gaya di Ruang Publik

## Prolog Departemen Penataan Ulang yang Kurang Dipikirkan

Balai Kota Kota Entah-Dimana adalah sebuah bangunan yang arsiteknya tampaknya lebih tertarik pada konsep 'labirin eksistensial' daripada 'tempat kerja fungsional'. Lorong-lorongnya bercabang dengan antusiasme jamur di musim hujan, dan menemukan toilet bisa menjadi pencapaian seumur hidup bagi pegawai baru. Di tengah kekacauan geometris inilah, muncullah ide cemerlang – atau setidaknya, ide yang *dikira* cemerlang oleh orang yang memikirkannya.

Pak Budi Santoso, Kepala Bagian Efisiensi dan Estetika Digital (sebuah jabatan yang diciptakan minggu lalu setelah Pak Budi menonton webinar motivasi selama tiga jam), memutuskan bahwa Balai Kota perlu "dioptimalkan secara visual". Masalahnya, latar belakang Pak Budi bukanlah arsitektur atau tata ruang, melainkan kursus kilat tiga hari tentang "Dasar-Dasar Desain Web untuk Pemula yang Sangat Pemula". Hasilnya? Sebuah rencana untuk merombak Balai Kota menggunakan prinsip... CSS. Ya, *Cascading Style Sheets*. Untuk bangunan fisik.

"Lihat saja," Pak Budi menjelaskan dengan semangat kepada stafnya yang tampak lebih bingung daripada tercerahkan, sambil menunjuk denah bangunan yang kini penuh coretan aneh seperti `div {border: 1px solid #ccc;}` dan `h1 {font-size: 24px; color: blue;}`. "Kantor Walikota ini, jelas sebuah `header`. Kita beri `padding` yang cukup agar terasa megah. Lalu, departemen-departemen ini adalah `section` atau `article`. Kita atur `float`-nya agar alurnya logis!"

Tak ada yang berani bertanya apa hubungan `float` dalam kode komputer dengan posisi fisik sebuah departemen yang terbuat dari bata dan semen. Mereka hanya mengangguk pelan, berharap kopi pagi segera datang.

## Implementasi `!important` yang Mengganggu Keseimbangan

Agus Salim, seorang staf Bagian Kearsipan yang hidupnya berputar di sekitar formulir rangkap tiga dan stempel tanggal, adalah orang pertama yang merasakan dampak langsung dari visi CSS Pak Budi. Pagi itu, ia perlu menyerahkan dokumen KR-7B/Revisi-4 (tentang Pengadaan Penjepit Kertas Ukuran Standar) ke Bagian Keuangan. Biasanya, ini adalah perjalanan lima menit melintasi dua lorong. Hari itu, ia menemukan lorong utama diblokir oleh papan pengumuman raksasa bertuliskan: "AREA INI SEDANG MENJALANI `MARGIN-ADJUSTMENT`. HARAP GUNAKAN `ALTERNATIVE ROUTE`."

Tidak ada petunjuk `alternative route` tersebut. Setelah tersesat selama dua puluh menit dan secara tidak sengaja menemukan ruang penyimpanan sapu yang terlupakan sejak tahun 1987, Agus akhirnya sampai di depan pintu Bagian Keuangan. Namun, pintu itu kini berwarna hijau limau yang menyilaukan mata, dengan stiker besar bertuliskan:

```css
#departemen-keuangan {
  background-color: #32CD32; /* Lime Green */
  border: 5px dashed red;
  font-family: 'Comic Sans MS', cursive, sans-serif; /* WAJIB! - Pak Budi */
  padding: 20px;
  display: block !important; /* Sangat Penting! Jangan Diubah! */
}
```

"Permisi," Agus mencoba mengetuk pintu, yang sekarang terasa sedikit lebih jauh karena `padding` tambahan yang entah bagaimana diterjemahkan menjadi lapisan triplek baru di sekeliling kusen.

Pintu terbuka sedikit, memperlihatkan wajah lelah Bu Ida dari Keuangan. "Ada apa, Gus? Kamu tidak lihat kita sedang `rendering` laporan triwulanan?"

"Saya hanya perlu stempel untuk KR-7B..."

"Oh, formulir itu sekarang masuk kategori `span`," kata Bu Ida sambil menghela napas. "Peraturannya baru. Semua dokumen `inline` seperti `span` harus melalui validasi `W3C` dulu di lantai tiga."

"Validasi... W3C?" Agus tergagap. "Untuk penjepit kertas?"

"Perintah Pak Budi!" seru Bu Ida, lalu menutup pintu dengan bunyi `klik` yang tegas, seolah menambahkan `cursor: not-allowed;` pada interaksi mereka.

## Konflik `z-index` dan Perebutan `Position: Absolute`

Kekacauan tidak berhenti di situ. Departemen Pertamanan, yang kantornya secara tradisional memiliki pemandangan terbaik ke arah taman kota (yang ironisnya selalu tampak kurang terawat), tiba-tiba menemukan jendela mereka tertutup oleh poster raksasa Departemen Kebersihan yang mengiklankan program "Buang Sampah Sesuai `DOCTYPE` Anda!". Rupanya, Pak Budi telah mendeklarasikan Departemen Kebersihan memiliki `z-index: 9999;` karena dianggap "prioritas utama demi `user experience` kota yang bersih".

Ini memicu perang dingin antar departemen. Bagian Kearsipan, yang dipimpin oleh Bu Retno yang legendaris galaknya, mendeklarasikan seluruh area mereka sebagai `position: absolute; top: 0; left: 0;` dalam upaya simbolis untuk menegaskan independensi arsip dari struktur `DOM` Balai Kota yang semakin kacau. Mereka bahkan menempelkan kertas bertuliskan `#arsip { visibility: hidden; }` di pintu masuk, berharap tidak ada yang mengganggu mereka. Tentu saja, ini hanya membuat orang semakin penasaran.

Dialog di kantin menjadi semakin aneh. Para pegawai tidak lagi membicarakan gosip atau pertandingan bola semalam, melainkan berdebat sengit tentang apakah warna dinding koridor (#F5F5DC - Beige) sudah sesuai dengan `color-contrast ratio` standar aksesibilitas, atau apakah tangga utama memerlukan `box-shadow` untuk "efek tiga dimensi yang lebih dinamis".

Pak Walikota sendiri, seorang pria paruh baya yang lebih peduli pada jadwal makan siangnya daripada `responsive design`, tampak tidak terpengaruh. Ketika ditanya pendapatnya tentang renovasi CSS ini, beliau hanya bergumam, "Selama kopinya tetap `hot` dan `strong`, saya `fine`. Tapi tolong sampaikan pada Budi, tombol lift itu sebaiknya jangan diberi `hover effect` yang mengeluarkan suara 'ping!' setiap kali disentuh. Cukup mengganggu saat saya sedang berpikir."

## Resolusi (atau Kekurangan Resolusi)

Puncak kekacauan terjadi saat Pak Budi mencoba mengimplementasikan "Tata Letak Fleksibel" atau `Flexbox` untuk ruang rapat utama. Ia menyuruh beberapa staf senior berdiri berjajar dan mencoba mengatur `justify-content: space-between;` dan `align-items: center;` secara fisik. Hasilnya adalah beberapa punggung terkilir dan sebuah vas bunga antik pecah.

Akhirnya, setelah insiden di mana petugas kebersihan secara tidak sengaja menghapus `stylesheet` utama (yang ternyata hanya selembar kertas A4 berisi coretan Pak Budi yang ditempel di dinding ruang server dengan selotip), sistem kembali ke pengaturan `default`. Pintu-pintu kembali ke warna aslinya (kebanyakan krem pudar), poster `DOCTYPE` diturunkan, dan lorong-lorong kembali menjadi labirin yang membingungkan seperti sedia kala, tanpa `margin` atau `padding` artifisial.

Pak Budi dipindahkan ke Bagian Pengelolaan Tempat Sampah Daur Ulang Digital, sebuah posisi yang tidak ada yang tahu apa artinya. Agus Salim akhirnya berhasil mendapatkan stempel untuk formulir KR-7B/Revisi-4, meskipun sekarang sudah terlambat tiga minggu.

Balai Kota Kota Entah-Dimana kembali ke rutinitasnya yang membosankan namun dapat diprediksi. Namun, sisa-sisa eksperimen CSS Pak Budi masih terasa. Beberapa pegawai masih secara refleks mencari tombol `Ctrl+Z` ketika membuat kesalahan, dan ada rumor bahwa Bu Retno di Kearsipan diam-diam masih menerapkan `overflow: hidden;` pada tumpukan dokumen yang tidak ingin ia tangani. Kehidupan, seperti halnya kode yang buruk, terus berjalan dengan caranya sendiri yang aneh dan seringkali tidak efisien.

---
**Illustration:** "A chaotic city hall office interior where confused civil servants navigate hallways blocked by giant signs reading 'MARGIN-ADJUSTMENT'. One door is painted garish lime green with CSS code printed on it. Another office window is blocked by a giant poster about trash disposal according to 'DOCTYPE'. In the center, a man in a suit (Pak Budi) is trying to physically arrange annoyed senior staff members like elements in a flexbox layout, pointing wildly. The overall style is whimsical, slightly absurd, and bureaucratic."