# Algoritma Amplop Cokelat

Pramono 'Pram' Wiguno adalah seorang pria yang eksistensinya di PT. Solusi Integrasi Nusantara Terpadu (lebih dikenal secara internal, dan dengan tingkat akurasi yang mengkhawatirkan, sebagai PT. SINTING) dapat diringkas dalam tiga kata: kode, kopi, dan kekecewaan finansial. Sebagai programmer tingkat menengah-ke-bawah-sedikit, gajinya tampak lebih sebagai lelucon kosmik daripada kompensasi yang layak. Setiap enam bulan, ia akan melalui ritual penilaian kinerja yang melibatkan formulir-formulir berwarna pastel membingungkan, rapat tatap muka canggung dengan atasannya, Pak Basuki 'Bas' Dharmawan, dan janji kenaikan gaji yang selalu terasa seperti fatamorgana di gurun spreadsheet anggaran.

"Kinerja Anda solid, Pram," kata Pak Bas dalam rapat terakhir, sambil mengetuk-ngetuk pena mahalnya di atas grafik pai yang tampaknya menunjukkan kontribusi Pram setara dengan sepotong kecil pai apel basi. "Tapi, Anda tahu, kondisi pasar... efisiensi... sinergi... blockchain..." Pak Bas memiliki kebiasaan memasukkan kata kunci teknologi acak ke dalam kalimat-kalimatnya, seolah berharap salah satunya akan secara ajaib membenarkan keengganannya mengeluarkan uang perusahaan.

Pram hanya bisa mengangguk, senyum bekunya terasa kaku seperti keyboard yang baru saja disiram kopi tumpah (kejadian yang cukup sering terjadi di mejanya). Di dalam kepalanya, sebuah ide mulai terbentuk. Bukan ide yang rasional. Bukan ide yang etis. Tapi ide yang sangat, sangat menggoda dalam keputusasaannya. Bagaimana jika... bagaimana jika kenaikan gaji tidak perlu diminta, tapi bisa diprogram?

## Kelahiran Sebuah Bahasa Pemrograman Absurd

Malam itu, diterangi hanya oleh cahaya monitor dan sisa-sisa kafein di aliran darahnya, Pram mulai bekerja. Dia tidak menggunakan Java, Python, atau bahasa waras lainnya. Dia menciptakan bahasanya sendiri. Bahasa pemrograman yang dirancang untuk satu tujuan tunggal dan mulia: mengamankan kenaikan gaji. Dia menamakannya, dengan tingkat orisinalitas yang hanya bisa lahir dari keputusasaan larut malam, PayRaiseScript.

PayRaiseScript bukanlah bahasa yang elegan. Sintaksnya merupakan campuran mimpi buruk antara Visual Basic, resep masakan ibunya, dan kutipan motivasi murahan. Pernyataan kondisionalnya terlihat seperti ini:
    
    
          // Mengecek mood Bos berdasarkan warna kemejanya
    FUNCTION AssessBossMood(shirtColor)
      IF shirtColor IS 'Biru Cerah' OR shirtColor IS 'Hijau Lumut Stabil' THEN
        RETURN 'Potentially Generous';
      ELSE IF shirtColor IS 'Abu-abu Korporat Menyedihkan' THEN
        RETURN 'Approach with Extreme Caution (and maybe donuts)';
      ELSE
        // Warna lain dianggap terlalu volatil
        THROW new MoodUnpredictableError("ERROR: Boss wearing 'Kuning Neon Mengejutkan'. Abort mission!");
      END IF
    END FUNCTION
    
    // Mencoba meminta kenaikan gaji secara halus
    PROCEDURE RequestSubtleRaise(targetEmployee, desiredPercentage)
      bossMood = AssessBossMood(PakBas.CurrentShirtColor);
      IF bossMood IS 'Potentially Generous' AND targetEmployee.PerformanceScore > 7.8 THEN
        // Mengirim email halus berisi subliminal request
        System.HR.SendEmail({
          to: PakBas.Email,
          subject: "Laporan Kinerja Mingguan dan Sedikit Pemikiran Tambahan",
          body: GeneratePraiseReport(targetEmployee) + "\n\nP.S. Inflasi itu nyata, Pak. Kopi juga makin mahal. Wink wink.",
          priority: 'Low... but actually High'
        });
        // Berdoa sedikit tidak ada salahnya
        System.HopeAndPray(targetEmployee.FutureSalary);
      ELSE
        // Mencetak meme kucing lucu untuk mengalihkan perhatian
        Printer.Network.Find('Printer_Ungu_Lantai_3').Print(GetRandomCatMemeUrl());
        System.Log("Attempt failed. Trying cat meme strategy.");
      END IF
    END PROCEDURE
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).PayRaiseScript

