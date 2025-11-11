**Nama:** Muhammad Labib Al Zuhry 

**NRP:** 3223600049

**Kelas:** 3- D4 Teknik Komputer B


# 🚀 ESP32-S3 RTOS Multitasking Project

## 🧩 Deskripsi Proyek

Proyek ini menunjukkan implementasi **multitasking RTOS (FreeRTOS)** pada **ESP32-S3** menggunakan beberapa perangkat (peripheral) yang berjalan **secara paralel di dua core CPU**.

Seluruh komponen seperti LED, tombol, buzzer, servo, motor stepper, potensiometer, rotary encoder, dan OLED display dijalankan menggunakan **task-task terpisah**, yang diatur dengan **xTaskCreatePinnedToCore()** untuk memanfaatkan dual-core ESP32.

---

## ⚙️ Fitur Utama

| Fitur             | Deskripsi                                         | Core |
| ----------------- | ------------------------------------------------- | ---- |
| LED1 (Hijau)      | Blink setiap 500 ms                               | 0    |
| LED2 (Merah)      | Blink setiap 300 ms                               | 0    |
| LED3 (Kuning)     | Blink setiap 700 ms                               | 0    |
| Button1 & Button2 | Deteksi tekan tombol (dengan debounce)            | 0    |
| OLED Display      | Menampilkan teks statis (nama & NIM) via I2C      | 0    |
| Servo Motor       | Bergerak ke 0°, 90°, dan 180° bergantian          | 1    |
| Buzzer            | Bunyi beep periodik (manual PWM)                  | 1    |
| Potensiometer     | Membaca nilai analog dan menampilkannya di Serial | 1    |
| Rotary Encoder    | Membaca arah putaran dan menghitung langkah       | 1    |
| Stepper Motor     | Bergerak bolak-balik otomatis                     | 1    |

---

## 🪛 Koneksi Pin (Berdasarkan Wokwi JSON)

| Komponen                      | Pin ESP32-S3    | Keterangan          |
| ----------------------------- | --------------- | ------------------- |
| **LED1 (Hijau)**              | GPIO 6          | Output              |
| **LED2 (Merah)**              | GPIO 4          | Output              |
| **LED3 (Kuning)**             | GPIO 5          | Output              |
| **Button1**                   | GPIO 8          | Input pull-up       |
| **Button2**                   | GPIO 3          | Input pull-up       |
| **Buzzer**                    | GPIO 7          | Output (PWM manual) |
| **Potensiometer (SIG)**       | GPIO 19         | Analog input        |
| **Servo (PWM)**               | GPIO 42         | PWM output          |
| **Stepper Motor (via A4988)** | STEP=15, DIR=16 | Motor control       |
| **Encoder CLK**               | GPIO 12         | Input               |
| **Encoder DT**                | GPIO 13         | Input               |
| **Encoder SW**                | GPIO 14         | Push button         |
| **OLED SDA**                  | GPIO 2          | I²C Data            |
| **OLED SCL**                  | GPIO 1          | I²C Clock           |
| **Power (VCC/GND)**           | 3.3V / GND      | Semua modul         |

---

## 🧠 Arsitektur FreeRTOS

* **Core 0:**
  LED tasks, Button tasks, dan OLED task
* **Core 1:**
  Servo, Buzzer, Potensiometer, Encoder, dan Stepper motor

Semua task berjalan dengan prioritas yang seimbang, kecuali beberapa (misalnya `BUZZER` dan `ENCODER`) yang diberi prioritas lebih tinggi (10).

---

## 🖥️ Tampilan OLED

OLED menampilkan:

```
Muhammad Labib
3223600049
```

---

## 🧰 Software yang Digunakan

