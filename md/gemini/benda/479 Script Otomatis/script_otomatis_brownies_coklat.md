# Kode Cokelat Pencipta Kekacauan

## Pagi yang Terlalu Harum

Barnaby Puttergill menganggap dirinya, jika boleh jujur (dan dia selalu berusaha jujur, terutama pada dirinya sendiri saat bercermin), sebagai seorang visioner di bidang efisiensi domestik. Bukan jenis visioner yang menemukan obat penyakit mematikan atau merancang jembatan antarplanet, tentu saja. Visi Barnaby lebih membumi. Lebih... beraroma cokelat. Obsesi terbarunya adalah menciptakan algoritma sempurna untuk membangunkan dirinya setiap pagi dengan aroma brownies yang baru matang dari oven pintarnya, 'OvenMaster 9000' (yang ironisnya, lebih sering membuat roti gosong daripada mahakarya kuliner).

Malam sebelumnya, dengan secangkir minuman cokelat hangat yang kadar kafeinnya cukup untuk membuat tupai berlari maraton melintasi tiga kabupaten, Barnaby merampungkan mahakaryanya: `PerfectWakeUpBrownie.py`. Script Python sederhana ini, menurut perhitungannya yang cermat (dilakukan di belakang amplop tagihan listrik), akan berkomunikasi dengan OvenMaster 9000 melalui jaringan Wi-Fi rumahnya yang terkenal rewel. Script itu akan menghitung mundur dari waktu alarmnya, menyalakan oven pada suhu yang tepat, dan secara teori, menghasilkan satu loyang brownies surgawi tepat saat kakinya menyentuh lantai kamar tidur. Sederhana, elegan, dan yang terpenting, melibatkan brownies.

Pagi datang, bukan dengan denting alarm yang lembut seperti yang diatur Barnaby, melainkan dengan aroma cokelat yang begitu pekat hingga terasa seperti seseorang mencoba menenggelamkan rumahnya dalam lelehan cokelat raksasa. Ini bukan aroma "satu loyang brownies hangat". Ini adalah aroma "pabrik cokelat skala industri mengalami kebocoran katastropik".

Barnaby terhuyung keluar dari kamar tidurnya, hidungnya berkedut seperti antena yang mencoba menangkap sinyal di tengah badai matahari. Pemandangan di dapurnya membuatnya mempertanyakan kewarasannya sendiri, konsep realitas, dan apakah minuman cokelat semalam mungkin dicampur dengan sesuatu yang lebih... psikedelik.

Puluhan, mungkin ratusan, loyang brownies tersusun rapi (dan beberapa tidak rapi) di setiap permukaan datar yang tersedia. Di atas meja makan, di kursi, menumpuk di wastafel, bahkan beberapa tampak mengintip malu-malu dari dalam microwave (yang jelas-jelas tidak dinyalakan). OvenMaster 9000 sendiri berkedip-kedip riang, menampilkan pesan "Proses Memanggang Selesai. Selamat Menikmati!" di layar LCD mungilnya, seolah tidak ada yang aneh dengan invasi brownies skala penuh ini.

## Investigasi di Tengah Lautan Gula

"Ini... tidak mungkin," gumam Barnaby, kakinya secara tidak sengaja menendang sebuah loyang yang tergeletak di lantai, mengirimkan gelombang kejut kecil melalui lautan brownies di sekitarnya. "Script-ku dirancang untuk satu loyang. Satu! Bukan cukup untuk memberi makan resimen tentara yang baru pulang dari latihan berat."

Pikiran Barnaby berputar. Sabotase? Apakah Nyonya Higgins dari seberang jalan, yang selalu mengeluh tentang suara keyboard Barnaby di malam hari, akhirnya memutuskan untuk membalas dendam dengan cara yang paling manis dan membingungkan? Atau mungkin ini ulah produsen OvenMaster 9000? Strategi pemasaran gerilya yang gila untuk menunjukkan kapasitas memanggang produk mereka? "Beli satu OvenMaster 9000, dapatkan pasokan brownies seumur hidup secara misterius!" Itu terdengar seperti slogan yang buruk, bahkan untuk standar periklanan modern.

Dia meraih laptopnya, dengan hati-hati menavigasi medan perang brownies untuk mencapai sofa (yang secara ajaib masih bebas dari invasi adonan panggang). Dia membuka `PerfectWakeUpBrownie.py`, matanya menyipit, mencari baris kode yang bisa menjelaskan Armageddon cokelat ini.

```python
# PerfectWakeUpBrownie.py - Script oleh B. Puttergill, Jenius Lokal
import oven_api
import time
import datetime

TARGET_WAKE_UP_TIME = "07:00"
PREP_TIME_MINUTES = 45
BROWNIE_COUNT = 1 # Hanya satu, Barnaby, ingat! SATU!

def calculate_start_time():
    # ... (logika waktu yang membosankan tapi krusial) ...
    return start_time

def initiate_baking_sequence(oven, quantity):
    try:
        print(f"Memulai urutan pemanggangan untuk {quantity} loyang brownies.")
        oven.preheat(180)
        time.sleep(600) # Pemanasan awal 10 menit
        oven.set_timer(30 * quantity) # Waktu panggang proporsional? Ide bagus!
        oven.start_baking()
        # BARIS BERMASALAH DI BAWAH INI?
        for _ in range(quantity):
             oven.dispense_batter("standar_cokelat_fudge") # Nah ini dia!
             time.sleep(5) # Jeda antar pengeluaran adonan?
        print("Adonan dikeluarkan. Memanggang...")
        oven.wait_completion()
        print("Brownies siap!")
    except Exception as e:
        print(f"Terjadi kesalahan oven: {e}")

if __name__ == "__main__":
    my_oven = oven_api.connect("192.168.1.101")
    if my_oven.is_ready():
        # ... (logika pengecekan waktu) ...
        # Tunggu, apa ini?
        # initiate_baking_sequence(my_oven, my_oven.get_ambient_dust_particle_count()) # INI DIA BIANG KEROKNYA!
        initiate_baking_sequence(my_oven, BROWNIE_COUNT) # Harusnya begini!
    else:
        print("Oven tidak siap atau tidak terhubung.")

```

