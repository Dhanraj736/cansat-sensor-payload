# CanSat Sensor and Data-Logging Payload

A mini CanSat system built as a CIA-III project in the Department of Aerospace Engineering, Sandip University, Nashik.

- **Team:** Dhanraj Sharma and Ranya Saini
- **Guide:** Amar Kulkarni
- **Based on:** an onboard-computer paper by Abhijit Gadekar
- **Author:** Dhanraj Sharma — B.Tech Aerospace Engineering, Sandip University (2023–2027), CGPA 8.0+

## What it is

A sensor and data-logging payload inside a soda-can structure, with parachute recovery and attachment rings. It logs timestamped sensor readings to an SD card.

## Hardware

- Raspberry Pi Pico (RP2040)
- MPU6050 accelerometer / gyroscope, over I2C
- SD-card module, over SPI
- BME280 sensor
- LiPo battery
- Parachute and attachment rings
- Soda-can structure

## Software

- MicroPython, programmed in Thonny (`main.py` on the Pico)
- Timestamped log lines written to the SD card

## Photos

![Assembled electronics: Raspberry Pi Pico, MPU6050 and SD-card module wired together](images/cansat-assembled-electronics.jpg)

![Sensor bring-up: Pico wired to the MPU6050, BME280 board separate](images/cansat-pico-mpu6050-bme280.jpg)

![Sensor bring-up, MPU6050 angled](images/cansat-pico-mpu6050-angled.jpg)

![Thonny: main.py code and Shell output](images/cansat-thonny-main-py.jpg)

## Honest status

- MPU6050 values are live.
- BME280 was tested separately.
- The combined logger still uses placeholder temperature / humidity / pressure values, labelled "Dummy BME Values" in the code: temp 30, humidity 60, pressure 1000.

## Tests

1. **Assembled electronics** — close-up of the wired Pico, MPU6050, SD-card module and LiPo battery.
   <video src="videos/cansat-assembled-electronics.mp4" controls preload="metadata"></video>
2. **Logging test 1** — Thonny live values, then a pan to the hardware (19.4 s).
   <video src="videos/cansat-logging-test-1.mp4" controls preload="metadata"></video>
3. **Logging test 2** — Thonny logging test (11.7 s).
   <video src="videos/cansat-logging-test-2.mp4" controls preload="metadata"></video>
4. **Drop test** — night drop test from a building balcony into plants below (14.7 s).
   <video src="videos/cansat-drop-test.mp4" controls preload="metadata"></video>

## What is not in this repo

The small CanSat-in-a-can photo with an orange base and eye-bolt, and the stock Raspberry Pi Pico product shot on a white background, are not from this project and are not used here. Only the photos and videos above are from this build.
