# EE463 Hardware Project — Synchronous Buck Converter

**Team:** Buck to the Future (Talha Sakin, İnciay İlhan, Efe Mert Oral)  
**Course:** EE463 — 2026–2027 Fall

A 4-layer, digitally controlled synchronous buck converter stepping **20–48 V** down to **12 V / 5 A (60 W)**, with headroom for **7.5 A (90 W)** overload testing.

![3D PCB Render](docs/pcb_3d_iso.png)

## Specs

- **Input:** 20–48 V DC
- **Output:** 12 V DC, 5 A nominal (60 W) / 7.5 A overload (90 W)
- **Board:** 4-layer FR-4, 106.5 × 95.5 mm, 1 oz copper (`F.Cu` power/signal, `In1.Cu` & `In2.Cu` ground planes, `B.Cu` routing)
- **MCU:** Raspberry Pi Pico (`RP2040`)

## Hardware Blocks

- **Input Protection:** 5 A slow-blow fuse (`F1`) and a P-channel MOSFET (`IRF5210`, `Q1`) with a 12 V Zener gate clamp for reverse-polarity protection.
- **Power Stage:** High-side / low-side `IRFB4110` MOSFETs (`Q2`, `Q3`) driven by a `UCC27211` half-bridge gate driver (`U3`), a `68 µH / 7.7 A` toroidal inductor (`HCTI-68-7.7`, `L2`), a `100 V / 5 A` Schottky (`SR5100`, `D5`) across `Q3` for dead-time and asynchronous bring-up, and low-ESR electrolytic + MLCC output capacitors.
- **Auxiliary Supplies:** Self-powered from the main input bus (no external bench rail needed) — `LM2576HVT-12` (`U1`, 60 V rated) generates `+12 V` for the gate driver, followed by an `L7805` (`U2`) generating `+5 V` for the Pico.
- **Sensing:**
  - **Voltage (`V_SENSE`):** `56 kΩ / 10 kΩ` divider into Pico `ADC0` (`1.82 V` at `12 V` out).
  - **Inductor Current (`I_SENSE`):** High-side `5 mΩ` shunt (`R11`) in series with `L2`, amplified by a `TSC2011IDT` (`60 V/V`, `0.30 V/A`, powered from Pico `+3V3`) into Pico `ADC1` (`1.50 V` at `5 A`, `2.25 V` at `7.5 A`). Both ADC lines are clamped with `3.3 V` Zeners.
- **Digital Control:** The Pico drives complementary `HI_PWM` and `LO_PWM` signals with dead-time into `U3`. Having direct high-side inductor current measurement enables **cascaded control** — an outer voltage loop regulating `V_OUT` by setting the current reference for a faster inner inductor-current loop (while still supporting basic voltage-mode control during bring-up).

## PCB Top View & Bring-Up

![PCB Top View](docs/pcb_3d_top.png)

All 15 test points (`TP1–TP15`), expected voltages, and the step-by-step power-up sequence are documented in [`Test_Points_Guide.txt`](Test_Points_Guide.txt).

## Repository Layout

```text
├── KiCAD/synchronous_buck/        # Schematic, 4-layer PCB, DRC report, Gerbers/Drills/BOM ZIP
├── PLECS/                         # Closed-loop / ideal synchronous buck simulations
├── LTspiceLast/                   # Parasitic switching & snubber LTspice simulations
├── Report/                        # Pre-design report (PDF / DOCX)
├── Datasheets/                    # Component datasheets
├── docs/                          # 3D PCB renders
├── Component_Options_Annotated.xlsx  # Annotated BOM with supplier links & pricing
└── Test_Points_Guide.txt          # TP1–TP15 reference & bring-up checklist
```
