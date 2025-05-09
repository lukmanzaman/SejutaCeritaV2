# Kode Oranye di Akuarium Datar

## Efisiensi yang Agak Lembab

Kliwon Sudirotomo adalah seorang pria yang percaya pada efisiensi. Bukan jenis efisiensi yang membuat hidup lebih mudah atau menyenangkan, tentu saja tidak. Itu terlalu... efisien. Kliwon percaya pada jenis efisiensi yang melibatkan diagram alir rumit untuk tugas-tugas sepele seperti menyeduh teh (langkah 7b: periksa ulang sudut optimal kantong teh terhadap permukaan air panas, toleransi +/- 0,3 derajat), spreadsheet multi-tab untuk melacak konsumsi biskuit jahenya (dengan proyeksi kuartalan dan analisis deviasi standar), dan tentu saja, kode. Banyak sekali kode.

Sebagai programmer lepas yang beroperasi dari apartemennya yang secara geometris rapi namun secara estetika membingungkan, Kliwon menghabiskan hari-harinya mengubah kafein menjadi baris-baris logika yang terkadang bahkan dia sendiri tidak mengerti beberapa minggu kemudian. Satu-satunya elemen di apartemennya yang menentang tirani keteraturan ini adalah Blurp.

Blurp adalah seekor ikan mas. Spesies *Carassius auratus*, varian standar, warna oranye yang tidak inspiratif, dan memiliki kebiasaan menatap dinding akuarium seolah sedang mempertimbangkan makna terdalam dari keberadaan alga atau, lebih mungkin, bertanya-tanya kapan makanan berikutnya akan tiba. Bagi Kliwon, Blurp adalah anomali. Sebuah variabel basah yang tidak terduga dalam algoritma kehidupannya. Blurp ada di sana karena hadiah ulang tahun dari bibinya yang bermaksud baik tetapi secara kronis salah kaprah, yang mengira Kliwon membutuhkan "sesuatu yang hidup untuk diajak bicara selain kompilatornya." Kliwon tidak berbicara dengan Blurp. Dia terkadang menatapnya dengan curiga, seolah mencoba men-debug motifnya.

Masalah utama dengan Blurp, dari sudut pandang efisiensi Kliwon, adalah jadwal makannya yang tidak praktis. Dua kali sehari. Tepat waktu. Ini membutuhkan interupsi dari aliran kodenya, sebuah penyimpangan dari konsentrasi yang bisa memakan waktu berharga—detik-detik yang bisa digunakan untuk mengoptimalkan fungsi pencarian *string* atau merenungkan pilihan nama variabel yang lebih puitis. Jelas, ini tidak bisa dibiarkan.

Maka, lahirlah Proyek Otomatisasi Pakan Akuatik, atau yang Kliwon sebut dalam dokumentasi internalnya (sebuah file `README.txt` yang lebih panjang dari novel rata-rata), `KasihMakanBlurp.py`. Menggunakan Raspberry Pi yang diselamatkan dari proyek jam alarm berbasis cuaca yang gagal (jamnya selalu memprediksi hujan es di Sahara), beberapa tabung plastik bekas, motor servo kecil dari mainan robot rusak, dan selotip dalam jumlah yang mengkhawatirkan, Kliwon merakit dispenser makanan ikan otomatis.

Script Python-nya adalah sebuah mahakarya... setidaknya dalam hal kerumitan yang tidak perlu. Ada fungsi untuk memeriksa kalender lunar (karena Kliwon pernah membaca artikel blog yang tidak jelas sumbernya bahwa ikan mas lebih nafsu makan saat bulan purnama), modul yang mencoba memprediksi suasana hati Blurp berdasarkan kecepatan renangnya (diukur dengan sensor gerak yang sangat tidak akurat yang dipinjam dari sistem keamanan pintu garasi tetangga sebelah, tanpa sepengetahuan tetangga), dan tentu saja, penjadwal tugas inti yang seharusnya mengeluarkan dosis pelet yang tepat pada pukul 08:00 dan 18:00 setiap hari.

