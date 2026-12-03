<div align="center">

# 💣 BOMBER

### Simulasi Interaktif Gerak Parabola: Jatuhkan Bom, Kenai Kapal, Pahami Fisikanya

*Game edukasi fisika berbasis browser yang menggabungkan **GLB** (sumbu X) dan **GLBB** (sumbu Y) dalam satu permainan seru.*

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Canvas](https://img.shields.io/badge/Canvas_2D-0369a1?style=for-the-badge)
![Web Audio](https://img.shields.io/badge/Web_Audio_API-7c3aed?style=for-the-badge)
![Responsive](https://img.shields.io/badge/Responsive-Mobile_%7C_Tablet_%7C_Desktop-10b981?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**Tanpa instalasi · Tanpa build · Satu file HTML**

</div>

---

## 📖 Tentang Proyek

**BOMBER** adalah simulasi gerak parabola (proyektil) berbentuk game. Pemain mengendalikan sebuah pesawat yang terbang mendatar dan harus **menjatuhkan bom tepat pada waktunya** agar mendarat di atas kapal target.

Di balik gameplay-nya, setiap angka dihitung dengan rumus fisika yang sebenarnya dan ditampilkan secara langsung, sehingga cocok sebagai **alat peraga pembelajaran** untuk materi:

- Gerak Lurus Beraturan (GLB) pada sumbu horizontal
- Gerak Lurus Berubah Beraturan (GLBB) pada sumbu vertikal
- Gerak parabola dan pengaruh gravitasi, angin, serta kecepatan relatif target
- Energi kinetik saat tumbukan

> Bom dilepas dengan kecepatan awal yang sama dengan pesawat: **v₀ₓ = v₀** dan **v₀ᵧ = 0**.

---

## ✨ Fitur Utama

### 🎮 Gameplay
- **Target kapal** dengan radius ledakan **55 m**. Makin dekat ke pusat kapal, makin tinggi skor (maks. **1000**).
- **Skor & rekor** tersimpan otomatis di browser (`localStorage`).
- **Titik lepas ideal** ditandai langsung di layar, plus panel **Kunci Titik Lepas** yang membandingkan ΔX teori (angin tenang) dengan ΔX aktual (dengan angin).
- **Auto-Aim** dan **Auto-Drop** untuk melihat bagaimana solusi yang tepat bekerja.
- **Prediksi jalur** dan **vektor kecepatan (vₓ, vᵧ)** yang bisa dinyalakan atau dimatikan.
- Peringatan **ketinggian aman minimum 450 m** agar pesawat terhindar dari serpihan ledakan.

### 🌍 Lingkungan & Cuaca
| Lingkungan | Gravitasi (g) |
|---|---|
| 🌎 Bumi | 9,8 m/s² |
| 🌕 Bulan | 1,62 m/s² |
| 🔴 Mars | 3,71 m/s² |

- Mode **Siang / Malam** pada setiap lingkungan.
- Cuaca yang memengaruhi angin horizontal:

| Cuaca | Kecepatan angin |
|---|---|
| ☀️ Cerah | 0 m/s |
| 🌧️ Hujan & Petir | −10 m/s |
| ⛈️ Badai Petir | −25 m/s |

### 🔬 Mode Analisis
Setelah bom meledak, pilih **Mode Analisis** untuk:
- Melihat **grafik lintasan parabola** dan semua rumus yang dipakai.
- Menggeser **timeline waktu (t)** untuk memeriksa posisi bom di tiap detik.
- Membaca **Analisis Tumbukan**: vᵧ, kecepatan total, dan Energi Kinetik (Ek).

### 🎥 Kamera
- **Lebar**: seluruh area terlihat
- **Pesawat**: mengikuti pesawat
- **Bom**: mengikuti bom
- **Free Cam**: geser dan zoom bebas

### 🔊 Suara Prosedural
Efek suara dibuat langsung dengan **Web Audio API** (tanpa file audio). Volume mengikuti jarak kamera: makin jauh, suara makin kecil dan teredam.

### 📱 Responsif Penuh
| Perangkat | Layout |
|---|---|
| 🖥️ Desktop | HUD melayang, panel parameter di sisi kanan |
| 📱 Tablet (761–1024 px) | Navbar ringkas dengan flex-wrap, kartu HUD menyesuaikan lebar |
| 📲 HP (≤ 600 px) | Navbar 2 baris, HUD 3×2 yang padat, strip *Kunci Titik Lepas*, canvas 50vh, tombol ramah jempol, parameter 1 kolom di layar sempit |

---

## 🚀 Cara Menjalankan

### Opsi 1: Langsung buka
1. Unduh atau *clone* repositori ini.
2. Buka file `index.html` di browser modern (Chrome, Edge, Firefox, Safari).
3. Tekan **PLAY**.

```bash
git clone https://github.com/micellino/fisika.git
cd fisika
# buka index.html di browser
```

### Opsi 2: Server lokal (opsional)
```bash
# Python
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

### Opsi 3: GitHub Pages
1. Pastikan file utama bernama **`index.html`**.
2. Buka **Settings → Pages**.
3. Pada *Source*, pilih branch `main` dan folder `/ (root)`, lalu **Save**.
4. Game dapat dimainkan di `https://micellino.github.io/fisika/`.

> 💡 Game memuat font **Poppins** dan ikon **Font Awesome** dari CDN, jadi perlu koneksi internet agar tampilan ikon dan font tampil sempurna. Logika simulasi tetap berjalan tanpa internet.

---

## 🕹️ Cara Bermain

1. **Atur parameter** di tab **Parameter**: kecepatan dan ketinggian pesawat (min. 450 m), massa bom, gravitasi, jarak dan kecepatan kapal, serta angin atau cuaca.
2. **Pantau jarak ΔX**, yaitu jarak mendatar pesawat ke kapal. Nilai idealnya ada di tab **Rumus** dan di panel **Kunci Titik Lepas**.
3. **Jatuhkan bom** saat pesawat tepat di atas penanda kuning **"Titik lepas ideal"**.
4. **Baca hasilnya**: banner menampilkan skor dan selisih jarak. Buka **Mode Analisis** untuk melihat grafik dan rumusnya.

### Preset Demo
Empat preset baku (v₀ = 100 m/s, h = 500 m, g = 10 m/s², kapal diam) yang hanya berbeda pada massa dan angin:

| # | Skenario | Massa | Angin | Hasil yang diamati |
|---|---|---|---|---|
| 1 | Dasar | 500 kg | 0 | t = 10 s, ΔX = 1000 m |
| 2 | Massa | 1000 kg | 0 | t dan ΔX sama, Ek menjadi 2× lipat |
| 3 | Angin (+20 m/s) | 500 kg | +20 | ΔX ideal bergeser ke 1200 m |
| 4 | Angin (−20 m/s) | 500 kg | −20 | ΔX ideal bergeser ke 800 m |

---

## ⌨️ Kontrol

### Keyboard
| Tombol | Fungsi |
|---|---|
| `Spasi` | Jatuhkan bom |
| `P` | Jeda / lanjutkan |
| `R` | Kembalikan pesawat ke titik awal |
| `←` / `→` | Geser pesawat ±10 m (saat dijeda) |
| `+` / `-` | Zoom in / out (Free Cam atau saat dijeda) |
| `Esc` | Kembali ke menu utama |

### Mouse
| Aksi | Fungsi |
|---|---|
| Seret pesawat / bom (saat dijeda) | Atur posisi manual |
| Seret layar (Free Cam / dijeda) | Geser kamera |
| Scroll | Zoom |

### Layar Sentuh 📲
| Gestur | Fungsi |
|---|---|
| Seret pesawat / bom (saat dijeda) | Atur posisi manual |
| Seret satu jari (Free Cam / dijeda) | Geser kamera |
| Cubit dua jari | Zoom |

---

## 🧮 Rumus Fisika yang Dipakai

**Sumbu X: GLB** (percepatan 0)

$$v_x = v_0 + v_{angin}$$

**Sumbu Y: GLBB** (percepatan g ke bawah, $v_{0y}=0$)

$$h = \tfrac{1}{2}\,g\,t^2 \quad\Rightarrow\quad t = \sqrt{\frac{2h}{g}}$$

**Jarak lepas (ΔX)**

$$\Delta X_{teori} = (v_0 - v_{kapal})\,t \qquad \Delta X_{aktual} = (v_0 + v_{angin} - v_{kapal})\,t$$

**Saat tumbukan**

$$v_y = g\,t \qquad v = \sqrt{v_x^2 + v_y^2} \qquad E_k = \tfrac{1}{2}\,m\,v^2$$

> Tanpa hambatan udara, **massa bom tidak memengaruhi waktu jatuh (t) maupun jarak jatuh (ΔX)**. Massa hanya memengaruhi energi kinetik saat tumbukan.

---

## 🗂️ Struktur Proyek

```text
.
├── index.html     # Seluruh game: HTML + CSS + JavaScript dalam satu file
├── LICENSE        # Lisensi MIT
└── README.md
```

**Teknologi**
- **HTML5 Canvas 2D** untuk rendering langit, laut, pesawat, bom, dan efek ledakan
- **Vanilla JavaScript** (tanpa framework dan tanpa dependensi build)
- **Web Audio API** untuk efek suara prosedural
- **CSS Grid & Flexbox** dengan media query untuk layout responsif
- **Mouse dan touch events** untuk interaksi di desktop dan HP

---

## 👥 Tim Pengembang: Kelompok 4

| Nama | NIM |
|---|---|
| Michellino Dayaqqova | F11.2026.00230 |
| Vallia Unzila Rizqyka | F11.2026.00258 |
| Marissa Bella Mumtazanoer | F11.2026.00234 |

---

## 📄 Lisensi

Proyek ini bersifat open source dan dirilis di bawah **[Lisensi MIT](LICENSE)**. Anda bebas menggunakan, menyalin, memodifikasi, dan membagikannya, selama menyertakan pemberitahuan hak cipta dan lisensi asli.

---

<div align="center">

Dibuat dengan ❤️ dan fisika oleh **Kelompok 4**

⭐ Jika proyek ini bermanfaat, jangan lupa beri bintang di repositori!

</div>
