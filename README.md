# Hidden Tourism of Central Java — Story Map

Story map interaktif wisata alam tersembunyi Jawa Tengah (Pegunungan, Pantai, Air Terjun, Kawasan Vulkanik, Ekowisata).

## Struktur folder
```
├── index.html          # halaman utama
├── css/
│   └── style.css        # semua styling
├── js/
│   └── script.js        # data 25 lokasi + logic peta (Leaflet)
├── data/
│   ├── central_java_hidden_tourism.geojson
│   └── central_java_hidden_tourism.csv
└── files/                # cadangan untuk aset lain (foto, dll)
```

## Menjalankan
Cukup buka `index.html` lewat GitHub Pages, atau jalankan local server (`python3 -m http.server`) di folder ini — jangan buka `index.html` langsung lewat `file://` karena beberapa browser memblokir fetch lokal.

## Deploy ke GitHub Pages
1. Pastikan struktur folder di repo persis seperti di atas — `css/style.css` dan `js/script.js` harus ada di path itu.
2. Settings → Pages → Branch `main` → Save.
3. Tunggu 1–2 menit, buka `https://<username>.github.io/<repo>/`.
