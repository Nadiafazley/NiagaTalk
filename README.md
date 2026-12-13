# NiagaTalk

NiagaTalk ialah prototaip aplikasi web progresif (PWA) untuk membantu peniaga berkomunikasi dengan pelanggan berbahasa Mandarin. Aplikasi ini menyediakan frasa jual beli Bahasa Melayu-Mandarin, panduan sebutan pinyin, audio, paparan besar untuk pelanggan dan kiraan harga dalam Mandarin.

## Maklumat projek

- **Subjek:** SBLKK4013 - Computational Linguistics
- **Tugasan:** Tugasan 2: Pembangunan Prototaip (NiagaTalk)
- **Institusi/konteks:** Universiti Utara Malaysia (UUM); peniaga sekitar Changlun dan UUM
- **Pensyarah:** Dr. Maizatul Azura binti Yahya

| Ahli kumpulan | No. matrik |
|---|---:|
| Siti Nurkhadijah Aisyah binti Zaharruddin | 299178 |
| Muhammad Fahmi Amin bin Mohd Faudzi | 299320 |
| Nadia Farhana binti Mohd Fazley | 300160 |
| Nor Fitriyani binti Zainol Abidin | 300206 |
| Nur Najihah binti Aznan | 300234 |
| Puteri Dayana Sorfina binti Mohd Azhar Shahril | 300912 |

## Pautan

