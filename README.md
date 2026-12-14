# 💣 BOMBER — Simulasi Fisika Gerak Parabola

Aplikasi web interaktif berbasis HTML5 Canvas untuk mensimulasikan kinematika gerak parabola (kombinasi **GLB** pada sumbu horizontal dan **GLBB** pada sumbu vertikal) dalam skenario pengeboman udara ke target kapal laut.

## ✨ Fitur Utama

* **Simulasi Fisika Real-Time:** Pengaturan dinamis $v_0$, $h$, massa ($m$), gravitasi ($g$), angin, dan kecepatan kapal.
* **Lingkungan & Cuaca:** Preset Bumi, Bulan, dan Mars, mode siang/malam, serta cuaca Cerah, Hujan, dan Badai.
* **Mode Analisis & Timeline:** Inspeksi lintasan dengan *Free Cam*, *scrubber* waktu ($t$), vektor kecepatan, dan Energi Kinetik ($E_k$).
* **Preset & Auto-Aim:** Skenario uji siap pakai serta fitur *Auto-Aim* & *Auto-Drop*.
* **Single-File & Responsif:** Tanpa dependensi eksternal, audio prosedural (Web Audio API), dan mendukung *desktop* maupun *mobile*.

## 📐 Konsep Fisika

Bom dilepaskan dari pesawat yang melaju mendatar ($v_{0x} = v_0$, $v_{0y} = 0$) tanpa hambatan udara:

| Komponen | Persamaan | Keterangan | 
| ----- | ----- | ----- | 
| **Waktu Jatuh (**$t$**)** | $t = \sqrt{\frac{2h}{g}}$ | Tidak dipengaruhi oleh massa maupun angin | 
| **Kecepatan Horizontal (**$v_x$**)** | $v_x = v_0 + v_{\text{angin}}$ | Gerak Lurus Beraturan (GLB) | 
| **Jarak Lepas Ideal (**$\Delta X$**)** | $\Delta X = (v_x - v_{\text{kapal}}) \cdot t$ | Jarak mendatar pesawat ke kapal saat bom dilepas | 
| **Energi Kinetik (**$E_k$**)** | $E_k = \frac{1}{2} m (v_x^2 + (g \cdot t)^2)$ | Energi saat bom menghantam permukaan | 

## 🚀 Cara Menjalankan

1. *Clone* atau unduh repositori ini:

   ```
   git clone https://github.com/username/bomber-physics.git
   
   ```

2. Buka file `index.html` langsung melalui peramban (*browser*) modern (Chrome, Edge, Firefox, atau Safari).

## 🎮 Kontrol Singkat

* **`Spasi`** : Jatuhkan bom

* **`P`** : Jeda / lanjutkan simulasi (seret pesawat atau *scrub* lintasan bom saat dijeda)

* **`R`** : Kembalikan pesawat ke titik awal

* **`←` / `→`** : Geser posisi horizontal pesawat (saat siap / dijeda)

* **`Esc`** : Kembali ke menu utama

## 👥 Tim Pengembang (Kelompok 4)

* **Michellino Dayaqqova** — `F11.2026.00230`

* **Vallia Unzila Rizqyka** — `F11.2026.00258`

* **Marissa Bella Mumtazanoer** — `F11.2026.00234`