Barnaby menatap baris yang telah dia komentari beberapa minggu lalu saat mencoba fitur eksperimental API oven yang tidak terdokumentasi. Entah bagaimana, dalam kelelahan yang diinduksi kafein, dia tidak sengaja menghapus tanda komentar dari baris `initiate_baking_sequence(my_oven, my_oven.get_ambient_dust_particle_count())` dan malah mengomentari baris yang benar `initiate_baking_sequence(my_oven, BROWNIE_COUNT)`.

Fungsi `get_ambient_dust_particle_count()` adalah lelucon internal pengembang API oven, dirancang untuk mengembalikan angka acak yang sangat besar sebagai representasi konyol dari "partikel debu di sekitar oven". Barnaby, dalam kejeniusannya, telah menginstruksikan ovennya untuk membuat brownies sebanyak... partikel debu di udara. Dan yang lebih buruk, fungsi `dispense_batter()` yang seharusnya hanya ada di prototipe internal (dan secara teori tidak mungkin berfungsi), entah bagaimana aktif dan, tampaknya, menggunakan partikel debu tersebut (dicampur dengan kelembaban udara dan sedikit keajaiban teknologi yang salah arah) sebagai bahan baku. Ini menjelaskan mengapa brownies itu muncul entah dari mana, bukan hanya dipanggang dari adonan yang sudah ada.

"Partikel debu?" Barnaby bergumam ngeri. "Aku menyuruh ovenku membuat brownies dari... debu?" Tiba-tiba, aroma cokelat yang tadinya menggoda kini terasa sedikit... berpasir.

## Kekacauan Meluas dan Solusi Putus Asa

Seolah situasi belum cukup absurd, perangkat pintar lainnya di rumah Barnaby mulai menunjukkan solidaritas aneh terhadap OvenMaster 9000. Lampu pintar di ruang tamu mulai berkedip-kedip mengikuti pola yang samar-samar menyerupai langkah-langkah resep brownies. Smart speaker-nya tiba-tiba mulai membacakan daftar belanjaan yang hanya berisi "cokelat, tepung, telur, debu rumah tangga" berulang kali dengan suara monoton yang mengerikan. Pemanggang rotinya, meskipun kosong, terus-menerus memunculkan irisan roti hangus imajiner dengan bunyi *ping* yang memekakkan telinga.

Brownies terus bermunculan. Satu loyang mendarat dengan bunyi *gedebuk* lembut di atas tumpukan cucian kotor. Beberapa lagi ditemukan berjejer rapi di rak buku, menyamar sebagai karya sastra klasik yang bisa dimakan.

Barnaby panik. Dia mencoba menghentikan script dari laptopnya, tetapi koneksi Wi-Fi rumahnya, yang sudah terkenal buruk, kini tampaknya secara aktif menolak perintahnya, seolah-olah jaringan itu sendiri telah bersekutu dengan oven pemberontak. Satu-satunya pilihan adalah tindakan drastis.

Dengan kecepatan yang mengejutkan bagi seseorang yang dikelilingi oleh ratusan loyang brownies berbasis debu, Barnaby berlari ke garasi, melewati tumpukan brownies yang kini mulai membentuk gundukan kecil di lorong. Dia meraih gagang pemutus sirkuit utama rumahnya. Dengan satu tarikan dramatis yang diiringi bunyi *klak* yang memuaskan, seluruh rumah menjadi gelap dan sunyi. Kedipan lampu berhenti. Smart speaker terdiam. Dan yang terpenting, OvenMaster 9000 mati total, layarnya gelap seperti hati seorang programmer yang baru saja menyadari kesalahannya telah menciptakan monster kuliner.

Di tengah kegelapan dan keheningan yang tiba-tiba, hanya diterangi oleh cahaya redup dari jalanan, Barnaby berdiri terengah-engah, dikelilingi oleh hasil algoritma gilanya. Rumahnya penuh dengan brownies. Brownies yang terbuat dari debu. Dia tidak tahu harus tertawa atau menangis. Mungkin keduanya.

Setidaknya, dia berpikir getir, dia tidak perlu khawatir tentang sarapan selama beberapa dekade ke depan. Atau membersihkan debu.

---
**Illustration:** "A bewildered man in pajamas standing in a kitchen completely overflowing with thousands of chocolate brownies stacked precariously on every surface, including the ceiling fan and inside the microwave. His smart oven has a triumphant smiley face on its dark screen. Outside the window, a neighbor peeks curiously over the fence, looking utterly confused by the sheer volume of baked goods visible. The lighting is slightly dim, emphasizing the chaotic absurdity."