- **Aplikasi langsung:** [https://niagatalk-uum.web.app](https://niagatalk-uum.web.app)
- **Repositori GitHub:** [https://github.com/Nadiafazley/NiagaTalk](https://github.com/Nadiafazley/NiagaTalk)
- **Firebase Console:** [Projek niagatalk-uum](https://console.firebase.google.com/project/niagatalk-uum/overview)

## Fungsi utama

- Cari dan tapis frasa mengikut kategori serta penutur (peniaga atau pelanggan).
- Simpan frasa kegemaran pada peranti.
- Terjemah ayat bebas Bahasa Melayu-Mandarin menggunakan AI, termasuk paparan pinyin.
- Jika teks daripada mikrofon tiada padanan frasa, AI terus cuba menterjemahkannya.
- Simpan terjemahan AI sebagai frasa, kemudian tandakan ☆ untuk memasukkannya ke Kegemaran.
- Paparkan pinyin dan dengar sebutan Mandarin melalui teks-ke-ucapan pelayar.
- Tunjukkan frasa dalam tulisan besar kepada pelanggan.
- Kira sebutan jumlah belian dan baki dalam Ringgit Malaysia dan Mandarin.
- Cari padanan frasa jual beli daripada teks Bahasa Melayu atau Mandarin.
- Cuba pengecaman suara Bahasa Melayu jika disokong oleh pelayar dan peranti.
- Pasang sebagai PWA; Service Worker menyediakan cache sebagai sandaran apabila tiada rangkaian.
- Antara muka sentiasa menggunakan mod cerah.

## Teknologi

- HTML, CSS dan JavaScript tanpa framework.
- Firebase Hosting.
- Firebase AI Logic dengan Gemini Developer API untuk terjemahan AI.
- Firebase App Check dengan reCAPTCHA Enterprise untuk melindungi panggilan AI pada aplikasi web.
- Web Speech API untuk teks-ke-ucapan dan pengecaman suara.
- Web App Manifest dan Service Worker untuk ciri PWA dan cache.

## Cara menggunakan aplikasi

1. Buka [aplikasi langsung](https://niagatalk-uum.web.app) dalam pelayar moden.
2. Pilih tab **Frasa**, **Harga**, **Terjemah** atau **Tetapan** pada navigasi bawah.
3. Dalam **Frasa**, pilih kategori atau penutur, cari frasa, dan tekan ikon bintang untuk menyimpannya.
4. Tekan **Dengar** untuk audio Mandarin atau **Tunjuk** untuk paparan besar kepada pelanggan.
5. Dalam **Harga**, masukkan jumlah belian dan amaun bayaran untuk melihat jumlah serta baki.
6. Dalam **Terjemah**, taip ayat atau benarkan mikrofon. NiagaTalk mencari padanan frasa; jika input suara tiada padanan, AI akan menterjemahkannya secara automatik. Untuk teks yang ditaip, tekan **Terjemah dengan AI**.
7. Pada kad terjemahan AI, tekan **Tambah ke Frasa** untuk menyimpan ayat. Kad itu muncul dalam kategori **AI** pada tab **Frasa**; tekan ☆ untuk menambahkannya ke **Kegemaran**.
8. Dalam **Tetapan**, hidupkan atau matikan pinyin, audio automatik dan teks besar.

Untuk memasang aplikasi, gunakan pilihan pemasangan pelayar. Pada iPhone atau iPad, pilih **Share/Kongsi > Add to Home Screen**.

## Menjalankan projek secara setempat

Keperluan: pelayar moden; Python 3 untuk pelayan setempat; Node.js dan npm jika ingin memasang Firebase CLI.

Cara cepat ialah membuka `public/index.html` dalam pelayar. Untuk menguji Service Worker dan pemasangan PWA, layankan folder `public` melalui localhost. Dari direktori projek, jalankan:

```bash
python -m http.server 8000 --directory public
```

Kemudian buka [http://localhost:8000](http://localhost:8000). Pengecaman suara mungkin memerlukan internet dan pelayar yang serasi.

## Deploy ke Firebase Hosting

Folder `public` ialah direktori laman yang diterbitkan. `firebase.json` menetapkan tapak Hosting `niagatalk-uum`, manakala `.firebaserc` memautkan projek Firebase `niagatalk-uum`.

1. Pasang Firebase CLI jika belum tersedia:

   ```bash
   npm install -g firebase-tools
   ```

2. Log masuk ke akaun Firebase:

   ```bash
   firebase login
   ```

3. Aktifkan Gemini Developer API melalui Firebase Console: buka [AI Logic](https://console.firebase.google.com/project/niagatalk-uum/ailogic), pilih **Get started**, kemudian pilih **Gemini Developer API**. Pilihan ini menyediakan penggunaan percuma mengikut had kuota Google. Jangan aktifkan Cloud Functions atau tukar projek kepada Blaze untuk fungsi terjemahan ini.

4. Untuk projek `niagatalk-uum`, aplikasi web sudah didaftarkan dalam App Check dengan penyedia reCAPTCHA Enterprise dan domain Hosting yang dibenarkan. Jika menggunakan projek Firebase lain, cipta site key web untuk domain laman itu, daftarkan penyedia tersebut dalam App Check, dan kemas kini `RECAPTCHA_ENTERPRISE_SITE_KEY` dalam `public/index.html`.

5. Deploy laman sahaja:

   ```bash
   firebase use
   firebase deploy --only hosting --project niagatalk-uum
   ```

6. Selepas deploy berjaya, laman tersedia di [https://niagatalk-uum.web.app](https://niagatalk-uum.web.app). Jika AI belum diaktifkan, semak konfigurasi AI Logic dan App Check/site key. Gemini Developer API mempunyai kuota percuma dan had penggunaan boleh berubah mengikut polisi Google.

Buat perubahan aplikasi di dalam `public/` sebelum deploy. Jika aset cache berubah, kemas kini nama cache dalam `public/sw.js` supaya peranti mengambil versi baharu.

## Struktur fail

```text
.
|-- .firebaserc             # Projek Firebase lalai
|-- firebase.json           # Konfigurasi Firebase Hosting
`-- public/
    |-- index.html          # Antara muka, gaya dan logik aplikasi
    |-- manifest.json       # Metadata PWA
    |-- sw.js                # Service Worker dan cache luar talian
    |-- icon-192.png         # Ikon PWA
    |-- icon-512.png         # Ikon PWA resolusi tinggi
    |-- logo.png             # Logo aplikasi
    `-- logo-full.png        # Aset logo penuh
```

## Nota skop

Terjemahan pantas menggunakan padanan frasa dan kata kunci. Input suara yang tiada padanan dihantar kepada Gemini untuk terjemahan; teks yang ditaip boleh dihantar melalui butang **Terjemah dengan AI**. Frasa AI yang ditambah dan Kegemaran disimpan dalam local storage pada pelayar/peranti yang digunakan sahaja, bukan pangkalan data awan dan tidak dikongsi atau diselaraskan dengan peranti lain. Audio dan pengecaman suara bergantung pada ciri yang disediakan oleh pelayar dan peranti.
