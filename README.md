# Story Phone Tasik

Website toko HP Story Phone Tasik di Kota Tasikmalaya, Jawa Barat. Menjual HP Android dan iPhone, baru maupun second.

## Fitur

- Beranda dengan ajakan belanja
- Pilihan brand Android dan iPhone
- Katalog dengan filter Semua, Android, iPhone, Baru, dan Second
- Tombol "Tanya stok" yang langsung membuka WhatsApp
- Bagian keunggulan toko dan kontak
- Responsif untuk HP, tablet, dan desktop
- Mode gelap otomatis mengikuti pengaturan perangkat

## Struktur file

```
story-phone-tasik/
├── index.html      # Seluruh website (HTML, CSS, dan JavaScript)
├── vercel.json     # Pengaturan deploy untuk Vercel
├── .gitignore
└── README.md
```

## Menjalankan di komputer

Cukup buka `index.html` di browser. Font dimuat dari Google Fonts, jadi perlu koneksi internet agar tampilannya sesuai.

## Yang perlu diganti sebelum publikasi

Cari dan ganti data berikut di `index.html`:

- Nomor WhatsApp `6281234567890` (muncul beberapa kali)
- Alamat toko, nomor telepon, dan jam buka di bagian kontak
- Nama dan foto produk di bagian katalog
- Judul dan teks promosi sesuai kebutuhan

## Deploy ke Vercel

1. Push repository ini ke GitHub.
2. Login ke [vercel.com](https://vercel.com) dengan akun GitHub.
3. Klik **Add New > Project**, lalu pilih repository `Storyphone-website`.
4. Biarkan pengaturan default (Framework Preset: Other), lalu klik **Deploy**.
5. Setiap commit baru ke branch `main` akan otomatis memperbarui website.
