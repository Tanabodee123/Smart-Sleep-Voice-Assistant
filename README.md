

# Smart Sleep & Voice Assistant

ระบบควบคุมสภาพแวดล้อมภายในห้องด้วยเสียง เว็บไซต์ และระบบอัตโนมัติ โดยใช้ ESP32-S3 และ FreeRTOS

## Overview

**Smart Sleep & Voice Assistant** เป็นโปรเจกต์ Embedded Systems และ IoT ที่พัฒนาขึ้นเพื่อช่วยควบคุมอุปกรณ์ภายในห้อง โดยสามารถตรวจวัดอุณหภูมิและความชื้น ควบคุมพัดลมอัตโนมัติตามอุณหภูมิ และควบคุมไฟผ่านคำสั่งเสียง เว็บไซต์ หรือปุ่มกดบนตัวอุปกรณ์

ระบบใช้ ESP32-S3 เป็น Microcontroller หลัก และใช้ FreeRTOS ในการจัดการการทำงานแบบ Multitasking

## Features

- **Environmental Monitoring** — ตรวจวัดอุณหภูมิและความชื้นภายในห้อง
- **Automatic Fan Control** — เปิดและปิดพัดลมอัตโนมัติตามอุณหภูมิที่กำหนด
- **Voice Control** — สั่งงานไฟและพัดลมด้วยเสียงแบบ Offline
- **Web Control** — ควบคุมอุปกรณ์และตั้งค่าผ่านเว็บไซต์
- **LED Brightness Control** — ปรับความสว่างไฟได้ 4 ระดับ
- **Physical Button Control** — ควบคุมอุปกรณ์ผ่านปุ่มกดบนตัวเครื่อง
- **OLED Display** — แสดงข้อมูลและสถานะการทำงาน

## Hardware

| Component | Model | Description |
|---|---|---|
| Microcontroller | ESP32-S3 N16R8 | ควบคุมระบบหลัก |
| Temperature & Humidity Sensor | AHT20 | ตรวจวัดอุณหภูมิและความชื้น |
| Microphone | INMP441 | รับเสียงสำหรับระบบ Voice Recognition |
| Display | OLED SSD1306 0.96" | แสดงข้อมูลระบบ |
| LED | DC 12V LED Module | แสดงแสงสว่างและปรับความสว่าง |
| Fan | DC 12V 40×40mm | ระบายอากาศ |
| Driver | MOSFET | ควบคุม LED และ Fan |
| Power Supply | DC 12V Adapter | จ่ายไฟให้ระบบ |

> รายการอุปกรณ์อาจเปลี่ยนแปลงได้ตามผลการทดสอบและการออกแบบวงจรจริง

## Software & Technologies

| Technology | Usage |
|---|---|
| C / C++ | พัฒนา Firmware |
| ESP-IDF | Development Framework |
| FreeRTOS | จัดการ Task และทรัพยากรระบบ |
| ESP-SR / MultiNet | ประมวลผลคำสั่งเสียง |
| HTML | โครงสร้างเว็บไซต์ |
| CSS | ตกแต่งเว็บไซต์ |
| JavaScript | จัดการการทำงานของเว็บไซต์ |
| Wi-Fi | เชื่อมต่อระหว่างอุปกรณ์กับเว็บไซต์ |
| NVS / Preferences | บันทึกการตั้งค่าระบบ |

## System Architecture

```mermaid
flowchart TD
    A[ESP32-S3] --> B[FreeRTOS]

    B --> C[Sensor Task]
    B --> D[Voice Task]
    B --> E[Control Task]
    B --> F[Web Task]
    B --> G[Display Task]

    C --> H[AHT20]
    D --> I[INMP441]
    E --> J[MOSFET Driver]
    J --> K[LED Module]
    J --> L[DC Fan]
    F --> M[Web Interface]
    G --> N[OLED Display]
```

## System Operation

### 1. Environmental Monitoring
AHT20 ตรวจวัดอุณหภูมิและความชื้น จากนั้นส่งข้อมูลผ่าน I2C ไปยัง ESP32-S3 เพื่อประมวลผลและแสดงผลบน OLED และเว็บไซต์

### 2. Automatic Fan Control

ระบบมี 2 โหมดการทำงาน

- **Auto Mode:** ควบคุมพัดลมตามอุณหภูมิที่ผู้ใช้กำหนด
- **Manual Mode:** ผู้ใช้ควบคุมการเปิดและปิดพัดลมด้วยตนเอง