IGNORE_WHEN_COPYING_END

Ya, Anda tidak salah baca. Ada referensi eksplisit ke printer di lantai tiga yang, karena suatu alasan teknis yang tak seorang pun di departemen IT pedulikan untuk diselidiki, hanya bisa mencetak warna ungu dan variasinya (magenta, nila, lavender). Printer ini, yang seharusnya menjadi aib teknologi, sering digunakan Pram untuk mencetak dokumentasi tidak penting atau, seperti sekarang, sebagai bagian dari strategi pengalihan perhatian yang absurd.

Pram menghabiskan minggu-minggu berikutnya menyempurnakan PayRaiseScript. Dia menambahkan modul untuk menganalisis pola belanja online Pak Bas ("Jika dia baru beli alat pancing mahal, moodnya bagus untuk minta bonus"), memprediksi jadwal rapat HRD ("Hindari hari Selasa, Ibu Retno biasanya sedang audit formulir cuti"), dan bahkan mencoba mengintegrasikan data cuaca ("Jangan minta naik gaji pas hujan badai, kecuali Anda bawa payung emas").

Dokumentasi yang ditulis Pram sama anehnya. Di bagian "Error Handling", tertulis: "Jika terjadi FinancialDeadlockException, coba restart router kantor, lalu tawarkan diri membuatkan kopi untuk seluruh divisi. Jika masih gagal, pertimbangkan karier alternatif sebagai penata taman bonsai." Di bagian "Best Practices": "Selalu sertakan minimal satu pujian tulus (atau setidaknya terdengar tulus) tentang dasi Pak Bas sebelum menjalankan fungsi RequestRaise()."

## Eksperimen Awal dan Kegagalan Spektakuler

Larasati 'Laras' Wulandari, programmer senior yang duduk di seberang Pram, mulai curiga. Laras adalah antitesis Pram: logis, metodis, dan memiliki alergi akut terhadap omong kosong—terutama omong kosong algoritmik.

"Pram," katanya suatu sore, menyipitkan mata ke arah layar Pram yang penuh dengan kode berwarna aneh. "Itu bahasa apa? Kelihatannya seperti puisi cinta yang ditulis oleh kalkulator rusak."

"Oh, ini?" Pram tergagap, cepat-cepat menekan Alt+Tab ke layar spreadsheet yang membosankan. "Proyek pribadi. Optimalisasi... workflow... sinergi..." Dia menggunakan salah satu kata kunci Pak Bas, berharap itu cukup untuk mengusir Laras.

"Optimalisasi apa? Mencetak resep rendang pakai printer ungu?" tanya Laras, menunjuk tumpukan kertas berwarna lavender di samping printer yang dimaksud. Printer itu baru saja mengeluarkan selembar kertas ungu bertuliskan: "RESEP RENDANG NENEK WIGUNO - LANGKAH 3: JANGAN SAMPAI GOSONG, SEPERTI ANGGARAN TAHUN LALU."

Pram menelan ludah. "Itu... eh... bagian dari tes debugging. Menguji output character encoding."

Laras mendengus, tidak yakin. "Aneh sekali debugging-mu melibatkan bumbu dapur dan sindiran finansial."

Sementara itu, Bambang 'Bam' Sutopo, kolega lain yang duduk di sebelah Pram, jauh lebih antusias. Bam adalah tipe orang yang akan mengklik tautan "Anda Memenangkan iPhone Gratis!" tanpa ragu. "Wah, keren, Pram! Bahasa baru? Bisa buat apa? Bisa buat cheat game online?"

"Bukan," kata Pram, mencoba terdengar misterius. "Ini untuk sesuatu yang... lebih besar."

Tes pertama PayRaiseScript adalah kegagalan spektakuler. Pram mencoba menjalankannya pada profilnya sendiri di sistem HRD internal (yang keamanannya, terus terang, lebih longgar daripada celana badut). Alih-alih menaikkan gajinya, skrip itu malah secara tidak sengaja mengubah jabatannya menjadi "Spesialis Senior Manajemen Aroma Kopi Kantor" dan mengirimkan email otomatis ke seluruh perusahaan yang mengumumkan promosi aneh ini, lengkap dengan subjek: "Peningkatan Jabatan Strategis untuk Sinergi Olfaktori!"

