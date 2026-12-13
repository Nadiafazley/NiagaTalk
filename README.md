# NiagaTalk

NiagaTalk ialah prototaip aplikasi web progresif (PWA) untuk membantu peniaga berkomunikasi dengan pelanggan berbahasa Mandarin. Aplikasi ini menyediakan frasa jual beli dalam Bahasa Melayu dan Mandarin, panduan sebutan pinyin, sebutan audio, paparan besar untuk pelanggan, dan kiraan harga dalam Mandarin.

## Maklumat projek

- **Subjek:** SBLKK4013 â€” Computational Linguistics
- **Tugasan:** Tugasan 2
- **Institusi/konteks:** Universiti Utara Malaysia (UUM); peniaga sekitar Changlun dan UUM
- **Nama projek:** NiagaTalk
- **Pensyarah:** Dr. Maizatul Azura binti Yahya

| Ahli kumpulan | No. matrik |
|---|---:|
| Siti Nurkhadijah Aisyah binti Zaharruddin | 299178 |
| Muhammad Fahmi Amin bin Mohd Faudzi | 299320 |
| Nadia Farhana binti Mohd Fazley | 300160 |
| Nor Fitriyani binti Zainol Abidin | 300206 |
| Nur Najihah binti Aznan | 300234 |
| Puteri Dayana Sorï¬na binti Mohd Azhar Shahril | 300912 |

## Pautan

- **Aplikasi langsung:** [https://niagatalk-uum.web.app](https://niagatalk-uum.web.app)
- **Repositori GitHub:** [https://github.com/Nadiafazley/NiagaTalk](https://github.com/Nadiafazley/NiagaTalk)
- **Firebase Console:** [Projek niagatalk-uum](https://console.firebase.google.com/project/niagatalk-uum/overview)

## Fungsi utama

- **Frasa jual beli:** Cari dan tapis frasa mengikut kategori serta penutur (peniaga atau pelanggan).
- **Kegemaran:** Simpan frasa yang kerap digunakan pada peranti.
- **Pinyin:** Paparkan panduan sebutan Mandarin.
- **Audio Mandarin:** Gunakan fungsi teks-ke-ucapan pelayar untuk membunyikan frasa.
- **Paparan pelanggan:** Tunjukkan frasa dalam tulisan besar supaya pelanggan boleh membacanya.
- **Kiraan harga:** Tukarkan amaun dan baki dalam Ringgit Malaysia kepada sebutan Mandarin.
- **Terjemahan asas:** Cari padanan frasa terdekat daripada teks Bahasa Melayu atau Mandarin.
- **Input suara:** Cuba pengecaman suara Bahasa Melayu jika disokong oleh pelayar dan peranti.
- **PWA dan cache luar talian:** Pasang aplikasi pada peranti dan gunakan salinan cache sebagai sandaran apabila tiada rangkaian.
- **Tema:** Antara muka sentiasa dalam mod cerah.

## Teknologi

- HTML, CSS dan JavaScript tanpa framework.
- Firebase Hosting untuk menerbitkan laman.
- Web Speech API pelayar untuk teks-ke-ucapan dan pengecaman suara.
- Web App Manifest dan Service Worker untuk ciri PWA serta cache.

## Cara menggunakan aplikasi

1. Buka [aplikasi langsung](https://niagatalk-uum.web.app) menggunakan pelayar moden.
2. Pilih tab **Frasa**, **Harga**, **Terjemah** atau **Tetapan** pada navigasi bawah.
3. Dalam **Frasa**, pilih kategori atau penutur, masukkan kata carian, dan tekan ikon bintang untuk menyimpan frasa.
4. Tekan **Dengar** untuk memainkan audio Mandarin. Ketersediaan suara bergantung pada sokongan suara dalam peranti.
5. Tekan **Tunjuk** untuk memaparkan frasa dengan tulisan besar kepada pelanggan.
6. Dalam **Harga**, masukkan jumlah belian dan amaun bayaran untuk melihat sebutan harga serta baki.
7. Dalam **Terjemah**, masukkan ayat Bahasa Melayu atau Mandarin untuk mencari frasa yang sepadan. Jika mahu menggunakan mikrofon, benarkan akses apabila diminta.
8. Dalam **Tetapan**, hidupkan atau matikan pinyin, audio automatik dan teks besar.

Untuk memasang aplikasi, gunakan pilihan pemasangan yang disediakan oleh pelayar. Pada iPhone atau iPad, gunakan **Share/Kongsi â†’ Add to Home Screen**.

## Menjalankan projek secara setempat

Keperluan:

- Pelayar moden seperti Google Chrome atau Microsoft Edge.
- Node.js dan npm jika mahu memasang Firebase CLI.

Cara cepat: buka `public/index.html` dalam pelayar. Untuk menguji Service Worker dan ciri pemasangan PWA, jalankan laman melalui `localhost` atau HTTPS. Contohnya, daripada direktori projek:

```bash
python -m http.server 8000 --directory public
```

Kemudian buka [http://localhost:8000](http://localhost:8000). Sesetengah fungsi seperti pengecaman suara mungkin memerlukan internet dan sokongan pelayar.

## Deploy ke Firebase Hosting

Folder `public` ialah direktori yang diterbitkan. `firebase.json` menetapkan tapak Hosting `niagatalk-uum`, dan `.firebaserc` memautkan projek `niagatalk-uum`.

1. Pasang Firebase CLI jika belum tersedia:

   ```bash
   npm install -g firebase-tools
   ```

2. Log masuk ke akaun Firebase:

   ```bash
   firebase login
   ```

3. Dari direktori projek, semak projek aktif dan deploy:

   ```bash
   firebase use
   firebase deploy --only hosting --project niagatalk-uum
   ```

4. Selepas deploy selesai, aplikasi tersedia di [https://niagatalk-uum.web.app](https://niagatalk-uum.web.app).

Pastikan perubahan aplikasi dibuat dalam `public/` sebelum deploy. Jika aset yang dicache berubah, kemas kini nama cache dalam `public/sw.js` supaya peranti memuatkan versi baharu.

## Struktur fail

```text
.
â”œâ”€â”€ .firebaserc            # Projek Firebase lalai
â”œâ”€â”€ firebase.json          # Konfigurasi Firebase Hosting
â””â”€â”€ public/
    â”œâ”€â”€ index.html         # Antara muka, gaya dan logik aplikasi
    â”œâ”€â”€ manifest.json      # Metadata PWA
    â”œâ”€â”€ sw.js               # Service Worker dan cache luar talian
    â”œâ”€â”€ icon-192.png        # Ikon PWA
    â”œâ”€â”€ icon-512.png        # Ikon PWA resolusi tinggi
    â”œâ”€â”€ logo.png            # Logo aplikasi
    â””â”€â”€ logo-full.png       # Aset logo penuh
```

## Nota skop

Terjemahan dalam prototaip menggunakan padanan frasa dan kata kunci, bukan perkhidmatan terjemahan automatik. Audio dan pengecaman suara bergantung pada ciri yang disediakan oleh pelayar dan peranti.