ตัวอย่างการตั้งค่า:
- อุณหภูมิสูงกว่า 30°C → เปิดพัดลม
- อุณหภูมิต่ำกว่า 27°C → ปิดพัดลม

ระบบใช้ Hysteresis เพื่อป้องกันการเปิดและปิดพัดลมบ่อยเกินไป

### 3. Voice Control

รับเสียงผ่าน INMP441 และประมวลผลด้วย ESP-SR / MultiNet โดยออกแบบให้รองรับคำสั่งเสียงแบบ Offline

ตัวอย่างคำสั่ง:
- Light On / Light Off
- Brightness 25 / 50 / 75 / 100
- Fan On / Fan Off

### 4. Web Control

ESP32-S3 สร้าง Wi-Fi Access Point เพื่อให้โทรศัพท์หรือคอมพิวเตอร์เชื่อมต่อเข้ากับอุปกรณ์โดยตรง

เว็บไซต์สามารถ:
- แสดงอุณหภูมิและความชื้น
- แสดงสถานะไฟและพัดลม
- เปิดและปิดไฟ
- ปรับความสว่างไฟ
- เปิดและปิดพัดลม
- เปลี่ยนโหมด Auto / Manual
- ตั้งค่าอุณหภูมิสำหรับควบคุมพัดลม

ไม่จำเป็นต้องใช้อินเทอร์เน็ตหรือ Cloud Server

## Communication Protocol

| Protocol | Description |
|---|---|
| I2C | สื่อสารกับ AHT20 และ OLED |
| I2S | รับข้อมูลเสียงจาก INMP441 |
| GPIO | อ่านสถานะปุ่มกด |
| PWM | ควบคุมความสว่าง LED |
| Wi-Fi | สื่อสารกับ Web Interface |
| GPIO | ส่งสัญญาณควบคุม MOSFET Driver |

## FreeRTOS Tasks

ระบบแบ่งการทำงานออกเป็น Task ดังนี้

| Task | Responsibility |
|---|---|
| Sensor Task | อ่านค่าอุณหภูมิและความชื้น |
| Voice Task | รับและประมวลผลคำสั่งเสียง |
| Control Task | ประมวลผลคำสั่งและควบคุมอุปกรณ์ |
| Web Task | จัดการ Web Server และคำสั่งจากเว็บไซต์ |
| Display Task | อัปเดตข้อมูลบน OLED |

มีการพิจารณาใช้ FreeRTOS Queue, Mutex, Semaphore, Software Timer และ Event Group ตามความเหมาะสมของระบบ

## Project Structure

โครงสร้างไฟล์เบื้องต้น (ปรับตามการพัฒนาจริง)

```text
Smart-Sleep-Voice-Assistant/
│
├── firmware/
│   ├── main/
│   │   ├── main.cpp
│   │   ├── sensor_task.cpp
│   │   ├── voice_task.cpp
│   │   ├── control_task.cpp
│   │   ├── web_task.cpp
│   │   └── display_task.cpp
│   │
│   └── CMakeLists.txt
│
├── web/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── hardware/
│   ├── schematic/
│   ├── pcb/
│   └── bom/
│
├── docs/
│   ├── block_diagram/
│   └── images/
│
└── README.md
```

## Development Plan

1. ศึกษาและทดสอบอุปกรณ์แต่ละส่วน
2. ทดลองอ่านค่า Sensor และแสดงผล OLED
3. ทดลองควบคุม LED และ Fan ผ่าน MOSFET
4. พัฒนาระบบ Voice Recognition
5. พัฒนา Web Interface และ Web Server
6. พัฒนา Firmware ด้วย FreeRTOS
7. รวมระบบและทดสอบการทำงานร่วมกัน
8. ออกแบบ Schematic และ PCB Layout
9. ผลิต PCB ประกอบวงจร และทดสอบระบบจริง

## Project Scope

โปรเจกต์นี้มุ่งเน้นการควบคุมอุปกรณ์ภายในห้องในระดับต้นแบบ โดยไม่รวม:
- Cloud Server
- Mobile Application
- ระบบสมาชิก
- การควบคุมผ่านอินเทอร์เน็ตภายนอก
- การวิเคราะห์คุณภาพการนอน
- การเก็บประวัติข้อมูลระยะยาว

## Project Status

**Status:** Planning / Development

โปรเจกต์อยู่ในขั้นตอนวางแผนและออกแบบระบบ รายละเอียดฮาร์ดแวร์และซอฟต์แวร์อาจมีการปรับเปลี่ยนตามผลการทดสอบจริง

## License

ยังไม่ได้กำหนด License
