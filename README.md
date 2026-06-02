# EdgeCore_V1

**A reusable STM32H743 embedded AI development platform with onboard TinyML wake word detection.**

![Board Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![MCU](https://img.shields.io/badge/MCU-STM32H743ZIT6-blue)
![Framework](https://img.shields.io/badge/ML-TFLite%20Micro%20%2F%20STM32Cube.AI-green)

---

## Overview

EdgeCore_V1 is a custom-designed STM32H743-based development board built for Edge AI and Physical AI applications. The board is designed to be a reusable platform — the first project deployed on it is an always-on wake word detector using a MEMS microphone and TinyML inference, but the platform exposes all major peripherals for future projects.

### Key specs

| Feature | Detail |
|---|---|
| MCU | STM32H743ZIT6 — ARM Cortex-M7 @ 480MHz |
| Flash | 2MB internal + 16MB external SPI |
| RAM | 1MB SRAM |
| ML Framework | TFLite Micro / STM32Cube.AI |
| Connectivity | USB, I²C, SPI, UART, SAI, CAN header |
| Sensors | MEMS microphone (ICS-43434), IMU (MPU-6050) |
| Storage | MicroSD slot |
| GPIO | 60+ pins broken out to headers |
| Power | USB Micro-B, 3.3V regulated |
| Programming | CP2102 USB-UART + SWD debug header |

---

## Project 1 — Wake Word Detector

The first application deployed on EdgeCore_V1 is an always-on keyword spotter targeting Edge AI internship demonstrations.

### Architecture

```
ICS-43434 MEMS Mic
        ↓ I²S (SAI1)
STM32H743 — DMA audio capture → ring buffer
        ↓
MFCC feature extraction (40 coefficients, 25ms window)
        ↓
DS-CNN model inference (STM32Cube.AI generated C)
        ↓
Confidence threshold + debounce
        ↓
GPIO trigger output
```

### ML Pipeline

| Stage | Tool |
|---|---|
| Dataset | Google Speech Commands (~105k samples) |
| Feature extraction | MFCC — 40 coefficients, 25ms window, 10ms hop |
| Model architecture | DS-CNN (depthwise separable CNN) |
| Training | TensorFlow / Keras |
| Optimization | INT8 post-training quantization |
| Deployment | STM32Cube.AI → optimized C code |

### Target Benchmarks

| Metric | Target |
|---|---|
| Inference latency | <10ms |
| Always-on current | <500μA |
| Model accuracy | >90% |
| RAM footprint | <100KB |
| False positive rate | <1 per hour |

---

## Hardware

### Block Diagram

```
USB Micro-B
    ↓
AMS1117-3.3 (5V → 3.3V)
    ↓
+3.3V rail → STM32H743ZIT6
                ├── SAI1 → ICS-43434 MEMS Mic
                ├── I²C1 → MPU-6050 IMU
                ├── SPI1 → W25Q128 16MB Flash
                ├── SPI1 → MicroSD slot
                ├── UART1 → CP2102 USB-UART
                ├── SWD → Debug header
                └── GPIO → Breakout headers (60+ pins)
```

### Pinout

| Interface | STM32 Pins | Connector |
|---|---|---|
| SAI1 (Mic) | PE4, PE5, PE6 | ICS-43434 |
| I²C1 (IMU) | PB6, PB7 | MPU-6050 |
| SPI1 (Flash) | PA4, PA5, PA6, PA7 | W25Q128 |
| SPI1 (SD) | PA5, PA6, PA7, PC4 | MicroSD |
| UART1 (USB) | PA9, PA10 | CP2102 |
| SWD (Debug) | PA13, PA14 | J1 header |
| GPIO | PB0-PB15, PC0-PC13, PE0-PE15, PF0-PF15 | J4-J8 headers |

---

## Getting Started

### Requirements

- STM32CubeIDE
- STM32Cube.AI plugin
- TensorFlow 2.x
- Python 3.8+
- ST-Link V2 debugger (or use onboard CP2102)

### Setup

```bash
git clone https://github.com/yourusername/EdgeCore_V1
cd EdgeCore_V1
pip install -r requirements.txt
```

### Train the model

```bash
cd ml/
python train.py --dataset google_speech_commands --model ds_cnn --epochs 20
python quantize.py --model output/ds_cnn.h5 --output output/ds_cnn_int8.tflite
```

### Deploy

1. Open STM32CubeIDE
2. Import `firmware/EdgeCore_V1.ioc`
3. Run STM32Cube.AI → import `ds_cnn_int8.tflite`
4. Build and flash

---

## Repository Structure

```
EdgeCore_V1/
├── hardware/
│   ├── EdgeCore_V1.kicad_pro
│   ├── EdgeCore_V1.kicad_sch
│   ├── EdgeCore_V1.kicad_pcb
│   └── gerbers/
├── firmware/
│   ├── Core/
│   ├── Middlewares/
│   └── EdgeCore_V1.ioc
├── ml/
│   ├── train.py
│   ├── quantize.py
│   └── models/
├── docs/
│   └── schematic.pdf
└── README.md
```

---

## Roadmap

- [x] Schematic design
- [ ] PCB layout
- [ ] PCB fabrication (JLCPCB)
- [ ] Board bring-up
- [ ] Wake word model training
- [ ] STM32Cube.AI deployment
- [ ] Benchmark results
- [ ] Demo video

---

## Future Projects

This board is designed as a reusable platform. Planned future deployments:

| Project | Peripherals used |
|---|---|
| Vibration anomaly detection | MPU-6050, SPI flash |
| Gesture recognition | MPU-6050, GPIO |
| Data logger | MicroSD, UART |
| BLE sensor node | UART header → BT module |
| Motor controller | CAN header, GPIO |

---

## License

MIT License — see LICENSE file.

---

## Author

Built as part of an Edge AI / Physical AI internship portfolio.
