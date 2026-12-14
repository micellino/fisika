# 💣 BOMBER — Simulasi Fisika Gerak Parabola

Aplikasi web interaktif berbasis HTML5 Canvas untuk mensimulasikan kinematika gerak parabola (kombinasi **GLB** pada sumbu horizontal dan **GLBB** pada sumbu vertikal) dalam skenario pengeboman udara ke target kapal laut.

---

## ✨ Fitur Utama

- **Simulasi Fisika Real-Time:** Pengaturan dinamis kecepatan pesawat ($v_0$), ketinggian ($h$), massa bom ($m$), gravitasi ($g$), angin ($v_{\text{angin}}$), serta kecepatan target kapal.
- **Lingkungan & Cuaca Dinamis:** Pilihan gravitasi **Bumi** ($9.8\text{ m/s}^2$), **Bulan** ($1.62\text{ m/s}^2$), dan **Mars** ($3.71\text{ m/s}^2$), mode siang/malam, serta efek cuaca (**Cerah**, **Hujan**, **Badai Petir**).
- **Mode Analisis & Timeline:** Inspeksi lintasan pasca-ledakan dengan kamera bebas (*Free Cam*), *scrubber* waktu jatuh ($t$), serta perhitungan langsung Energi Kinetik ($E_k$) dan vektor kecepatan ($v_x, v_y$).
- **Preset & Auto-Aim:** Skenario pengujian siap pakai serta fitur pembidik otomatis (*Auto-Aim* & *Auto-Drop*).
- **Zero-Dependency & Responsif:** Berjalan dalam satu file `index.html` tanpa proses *build*, dilengkapi audio prosedural (Web Audio API) serta tata letak responsif untuk *desktop* dan *mobile*.

---

## 📐 Konsep Fisika

Bom dilepaskan dari pesawat yang melaju mendatar ($v_{0x} = v_0$, $v_{0y} = 0$) tanpa hambatan udara:

| Komponen | Persamaan | Keterangan |
| :--- | :--- | :--- |
| **Waktu Jatuh ($t$)** | $t = \sqrt{\frac{2h}{g}}$ | Tidak dipengaruhi oleh massa maupun angin |
| **Kecepatan Horizontal ($v_x$)** | $v_x = v_0 + v_{\text{angin}}$ | Gerak Lurus Beraturan (GLB) |
| **Jarak Lepas Ideal ($\Delta X$)** | $\Delta X = (v_x - v_{\text{kapal}}) \cdot t$ | Jarak mendatar pesawat ke kapal saat bom dilepas |
| **Energi Kinetik ($E_k$)** | $E_k = \frac{1}{2} m (v_x^2 + (g \cdot t)^2)$ | Energi saat bom menghantam permukaan |

---

## 🚀 Cara Menjalankan

1. *Clone* atau unduh repositori ini:
   ```bash
   git clone https://github.com/micellino/bomber-physics.git
   ```
2. Buka file `index.html` langsung melalui peramban (*browser*) modern (Chrome, Edge, Firefox, atau Safari).

---

## 🎮 Kontrol Singkat

- **`Spasi`** : Jatuhkan bom
- **`P`** : Jeda / lanjutkan simulasi (seret pesawat atau *scrub* lintasan bom saat dijeda)
- **`R`** : Kembalikan pesawat ke titik awal
- **`←` / `→`** : Geser posisi horizontal pesawat (saat siap / dijeda)
- **`Esc`** : Kembali ke menu utama

---

## 👥 Tim Pengembang (Kelompok 4)

- **Michellino Dayaqqova** — `F11.2026.00230`
- **Vallia Unzila Rizqyka** — `F11.2026.00258`
- **Marissa Bella Mumtazanoer** — `F11.2026.00234`