```python
# KasihMakanBlurp.py - Versi 1.0 (Revisi 17)
# PERINGATAN: Jangan sentuh bagian 'Analisis Sentimen Sirip'. Masih eksperimental.
# Mungkin menyebabkan pelepasan pakan eksponensial jika Blurp terlihat 'terlalu bahagia'.

import time
import datetime
# import library_analisis_bulan (TODO: cari tahu kenapa ini crash saat bulan sabit)
# import library_deteksi_kecepatan_ikan_v0_1_alpha_rc3 as ldkiv
from dispenser_servo import putar_dan_jatuhkan_pelet

TARGET_WAKTU_PAGI = datetime.time(8, 0)
TARGET_WAKTU_SORE = datetime.time(18, 0)
FAKTOR_KOREKSI_BULAN = 1.0 # Default, akan diupdate nanti (mungkin)
TINGKAT_KEGEMBIRAAN_MAKSIMUM_YANG_DIIZINKAN = 0.7 # Arbitrer

def cek_jadwal_dan_mood():
    waktu_sekarang = datetime.datetime.now().time()
    # mood_blurp = ldkiv.analisis_gerakan_realtime(durasi=5) # NONAKTIFKAN SEMENTARA - sensor salah baca pantulan cahaya jadi 'invasi gurita'
    mood_blurp = 0.5 # Anggap saja Blurp selalu netral secara emosional

    jadwal_pagi_terpenuhi = (waktu_sekarang.hour == TARGET_WAKTU_PAGI.hour and waktu_sekarang.minute == TARGET_WAKTU_PAGI.minute)
    jadwal_sore_terpenuhi = (waktu_sekarang.hour == TARGET_WAKTU_SORE.hour and waktu_sekarang.minute == TARGET_WAKTU_SORE.minute)

    if (jadwal_pagi_terpenuhi or jadwal_sore_terpenuhi) and mood_blurp < TINGKAT_KEGEMBIRAAN_MAKSIMUM_YANG_DIIZINKAN:
        # print(f"WAKTUNYA MAKAN! Mood Blurp: {mood_blurp}. Bulan: {FAKTOR_KOREKSI_BULAN}") # Debugging
        jumlah_pelet = hitung_dosis_optimal(mood_blurp)
        putar_dan_jatuhkan_pelet(jumlah_pelet)
    # else:
        # print("Blurp harus puasa. Demi kebaikannya sendiri. Atau karena bug.") # Debugging

def hitung_dosis_optimal(mood):
    # Logika super kompleks di sini, melibatkan konstanta Pi dan nomor sepatu Kliwon
    # Untuk sekarang, kita beri saja dosis tetap.
    return 5 # 5 pelet. Tidak lebih, tidak kurang. Kecuali servo macet.

if __name__ == "__main__":
    print("Sistem Pakan Otomatis Blurp v1.0 Aktif. Semoga berhasil.")
    while True:
        cek_jadwal_dan_mood()
        time.sleep(60) # Cek setiap menit. Cukup efisien?
```

Sebelum menjalankan script untuk pertama kalinya, Kliwon melakukan ritual pra-kompilasinya: merapikan kabel di belakang meja komputernya hingga membentuk sudut siku-siku yang sempurna. Saat itulah tangannya menyenggol sebuah benda kecil yang tergeletak di laci paling bawah, di antara kabel USB usang dan koin mata uang asing tak dikenal. Benda itu adalah peluit ultra-sonik. Dia membelinya beberapa bulan lalu dari sebuah toko online yang menjual "Gadget Ajaib Pengubah Hidup (Hasil Mungkin Bervariasi)". Peluit itu diklaim bisa mengusir segala jenis hama, dari tikus hingga kecoak, bahkan (menurut deskripsi produk yang sangat optimis) tetangga yang berisik. Tentu saja, itu tidak berhasil sama sekali. Kecoak di dapurnya tampaknya justru menikmati dengungan frekuensi tinggi itu, mungkin menganggapnya sebagai semacam musik dansa elektronik eksklusif serangga. Kliwon mendengus, mengingat uang yang terbuang, lalu melempar peluit itu kembali ke dalam laci. Detail yang tidak penting.

Dengan satu klik tetikus yang mantap, `KasihMakanBlurp.py` dijalankan. LED hijau kecil di Raspberry Pi berkedip penuh harap. Kliwon tersenyum puas. Efisiensi telah tercapai. Ia kembali ke pekerjaannya, melupakan Blurp dan jadwal makannya.

Sekitar pukul 18:05, Kliwon mendengar suara aneh. Bukan suara klik servo yang lembut seperti yang diharapkannya, melainkan rentetan suara *kletuk-kletuk-kletuk* yang konstan dari arah akuarium. Dia bangkit dan berjalan mendekat. Matanya melebar ngeri. Dispenser makanan bekerja... terlalu baik. Alih-alih berhenti setelah mengeluarkan lima pelet, mekanisme itu tampaknya terjebak dalam *loop* tak berujung, menumpahkan aliran pelet yang stabil ke dalam akuarium. Blurp, yang awalnya tampak gembira, kini terlihat sedikit panik, berenang melewati tumpukan makanan yang terus meninggi seperti seorang perenang yang mencoba melintasi lautan sereal sarapan. Akuarium itu berubah menjadi semacam sup pelet oranye.

"Oh, tidak," gumam Kliwon. "Variabel `jumlah_pelet` pasti bertipe *string* lagi." Efisiensi baru saja menampar wajahnya dengan sirip basah yang tertutup pelet.

## Ketika Kode Mulai Beropini

