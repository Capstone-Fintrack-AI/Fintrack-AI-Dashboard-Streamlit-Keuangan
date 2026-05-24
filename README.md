# 💎 FinSight: Personal Financial Wealth Assistant

FinSight adalah sebuah aplikasi dashboard asisten keuangan personal berbasis web yang dirancang untuk membantu pengguna menganalisis kesehatan finansial, mendeteksi kebocoran anggaran (*budget leaks*), serta memetakan tren pengeluaran musiman secara real-time dan interaktif.

Aplikasi ini dikembangkan menggunakan framework **Streamlit** dengan pendekatan visualisasi modern menggunakan skema warna ala aplikasi perbankan digital premium (*Emerald Green* untuk Income dan *Coral Red* untuk Expenses).

---

## 🚀 Fitur Utama Dashboard

Aplikasi ini dibagi menjadi 3 modul analisis utama untuk menjawab tantangan manajemen keuangan makro:

* **🎯 Modul 1: Analisis Bocor Finansial ('Boros')** Memetakan kontribusi proporsi kategori pengeluaran (Keinginan, Kebutuhan, Tabungan) secara akurat menggunakan grafik lingkaran ketika indikator bulanan berada di status kritis (*overspending*).
* **⚖️ Modul 2: Efisiensi Arus Kas Makro** Menampilkan visualisasi komparasi volume agregat Uang Masuk (*Income*) vs Uang Keluar (*Expenses*) dengan grafik batang horizontal yang bersih dari angka indeks grid (`0`).
* **📉 Modul 3: Pola Tren Siklus Akhir Tahun** Analisis runut waktu (*time-series*) multi-tahun untuk mendeteksi anomali pengeluaran bulanan di kuartal ke-4 lengkap dengan rekomendasi intervensi keuangan dari AI.
* **⚙️ Kontrol Filter Dinamis & Pratinjau Data** Panel samping (*sidebar*) interaktif untuk memfilter data berdasarkan multi-tahun dan rentang bulan, serta fitur *tabel explorer* untuk melihat data mentah.

---

## 🛠️ Persyaratan Sistem & Dependensi

Proyek ini menggunakan beberapa library eksternal Python untuk pemrosesan data dan visualisasi grafik. Daftar library yang digunakan meliputi:

* `streamlit` (Framework UI Web)
* `pandas` (Manipulasi Data)
* `numpy` (Komputasi Numerik)
* `matplotlib` (Pembuatan Grafik Dasar)
* `seaborn` (Visualisasi Statistik Premium)
* `openpyxl` (Mesin Pembaca File Excel `.xlsx`)

---

## 💻 Cara Menjalankan Secara Lokal (Localhost)

Jika Anda ingin menjalankan atau mengembangkan dashboard ini di komputer lokal Anda, ikuti langkah-langkah berikut:

1.  **Clone Repository Ini**
    ```bash
    https://github.com/nandahidayah2006-lang/Fintrack-AI-Dashboard-Streamlit-Transaksi/tree/main
    ```

2.  **Instal Semua Dependensi** Pastikan Python sudah terinstal di komputer Anda, lalu jalankan perintah instalasi otomatis melalui file `requirements.txt`:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Siapkan Dataset** Pastikan file transaksi keuangan Anda (`DATASET_KEUANGAN_UPDATED.xlsx` atau `main data keuangan.xlsx`) berada di **folder yang sama** dengan file `dashboard.py`.

4.  **Jalankan Aplikasi Streamlit**
    ```bash
    streamlit run dashboard.py
    ```
    *Aplikasi otomatis akan terbuka di browser Anda pada alamat `http://localhost:8501`*

---

## 🌐 Deploy ke Streamlit Cloud

Aplikasi ini sepenuhnya kompatibel dan siap di-deploy ke **Streamlit Cloud Community**. 

> ⚠️ **Catatan Penting untuk Cloud Server:** > Pastikan file `requirements.txt` selalu berada di folder utama (*root*) repository GitHub Anda. File ini bertindak sebagai instruksi bagi server Streamlit online untuk menginstal library pendukung secara otomatis agar terhindar dari error `ModuleNotFoundError: No module named 'matplotlib'`.

---

## 📂 Struktur Repositori

```text
├── dashboard.py        
├── requirements.txt    
├── README.md            
└── DATASET_KEUANGAN_UPDATED.xlsx  
