# Proyek IoT
Kali ini, kita akan melakukan sebuah projek IoT dengan **menggunakan sensor jarak HC-SR04 dengan Raspberry Pi**. 

![image](https://github.com/user-attachments/assets/9d38d4b2-4e36-405b-bf5b-6fe5724da993)

Berikut peralatan yang perlu kita siapkan:

- Raspberry Pi (Model 2/3/4/5)
- Sensor Ultrasonik HC-SR04
- Breadboard
- Kabel jumper
- Resistor 1kΩ dan 2kΩ (untuk pembagi tegangan ECHO)
- Aplikasi terminal (misalnya: PuTTY) atau monitor langsung

## Skema Koneksi
![gpio-diagram](https://github.com/user-attachments/assets/2dec5de5-6b79-4fe2-a1a4-8c55c9bb482a)

| Pin HC-SR04 | Pin Raspberry Pi      | Keterangan       |
|-------------|------------------------|------------------|
| VCC         | Pin 2 (5V)             | Power 5V         |
| GND         | Pin 6 (GND)            | Ground           |
| TRIG        | GPIO 23 (Pin 16)       | Pemicu           |
| ECHO        | GPIO 24 (Pin 18)       | Penerima (via pembagi tegangan) |

> **Catatan:**  
> Pin ECHO menghasilkan sinyal 5V, sementara GPIO Raspberry Pi hanya mendukung 3.3V. Gunakan **resistor 2kΩ dan 1kΩ** sebagai pembagi tegangan untuk menurunkan tegangan sinyal tersebut.

## Membuat Kode Python untuk Mengukur Jarak
- Masuk ke terminal Raspberry Pi dan ketik perintah berikut:

```bash
nano sensor_jarak.py
```

- Salin kode berikut pada file `sensor_jarak.py`
```py
import RPi.GPIO as GPIO
import time

# Gunakan penomoran BCM
GPIO.setmode(GPIO.BCM)

# Atur GPIO
TRIG = 23
ECHO = 24

GPIO.setup(TRIG, GPIO.OUT)
GPIO.setup(ECHO, GPIO.IN)

def hitung_jarak():
    # Set TRIG rendah untuk memastikan tidak ada pulsa
    GPIO.output(TRIG, False)
    time.sleep(0.5)

    # Kirim pulsa selama 10 mikrodetik
    GPIO.output(TRIG, True)
    time.sleep(0.00001)
    GPIO.output(TRIG, False)

    # Waktu sinyal mulai
    while GPIO.input(ECHO) == 0:
        waktu_mulai = time.time()

    # Waktu sinyal diterima kembali
    while GPIO.input(ECHO) == 1:
        waktu_akhir = time.time()

    durasi = waktu_akhir - waktu_mulai

    # Kecepatan suara = 34300 cm/s
    jarak = durasi * 17150
    jarak = round(jarak, 2)

    return jarak

try:
    while True:
        jarak = hitung_jarak()
        print(f"Jarak: {jarak} cm")
        time.sleep(1)

except KeyboardInterrupt:
    print("Menghentikan program")
    GPIO.cleanup()
```

- Simpan program dan jalankan kode python tersebut
```py
python3 sensor_jarak.py
``` 

## Hasil
Program akan mencetak hasil dari deteksi sensor jarak setiap 1 detik

**Contoh:**
```
Jarak: 12.3 cm
Jarak: 13.1 cm
Jarak: 12.9 cm
```

## Pengembangan Lebih Lanjut

Projek ini dapat dilakukan pengembangan dengan ide sebagai berikut:

- Menyimpan data jarak ke file atau database
- Menghubungkan data ke platform IoT seperti Blynk, Thingspeak, dsb
- Menampilkan hasil ke LCD atau tampilan web

# Referensi
- https://pimylifeup.com/raspberry-pi-distance-sensor/
