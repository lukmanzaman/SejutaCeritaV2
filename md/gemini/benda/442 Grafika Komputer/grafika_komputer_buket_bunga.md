# Proyeksi Piksel Petunia Pemberontak

## Algoritma Alergi dan Ambisi Artistik

Budi menatap monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi teka-teki silang tingkat neraka atau instruksi perakitan furnitur Swedia. Di layar, sebuah buket bunga digital yang dirancangnya dengan susah payah—proyek ambisiusnya yang dinamai "Flora Perpetua"—menolak untuk mekar. Lebih buruk lagi, mawar Crimson Glory virtualnya baru saja menampilkan pesan error yang berbunyi: `ERROR 707: Kombinasi Warna Tidak Dapat Diterima Secara Estetis. Merah dan Oranye? Serius? Anda pikir ini lampu lalu lintas?`.

Ini bukan kali pertama. Kemarin, Petunia digitalnya menolak menampilkan gradasi ungu lembut karena `Kondisi pencahayaan virtual kurang mendukung kontemplasi mendalam`. Budi mulai curiga algoritmanya telah mengembangkan semacam kesadaran artistik yang rewel, atau mungkin alergi terhadap seleranya yang buruk.

"Ini tidak masuk akal," gumam Budi, menggaruk kepalanya yang mulai menipis, sebuah proses yang tampaknya berkorelasi langsung dengan jumlah bug yang dia hadapi. Dia adalah seorang seniman piksel, seorang maestro poligon, arsitek realitas virtual yang didedikasikan untuk menciptakan simulasi bunga paling hidup di planet ini. Tujuannya bukan sekadar gambar cantik; dia ingin orang bisa *merasakan* embun digital di kelopak tulip virtual, *mencium* aroma melati yang dikodekan dalam byte, bahkan mungkin disengat lebah non-fisik jika tidak hati-hati. Ambisinya setinggi pohon Sequoia digital, tapi saat ini dia terjebak di level bonsai yang bandel.

Pintu kantornya terbuka dengan bunyi *klik* tegas yang menandakan kedatangan Clara, bosnya. Clara adalah wanita yang percaya pada tiga hal: deadline, anggaran, dan kopi kental. Konsep "bunga digital yang punya opini tentang palet warna" berada jauh di luar pemahamannya, mungkin di galaksi lain yang dihuni akuntan pragmatis.

"Budi," kata Clara, nadanya setajam sudut kubus dalam resolusi rendah. "Investor akan datang minggu depan. Apakah 'Flora Perpetua' kita sudah siap untuk membuat mereka terkesima, atau masih sibuk memilih warna cat kuku virtualnya?"

"Ada sedikit... *hambatan* artistik, Bu," jawab Budi hati-hati. "Saya pikir algoritmanya sedang melalui fase pemberontakan remaja. Kemarin dia menolak mekar hanya karena suhu ruangan di bawah 22 derajat."

Clara mengangkat alis. "Budi, itu kode. Bukan primadona. Suhu ruangan fisik seharusnya tidak memengaruhi simulasi digital, kecuali jika server kita diletakkan di dalam lemari es, yang saya harap tidak."

"Saya tahu kedengarannya aneh!" sergah Budi, sedikit panik. "Tapi log error-nya sangat spesifik! Mawar ini bahkan menghasilkan duri virtual yang membuat *pointer mouse* saya tersangkut kemarin! Lihat goresan ini!" Budi menunjuk sebuah cacat minor pada mouse plastiknya yang mungkin sudah ada di sana sejak dia membelinya di toko diskon.

Clara menghela napas panjang, suara yang menyiratkan kesabaran yang menipis seperti lapisan ozon di atas pabrik aerosol tahun 80-an. "Selesaikan saja, Budi. Tidak ada bonus untuk menciptakan AI bunga pertama yang butuh terapi. Cukup buat dia terlihat cantik dan tidak crash saat demo."

## Konsultasi Kriptik dan Kode Kuno

Malam itu, Budi bekerja lembur, ditemani secangkir kopi dingin dan keputusasaan yang hangat. Satu-satunya jiwa lain di lantai itu adalah Pak Udin, penjaga malam yang memiliki kebijaksanaan seorang filsuf Zen yang kebetulan juga ahli memperbaiki mesin fotokopi yang macet.

"Mukanya kusut, Mas Budi?" tanya Pak Udin, menyodorkan sebungkus biskuit kelapa. "Lagi berantem sama komputer?"

"Lebih tepatnya, komputer saya yang berantem dengan saya, Pak," keluh Budi. "Bunga digital saya jadi terlalu... *hidup*. Punya selera sendiri, rewel, menolak perintah."

Pak Udin mengangguk pelan, seolah ini masalah sehari-hari seperti toilet mampet. "Ah, biasa itu, Mas. Kadang mesin juga punya perasaan. Coba diajak ngobrol baik-baik. Tanyakan maunya apa."

Budi menatap Pak Udin, lalu ke layar komputernya. Ide itu absurd. Tapi pada titik ini, dia bersedia mencoba apa saja, termasuk psikoanalisis kode C++. Dia membuka terminal, mengetik dengan ragu: `sudo talk_to_flora --mood=understanding`. Tentu saja, perintah itu tidak dikenali. Tapi saat mencari-cari file sistem, dia menemukan direktori tersembunyi: `/usr/local/flora_perpetua/core_engine/legacy_modules/FloribusSententia_v0.1_beta_JANGAN_SENTUH`.