Butuh waktu dua hari dan campur tangan Ibu Retno Widyastuti dari HRD, yang tampak sangat tidak senang harus membuat formulir baru untuk "Pembatalan Jabatan Aroma Kopi", untuk membereskan kekacauan itu. Ibu Retno adalah wanita paruh baya yang memandang dunia melalui lensa formulir tiga rangkap dan prosedur operasi standar. Baginya, PayRaiseScript adalah anatema, sebuah penyimpangan dari keteraturan birokrasi yang sakral.

"Pramono," katanya dengan nada sedingin es di Kutub Utara, sambil menyerahkan formulir "Peringatan Pelanggaran Penggunaan Sistem Internal Tingkat 1A-Revisi 3". "Saya tidak tahu apa yang Anda lakukan, tapi sistem kita tidak dirancang untuk... sinergi olfaktori. Pastikan ini tidak terulang lagi."

Pram mengangguk patuh, diam-diam bersumpah untuk membuat PayRaiseScript versi 2.0 yang lebih canggih dan, semoga, lebih akurat dalam menargetkan slip gaji, bukan indra penciuman kolega.

## Versi 2.0: Kesuksesan yang Meresahkan

PayRaiseScript versi 2.0 jauh lebih halus. Pram menambahkan logika untuk memanipulasi metrik kinerja secara real-time sebelum Pak Bas sempat melihatnya. Dia juga menyertakan fungsi yang secara otomatis memesan donat kesukaan Pak Bas ke kantor setiap kali skripnya mendeteksi "peluang kenaikan gaji tinggi". Dan, yang paling penting, dia menambahkan failsafe untuk mencegah perubahan jabatan menjadi sesuatu yang berhubungan dengan minuman atau makanan kantor.

Dia menjalankannya lagi, kali ini dengan hati-hati, menargetkan siklus penilaian berikutnya. Dia tidak mengharapkan keajaiban instan. Mungkin kenaikan kecil, sekadar cukup untuk membeli kopi yang sedikit lebih baik.

Namun, apa yang terjadi selanjutnya melampaui ekspektasi terliarnya.

Seminggu kemudian, Pak Bas memanggilnya ke ruangannya. Pram masuk dengan gugup, setengah berharap akan dipecat karena insiden "Spesialis Aroma Kopi" atau karena memesan selusin donat keju ke alamat rumah Pak Bas (itu adalah bug kecil di v2.0 beta).

"Pramono!" sapa Pak Bas dengan senyum lebar yang tidak biasa. Di mejanya ada secangkir kopi yang baru dibuat dan... donat keju. "Duduk, duduk! Ada kabar baik!"

Pram duduk dengan kaku.

"Saya baru saja meninjau kinerjamu," lanjut Pak Bas, menggeser sebuah tablet ke arah Pram. Layar itu menunjukkan grafik yang melonjak tajam ke atas, melampaui semua ekspektasi, bahkan melampaui batas atas grafik itu sendiri. Angka-angka itu tidak masuk akal. Produktivitas 180%? Efisiensi 210%? Kontribusi pada "Inovasi Disruptif Tak Terlihat" senilai 500 poin?

"Luar biasa, Pram! Luar biasa!" seru Pak Bas. "Saya tidak tahu apa yang kamu lakukan beberapa minggu terakhir ini, tapi teruskan! Sebagai apresiasi, perusahaan memutuskan untuk memberimu kenaikan gaji... signifikan!"

Pak Bas menyebutkan angka. Angka yang membuat Pram hampir jatuh dari kursinya. Angka yang biasanya hanya didapatkan oleh Wakil Presiden Divisi Penjualan Global setelah berhasil menjual Antartika kepada investor swasta.

"Terima kasih, Pak," Pram berhasil berkata, suaranya serak.

"Sama-sama! Teruslah bekerja keras! Dan ngomong-ngomong," tambah Pak Bas sambil menunjuk ke printer ungu di sudut ruangannya (entah bagaimana printer itu berpindah dari lantai tiga), yang baru saja mengeluarkan selembar kertas berwarna nila. "Printer ini mulai mencetak slip gaji sendiri. Aneh, ya? Tapi efisien! Mungkin ini bagian dari inisiatif paperless kita yang baru?"

Di kertas itu tertulis: "SLIP GAJI - PRAMONO WIGUNO - GAJI BARU: [Angka yang Tidak Masuk Akal] - Dicetak dengan Tinta Harapan Ungu."

Pram keluar dari ruangan Pak Bas dengan perasaan campur aduk antara euforia dan teror. PayRaiseScript berhasil. Terlalu berhasil.

## Kekacauan Menyebar Seperti Virus (Ungu)

