# Tracker Detector

Tracker Detector adalah aplikasi web sederhana untuk mendeteksi wajah dan memperkirakan status stres melalui kamera webcam. Aplikasi dibangun dengan Flask, OpenCV, dan Flask-SocketIO, lalu menampilkan hasilnya di browser secara langsung.

> **Catatan:** Deteksi stres pada proyek ini hanya merupakan heuristik berbasis deteksi wajah dan mata. Hasilnya belum dapat dianggap sebagai diagnosis medis atau penilaian psikologis yang ilmiah.

## Fitur

- Mengakses kamera webcam perangkat
- Mendeteksi wajah menggunakan Haar Cascade
- Mendeteksi mata di dalam area wajah
- Menampilkan video kamera secara langsung di browser
- Menampilkan status deteksi dan tingkat stres setelah 5 detik
- Mengirim pembaruan status secara real-time melalui Socket.IO
- Menandai wajah yang terdeteksi sebagai stres pada video

## Teknologi

- Python 3
- Flask
- Flask-SocketIO
- OpenCV (`opencv-python`)
- Socket.IO
- HTML, CSS, dan JavaScript

## Struktur Proyek

```text
tracker-detector/
├── app.py                              # Aplikasi utama Flask
├── main.py                             # Salinan aplikasi utama
├── requirements.txt                    # Daftar dependency Python
├── haarcascade_frontalface_default.xml # Model deteksi wajah
├── haarcascade_eye.xml                 # Model deteksi mata
└── templates/
    └── index.html                      # Tampilan web aplikasi
```

## Persyaratan

- Python 3
- Kamera webcam
- Browser modern
- Izin akses kamera dari browser

## Instalasi

### 1. Masuk ke folder proyek

```powershell
cd D:\Fiqih_Folder\github\tracker-detector
```

### 2. Buat virtual environment

```powershell
python -m venv .venv
```

### 3. Aktifkan virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

Jika PowerShell memblokir script aktivasi, jalankan:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Kemudian aktifkan kembali virtual environment.

### 4. Pasang dependency

```powershell
python -m pip install -r requirements.txt
```

Jika instalasi dari `requirements.txt` mengalami masalah karena daftar dependency yang besar, instal dependency inti berikut:

```powershell
python -m pip install Flask Flask-SocketIO opencv-python
```

## Menjalankan Aplikasi

Pastikan virtual environment sudah aktif, lalu jalankan:

```powershell
python app.py
```

Buka browser dan kunjungi:

```text
http://127.0.0.1:5000
```

Izinkan akses kamera ketika browser meminta izin. Aplikasi akan melakukan deteksi selama 5 detik dan menampilkan hasil status.

## Cara Kerja

1. Browser membuka halaman utama dan memuat video dari `/video_feed`.
2. Server membuka webcam melalui `cv2.VideoCapture(0)`.
3. Setiap frame dikonversi ke citra grayscale.
4. OpenCV mendeteksi wajah menggunakan `haarcascade_frontalface_default.xml`.
5. OpenCV mendeteksi mata di dalam area wajah menggunakan `haarcascade_eye.xml`.
6. Jika dua mata terdeteksi, status dianggap tidak stres; jika tidak, aplikasi menandai status sebagai stres.
7. Setelah 5 detik, status dikirim ke browser melalui Socket.IO.

## Catatan Penting

- Aplikasi menggunakan kamera indeks `0`. Jika perangkat memiliki lebih dari satu kamera, indeks kamera mungkin perlu disesuaikan di `app.py`.
- Deteksi mata yang tidak sempurna dapat menghasilkan status stres yang keliru.
- Tingkat stres saat ini dibuat secara acak antara 0–100 saat kondisi stres terdeteksi. Nilai ini bukan hasil pengukuran biologis atau psikologis.
- Server berjalan pada `127.0.0.1:5000`, sehingga hanya dapat diakses dari komputer yang menjalankan aplikasi.
- `app.py` dan `main.py` saat ini memiliki isi yang sama. Gunakan `app.py` sebagai entry point utama.

## Pengembangan

Untuk mengubah konfigurasi server, edit bagian berikut pada `app.py`:

```python
socketio.run(app, debug=True, host='127.0.0.1', port=5000)
```

Untuk mengubah durasi deteksi, ubah nilai `5` pada fungsi `generate_frames()` dan nilai timer awal pada `templates/index.html`.

## Lisensi

Lisensi proyek belum ditentukan.
