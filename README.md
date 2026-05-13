# 🔌 CMOS D Flip-Flop Design Using D Latch

Design and implementation of a CMOS-based D Flip-Flop using D Latch (Master-Slave architecture), including schematic design, layout, and post-layout verification.

---

## 📌 Description
This project presents the full design flow of a **D Flip-Flop (DFF)** built from **CMOS D Latches** using a **master-slave configuration**.

The design is implemented at the **transistor level**, followed by:
- Schematic simulation  
- Layout design  
- Post-layout verification  
- Timing analysis (setup time, hold time, clock skew)

---

## 🧠 Theoretical Background

### 🔹 D Latch
- A level-sensitive storage element  
- Output follows input when enable signal is active  

### 🔹 D Flip-Flop from D Latch
- Constructed using **two D latches (Master-Slave)**  
- Converts level-sensitive behavior → **edge-triggered**

### 🔹 Master-Slave Operation (Positive Edge Triggered)
- Master latch: active when **CLK = 0**  
- Slave latch: active when **CLK = 1**  
- Output updates only at the **rising edge of clock**

### 🔹 Conclusion
- Master-slave structure ensures stable and synchronous operation  

---

## 🧩 Schematic Design

- CMOS **Inverter design**
- D Latch construction
- Master-Slave **D Flip-Flop schematic**
- Symbol creation for hierarchical design

---

## 📊 Simulation & Verification

- Functional verification at schematic level  
- Waveform analysis of input/output signals  
- Stick diagram for layout planning  

---

## 🏗️ Layout & Post-Layout

- Layout implementation of D Flip-Flop  
- Parasitic extraction (RC effects)  
- Post-layout simulation  
- Verification using:
  - **DRC (Design Rule Check)**
  - **LVS (Layout vs Schematic)**

---

## ⚙️ Transistor Sizing Optimization

- Selection of **W/L ratios** for PMOS and NMOS  
- Trade-off analysis:
  - Speed  
  - Power  
  - Area  

- Evaluation includes:
  - Propagation delay  
  - Maximum operating frequency  
  - Layout area  

---

## ⏱️ Timing Analysis

- Clock skew analysis  
- Setup time measurement  
- Hold time measurement  

- Verification ensures:
  - Reliable data capture  
  - No timing violation  

---

## 🧪 Tools Used
- Cadence Virtuoso / equivalent EDA tools  
- SPICE simulation  
- Layout and parasitic extraction tools (e.g., StarRC)

---

## 📁 Project Structure

```bash
├── schematic/        # Schematic designs
├── symbol/           # Symbols for components
├── layout/           # Layout files
├── simulation/       # Waveforms and results
├── docs/             # Report, diagrams, screenshots
└── README.md
