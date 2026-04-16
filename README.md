# Eom Seonghyeon Portfolio Website

Website portfolio interaktif untuk idol Eom Seonghyeon dengan fitur slideshow otomatis, desain responsif, dan skema warna biru-abu pastel.

## Fitur

- **Slideshow Otomatis** - Hero section dengan foto yang berubah otomatis setiap 3 detik
- **Desain Responsif** - Tampilan optimal di desktop, tablet, dan mobile
- **Layout Foto & Teks** - Foto di kiri, teks di kanan yang berdampingan
- **Animasi Scroll** - Efek animasi saat scroll halaman
- **Touch/Swipe Support** - Navigasi slideshow dengan swipe di mobile
- **Keyboard Navigation** - Gunakan arrow keys untuk navigasi slideshow
- **Skema Warna** - Biru pastel dan abu-abu yang lembut

## Struktur File

```
Latihan MarkUp/
|-- index.html          # Halaman utama
|-- style.css          # Styling dengan tema biru-abu pastel
|-- script.js          # JavaScript untuk interaktivitas
|-- public/
|   |-- images/
|   |   |-- eom1.jpg   # Foto slideshow 1
|   |   |-- eom2.jpg   # Foto slideshow 2
|   |   |-- eom3.jpg   # Foto slideshow 3
|   |   |-- birth-photo.jpg    # Foto section kelahiran
|   |   |-- favorite-food.jpg  # Foto section makanan favorit
|   |   |-- gallery1.jpg  # Galeri foto 1
|   |   |-- gallery2.jpg  # Galeri foto 2
|   |   |-- gallery3.jpg  # Galeri foto 3
|   |   |-- gallery4.jpg  # Galeri foto 4
```

## Cara Mengganti Foto

1. **Ganti foto slideshow** - Replace file di `public/images/`:
   - `eom1.jpg`, `eom2.jpg`, `eom3.jpg` untuk slideshow utama

2. **Ganti foto section**:
   - `birth-photo.jpg` untuk section kelahiran
   - `favorite-food.jpg` untuk section makanan favorit
   - `gallery1.jpg` sampai `gallery4.jpg` untuk galeri

3. **Format foto** - Gunakan format JPG, PNG, atau SVG dengan ukuran:
   - Slideshow: 1200x800px (recommended)
   - Section photos: 500x400px (recommended)
   - Gallery: 300x300px (recommended)

## Kustomisasi Konten

### Mengubah Teks

Edit `index.html` untuk mengubah konten:
- **Section Kelahiran**: Ubah paragraf di `<section class="birth-section">`
- **Section Makanan**: Ubah paragraf di `<section class="food-section">`

### Mengubah Warna Tema

Edit `style.css` untuk kustomisasi warna:
- **Biru pastel**: `#a8dadc`, `#457b9d`
- **Abu-abu**: `#e2e8f0`, `#64748b`, `#475569`
- **Background**: `#f7fafc`, `#f1faee`

## Cara Menjalankan

1. Buka folder project di web server (XAMPP, Apache, etc.)
2. Akses `http://localhost/Latihan%20MarkUp/` di browser
3. Atau buka langsung `index.html` di browser

## Fitur Interaktif

- **Slideshow Otomatis**: Berubah setiap 3 detik
- **Keyboard Navigation**: Arrow kiri/kanan untuk navigasi slideshow
- **Touch/Swipe**: Swipe left/right di mobile
- **Hover Effects**: Efek hover pada gambar galeri
- **Smooth Scrolling**: Scroll halus antar section
- **Parallax Effect**: Efek parallax pada hero section

## Browser Support

- Chrome/Chromium (Recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Notes

- Foto saat ini adalah placeholder SVG, ganti dengan foto asli Eom Seonghyeon
- Website sudah responsif dan siap digunakan
- Semua fitur interaktif sudah aktif tanpa perlu setup tambahan
