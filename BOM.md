# EdgeCore_V1 — Bill of Materials

**Total estimated cost: ~$35–45 in components + ~$15 PCB fabrication (5 boards at JLCPCB)**

---

## ICs and Active Components

| Ref | Part | Description | Package | Qty | DigiKey / Source | Est. Cost |
|---|---|---|---|---|---|---|
| U1 | STM32H743ZIT6 | ARM Cortex-M7 @ 480MHz, 2MB Flash, 1MB RAM | LQFP-144 | 1 | DigiKey | $16.54 |
| U2 | AMS1117-3.3 | 3.3V LDO Voltage Regulator | SOT-223 | 1 | DigiKey | $0.50 |
| U3 | MPU-6050 | 6-axis IMU (Accel + Gyro), I²C | QFN-24 | 1 | DigiKey | $1.20 |
| U4 | W25Q128JVSIQ | 16MB SPI NOR Flash | SOIC-8 | 1 | DigiKey | $0.80 |
| U5 | CP2102N-A02-GQFN20 | USB to UART Bridge | QFN-20 | 1 | DigiKey | $0.97 |
| MK1 | ICS-43434 | MEMS I²S Microphone, 65dB SNR | LGA-6 | 1 | DigiKey | $1.50 |

---

## Passive Components — Capacitors

| Ref | Value | Description | Package | Qty | Est. Cost |
|---|---|---|---|---|---|
| C1 | 100nF | NRST filter cap | 0603 | 1 | $0.05 |
| C2, C3 | 2.2uF | VCAP internal regulator caps | 0603 | 2 | $0.10 |
| C4–C15 | 100nF | STM32 VDD decoupling caps | 0603 | 12 | $0.60 |
| C16 | 1uF | VDDA decoupling cap | 0603 | 1 | $0.05 |
| C17 | 10uF | AMS1117 input cap | 0603 | 1 | $0.10 |
| C18 | 10uF | AMS1117 output cap | 0603 | 1 | $0.10 |
| C19 | 100nF | ICS-43434 mic decoupling | 0603 | 1 | $0.05 |
| C20 | 100nF | MPU-6050 decoupling | 0603 | 1 | $0.05 |
| C21 | 10uF | MPU-6050 bulk cap | 0603 | 1 | $0.10 |
| C22 | 100nF | W25Q128 flash decoupling | 0603 | 1 | $0.05 |

**Total capacitors: 22**

---

## Passive Components — Resistors

| Ref | Value | Description | Package | Qty | Est. Cost |
|---|---|---|---|---|---|
| R1 | 10k | NRST pull-up resistor | 0603 | 1 | $0.05 |
| R2 | 4.7k | I²C1 SDA pull-up | 0603 | 1 | $0.05 |
| R3 | 4.7k | I²C1 SCL pull-up | 0603 | 1 | $0.05 |
| R4 | 10k | CP2102 RST pull-up | 0603 | 1 | $0.05 |
| R5 | 330 | Power LED current limiting resistor | 0603 | 1 | $0.05 |

**Total resistors: 5**

---

## Connectors and Mechanical

| Ref | Part | Description | Package | Qty | Est. Cost |
|---|---|---|---|---|---|
| J1 | Conn_01x04 | SWD Debug Header (SWDIO, SWDCLK, 3V3, GND) | 2.54mm THT | 1 | $0.30 |
| J2 | USB Micro-B | USB Power + Programming Port | Horizontal THT | 1 | $0.80 |
| J3 | MicroSD slot | MicroSD Card Slot | SMD | 1 | $0.80 |
| J4 | Conn_01x16 | GPIO Header — Port B (PB0-PB15) | 2.54mm THT | 1 | $0.40 |
| J5 | Conn_01x16 | GPIO Header — Port C (PC0-PC13) | 2.54mm THT | 1 | $0.40 |
| J6 | Conn_01x16 | GPIO Header — Port E (PE0-PE15) | 2.54mm THT | 1 | $0.40 |
| J7 | Conn_01x16 | GPIO Header — Port F (PF0-PF13) | 2.54mm THT | 1 | $0.40 |
| J8 | Conn_01x04 | GPIO Overflow Header (PF14, PF15, 3V3, GND) | 2.54mm THT | 1 | $0.30 |

---

## Discrete Components

| Ref | Part | Description | Package | Qty | Est. Cost |
|---|---|---|---|---|---|
| D1 | LED | Power indicator LED (green recommended) | 0603 | 1 | $0.10 |
| SW1 | SW_Push | Tactile reset button, 6mm | THT | 1 | $0.20 |

---

## Cost Summary

| Category | Qty | Est. Cost |
|---|---|---|
| ICs and active components | 6 | ~$21.50 |
| Capacitors | 22 | ~$1.25 |
| Resistors | 5 | ~$0.25 |
| Connectors | 8 | ~$3.60 |
| Discrete components | 2 | ~$0.30 |
| **Component total** | | **~$27** |
| PCB fabrication (JLCPCB, 5 boards) | | ~$15 |
| JLCPCB SMT assembly (ICs only) | | ~$20–30 |
| **Total (1 board assembled)** | | **~$35–45** |

---

## JLCPCB Assembly Notes

The following components should be assembled by JLCPCB SMT service (hard to hand solder):

| Ref | Part | Reason |
|---|---|---|
| U1 | STM32H743ZIT6 | LQFP-144, 0.5mm pitch |
| U3 | MPU-6050 | QFN-24 package |
| U5 | CP2102N | QFN-20 package |
| MK1 | ICS-43434 | LGA-6, bottom port |

The following can be hand soldered:

| Ref | Part | Difficulty |
|---|---|---|
| U2 | AMS1117-3.3 | Easy — SOT-223, 3 pins |
| U4 | W25Q128 | Easy — SOIC-8, wide pins |
| All caps/resistors | 0603 | Medium — small but manageable |
| All connectors | THT | Easy — through hole |
| D1, SW1 | THT/SMD | Easy |

---

## Ordering Checklist

- [ ] Order PCB from JLCPCB (upload Gerbers)
- [ ] Order STM32H743ZIT6 from DigiKey
- [ ] Order ICS-43434 from DigiKey
- [ ] Order MPU-6050 from DigiKey
- [ ] Order W25Q128JVSIQ from DigiKey
- [ ] Order CP2102N from DigiKey
- [ ] Order AMS1117-3.3 from DigiKey or local
- [ ] Order passives (caps, resistors) — bulk order 0603 kit
- [ ] Order connectors — USB Micro-B, MicroSD, pin headers
- [ ] Order LED and tactile switch
