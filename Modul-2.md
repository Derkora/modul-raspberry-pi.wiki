# Pemrograman GPIO

Tujuan: Membiasakan peserta dengan penggunaan pin GPIO pada Raspberry Pi untuk mengontrol perangkat elektronik seperti LED dan sensor sederhana.

## 1. Mengenal Diagram GPIO
GPIO (General Purpose Input/Output) adalah pin yang bisa diprogram untuk membaca input atau mengirim output. Pemahaman pinout GPIO sangat penting untuk menghindari kesalahan koneksi.

### Diagram GPIO: 
![gpio-diagram](https://github.com/user-attachments/assets/2dec5de5-6b79-4fe2-a1a4-8c55c9bb482a)

### Library GPIO pada python di Raspberry pi:
```bash
sudo apt-get install python-rpi.gpio python3-rpi.gpio
```

## 2. Rangkaian LED Sederhana
Mengontrol LED menggunakan GPIO adalah proyek dasar yang sangat efektif untuk memahami dasar output GPIO.
### Bahan yang Diperlukan:

LED, resistor (330Ω atau 220Ω), jumper wires, breadboard.

### Langkah Membuat Rangkaian:
![Blinking-LED](https://github.com/user-attachments/assets/e2ec5423-50e9-4f24-9023-c03f13fa8c1e)
- Sambungkan anoda LED (kaki panjang) ke salah satu pin GPIO (misal GPIO 8) melalui resistor.
- Hubungkan katoda LED ke ground (GND).

Kode Python `blinking_led.py` untuk Mengontrol LED:
```python
import RPi.GPIO as GPIO
from time import sleep

GPIO.setwarnings(False) # Ignore warning for now
GPIO.setmode(GPIO.BCM)  # Gunakan penomoran GPIO
GPIO.setup(8, GPIO.OUT)  # Atur GPIO 18 sebagai output

for i in range(5):
    GPIO.output(8, GPIO.HIGH)  # Nyalakan LED
    time.sleep(1)  # Tunggu 1 detik
    GPIO.output(8, GPIO.LOW)  # Matikan LED
    time.sleep(1)  # Tunggu 1 detik

GPIO.cleanup()  # Bersihkan pengaturan GPIO
```

Run dengan
```bash
python blinking_led.py
```

### Hasil 
![led-blink](https://github.com/user-attachments/assets/f04691ef-6f91-49b4-acbd-879bf34d61c9)

## Under Construction 

## Referensi
- https://learn.microsoft.com/id-id/dotnet/iot/tutorials/gpio-input
- https://raspberrypihq.com/making-a-led-blink-using-the-raspberry-pi-and-python/