* **VS Code + PlatformIO**
* **Framework:** Arduino
* **Board:** `esp32-s3-devkitc-1`
* **Simulator:** [Wokwi](https://wokwi.com)
* **Libraries:**

  * Adafruit GFX Library
  * Adafruit SSD1306
  * ESP32Servo
  * AccelStepper
  * Wire

# 🧠 ESP32-S3 RTOS Multi-Task Project

Proyek ini menggunakan **FreeRTOS** di **ESP32-S3 DevKitC-1** dengan berbagai task terpisah seperti LED, Buzzer, Servo, Stepper, OLED, Potensiometer, dan Encoder.

---

## ⚙️ 1. Persiapan Awal

Kamu bisa menjalankan proyek ini lewat dua cara:

- 💻 **VS Code + PlatformIO** → untuk menjalankan langsung di board ESP32  
- 🌐 **[Wokwi.com](https://wokwi.com)** → untuk simulasi online  

---

## 🔧 2. Instalasi PlatformIO (jika pakai VS Code)

1. Tekan `Ctrl + Shift + X` untuk membuka **Extensions**  
2. Cari **PlatformIO IDE**  
3. Klik **Install**  
4. Tunggu hingga konfigurasi selesai  

---

## 🗂️ 3. Membuat Proyek Baru

1. Klik ikon **PlatformIO (alien)** di sidebar kiri  
2. Pilih **New Project**  
3. Masukkan nama proyek (contoh: `ESP32S3_RTOS_Project`)  
4. Pilih board: `ESP32-S3-DevKitC-1`  
5. Framework: `Arduino`  
6. Klik **Finish** dan tunggu  

---

## 💻 4. Menambahkan Kode

Buka file:
```

src/main.cpp

````

Lalu salin seluruh kode program RTOS ke dalamnya.

Contoh penggunaan task:
```cpp
xTaskCreatePinnedToCore(TaskLED1, "LED1", 2048, NULL, 1, NULL, 0); // Core 0
xTaskCreatePinnedToCore(TaskServo, "SERVO", 4096, NULL, 1, NULL, 1); // Core 1
````

---

## ⚙️ 5. Konfigurasi `platformio.ini`

Pastikan file `platformio.ini` berisi:

```ini
[env:esp32-s3-devkitc-1]
platform = espressif32
board = esp32-s3-devkitc-1
framework = arduino
monitor_speed = 115200
lib_deps =
  adafruit/Adafruit GFX Library
  adafruit/Adafruit SSD1306
  waspinator/AccelStepper
  madhephaestus/ESP32Servo
  thingpulse/ESP8266 and ESP32 OLED driver for SSD1306 displays
```

---

## 🧱 6. Build dan Jalankan

Klik ikon **✓ (centang)** di bawah VS Code untuk **Build Project**.
Jika berhasil, file firmware akan muncul di:

```
.pio/build/esp32-s3-devkitc-1/firmware.bin
```

---

## 🧩 7. Simulasi di Wokwi (Opsional)

Buat file `diagram.json` untuk konfigurasi wiring.
Contoh sederhana:

```json
{
  "connections": [
    ["esp32-s3:2", "oled:1", "green", "SDA"],
    ["esp32-s3:1", "oled:2", "yellow", "SCL"]
  ]
}
```

Lalu buat file `wokwi.toml`:

```toml
[wokwi]
version = 1
firmware = ".pio/build/esp32-s3-devkitc-1/firmware.bin"
elf = ".pio/build/esp32-s3-devkitc-1/firmware.elf"
```

Jalankan simulasi:

* Tekan `F1`
* Ketik **“Wokwi: Start Simulation”**
* Tekan **Enter**

---

## ✅ 8. Hasil

Jika berhasil, kamu akan melihat di Serial Monitor log seperti:

```
[BUTTON1] Pressed!
[POT] Value: 1234
[ENCODER] Count: 5
```

LED berkedip, servo bergerak, stepper berputar, buzzer berbunyi, dan OLED menampilkan teks.

---


Gambar Wiring 
<img width="912" height="894" alt="image" src="https://github.com/user-attachments/assets/b6172789-9816-40b5-b2b0-d5ccc06b9da0" />

Video Simulasi


https://github.com/user-attachments/assets/7b582470-ca9b-4395-b2e7-1fb1019f0c2d