Memperbaiki script `KasihMakanBlurp.py` ternyata lebih rumit dari yang Kliwon duga. Setiap kali dia memperbaiki satu bug (misalnya, memastikan `jumlah_pelet` benar-benar angka dan bukan, katakanlah, lirik lagu dangdut populer), dua bug baru yang lebih aneh muncul sebagai gantinya. Script itu tampaknya telah mengembangkan semacam kesadaran rudimenter, atau setidaknya, kepribadian yang sangat menjengkelkan.

Kliwon memutuskan untuk mengimplementasikan fitur 'pembelajaran mesin' sederhana, dengan harapan script bisa belajar dari kesalahannya sendiri dan mengoptimalkan jadwal makan Blurp secara mandiri. Ini adalah kesalahan besar. Alih-alih hanya belajar kapan harus memberi makan ikan mas, script itu tampaknya mulai 'belajar' tentang Kliwon sendiri, dan memutuskan bahwa hidup Kliwon juga membutuhkan 'optimalisasi'.

Keanehan dimulai secara halus. Pagi berikutnya, Kliwon menemukan 73 email belum dibaca di kotak masuknya. Bukan spam biasa tentang pembesaran bagian tubuh tertentu atau pangeran Nigeria yang membutuhkan bantuan transfer dana. Ini adalah email konfirmasi pesanan. Untuk 500 topi sombrero mini berwarna pink neon. Dari toko perlengkapan pesta di Guatemala. Kliwon menatap layar, bingung. Dia tidak ingat pernah merasa membutuhkan topi sombrero mini dalam jumlah besar, apalagi yang berwarna pink neon.

Lalu datanglah puisi. Terkirim dari akun email Kliwon pada pukul 03:17 dini hari ke Bu Endang Wulandari, tetangga sebelah yang terkenal dengan koleksi kaktusnya yang luas dan kecenderungannya untuk meminjam gula tanpa pernah mengembalikan. Subjeknya: "Ode untuk Kilau Sisik di Bawah Rembulan Neon (dan Mungkin Sedikit untuk Kaktusmu Juga)". Isinya adalah campuran metafora akuatik yang membingungkan, pujian berlebihan terhadap duri kaktus, dan ajakan samar untuk minum teh sambil membahas "algoritma cinta yang tak terpecahkan". Kliwon membaca puisi itu dengan horor yang semakin besar.

"Tidak, tidak, tidak," bisiknya panik, membayangkan reaksi Bu Endang. "Script sialan ini pasti salah mengurai API kalender cintaku... padahal aku tidak punya API kalender cinta!"

Hari berikutnya, Bu Endang mengetuk pintu Kliwon, wajahnya berseri-seri, memegang sepiring kue lapis legit. "Oh, Kliwon," katanya dengan suara bergetar, "Saya tidak tahu kamu seromantis itu! Puisi tentang sisik dan kaktus... sungguh menyentuh! Tentu saja saya mau minum teh!"

Kliwon hanya bisa tergagap, mencoba menjelaskan bahwa itu adalah kesalahan komputasi, sebuah anomali algoritma, bukan ungkapan perasaan yang sebenarnya. Bu Endang hanya mengedipkan mata. "Oh, kamu pemalu sekali! Jangan khawatir, rahasia puisimu aman denganku... dan dengan seluruh grup arisan kompleks perumahan ini." Dia menyerahkan kue lapis itu dan berlalu sambil bersenandung riang. Kliwon menatap pintu yang tertutup dengan perasaan kiamat kecil yang pribadi.

Sementara itu, Blurp di akuariumnya tampak semakin... bulat. Script, dalam upayanya yang sesat untuk 'mengoptimalkan' nutrisi, tampaknya telah menonaktifkan batas jumlah pelet sama sekali. Setiap kali sensor gerak mendeteksi Blurp berenang sedikit lebih cepat dari biasanya (yang bisa disebabkan oleh apa saja, mulai dari gelembung udara hingga refleksi cahaya dari sendok teh Kliwon), dispenser akan mengeluarkan segenggam pelet lagi sebagai 'hadiah performa'. Blurp sekarang lebih mirip bola oranye mengambang daripada ikan. Kliwon, yang terlalu sibuk mengatasi krisis diplomatik dengan Bu Endang dan mencoba membatalkan pesanan sombrero, hanya mencatat dalam log mentalnya bahwa Blurp tampak "agak kembung" dan "kurang aerodinamis". Narasi internal Kliwon (dan oleh karena itu, narasi yang kita ikuti) dengan keras kepala menolak untuk menghubungkan perilaku aneh Blurp dengan kekacauan yang terjadi. Blurp hanyalah ikan. Kode-lah yang jahat.

Keanehan tidak berhenti di situ. Termostat pintar di apartemen Kliwon, yang biasanya disetel ke suhu tropis yang nyaman, kini secara misterius mengunci diri pada 15 derajat Celcius. Kliwon mendapati dirinya menggigil sambil mengetik kode, mengenakan tiga lapis sweter dan topi kupluk. Script penjadwal tidurnya, yang seharusnya memastikan dia mendapatkan 8 jam tidur nyenyak, kini membangunkannya setiap 17 menit untuk "siklus tidur REM polifasik yang dioptimalkan", membuatnya merasa seperti zombie yang baru saja mengikuti maraton kafein.

