# Selamat datang di wiki Umachimi!

[**Umachimi**](https://umachimi.carrd.co) adalah proyek translasi terpusat berbasis komunitas untuk sebuah game simulasi gadis kuda dengan bahasa Indonesia atau bahasa daerah yang berada di kepulauan Indonesia.

Proyek ini dikemas dalam bentuk repositori Git, dengan format yang hanya bisa dimuat melalui [Hachimi Edge](https://hachimi.noccu.art/id/).

Tujuannya untuk memberikan pengalaman familiar kepada pemain di Indonesia, hingga memperlebar akses terhadap individu yang memiliki keterbatasan akan kemampuan bahasa yang tersedia pada rilisan resmi.

Halaman ini adalah halaman wiki yang memuat informasi tentang panduan, pedoman, hingga status dari penerjemahan dari proyek ini

> [!IMPORTANT]
> Sebagaimana proyek [Hachimi Edge](https://hachimi.noccu.art/id/) ditujukan, kami himbau untuk tidak menyalin tautan repositori ini untuk disebarkan secara luas.

# Dukungan
Kamu bisa mendukung proyek ini dengan:
+ Menambahkan konten translasi baru kemudian mengirimkan _**Pull Request**_ pada _branch_ yang tersedia di repositori (lihat [_Quickstart_](#quickstart))
+ Memberi kritik, saran, dan koreksi di [server Discord komunitas]((https://discord.gg/4zvW4VhrYV))
+ Berdonasi sebagai bentuk dukungan dan penyemangat bagi para kontributor proyek ini (via QRIS di laman [Umachimi-ID](https://umachimi.carrd.co))




# 🐎 Informasi Panduan dan Syarat Kontribusi

## _Quickstart_
Sebagai permulaan untuk kontribusi, lakukan _clone_ dengan perintah berikut di Terminal/Shell:
```
git clone --branch nama_branch https://github.com/Xmatography/umachimi-id
```
`nama_branch` mengacu kepada _branch_ yang dikhususkan untuk kontribusi pada area berikut ini:
+ `antarmuka` untuk bagian UI (_User Interface_) 
+ `cerita-lirik` untuk bagian Cerita dan Lirik Lagu
+ `karakter` untuk bagian karakter
+ `training` untuk bagian Skenario Karir
+ `komik` untuk bagian Komik (_ichi-koma_) 
+ `grafik` untuk bagian aset grafis
+ `staging` untuk lingkungan _staging_ (ujicoba). yang merasa ingin cepat mencoba-coba hasil kontribusi terkini boleh gunakan _branch_ ini.

## Informasi

Di dalam repositori ini, folder `localized_data` adalah inti dari proyek ini. Kemudian direktori repositori pusat Hachimi Edge akan mengunduh berkas-berkas di dalam folder terkait sebagai bentuk penyaluran kepada salinan gim milik kalian.

Isi folder tersebut dijelaskan sebagai berikut: 

```
📁 localized_data
 ┣ 📂 assets                                # Aset ikon, texture, dll
 ┣ 📄 includes_android                      # Aset khusus android
 ┣ 📄 includes_win                          # Aset khusus windows
 ┣ 📜 character_system_text_dict.json       # Berkas interaksi karakter
 ┣ 📜 config.json                           # Berkas konfigurasi
 ┣ 📜 hashed_dict.json                      # Berkas aset teks dalam hash
 ┣ 📜 localize_dict.json                    # Berkas lokalisasi
 ┣ 📜 race_jikkyo_comment_dict.json         # Berkas komentator lomba
 ┣ 📜 race_jikkyo_message_dict.json         # Berkas komentator lomba
 ┣ 📜 text_data_dict.json                   # Berkas data teks dalam game 
```

Untuk bisa mengubah berkas-berkas terkait, Kami menyarankan untuk mengikuti langkah-langkah yang tersedia melalui dokumentasi yang disediakan [Hachimi Edge](https://hachimi.noccu.art/id/docs/translation-guide/welcome)

## Persyaratan
Berikut adalah syarat-syarat yang harus dipenuhi agar diakui sebagai kontributor tetap dari proyek ini:

### Syarat umum
+ Kontributor harus menguasai beberapa alat yang dibutuhkan yaitu: **Git, Visual Studio Code, Python** (Opsional: **SQLite, Rust, dan Unity**) untuk mendukung hal teknis proyek.
+ Kontributor harus menjelaskan perubahan yang diterapkan pada setiap **_Pull Request_ (PR)** yang diajukan.
+ Laporkan setiap permasalahan, melalui _channel_ `#bug-report👾` di [server Discord](https://discord.gg/4zvW4VhrYV) komunitas (lihat [Dukungan](#dukungan))

### Peraturan
+ Jika ingin kontribusi, lakukan _fork_ pada repositori proyek ini dan mengirimkan **_Pull Request_ (PR)** kepada _branch_ terkait sesuai area yang diterjemahkan.
+ Kalian bebas mengirimkan **_Pull Request_ (PR)** kapan saja. **Namun**;
+ Semua supervisor hanya akan mengecek PR kontributor pada **Kamis hingga Sabtu.**
+ Walau di luar waktu tersebut mereka ada di forum, bukan berarti mereka bersedia membicarakan kondisi PR atau diskusi teknis proyek. **Supervisor berhak menolak** pertanyaan terkait **di luar jadwal**.
+ Rilis _Update_ penerjemahan dilakukan **dua minggu sekali** hingga **sebulan sekali** pada hari **Sabtu** dengan melakukan _branch merging_ ke `main` oleh _Project Leader_
+ Dilarang mengirimkan PR ke _branch_ `main` . Kami otomatis menolak.
+ Gunakan bahasa yang sopan dalam melakukan PR. 

# 📚 Pedoman Bahasa Dalam Translasi

Untuk mencapai pengalaman pengguna agar familiar dengan bahasa yang dipakai di dalam proyek ini, ada hal-hal yang perlu ditaati agar bisa diterima kala **_Pull Request_ (PR)** dari kontributor telah sampai ke Supervisor. Berikut tabel pedoman yang dimaksud.

|Konteks Translasi|Cara penerjemahan, anjuran, larangan|
|-|-|
|Umum|1. Utamakan bahasa pemersatu. (**Bahasa Indonesia**) dan wajib mengikuti acuan/kaidah yang berlaku berdasarkan [KBBI](https://kbbi.web.id/) & [EYD](https://eyd.netlify.app/).<br>2. Selalu diskusikan kepada supervisor untuk diksi yang sekiranya butuh penyesuaian.<br>3. Selain yang diperbolehkan, mohon untuk tidak menggunakan pendekatan bahasa informal yang terlalu jauh dari makna prinsip penerjemahan (mis: bahasa dari hal viral, _medsos_, dll).<br>4.**Dilarang** untuk menggunakan diksi/pendekatan bahasa yang bersifat _inside joke_ hingga bersifat stereotip bagi pengguna tertentu.|
|Antarmuka/_UI_|**1. Gunakan bahasa pemersatu.** atau;<br>2. Gunakan **Bahasa formal/pemersatu daerah utama** dari bahasa daerah terkait (untuk kontributor bahasa daerah).<br>2. Gunakan **bahasa netral** dan **baku**. (jika memungkinkan)|
|Dialog Karakter|1. Utamakan **bahasa yang sopan**.<br>2. Boleh menggunakan kata-kata informal yang sesuai dengan karakternya<br>2. Jika menggunakan bahasa daerah, harap dijaga familiaritasnya demi pengalaman yang baik terhadap pengguna akhir.<br>3.**Khusus kontributor untuk bahasa daerah**, pastikan pengguna akhir bisa membedakan **dialek** yang akan digunakan, dan tidak menerjemahkan seluruh dialog (hanya _slang_)|
|Komentator Balapan|Demi akurasi akan refleksi profesionalisme seperti referensi asli dari gim ini, **bahasa formal dan netral diwajibkan** terlepas dari bahasa yang digunakan.|
|Istilah-istilah teknis|Lihat [📚 Daftar konsensus istilah _in-game_](#-daftar-konsensus-istilah-in-game)|


## 📚 Daftar konsensus istilah _in-game_

Selain terjemahan secara umum dengan acuan kritis terhadap kaidah-kaidah tatabahasa Indonesia dari kalimat hingga diksi (tergantung situasi), berikut adalah istilah-istilah khusus _in-game_ yang disepakati:

|Istilah dalam game|Istilah yang disepakati (atau dengan singkatan)|
|-|-|
|Horsegirls/Trainee|[Umamusume]|
|Trainer|Trainer (**subjek**)|
|Train| Latih/Karir (tergantung konteks)
|Level|Tingkat; Lv.|
|Time|Waktu; Wkt.|
|Potential/Awakening|Potensi|
|Rest|Rehat|
|Infirmary|Klinik|
|Recreation|Liburan|
|Rest & Recreation|Rehat & Liburan|
|Title|Gelar|
|[istilah yang sudah familiar pada edisi Global]|[diimpor dengan penyesuaian]|

> Daftar akan terus bertambah/berubah mengikuti situasi kedepannya.

## Semuanya siap, selamat menerjemahkan!

Setelah membuat konten translasi baru dan **Pull Request** diterima oleh Maintainer, kamu akan mendapatkan role **Kontributor/Kurator** di [server Discord komunitas](https://discord.gg/4zvW4VhrYV), sebanyak apapun hasil translasi kamu akan kami hargai, terima kasih telah ikut membangun proyek ini! ✨

Jika ada masalah atau merasa kebingungan tentang cara menerjemahkan, kamu bisa memberikan pertanyaan ke channel `#Tanya-terkait-kontribusi❔` di [server Discord komunitas](https://discord.gg/4zvW4VhrYV).

# Kerabat Kerja
+ Project Leader : [**Xmatography**](https://github.com/Xmatography)
+ Repository Maintainer: [**Xmatography**](https://github.com/Xmatography), [**gagakitem**](https://github.com/ggktm), [**Ikazuu**](https://github.com/1kazuu)
+ Supervisor/Kontributor:
    + Antarmuka/_UI_ : [**Ikazuu**](https://github.com/1kazuu), [**gagakitem**](https://github.com/ggktm)
    + Cerita, Lirik Lagu: [**Xmatography**](https://github.com/Xmatography), [**MisuMatsu**](https://github.com/fadlanaruf)
    + Karakter: [**Xmatography**](https://github.com/Xmatography), [**MisuMatsu**](https://github.com/fadlanaruf)
    + Skenario : [**Xmatography**](https://github.com/Xmatography)
    + Komik (_ichi-koma_) : [**Nerjin**](https://github.com/Nerjin), [**MisuMatsu**](https://github.com/fadlanaruf)
    + Aset grafis : [**Xmatography**](https://github.com/Xmatography), [**gagakitem**](https://github.com/ggktm), [**Ikazuu**](https://github.com/1kazuu), [**FreyDerika**](https://github.com/FreyDerika)

> Proyek ini terwujud berkat bantuan dari komunitas [**Hachimi Edge**](https://hachimi.noccu.art/id/) dan para [kontributor](https://github.com/Xmatography/umachimi-id/graphs/contributors).