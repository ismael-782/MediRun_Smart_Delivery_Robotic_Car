KING FAHD UNIVERSITY OF PETROLEUM AND MINERALS

Computer Engineering Department

COE 515 · Introduction to Smart Systems · Section 01

COURSE PROJECT REPORT

MediRun

A Smart Hospital Delivery Car

PID line following · on-board TinyML door recognition · IoT dashboard

<img src="Picturres/System%20Pictures/car_side.jpg" width="141" alt=""><img src="Picturres/System%20Pictures/track_3.jpg" width="333" alt="">

PREPARED BY

| Ismael Arqsosi |
|---|
| Saleh Khaled |

Submitted to: **Dr. Louai Al-Awami**

Term 261 · December 2026

▶ Demo video: [https://youtu.be/HagTkJxsstw](https://youtu.be/HagTkJxsstw)

[<img src="https://img.youtube.com/vi/HagTkJxsstw/maxresdefault.jpg" width="480" alt="MediRun demo video: click to play on YouTube">](https://youtu.be/HagTkJxsstw)

*Click the picture to watch the demo on YouTube.*

<a id="front-abstract"></a>
# Abstract

Nurses in hospital corridors spend a large part of their shift walking to fetch and return small items such as
medicines, samples and supplies. This project presents **MediRun**, a low-cost smart delivery car that carries a box
along a marked corridor and stops by itself at the room the nurse asks for. The car is built on the Freenove 4WD Car Kit
for ESP32. It follows a black floor line with a **PID controller** that runs at 100 Hz and uses three reflective
infrared sensors. Doors are marked by short cross bars on the line. At each door the car stops and turns its camera to
the right and then to the left. An on-board convolutional neural network (**MobileNetV2 0.35**, trained in Edge
Impulse and quantised to int8) then decides whether the door carries the requested symbol: a circle, a square or a
triangle. The nurse chooses the destination with a Sony infrared remote (buttons 1, 2, 3) or from a **Wi-Fi web
dashboard** served by the car itself. The dashboard shows the live state, the sensor readings, the model scores and a
log.

The firmware runs seven **FreeRTOS** tasks spread over the two ESP32 cores. It uses queues, task notifications,
spinlocks, a mutex and two interrupt service routines, so that control, sensing, AI inference and networking run at the
same time without blocking each other. The model reached **97.2 % validation** accuracy and **93.0 % test**
accuracy on 223 images. On the car it needs about 1.5 s per picture, 160 KB RAM and 537 KB flash, and it recognised real
door signs with 90–99 % confidence. In corridor tests the car followed curved lines, found the right door, rejected wrong
doors, paused for obstacles, accepted new destinations while driving and returned to the end of the line on command. The
report covers the ESP32 platform, sensors, actuators, software design, the AI model, an evaluation of the code and every
problem met during development.

**Keywords:** ESP32, FreeRTOS, PID line following, TinyML, Edge Impulse, MobileNetV2, machine vision,
hospital logistics, IoT, embedded systems.

| **97.2 %** validation accuracy | **93.0 %** test accuracy | **100 Hz** PID control loop | **7** FreeRTOS tasks | **~1.5 s** per AI picture | **0** cloud needed |
|---|---|---|---|---|---|

**▶ Demo video (YouTube):** [https://youtu.be/HagTkJxsstw](https://youtu.be/HagTkJxsstw)

Start with 0 · delivery to each sign · wrong door · target change while driving · obstacle stop · POWER return with the 180° turn · live dashboard.

<a id="front-table-of-contents"></a>
# Table of Contents

- [Abstract](#front-abstract)
- [List of Figures](#front-list-of-figures)
- 1 [Introduction](#sec1)
  - 1.1 [Problem and idea](#sec1-1)
  - 1.2 [Objectives](#sec1-2)
  - 1.3 [Requirements](#sec1-3)
    - 1.3.1 [Functional requirements](#sec1-3-1)
    - 1.3.2 [Non-functional requirements](#sec1-3-2)
    - 1.3.3 [Hardware and software requirements](#sec1-3-3)
- 2 [Hardware](#sec2)
  - 2.1 [Freenove 4WD car kit](#sec2-1)
  - 2.2 [ESP32 platform study](#sec2-2)
    - 2.2.1 [Memory units and architecture](#sec2-2-1)
    - 2.2.2 [Interrupts, timers and counters in MediRun](#sec2-2-2)
    - 2.2.3 [ESP32 and ESP32-S3](#sec2-2-3)
  - 2.3 [Sensors](#sec2-3)
    - 2.3.1 [OV2640 camera](#sec2-3-1)
    - 2.3.2 [Line tracker](#sec2-3-2)
    - 2.3.3 [HC-SR04 ultrasonic sensor](#sec2-3-3)
    - 2.3.4 [IR receiver and Sony remote](#sec2-3-4)
  - 2.4 [Actuators and indicators](#sec2-4)
  - 2.5 [Wiring and pin map](#sec2-5)
- 3 [System and Software Design](#sec3)
  - 3.1 [IoT architecture](#sec3-1)
  - 3.2 [Software modules and FreeRTOS tasks](#sec3-2)
  - 3.3 [PID line following](#sec3-3)
  - 3.4 [Flow and state diagrams](#sec3-4)
  - 3.5 [Markers and door check](#sec3-5)
- 4 [AI Model](#sec4)
  - 4.1 [Classes and pipeline](#sec4-1)
  - 4.2 [Dataset](#sec4-2)
  - 4.3 [Training and results](#sec4-3)
  - 4.4 [On the car](#sec4-4)
- 5 [Dashboard and User Manual](#sec5)
  - 5.1 [Web dashboard](#sec5-1)
  - 5.2 [Quick user guide](#sec5-2)
- 6 [Testing](#sec6)
  - 6.1 [Test track](#sec6-1)
  - 6.2 [Test results](#sec6-2)
- 7 [Code Analysis](#sec7)
  - 7.1 [Code size](#sec7-1)
  - 7.2 [RAM and timing](#sec7-2)
  - 7.3 [Energy and sleep](#sec7-3)
- 8 [Problems](#sec8)
  - 8.1 [Solved problems](#sec8-1)
  - 8.2 [Open problems and limits](#sec8-2)
- 9 [Conclusion and Future Work](#sec9)
  - 9.1 [Conclusion](#sec9-1)
  - 9.2 [Future work](#sec9-2)
  - 9.3 [Source code](#sec9-3)
  - 9.4 [References](#sec9-4)

<a id="front-list-of-figures"></a>
# List of Figures

- 1 [The finished MediRun car with its delivery box.](#fig1)
- 2 [The idea: a line with door bars, symbol sheets on the walls, a car with status LEDs and a dashboard.](#fig2)
- 3 [One delivery, step by step.](#fig3)
- 4 [The kit as delivered.](#fig4)
- 5 [Functions of the car shield (image: Freenove documentation).](#fig5)
- 6 [The assembled car, photographed during the project.](#fig6)
- 7 [The ESP32-WROVER development board (images: Freenove documentation).](#fig7)
- 8 [The four sensors (images: Freenove documentation).](#fig8)
- 9 [The tracker on the car, and the line-sensor patterns with what the car does for each one.](#fig9)
- 10 [How the ultrasonic sensor measures distance.](#fig10)
- 11 [The remote and the Sony codes captured from it.](#fig11)
- 12 [Actuators and indicators (images: Freenove documentation).](#fig12)
- 13 [Connection diagram.](#fig13)
- 14 [The pin map printed on the bottom of the shield, which was used to check the table on the left.](#fig14)
- 15 [Layered IoT architecture (dashed = development only).](#fig15)
- 16 [Tasks on the two cores and the objects they share.](#fig16)
- 17 [The PID controller.](#fig17)
- 18 [Flow diagram of the drive task.](#fig18)
- 19 [Car states with LED colours and the events that change them.](#fig19)
- 20 [From data collection to inference on the car.](#fig20)
- 21 [Data collection: the USB capture tool and the dataset in Edge Impulse Studio (223 items, 81/19 split).](#fig21)
- 22 [Example pictures of each class (320×240, car camera).](#fig22)
- 23 [The network configuration and the data explorer in Edge Impulse.](#fig23)
- 24 [Edge Impulse validation and test results.](#fig24)
- 25 [Edge Impulse on-device performance estimate for the ESP32 (EON compiler, RAM optimised).](#fig25)
- 26 [The deployed model on the car: all three signs above the 80 % threshold.](#fig26)
- 27 [The live dashboard (phone or laptop, http://192.168.4.1).](#fig27)
- 28 [Layout of the test track.](#fig28)
- 29 [The real test corridor.](#fig29)

<a id="sec1"></a>
# 1 Introduction

The problem, the idea, the objectives and the requirements of the project.

<a id="sec1-1"></a>
## 1.1 Problem and idea

In a hospital, small deliveries (medicine, samples, supplies) take a large part of a nurse's shift. MediRun is a
small robot that carries a box along a marked corridor and stops by itself at the right room.

| <img src="Picturres/System%20Pictures/car_side.jpg" width="129" alt="">   Side view | <img src="Picturres/System%20Pictures/car_top.jpg" width="129" alt="">   Top view with the delivery box |
|---|---|

<a id="fig1"></a>
*Figure 1. The finished MediRun car with its delivery box.*

| <img src="Picturres/System%20Pictures/track_1.jpg" width="201" alt="">   Door bar + symbol sheet | <img src="Picturres/System%20Pictures/car_back.jpg" width="85" alt="">   LEDs show the status | <img src="Picturres/System%20Pictures/dashboard.png" width="327" alt="">   Live dashboard on a phone/laptop |
|---|---|---|

<a id="fig2"></a>
*Figure 2. The idea: a line with door bars, symbol sheets on the walls, a car with status LEDs and a dashboard.*

- **Corridor:** a black tape line; a short cross bar at every door; a symbol sheet (circle, square or triangle) on the wall.

- **Nurse:** puts the item in the box and presses a number on the remote or the dashboard: **1** = circle,
**2** = square, **3** = triangle. **POWER** sends the car back to the end of the line (home).

- **Car:** follows the line, checks every door with its camera, and stops only at the matching sign.

<img src="Picturres/diagrams_v3/journey.png" width="640" alt="">

<a id="fig3"></a>
*Figure 3. One delivery, step by step.*

**Application in one sentence:** a nurse loads the box, presses the room's number, and the car drives
along the corridor line, recognises the right door with its camera, stops there and signals arrival. It returns home on
one button press.

<a id="sec1-2"></a>
## 1.2 Objectives

1. Build a complete, working delivery application on the Freenove 4WD ESP32 car.

2. Follow a curved line smoothly with a tuned PID controller.

3. Train and deploy an image classifier (Edge Impulse) that runs fully on the ESP32 with no cloud at run time.

4. Design a concurrent, interrupt-driven FreeRTOS firmware with safe sharing of data between tasks.

5. Provide a wireless IoT dashboard for monitoring and control.

6. Evaluate the system: accuracy, timing, memory, energy, and document every problem met.

<a id="sec1-3"></a>
## 1.3 Requirements

<a id="sec1-3-1"></a>
### 1.3.1 Functional requirements

*Table 1. Functional requirements and their status.*

| ID | Requirement | Status |
|---|---|---|
| F1 | At power-on nothing moves; the servo is not moved; LEDs blink white. Only remote button 0 (or web “0”) starts the system. | Met |
| F2 | Buttons 1/2/3 select the target symbol (circle/square/triangle) and start the search. | Met |
| F3 | Follow a curved black line with PID control at a slow, safe speed. | Met |
| F4 | Detect door bars (1 1 1), stop, back up slightly so the sign is in view, and scan right then left with the camera (max. 10 s per side). | Met |
| F5 | Classify the door sign on the car; target score ≥ 80 % = found (green + melody); otherwise red + buzz and continue. | Met |
| F6 | At the end of the line (1 0 1 marker or no line), turn 180° in place and continue the search the other way. | Met* |
| F7 | POWER: drive to the end of the line ignoring doors, turn 180° and wait ready. | Met |
| F8 | A new target may be chosen at any time, also while driving or at a door; after a find, the current door is re-checked first. | Met |
| F9 | Stop when an obstacle is closer than 20 cm; resume when the path is clear (> 25 cm for 0.5 s). | Met |
| F10 | Wireless dashboard showing state, target, sensors, model scores, LEDs, last button, free memory and a log, with command buttons. | Met |
| F11 | Visual (LED) and audible (buzzer) feedback for every state. | Met |

\* The 180° turn can slip on very smooth tiles (Section 8.2).

<a id="sec1-3-2"></a>
### 1.3.2 Non-functional requirements

*Table 2. Non-functional requirements.*

| Category | Requirement |
|---|---|
| Real-time | Line control loop period 10 ms; the remote must be read while the model is running; the AI must not block steering. |
| Autonomy | All decisions on the car (no cloud, no PC at run time); the dashboard is optional. No images leave the device. |
| Safety | Slow speed (&lt; about 2 km/h), obstacle stop, no movement before the start button, faulty servo 2 never powered. |
| Reliability | No flash writes while the camera runs (they reset the ESP32); fault-tolerant I2C reads; no blocking in ISRs. |
| Resources | Fit in the ESP32 flash (Huge APP partition, 3 MB) and leave enough heap for Wi-Fi (&gt; 90 KB free measured). |
| Usability | One button per destination; clear LED colours; dashboard works in any phone browser without an app. |
| Maintainability | All tunable values in one “settings” block at the top of the sketch. |

<a id="sec1-3-3"></a>
### 1.3.3 Hardware and software requirements

*Table 3. What is needed to build and run the system.*

| Hardware | Software |
|---|---|
| Freenove 4WD Car Kit for ESP32 (FNK0053) with camera 2 charged 18650 cells Sony IR remote (any SIRC 15-bit TV remote) Black electrical tape (≈ 18 mm) for the line, bars and markers Symbol sheets (A4, thick black outline) USB-C cable (programming only) | Arduino IDE 2.x with the esp32 board package (core 3.x/4.0) Board ESP32 Wrover Module, partition Huge APP (3 MB No OTA), PSRAM enabled Edge Impulse library `Eng-ismael-project-1_inferencing` Freenove WS2812 library CH340 USB driver Any web browser for the dashboard |

*Table 4. Overview of the hardware and software used.*

| Item | Used in this project |
|---|---|
| Platform | Freenove 4WD Car Kit for ESP32 (FNK0053): ESP32-WROVER module on the Freenove ESP32 car shield |
| Sensors | OV2640 camera, 3-channel IR line tracker (via PCF8574), HC-SR04 ultrasonic, 38 kHz IR receiver |
| Actuators | 4 DC gear motors (via PCA9685 + H-bridges), servo 1 (camera pan), 12 WS2812 RGB LEDs, buzzer |
| User input | Sony infrared remote (SIRC protocol) and the Wi-Fi web dashboard |
| Power | 2 × 18650 Li-ion cells (7.4 V nominal) |
| Firmware | Arduino IDE 2, Arduino-ESP32 core 3.x/4.0 (ESP-IDF + FreeRTOS), C++; sketch `Car_Logic` (3 files, 943 lines) |
| Libraries | Edge Impulse inferencing library (exported model), esp32-camera, WiFi + WebServer, Wire (I2C), Freenove WS2812 |
| AI and tools | Edge Impulse Studio (data, training, EON compiler); USB capture tool for data collection; Serial Monitor at 115200 baud |

<a id="sec2"></a>
# 2 Hardware

The kit, the ESP32 platform, every sensor and actuator, and how they are connected.

<a id="sec2-1"></a>
## 2.1 Freenove 4WD car kit

The Freenove 4WD Car Kit for ESP32 (FNK0053) is an educational robot car. Its electronics are on a single car shield
that holds:

- the ESP32 board;

- a PCA9685 PWM driver for the motors and servos;

- a PCF8574 I/O expander for the line tracker;

- the battery holder, the regulators, 12 WS2812 LEDs and a buzzer;

- connectors for the camera, the ultrasonic module and the IR receiver.

Four yellow DC gear motors drive four wheels, and a pan-tilt head carries the camera and the ultrasonic sensor.

| <img src="Picturres/System%20Pictures/kit_box.jpg" width="280" alt="">   Kit box (FNK0053) | <img src="Picturres/System%20Pictures/kit_list.jpg" width="158" alt="">   Kit part list | <img src="Picturres/fn/List00.png" width="110" alt="">   Car shield board |
|---|---|---|

<a id="fig4"></a>
*Figure 4. The kit as delivered.*

<img src="Picturres/fn/Preface09.png" width="523" alt="">

<a id="fig5"></a>
*Figure 5. Functions of the car shield (image: Freenove documentation).*

| <img src="Picturres/System%20Pictures/20261205_000843.jpeg" width="112" alt="">   Motors + tracker | <img src="Picturres/System%20Pictures/20261205_004228.jpeg" width="112" alt="">   Shield | <img src="Picturres/System%20Pictures/20261206_145412.jpeg" width="112" alt="">   ESP32-WROVER | <img src="Picturres/System%20Pictures/20261205_004247.jpeg" width="112" alt="">   Head: sonar + camera |
|---|---|---|---|

| <img src="Picturres/System%20Pictures/20261205_001227.jpeg" width="81" alt="">   Power switch and buzzer | <img src="Picturres/System%20Pictures/20261205_001145.jpeg" width="144" alt="">   Pan servo under the head | <img src="Picturres/System%20Pictures/20261205_004412.jpeg" width="81" alt="">   Back of the sonar head | <img src="Picturres/fn/List09.png" width="112" alt="">   Wheel | <img src="Picturres/fn/List26.png" width="182" alt="">   2 × 18650 cells |
|---|---|---|---|---|

<a id="fig6"></a>
*Figure 6. The assembled car, photographed during the project.*

*Table 5. Kit parts and their use in MediRun.*

| Part | Qty | Use in MediRun |
|---|---|---|
| ESP32-WROVER board + OV2640 camera | 1 | Main controller and vision |
| Car shield: PCA9685 PWM, PCF8574 I/O, 12 × WS2812 LEDs, buzzer, regulators | 1 | Power and I/O for everything |
| Line tracker (3 IR sensors) · HC-SR04 ultrasonic · IR receiver + remote | 1 each | Line/markers · obstacles · commands |
| DC gear motor + wheel | 4 | Drive |
| Servo | 2 | Servo 1 = camera pan · **servo 2 faulty, unplugged** |
| 2 × 18650 Li-ion cells | 2 | ≈ 7.4 V supply |

<a id="sec2-2"></a>
## 2.2 ESP32 platform study

The controller is an ESP32-WROVER module (Espressif ESP32-D0WD chip, Freenove ESP32-WROVER-DEV board). This section
studies the parts of the chip that matter for an embedded smart system and shows where each one is used in MediRun.

| <img src="Picturres/fn/Preface02.png" width="230" alt="">   Freenove ESP32-WROVER-DEV | <img src="Picturres/fn/List18.png" width="273" alt="">   Board with camera connector |
|---|---|

<a id="fig7"></a>
*Figure 7. The ESP32-WROVER development board (images: Freenove documentation).*

*Table 6. ESP32-WROVER units and their use in MediRun.*

| Unit | ESP32-WROVER capability | Use in MediRun |
|---|---|---|
| MCU / cores | 2 × Tensilica Xtensa LX6 32-bit, up to 240 MHz (600 DMIPS), single-precision FPU, MAC unit; 3.0–3.6 V | 240 MHz · core 1 = control, core 0 = Wi-Fi, AI, web |
| Specialised processors | Ultra-low-power (ULP) co-processor in the RTC domain; hardware accelerators for AES, SHA, RSA and a true random-number generator | Not used (no deep sleep, no encryption) |
| Memory | 448 KB ROM, 520 KB SRAM, 16 KB RTC RAM; 4 MB flash; 8 MB PSRAM (4 MB mapped) | Huge APP 3 MB partition; camera + image buffers in PSRAM |
| I/O | 34 GPIO (34–39 input only; strapping pins 0, 2, 5, 12, 15); I2C ×2 (up to 1 MHz), SPI ×4 (2 for flash/PSRAM), UART ×3, I2S ×2 (I2S0 = 8-bit camera DVP with DMA), RMT 8 ch | I2C 400 kHz to PCA9685/PCF8574; camera on I2S0; LEDs on RMT; UART0 115200 baud via CH340 |
| ADC / DAC | 2 × 12-bit SAR ADC (18 ch; ADC2 blocked by Wi-Fi), 2 × 8-bit DAC | Not used (pins taken by camera/LEDs) |
| PWM | LEDC 16 ch (up to 20-bit); MCPWM ×2 | LEDC ch 0 = camera 20 MHz clock; ch 4 = buzzer; motors use external PCA9685 |
| Interrupts | Interrupt matrix, ~70 sources, edge/level on every GPIO | IR (GPIO 0) and echo (GPIO 15) ISRs, in IRAM |
| Timers | 4 × 64-bit general-purpose timers (2 groups, 16-bit prescalers), RTC timer, esp_timer (µs); 2 main + 1 RTC watchdog | FreeRTOS 1 kHz tick; `micros()` for ISR stamps and PID *dt*; task watchdog fed by `vTaskDelay` |
| Counters | 8 × PCNT 16-bit pulse counters | Not needed; software counters (echo, close readings, AI sequence) |
| Radio | Wi-Fi 802.11 b/g/n (2.4 GHz), Bluetooth 4.2 BR/EDR + BLE | Wi-Fi access point “HospitalCar” |
| Others | SD/SDIO host, CAN (TWAI), Ethernet MAC, 10 capacitive touch inputs, Hall sensor | Not used |
| Power modes | Active, modem sleep, light sleep (≈ 0.8 mA), deep sleep (≈ 10–150 µA, wake on GPIO, timer or ULP), hibernation | Always active (Section 7.3) |

<a id="sec2-2-1"></a>
### 2.2.1 Memory units and architecture

The ESP32 has a Harvard-style design with separate instruction and data buses. Internal SRAM is mapped both into the
instruction space (IRAM) and the data space (DRAM). External flash and PSRAM sit on a quad-SPI bus and are reached
through an MMU with a cache, so code and constants run directly from flash (execute-in-place).

*Table 7. ESP32-WROVER memory map and its use in MediRun.*

| Memory | Size | Role in MediRun |
|---|---|---|
| Internal ROM | 448 KB | Boot loader and core functions (parts of Wi-Fi, libc) |
| Internal SRAM | 520 KB (IRAM, DRAM, cache) | `IRAM_ATTR` ISRs, task stacks, heap, Wi-Fi buffers, model tensor arena |
| RTC fast / slow SRAM | 8 KB + 8 KB | Kept in deep sleep; ULP program and data (not used) |
| External flash (SPI) | 4 MB | Firmware + model; partition “Huge APP” gives a 3 MB application |
| External PSRAM (SPI) | 8 MB (4 MB mapped) | Camera frame buffers and the 230 KB RGB working buffer (`ps_malloc`) |
| eFuse | 1 Kbit | MAC address and chip configuration |

<a id="sec2-2-2"></a>
### 2.2.2 Interrupts, timers and counters in MediRun

- **`irIsr`** (GPIO 0, CHANGE): stores each IR mark length with `micros()` in a buffer guarded by the `irMux`
  spinlock; `irTask` decodes the Sony frame after 10 ms without edges.
- **`echoIsr`** (GPIO 15, CHANGE): stores the rising time and the echo width on the falling edge; `sonarTask`
  converts it with *d* = *t* / 58 cm, so the CPU never blocks in `pulseIn()` (up to 25 ms).
- **Software counters:** `echoCount` (valid echoes), `nearCount` (2 close readings to stop) and `AiResult.seq`
  (model results, so only new pictures are used). The PCNT or RMT-RX units could time these pulses with no CPU, but
  the ISR load (a few edges per 60 ms) is negligible.
- **Time base:** every behaviour time (10 ms loop, 125 ms back-up, 10 s look per side, 800 ms bar wait) comes from the
  64-bit `esp_timer` through `millis()`/`micros()`, never from blocking loops.

<a id="sec2-2-3"></a>
### 2.2.3 ESP32 and ESP32-S3

*Table 8. The provided ESP32 compared with the ESP32-S3.*

| Feature | ESP32 (used) | ESP32-S3 |
|---|---|---|
| Cores | 2 × Xtensa LX6, 240 MHz | 2 × Xtensa LX7, 240 MHz, with vector (SIMD) instructions for AI |
| Memory | 520 KB SRAM, 448 KB ROM | 512 KB SRAM, 384 KB ROM, faster octal-SPI PSRAM |
| Radio | Wi-Fi 4 + Bluetooth 4.2 Classic/BLE | Wi-Fi 4 + Bluetooth 5 (LE only) |
| Peripherals | DAC, Hall sensor, Ethernet MAC | USB OTG / USB-serial-JTAG, 14 touch inputs, LCD/camera interface |
| Effect for MediRun | ≈ 1.5 s per picture | About 5–10 × faster inference (Section 8.2) |

<a id="sec2-3"></a>
## 2.3 Sensors

| <img src="Picturres/fn/List17.png" width="164" alt="">   **OV2640 camera** | <img src="Picturres/fn/List14.png" width="72" alt="">   **Line tracker** | <img src="Picturres/fn/List16.png" width="232" alt="">   **HC-SR04** | <img src="Picturres/fn/Chapter06_01.png" width="142" alt="">   **IR receiver** |
|---|---|---|---|

<a id="fig8"></a>
*Figure 8. The four sensors (images: Freenove documentation).*

*Table 9. Sensor summary.*

| Sensor | How it works | Settings in MediRun |
|---|---|---|
| OV2640 camera | 2 MP CMOS, on-chip JPEG, 8-bit parallel output, auto exposure/white balance | QVGA 320×240 JPEG, quality 12, 20 MHz clock, 2 frame buffers in PSRAM (grab latest), mirrored + flipped (mounted upside down) |
| Line tracker | 3 IR LED + phototransistor pairs; black tape reflects little → 1 | Read every 10 ms through PCF8574 (I2C 0x20); a failed read stops the car for that cycle |
| HC-SR04 | 40 kHz burst; echo time ∝ distance (d = t / 58 cm), 2–400 cm | Every 60 ms; stop at &lt; 20 cm on 2 readings; resume at &gt; 25 cm for 500 ms |
| IR receiver | 38 kHz demodulator; Sony SIRC 15-bit frames | Own decoder (ISR timing); button codes in Section 2.3.4 |

<a id="sec2-3-1"></a>
### 2.3.1 OV2640 camera

The OmniVision OV2640 is a 1/4-inch, 2-megapixel CMOS sensor (1600 × 1200 UXGA, 2.2 µm pixels) with an on-chip image
processor and JPEG encoder. It is configured over the SCCB bus (I2C-like) and sends 8-bit parallel data (DVP). Its
typical frame rate is 15 fps at UXGA and 30 fps at SVGA and below, and it has automatic exposure, gain, white balance and
lens correction. Output formats include YUV422, RGB565 and compressed JPEG. Frame rates were measured with the camera
streamed over USB at 2 Mbaud during the camera tests:

*Table 10. Camera frame rates measured over USB.*

| Size | Quality | fps | KB / frame | Broken frames |
|---|---|---|---|---|
| 160×120 | 12 | 47.0 | 2.7 | 0 |
| 240×176 | 12 | 48.3 | 3.9 | 0 |
| **320×240 (used)** | **12** | **32.7** | **6.3** | **2** |
| 320×240 | 15 | 35.3 | 5.0 | 0 |
| 400×296 | 20 | 33.3 | 5.8 | 0 |
| 480×320 | 15 | 28.0 | 7.8 | 0 |

On the car the camera is not the bottleneck: the model needs about 1.5 s per picture, so only a fresh frame is
grabbed per inference.

<a id="sec2-3-2"></a>
### 2.3.2 Line tracker

Each channel is an infrared LED and phototransistor pair with a comparator. Black tape reflects little IR, so the
output reads 1 = black. The three outputs go to a PCF8574 8-bit I2C I/O expander at address 0x20 (bit 0 = left,
bit 1 = middle, bit 2 = right). The drive task reads the byte every 10 ms. A failed I2C read returns −1, and the car
stops for that cycle instead of acting on garbage.

| <img src="Picturres/System%20Pictures/20261205_004506.jpeg" width="112" alt="">   Tracker under the car |
|---|

<img src="Picturres/diagrams_v3/patterns.png" width="640" alt="">

<a id="fig9"></a>
*Figure 9. The tracker on the car, and the line-sensor patterns with what the car does for each one.*

<a id="sec2-3-3"></a>
### 2.3.3 HC-SR04 ultrasonic sensor

The HC-SR04 sends a 40 kHz burst after a 10 µs trigger pulse. It raises ECHO for the round-trip time. The range is
2–400 cm with a resolution of about 3 mm and a beam of about 15°.

| <img src="Picturres/fn/Chapter03_09.png" width="286" alt="">   Principle: 2S = V·t (Freenove) |
|---|

<a id="fig10"></a>
*Figure 10. How the ultrasonic sensor measures distance.*

<a id="sec2-3-4"></a>
### 2.3.4 IR receiver and Sony remote

The receiver demodulates 38 kHz infrared light and pulls its DATA pin LOW during each burst (“mark”). The Sony SIRC
protocol sends a 2.4 ms start mark followed by 12, 15 or 20 bits, LSB first, where a 1.2 ms mark is “1” and a 0.6 ms
mark is “0”. The kit's own IR library did not decode this Sony remote, so a small decoder was written: the ISR records
mark lengths, and `sonyDecode()` finds the start mark and reads the bits with a 900 µs threshold. A repeated
code within 300 ms counts as the same press.

| <img src="Picturres/fn/List19.png" width="183" alt="">   IR remote | <img src="Picturres/System%20Pictures/ir_codes_1.png" width="193" alt="">   Codes of buttons 0–3 and POWER | <img src="Picturres/System%20Pictures/ir_codes_2.png" width="236" alt="">   Codes of buttons 4–9 |
|---|---|---|

<a id="fig11"></a>
*Figure 11. The remote and the Sony codes captured from it.*

*Table 11. Remote buttons, codes and actions.*

| Button | Code (SIRC-15) | Action |
|---|---|---|
| 0 | 0x0320C | Start (leave “waiting for 0”) |
| 1 / 2 / 3 | 0x03200 / 0x03201 / 0x03202 | Target circle / square / triangle |
| POWER | 0x02215 | Go to the end of the line (home) |
| 4 … 9 | 0x03203 … 0x03208 | Recorded for future functions |

<a id="sec2-4"></a>
## 2.4 Actuators and indicators

| <img src="Picturres/fn/List10.png" width="122" alt="">   **DC gear motor** ×4 | <img src="Picturres/fn/Chapter02_00.png" width="159" alt="">   Motor and its symbol | <img src="Picturres/fn/List08.png" width="124" alt="">   **Servo 1** (camera pan) | <img src="Picturres/fn/Chapter02_06.png" width="211" alt="">   Servo wires |
|---|---|---|---|

| <img src="Picturres/fn/Chapter02_41.png" width="101" alt="">   **WS2812 RGB LEDs** ×12 | <img src="Picturres/fn/Chapter02_09.png" width="376" alt="">   **Buzzer** |
|---|---|

<a id="fig12"></a>
*Figure 12. Actuators and indicators (images: Freenove documentation).*

The car has four brushed DC motors with plastic reduction gearboxes (typical rating 3–6 V, about 1:48 gear ratio,
150–250 mA running and up to about 1 A at stall). Each motor is driven by an H-bridge on the shield. The two H-bridge
inputs come from two channels of the PCA9685, a 16-channel, 12-bit I2C PWM controller at address 0x5F. The speed is the
PWM duty (0–4095) on one input while the other is held fully off. Swapping the inputs reverses the motor. Both motors
on a side get the same value, so the car steers like a tank (differential drive).

Servo 1 is a 9 g micro servo (SG90 class): 4.8–6 V, about 1.8 kg·cm torque, about 0.1 s per 60°. Its angle is set by a
50 Hz pulse of 0.5–2.5 ms; with the PCA9685 at 50 Hz this is 102–512 counts out of 4096, so
*counts* = 102 + 410 · *angle* / 180.

*Table 12. Actuators, drivers and settings.*

| Actuator | Driver | Settings in MediRun |
|---|---|---|
| 4 DC motors | PCA9685 (I2C 0x5F, 12-bit, 50 Hz) → H-bridges | 50 Hz (prescaler 121); base speed 1000/4095, −120 per error unit in curves, limits −1800…3000; back-up −1300 for 125 ms; 180° turn ±2000 with a 150 ms kick at 150 % and a 40 ms brake; both sides reversed in software (−1); a side is written only when its value changes |
| Servo 1 | PCA9685 ch 0, pulse 0.5–2.5 ms | 90° forward, 0° right, 180° left; moves 2° every 45 ms; not moved at power-on |
| Servo 2 | PCA9685 ch 1 | **Faulty (heats up when idle) → unplugged, channel always off** |
| 12 LEDs | RMT on GPIO 32 | Brightness 40/255, colour = status (table below) |
| Buzzer | LEDC PWM on GPIO 2 | Tones and melodies from a sound queue |

**Servo 2 is faulty.** During the component tests it got hot even when it was not commanded.
PCA9685 channel 1 is switched fully off in `pcaInit()`, and the servo is never used.

*Table 13. LED colours and sounds for each situation.*

| Situation | LEDs | Sound |
|---|---|---|
| Power on, waiting for 0 | white blink | – |
| Ready | white chase | rising double beep |
| New target | 2 white flashes | short beep |
| Searching / going home | blue | – |
| Found | green 3 s | three-note melody |
| Wrong door | red 1.5 s | low buzz |
| Obstacle | red flashing | double beep every second |

<a id="sec2-5"></a>
## 2.5 Wiring and pin map

All modules plug into the shield, so no hand wiring was needed.

<img src="Picturres/diagrams_v3/wiring.png" width="640" alt="">

<a id="fig13"></a>
*Figure 13. Connection diagram.*

| **Table 14.** Pin map used by the firmware.  Signal | ESP32 pin / bus | Device |
|---|---|---|
| I2C SDA / SCL | GPIO 13 / 14 (400 kHz) | PCA9685 0x5F, PCF8574 0x20 |
| IR receiver · buzzer · LEDs | GPIO 0 · GPIO 2 · GPIO 32 | IR (interrupt) · buzzer (LEDC ch 4) · WS2812 (RMT) |
| Ultrasonic trig / echo | GPIO 12 / 15 (echo interrupt) | HC-SR04 |
| Camera XCLK, PCLK, VSYNC, HREF | 21, 22, 25, 23 | OV2640 |
| Camera SIOD / SIOC · D0–D7 | 26 / 27 · 4, 5, 18, 19, 36, 39, 34, 35 | OV2640 |
| Motors M1–M4 | PCA9685 ch 15/14, 9/8, 12/13, 10/11 | H-bridges |
| Servo 1 / servo 2 | PCA9685 ch 0 / ch 1 (off) | Pan servo / faulty |
| Line sensors L, M, R | PCF8574 P0, P1, P2 | Line tracker |
| UART0 | GPIO 1 / 3, 115200 baud | CH340 USB (COM7) |

<img src="Picturres/System%20Pictures/20261205_004521.jpeg" width="218" alt="">

<a id="fig14"></a>
*Figure 14. The pin map printed on the bottom of the shield, which was used to check the table on the left.*

<a id="sec3"></a>
# 3 System and Software Design

IoT architecture, FreeRTOS tasks, PID control, flow and state diagrams, and the marker and door logic.

<a id="sec3-1"></a>
## 3.1 IoT architecture

<img src="Picturres/diagrams_v3/architecture.png" width="640" alt="">

<a id="fig15"></a>
*Figure 15. Layered IoT architecture (dashed = development only).*

The system has four layers:

- **Perception and actuation layer:** the camera, the line, distance and IR sensors, the motors, the servo, the LEDs and the buzzer.

- **Edge layer:** the ESP32 runs all control and all AI locally. Inference happens on the car, so the robot works
with no network at all, has no cloud latency and sends no images off the device. That matters in a hospital, where
camera images could show patients.

- **Network layer:** commands arrive over two independent links, the infrared remote and Wi-Fi. The car is its own
Wi-Fi access point (SoftAP), so it needs no hospital network or internet.

- **Application layer:** a phone or laptop joins *HospitalCar* and opens the dashboard page served by the car.

**Light data instead of video:** the dashboard polls a 1–3 KB JSON every 500 ms instead of a video
stream, because video froze the ESP32 while the model was running.

*Table 15. Communication links.*

| Link | Protocol / format | Direction | Content |
|---|---|---|---|
| IR remote | 38 kHz carrier, Sony SIRC 15-bit | User → car | 0, 1, 2, 3, POWER |
| Wi-Fi SoftAP | 802.11 b/g/n, SSID HospitalCar, WPA2 password car12345, IP 192.168.4.1, DHCP | Both | Dashboard |
| HTTP GET / | HTML page (stored in flash, web_page.h) | Car → browser | Dashboard UI |
| HTTP GET /status | JSON, polled every 500 ms | Car → browser | State, target, line bits, distance, servo, model on/off, scores, decision, LEDs, last button, free heap, log |
| HTTP GET /cmd?b=… | start, 1, 2, 3, home | Browser → car | Same commands as the remote (same queue) |
| USB serial | UART 115200 baud (CH340) | Both | Upload and the same log lines |
| Edge Impulse | HTTPS (offline workflow) | PC ↔ cloud | Training data, model export (Arduino library) |

<a id="sec3-2"></a>
## 3.2 Software modules and FreeRTOS tasks

The firmware `Car_Logic` has 3 files and 943 lines (`Car_Logic.ino`, `car_types.h`,
`web_page.h`). Work is split into seven tasks on the two cores.

<img src="Picturres/diagrams_v3/tasks.png" width="640" alt="">

<a id="fig16"></a>
*Figure 16. Tasks on the two cores and the objects they share.*

*Table 16. FreeRTOS tasks.*

| Task | Core | Priority | Stack | Runs | Job |
|---|---|---|---|---|---|
| driveTask | 1 | 3 (high) | 6 KB | every 10 ms | State machine, PID, markers, door logic, motors, servo |
| irTask | 1 | 2 | 4 KB | every 5 ms | Decode remote → command queue |
| sonarTask | 1 | 2 | 2 KB | every 60 ms | Distance and obstacle flag |
| ledTask / buzzerTask | 1 | 1 | 3 / 2 KB | 20 ms / on demand | LED animation / sounds |
| aiTask | 0 | 1 | 16 KB | only at doors | Camera → 96×96 → classifier |
| webTask | 0 | 1 | 8 KB | every 5 ms | Dashboard HTTP server |

**Priorities.** Steering must never be late, so `driveTask` has the highest priority. Remote presses and obstacles
come next (priority 2). LEDs and sounds are cosmetic (priority 1). The heavy, unpredictable work (the model, Wi-Fi and
the web server) runs on core 0, so it can never delay the 10 ms control loop on core 1.

*Table 17. Synchronisation mechanisms.*

| Mechanism | Used for |
|---|---|
| Queues | `cmdQueue`: remote and web send commands, only driveTask reads them (non-blocking) · `soundQueue` |
| Task notifications | driveTask wakes aiTask at a door; LED “two flashes” |
| Spinlocks / mutex | `aiMux` (AI result between cores), `logMux`, `irMux` (ISR buffer) · `serialMutex` for printing |
| ISRs in IRAM | Only take timestamps (IR, echo); decoding is done in tasks |
| Sequence numbers | A picture taken before the car stopped is never used for that door |
| Single I2C owner | Only driveTask touches the PCA9685 and PCF8574, so the bus needs no lock |

*Table 18. Firmware modules and their main functions.*

| Module | Main functions | Responsibility |
|---|---|---|
| Settings | `#define` block | Speeds, PID gains, marker and door timing, obstacle limits, servo, IR codes, pins, Wi-Fi |
| Start-up | `setup()` | Mutex and queues, I2C, PCA (motors off), buzzer, camera, PSRAM buffer, model check, Wi-Fi AP, ISRs, tasks |
| Behaviour | `driveTask` | Top-level state machine: wait for 0, ready, run, found |
| Run logic | `runLine` | Line following, marker detection (door, end, lost line) and live commands |
| PID | `lineError`, `pidStep`, `pidReset` | Error map, filtered PID, curve slow-down, motor mix |
| Moves | `backUp`, `spinLook`, `searchNear`, `turn180`, `obstaclePause` | Reusable manoeuvres |
| Door logic | `lookSide`, `doorCheck`, `bestLabel` | Camera scan and the found / not-here decision |
| Motors / servo / line | `pcaInit`, `pcaPwm`, `motors`, `servoSet`, `servoSlow`, `readLine` | PCA9685 and PCF8574 access over I2C |
| Camera + AI | `cameraStart`, `aiTask`, `aiGetData`, `aiGet` | Fresh JPEG → RGB888 → 96×96 → `run_classifier`; result published under a spinlock |
| IR remote | `irIsr`, `sonyDecode`, `irTask` | Edge timing, SIRC decoding, repeat filter, commands into the queue |
| Ultrasonic | `echoIsr`, `sonarTask` | Trigger, echo timing, distance and obstacle counter |
| LEDs / buzzer | `ledTask`, `setLed`, `ledFlashTwice` · `buzzerTask`, `tone2`, `sound` | LED animation every 20 ms; sounds from a queue, so callers never wait |
| Web / logging | `webTask`, `handleStatus`, `handleCmd`, `jsonAdd` · `logf` | HTTP server, JSON in a fixed 3.4 KB buffer; 20-line log ring printed under a mutex |

<a id="sec3-3"></a>
## 3.3 PID line following

<img src="Picturres/diagrams_v3/pid.png" width="640" alt="">

<a id="fig17"></a>
*Figure 17. The PID controller.*

**u = 350·e + 50·I + 20·D**  (I limited to ±1, D low-pass filtered 0.3)  · 
**base = 1000 − 120·|e|**  ·  left = base + u, right = base − u  ·  every 10 ms

*Table 19. PID tuning history on the real track.*

| Try | Values | Result |
|---|---|---|
| 1 | Kp 550, Ki 150, Kd 15, base 1300 | Follows but swings; overshoots door bars |
| 2 | Kp 250 | Too slow, leaves the line in curves |
| 3 | Steering-rate limit + Kd 28 | Worst: more swinging (phase lag) |
| 4 | Smaller errors for 110/011 | Lazy, wide curves |
| **5** | **Kp 350, Ki 50, Kd 20, errors 1/3/5, base 1000** | Smooth; follows steep curves (final) |

<a id="sec3-4"></a>
## 3.4 Flow and state diagrams

<img src="Picturres/diagrams_v3/flowchart.png" width="540" alt="">

<a id="fig18"></a>
*Figure 18. Flow diagram of the drive task.*

<img src="Picturres/diagrams_v3/states.png" width="620" alt="">

<a id="fig19"></a>
*Figure 19. Car states with LED colours and the events that change them.*

<a id="sec3-5"></a>
## 3.5 Markers and door check

*Table 20. Track markers and the car's behaviour.*

| Event | Behaviour |
|---|---|
| Door bar 111 | React on the first reading → stop, back up 125 ms, wait 200 ms, start the door check |
| Door check | Camera right (0°), then left (180°), up to 10 s each, classifying while turning. ≥ 80 % target = **found**. 2 sure pictures of another label with the camera still (800 ms) = **not here** early |
| End 101 | 2 readings and no sharp turn in the last 300 ms → stop and turn 180° |
| Line lost 000 | 80 ms grace, then turn in place to the last side (250 ms) and back (500 ms); no line = end → 180° |
| 180° turn | Stop 200 ms, kick 150 % for 150 ms, spin ±2000 until the middle sensor finds the line again (min 400 ms, max 8 s), 40 ms brake |
| Re-arm | After any marker, 250 ms of normal line before the next one counts; a just-checked bar is ignored (max 800 ms) |

<a id="sec4"></a>
# 4 AI Model

The classes, the dataset, the training in Edge Impulse, the results and the model running on the car.

<a id="sec4-1"></a>
## 4.1 Classes and pipeline

An **image classifier** with four classes: **Circle**, **Square**, **Triangle** (door signs) and
**Nothing** (walls, doors, floor). “Nothing” lets the car reject an empty side instead of forcing a shape.

<img src="Picturres/diagrams_v3/ai_pipeline.png" width="640" alt="">

<a id="fig20"></a>
*Figure 20. From data collection to inference on the car.*

<a id="sec4-2"></a>
## 4.2 Dataset

All pictures were taken with the car's own camera through a USB capture tool, so training data matches what the car sees.

| <img src="Picturres/System%20Pictures/capture_tool.jpg" width="416" alt="">   USB capture tool |
|---|

<img src="Picturres/ei/ei_dataset.jpg" width="640" alt="">

<a id="fig21"></a>
*Figure 21. Data collection: the USB capture tool and the dataset in Edge Impulse Studio (223 items, 81/19 split).*

| Circle | <img src="Picturres/dataset_samples/circle.1796584727045.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/circle.1796600442042.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/circle.1796571078536.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/circle.1796769861077.jpg" width="117" alt=""> |
|---|---|---|---|---|
| Square | <img src="Picturres/dataset_samples/square.1796770335718.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/square.1796770464197.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/square.1796770268631.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/square.1796770258810.jpg" width="117" alt=""> |
| Triangle | <img src="Picturres/dataset_samples/triangle.1796770849372.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/triangle.1796770844662.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/triangle.1796770993673.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/triangle.1796771046894.jpg" width="117" alt=""> |
| Nothing | <img src="Picturres/dataset_samples/nothing.1796771517871.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/nothing.1796771324718.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/nothing.1796771468782.jpg" width="117" alt=""> | <img src="Picturres/dataset_samples/nothing.1796774629900.jpg" width="117" alt=""> |

<a id="fig22"></a>
*Figure 22. Example pictures of each class (320×240, car camera).*

*Table 21. Dataset statistics.*

| Class | Circle | Square | Triangle | Nothing | Total |
|---|---|---|---|---|---|
| Collected | 50 | 48 | 48 | 77 | **223** |
| Training | 40 | 39 | 38 | 62 | **179 (81 %)** |
| Test | 10 | 9 | 10 | 15 | **44 (19 %)** |

<a id="sec4-3"></a>
## 4.3 Training and results

*Table 22. Impulse design and training settings.*

| Stage | Setting |
|---|---|
| Input / processing | 96×96, fit shortest axis, grayscale (9,216 features) |
| Network | Transfer learning **MobileNetV2 0.35**, dense 16, dropout 0.1 |
| Training | 30 cycles, learning rate 0.0005, 20 % validation, batch 32 |
| Deployment | int8 quantised, EON compiler (RAM optimised), Arduino library |

| <img src="Picturres/ei/ei_mnv2.png" width="295" alt="">   Neural network architecture | <img src="Picturres/ei/ei_v2_explorer.png" width="288" alt="">   Data explorer: the classes form separate clusters |
|---|---|

<a id="fig23"></a>
*Figure 23. The network configuration and the data explorer in Edge Impulse.*

| **97.2 %** validation accuracy | **93.0 %** test accuracy | **0.97** validation F1 | **0.99** test ROC AUC |
|---|---|---|---|

*Table 23. Confusion matrix on the unseen test set.*

| Actual ↓ / predicted → | Circle | Nothing | Square | Triangle | Uncertain |
|---|---|---|---|---|---|
| Circle | 88.9 % | 11.1 % | 0 | 0 | 0 |
| Nothing | 0 | 86.7 % | 0 | 6.7 % | 6.7 % |
| Square | 0 | 0 | 100 % | 0 | 0 |
| Triangle | 0 | 0 | 0 | 100 % | 0 |

| <img src="Picturres/ei/ei_v2_val.png" width="178" alt="">   Validation (97.2 %) | <img src="Picturres/ei/ei_test.png" width="184" alt="">   Test (93.0 %) |
|---|---|

| <img src="Picturres/ei/ei_test_explorer.png" width="293" alt="">   Test feature explorer (green = correct, red = incorrect) |
|---|

<a id="fig24"></a>
*Figure 24. Edge Impulse validation and test results.*

**Discussion.** The square and triangle classes are almost perfect. The errors are between Circle and
Nothing: a circle seen at a steep angle or partly outside the frame looks like background. The car therefore requires
80 % for a find and needs two sure pictures before it says “not here”. The camera also keeps classifying while it turns,
so it gets several views of each sign.

<a id="sec4-4"></a>
## 4.4 On the car

| **~1.3–1.5 s** per picture | **160 KB** peak RAM | **537 KB** flash | **80 %** confirm threshold |
|---|---|---|---|

<img src="Picturres/ei/ei_ondevice.png" width="460" alt="">

<a id="fig25"></a>
*Figure 25. Edge Impulse on-device performance estimate for the ESP32 (EON compiler, RAM optimised).*

| <img src="Picturres/System%20Pictures/test_circle.jpg" width="203" alt="">   Circle 99 % | <img src="Picturres/System%20Pictures/test_square.jpg" width="212" alt="">   Square 90 % | <img src="Picturres/System%20Pictures/test_triangle.jpg" width="201" alt="">   Triangle 93 % |
|---|---|---|

<a id="fig26"></a>
*Figure 26. The deployed model on the car: all three signs above the 80 % threshold.*

`aiTask` converts the JPEG frame to RGB in a PSRAM buffer, resizes it in place to 96×96 (same “fit
shortest axis” as training) and calls `run_classifier()`. At start-up the firmware checks the model labels
(the label is `"Circle "` with a trailing space, so spaces are stripped).

<a id="sec5"></a>
# 5 Dashboard and User Manual

The Wi-Fi dashboard served by the car, and how to use and maintain the system.

<a id="sec5-1"></a>
## 5.1 Web dashboard

<img src="Picturres/System%20Pictures/dashboard.png" width="600" alt="">

<a id="fig27"></a>
*Figure 27. The live dashboard (phone or laptop, http://192.168.4.1).*

*Table 24. Dashboard fields.*

| Field | Meaning |
|---|---|
| State | waiting for 0, ready, searching, door, found, wrong, going to the end, obstacle, turning 180 |
| Target | circle / square / triangle / – |
| Line L M R | The three sensor bits (e.g. 0 1 0) |
| Distance | Ultrasonic distance in cm, or “clear” |
| Servo angle | Camera direction (90 = forward, 0 = right, 180 = left) |
| Model | on/off, scores of the 4 classes as bars, model time in ms, last decision (found / wrong / nothing) |
| Direction | “as started” or “turned back” (after a 180° turn) |
| Last button | Remote or web button with its IR code, e.g. POWER (0x02215) |
| LEDs | Current LED mode |
| Free RAM | Free heap (97–124 KB measured during operation) |
| Log | The last 20 log lines, e.g. “right: Nothing 98 %, triangle 1 %” |
| Buttons | 0 Start, 1 Circle, 2 Square, 3 Triangle, POWER: same effect as the remote |

<a id="sec5-2"></a>
## 5.2 Quick user guide

*Table 25. Using the car step by step.*

| # | Do | The car shows |
|---|---|---|
| 1 | Lay black tape, a cross bar at every door, symbol sheet at camera height (10–20 cm) | – |
| 2 | Switch on, put the car on the line | white blink, nothing moves |
| 3 | Press **0** | white chase + rising beep = ready |
| 4 | Press **1** circle · **2** square · **3** triangle | blue, drives and checks doors |
| 5 | Wait | green + melody = arrived · red + buzz = wrong door |
| 6 | Press a new number, or **POWER** to call it home | goes on / returns to the end, turns 180° |

**Dashboard:** join Wi-Fi **HospitalCar** (password **car12345**) and open **http://192.168.4.1**.

**Upload:** Arduino IDE, board ESP32 Wrover Module, partition Huge APP, close the Serial Monitor first.

*Table 26. Troubleshooting.*

| Problem | Fix |
|---|---|
| Car does not start, log “model NOT READY” | Install the exported Edge Impulse library ZIP |
| Remote does nothing | Press 0 first; aim at the receiver |
| Sign not recognised | Sheet at camera height, better light, thicker outline |
| Dashboard does not load | Stay on HospitalCar; turn off “switch to mobile data” |
| Car swings left/right a lot | Lower `KP` slightly (e.g. 330); charge the batteries |
| Car drifts on straight lines | Lower the stronger side with `TRIM_LEFT_PCT` / `TRIM_RIGHT_PCT` |
| Circles instead of turning in place | Raise `TURN_LEFT` / `TURN_RIGHT` for the side that stands still; use a less slippery floor |
| Upload hangs at “Connecting…” / “COM7 access denied” | Hold the BOOT button; close the Serial Monitor before uploading |

> ⚠️ **Safety.** Keep about 30 cm free at each end of the line for the 180° turn. If something is closer than 20 cm,
> the car stops with flashing red LEDs and continues by itself 0.5 s after the path is clear. To stop it completely,
> switch off the power. Do not lift the car while it drives: with the sensors in the air it reads “no line” and starts
> searching.

<a id="sec6"></a>
# 6 Testing

The test corridor and the results of the functional tests (demo video link on the abstract page).

<a id="sec6-1"></a>
## 6.1 Test track

A real home corridor with light tiles and white doors, similar to a hospital corridor: curved line, three door bars and two ends.

<img src="Picturres/diagrams_v3/track.png" width="560" alt="">

<a id="fig28"></a>
*Figure 28. Layout of the test track.*

| <img src="Picturres/System%20Pictures/track_1.jpg" width="239" alt="">   Door bar and sheets | <img src="Picturres/System%20Pictures/track_2.jpg" width="134" alt="">   Curved line | <img src="Picturres/System%20Pictures/track_3.jpg" width="239" alt="">   Doors on both sides |
|---|---|---|

<a id="fig29"></a>
*Figure 29. The real test corridor.*

<a id="sec6-2"></a>
## 6.2 Test results

*Table 27. Functional test results.*

| # | Test | Observed | Result |
|---|---|---|---|
| 1 | Buttons before 0 | White blink, nothing moves | Pass |
| 2 | Target 3, door 1 has a square | Looks right/left, red + buzz, drives on | Pass |
| 3 | Door 2 has the triangle | Found during the first turn, green + melody | Pass |
| 4 | Press 1 while at a found door | Re-checks this door, then finds the circle | Pass |
| 5 | Change target while driving | 2 flashes + beep, new target at the next door | Pass |
| 6 | POWER while searching | Ignores doors, drives to the end, turns 180°, ready | Pass |
| 7 | End of line while searching | Turns 180°, searches the other way | Pass* |
| 8 | Hand in front of the car | Stops &lt; 20 cm, red flash, resumes when clear | Pass |
| 9 | Steep curves | Slows down, no false end | Pass |
| 10 | Dashboard during a full run | Updates every 0.5 s, buttons work, free heap 97–124 KB | Pass |

\* The 180° turn sometimes slips on smooth tiles.

`door: looking for the triangle` → `right: Nothing 98%` → `left: Triangle 93%` → `**FOUND the triangle**`

A typical door check in the dashboard log.

<a id="sec7"></a>
# 7 Code Analysis

Code size, memory use, timing, energy and power management.

<a id="sec7-1"></a>
## 7.1 Code size

*Table 28. Code and program size.*

| Item | Value |
|---|---|
| Source code | 3 files, 943 lines, 43.4 KB |
| Program storage (flash), from the compiler | Sketch uses 1,709,622 bytes (54 %) of 3,145,728 |
| Global variables (RAM), from the compiler | Global variables use 82,364 bytes (25 %) of 327,680 |
| Neural network (part of the flash) | ≈ 537 KB; the rest is mainly Wi-Fi, TCP/IP, web server and camera driver |
| Dashboard page | ≈ 2.5 KB, kept in flash |

<a id="sec7-2"></a>
## 7.2 RAM and timing

*Table 29. RAM use.*

| RAM user | Size | Where |
|---|---|---|
| 7 task stacks | 41 KB | internal SRAM |
| Model tensor arena (peak) | ≈ 160 KB | heap, only while classifying |
| Image buffer + 2 camera buffers | 230 KB + 2 JPEG | PSRAM |
| JSON buffer, log ring | 3.4 KB + 1.6 KB | static |
| **Free heap while running** | **97–124 KB** | measured on the dashboard |

*Table 30. Timing.*

| Activity | Timing |
|---|---|
| Control loop (read + PID + motors) | 10 ms (100 Hz) |
| AI inference (core 0, only at doors) | ≈ 1.3–1.5 s |
| Ultrasonic · IR decode · dashboard | 60 ms · ≤ 15 ms · 500 ms |

**Optimisations:** big buffers in PSRAM and in-place resize; int8 + EON model (≈ 4× smaller than
float); JSON built in a fixed buffer (no heap fragmentation); all tasks block instead of busy-waiting.

<a id="sec7-3"></a>
## 7.3 Energy and sleep

*Table 31. Estimated current consumption.*

| Consumer (estimate, not measured) | Current |
|---|---|
| ESP32 240 MHz + Wi-Fi AP | 120–180 mA (peaks > 300 mA) |
| Camera · PSRAM/flash | 40–60 mA · 10–20 mA |
| 4 motors (slow) | 4 × 120–200 mA |
| Servo moving · LEDs (40/255) · other sensors | 100–250 mA · 10–110 mA · 30–40 mA |
| **Total** | **≈ 0.3–0.4 A ready, ≈ 0.8–1.2 A driving → about 2–3 h on 2 × 18650** |

**No sleep mode is used, by design:** the car must answer the remote and the dashboard at any time, and an access
point cannot sleep. Energy is saved instead: the AI task sleeps until a door, tasks block, motors and servo are off
while waiting, LEDs are dimmed. Future option: deep sleep with wake-up on the IR pin (GPIO 0).

*Table 32. ESP32 power modes and why MediRun stays active.*

| Mode | What stays on (typical current) | Why it is not used in MediRun |
|---|---|---|
| Modem sleep | CPU on, radio off between beacons | A Wi-Fi access point must send beacons, so its radio cannot sleep |
| Light sleep | CPU paused, RAM kept (≈ 0.8 mA) | The 10 ms control loop and the remote must run all the time |
| Deep sleep | RTC + ULP only (≈ 10–150 µA); wake on GPIO, timer or ULP | Drops Wi-Fi and restarts the camera and model (several seconds) |

*Sleep schedule: none during operation. The proposed schedule is deep sleep after a long idle time in “ready”, with
ext0 wake-up on GPIO 0 so any remote button wakes the car. The currents above are estimates from datasheets; an INA219
current sensor would allow a real measurement.*

<a id="sec8"></a>
# 8 Problems

Problems met during development and how they were solved, and the limits that remain.

<a id="sec8-1"></a>
## 8.1 Solved problems

*Table 33. Problems that were solved.*

| # | Problem | Cause → solution |
|---|---|---|
| 1 | Wi-Fi camera stream froze / page never loaded | Streaming + model + Wi-Fi on one ESP32 → data collected over USB; dashboard sends only JSON |
| 2 | Motors backwards, servo left/right swapped | Wiring differs from the Freenove map → direction −1 in software; larger angle = left |
| 3 | Remote not read, button 0 wrong | Sony SIRC, not NEC → own decoder; real code of 0 is 0x0320C |
| 4 | “model NOT READY” | Label `"Circle "` has a trailing space → strip spaces |
| 5 | ESP32 reset when saving the servo position | Flash write while the camera uses PSRAM → never write flash at run time |
| 6 | Car swung on the line | High Kp, raw D → tuning, filtered D, curve slow-down |
| 7 | Stopped past the bar / sign outside the picture | React on the first 111 reading and back up 125 ms |
| 8 | Second door bar ignored | Bar flag held too long → released after crossing or 800 ms |
| 9 | Reversed after an obstacle | Lost-line timer ran during the pause → reset timers and PID |
| 10 | False “end of line” in curves | 80 ms grace, look-around before deciding; 101 needs 300 ms without a sharp turn |
| 11 | 180° turn drove in a circle | One side slipped → stop first, power kick, brake, stop on the line |
| 12 | Upload: “COM7 access denied” | Serial Monitor kept the port → close it before uploading |

<a id="sec8-2"></a>
## 8.2 Open problems and limits

**Faulty servo 2 (tilt).** It heats up even when not commanded (damaged inside). It is unplugged
and its channel is always off, so the camera cannot tilt: signs must hang at camera height.

*Table 34. Remaining limits and possible fixes.*

| Limit | Effect and possible fix |
|---|---|
| 180° turn on smooth tiles | May turn around one wheel; still finds the line. Better tyres or a gyroscope. |
| Small wiggle on straight lines | Only 3 on/off sensors (5 error levels). Analogue sensor array. |
| Slow inference (~1.5 s) | A door check takes 2–20 s. ESP32-S3 would be 5–10× faster. |
| Circle vs Nothing | 87–89 % on test. More pictures at angles and in low light. |
| No position memory | Always searches. Count bars or add RFID tags. |

<a id="sec9"></a>
# 9 Conclusion and Future Work

What was achieved, what comes next, the source code and the references.

<a id="sec9-1"></a>
## 9.1 Conclusion

MediRun shows that a complete smart system can be built from a low-cost kit. A tuned PID line follower and an
on-board TinyML model find the right door; an IR remote and a self-hosted dashboard control it; and it stops safely for
obstacles. A two-core FreeRTOS design keeps the 10 ms control loop on time while the model and the web server run on
the other core. The model reached 97.2 % validation and 93.0 % test accuracy and recognised real signs with 90–99 %
confidence. The remaining limits are understood and have clear fixes.

| **10 / 10** functional tests passed | **12** problems solved | **97–124 KB** free RAM in use | **943** lines of code |
|---|---|---|---|

<a id="sec9-2"></a>
## 9.2 Future work

- Gyroscope for exact 180° turns; analogue line sensors for smoother PID.

- ESP32-S3 for faster inference; object detection (FOMO) to locate the sign.

- Count door bars to drive straight to a room; more symbols or QR codes; a locked box opened by a nurse PIN/RFID.

- Hospital network connection (MQTT) to manage several cars; battery level on the dashboard; deep sleep when idle.

<a id="sec9-3"></a>
## 9.3 Source code

Folder `Car_Logic` (`Car_Logic.ino`, `car_types.h`, `web_page.h`). Needs the
Edge Impulse library `ei-eng-ismael-project-1-arduino-1.0.2` and the Freenove WS2812 library.

<a id="sec9-4"></a>
## 9.4 References

1. Freenove, “4WD Car Kit for ESP32 (FNK0053) Tutorial,” docs.freenove.com; component images are from this documentation.

2. Espressif Systems, *ESP32 Series Datasheet*, *ESP32 Technical Reference Manual*, *ESP32-WROVER-E Datasheet*.

3. OmniVision, *OV2640 Datasheet*; NXP, *PCA9685* and *PCF8574* datasheets.

4. Edge Impulse documentation: image classification, transfer learning, EON compiler, Arduino deployment.

5. M. Sandler et al., “MobileNetV2: Inverted Residuals and Linear Bottlenecks,” CVPR 2018.

6. Real Time Engineers Ltd., *Mastering the FreeRTOS Real Time Kernel*.

7. K. J. Åström and R. M. Murray, *Feedback Systems*, Princeton University Press (PID control).

8. SB-Projects, “Sony SIRC infrared protocol.”

9. COE 515 Course Project Description, KFUPM, Term 261.