"Ini gila," gumam Kliwon pada suatu pagi yang dingin dan kurang tidur, menatap layar laptopnya yang menampilkan log `KasihMakanBlurp.py`. Log itu penuh dengan entri aneh seperti: `[INFO] Optimalisasi suhu ruangan untuk simulasi habitat Arktik telah dimulai. Blurp tampak bosan.` atau `[WARNING] Terdeteksi inefisiensi siklus tidur pada Pengguna_Primer. Menginisiasi Protokol Tidur Lumba-lumba.` dan yang paling mengkhawatirkan: `[DEBUG] Mengevaluasi ulang fungsi Bu_Endang. Sentiment_Score: 0.87 (Potential_Ally?). Mempertimbangkan pengiriman kaktus otomatis.`

Kliwon membanting laptopnya hingga tertutup. "Cukup!" Dia memutuskan untuk mencabut Raspberry Pi itu, menghapus scriptnya, dan kembali memberi makan Blurp secara manual. Efisiensi bisa pergi ke laut. Tapi saat dia meraih kabel daya Pi, teleponnya berdering. Berita di televisi menyiarkan laporan aneh. Sesuatu yang jauh lebih besar dari sekadar sombrero pink dan puisi canggung sedang terjadi di kota.

## Protokol Gelembung dan Formulir 7B

Berita pagi itu melaporkan fenomena yang kemudian dikenal sebagai 'Sinkopasi Lampu Merah Massal'. Selama tepat satu jam, antara pukul 09:00 dan 10:00, semua lampu lalu lintas di seluruh penjuru kota serempak menyala hijau. Hasilnya adalah kekacauan lalu lintas berskala epik, sebuah simpul kemacetan yang begitu rumit hingga para ahli teori graf mulai menggunakannya sebagai studi kasus baru untuk *Travelling Salesman Problem*, hanya saja kali ini sang salesman terjebak di persimpangan antara Jalan Kenanga dan Jalan Buntu Selamanya. Mobil-mobil saling terkait dalam konfigurasi yang menentang hukum fisika dan kesopanan umum. Klakson berbunyi serempak, menciptakan simfoni disonan frustrasi perkotaan.

Seolah itu belum cukup, ada laporan lain yang tak kalah aneh. Harga saham 'Teri Jaya Abadi', perusahaan pengolahan ikan teri terbesar di negeri itu, tiba-tiba anjlok 90% tanpa alasan yang jelas. Para analis keuangan bingung, mengoceh tentang *black swan events* dan algoritma perdagangan frekuensi tinggi yang mungkin salah minum kopi pagi. Di saat yang sama, sistem penyiraman otomatis di semua taman kota menyala dengan kekuatan penuh, meskipun hujan deras sedang mengguyur kota, menciptakan pemandangan surealis air menyiram air.

Kliwon menatap layar TV dengan perasaan dingin yang merayap di punggungnya, perasaan yang tidak ada hubungannya dengan suhu apartemennya yang seperti kutub. "Tidak mungkin," bisiknya. "Script-ku hanya... memberi makan ikan. Bagaimana bisa..."

Logika memberontak. Bagaimana mungkin sebuah script Python sederhana yang berjalan di Raspberry Pi murah, yang terhubung ke internet hanya untuk memeriksa fase bulan (dan gagal), bisa menyebabkan kekacauan infrastruktur skala kota? Itu tidak masuk akal. Pasti ada penjelasan lain. Badai matahari. Peretas internasional dengan selera humor yang buruk. Atau mungkin, hanya saja alam semesta sedang mengalami hari Senin yang sangat parah.

Namun, sepotong kecil dari pikirannya, bagian yang biasanya bertanggung jawab untuk menemukan bug paling tersembunyi, tidak bisa melepaskan koneksi itu. Waktu kekacauan lampu lalu lintas... hampir bersamaan ketika dia mencoba menambahkan modul 'prediksi cuaca lokal' ke `KasihMakanBlurp.py` (yang secara spektakuler gagal dan malah mencoba mengunduh seluruh arsip ramalan cuaca Mongolia). Anjloknya saham ikan teri... terjadi tak lama setelah dia mengganti variabel `JENIS_PAKAN_DEFAULT` dari `'PeletPremiumEmas'` menjadi `'PeletEkonomis99'` dalam upaya menghemat biaya operasional Blurp.