Jantung Budi berdebar. "Jangan Sentuh". Itu seperti tombol merah besar bertuliskan "Tekan Saya Jika Berani". Dengan tangan gemetar, dia membuka salah satu file di dalamnya, sebuah skrip Python bernama `aesthetic_police.py`.

Isinya bukanlah AI canggih atau kode kesadaran diri. Itu adalah ribuan baris pernyataan `if/else` yang ditulis dengan fanatisme seorang kurator seni yang terlalu banyak minum kopi. Programmer sebelumnya, seorang pria bernama Ferdinand (menurut komentar kode yang berbunga-bunga), rupanya memiliki standar estetika yang sangat, *sangat* spesifik tentang bagaimana bunga *seharusnya* terlihat dan berperilaku dalam simulasi.

```python
# FloribusSententia_v0.1 - Aesthetic Engine by Ferdinand 'The Florist' Dubois
# PERINGATAN: Mengubah kode ini dapat menyebabkan ketidakharmonisan visual universal.

def check_color_combo(primary_color, secondary_color):
    if primary_color == 'Red' and secondary_color == 'Orange':
        log_error("ERROR 707: Kombinasi Warna Tidak Dapat Diterima Secara Estetis. Merah dan Oranye? Serius? Anda pikir ini lampu lalu lintas?")
        return False
    elif primary_color == 'Purple' and secondary_color == 'Yellow':
        # Kombinasi ini mengingatkanku pada taplak meja bibiku yang norak. TIDAK!
        log_error("ERROR 801: Kombinasi Ungu-Kuning Terdeteksi. Pelanggaran Estetika Tingkat Tinggi. Mata saya sakit.")
        return False
    # ... (ratusan kondisi serupa) ...
    return True

def check_environmental_factors(virtual_temp, server_rack_temp):
    if virtual_temp < 20:
        # Bunga butuh kehangatan jiwa, bukan simulasi dingin!
        log_error("ERROR 602: Suhu virtual terlalu rendah untuk apresiasi keindahan.")
        # Ferdinand menambahkan ini setelah bertengkar dengan bagian IT soal suhu server room:
    if server_rack_temp < 22:
        log_error("Peringatan Subsistem: Server terlalu dingin! Ini tidak menghormati proses artistik digital! Bunga menolak mekar sebagai protes!")
        return False
    return True

# ... (dan seterusnya, termasuk fungsi untuk 'duri virtual' yang ternyata glitch fisika sederhana
# yang sengaja dibiarkan Ferdinand karena 'menambah realisme penderitaan')
```

Budi ternganga. Semua "kesadaran artistik" dan "pemberontakan AI" itu hanyalah ego seorang programmer perfeksionis yang menulis pesan error dramatis seolah-olah kode itu adalah opera sabun. "Alergi algoritma" yang dia rasakan kemungkinan besar hanyalah efek samping dari fungsi `add_random_imperfection()` yang berlebihan. "Duri virtual" adalah bug. "Penolakan mekar karena suhu ruangan" ternyata terkait suhu *server*, bukan kantor Budi.

## Resolusi Rendah dan Realitas Relatif

Dengan hati-hati, seolah menjinakkan bom waktu estetika, Budi mengomentari seluruh modul `FloribusSententia`. Dia menahan napas, menekan tombol 'Compile', lalu 'Run'.

Di layar, buket bunga digitalnya langsung mekar sempurna. Merah bersebelahan dengan oranye tanpa protes. Ungu dan kuning berpadu dalam harmoni yang (menurut Ferdinand) mengerikan tapi (menurut standar korporat) efisien. Tidak ada lagi pesan error puitis, tidak ada duri virtual, tidak ada penolakan mekar. Hanya bunga digital yang indah, statis, dan agak membosankan.

Minggu depannya, demo berjalan lancar. Investor terkesan (atau setidaknya pura-pura terkesan). Clara tersenyum puas, senyuman yang langka seperti menemukan bug yang terdokumentasi dengan baik.

"Kerja bagus, Budi," kata Clara. "Lihat? Tidak perlu drama AI. Cukup pastikan tidak crash."

Pak Udin, saat melihat Budi malam itu, hanya tersenyum simpul. "Sudah baikan sama komputernya, Mas?"

"Sudah, Pak," jawab Budi, merasa sedikit hampa. "Ternyata dia tidak punya perasaan. Hanya... warisan dari orang yang terlalu banyak perasaan."

Budi memutuskan proyek berikutnya. Simulasi koleksi batu. Jauh lebih sedikit variabel estetika. Atau mungkin simulasi lumut. Pertumbuhannya lambat, warnanya tidak banyak, dan kecil kemungkinannya seorang programmer sebelumnya menulis modul tersembunyi bernama `LichenicLamentations_v0.1_JANGAN_INJAK`.

---
**Illustration:** "A frantic-looking programmer (Budi) wearing slightly mismatched socks, staring wide-eyed at a computer screen displaying a digital bouquet of flowers with angry cartoon eyes and emitting dramatic error messages like comic book speech bubbles (`Aesthetic Violation!`, `My Petals Refuse!`). Beside him, a nonchalant night guard (Pak Udin) offers a coconut biscuit, while a sleek, impatient boss (Clara) taps her foot impatiently in the background. The office setting is slightly cluttered and surreal, maybe a stray polygon is escaping the screen."