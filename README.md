# NE555 Body-Resistance Touch Synth (DIY STEM Toy Under ₹100)

Turn your **own body** into a musical variable resistor! This beginner-friendly engineering project recreates a **₹500+ Blix Queaky-style STEM touch toy** for **under ₹100** using a single **NE555 timer IC** wired in **Astable Oscillator mode**.

When two fingers bridge the open jumper wires (`R₂`), your skin resistance changes continuously with touch pressure and finger distance — shifting the NE555 output frequency in real time so a **12V buzzer** plays different pitches and synth-like tones!

---

## 🎥 Watch the Full Tutorial & Follow

- **Full Tutorial Video:** [Watch on Pandu's Tech Lab (YouTube)](https://www.youtube.com/@PandusTechLab) *(replace with exact NE555 video URL after upload!)*
- **YouTube Channel:** [Pandu's Tech Lab](https://www.youtube.com/@PandusTechLab)
- **Instagram:** [@pandutechlab](https://instagram.com/pandutechlab)
- **GitHub:** [PanduTechLab](https://github.com/PanduTechLab)

---

## 🔌 Circuit Diagrams

### Landscape Schematic (16:9)
![NE555 Body-Resistance Touch Synth Circuit Diagram (16:9)](./ne555_circuit_16x9.png)

### Vertical / Mobile Schematic (9:16)
> Handy for saving on your phone while wiring on a breadboard: [ne555_circuit_9x16.png](./ne555_circuit_9x16.png)

---

## 🧰 Components List

| Qty | Component | Value / Spec | Role in Circuit |
|---|---|---|---|
| 1 | **NE555 Timer IC** | 8-pin DIP | Core astable square-wave oscillator |
| 1 | **Mini Breadboard** | Solderless | Quick prototyping |
| 1 | **Resistor `R₁`** | `10 kΩ` (¼ W) | Fixed charging resistor (`+9V` → Pin 7) |
| 2 | **Jumper Wires (Touch Probes)** | Male-to-male / bare tips | Open terminals for **Human Body `R₂`** |
| 1 | **Ceramic Capacitor `C₁`** | `1 nF` (code `102`) | Timing capacitor (`Pin 6/2` → `GND`) |
| 1 | **Ceramic Capacitor `C₂`** | `10 nF` | Control-voltage noise filter (`Pin 5` → `GND`) |
| 1 | **Buzzer** | `12V` (passive/active*) | Audio sound output (`Pin 3` → `GND`) |
| 1 | **Battery + Clip** | `9V` (`HW Hi-Watt` or similar) | `VCC` power supply |

*Optional (for learning/slow-motion frequency demo only):*
- `1 × 47 kΩ Potentiometer` (replaces Human Body `R₂`)
- `1 × 100 µF Electrolytic Capacitor` (temporarily replaces `C₁ = 1 nF` so pulses drop slow enough to hear individually)

> **Build Cost:** `< ₹100` (vs `₹477 – ₹3,498` for commercial STEM touch toys online).

---

## 📌 NE555 Pinout & Wiring Table

| Pin | Name | Connects To |
|---|---|---|
| **1** | `GND` | Battery Negative (`0V`) |
| **2** | `TRIG` | Tied directly to **Pin 6 (`THRES`)** |
| **3** | `OUT` | Buzzer `+` *(Buzzer `−` → `GND`)* |
| **4** | `RESET` | `+9V` Rail (`VCC`) |
| **5** | `CTRL` | `C₂ = 10 nF` → `GND` |
| **6** | `THRES` | Tied to **Pin 2**, Touch Probe B, and `C₁ = 1 nF` → `GND` |
| **7** | `DISCH` | Junction of `R₁ = 10 kΩ` (from `+9V`) and Touch Probe A |
| **8** | `VCC` | Battery Positive (`+9V`) |

---

## ⚙️ How It Works (Engineering Concept)

This project is built around the classic **NE555 Astable Multivibrator** — a continuous **square-wave oscillator** whose output switches repeatedly between `HIGH` (`~9V`) and `LOW` (`0V`).

### 1. Why Does Your Body Change the Sound?
Normally, an astable NE555 circuit uses two fixed resistors (`R₁` and `R₂`) and one timing capacitor (`C₁`). Here, we fix `R₁ = 10 kΩ` and `C₁ = 1 nF`, and replace **`R₂` with two open jumper wires touched by your fingers**. Because human skin conducts weakly (measured directly with a multimeter in the **`2 MΩ`** range, fluctuating around **`184 kΩ – 594 kΩ`**), your body acts as a live **variable resistor (`~100 kΩ – 1 MΩ`)** depending on:
- **Touch pressure** (tighter grip → lower resistance)
- **Distance / contact area** between probes

### 2. Oscillation Frequency Formula

$$f \approx \frac{1.44}{(R_1 + 2R_2) \cdot C_1}$$

With `R₁ = 10 kΩ` and `C₁ = 1 nF`:

| Body Resistance (`R₂`) | Approx. Output Frequency (`f`) | Pitch |
|---|---|---|
| `100 kΩ` | **`6,857 Hz`** | High / sharp |
| `200 kΩ` | **`3,512 Hz`** | High-mid |
| `400 kΩ` | **`1,778 Hz`** | Mid |
| `600 kΩ` | **`1,190 Hz`** | Low-mid |
| `800 kΩ` | **`894 Hz`** | Low |
| `1 MΩ` | **`716 Hz`** | Deep / low |

*(Effective playable audio range: **`716 Hz — 6,857 Hz`**)*

### 3. Understanding the Physics (Potentiometer Test)
To visualize what happens when your skin resistance changes, temporarily replace **`R₂` with a `47 kΩ` potentiometer** and **`C₁` with a `100 µF` capacitor**:

- **`R₂ ↑` (Higher Resistance)** → `I ↓` (less current) → `T ↑` (slower capacitor charge/discharge) → **`f ↓` (Lower Pitch)**
- **`R₂ ↓` (Lower Resistance)** → `I ↑` (more current) → `T ↓` (faster capacitor charge/discharge) → **`f ↑` (Higher Pitch)**

So frequency is **inversely proportional** to resistance (`R₂ ∝ 1 / f`). Once verified, **swap `100 µF` back to `1 nF`** and reconnect the touch probes to play it with your hands!

### 4. Customize Your Sound
Want a deeper or higher toy? Change **`C₁`**:
- **Larger `C₁`** (e.g., `2.2 nF`, `4.7 nF`) → deeper / lower pitch range
- **Smaller `C₁`** (e.g., `470 pF`) → sharper / higher pitch range

---

## 🛠️ Safety Note
- Power this circuit **only with a `9V` DC battery** (never mains AC!).
- The current passing through your skin is in the **microamp range** (`~9V / 100 kΩ ≈ 90 µA` max), which is completely safe for touch experiments.

---

## 🚀 Coming Up in Part 2
1. Custom **PCB Design**
2. **3D-Printed Enclosure / Case**
3. Compact **Portable Handheld Touch-Synth Toy**

---

Made with ❤️ by **Pandu's Tech Lab** — *Learn Like an Engineer, Be like an Engineer!*
If you build this, tag **[@pandutechlab](https://instagram.com/pandutechlab)** on Instagram or subscribe on **[YouTube](https://www.youtube.com/@PandusTechLab)**!