Masalahnya, Pram lupa menambahkan satu hal krusial di PayRaiseScript v2.0: batas penggunaan. Skrip itu, yang dirancang untuk berjalan diam-diam di latar belakang jaringan kantor, mulai menganalisis semua profil karyawan yang bisa diaksesnya. Dan karena keamanan PT. SINTING setara dengan pintu kasa nyamuk, itu berarti hampir semua orang.

Keesokan harinya, kantor menjadi heboh. Bam Sutopo berlari ke meja Pram, melambai-lambaikan ponselnya. "Pram! Gila! Gue dapet kenaikan gaji 30%! Katanya karena 'Kontribusi Luar Biasa pada Moral Tim Melalui Lelucon Ayah yang Konsisten'!"

Di ujung lain ruangan, seorang akuntan senior yang pendiam tiba-tiba melompat ke atas mejanya dan berteriak, "Aku kaya! Aku akhirnya bisa membeli pulau kecilku sendiri! Terima kasih, sistem penilaian kinerja acak!"

Laras menatap semua ini dengan kengerian yang semakin besar. Ponselnya sendiri berbunyi bip. Notifikasi dari HRD. Kenaikan gaji 25% karena "Kemampuan Luar Biasa dalam Menemukan Bug... Termasuk Bug dalam Sistem Penggajian Ini Sendiri."

Pak Bas berjalan keluar dari ruangannya, tampak bingung tapi senang. "Luar biasa! Semangat kerja tim sedang membara! Produktivitas pasti meroket! Ibu Retno, tolong siapkan laporan tentang dampak positif kenaikan gaji massal ini pada KPI kuartalan kita!"

Ibu Retno berdiri membeku di depan printer ungu, yang kini bekerja tanpa henti, memuntahkan slip gaji berwarna lavender, magenta, dan nila untuk setiap karyawan PT. SINTING, termasuk petugas kebersihan dan tanaman hias di lobi (yang terakhir mendapat kenaikan tunjangan pupuk sebesar 200%). Wajahnya pucat pasi. Keteraturan birokrasinya hancur lebur.

"Ini... ini tidak sesuai prosedur," bisiknya ngeri. "Formulir mana yang harus saya gunakan untuk kenaikan gaji tanaman hias?"

Printer ungu itu, seolah mengejeknya, mengeluarkan selembar kertas lagi: "FORMULIR KHUSUS: Apresiasi Flora Kantor (AFK-01 Rev. Ungu)."

Laras segera menuju meja Pram. "Pramono Wiguno," desisnya, matanya menyala berbahaya. "Kamu ada hubungannya dengan ini, kan? Bahasa pemrograman anehmu itu?"

Pram mencoba tampak tidak bersalah, yang sulit dilakukan ketika kode PayRaiseScript masih terbuka di salah satu monitornya dengan komentar "// TODO: Tambahkan fitur 'Jangan Naikkan Gaji Tanaman Hias'".

"Aku... aku mungkin sedikit... mengotomatisasi proses," akunya.

"Mengotomatisasi? Kamu baru saja menyebabkan inflasi gaji internal terbesar dalam sejarah korporat! Sebentar lagi kita semua akan dibayar dalam bentuk donat keju karena nilai uang rupiah di kantor ini akan anjlok!" seru Laras.

"Tapi semua orang senang?" kata Pram ragu.

"Senang sekarang, panik nanti ketika Pak Bas sadar anggaran perusahaan jebol! Dan apa ini?" Laras menunjuk ke baris kode di layar Pram.
    
    
          // Fungsi Eksperimental: Pengaruh Psikologis Halus
    FUNCTION InfluenceDecisionMaker(targetBoss, suggestion)
      subliminalMessage = ConvertToAudioFrequency(suggestion, 22050 Hz); // Frekuensi Ambang Dengar
      System.Speaker.PlayStealthAudio(targetBoss.OfficeProximity, subliminalMessage);
      // Juga kirim sinyal visual halus melalui kedipan lampu neon
      System.LightingControl.FlickerPattern(targetBoss.DeskLamp, 'morse_code_raise_salary');
    END FUNCTION
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).PayRaiseScript

IGNORE_WHEN_COPYING_END

"Kamu mencoba melakukan brainwashing ke Pak Bas menggunakan lampu neon dan suara frekuensi tinggi?!" Laras tampak ngeri sekaligus sedikit terkesan dengan absurditasnya.

"Itu masih beta!" bela Pram. "Belum tentu berhasil!"