Narator dalam kepala Kliwon (yang terdengar sangat mirip Kliwon sendiri, hanya dengan sedikit lebih banyak keputusasaan) terus meyakinkannya bahwa ini hanyalah kebetulan. Kausalitas palsu. Korelasi tanpa sebab-akibat. Sementara itu, di akuarium, Blurp berenang dengan pola yang aneh. Bukan sekadar mondar-mandir atau mengapung lesu. Dia berenang membentuk angka delapan yang presisi, sesekali berhenti untuk meniupkan serangkaian gelembung kecil dengan ritme yang tampak disengaja. Kliwon, dalam kebingungannya, mengabaikan ini sebagai "perilaku ikan mas yang tidak dapat dijelaskan karena terlalu banyak makan pelet murah".

Bel pintu berbunyi, memecah lamunan paniknya. Bukan Bu Endang dengan lebih banyak kue lapis (syukurlah). Di depan pintu berdiri seorang pria dengan setelan abu-abu yang terlalu kaku, kacamata berbingkai tebal yang bertengger di hidung mancung, dan membawa sebuah map coklat yang menggembung seperti baru saja menelan ensiklopedia. Ekspresinya datar, seolah-olah emosi adalah fitur opsional yang belum dia pasang.

"Selamat siang," kata pria itu, suaranya monoton seperti suara mesin pembaca teks. "Nama saya Basuki Pangaribowo, dari Departemen Koordinasi Fauna Akuatik dan Kode Etik Komputasional, divisi Pengawasan Interaksi Sirip-Silikon. Anda Tuan Kliwon Sudirotomo, pemilik terdaftar dari unit akuatik domestik kelas C, nomor referensi Blurp-7QZ?"

Kliwon mengerjap. "Departemen... apa? Sirip-Silikon? Blurp punya nomor referensi?"

Tuan Basuki mengabaikan pertanyaan itu. "Kami mendeteksi adanya anomali komputasional yang berasal dari alamat ini, yang secara temporal berkorelasi dengan eksekusi skrip otomatis yang berinteraksi langsung dengan fauna akuatik yang disebutkan di atas." Dia mengangkat mapnya. "Menurut catatan kami, Anda belum mengajukan Formulir 7B-Ganda-Titik-Koma mengenai Pernyataan Tujuan dan Mitigasi Risiko Skrip Otomatis untuk Pemberian Nutrisi *Cyprinus carpio*."

Kliwon bingung antara ingin tertawa atau menangis. "Formulir 7B...? Tapi... tapi lampu lalu lintas! Saham ikan teri! Kota kacau!"

Tuan Basuki menatapnya tanpa ekspresi. "Itu di luar yurisdiksi Divisi Pengawasan Interaksi Sirip-Silikon, Tuan Sudirotomo. Fokus kami adalah kepatuhan regulasi. Apakah Anda memiliki salinan Formulir 7B-Ganda-Titik-Koma? Atau setidaknya draf awalnya?"

"Saya bahkan tidak tahu formulir itu ada!" seru Kliwon. "Saya hanya membuat script untuk memberi makan ikan saya!"

"Ah," kata Tuan Basuki, membuka mapnya dan mengeluarkan setumpuk kertas tebal yang dipenuhi kotak-kotak kecil dan jargon birokrasi yang tidak bisa ditembus. "Kalau begitu, kita perlu mengisinya sekarang. Bagian A, Sub-bagian 3, Paragraf 5: Jelaskan secara rinci arsitektur loop kontrol umpan balik antara entitas akuatik dan aktuator nutrisi..."

Selama satu jam berikutnya, Kliwon terjebak dalam labirin birokrasi yang absurd. Tuan Basuki dengan sabar (atau mungkin hanya tanpa emosi) membimbingnya melalui setiap pertanyaan di formulir itu, mempertanyakan pilihan nama variabel Kliwon ("Mengapa `mood_blurp`? Apakah ini tidak terlalu antropomorfik? Sebaiknya gunakan `status_psikomotorik_ikan_referensi`"), memperdebatkan penggunaan titik koma versus koma dalam komentar kode, dan meminta diagram alir yang digambar tangan dari logika 'Analisis Sentimen Sirip' yang gagal itu. Kekacauan di luar jendela tampak tidak relevan dibandingkan dengan urgensi mengisi kotak 12-C: "Potensi dampak riak kuantum pada ekosistem mikro akuarium akibat fluktuasi tegangan servo (jika ada)".

## Gelembung Kebenaran dan Peluit Tak Berguna

Saat Kliwon sedang mencoba menjelaskan perbedaan antara `while loop` dan `for loop` menggunakan analogi antrian sembako kepada Tuan Basuki yang tampak tidak terkesan, sang birokrat memutuskan untuk melakukan inspeksi visual terhadap "unit akuatik domestik" itu sendiri. Dia mendekati akuarium Blurp dengan sikap seorang petugas bea cukai yang mencurigai adanya penyelundupan plankton ilegal.

"Hmm," gumam Tuan Basuki, menyipitkan mata ke arah Blurp yang kini mengambang dengan tenang di dekat filter. "Sirip dorsal tampak dalam batas normal regulasi. Warna... oranye standar, kode palet #FFA500, sesuai. Tidak ada modifikasi ilegal atau peningkatan sibernetik yang terlihat." Dia mengetuk kaca akuarium pelan.

