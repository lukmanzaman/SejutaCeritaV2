# Hujan yang Digerakkan oleh Perintah DOS

### Prolog: Ritual Digital yang Tak Biasa

Di sebuah desa kecil bernama Kampung Bitwise, terdapat sebuah tradisi kuno yang sangat tidak biasa. Tidak seperti desa-desa lain yang mengadakan tarian hujan dengan gerakan yang anggun dan penuh makna spiritual, di Kampung Bitwise, tarian hujan dilakukan dengan melibatkan komputer tua yang menjalankan sistem operasi DOS. Ya, benar, DOS—bukan semacam nama dewa hujan eksotis, melainkan Disk Operating System, teknologi komputer dari era ketika layar hitam dengan tulisan hijau adalah pemandangan modern.

Tradisi ini dimulai sekitar dua dekade lalu ketika seorang insinyur komputer bernama Pak Sugeng, yang baru saja pensiun dari pekerjaannya di kota, kembali ke desa. Setelah menyaksikan beberapa kali tarian hujan tradisional yang gagal mendatangkan setetes pun air dari langit, ia memutuskan untuk "meng-upgrade" metode mereka menggunakan teknologi paling mutakhir yang ia kenal pada waktu itu: sebuah komputer IBM XT 5160.

### Bab 1: Komputer yang Membawa Hujan

Komputer tersebut, yang kini dijuluki "Mbah DOS" oleh warga, menjadi inti dari ritual tahunan. Prosedurnya cukup jelas, setidaknya menurut standar Kampung Bitwise. Pak Sugeng akan memulai dengan mengetikkan beberapa baris kode di layar hitam Mbah DOS, yang tampaknya lebih seperti mantra daripada program:

```
C:\>CALL HUJAN.BAT
```

Kemudian, para warga akan mulai menari di sekitar komputer tersebut dengan gerakan yang tampak seperti kombinasi antara tarian Jawa klasik dan seseorang yang baru pertama kali memakai sepatu roda. Menurut legenda desa, jika Mbah DOS berhasil menjalankan program tanpa error, hujan akan turun dalam waktu kurang dari 24 jam. Jika tidak, maka program akan menampilkan pesan "Bad command or file name," dan warga harus menyalahkan Pak Sugeng atas kekeringan yang terjadi.

### Bab 2: Masalah Kernel Panic (Bukan yang Anda Pikirkan)

Pada suatu tahun yang sangat kering, masalah serius muncul. Mbah DOS mulai bertingkah aneh. Setiap kali Pak Sugeng mengetikkan perintah ritual, layar hanya menampilkan pesan:

```
Out of Memory Error
```

Pak Sugeng panik. Ini adalah masalah terbesar yang pernah dihadapinya sejak ia secara tidak sengaja menghapus file tugas akhir kuliahnya di tahun 1985. Para warga mulai resah. Beberapa bahkan mulai menyarankan agar mereka kembali ke metode "manual"—tarian hujan tradisional tanpa komputer. Namun, bagi Sugeng, menyerah pada teknologi adalah penghinaan besar terhadap seluruh kariernya.

Sugeng memutuskan untuk memanggil keponakannya, Raka, seorang programmer muda yang bekerja di perusahaan startup di Jakarta. Raka datang dengan laptop modern yang mampu menjalankan simulasi cuaca, tetapi Sugeng menolaknya mentah-mentah. "Ini soal kehormatan DOS!" katanya dengan nada dramatis.

### Bab 3: Debugging dan Tarian Sinkronisasi

Raka, meskipun skeptis, setuju untuk membantu. Setelah beberapa jam debugging, ia menemukan masalahnya: file HUJAN.BAT, yang selama ini dianggap sebagai inti dari ritual, sebenarnya hanyalah file kosong dengan satu baris kode:

```
ECHO HUJAN AKAN TURUN
```

"Apa-apaan ini, Pakde?" tanya Raka sambil mencoba menahan tawa.

Sugeng dengan wajah merah menjelaskan bahwa ia tidak pernah benar-benar mengerti cara kerja DOS. Ia hanya meniru sesuatu yang ia lihat di buku panduan pemrograman lama. Namun, entah bagaimana, setiap kali file itu dijalankan selama ritual, hujan benar-benar turun. Sugeng bersikeras bahwa ini pasti sesuatu yang "lebih besar dari logika manusia," meskipun yang lebih mungkin adalah kebetulan aneh yang diperkuat oleh keyakinan kolektif warga.

Raka mencoba menjelaskan bahwa komputer tidak memiliki kekuatan magis, tetapi Sugeng tetap kukuh. "Kalau begitu, buatlah program yang benar-benar bisa memanggil hujan," katanya.

### Bab 4: Solusi yang Tak Terduga

Raka akhirnya memutuskan untuk menulis program sederhana yang menggunakan algoritma pseudo-acak untuk menentukan apakah hujan akan turun atau tidak. Program tersebut terlihat seperti ini:

```
@ECHO OFF
SET /A HUJAN=%RANDOM% %% 2
IF %HUJAN%==0 (
    ECHO HUJAN AKAN TURUN
) ELSE (
    ECHO HUJAN TIDAK AKAN TURUN
)
```

Ketika program ini dijalankan di tengah tarian warga, pesan "HUJAN AKAN TURUN" muncul di layar. Warga bersorak, dan Sugeng merasa sangat puas. Beberapa jam kemudian, hujan benar-benar turun, memperkuat keyakinan semua orang bahwa Mbah DOS adalah artefak digital yang diberkahi kekuatan ilahi.

### Epilog: Kebenaran yang Tersembunyi

Yang tidak diketahui oleh warga adalah bahwa Raka telah mengintip ramalan cuaca sebelum menulis program tersebut. Ia tahu bahwa hujan memang diperkirakan turun sore itu. Namun, ia memutuskan untuk membiarkan warga percaya pada keajaiban DOS. "Mungkin sedikit keajaiban palsu adalah hal yang baik," pikirnya sambil mengemas laptopnya.

Sementara itu, Sugeng mulai merancang rencana untuk memperbarui Mbah DOS dengan teknologi baru. "Mungkin kita bisa mencoba Windows 3.1 tahun depan," katanya dengan penuh semangat. Namun, ketika ia menyampaikan idenya pada warga, mereka hanya menatapnya dengan tatapan ngeri. "Jangan macam-macam, Sugeng," kata kepala desa. "Kita tidak ingin merusak keseimbangan alam."

---

**Ilustration:** "a whimsical village ritual with villagers dancing around an old DOS computer, displayed on a CRT monitor, in the middle of a tropical jungle, during a sunny day, with comedic expressions of panic and hope"