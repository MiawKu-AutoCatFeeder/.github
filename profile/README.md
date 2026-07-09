# 🐾 MiawKu - IoT Automatic Cat Feeder

![Flutter](https://img.shields.io/badge/App-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![ESP32](https://img.shields.io/badge/Hardware-ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Database-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

MiawKu adalah sistem pakan kucing otomatis berbasis Internet of Things (IoT). Project ini mengintegrasikan perangkat keras mikrokontroler dengan aplikasi mobile untuk memberikan kemudahan dalam menjadwalkan, memantau, dan mengontrol pemberian pakan hewan peliharaan dari jarak jauh.

---

## ✨ Fitur Utama
* **📱 Remote Feeding:** Beri makan kucing dari mana saja melalui aplikasi mobile.
* **⚖️ Weight Monitoring:** Pemantauan sisa pakan secara *real-time* menggunakan sensor berat terintegrasi.
* **⏰ Scheduled Feeding:** Atur jadwal makan otomatis setiap harinya.
* **☁️ Cloud Sync:** Sinkronisasi data yang cepat dan aman menggunakan *real-time database*.

---

## 🛠️ Tech Stack

### Hardware
* **Microcontroller:** ESP32
* **Sensor:** Load Cell / Weight Sensor
* **Actuator:** Servo Motor *(Sesuaikan jika pakai komponen lain)*

### Software & Cloud
* **Mobile App:** Flutter (Dart)
* **Backend/Database:** Firebase (Realtime Database / Firestore & Authentication)

---

## 📺 Dokumentasi & Demo

Untuk melihat laporan lengkap dan bagaimana alat ini bekerja secara langsung, silakan cek tautan berikut:

| Jenis Dokumen | Tautan Akses |
| :--- | :--- |
| 📑 **Laporan Lengkap (PDF)** | [Buka di Google Drive](https://drive.google.com/drive/folders/17kntb-wy-H7TnpwKfuKFswaw1Cz2Y0tv?usp=sharing) |<img width="100" height="100" alt="qr drive" src="https://github.com/user-attachments/assets/7261e41d-c0a7-4849-b006-042bb63b1aa6" />
| 🎥 **Video Demo Alat** | [Tonton di YouTube](https://youtube.com/shorts/r6RG69kHrRA?si=ObUBzpZtFQGGts1R) |<img width="100" height="100" alt="qr yt" src="https://github.com/user-attachments/assets/f3e18157-09de-4ecf-a60a-3579e4f45a9c" />

*(Klik tautan di atas untuk diarahkan ke dokumen terkait)*

---

## 🚀 Cara Setup & Instalasi

### 1. Hardware (ESP32)
1. Buka folder `arduino_code` (sesuaikan dengan nama folder lu).
2. Konfigurasi kredensial WiFi dan API Key Firebase pada file `.ino`.
3. *Flash* kode ke ESP32 menggunakan Arduino IDE atau PlatformIO.

### 2. Mobile App (Flutter)
1. Pastikan Flutter SDK sudah terpasang di komputer.
2. Clone repository ini:
   ```bash
   git clone [https://github.com/MiawKu-AutoCatFeeder.git](https://github.com/MiawKu-AutoCatFeeder.git)