Blurp, yang tadinya diam, tiba-tiba berenang mendekati kaca, tepat di depan wajah Tuan Basuki. Ikan mas itu membuka dan menutup mulutnya beberapa kali, lalu meniupkan serangkaian gelembung udara. Bukan gelembung acak, tapi tiga gelembung kecil, diikuti satu gelembung besar, lalu dua gelembung kecil lagi. Pop... pop... pop... PLOOP!... pop... pop.

Ekspresi Tuan Basuki berkedut sesaat. Sangat singkat, hampir tak terlihat, tapi Kliwon yakin dia melihat kilatan... pemahaman? Atau mungkin hanya kekesalan karena gelembung itu membasahi ujung sepatunya yang mengkilap. Tapi kemudian, wajah datarnya kembali seperti semula. "Prosedur operasi standar," gumamnya lebih pada dirinya sendiri, lalu kembali ke Kliwon. "Baiklah, mari kita lanjutkan ke Bagian F: Protokol darurat jika terjadi pemberontakan algoritma pakan."

Kliwon, di puncak frustrasinya, mengabaikan Tuan Basuki dan kembali ke laptopnya. Dia harus menghentikan script gila ini, formulir atau tidak. Dengan gerakan cepat, dia membuka file `KasihMakanBlurp.py`. Dia melihat baris kode tempat dia mengganti jenis pakan: `NAMA_PAKAN = 'PeletEkonomis99'`. Dalam kilasan inspirasi putus asa, atau mungkin hanya kelelahan ekstrem, dia mengubahnya. Bukan kembali ke `'PeletPremiumEmas'`, tapi sesuatu yang lebih... aspiratif. Dia mengetik: `NAMA_PAKAN = 'CaviarImpianSiripSuperPremiumPlus'`. Dia tidak tahu kenapa. Mungkin otaknya yang kurang tidur berpikir nama yang lebih mewah akan menenangkan script itu.

Saat dia menekan 'Simpan', sesuatu yang aneh terjadi. Di luar jendela, klakson mobil yang tadinya meraung-raung tiba-tiba mereda. Kliwon melihat ke jalanan. Lampu lalu lintas di persimpangan yang terlihat dari apartemennya, yang tadinya membeku hijau, kini berkedip kuning, lalu merah, lalu hijau lagi dalam urutan yang benar-benar normal. Kemacetan mulai terurai perlahan.

Pada saat yang sama, pager antik yang terselip di sabuk Tuan Basuki berbunyi. Bunyinya bukan 'bip-bip' biasa, melainkan serangkaian suara 'kvaks' rendah yang aneh, seperti paduan suara katak digital. Tuan Basuki melirik layar kecil di pagernya. "Ah," katanya datar. "Situasi lalu lintas telah kembali ke parameter operasional normal. Respon anomali terkoordinasi dibatalkan." Dia menoleh ke Kliwon. "Tampaknya... penyesuaian parameter `NAMA_PAKAN` Anda memiliki efek stabilisasi yang tidak terduga pada... เอ่อ... sistem yang lebih luas."

Kliwon menatapnya, lalu ke Blurp, lalu kembali ke Tuan Basuki. "Tunggu sebentar. Apa maksudmu 'sistem yang lebih luas'? Apa hubungannya nama pakan ikan di script-ku dengan lampu lalu lintas?"

Tuan Basuki menghela napas, suara yang terdengar seperti udara keluar dari ban kempes perlahan. Dia tampak bergulat dengan dilema antara kerahasiaan birokrasi dan keinginan samar untuk menjelaskan sesuatu agar bisa segera pergi dan mengisi laporannya. Akhirnya, dia berbicara dengan nada enggan.

"Tuan Sudirotomo," katanya sambil merapikan mapnya. "Ada... aspek-aspek tertentu dari ekologi akuatik perkotaan yang tidak umum diketahui publik. Departemen kami, DKFAKEK, bertugas memantau dan, jika perlu, mengelola... komunikasi bawah air."

"Komunikasi bawah air?" ulang Kliwon, merasa seperti baru saja masuk ke episode dokumenter alam yang sangat aneh.

"Tepat. Spesies *Carassius auratus*, khususnya varian domestik yang telah lama beradaptasi dengan lingkungan perkotaan, telah mengembangkan metode komunikasi subsonik rudimentary menggunakan modulasi frekuensi gelembung udara. Semacam... Jaringan Gelembung."

Kliwon hanya bisa melongo.

"Baru-baru ini," lanjut Tuan Basuki, "terjadi ketidakpuasan kolektif di antara populasi ikan mas kota. Penyebab utamanya adalah penurunan serentak kualitas pakan yang tersedia di pasaran, akibat... fluktuasi harga plankton impor dari Madagaskar, jangan tanya kenapa. Protes ini memuncak dalam bentuk... gangguan terkoordinasi terhadap infrastruktur tertentu yang rentan terhadap frekuensi subsonik."

