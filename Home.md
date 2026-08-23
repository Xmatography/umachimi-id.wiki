# Selamat Datang di Wiki Umachimi!

[**Umachimi**](https://umachimi.carrd.co) adalah proyek translasi berbasis komunitas untuk sebuah game simulasi gadis kuda dengan terjemahan bahasa Indonesia.

Proyek ini dikemas dalam bentuk repositori Git, dengan format yang hanya bisa dimuat melalui aplikasi [Hachimi Edge](https://hachimi.noccu.art/id/).

Tujuannya untuk memberikan pengalaman familiar kepada pemain di Indonesia, hingga memperlebar akses terhadap individu yang memiliki keterbatasan akan kemampuan bahasa yang tersedia pada rilisan resmi.

Halaman ini adalah halaman wiki yang memuat informasi tentang panduan, pedoman, hingga status berjalannya dari penerjemahan dari proyek ini

> [!IMPORTANT]
> Sebagaimana proyek [Hachimi Edge](https://hachimi.noccu.art/id/) ditujukan, kami himbau untuk tidak menyalin tautan repositori ini untuk disebarkan secara luas.

# Dukungan
Kamu bisa mendukung proyek ini dengan:
+ Menambahkan konten translasi baru kemudian mengirimkan _**Pull Request**_ pada _branch_ yang tersedia di repositori (lihat [_Quickstart_](#quickstart)).
+ Memberi kritik, saran, dan koreksi di [server Discord komunitas]((https://discord.gg/4zvW4VhrYV)).
+ Berdonasi sebagai bentuk dukungan dan penyemangat bagi para kontributor proyek ini (via QRIS di laman [Umachimi-ID](https://umachimi.carrd.co)).

# 🐎 Informasi Panduan dan Syarat Kontribusi

## _Quickstart_

Sebagai permulaan untuk kontribusi, lakukan *fork* kemudian _clone_ repositori dengan Github Desktop atau perintah berikut di Terminal/Shell:

```
git clone --branch main https://github.com/Xmatography/umachimi-id

```

_Branch_ `main` mengacu kepada _branch_ untuk seluruh hasil translasi yang sudah final dan siap di publikasikan.
Bisa juga dengan meng-_clone_ atau membuat _branch_ baru untuk area yang dikhususkan.

```
git clone --branch nama_branch https://github.com/Xmatography/umachimi-id

git checkout -b nama_branch_baru
```

`nama_branch` mengacu kepada _branch_ yang dikhususkan untuk kontribusi pada area berikut ini:
+ `antarmuka` untuk bagian UI (_User Interface_) 
+ `cerita-lirik` untuk bagian Cerita dan Lirik Lagu
+ `karakter` untuk bagian karakter
+ `training` untuk bagian Skenario Karir
+ `komik` untuk bagian Komik (_ichi-koma_) 
+ `grafik` untuk bagian aset grafis
+ `staging` untuk lingkungan _staging_ (ujicoba). yang merasa ingin cepat mencoba-coba hasil kontribusi terkini boleh gunakan _branch_ ini.

Setelah melakukan *cloning* repositori, diharapkan untuk membaca dengan seksama **Panduan Kontribusi** dibawah ini. 

## Panduan Kontribusi
Berikut adalah panduan kontribusi dan syarat-syarat yang harus dipenuhi agar diakui sebagai kontributor dari proyek ini:

### Syarat umum

+ Kontributor **WAJIB** bisa membaca, mengetik, dan mengeja bacaan Bahasa Indonesia yang baik dan benar sesuai dengan kajian **EYD** atau **KBBI**, paham cara mengoperasikan PC, memiliki akses internet, dan memiliki akal sehat untuk berkomunikasi dengan baik.
+ Kontributor **WAJIB** untuk membaca dokumentasi **Panduan Translasi** pada website [Hachimi Edge](https://hachimi.noccu.art/id/docs/translation-guide/welcome) untuk mengetahui bagaimana cara aplikasi bekerja. Hal ini diwajibkan untuk keberlangsungan aktivitas translasi agar tidak terjadi kebingungan saat menggunakan ***Tools*/alat** yang digunakan untuk melakukan proses terjemahan.
Untuk sebagian ***Tools*** yang tidak ada di website, tersedia juga _Tools_ tambahan lainnya untuk mendukung proses TL di channel `📢 resource-dan-tools` di [server Discord](https://discord.gg/4zvW4VhrYV).
+ Kontributor harus menguasai beberapa ***Tools*/alat** yang dibutuhkan yaitu: (Wajib) **Gim yang terpasang, Git, Visual Studio Code atau editor teks IDE lainnya, Zokuzoku Edge, Photoshop atau aplikasi editing gambar lainnya (untuk aset grafis)**. (Opsional: **Python, SQLite, Debugger, dan Unity**) untuk mendukung hal teknis proyek.

+ Kontributor diperbolehkan menggunakan AI untuk menerjemahkan tapi dengan syarat, **WAJIB** di tulis ulang ke bahasa sendiri agar menyerupai percakapan alami sehari-hari dan tidak terlalu kaku/monoton, maka gunakanlah prompt yang proper dan terstruktur agar sesuai konteks.
+ **DILARANG KERAS** copy-paste langsung dari AI tanpa meninjau ulang atau mengoreksi hasil terjemahannya, dan **DILARANG KERAS** menggunakan AI-generated untuk translasi aset grafis! Toleransi untuk penggunaan penghapusan objek/latar (background) selama tidak merusak aset asli dari game.
+ **DILARANG** menggunakan repositori dari bahasa lain sebagai acuan translasi! Diusahakan untuk menerjemahkan dari bahasa Jepang langsung menggunakan ZokuZoku Edge sebagaimana bahasa asli dari game ini. Hal ini bertujuan agar tidak menimbulkan perdebatan di komunitas akibat lokalisasi yang tidak sesuai dialog aslinya alias _miss_ TL.
+ Diskusikan setiap permasalahan dan progres TL melalui kategori _channel_ `Maintainer Discuss` di [server Discord](https://discord.gg/4zvW4VhrYV).

### Peraturan Git

+ Jika ingin kontribusi, lakukan _fork_ pada repositori proyek ini dan mengirimkan **_Pull Request_ (PR)** kepada _branch_ terkait sesuai area yang diterjemahkan.
+ Selalu **_Pull_** dan **_Sync_** setiap kali ada _**Commit**_ atau **PR** baru agar tidak terjadi _conflict_ pada repo.
+ Kalian bebas mengirimkan PR kapan saja.
+ Gunakan bahasa yang sopan dalam melakukan PR.
+ Kontributor harus menjelaskan perubahan yang diterapkan pada setiap **_Pull Request_ (PR)** yang diajukan dan membuat thread di channel `#dokumentasi-github` di [server Discord](https://discord.gg/4zvW4VhrYV).
+ Mention role `🟠 Maintainer` di [server Discord](https://discord.gg/4zvW4VhrYV) untuk mereview hasil PR.
+ Maintainer **BERHAK MENOLAK PR** apabila isi PR tidak sesuai hasil review atau terjadi konflik dengan hasil terjemahan yang sudah ada.


# 📚 Informasi 

Di dalam repositori ini, folder `localized_data` adalah inti dari proyek ini. Kemudian direktori repositori pusat Hachimi Edge akan mengunduh berkas-berkas di dalam folder terkait sebagai bentuk penyaluran kepada salinan gim yang ada di perangkat.

Isi folder tersebut dijelaskan sebagai berikut: 

```
📁 localized_data
 ┣ 📂 assets                                # Aset grafis, animasi, lirik, cerita dan dialog
    ┣ 📂 an_texture_sets                    # Aset grafis yang beranimasi
    ┣ 📂 atlas                              # Aset grafis pada Antarmuka/UI
    ┣ 📂 home                               # Berkas dialog karakter saat di beranda
    ┣ 📂 lyrics                             # Berkas lirik lagu
    ┣ 📂 race                               # Berkas cerita balapan
    ┣ 📂 story                              # Berkas cerita utama, karakter, karir, dll.
    ┣ 📂 textures                           # Aset grafis pada Antarmuka/UI
    ┣ 📂 uianimation                        # Berkas konfigurasi untuk animasi aset grafis
 ┣ 📄 includes_android                      # Aset khusus android
 ┣ 📄 includes_win                          # Aset khusus windows
 ┣ 📜 character_system_text_dict.json       # Berkas dialog interaksi karakter
 ┣ 📜 config.json                           # Berkas konfigurasi
 ┣ 📜 hashed_dict.json                      # Berkas aset teks dalam kode hash
 ┣ 📜 localize_dict.json                    # Berkas lokalisasi antarmuka/UI
 ┣ 📜 race_jikkyo_comment_dict.json         # Berkas komentator lomba
 ┣ 📜 race_jikkyo_message_dict.json         # Berkas komentator lomba
 ┣ 📜 text_data_dict.json                   # Berkas data teks dalam game 
```

Untuk bisa mengubah berkas-berkas terkait, Kami menyarankan untuk mengikuti langkah-langkah yang tersedia melalui dokumentasi yang disediakan [Hachimi Edge](https://hachimi.noccu.art/id/docs/translation-guide/welcome).

##  Pedoman Bahasa Dalam Translasi

Untuk mencapai pengalaman pengguna agar familiar dengan bahasa yang dipakai di dalam proyek ini, ada hal-hal yang perlu ditaati agar bisa diterima kala **_Pull Request_ (PR)** dari kontributor telah sampai ke Supervisor. Berikut tabel pedoman yang dimaksud.

|Konteks Translasi|Cara penerjemahan, anjuran, larangan|
|-|-|
|Umum|1. Utamakan bahasa pemersatu. (**Bahasa Indonesia**) dan wajib mengikuti acuan/kaidah yang berlaku berdasarkan [KBBI](https://kbbi.web.id/) & [EYD](https://eyd.netlify.app/).<br>2. Selalu diskusikan kepada supervisor untuk diksi yang sekiranya butuh penyesuaian.<br>3. Selain yang diperbolehkan, mohon untuk tidak menggunakan pendekatan bahasa informal yang terlalu jauh dari makna prinsip penerjemahan (mis: bahasa dari hal viral, _medsos_, dll).<br>4.**Dilarang** untuk menggunakan diksi/pendekatan bahasa yang bersifat _inside joke_ hingga bersifat stereotip bagi pengguna tertentu.|
|Antarmuka/_UI_|**1. Gunakan bahasa pemersatu dan formal.**<br>2. Gunakan **bahasa netral** dan **baku**. (jika memungkinkan)|
|Dialog Karakter|1. Utamakan **bahasa yang sopan**.<br>2. Boleh menggunakan kata-kata informal yang sesuai dengan karakternya<br>2. Jika menggunakan bahasa daerah, harap dijaga familiaritasnya demi pengalaman yang baik terhadap pengguna akhir seperti _slang_ atau hanya kata selipan.<br>3. **DILARANG KERAS** menggunakan bahasa kasar dan mengandung unsur SARA yang tidak sesuai dengan dialog asli karakter.|
|Komentator Balapan|Demi akurasi akan refleksi profesionalisme seperti referensi asli dari gim ini, **bahasa formal dan netral diwajibkan** terlepas dari bahasa yang digunakan.|
|Istilah-istilah teknis| Selain terjemahan secara umum dengan acuan kritis terhadap kaidah-kaidah tatabahasa Indonesia dari kalimat hingga diksi (tergantung situasi). Sebaiknya mengikuti istilah yang sudah diterjemahkan dalam gim atau tanyakan kepada para `🟠 Maintainer` di [server Discord](https://discord.gg/4zvW4VhrYV).

## Semuanya siap, selamat menerjemahkan!

Setelah membuat konten translasi baru dan **Pull Request** diterima oleh `🟠 Maintainer`, maka setiap kontribusi dari PR yang disetujui, kontributor akan mendapatkan role `🔵 Kontributor/Kurator` di [server Discord](https://discord.gg/4zvW4VhrYV) dan hasil terjemahannya akan di index ke [Status Translasi](https://github.com/Xmatography/umachimi-id/wiki/Status-Translasi) beserta kreditnya. Sebanyak apapun hasil translasi kamu akan kami hargai, terima kasih telah ikut membangun proyek ini! ✨

Jika ada masalah atau merasa kebingungan tentang cara menerjemahkan atau cara menggunakan _Tools_, kamu bisa mengajukan pertanyaan ke channel `#Tanya-terkait-kontribusi❔` di [server Discord komunitas](https://discord.gg/4zvW4VhrYV).

> Proyek ini terwujud berkat bantuan dari komunitas [**Hachimi Edge**](https://hachimi.noccu.art/id/) dan para [**Kontributor**](https://github.com/Xmatography/umachimi-id/graphs/contributors).