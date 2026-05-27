# 🖨️ 3D Printing dengan SolidWorks dan Bambu Studio

Repository ini berisi materi pembelajaran mengenai **3D Printing**, mulai dari proses pembuatan model 3D menggunakan SolidWorks hingga proses slicing dan pencetakan menggunakan Bambu Studio.

---

# 📘 Pengertian 3D Printing

3D Printing atau Additive Manufacturing adalah proses pembuatan objek tiga dimensi dengan cara menambahkan material lapis demi lapis berdasarkan model digital.

Berbeda dengan proses manufaktur konvensional yang menghilangkan material (subtractive manufacturing), 3D printing membangun objek dari nol sesuai desain yang telah dibuat.

---

# 🎯 Tujuan Pembelajaran

Setelah mempelajari materi ini, diharapkan dapat:

- Memahami konsep dasar 3D Printing
- Membuat model 3D menggunakan SolidWorks
- Mengekspor file ke format STL
- Menggunakan Bambu Studio untuk slicing
- Mengatur parameter pencetakan
- Melakukan proses printing dengan benar

---

# 🔄 Workflow 3D Printing

```text
SolidWorks
    ↓
Modeling 3D
    ↓
Export STL
    ↓
Bambu Studio
    ↓
Slicing
    ↓
Generate G-Code
    ↓
3D Printing
```

---

# 🖥️ Software yang Digunakan

## 1. SolidWorks

SolidWorks digunakan untuk:

- Membuat model 3D
- Membuat part dan assembly
- Memeriksa dimensi desain
- Mengekspor file STL

### Format File

| Format | Fungsi |
|----------|----------|
| .SLDPRT | Part |
| .SLDASM | Assembly |
| .STL | File untuk printing |

---

## 2. Bambu Studio

Bambu Studio merupakan software slicer yang digunakan untuk:

- Membuka file STL
- Mengatur orientasi objek
- Menentukan parameter printing
- Membuat support
- Menghasilkan G-Code

---

# 🛠 Tahap 1: Membuat Desain di SolidWorks

## Membuat Part

Langkah umum:

1. Membuat Sketch
2. Memberikan Dimensi
3. Menggunakan Feature

Contoh Feature:

- Extrude Boss/Base
- Revolved Boss/Base
- Extrude Cut
- Fillet
- Chamfer

---

## Memastikan Model Siap Dicetak

Sebelum export STL:

✔ Tidak ada geometry error

✔ Model solid tertutup (watertight)

✔ Dimensi sesuai kebutuhan

✔ Tidak ada permukaan terbuka

---

# 📤 Export STL dari SolidWorks

Langkah:

File → Save As → STL (*.stl)

Kemudian atur:

- Unit: Millimeter
- Resolution: Fine

Hasil export berupa file STL yang siap diproses pada slicer.

---

# 📐 Pengertian STL

STL (Standard Tessellation Language) adalah format file yang digunakan untuk menyimpan bentuk geometri objek menggunakan mesh segitiga.

Format ini menjadi standar dalam dunia 3D Printing.

---

# 🖨 Tahap 2: Persiapan di Bambu Studio

## Import Model

1. Buka Bambu Studio
2. Klik Import
3. Pilih file STL

---

## Orientasi Model

Tujuan:

- Mengurangi support
- Mempercepat printing
- Meningkatkan kualitas hasil

Posisi terbaik adalah bagian terluas berada di bawah.

---

# ⚙️ Parameter Printing

## Layer Height

Menentukan ketebalan setiap lapisan.

Contoh:

| Layer Height | Kualitas |
|--------------|-----------|
| 0.08 mm | Sangat Halus |
| 0.12 mm | Halus |
| 0.20 mm | Standar |
| 0.28 mm | Cepat |

---

## Wall Count

Menentukan jumlah dinding luar.

Umumnya:

- 2–3 Wall untuk model biasa
- 4+ Wall untuk model kuat

---

## Top & Bottom Layers

Menentukan ketebalan lapisan atas dan bawah.

Semakin banyak layer:

- Lebih kuat
- Permukaan lebih rapi

---

## Infill

Mengisi bagian dalam model.

### Jenis Infill

- Grid
- Gyroid
- Cubic
- Triangles

### Persentase Infill

| Infill | Fungsi |
|----------|----------|
| 10% | Dekorasi |
| 20% | Standar |
| 40% | Kuat |
| 60%+ | Sangat Kuat |

---

## Printing Speed

Menentukan kecepatan nozzle saat mencetak.

Semakin tinggi:

- Waktu lebih cepat
- Risiko cacat meningkat

---

# 🏗 Support Structure

Support digunakan untuk menopang bagian yang menggantung (overhang).

## Kapan Menggunakan Support?

Jika sudut overhang lebih dari ±45°.

---

## Jenis Support

### Normal Support

Lebih kuat namun lebih sulit dilepas.

### Tree Support

Lebih hemat material dan mudah dilepas.

---

# 🌡 Material Filament

## PLA

Kelebihan:

- Mudah dicetak
- Cocok untuk pemula

Kekurangan:

- Kurang tahan panas

---

## PETG

Kelebihan:

- Lebih kuat
- Tahan air

---

## ABS

Kelebihan:

- Tahan panas

Kekurangan:

- Sulit dicetak
- Membutuhkan enclosure

---

## TPU

Kelebihan:

- Fleksibel

Digunakan untuk:

- Seal
- Cover
- Produk elastis

---

# 🔍 Preview Slicing

Sebelum printing:

- Periksa layer preview
- Periksa support
- Periksa estimasi waktu

Informasi yang dapat dilihat:

- Lama printing
- Berat material
- Panjang filament
- Jumlah layer

---

# 📡 Mengirim File ke Printer

Metode:

- WiFi
- LAN
- SD Card

Setelah slicing selesai, file G-Code siap dikirim ke printer.

---

# ⚠️ Kesalahan Umum

## Warping

Penyebab:

- Bed kurang panas
- Adhesi kurang baik

---

## Stringing

Penyebab:

- Retraction kurang optimal

---

## Layer Shift

Penyebab:

- Belt longgar
- Kecepatan terlalu tinggi

---

## Poor Adhesion

Penyebab:

- Bed kotor
- Leveling kurang baik

---

# 💡 Tips Printing

✔ Gunakan orientasi terbaik

✔ Hindari support berlebihan

✔ Gunakan infill sesuai kebutuhan

✔ Bersihkan build plate sebelum printing

✔ Lakukan preview sebelum mencetak

✔ Simpan filament dalam kondisi kering

---

# 🏭 Penerapan 3D Printing

Digunakan dalam:

- Pendidikan
- Manufaktur
- Robotika
- Otomotif
- Arsitektur
- Prototyping Produk
- Medis

---

# 🚀 Keunggulan 3D Printing

- Cepat membuat prototype
- Biaya rendah untuk produksi kecil
- Desain kompleks lebih mudah dibuat
- Mengurangi limbah material

---

# 📋 Kesimpulan

3D Printing merupakan teknologi manufaktur modern yang memungkinkan pembuatan objek tiga dimensi secara cepat dan presisi.

Dalam workflow yang digunakan:

- SolidWorks berfungsi sebagai software CAD untuk membuat model 3D.
- Bambu Studio berfungsi sebagai software slicer untuk menyiapkan model sebelum dicetak.

Kombinasi kedua software tersebut memungkinkan proses desain hingga produksi dilakukan secara efisien dan profesional.

---

✍️ Dokumentasi Pembelajaran CAD/CAM – 3D Printing menggunakan SolidWorks dan Bambu Studio