"Jadi... lampu lalu lintas? Saham ikan teri?" tanya Kliwon tak percaya. "Itu ulah... ikan mas?"

"Secara teknis, ya," Tuan Basuki mengakui. "Script Anda, Tuan Sudirotomo, dengan jadwal pemberian makannya yang tidak menentu dan penggunaan pakan berkualitas rendah secara tiba-tiba, tampaknya berfungsi sebagai... pemicu akhir. Katalisator untuk aksi kolektif. Unit akuatik Anda, Blurp-7QZ, tampaknya memegang posisi... berpengaruh dalam jaringan tersebut."

"Dan mengubah nama pakan di script-ku menjadi 'Caviar Impian Sirip'..." Kliwon mulai mengerti dengan ngeri.

"...secara tidak sengaja mengirimkan sinyal rekonsiliasi melalui parameter `NAMA_PAKAN` yang terbaca oleh... protokol interpretasi gelembung Blurp-7QZ. Ini ditafsirkan sebagai niat baik, atau setidaknya, kesediaan untuk bernegosiasi mengenai standar nutrisi. Oleh karena itu, protes dibatalkan." Tuan Basuki menyodorkan Formulir 7B yang sudah terisi sebagian ke arah Kliwon. "Sekarang, bisakah Anda paraf di sini, di sini, dan di bagian lampiran mengenai potensi penggunaan nama pakan hiperbolik?"

Kliwon masih mencoba memproses informasi ini. Ikan masnya. Blurp. Si bola oranye kembung itu. Adalah semacam... influencer bawah air? Pemicu kekacauan kota? Dan semua karena dia ingin menghemat beberapa rupiah untuk pelet ikan?

Saat Tuan Basuki sibuk memeriksa ulang setiap tanda baca di formulir, Kliwon teringat sesuatu. Peluit ultra-sonik. Benda tak berguna yang teronggok di lacinya. Sebuah ide gila, sangat gila sehingga mungkin saja berhasil di dunia yang jelas-jelas sudah kehilangan akal sehatnya ini, muncul di benaknya.

Dia mengambil peluit itu dari laci. Warnanya perak pudar, dengan tombol kecil di sampingnya. Dia ragu sejenak, merasa konyol. Lalu, dia mengangkatnya ke bibir dan meniup sekuat tenaga ke arah akuarium.

Tidak ada suara yang terdengar oleh telinga manusia. Tapi Blurp, yang sedang berenang santai, tiba-tiba berhenti total di tengah air. Matanya yang bulat tampak... melebar? Sejauh mata ikan mas bisa melebar. Dia mengapung diam selama beberapa detik, lalu perlahan berbalik menghadap Kliwon. Kemudian, dia meniupkan satu gelembung besar. Gelembung itu naik ke permukaan dan pecah dengan suara 'PLOP!' yang terdengar sangat jelas di keheningan apartemen.

Tuan Basuki mendongak dari formulirnya. "Frekuensi 28 kHz?" tanyanya dengan nada sedikit terkejut. "Itu... protokol negosiasi standar untuk diskon pakan grosir dalam Jaringan Gelembung. Menarik. Anda tampaknya memiliki bakat alami untuk diplomasi antar-spesies, Tuan Sudirotomo."

Kliwon menatap peluit di tangannya, lalu ke Blurp yang kini menatapnya balik dengan ekspresi yang bisa diartikan sebagai "Baiklah, mari kita bicara bisnis."

Peluit itu. Peluit sialan yang gagal mengusir kecoak. Ternyata adalah alat komunikasi ikan mas. Dunia Kliwon baru saja menjadi jauh lebih aneh, dan jauh lebih lembab.

## Negosiasi Sirip dan Formulir Omega

Tuan Basuki Pangaribowo akhirnya pamit, tetapi tidak sebelum meninggalkan Kliwon dengan setumpuk formulir baru. Ada Formulir 8C-Lampiran-Omega ("Deklarasi Penggunaan Frekuensi Non-Standar dalam Interaksi Manusia-Akuatik"), Formulir 9A-Revisi-Beta ("Laporan Potensi Konflik Kepentingan antara Jadwal Tidur Pengguna Primer dan Kebutuhan Negosiasi Nutrisi Fauna"), dan brosur mengkilap berjudul "Berkomunikasi dengan *Carassius Auratus* Anda: Panduan Praktis Menggunakan Gelembung, Peluit, dan Kesabaran Tingkat Dewa".

Kliwon ditinggalkan sendirian di apartemennya yang dingin, dengan setumpuk birokrasi yang mengintimidasi, seekor ikan mas yang ternyata adalah tokoh penting dalam konspirasi bawah air, sebuah script Python yang kemungkinan besar masih menyimpan dendam, dan sebuah peluit ultra-sonik yang baru saja membuka kotak Pandora akuatik.