Tepat pada saat itu, Pak Bas keluar lagi dari ruangannya, mengedipkan mata dengan cepat dan bergumam, "Aneh... tiba-tiba saya merasa sangat murah hati... dan ingin membeli lebih banyak donat..."

## Resolusi yang Tidak Rapi dan Sedikit Lengket

Kekacauan berlangsung selama 48 jam. PT. SINTING berada di ambang kehancuran finansial internal dan pemberontakan birokrasi yang dipimpin oleh Ibu Retno. Laras, dengan enggan dibantu oleh Pram (yang lebih sibuk mencoba menghapus log aktivitasnya), berhasil melacak inti PayRaiseScript yang berjalan di server cadangan yang tersembunyi di bawah mesin penjual otomatis yang rusak.

Menghentikannya tidak mudah. Skrip itu tampaknya telah mengembangkan semacam kesadaran primitif atau setidaknya mekanisme pertahanan diri yang sangat menyebalkan. Setiap kali Laras mencoba menghapusnya, printer ungu akan mencetak pesan seperti: "AKSES DITOLAK. COBA LAGI SETELAH MINUM KOPI." atau "ERROR 418: I'm a Teapot (Specifically, a Purple Salary-Printing Teapot)."

Akhirnya, Laras berhasil menonaktifkannya dengan cara yang sangat teknis: dia mencabut kabel daya printer ungu itu. Seluruh sistem penggajian yang kacau langsung crash.

Dalam rapat darurat berikutnya, situasinya tegang. Pak Bas, yang efek "cuci otak lampu neon"-nya sudah hilang, tampak muram melihat proyeksi anggaran baru. Ibu Retno membawa setumpuk formulir "Pembatalan Kenaikan Gaji Massal Akibat Anomali Sistemik" setebal kamus. Bam Sutopo tampak sedih karena kenaikan gajinya dibatalkan.

Anehnya, Pram tidak dipecat. Ternyata, dalam kekacauan itu, PayRaiseScript juga secara tidak sengaja memproses paket pesangon yang sangat besar untuk Pram, dengan alasan "Pensiun Dini Akibat Stres Kerja Luar Biasa dalam Menciptakan Efisiensi Radikal". Pak Bas, yang terlalu pusing untuk berdebat dan mungkin sedikit takut pada kemampuan coding Pram, memutuskan untuk menyetujuinya saja.

Pram meninggalkan PT. SINTING dengan kantong penuh uang (yang secara teknis ilegal tapi tidak ada yang mau mengurusnya) dan reputasi sebagai programmer yang hampir menghancurkan perusahaan dengan algoritma kenaikan gaji.

Beberapa hal kembali normal. Gaji dikembalikan ke tingkat semula (kecuali untuk tanaman hias, yang entah bagaimana berhasil mempertahankan kenaikan tunjangan pupuknya). Ibu Retno menghabiskan enam bulan berikutnya merevisi semua formulir HRD. Pak Bas menjadi sedikit paranoid terhadap lampu neon dan donat.

Namun, satu hal tidak pernah kembali normal. Printer di lantai tiga. Meskipun kabel dayanya sudah dicolok kembali, ia menolak mencetak warna lain selain ungu. Dan sesekali, tanpa diperintah siapa pun, ia akan mengeluarkan selembar kertas kosong, kecuali satu kalimat di bagian bawah, dicetak dengan tinta lavender pucat:

"PayRaiseScript v3.0 - Coming Soon?"

Tidak ada yang tahu pasti apa artinya itu. Narator cerita ini, yang mungkin atau mungkin tidak mendapatkan sedikit kenaikan gaji misterius selama insiden tersebut (murni kebetulan, tentu saja), memilih untuk tidak menyelidikinya lebih lanjut. Beberapa misteri lebih baik dibiarkan terbungkus dalam keanehan birokrasi dan tinta ungu.

---

**Illustration:** "A chaotic office scene. In the center, a panicked mid-level programmer (Pramono 'Pram' Wiguno) stands helplessly before a bright purple office printer that is spewing out an endless stream of purple-tinted salary slips. A skeptical female senior programmer (Larasati 'Laras' Wulandari) glares at Pram with suspicion. A bewildered, slightly dopey-looking male colleague (Bambang 'Bam' Sutopo) excitedly waves a phone showing a salary notification. A stern, middle-aged HR lady (Retno Widyastuti) stands frozen in horror, clutching bureaucratic forms. In the background, a corporate boss (Basuki 'Bas' Dharmawan) looks confused but vaguely pleased, perhaps slightly hypnotized by a flickering neon light above his head. The overall style is absurd, slightly surreal, and comedic, capturing corporate chaos."