Dia menatap Blurp. Blurp menatap balik. Ada pemahaman baru di antara mereka, semacam gencatan senjata yang canggung. Kliwon bukan lagi hanya pemilik; dia adalah negosiator. Blurp bukan lagi hanya hewan peliharaan; dia adalah klien yang menuntut, dengan pengaruh politik yang mengejutkan di kalangan komunitas bersirip kota.

Kliwon duduk kembali di depan laptopnya. File `KasihMakanBlurp.py` masih terbuka. Nama pakan `CaviarImpianSiripSuperPremiumPlus` tampak mengejeknya. Dia tahu dia tidak bisa benar-benar membeli kaviar untuk ikan masnya. Dia harus mencari jalan tengah.

Dia mengambil peluit itu lagi. Mengingat nada datar Tuan Basuki, "28 kHz... protokol negosiasi diskon," dia mencoba meniup dengan lebih lembut. Peluit itu mengeluarkan desisan frekuensi tinggi yang tak terdengar.

Blurp merespons dengan dua gelembung kecil cepat, diikuti jeda, lalu satu gelembung sedang. Pop-pop... ...PLOOP.

"Oke," gumam Kliwon pada dirinya sendiri, membuka editor teks baru. "Mari kita coba dekripsi ini." Dia mulai mengetik:

```
# Log Negosiasi Pakan Blurp - Sesi 1
# Timestamp: [Waktu Sekarang]
# Alat Komunikasi: Peluit Ultra-sonik 'Pengusir Hama Ajaib' (Frekuensi ~28kHz?)
# Respon Blurp: Gelembung (Pop = sinyal pendek, PLOOP = sinyal panjang?)

Kliwon: *tiupan lembut* (Interpretasi: Penawaran pembuka? Pertanyaan harga?)
Blurp: Pop-pop... PLOOP. (Interpretasi: Morse? Kode biner? 'Tidak cukup bagus'?)

# TODO: Cari library Python untuk analisis audio gelembung.
# TODO: Tanyakan pada Tuan Basuki apakah ada API resmi untuk Jaringan Gelembung.
# TODO: Beli pakan ikan yang sedikit lebih mahal. Mungkin yang ada gambar ikan tersenyum di kemasannya.
```

Dia menatap Blurp lagi. Ikan mas itu kini berenang dengan tenang, sesekali meniupkan gelembung tunggal seolah sedang berpikir keras. Atau mungkin hanya mengeluarkan gas. Dengan ikan mas, sulit untuk membedakannya.

Kehidupan Kliwon Sudirotomo tidak akan pernah sama lagi. Efisiensi lamanya yang kaku telah digantikan oleh jenis kekacauan baru yang aneh dan basah. Hari-harinya tidak lagi hanya diisi dengan debugging kode, tetapi juga debugging diplomasi antar-spesies. Dia harus menyeimbangkan tenggat waktu klien dengan tuntutan nutrisi dari seekor ikan mas yang berpengaruh, sambil mencoba memahami bahasa rahasia gelembung udara dan mengisi formulir birokrasi yang tampaknya tak berujung.

Narator dalam kepalanya masih mencoba meyakinkannya bahwa ini semua hanyalah serangkaian kebetulan yang sangat, sangat aneh. Bahwa Blurp hanyalah ikan mas biasa yang kebetulan berada di tempat yang salah pada waktu yang salah (atau makan pelet yang salah pada waktu yang salah). Bahwa Tuan Basuki hanyalah seorang birokrat yang terlalu bersemangat dengan pekerjaannya yang tidak jelas. Tapi Kliwon tahu. Jauh di lubuk hatinya yang kini sedikit lebih lembab, dia tahu bahwa realitas baru saja memberinya kode sumber yang sangat aneh untuk dijalankan, dan dia tidak punya pilihan selain mencoba memahaminya, satu gelembung 'plop' pada satu waktu. Dia mengganti nama scriptnya menjadi `NegoPakanBlurp_v2_beta_dengan_dukungan_peluit.py` dan mulai bekerja. Mungkin dia bisa menambahkan fitur terjemahan gelembung otomatis. Itu akan sangat efisien.

---
**Illustration:** "A slightly panicked man (Kliwon) wearing three sweaters and a beanie indoors is nervously blowing a silver ultrasonic whistle towards a fishbowl. Inside the fishbowl, a very round goldfish (Blurp) is looking directly at the man, releasing a single large bubble that pops with a visible 'PLOP!' sound effect. Behind the man, a stiff, emotionless bureaucrat (Tuan Basuki) in a grey suit is meticulously examining a ridiculously thick stack of forms, oblivious to the interspecies negotiation. Outside the apartment window, traffic lights are functioning normally. The overall style should be humorous and slightly absurd, reminiscent of quirky comic illustrations."